# HDP Verification Algorithm — Reference Pseudocode

Use this as the specification for a verifier. The production implementation should be written in a memory-safe language with a vetted Ed25519 library (libsodium, RustCrypto, or the Node `crypto` module's `ed25519` functions).

```
function verify_chain(chain, trusted_public_keys, now, action_request):
    # Structural
    if chain is empty:
        return FAIL("empty chain")
    if chain[0] is not a root token:
        return FAIL("first entry must be a root token")
    for entry in chain[1:]:
        if entry is not a hop:
            return FAIL("non-root entries must be hops")

    # Root signature
    root = chain[0]
    root_key = trusted_public_keys[root.keyId]
    if root_key is None:
        return FAIL("unknown issuer keyId")
    root_canonical = canonical_jcs(root, exclude=["signature"])
    if not ed25519_verify(root_key, root_canonical, root.signature):
        return FAIL("root signature invalid")

    # Temporal — root validity window
    root_start = parse_iso(root.timestamp)
    root_end = root_start + parse_duration(root.scope.persistence)
    if now < root_start - CLOCK_SKEW or now > root_end + CLOCK_SKEW:
        return FAIL("outside root validity window")

    # Hop budget
    if len(chain) - 1 > root.scope.max_hops:
        return FAIL("exceeds max_hops")

    # Walk hops
    prev_entry = root
    prev_scope = root.scope
    prev_timestamp = root_start
    for hop in chain[1:]:
        # Hash link
        expected = sha256(canonical_jcs(prev_entry, exclude=[])).base64url()
        if hop.parent_hop != expected:
            return FAIL("broken parent_hop link")

        # Signature — signed by the previous entry's agent
        if prev_entry is root:
            delegator_key = trusted_public_keys[root.keyId]
        else:
            delegator_key = trusted_public_keys[prev_entry.agent_id]
            if delegator_key is None:
                return FAIL("unknown delegator key: " + prev_entry.agent_id)
        hop_canonical = canonical_jcs(hop, exclude=["signature"])
        if not ed25519_verify(delegator_key, hop_canonical, hop.signature):
            return FAIL("hop signature invalid at " + hop.agent_id)

        # Temporal monotonicity
        hop_timestamp = parse_iso(hop.timestamp)
        if hop_timestamp < prev_timestamp - CLOCK_SKEW:
            return FAIL("non-monotonic timestamp")
        prev_timestamp = hop_timestamp

        # Scope narrowing — strict subset
        narrowed = apply_narrowing(prev_scope, hop.scope_narrowing)
        if narrowed is None:
            return FAIL("invalid scope narrowing at " + hop.agent_id)
        prev_scope = narrowed

        prev_entry = hop

    # Action-scope match — the final gate
    if not scope_permits(prev_scope, action_request):
        return FAIL("requested action not within final scope")

    return OK
```

## `apply_narrowing` — subset enforcement

```
function apply_narrowing(parent_scope, narrowing):
    child = copy(parent_scope)                   # inherit everything by default
    for field in narrowing:
        if field not in parent_scope:
            return None                          # cannot narrow a field that doesn't exist
        if field in ["authorized_tools", "authorized_resources", "network_egress"]:
            if not set(narrowing[field]).issubset(set(parent_scope[field])):
                return None
            child[field] = narrowing[field]
        elif field == "data_classification":
            if CLASSIFICATION_ORDER[narrowing[field]] > CLASSIFICATION_ORDER[parent_scope[field]]:
                return None
            child[field] = narrowing[field]
        else:
            return None                          # unknown field → fail closed
    return child

CLASSIFICATION_ORDER = {"public": 0, "internal": 1, "confidential": 2, "restricted": 3}
```

## `scope_permits` — action gate

```
function scope_permits(scope, action_request):
    if action_request.tool not in scope.authorized_tools:
        return False
    if not any_resource_matches(action_request.resource, scope.authorized_resources):
        return False
    if action_request.data_classification > scope.data_classification:
        return False
    if action_request.egress_host and action_request.egress_host not in scope.network_egress:
        return False
    return True
```

## Notes for implementers

- `CLOCK_SKEW` should be small — 5 seconds is reasonable on NTP-synced infrastructure.
- `canonical_jcs` must match RFC 8785 exactly. Test it against the RFC's test vectors.
- `any_resource_matches` should use exact match or explicit prefix matching on the URI. Do not use regex.
- The verifier must fail closed: any unknown field, any unparseable value, any exception → reject.
- Do not log token contents on failure without first scrubbing sensitive fields in `scope.intent` or `principal.display_name`.
