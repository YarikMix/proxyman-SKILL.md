# Breakpoint, Map Local, Map Remote, And Scripting Through MCP

Use this reference when the user wants the agent to operate these rule families through Proxyman MCP. The connected server's live schemas remain authoritative.

## Choose The Rule Family

| Desired outcome | MCP route | Important boundary |
|---|---|---|
| Pause and resolve a matching request/response | `create_breakpoint`, `list_pending_breakpoints`, `resolve_breakpoint` | Global Breakpoint must be on; resolve a specific current pause ID, phase and approved action. |
| Reuse a captured response | `create_map_local_from_flow` | Requires a current flow with the response still available in Proxyman memory. |
| Return static status/body/type, safe headers and delay | `create_map_local` | Prefer this for static 429 + synthetic X-Challenge and static dependencies when the live fields exist; no arbitrary file/directory selection. |
| Route a request to another server | `create_map_remote` | Confirm destination, TLS, and Host behavior; this changes which system receives the request. |
| Apply conditional or repeatable JavaScript | `create_scripting_rule` | Read the Scripting resource first and verify runtime behavior on traffic. |

If a required MCP method or field is absent, stop the dependent step without GUI/CLI substitution, including content readback
Independent current-version file/directory mapping, Breakpoint templates, npm installation and environment-permission management may be explained or performed only as their own explicitly scoped supported GUI/CLI operations, not as missing-MCP compatibility
Discover required pause-resolution tools before creating a pause; permission for an independent operation is not authority to resume the blocked MCP step

## Establish State Before Any Mutation

1. Call `get_version`, `get_proxy_status`, `list_tool_status`, and `list_rules` for the relevant family.
2. Locate and inspect a representative flow with `get_flows`/`filter_flows` and `get_flow_detail` where one exists.
3. Record current launch, exact URL/method/client, GraphQL operation, existing matched tools, global state, rule ownership/content and all ancestor folder gates. Inspect dormant competing matches before any auto-enable; never awaken foreign rules or enable shared folders just to test.
4. Apply the main skill's authoritative [exact temporary response test admission](../SKILL.md#exact-temporary-response-tests), distinguishing dedicated Chrome-only from simultaneous sources
Do not add whole-window exclusivity to Chrome-only admission; the dual-source gate applies symmetrically to either browser, and actual pauses retain the stricter Breakpoint contract
5. Require `get_rule` and compare complete safe response/script content, identity and effective rule/folder/tool state; stored, active and observed are distinct
6. Observe fresh positive/nearby negative traffic only when separately authorized under the send contract. Never send to production merely to test a miss; if no send is authorized report configuration verified, runtime unverified.

Do not create a duplicate merely because a rule is disabled. Reuse the exact existing ID only when ownership, unchanged content and requested scope are verified; never enable or rewrite a foreign dormant rule.

## Shared Matching Semantics

Set method, URL, subpaths, wildcard/regex mode, and optional GraphQL operation deliberately. In the reviewed schema, new-rule subpath defaults are:

| Rule | `include_paths` default |
|---|---:|
| Breakpoint | `true` |
| Map Local | `false` |
| Map Remote | `true` |
| Scripting | `false` |

Treat this table as a reviewed snapshot. Set `include_paths` explicitly whenever it changes the requested scope. Use uppercase `QUERY` only for an exact GraphQL-over-HTTP query method rule; use `ANY` only when all methods should match.

Creating Scripting rules auto-enables global Scripting in the reviewed server. Inspect its dormant rules first; do not create if it would activate foreign behavior. Breakpoint, Map Local and Map Remote creation may leave their tool disabled. A test alone does not authorize global OFF→ON: use a verified isolated equivalent when method is unrestricted, or resolve that specific effect. An exactly ordered permitted activation needs no repeated consent; never turn an already-ON shared tool OFF for cleanup.

## Temporary Rule Lifecycle

Apply this to exact temporary substitutions admitted by the main skill on current #2840 with Rule Automation
Discover every required create/update/read/match/toggle/wait field; missing required capability stops the dependent step without old-version, CLI/GUI or timer fallback
This does not relax Breakpoint consent or explicit upstream prohibitions, and never permits routing/trust changes or bypass of denied/unknown outcomes

1. **Plan the window and match.** Verify current launch/live source/recording/route, own harmless decrypted target-origin flow, method, exact URL/query, background and retries. Inspect active and dormant overlaps, all ancestor folders and global tools. Do not broaden scope to evade a missing field. Nonmatching traffic is harmless regardless of client; an indistinguishable competitor must be excluded before interception or the dependent case skipped. Do not read unrelated tabs/bodies or demand exhaustive client inventory.
2. **Dry-run without sending.** Require `test_rule_match` and test the candidate before creation and saved ID afterward
Use 1–50 samples covering the exact method/path/query and neighboring wrong method, path and query variants
When the target requires a query, different, extra and absent query are negatives
When the exact target has no query, that queryless URL is the positive sample and an added query is a negative
Literal Map Local may ignore a required query distinction even for an exact-looking URL
If it fails these negatives, use a permitted Scripting Mock with an exact anchored regex only when supported and proven to exclude mismatches before interception, otherwise skip
A condition inside an already-triggered mock is not pre-interception selection
For saved IDs distinguish `matched` from effective `applies`; dry run does not execute code or prove HTTP behavior, and negative probes must not be sent
3. **Create disabled and inspect.** Require `enabled:false` and record the returned owned ID, current launch, intended content, match and gates
Require `get_rule` with `include_content` to compare complete safe body/code, headers, delay and phase/mock settings
Redaction or 256 KB truncation is not equality evidence: do not write it back, overwrite or activate; stop the dependent step without alternate CLI/GUI content readback
4. **Activate dependencies, then trigger.** Require finite `ttl_seconds` (1–604800 seconds), sized for the authorized window including retries, delays and cleanup; dependencies outlive the trigger
TTL is a crash backstop, not a one-use limit; re-enabling without TTL clears expiry and is forbidden for this lifecycle
Use the required `toggle_rules` schema for ordered dependency-first activation: validation precedes switching but switching is non-atomic, not a rollback guarantee
Missing required activation capability stops this step, without individual-toggle compatibility or manual timers
5. **Read activation before action.** Independently verify every ID, enabled state, expected `expires_at`, unchanged complete content, global and ancestor gates, and saved-ID applicability
Immediately before the single authorized native trigger re-check capture scope and competing clients/rules, preserving the applicable route admission from the main skill
Never awaken shared/foreign gates to fix a miss
Verify proxy HTTP status/headers/body/decoding/delay separately from browser UI, background and extra retries
6. **Trigger-first teardown.** On completion, expiry or failure, re-read each ID and verify ownership/content unchanged before disabling. Disable the trigger first and read back that it is OFF before disabling necessary dependencies; preserve dependencies while a trigger might still need them. Do not put trigger and necessary dependencies in a single disable batch: that would omit the intervening readback. Disable, do not delete. Never modify changed/foreign objects or shared gates as rollback. Read residue and expiry state even after automatic expiry; elapsed time is not verified cleanup. Verify recovery on traffic only if a further action is separately authorized.

If batch activation fails or outcome is unknown, do not reissue it or assume none/all switched. Use permitted per-ID reads to reconcile content, enabled/expiry and gate states. Do not trigger without known activation. Perform only verified own unchanged cleanup in trigger-first order and report partial/unknown state, remaining dependencies and client risk if trigger disable cannot be verified. A competitor discovered during testing invalidates the result: stop and use this same cleanup, without claiming the observed response proves the requested regression.

**Missing capability:** Stop the dependent step and report the missing method or field
No legacy admission, alternate readback, timer or broader permissions may replace required disabled creation, complete content verification, exact match tests, activation TTL or the required batch/wait operation

Cleanup is independent of browser attachment: on any failure, including lost Safari receipt/document binding, promptly disable and verify only owned unchanged rules in trigger-first order
Do not repeat the browser action or close a positional/unknown tab
Where separately permitted, verify the safe original response is restored and close only the confirmed owned tab; otherwise report residual rules, dependencies, tab and unverified recovery
Successful Safari capture does not prove every other application bypasses Proxyman

## Breakpoint Workflow

1. Use Breakpoint when explicitly requested; for automatic responses prefer Map Local for exact static capabilities and Scripting Mock for required dynamics/conditions/sequences or missing static fields. Confirm the requested phases and manual inspection versus an exact bounded response scenario. Under [bounded response consent](../SKILL.md#bounded-response-consent), the operator may be offline and future per-step pause IDs need no new approval; otherwise preserve immediate approval.
2. Inspect existing rules, global state, baseline pauses and current launch. Before unattended creation, prove an exclusive controlled route/client for the whole run or a rule predicate excluding others before interception, plus a working resolution route. A dedicated tab, PID, quiet baseline or post-pause filtering is not isolation. If proof is missing, do not create unattended pauses; unclear targets must not be paused at all.
3. Call `create_breakpoint` with a narrow URL and explicit method/subpath scope. Set `enable_request` and `enable_response` to the requested phases; do not rely on both defaulting on.
4. Verify the returned ID, all folder gates and global state; enable only under the operation contract, never merely because the test needs it.
5. Trigger fresh traffic only with permission to send it. Call `list_pending_breakpoints`; select the exact request or response item, checking method, URL and response `flow_id`.
6. Follow [Resolve One Paused Response](mcp-workflows.md#resolve-one-paused-response): revalidate one fresh owned response pause and its flow/client/launch at each authorized step, use its pause `id` (not rule/flow ID), and never `all: true`. Execute only specified edits; cancel only an explicitly authorized original; abort only when verified `breakpoint.abort_behavior` matches the requested effect. Do not improvise fallback actions.
7. Re-list pending items and inspect the resulting flow before advancing. Promptly disable and verify only the owned temporary rule after the last step, expiry or failure to prevent further pauses; never auto-delete. This does not resolve existing pauses. Rule creation alone is not completion.

If resolution tools are missing, stop and explain the supported route; headless has no window. On denial, timeout or unknown outcome, do not retry or bypass via GUI/another bridge, replay, bulk resolution or toggling the rule/tool to release the pause. Read permitted state and report unresolved IDs and waiting risk. Manual inspection waits for the user; all stricter installed/tool/host/provider approvals remain mandatory. Read `docs://automation/agent-control` for header replacement versus patches, phase-specific fields, and the multipart request-body restriction.

If the request never pauses, verify normal-proxy rather than Atlantis traffic, global/rule state, method, URL, subpaths, match mode, GraphQL operation, and that the request is new. Narrow an overbroad rule before asking the user to resume traffic.

## Map Local Workflows

### From A Captured Response

1. Confirm the flow ID is current and inspect its request plus response metadata/body preview. The app-side create operation reuses the full in-memory response even when MCP preview text is truncated.
2. Use `create_map_local_from_flow`. By default it reuses the flow URL, method, response headers/body/type, and GraphQL operation where available. For a temporary test, apply the lifecycle above: request disabled creation when supported, verify safe complete stored content and activate with TTL only after inspection. A truncated source preview alone does not verify the stored response.
3. Provide URL/method/subpath overrides only when the user wants a broader or different match. Pass an empty GraphQL operation only when intentionally clearing it.
4. Re-list and verify effective state; on separately authorized fresh traffic compare status, headers, body type/content and Debugging Tools metadata with the source flow.

### From Literal Content

1. Confirm exact status, Content-Type, body, safe response headers and delay. Do not silently treat arbitrary text as JSON. Static 429 JSON with synthetic `X-Challenge` and a fixed delay is Map Local work when those fields exist, not a reason to generate JavaScript.
2. Use `create_map_local` with explicit `response_body`, `status_code` and `content_type`. Discover `response_headers`, `response_delay_ms` (0–600000 ms) and `enabled:false` on the actual method. Apply the temporary lifecycle above rather than creating an active unverified response.
3. `response_headers` accepts extra response headers except `Content-Length`, `Transfer-Encoding` and `Content-Encoding` (case-insensitive). A supplied `Content-Type` must agree with `content_type`; do not provide conflicting values. Use synthetic nonsecret headers only within the authorized scenario; header support does not grant auth/sensitive-header permission.
4. On a patch-preserving `update_map_local`, omit unchanged fields: a body-only patch keeps status/type, extras and delay. Supplying `response_headers` replaces the extra-header set, not the content type; an empty set clears extras while retaining content type. Do not merge mentally or assume omitted headers inside a supplied set survive. Omission of the whole field preserves extras only under documented patch semantics.
5. If the current patch schema is absent, stop the dependent update; never reconstruct an older response or write masked/truncated content back
6. Read the exact saved response and state after the patch through `get_rule`
On separately authorized fresh traffic verify status, headers, body/type, client decoding and delay independently; stored delay is not measured end-to-end timing

Current MCP literal/captured-flow Map Local does not configure an arbitrary file or directory path
Independent explicitly selected current GUI/CLI file mapping may use its own documented operation and verified host-local path; this is not a substitute for absent required MCP content/match/TTL fields

## Map Remote Workflow

1. Inspect the source flow and record its current scheme, host, port, path, query, method, Host header, TLS details, and server destination.
2. Inspect existing Map Remote rules and global state to avoid an overlapping redirect.
3. Use `create_map_remote` with explicit `from_url` and `to_url`. Set method, `include_paths`, `preserve_host`, `preserve_original_url`, and GraphQL operation deliberately.
4. Default `preserve_host` to false unless the target upstream explicitly expects the original Host. Routing to one host while sending another Host can be intentional virtual-host behavior, but it can also cause rejection.
5. Re-list and confirm effective state; observe a fresh request only with separate send authority.
6. Inspect the flow's Debugging Tools/Map URL, final request URL and Host, connection destination, TLS/certificate details, and response.

Both current Map Remote create/update methods expose `preserve_original_url`, retaining the original captured/matching URL while routing to `to_url`
Creation defaults false and update omission preserves it; `preserve_host` separately retains the HTTP Host header
Missing required fields stops the dependent operation without old GUI/CLI compatibility or Host substitution

For HTTP-to-HTTPS, HTTPS-to-HTTP, or WebSocket mapping, confirm the live schema accepts the URL forms and verify the actual connection. A rule-list entry alone does not prove protocol, SNI, certificate, or WebSocket handshake success.

## Scripting Workflow

1. Read `docs://scripting/snippet-code` or use `write_scripting_rule` before generating non-trivial code.
2. Decide whether the script needs request, response, or both phases and whether it should be a Mock Response. Generate only the necessary handlers.
3. Use the canonical positional signatures:

   ```javascript
   async function onRequest(context, url, request) {
     return request;
   }

   async function onResponse(context, url, request, response) {
     return response;
   }
   ```

4. Keep `context` and `url` read-only. Mutate `request`/`response`, use fields from the live resource, and return the correct object on every normal path.
5. Match body changes to Content-Type: JSON/form objects, text strings, and binary `Uint8Array` are not interchangeable. Use `rawBody` for diagnosis, not as a writable replacement.
6. Call `create_scripting_rule` with explicit phase booleans, match scope, and Mock Response state. Fix validation errors rather than weakening the script contract.
7. Re-list the owned ID, compare exact content and phase/match/mock settings, all folder gates and global state. Observe separately authorized traffic and inspect matched tools, runtime body types, returns, prerequisites and available diagnostic facts before requesting help.

Require `get_rule` with `include_content` for own safe scripts and compare complete unmasked/untruncated content before activation or overwrite
Absent capability or incomplete content stops the dependent step; do not substitute CLI/GUI readback or infer code from list metadata
No MCP console-read guarantee exists; request only a minimal sanitized runtime error after permitted diagnostics

Successful creation or validation does not prove runtime data shapes, file availability, async results, addon compatibility, or intended upstream behavior. Verify on authorized traffic.

### Advanced Scripting Boundaries

- **Mock Response:** set the live `is_mock_response` field when the response must be synthesized without contacting upstream. Verify that behavior, not only the returned rule.
- **Async HTTP:** current public docs use `$http` on macOS and Axios on Windows/Linux. The inline request has a documented timeout and bypasses Proxyman/other debugging tools.
- **Files:** `bodyFilePath` and file APIs resolve on the Proxyman host. Confirm authorization and existence; MCP rule creation does not create the file.
- **Environment:** the user must grant script environment access in Proxyman. Never log or return secret environment values.
- **npm/addons:** MCP does not install packages. Proxyman runs JavaScriptCore, so Node built-ins/native modules and incompatible ESM-only packages are not supported merely because npm installed them.
- **WebSocket:** `async function onWebsocket(context, url, request, response, message)` is read-only after forwarding by default. Editing, dropping or sending requires `modify_websocket_messages: true`; read the resource for the exact contract and reconnect after adding the rule. Do not claim an existing connection uses the new hook.
- **Multipart/binary:** fetch current versioned docs before generating code and test the actual body type.

## Multi-Rule Interaction

Do not infer a fixed multi-rule chain from matching patterns or rule creation order. Map Local and Scripting Mock Response can avoid an upstream request; Map Remote chooses a different destination. Inspect the Debugging Tools summary and observable URL, headers, body and destination on fresh authorized traffic. When combining rules, verify a positive and nearby negative match before relying on the chain; do not promise undocumented ordering.

## Update, Disable, Delete, And Roll Back

- Use `list_rules` and the exact ID, with required `get_rule` safe content verification and the current Map Local patch update path
- Use `toggle_rule` or an eligible ordered `toggle_rules` group to preserve rules while testing them off. Apply the temporary lifecycle's TTL and trigger-first teardown, verifying individual, folder and global states separately.
- Record the original rule before update so rollback can restore its fields. Do not assume a second update with omitted fields restores defaults.
- Obtain immediate confirmation before `delete_rule`, pass the exact live `rule_type`, call it once, and verify absence.
- Clean up only own unchanged temporary changes, normally disable rather than delete; read back state even after an error. Do not overwrite changed/foreign objects or assume atomic rollback. Another cleanup test request needs separate send authority; report residual effects and unverified runtime explicitly.

## Failure Triage

| Symptom | Check first |
|---|---|
| Rule exists but does not match | Fresh flow, global/rule state, method, URL, subpaths, wildcard/regex, GraphQL operation, normal proxy versus Atlantis. |
| Wrong rule affects the flow | Debugging Tools order, overlapping patterns, selection priority, and whether Map Remote changed the URL used by later matching. |
| Map Local returns defaults | Literal update field group, Content-Type/body, or stale captured-flow ID. |
| Map Remote returns TLS/host error | Destination scheme/port, Host preservation, connected IP, SNI/certificate, upstream availability. |
| Script validates but does nothing | Enabled phase, return path, runtime body type, Scripting console, Mock Response state, file/env/addon prerequisite. |
| Breakpoint rule created but task is unfinished | Verify global/rule state and a separately authorized fresh flow; resolve only the approved current owned pause, stop on missing capability without another bridge, and preserve manual holds and denial/unknown restrictions |
