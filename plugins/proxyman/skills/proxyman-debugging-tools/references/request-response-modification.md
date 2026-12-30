# Breakpoint, Map Local, Map Remote, And Scripting

This reference covers Proxyman's four main request/response modification tools. Re-fetch the current official pages before giving version-sensitive GUI steps:

- [Breakpoint](https://proxyman.com/docs/advanced-features/breakpoint)
- [HTTP Message Templates](https://proxyman.com/docs/advanced-features/breakpoint-templates)
- [Map Local file](https://proxyman.com/docs/advanced-features/map-local)
- [Map Local directory](https://proxyman.com/docs/advanced-features/map-local-directory)
- [Map Remote](https://proxyman.com/docs/advanced-features/map-remote)
- [Scripting](https://proxyman.com/docs/scripting/script)
- [Scripting snippets](https://proxyman.com/docs/scripting/snippet-code)

## Choose The Smallest Tool

| Goal | Prefer | Reason |
|---|---|---|
| Pause one request or response and edit it manually | Breakpoint | The user decides what to send while the flow is paused. |
| Return a fixed response, captured response, file, or directory tree | Map Local | The matched request can be answered locally without waiting for the upstream. |
| Send the original request to another server | Map Remote | The method/body can stay intact while selected URL components change. |
| Apply conditional logic, transform structured data, keep state, or return a dynamic/sequenced mock | Scripting | Use Mock Response for synthesized results; static responses belong to Map Local when its fields suffice. |

Do not reach for Scripting merely because it can imitate the other tools. Prefer the declarative tool when it completely describes the behavior; it is easier to inspect, disable, and explain.

## Shared Prerequisites And Matching

Apply the main skill's explanation/operation contract throughout: a guide is not execution authority. Each “send,” “resend,” positive or negative test below requires separate send authority and a safe controlled target; no negative production probe. Inspect global tools, all ancestor folders and dormant matches before activation or Scripting auto-enable; do not awaken foreign behavior. Stored, effective and runtime results are distinct. Clean up only own unchanged temporary changes, normally disable rather than delete, and verify even after errors.

For temporary substitutions use the authoritative route admission in `proxyman-traffic-debugging`: dedicated Chrome-only and simultaneous sources have different gates
Retain disabled creation, complete safe `get_rule` content, positive/negative `test_rule_match`, finite activation TTL and required batch/wait capabilities
Missing required capability stops the dependent step, even on an exclusive route; do not invent CLI parity or rescue it through GUI/MCP, manual timers or broader routing
Preserve explicit interface requirements and all send, shared-state, trust, export and destructive approvals

1. Confirm Proxyman captures the target traffic. For HTTPS body/header changes, confirm the target host is decrypted through SSL Proxying.
2. Use the normal proxy path. Atlantis traffic is inspection-oriented and these debugging tools do not modify it.
3. Start from a representative captured flow when possible so the URL, method, response type, and GraphQL operation are known.
4. Scope the rule by URL, method, subpaths, wildcard/regex mode, and optional GraphQL operation. Use the narrowest rule that exercises the intended case.
5. Verify individual, global and every ancestor-folder gate. A matching pattern is not effective applicability, and a newly created rule is not proof that its response will apply. Do not awaken foreign/shared gates to fix a miss.
6. Observe a fresh separately authorized request. Rules are not retroactive to an already completed flow; match tests need no negative send.
7. In the new flow, inspect **Summary > Debugging Tools** and the final request/response. Do not infer a match from the rule list alone.

Default subpath behavior differs across rule types and interfaces. Read the live MCP schema or installed CLI help and set it explicitly whenever matching scope matters.

## Breakpoint

Use Breakpoint for an interactive, one-off decision. It can pause the request, response, or both and lets the user change URL components, method, query/form values, authorization/cookie headers, general headers, body, or response status before continuing.

### GUI Workflow

1. Select a captured request and choose **Tools > Breakpoint** from its context menu.
2. Review the prefilled matching rule and choose request, response, or both.
3. Narrow the method, subpath behavior, wildcard/regex pattern, or GraphQL operation if needed.
4. Add and enable the rule, then resend the request.
5. In the breakpoint window, edit the structured fields or use the Raw tab where supported.
6. Choose the correct action:
   - **Execute** sends the edited request/response.
   - **Cancel** discards the breakpoint edit and continues the request/response.
   - **Abort** drops the connection or returns the configured error; inspect the current abort behavior instead of assuming 503.
7. Inspect the completed flow and its Debugging Tools summary.

Current official documentation exposes Raw HTTP Message editing on macOS 6.12.0 or later. Breakpoint templates are GUI-managed reusable request method/URL/header or response status/header presets; do not imply MCP/CLI template parity.

### Interface Boundary

MCP supports rule CRUD plus paused messages in macOS 26.7.0. Check `list_tool_status` and enable the Breakpoint tool with `toggle_tool` only when authorized: an enabled rule alone does not pause traffic while the tool is off. Use `list_pending_breakpoints`, then `resolve_breakpoint` on the exact returned `id` with `action: execute|cancel|abort`. Execute can edit request URL/method, response status, headers and body; multipart/form-data request bodies cannot be edited. `cancel` sends the original, not a network cancellation. Never bulk-resolve. Apply the current traffic-debugging bounded response-only consent contract when accessible, including pre-interception isolation, fresh owned response/current flow/client/launch, exact step/action/edits and expiry; otherwise preserve strict immediate exact approval. Manual inspection holds wait. Inspect the completed flow and report unresolved pauses/wait risk; do not resolve foreign items to clear a queue.

If required resolution capability is unavailable, stop the dependent step without GUI/CLI compatibility
On denial, timeout or unknown completion do not retry, replay, cancel as fallback or toggle to release a pause
Read permitted state, promptly disable verified own unchanged temporary rules to prevent further pauses and report unresolved waits; CLI CRUD is not Execute

### Troubleshooting

- No pause: verify a fresh request, global Breakpoint state, individual rule state, method, URL/subpaths, regex/wildcard syntax, GraphQL operation, and normal-proxy rather than Atlantis capture.
- Too many pauses: narrow the host/path/method before continuing; a broad breakpoint can stall unrelated traffic.
- Wrong edit surface: request URL/method/query changes belong to the request breakpoint; status changes belong to the response breakpoint.
- Repeated pause after testing: disable and verify only own unchanged temporary rule, never a shared global feature or foreign rule. Disabling is not resolution; report outstanding pauses.

## Map Local

Use Map Local when the expected result is a local response rather than a request to another upstream.

### Choose The Response Source

- **Captured response:** fastest way to reproduce a real response with its headers and body type.
- **Literal HTTP response:** explicit status, safe headers/content type, body and supported per-response delay. Prefer it for static 429 + synthetic X-Challenge and static dependencies rather than generating a script.
- **Local file:** text, JSON, binary, and image files are supported by the GUI.
- **Directory:** maps subpaths into a selected directory. If the resolved file does not exist, Proxyman falls back to the real server.
- **`<FILE_URL>` body:** keeps status and headers in the HTTP message while loading the body from a file. Set the correct Content-Type.

### GUI Workflow

1. Start from a flow that already has a response and choose **Tools > Map Local**.
2. Decide whether to keep the generated HTTP response, select a local file, or configure directory mapping.
3. Review status, headers, Content-Type, body/file, method, matching mode, subpaths, and GraphQL scope.
4. For temporary tests apply the common admission before creating/enabling; use disabled creation when supported by the permitted interface. Observe only an authorized fresh request, never an implicit resend.
5. Verify the returned status, headers, body type/content, measured delay when requested, and Debugging Tools summary.

For directory rules, test one file that exists and one that does not. Confirm the existing file resolves under the intended directory and the missing file deliberately falls through to the real server. Regex directory rules need a capture group that identifies the relative path.

### Interface Boundary

Current #2840 MCP creates literal or captured-flow responses, not arbitrary local file/directory rules
Discover the required response headers, delay and disabled-create fields; missing required capability stops the step
Independent CLI file mappings retain their own installed leaf-help contract without inferred MCP parity

Keep header constraints from the current literal-response patch contract: no Content-Length, Transfer-Encoding or Content-Encoding; Content-Type agrees with `content_type`
Supplied `response_headers` replaces extras; omission preserves the field under the current schema
Absent patch capability stops the update; never reconstruct from masked/truncated content

Local paths resolve on the computer running Proxyman, not on a remote MCP client. Confirm the file exists, is readable, and is approved before using it. Do not expose private repository files or secret-bearing fixtures accidentally.

### Troubleshooting

- Wrong/default body after update: verify the current patch, saved content, headers and delay without a legacy response-rebuild path
- Wrong client decoding: verify Content-Type matches JSON, text, image, or binary content.
- Directory unexpectedly reaches upstream: inspect the resolved relative path, wildcard/regex capture, filename case, and file existence.
- Rule listed but response unchanged: verify global, individual and ancestor-folder state, method/path/query, complete safe content and a fresh flow. Pattern matched does not mean applies, and a rule miss on already decrypted traffic is not a trust failure.

## Map Remote

Use Map Remote when the request should reach another server. It can change protocol, host, port, path, or query; an empty destination component in the GUI preserves that component from the original request.

### GUI Workflow

1. Select a representative request and choose **Tools > Map Remote**.
2. Review the source URL, method, matching mode, subpath behavior, and optional GraphQL operation.
3. Set only the destination components that should change. Leave a GUI component empty when the current docs say it should remain unchanged.
4. Decide Host-header behavior deliberately. By default Proxyman changes Host to the mapped host. Preserve the original Host only when the upstream expects it.
5. Add and enable the rule, then send a fresh request.
6. Inspect **Summary > Debugging Tools > Map URL**, the final destination, Host header, connection/TLS information, and response.

Map Remote supports HTTP to HTTPS, HTTPS to HTTP, and current documented WebSocket mappings. A protocol change can also change the default port and TLS expectations, so verify the actual connection rather than only the displayed URL.

### Interface Boundary

Discover `create_map_remote` and `update_map_remote`. Both expose `preserve_original_url` in macOS 26.7.0, alongside `from_url`, `to_url`, matching scope and `preserve_host`. Original-URL preservation defaults to false on create; omit it on update to keep the current value. Do not confuse:

- **`preserve_host`:** keep the original HTTP Host header while routing to another server.
- **`preserve_original_url`:** keep the original URL in captured flows and subsequent rule matching while traffic still routes to `to_url`.

For the selected current MCP Map Remote route set `preserve_original_url:true` only when the required schema supports it, keeping `preserve_host` independent
Missing required fields stops that dependent step without GUI/CLI substitution; do not use Host preservation as an approximation
Independent current-version GUI/CLI mapping remains a separate explicitly selected operation

If a required behavior cannot be represented by the selected live MCP schema, stop the dependent step with the exact limitation without GUI/CLI compatibility

### Troubleshooting

- Upstream rejects the request: compare mapped protocol/host/port, TLS, SNI/certificate behavior, and Host header.
- Only the exact path maps: review Include subpaths and source matching.
- Path/query unexpectedly changes: check which destination components were supplied rather than assuming blank and omitted fields behave identically across interfaces.
- Rule appears inactive: inspect the Map URL in the flow Summary, global/rule state, and the actual connected server IP.

## Scripting

Use Scripting for required logic: conditional request/response changes, structured transformations, dynamic/sequenced mock responses, local-file selection, shared state, async lookup, or behavior spanning several endpoints. A missing exact Map Local capability can justify Scripting Mock when permitted; static headers/delay alone do not if Map Local supports them.

### GUI And Code Workflow

1. Open **Script > Script List** or create a script from a captured flow's **Tools > Scripting** action.
2. Set a narrow URL/method/subpath/regex/GraphQL match and enable only the request/response phases needed.
3. Start from the current official snippet for the requested operation.
4. Use the canonical positional handlers and return the mutated object:

   ```javascript
   async function onRequest(context, url, request) {
     return request;
   }

   async function onResponse(context, url, request, response) {
     return response;
   }
   ```

5. Save/enable the rule, send a fresh request, inspect the final flow, and check the Scripting console for runtime errors or intentional logs.

### Body And Runtime Rules

| Content-Type family | Script body type |
|---|---|
| JSON or URL-encoded form | JavaScript object |
| Text-based | String |
| Other binary content | `Uint8Array` in current builds |

`rawBody` is for reading incorrectly typed content and is not written back. When changing a body representation, keep Content-Type and body type consistent. Use `bodyFilePath` for an approved local file and remember that the path is local to the Proxyman host.

Use Mock Response mode when the script should synthesize the response without contacting the upstream. Ordinary onResponse is only appropriate when upstream contact is allowed; it is not a no-upstream substitute. Verify behavior independently; successful rule creation does not prove bypass, and an explicit prohibition still needs the common contract's independent isolation.

### Advanced Boundaries

- Async HTTP: current docs use `$http` on macOS and built-in Axios on Windows/Linux, with a documented ten-second timeout. The inline request does not pass through Proxyman and is not affected by other debugging tools.
- WebSocket: macOS 26.7.0 supports `async function onWebsocket(context, url, request, response, message)`. It is read-only after forwarding by default: edits/returns cannot modify traffic. With explicit `modify_websocket_messages: true` on create/update, text/binary messages wait for the hook: `return message` applies edits (`message.data` for text, `message.rawData` as `Uint8Array` for binary), `return null` drops, no return sends the original; `sendToClient`/`sendToServer` inject and `abort()` closes the socket. Ping/pong/close always forward. Reconnect after adding the hook or changing the option; keep at least one handshake phase enabled and Mock Response off. WSS needs trust and SSL Proxying. Atlantis and RFC 8441 H2 WebSockets do not run this proxy hook. Errors/timeouts/oversize messages can forward originals: this is not a fail-closed security filter. Verify fresh socket `get_websocket_messages` (`script_action`) and GUI Console Log; MCP has no console-read tool. If the required option/hook is absent, stop that dependent step without GUI/build compatibility or claiming payload edits from handshake-only scripting
- Multipart: current docs expose multipart mutation on supported macOS versions; read the versioned snippet before generating code.
- Shared state persists across scripts in current builds until Proxyman quits or `clearSharedState()` is called. Avoid unbounded or secret-bearing state.
- Environment variables require the user to allow script access in Proxyman. Never log secret environment values or include them in agent-visible output.
- Built-in addons and libraries use Proxyman's documented import paths. Compatible npm packages must be CommonJS/pure JavaScript; Node built-ins, native `.node` modules, and ESM-only packages are not equivalent to a Node runtime.
- File read/write, npm installation, environment permission, and custom addon setup are host filesystem or GUI changes. Obtain authorization and verify paths; creating an MCP rule alone does not perform those prerequisites.

### Interface Boundary

The reviewed MCP can create/update a script and Mock Response setting and validates syntax, handler arguments/order, and final returns. It cannot prove runtime semantics, grant file/environment access, install npm packages, or inspect every GUI console error. Observe a fresh matching flow only with separate send authority; otherwise report runtime unverified.

Diagnose owned safe code through required `get_rule` with `include_content` and complete unmasked/untruncated comparison
Absent capability or incomplete content stops activation/overwrite without CLI/GUI readback substitution
Inspect phases/types/returns/matching and supported diagnostics, then request only a minimal sanitized error; no MCP console-read guarantee

### Troubleshooting

- Wrong object changes: reject one-argument handlers; `context` is the first positional argument.
- Script validates but has no effect: check enabled phases, global/rule state, match scope, runtime console, and required return value.
- Body mutation fails: compare Content-Type, parsed body type, and `rawBody` before changing parsing logic.
- Async request is invisible in captured traffic: this is expected for the documented inline request path.
- Package import fails: verify installation in Proxyman's Application Support `node_modules` and reject Node-native dependencies.
- Mock rule still reaches upstream: confirm Mock Response is enabled and that one narrow matching script owns the mock behavior.

## Interaction And Ordering

Avoid overlapping rules unless the user needs a chain. Map Local and Scripting Mock Response can bypass the upstream; Map Remote connects to a different upstream. Do not promise a private rule-selection priority or that every overlapping rule runs. Use current public docs and a fresh flow's ordered Debugging Tools summary, final URL and response to establish the observed chain. For temporary rules use the common dependency/trigger lifecycle and preserve shared tool/folder state.

## Verification And Cleanup

Record each rule ID/state first. When exposed, use non-sending match checks for the target and nearby method/path/query misses; saved-ID pattern matching is not applicability or script execution. Observe fresh runtime traffic only with send authority, then verify:

- expected rule names in Debugging Tools and their order;
- final URL, method, Host, connection destination, and TLS behavior;
- final status, headers, body type/content, and whether the upstream was contacted;
- absence of unexpected matches on adjacent traffic.

Prefer disabling a temporary rule for reversible testing. Delete only when the user requested removal and confirms the exact ID immediately before deletion.
