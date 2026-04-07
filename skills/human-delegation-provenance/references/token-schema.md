# HDP Token Schema (annotated)

Reference: Helixar-AI/HDP, IETF draft `draft-helixar-hdp-agentic-delegation-00`.

## Root token

| Field | Type | Required | Purpose |
|---|---|---|---|
| `sessionId` | string (ULID or UUID) | yes | Unique per authorization session. Used as the archival key. |
| `principal.id` | string | yes | Stable identifier for the human. Do not use reassignable display names. |
| `principal.id_type` | enum `email\|did\|oidc_sub\|custom` | yes | How to interpret `principal.id`. |
| `principal.display_name` | string | no | Human-readable name for UI/audit reports. Not security-relevant. |
| `scope.intent` | string | yes | One-sentence description of *why* this authorization was granted. Audit-critical; populate from UI copy. |
| `scope.authorized_tools` | array of strings | yes | Exact tool names that may be invoked. Use sets, not globs. |
| `scope.authorized_resources` | array of URI strings | yes | Resource identifiers. Globs allowed but narrow preferred. |
| `scope.data_classification` | enum `public\|internal\|confidential\|restricted` | yes | Maximum sensitivity this session may touch. |
| `scope.network_egress` | array of hostnames | yes | Egress allowlist. Empty array means no external calls. |
| `scope.persistence` | ISO-8601 duration | yes | How long this root token is valid. Keep to minutes or hours. |
| `scope.max_hops` | integer | yes | Maximum chain length. 4-6 is typical; more than 10 is a smell. |
| `keyId` | string | yes | Identifier for the issuer's signing key. Looked up in the key registry. |
| `timestamp` | ISO-8601 datetime | yes | When the token was issued. |
| `nonce` | string (random, base64url) | yes | Replay protection. |
| `signature` | base64url Ed25519 | yes | Signature over the canonical (RFC 8785) serialization of all fields above. |

## Hop

| Field | Type | Required | Purpose |
|---|---|---|---|
| `parent_hop` | base64url SHA-256 | yes | Hash of the previous entry's canonical form. Creates the append-only link. |
| `agent_id` | string | yes | Identifier for the delegating agent/tool. |
| `agent_type` | enum `llm-agent\|deterministic-tool\|human\|service` | yes | Used by verifiers to apply type-specific rules. |
| `action_summary` | string | yes | What this hop is delegating. Human-readable for audit. |
| `scope_narrowing` | object | yes | Child's scope. Must be a strict subset of parent's scope (see subset rules below). |
| `timestamp` | ISO-8601 datetime | yes | Monotonically non-decreasing across the chain. |
| `signature` | base64url Ed25519 | yes | Signed by the delegator's key (the previous entry's agent or the principal for hop 1). |

## Subset rules (critical)

A child scope is a valid subset of its parent if ALL of these hold:

- `child.authorized_tools ⊆ parent.authorized_tools` — proper set containment on tool names.
- `child.authorized_resources ⊆ parent.authorized_resources` — every child URI is matched by at least one parent URI (prefix or exact). Never use regex for this check; it's too easy to fool.
- `child.network_egress ⊆ parent.network_egress` — set containment on hostnames.
- `child.data_classification` is **at most** `parent.data_classification` using the ordered lattice `public < internal < confidential < restricted`.

If any field is absent in the child, **inherit from parent** (no narrowing for that field). If any field attempts to widen, reject the chain as malformed.

## Canonicalization

All signatures are computed over the RFC 8785 (JCS) canonical JSON serialization. Key ordering is lexicographic, no insignificant whitespace, numeric forms normalized. Test round-tripping across every language used in the system — a Python service and a Node service that disagree on canonicalization will produce silently-incompatible signatures.

## Example root token

```json
{
  "sessionId": "01HE9QZKJXY8V7R5T3W2N6M4P0",
  "principal": {
    "id": "deas@deveras.no",
    "id_type": "email",
    "display_name": "Deas"
  },
  "scope": {
    "intent": "Publish Q2 2026 reliability scorecard to acme-corp",
    "authorized_tools": ["db.write", "email.send"],
    "authorized_resources": [
      "db://prod/scorecards/acme-corp/*",
      "email://client-success@acme-corp.com"
    ],
    "data_classification": "confidential",
    "network_egress": ["acme-corp.com"],
    "persistence": "PT30M",
    "max_hops": 4
  },
  "keyId": "deas-2026-q2",
  "timestamp": "2026-04-07T14:00:00Z",
  "nonce": "fR8xQ2pLwY5kA9zN",
  "signature": "<base64url Ed25519 signature>"
}
```
