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

If the user asks for a local file/directory, Breakpoint template, npm installation, environment permission, or an option absent from the live schema, route to the exact GUI operation or supported version-matched CLI instead of approximating it. Discover pause resolution tools before deciding whether MCP can finish a paused message.

## Establish State Before Any Mutation

1. Call `get_version`, `get_proxy_status`, `list_tool_status`, and `list_rules` for the relevant family.
2. Locate and inspect a representative flow with `get_flows`/`filter_flows` and `get_flow_detail` where one exists.
3. Record current launch, exact URL/method/client, GraphQL operation, existing matched tools, global state, rule ownership/content and all ancestor folder gates. Inspect dormant competing matches before any auto-enable; never awaken foreign rules or enable shared folders just to test.
4. Apply the main skill's [exact temporary response test admission](../SKILL.md#exact-temporary-response-tests): confirmed dedicated route without matching competitors can suffice without a marker when disabled creation, complete safe readback and automatic TTL exist. For actual pauses retain the stricter Breakpoint contract. A synthetic fixed 503 needs no interactive pause.
5. Read back the returned ID, compare exact response/script content and effective rule/folder/tool state. Use `get_rule` when available as described below. Stored, active and observed are separate facts.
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

Apply this to exact temporary substitutions admitted by the main skill. It does not relax unattended Breakpoint consent or the independent isolation required by an explicit upstream prohibition. Discover fields on each create/update/toggle method. Stable 26.7.0/260700 and the Rule Automation beta can have the same version; partial schemas are possible. Neither PRO, working HTTPS nor CLI availability proves MCP fields. Absence permits an authorized equivalent path, not installation/trust/routing changes; denial or unknown outcome never permits a retry/bypass.

1. **Plan the window and match.** Verify current launch/live source/recording/route, own harmless decrypted target-origin flow, method, exact URL/query, background and retries. Inspect active and dormant overlaps, all ancestor folders and global tools. Do not broaden scope to evade a missing field. Nonmatching traffic is harmless regardless of client; an indistinguishable competitor must be excluded before interception or the dependent case skipped. Do not read unrelated tabs/bodies or demand exhaustive client inventory.
2. **Dry-run without sending.** When available, `test_rule_match` accepts 1–50 samples. Use the live candidate-pattern form before creation and saved-ID form afterward where supported; cover the target and neighboring method, path and query misses. A candidate match checks a predicate, not isolation. For a saved rule, distinguish `matched` (pattern) from `applies` (effective rule/folder/tool gates); a disabled rule or OFF parent can match but not apply. It does not execute a script or prove the resulting HTTP response. If absent, narrowly compare the exact supported matcher and inventory; do not send negative requests just to test a miss.
3. **Create disabled and inspect.** Use `enabled:false` on each owned create method only when exposed. Record returned ID, intended safe content and settings, ownership, gates and current launch. Use `get_rule` with `include_content` for own safe response/script data; check metadata, full body/code, headers, delay, match and phase/mock settings against the intended artifact. Content may be redacted or truncated at 256 KB. Masked/truncated content is not equality evidence: never write it back, overwrite on that basis, or activate an unverified rule. Seek a permitted complete safe readback; otherwise skip the dependent case. Without get_rule use an available permitted narrow readback, not a claimed full-content guarantee from list metadata.
4. **Activate dependencies, then trigger.** Use finite `ttl_seconds` in the live enabling schema: 1–604800 seconds, sized for the actual window plus retries, delays and cleanup. Dependencies must outlive the trigger. TTL is a crash backstop, not a one-use limit; do not extend it implicitly. Re-enabling without TTL clears the expiry; never do that accidentally. Prefer `toggle_rules` for an eligible safe group when present: all entries are validated before switching, then applied in supplied order, non-atomically. Validation is not a transaction/rollback guarantee. Without batch, use individual `toggle_rule` calls in the same safe order.
5. **Read activation before action.** Independently read every ID, enabled state, expected `expires_at`, unchanged complete content, global and ancestor gates; re-test saved-ID applicability. A matching pattern in an OFF folder is not an effective response. Never awaken foreign rules or turn on shared gates to fix it. Only after verified activation establish the observation boundary and perform the authorized trigger. Check actual source/matched tools, HTTP status/headers/body/decoding/delay, UI, background and extra retries separately.
6. **Trigger-first teardown.** On completion, expiry or failure, re-read each ID and verify ownership/content unchanged before disabling. Disable the trigger first and read back that it is OFF before disabling necessary dependencies; preserve dependencies while a trigger might still need them. Do not put trigger and necessary dependencies in a single disable batch: that would omit the intervening readback. Disable, do not delete. Never modify changed/foreign objects or shared gates as rollback. Read residue and expiry state even after automatic expiry; elapsed time is not verified cleanup. Verify recovery on traffic only if a further action is separately authorized.

If batch activation fails or outcome is unknown, do not reissue it or assume none/all switched. Use permitted per-ID reads to reconcile content, enabled/expiry and gate states. Do not trigger without known activation. Perform only verified own unchanged cleanup in trigger-first order and report partial/unknown state, remaining dependencies and client risk if trigger disable cannot be verified. A competitor discovered during testing invalidates the result: stop and use this same cleanup, without claiming the observed response proves the requested regression.

**Legacy admission:** If disabled creation or automatic TTL is unavailable on a required method, relaxed no-marker admission is unavailable. Use the old exclusive controlled route or a discriminator excluding other requests before interception, a finite test window and verified disable/cleanup. A manual timer does not supply missing TTL for relaxed admission. If the old conditions cannot be established, skip only the dependent case. Missing `test_rule_match`, `get_rule`, batch or wait methods allows permitted equivalent narrow verification/observation, not unverified activation or broader permissions.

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
5. On the legacy response-rebuild update, send verified `response_body`, `status_code` and `content_type` together when changing response content; otherwise omitted fields can fall back to defaults. Preserve supported extra headers/delay explicitly if that method rebuilds them. Matching-only updates may omit response fields where documented. Never copy redacted/truncated content back as a complete payload.
6. Read the exact saved response and state after either update path. On separately authorized fresh traffic verify status, headers, body/type, client decoding and delay independently; a stored delay is not a measured end-to-end timing guarantee.

The reviewed MCP does not configure a local file or directory path. If the user needs file/directory mapping, use current GUI guidance or `proxyman-cli rules map-local` help and verify that the path exists on the Proxyman host.

## Map Remote Workflow

1. Inspect the source flow and record its current scheme, host, port, path, query, method, Host header, TLS details, and server destination.
2. Inspect existing Map Remote rules and global state to avoid an overlapping redirect.
3. Use `create_map_remote` with explicit `from_url` and `to_url`. Set method, `include_paths`, `preserve_host`, `preserve_original_url`, and GraphQL operation deliberately.
4. Default `preserve_host` to false unless the target upstream explicitly expects the original Host. Routing to one host while sending another Host can be intentional virtual-host behavior, but it can also cause rejection.
5. Re-list and confirm effective state; observe a fresh request only with separate send authority.
6. Inspect the flow's Debugging Tools/Map URL, final request URL and Host, connection destination, TLS/certificate details, and response.

Both `create_map_remote` and `update_map_remote` expose `preserve_original_url`. Set it to true to retain the original URL in captured flows and subsequent rule matching while routing traffic to `to_url`. It defaults to false on creation; omit it on update to preserve the current setting. `preserve_host` separately retains the original HTTP Host header and does not substitute for URL preservation. Discover both fields in the connected schema; if `preserve_original_url` is absent, use the exact supported GUI option or consult version-matched CLI help instead of approximating the requested behavior.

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

If `get_rule` is present, use `include_content` for this owned safe script and verify complete content under the temporary lifecycle; redaction or 256 KB truncation is not a successful comparison. Otherwise, if list output is metadata-only, use a permitted current get/readback route. Installed macOS 26.7 / CLI 1.11 leaf help confirms `rules scripting get <id> --json`; execute through the authorized host shell for only this current owned ID, without another question for the harmless read. Discover installed leaf help first; MCP help itself does not execute. Compare code locally, do not dump raw script or secrets. No MCP console-read or unconditional full-content readback guarantee exists. If remaining evidence is unavailable, request only the minimal sanitized runtime error, not operator diagnosis that permitted reads can perform.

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

- Use `list_rules` and the exact ID, with `get_rule` safe content readback when available. Follow the discovered patch or legacy Map Local update path above.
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
| Breakpoint rule created but task is unfinished | Check global/rule state, trigger authorized traffic, list pending items and resolve only the approved target; use only a permitted exact equivalent if capability is absent, never on denial/unknown outcome; manual holds wait. |
