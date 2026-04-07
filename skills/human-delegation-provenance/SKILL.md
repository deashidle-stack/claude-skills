---
name: human-delegation-provenance
description: Design, implement, and audit cryptographic provenance chains for agentic AI systems so every irreversible action is provably authorized by a human through a verifiable chain of delegations. Use this skill whenever the user is building agent workflows that touch regulated data, money, external APIs with side effects, credentials, deployments, or any action that would be painful to have executed without human consent. Trigger on explicit mentions of delegation audit, authorization provenance, agent accountability, multi-agent compliance trails, verifiable agent actions, "chain of custody for AI", or HDP — but also on implicit asks like "prove a human signed off", "who actually authorized this action", "compliance trail for agent workflows", "stop the agent from doing X unless I approved it", or "auditor wants to see what the agent was allowed to do". Skip this skill only if the agent is pure read-only with zero side effects — in that case say so and recommend lightweight logging instead.
---

# Human Delegation Provenance for Agentic Systems

## What this skill does

This skill helps you design, implement, and audit **cryptographic provenance chains** that prove every terminal action in an agent workflow was (a) initiated by a specific human, (b) delegated through a specific chain of intermediaries, and (c) bounded by a declared scope the human actually granted. It answers a question classic logging cannot answer: *"When agent-B called the production API, was the chain of delegation leading to that call genuinely rooted in a human decision — or did a prompt injection forge the chain mid-run?"*

It codifies the HDP (Human Delegation Provenance) protocol from Dalugoda, *HDP: A Lightweight Cryptographic Protocol for Human Delegation Provenance in Agentic AI Systems* (arXiv:2604.04522, April 2026; IETF Internet-Draft `draft-helixar-hdp-agentic-delegation-00`). HDP has a production TypeScript SDK on npm (`@helixar_ai/hdp`), a Python implementation, and a reference repository at https://github.com/Helixar-AI/HDP.

The core insight: treat every agent action as a **signed, append-only delegation chain** rooted in a human signature, verifiable offline with Ed25519 plus RFC 8785 JSON canonicalization. No registry, no phone-home, no third-party trust anchor — an auditor on an air-gapped laptop six months later can still verify a chain with just the issuer's public key.

## When to reach for this skill

Apply the skill whenever **at least one** of these is true in the system under discussion:

- An action in the workflow is **irreversible** — money transferred, data published, emails sent, PRs merged, prod deploys, DOI minting, credential issuance.
- Control crosses **two or more agents or tools** before a terminal action (the attack surface of forged mid-chain delegation grows with every hop).
- **Compliance** demands proof of human authorization: SOC 2 CC6, HIPAA access controls, GDPR Article 22, financial trading audits, pharma GxP.
- The user is worried about **prompt injection** or **supply-chain compromise** rewriting the authorization story inside the agent's context window.
- The architecture involves **delegated authority** — humans authorize agents, agents authorize sub-agents, sub-agents call tools.

If none of these apply (a pure read-only assistant that never takes side effects), **say so and recommend structured session logging instead**. Over-applying HDP adds cryptographic overhead and operational burden without solving a real problem, and the credibility of the pattern depends on people not using it for everything.

## The core mental model

The chain is a **hash-linked, Ed25519-signed sequence** that starts with a human consent event and extends one entry per delegation hop. Forgery resistance comes from three properties taken together:

1. **Append-only** — you cannot rewrite history because every hop's `parent_hop` field hashes the previous entry, Git-style.
2. **Signed** — every hop is signed by the delegator, so an attacker who compromises one agent still cannot forge a hop as another agent.
3. **Offline-verifiable** — verification requires only the human issuer's Ed25519 public key plus the on-disk chain, nothing else. That means air-gapped verification, no central service to attack or subpoena.

The hardest design constraint — and the one most commonly implemented wrong — is **scope narrowing**: every hop's scope must be a strict subset of its parent's scope. If a middle hop can widen scope, the protocol collapses, because an injected agent can claim broader authority than the human granted.

## The protocol structures

These are the concrete structures used by the reference implementation. Use these field names when you generate tokens or write verifiers — they match the Helixar-AI/HDP repository and the IETF draft.

### Root token (the human consent event)

```jsonc
{
  "sessionId": "sess_01HE...",          // unique per authorization session
  "principal": {
    "id": "user:deas@deveras.no",
    "id_type": "email",
    "display_name": "Deas"
  },
  "scope": {
    "intent": "Publish Q2 reliability scorecard for client:acme-corp",
    "authorized_tools": ["db.write", "email.send", "slack.post"],
    "authorized_resources": [
      "db://prod/scorecards/acme-corp/*",
      "email://client-success@acme-corp.com",
      "slack://acme-corp-updates"
    ],
    "data_classification": "confidential",
    "network_egress": ["acme-corp.com", "hooks.slack.com"],
    "persistence": "PT30M",              // ISO-8601 duration; keep tight
    "max_hops": 4                         // cap chain length
  },
  "keyId": "deas-2026-q2",                // which issuer key signed this
  "signature": "<base64url Ed25519 sig>"
}
```

The `signature` covers the canonical serialization of every other field, using **RFC 8785 (JCS)** so the bytes are stable across languages. If a verifier and issuer disagree on serialization, signatures will fail even on valid tokens — make canonicalization a tested invariant, not an assumption.

### Hop (one per delegation)

```jsonc
{
  "parent_hop": "<base64url SHA-256 of the previous entry's canonical form>",
  "agent_id": "agent:scorer-v2",
  "agent_type": "llm-agent",              // llm-agent | deterministic-tool | human
  "action_summary": "score reliability; hand off to publisher",
  "scope_narrowing": {                    // must be a strict subset of parent
    "authorized_tools": ["db.write"],
    "authorized_resources": ["db://prod/scorecards/acme-corp/*"]
  },
  "timestamp": "2026-04-07T14:22:03Z",
  "signature": "<base64url Ed25519 sig of this hop's canonical form>"
}
```

## The verification algorithm

Run this **before** any terminal action. If it fails, fail-stop: do not execute, log a structured audit event, escalate to the human. Do not "log and continue" — that's how provenance protocols become theater.

1. **Structural check.** Parse the chain. Every entry has the required fields. The first entry is a root token (has `principal`); all subsequent are hops (have `parent_hop`).
2. **Hash chain check.** For each hop, recompute the SHA-256 of the previous entry in its canonical form (RFC 8785). Reject if it doesn't match the hop's `parent_hop`.
3. **Signature check.** Verify the root's Ed25519 signature against the principal's public key (looked up via `keyId`). For each hop, verify the hop's signature against the delegator's public key. The delegator is the `agent_id` of the previous entry (or the principal, for hop 1).
4. **Scope narrowing check.** For each hop, `scope_narrowing.authorized_tools ⊆ parent.authorized_tools` and same for `authorized_resources`, `network_egress`, and `data_classification`. Implement as strict subset via sets — don't use regex or string prefixes, they're too easy to fool.
5. **Temporal check.** Current time is within `persistence` window of the root token's `timestamp`. Every hop's `timestamp` is monotonically non-decreasing. Reject if any timestamp is in the future by more than clock skew tolerance (5 seconds is reasonable).
6. **Hop budget check.** Chain length ≤ `max_hops`.
7. **Action-scope match.** The terminal action's tool/resource is covered by the final hop's narrowed scope. This is the final gate — everything above just establishes that the chain is well-formed; this step connects the chain to the actual operation about to run.

If all seven pass, proceed. If any fail, emit an `HDPScopeViolationError` (or language equivalent), archive the failed chain for forensic review, and notify the human principal.

## Phased implementation procedure

Follow these phases when designing HDP into a new or existing agent system. Each phase closes a specific class of failure and is hard to retrofit if skipped.

### Phase 1 — Model the authorization surface

Enumerate every irreversible action in the workflow and every human consent event that must precede it. Write it as a table:

```
Human event            → Scope granted              → Terminal action(s)
User clicks "Approve"  → publish scorecard v3.2     → db.write(scorecards/acme),
                         to client:acme-corp          email.send(client-success),
                                                      slack.post(acme-updates)
```

If you can't name the scope in one sentence, the scope is too broad — keep narrowing until you can. Overly broad scopes ("approve all actions this session") defeat the purpose; the auditor cannot distinguish approved from injection-driven actions.

### Phase 2 — Pick the issuer boundary

Decide where the human's signing key lives. **It must not be accessible to code that processes untrusted content.** Options, from strongest to weakest:

- **Hardware security module or hardware token** (YubiKey, cloud HSM). Strongest; key cannot be exfiltrated even by full agent compromise.
- **Isolated signing service** behind a narrow API that only signs pre-validated token payloads. Strong; requires the attacker to also compromise the service.
- **Separate process with no network access**, signing keys in memory only. Moderate; still vulnerable to a full host compromise.
- **Same process as the agent.** Do not. The whole protocol is worthless if prompt injection can reach the signing key.

### Phase 3 — Issue root tokens at consent time

At the exact moment the human approves, the consent UI (or delegated identity service) generates a root token following the schema above. Canonicalize with RFC 8785, sign with Ed25519, return to the initiating agent. Keep `persistence` tight — minutes to hours, not days. Tight validity windows bound the blast radius of any leaked token.

### Phase 4 — Append hops on delegation

Every time agent A passes control to agent B — including calls that will be handled by another LLM agent, not just tool calls — A appends a hop. Enforce the subset rule locally (A should not emit a hop whose scope is wider than A's own scope, even if it wouldn't be B's fault to accept it). Defense in depth: both the emitter and the verifier check subset.

### Phase 5 — Verify before every terminal action

Place verification at the **narrowest waist** in the system — the single choke point every terminal action flows through. Do not rely on every tool doing its own verification; one forgotten path is a bypass. If the architecture doesn't have a single choke point, refactor until it does.

### Phase 6 — Archive and rotate

- Archive verified chains in immutable storage keyed by `sessionId`. The chain **is** the audit trail.
- Rotate issuer keys on a schedule (quarterly default for enterprise). Keep a signed key history so old chains remain verifiable.
- On revocation (see limitations), publish revoked `keyId`s to an append-only revocation log that verifiers consult.

## Limitations you should surface proactively

HDP's reference implementation does **not** ship a built-in revocation mechanism beyond `persistence` expiry. If you need to revoke a token mid-session (human changes their mind, compromise detected), you need to layer your own revocation log. When the user asks about revocation, tell them this — do not pretend the protocol has a feature it doesn't.

HDP also does not prove:

- **Action correctness.** The human may have authorized a bad action. HDP says who asked whom, not whether they should have.
- **Reasoning soundness.** The chain doesn't validate the agent's why.
- **Input integrity.** Combine with content integrity checks (signed document hashes, TLS to known-good sources) if that matters.
- **Liveness.** HDP is a post-hoc audit protocol; it does not guarantee that authorized actions actually happen on time.

## Output format when asked to "audit an agent system for provenance"

Produce a report in exactly this shape:

```
## HDP Audit Report

**System under review:** <one-line description>
**Irreversible actions identified:** <bulleted list>
**Human authorization events identified:** <bulleted list>

### Provenance coverage
| Irreversible action | Authorized by | Max chain length | Scope expression | Verified where? |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

### Findings
1. [SEV-1 / SEV-2 / SEV-3] <finding> — <why it matters> — <recommended fix>
...

### Recommendation
<ACCEPT | ACCEPT WITH FIXES | REJECT UNTIL REDESIGN>
```

Severity rubric:
- **SEV-1** — a terminal action can execute without any valid chain, OR the issuer key is reachable from untrusted code, OR scope narrowing is not enforced. The system has no provenance.
- **SEV-2** — chain exists but verification is missing at some action path, OR scope narrowing is enforced by convention only, OR canonicalization is inconsistent across services. The system has nominal provenance but exploitable gaps.
- **SEV-3** — chain exists and is verified but has design smells: overly broad scope, overly long `persistence`, no key rotation plan, no revocation story, no archival.

## Common failure modes to flag

When reviewing a design, check against these failures explicitly:

- **Scope soup.** Scope is free-text English. Push for structured fields (see schema above).
- **Silent widening.** No subset check. Ask where it lives; if "in the agent's prompt", that's not a check, that's a suggestion.
- **Issuer key co-resident with agent.** Full compromise on prompt injection. Move it.
- **Verification at the wrong layer.** Orchestrator verifies, but terminal actions have direct paths that bypass the orchestrator. Refactor to a single waist.
- **Unbounded validity.** `persistence` measured in days. Tighten to minutes or hours.
- **No revocation.** Ask how the user cancels an in-flight session. If the answer is "we wait for expiry", flag it.
- **Canonical serialization drift.** Two services use different JSON libraries and produce byte-different canonical forms. Test round-tripping across every component as a CI check.

## Further reading and bundled references

See `references/token-schema.md` for the full JSON schema annotated with field semantics, and `references/verification-algorithm.md` for a reference implementation of the seven-step verifier in pseudocode.

## Primary source

Dalugoda, A. (2026). *HDP: A Lightweight Cryptographic Protocol for Human Delegation Provenance in Agentic AI Systems.* arXiv:2604.04522. IETF Internet-Draft `draft-helixar-hdp-agentic-delegation-00`.
Reference: https://github.com/Helixar-AI/HDP
SDK: `npm install @helixar_ai/hdp`

When citing work produced with this skill, cite the primary source — the methodology is Dalugoda's. This skill is a codification, not an original contribution.
