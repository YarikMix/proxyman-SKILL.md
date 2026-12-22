# Proxyman MCP Workflows

Use the connected tool schemas for inputs and the main skill's operation/consent contract for every step below, including **Before Any App Access** before discovery or the first app-needing operation. “Generate,” “test,” or “verify” never grants send authority or shared-tool activation. These workflows define sequencing, evidence, and rollback; report configuration-only success when runtime traffic is not authorized.

## Inspect A Feature Or Regression

1. Read `get_proxy_status`.
2. Define the expected endpoint, client, method, behavior, and time window.
3. Use `get_flows` for recent host/method/status narrowing or `filter_flows` for header/body/client criteria.
4. Inspect representative `flow_id` values with `get_flow_detail`.
5. Compare request order, status, timing, payload, client metadata, and matched debugging tools.
6. Report passed, suspicious, failed, or inconclusive. State missing capture or truncated previews explicitly.

## Observe One Authorized Trigger

Observation is not send permission. Use this after the [temporary rule lifecycle](request-response-rules.md#temporary-rule-lifecycle) has verified activation, or for another separately authorized native action. Keep the existing send and no-retry contracts.

1. Confirm current `launch_id`, live source, recording and expected client route. Record a pre-action `after_id` boundary from the current source; retain both identities with the precise target method/URL/query/client and time window. Never use an imported archive as current live evidence.
2. If present, discover `wait_for_flow` filters and completion/continuation schema. Its bounded wait is 0–120000 ms; choose a timeout within the approved run and TTL window, not an unbounded loop. Use the narrow supported filters and validate remaining exact criteria from returned detail. Do not assume a wait filter binds to a browser tab or isolates matching rules.
3. Either arm a wait before the action using a supported concurrent execution path, or call it immediately after the action with the **pre-action** launch/boundary. Do not block the action behind a wait that requires that action to complete. Never start with a post-action latest-ID cursor that could skip the very flow sought. Perform the authorized action once; a missing capture does not authorize another send.
4. Interpret the returned status, not merely call success. A completed match still needs detail/source/rule/HTTP verification. `pending` is not a completed response: retain the returned flow/continuation and inspect or continue only as the live schema supports within the same bounded window. `timeout` means no completed match was established within that wait, not proof the client did nothing. `recording_off` means missing capture evidence, not permission to enable recording. `cursor_reset` invalidates the old boundary/identity: reject stale IDs, safely rediscover current launch/source and report the resulting coverage gap. Do not silently relabel reset data as “new since trigger.”
5. A terminal wait status ends that wait, not the test's evidence obligations. Use only supported continuations and permitted detail/list reads to reconcile an in-flight response or unknown observation; never repeat the action. Stop on changed launch/route/source or a matching competitor and clean up the owned unchanged rules. Report incomplete evidence honestly.
6. One returned flow is not all flows. Independently paginate the bounded target window with `get_flows`/`filter_flows` and launch-bound cursors to inspect background/retries and unexpected matches. Verify actual response source, status/headers/body/type/delay and UI behavior separately. Restoration and absence of residual rules require separate reads, not the wait result.

If `wait_for_flow` is absent, use bounded current-source list/filter/detail observation with the same pre-action launch/cursor boundary and no resend. Missing wait or batch switching does not by itself remove safe temporary-rule admission. Missing disabled creation or activation TTL does; use the stricter legacy admission in the rule reference.

## Diagnose Missing Traffic

1. Call `answer_setup_question` with the exact target and symptom.
2. Check recording/port with `get_proxy_status`.
3. Check trust with `get_certificate_status` and host coverage with `get_ssl_proxying_list`.
4. Verify target routing separately from trust.
5. For localhost, use explicit proxying or Reverse Proxy.
6. For iOS plus VPN, evaluate Atlantis.
7. Before automation/injection, explain changes and obtain consent.
8. Generate a known request, find it by host/client, and inspect detail.

## Create A Rule From Traffic

For Breakpoint, Map Local, Map Remote, or Scripting, follow the deeper matching, interface-boundary, composition, and failure guidance in [request and response rules](request-response-rules.md). For temporary substitutions use its disabled-create/readback/TTL lifecycle; the steps below do not authorize immediate active creation or a send.

1. Find and inspect the target flow.
2. Choose the narrowest matching URL, method, paths, and optional GraphQL operation.
3. For a captured response mock, prefer `create_map_local_from_flow`.
4. For literal custom content, use `create_map_local` with explicit response fields.
5. For redirect, blocking, visibility, throttling, DNS, or scripting, use the dedicated create tool.
6. Verify the returned ID through its inventory and confirm global feature state.
7. Test a new request and inspect `matched_tools` in detail.

## Update, Toggle, Or Delete A Rule

1. List the correct family; Reverse Proxy has a separate list.
2. Select the exact returned ID and confirm ambiguous names with the user.
3. For update, send only documented patch fields. Discover the Map Local method: patch preserves omissions; legacy response rebuilding needs verified body/status/type together and preservation of supported extras/delay. Follow the [literal update paths](request-response-rules.md#from-literal-content).
4. For toggle, preserve the rule and verify its enabled, expiry, folder and global states. For temporary substitutions follow the rule lifecycle's finite TTL, dependency-first activation, non-atomic batch reconciliation and trigger-first readback/teardown.
5. For delete, obtain immediate confirmation, delete once, and verify it is absent.

Typical `rule_type` values include `breakpoint`, `maplocal`, `mapremote`, `blacklist`, `scripting`, `whitelist`, `reverse_proxy`, `network_condition`, and `dns_spoofing`. Use the live schema for the current enum.

## Apply A Network Condition

1. Read `list_network_conditions` and record feature state, existing rules, and the active condition.
2. Choose the narrowest URL scope unless the user explicitly requested system-wide throttling.
3. Use a profile from the live schema. Do not invent custom bandwidth, latency, or loss fields when only presets are exposed.
4. Create or update by exact ID. Only one condition can be active in the reviewed behavior.
5. Generate several comparable requests and verify both listed state and observed timing/behavior.
6. Restore the prior active condition or disable/delete the test condition according to the requested cleanup; confirm before deletion.

## Write A Scripting Rule

Use [request and response rules](request-response-rules.md#scripting-workflow) for Mock Response, body types, advanced runtime boundaries, interaction with other rules, and runtime verification.

1. Read `docs://scripting/snippet-code` or use the `write_scripting_rule` prompt.
2. Use only the necessary canonical handlers:
   - `async function onRequest(context, url, request)` ending in `return request;`
   - `async function onResponse(context, url, request, response)` ending in `return response;`
3. Treat headers as mutable key-value objects; use documented request/response fields.
4. Avoid one-argument handlers: the first positional argument is `context`.
5. Create/update and fix the app's validation error rather than weakening the script.
6. Verify inventory and a matched flow.

## Compose, Edit & Repeat, And Replay HTTP

Use `repeat_flows` for Repeat or `create_compose_http_from_flow` for an editable draft. Preparing a draft does not send it. Apply the main skill's exact one-safe-send exception; otherwise without fresh exact send approval stop after inspection/preparation, especially for checkout, payment, account changes or other non-idempotent requests. Explain destination, method, count and side effects before approval.

1. Create a blank draft or seed from a confirmed flow.
2. Read it back before edits.
3. Update using the live schema for method, URL, header objects, and UTF-8 body text.
4. Only after send approval, call `send_compose_http` and inspect the returned captured flow.
5. Compare response with the expected behavior.
6. Delete unused drafts only with confirmation.

`QUERY` can carry `body_text`. HTTP Compose does not send WebSocket URLs.

For Repeat, pass confirmed current IDs (max 20), inspect source/new flow IDs and compare with `diff_flows`. Requests run sequentially for at most 150 seconds per call. Report sent, sent without capture, skipped, not sent and unknown separately; never automatically retry even explicitly not-sent items. WebSocket requests are skipped. A timeout may follow upstream completion; use permitted reads, not replay.

## Resolve One Paused Response

1. Discover `list_pending_breakpoints` and `resolve_breakpoint`; read `list_tool_status`, rule inventory and relevant settings, including `breakpoint.abort_behavior`. Rules pause only while the Breakpoint tool is on; pending items may remain when `breakpoint_tool_enabled: false`. Before creating a rule, record baseline pauses, current launch and rule/tool state, and prove isolation and completion capability under [bounded response consent](../SKILL.md#bounded-response-consent).
2. Before every step, re-list pending items. For bounded consent, select one fresh owned `phase: "response"` pause by verified read-only GET, exact origin/path/query, client, captured `flow_id`, current launch, expected step and unexpired run. Otherwise identify the exact current target for immediate approval. Correlate available flow/list/detail evidence for client and launch; do not assume the pending schema contains those fields. Use the returned pause `id`, never a flow or rule ID. Never consume a step for stale, foreign or mismatched items; stop on extra owned pauses or ambiguity and leave clearly distinct unrelated pauses untouched.
3. Match the exact authorized outcome: `execute` forwards only approved response edits; `cancel` forwards the original only when explicitly requested; `abort` is allowed only when verified `breakpoint.abort_behavior` matches the requested effect (connection drop versus 503/429). Do not substitute cancel, abort or another effect. To replace a response without forwarding the original, use execute with edits.
4. With a valid bounded scenario, advance consent covers this verified ID and future per-step IDs; the operator may be offline and no repeated ID approval is needed. Otherwise obtain immediate explicit approval for this exact ID, phase, action and values, only if the target/action is permissible. Manual inspection holds must wait. Missing evidence, expired consent, changed target, sensitive cases or unspecified actions never permit automatic resolution.
5. Call once with one `id`, omitting `all`; never bulk-resolve. Edits require `action: "execute"`. `headers` replaces all headers; `set_headers`/`remove_headers` patch by name. Request URL/method and response `status_code` are phase-specific; multipart request bodies cannot be edited. Invalid edits change nothing. Do not change the request or authorization/sensitive headers under this exception.
6. Re-list pending items and inspect the corresponding resulting flow before advancing the step. Verify only the target resolved and the intended response effect occurred; rediscover new flows where execution creates them. A created rule or successful call alone is not completion.
7. Promptly disable the verified owned temporary rule after the last step, expiry or failure, and read back its disabled state to prevent more pauses. Never auto-delete, disable shared/global state as cleanup, or claim this resolves an existing pause.

On denial, timeout, unknown outcome or missing capability, stop without retry, replay, another bridge or tool/rule toggling to release the affected pause. Read state through permitted tools; report any unresolved ID, uncertainty and client-wait risk. A supported exact GUI route may be used only when separately permitted, never to bypass denial; headless has no breakpoint window. Preserve provider approvals and stricter installed/tool/host policy.

## Page, Rediscover, And Select A Source

- For all matches, use `order: "oldest"`, `after_id: "0"`, then returned `next_after_id` plus `launch_id` while `has_more`; narrow with client/PID, host, method and request-start `since`/`until`. Protocol constraints are ANDed outside advanced filter expressions.
- After relaunch, numeric IDs restart at 1. Reject an old ID/cursor even if the number exists again. Rediscover using URL, method, client, timing and payload evidence, inspect detail, and retain the new launch identity. Prior traffic may be gone unless saved or imported.
- `export_flows` has no 500-flow cap and accepts criteria directly, all ANDed. With no criteria it exports the whole session. A stale export launch cursor resets to the first flow and returns `cursor_reset: true`: do not label that output “only new flows.” Bulk row mutations instead reject stale `launch_id` without changes.
- No export matches means `flow_count: 0` and no file. Re-export `in_flight_flow_ids` once their responses finish. Exported original traffic is not MCP-redacted; approve scope and destination first.
- GUI `get_flow_filter`/`set_flow_filter` affect only the selected tab's view; API queries ignore them. Bulk criteria search the whole session, not filtered rows. Pass explicit IDs instead of relying on GUI selection; headless has no selection.
- `delete_flows` requires IDs or criteria, never implicit selection; max 500, removes from all folders and closes connections, but preserves Saved requests. `annotate_flows` caps at 500; save/pin at 100. Too many matches is an error with no changes. Confirm destructive scope first.
- `open_session_file` supports session/log/HAR/Charles files. In GUI, session placement can be a new/current tab; logs/HAR join the current sidebar. Headless, placement is ignored and the file becomes the single MCP source, replacing a prior file while live recording continues. `close_session_file` returns to live traffic only headless; with a window switch/close tabs. Do not confuse imported data with a new live request.

## Rule Folders, Backups, And Presentation

- Discover folders with `list_rule_folders` for `maplocal`, `mapremote`, `breakpoint` or `scripting`, including empty/nested folders. Create/rename by returned identity. A folder toggle gates its contents without changing individual rule flags or the global tool switch; verify all three levels.
- `delete_rule_folder` on a nonempty folder requires an explicit mode: `keep_rules` promotes contents to the parent; `delete_rules` deletes the whole subtree. Confirm exact folder, descendants and mode; never infer deletion permission from a request to organize rules.
- `export_rules` backs up all tool families; `import_rules` `append` preserves existing rules, `override` replaces all families. Approve backup path/data scope, create and verify a restorable copy before immediate exact override approval; do not export automatically for an inspection.
- `annotate_flows` supports comment, color or strikethrough (one style at a time). `pin_flows` pins domains; `save_flows` persists requests. These are mutations, not diagnostic reads.
- `get_flow_as` returns redacted text when MCP redaction is on; `query_flow_body` runs jq over JSON (max 100 results); `diff_flows` compares raw requests/responses and flags `approximate` for very large changed blocks. Treat truncation/approximation as a limitation.
- `save_flow_body`, `save_session` and `export_rules` never overwrite. Paths must be new files or folders within supported home (not Library), temporary, Shared or Volumes locations; no hidden components, resolving symlinks. Approve sensitive writes.
- Custom columns and previewer tabs have dedicated list/update tools; presentation changes do not alter API filtering.

## Inspect WebSocket

1. List sessions and select by returned flow ID.
2. Read messages with direction `all`, `client`, or `server` and choose whether to include ping/pong and payload preview.
3. Correlate direction, opcode/type, ordering, timing, and truncation.
4. Close only when it is an active Compose-created session and the user confirms.

## Configure SSL Proxying

1. Read certificate status and the existing SSL list.
2. Choose the narrowest exact host or wildcard such as `*.example.com`.
3. Explain that enabling interception changes HTTPS handling for matching traffic.
4. Apply the exact requested action.
5. Verify the same pattern in `get_ssl_proxying_list` and inspect a new HTTPS flow.
6. Roll back using the exact same pattern.

## Configure External Proxy

1. Inspect only sanitized nonsecret External Proxy state; do not call a read that would return credentials.
2. Identify exactly one kind: HTTP, HTTPS, SOCKS, or PAC, and the authorized routing/interruption scope.
3. Never request, receive or pass proxy passwords through agent tools, even with approval. User entry must stay in a supported native prompt outside agent observation, not screenshots, clipboard, shell arguments or config reads.
4. Agent configuration may update nonsecret fields only when the supported operation provably preserves existing credentials without returning them. Omitted fields are not reliably preserved; if that guarantee is absent, let the user complete the native configuration privately rather than constructing a credential-bearing complete payload.
5. Verify sanitized nonsecret state. Observe an outbound flow only when separately authorized; configuration is not send permission.
6. Restore only owned unchanged temporary nonsecret settings through a credential-preserving supported operation; otherwise use the user-private native route. Never read or replay a stored password to roll back.

## Reverse Proxy For Localhost Or Inbound Capture

1. Read existing reverse proxies and choose an unused local listener.
2. Confirm local port, remote host/port, protocol, and whether TLS is involved from the live schema/docs.
3. Decide whether to preserve Host. A mismatched preserved Host can be rejected by the upstream.
4. Create the entry and verify its ID/state.
5. Point the client at the local listener and produce a known request.
6. Inspect the captured flow and confirm the intended upstream/TLS behavior.
7. Disable/delete the entry only according to the user's requested cleanup.

## Export Or Generate A Reproduction

- cURL/code: confirm one flow, then use `export_flow_curl` or `generate_code`. Review redaction before sharing.
- HAR/Proxyman log: confirm selection, format, and explicit destination. Warn that original data on disk is not MCP-redacted. Verify the file.
- Generated code is a starting representation; it may need local secret injection and environment-specific TLS/proxy setup.

## Guided Setup And Injection

1. Discover workflows and read the matching built-in resource.
2. Confirm the target app/device/profile and prerequisites.
3. Explain processes/settings that will be launched, restarted, injected, or modified.
4. Obtain consent, run once, and surface any visible OS permission prompt.
5. Verify with a target-generated request and client metadata.
6. Use the documented revert workflow where one exists.

Android Google Play emulator Magisk automation has additional consent and rollback requirements in the HTTPS capture skill.
