# Validator Patterns — Worked Examples

Deterministic validator specifications for the most common irreversible frontier edges. Use these as starting points; adapt the check list to the specific workflow. Every validator here is **deterministic code**, not an LLM call.

## Pattern 1 — Data publication (writing to a production store)

**Context.** An LLM agent has produced a structured record (scorecard, report, classification) and the pipeline is about to `INSERT` or `UPDATE` into a production database that downstream consumers read.

**Why it needs a validator.** A bad value published here is visible to every downstream consumer within seconds. Reversal usually requires a coordinated rollback — hours to days, depending on cache layers.

```
Validator: publish_record_v1
Upstream: <agent that produced the record>
Downstream action: db.write(<table>/<partition>/<key>)

Checks:
  1. Schema validity
     - Output parses against the declared JSON Schema for <table>
     - All required fields present
     - No unknown fields (strict mode)
  2. Domain invariants (Track 2)
     - Numeric fields within declared min/max
     - Referential integrity: foreign keys resolve to existing rows
     - Enumerated fields match the current enum set
  3. Policy compliance (Track 1)
     - current_time_utc within the table's allowed_write_window
     - upstream agent is in the table's authorized_writers set
     - record's data_classification ≤ session's authorized classification
  4. Consistency with history
     - For numeric fields marked "monotonic" or "bounded-change":
       abs(new_value - last_published_value) ≤ max_delta_per_period
     - For categorical fields: transition matches the allowed state graph
  5. Resource safety (HDP)
     - Target row is within HDP-verified `authorized_resources` for this session
  6. Reversibility
     - If action is a hard DELETE, require a staging pass and 2-person approval

On failure:
  - Return: { check, field, expected, actual, last_known_good }
  - Retry budget: 2
  - Escalate to: table.owner + on-call
```

**Test cases every implementer should write.** A record that omits a required field. A numeric field set to a value 100× the last published value. A record whose `authorized_resources` does not contain the target row. A record published at 03:00 when the window is 09:00–17:00.

## Pattern 2 — External API call with side effects

**Context.** An LLM agent has composed a request to an external API — issuing a refund, creating a DOI, posting a Slack message, sending a webhook to a customer's system.

**Why it needs a validator.** External side effects are the single hardest class to reverse. Refunds may require customer-service intervention, DOIs are permanent, webhooks may trigger irreversible actions in the recipient's system.

```
Validator: external_call_v1
Upstream: <agent that composed the request>
Downstream action: http.<method>(<url>, <body>)

Checks:
  1. Schema validity
     - Request body matches the external API's declared schema
     - Headers include required auth and idempotency key
  2. Target integrity
     - URL host is in the session's HDP-verified `network_egress` list
     - URL path matches one of the declared allowed patterns for this agent
     - Idempotency key is deterministic and includes the session_id
  3. Policy compliance
     - Rate limit: agent has not exceeded calls/minute for this endpoint
     - Spend limit (for financial APIs): sum(this call + prior calls in session) ≤ session budget
     - Time window: current time in allowed_call_window
  4. Consistency with history
     - This exact idempotency key has not been used before (or, if it has, same body)
     - For refund/payment APIs: recipient has not received > N calls of this type in the past M minutes
  5. Dry-run / staging (where available)
     - If the external API supports a dry-run mode, the validator invokes it first
     - Dry-run response must match the declared success shape

On failure:
  - Return: { check, detail, last_successful_call }
  - Retry budget: 1  # external calls are expensive; fewer retries
  - Escalate to: workflow.owner

Additional rule: never auto-retry after a 4xx. 4xx means the agent's request was
wrong; retrying the same request will fail the same way. Escalate.
```

**Test cases.** A request whose host is not in `network_egress`. A duplicate idempotency key with a different body. A sum exceeding the session budget by $0.01. A dry-run that returns a 5xx.

## Pattern 3 — Email or user-visible message send

**Context.** An LLM agent has drafted a message (email, SMS, Slack DM, push notification) addressed to one or more recipients.

**Why it needs a validator.** Messages that go out cannot be unsent. Mass-wrong-messages are a reputational incident at best and a regulatory one at worst. This is also the class most vulnerable to prompt injection forging recipients.

```
Validator: message_send_v1
Upstream: <agent that drafted the message>
Downstream action: mail.send / slack.post / sms.send(recipients, subject, body)

Checks:
  1. Schema validity
     - Recipients parse as valid addresses for the transport
     - Subject and body are non-empty; body ≤ transport max length
  2. Recipient integrity
     - Every recipient is in the session's HDP-verified `authorized_resources`
       (messages cannot escape their authorized audience)
     - Recipient count ≤ session.max_recipients_per_send
     - No recipient is on the suppression list (unsubscribed, bounced, do-not-contact)
  3. Content policy
     - Body does not contain unescaped template variables (`{{...}}`, `${...}`)
     - Body does not contain fields flagged as sensitive (PII, credentials) unless
       data_classification permits and recipients are cleared
     - Subject matches the declared subject template family for this workflow
  4. Consistency with history
     - This (recipient, subject-template) pair has not been sent in the last 24h
       (deduplication against accidental re-sends)
     - Burst check: sum of messages sent this session < session.send_budget
  5. Approval gates
     - If recipient_count > threshold, require prior human approval linked by
       approval_id in the request
  6. Link safety
     - Every URL in the body is in the allowed_link_domains set
     - No URL has a homograph-attack or punycode variant

On failure:
  - Return: { check, recipients_blocked, reason }
  - Retry budget: 1  # message content is tightly scoped; retry rarely helps
  - Escalate to: comms.owner

Kill-switch: a single boolean that, when flipped, causes this validator to fail
every check. Used during incidents. Documented and monitored.
```

**Test cases.** An email with a `{{first_name}}` placeholder that was never substituted. A recipient list containing an address not in the session scope. A burst of 10,000 recipients when the session budget is 500. A URL with a visually-similar punycode domain.

## Pattern 4 — Deployment or code push

**Context.** An agent is about to trigger a deployment, merge a PR, push an image, or roll out a configuration change.

**Why it needs a validator.** A bad deployment can take down production. "The agent deployed the wrong image to prod" is the kind of incident nobody wants to explain.

```
Validator: deploy_v1
Upstream: <agent that composed the deploy plan>
Downstream action: deploy.<env>(<artifact_id>)

Checks:
  1. Artifact integrity
     - artifact_id resolves to a built artifact in the registry
     - artifact's signed SBOM is present and signature is valid
     - artifact's commit is on an allowed branch for this environment
  2. Test gates
     - Required CI checks for this artifact are all green
     - Required manual approvals for this environment are recorded
  3. Policy compliance
     - current_time_utc is within the deploy window for this environment
       (no Friday-afternoon deploys to prod)
     - Change freeze is not currently active (no deploys during embargoed periods)
     - For prod: change management ticket exists and is in "approved" state
  4. Consistency with history
     - Not a rapid rollforward from a rollback (which typically means the
       original problem wasn't diagnosed)
     - If this is a retry, prior failed attempt's error has been classified
  5. Rollback readiness
     - Rollback plan is attached to the deploy request
     - Previous artifact is still in the registry (not garbage-collected)
  6. HDP scope match
     - The deploy target is within the session's authorized_resources

On failure:
  - Return: { check, blocking_condition, suggested_action }
  - Retry budget: 0  # deploys never silently retry
  - Escalate to: release.owner + on-call

Deploys are the one case where the retry budget is zero. A human always sees
the failure.
```

**Test cases.** An artifact whose SBOM is missing. A prod deploy at 16:30 on Friday. A rollforward of the same artifact that was just rolled back 15 minutes ago. A deploy request missing the rollback plan.

## Pattern 5 — Credential or access issuance

**Context.** An agent is about to mint an API key, issue an OAuth token, create a service account, or grant access to a resource.

**Why it needs a validator.** Credentials are capability amplifiers. A mis-issued credential is a foothold.

```
Validator: credential_issue_v1
Upstream: <agent that requested the issuance>
Downstream action: iam.create_credential(principal, scope, ttl)

Checks:
  1. Principal verification
     - Principal exists in the identity provider
     - Principal's status is "active" (not suspended, not off-boarded)
  2. Scope narrowing
     - Requested scope ⊆ session's HDP-verified scope
     - Requested scope ⊆ principal's base entitlements
     - Intersection is non-empty (otherwise the credential is useless)
  3. TTL bounds
     - ttl ≤ max_ttl_for_this_scope (short-lived creds for sensitive scopes)
     - ttl ≤ session.persistence (credentials never outlive their authorizing session)
  4. Rate and anomaly
     - Principal has not received > N credentials in the past hour
     - Issuing agent has not issued > M credentials in the past hour
  5. Rotation
     - If this is a replacement credential, the old one is scheduled for revocation
       within max_overlap_window
  6. Audit preconditions
     - Issuance is logged to an immutable audit sink before the credential is returned
       (log-before-return — if logging fails, issuance fails)

On failure:
  - Return: { check, reason, suggested_narrowing }
  - Retry budget: 1
  - Escalate to: iam.owner
```

**Test cases.** A request for a scope that exceeds the session. A request with ttl = 30 days when the session persistence is 30 minutes. A replacement credential with no revocation plan for the old one. An issuance where the audit sink returns 5xx.

## Common structure across all patterns

Each pattern follows the same shape:

1. **Schema validity** — the request parses and matches its declared schema.
2. **Domain invariants** — values are in range, references resolve, enums match.
3. **Policy compliance** — the action is allowed at this time, by this agent, for this resource.
4. **Consistency with history** — this action does not contradict recent prior actions.
5. **Scope match** — the action is within the HDP-verified session scope.
6. **Reversibility preconditions** — the action has a credible rollback or is idempotent.

When writing a new validator for a domain not covered here, start from that six-row structure and fill in the specifics. If a row is blank for your domain, that's a signal you haven't thought about it, not that it doesn't apply.

## What not to do

- **Do not** put semantic judgment in a validator ("is this scorecard fair?"). Semantic judgment belongs in upstream review, either human or a separate LLM pass with its own structured-output contract. The validator's job is structural.
- **Do not** skip a check "because the upstream agent already handles it". Defense in depth is the whole point. The validator exists precisely because the upstream agent cannot be trusted to enforce its own invariants.
- **Do not** share validator state across sessions unless you have thought very carefully about cross-session consistency checks. The default should be: each session's validator is stateless except for reads against immutable history.
- **Do not** let validator latency become an excuse to bypass it. If the validator is slow, make it faster, or run the cheap checks synchronously and the expensive checks asynchronously with a commit/rollback boundary. The bypass is never the right answer.
