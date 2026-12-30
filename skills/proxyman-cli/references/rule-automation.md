# proxyman-cli Rule Automation

Use `rules --help` and nested help before every exact command construction. The reviewed unified hierarchy covers:

- `block-list`
- `allow-list`
- `ssl-proxying`
- `map-local`
- `map-remote`
- `breakpoint`
- `scripting`
- `network-condition`
- `reverse-proxy`
- `protobuf`
- `dns-spoofing`

CLI 1.11.0 exposes `list`, `get`, `create`, `update`, `delete`, `enable`, and `disable` for these eleven groups; discover installed leaf help rather than assuming future versions match. Create/update accept field flags or `--input <json-file|->`, not both. Update requires a changed field. JSON is the default; parser/input errors exit 2. Omitting the ID from enable/disable targets the whole tool, not a selected rule.

Folder-backed groups (`map-local`, `map-remote`, `breakpoint`, `scripting`) support `--folder <name-or-id>` on create/update/list and nested `folders list|create|rename|delete|enable|disable`. Unknown names on rule create/update create root folders; empty selects root. List includes descendants; empty lists root only. Folder create accepts `--parent`. Nonempty delete requires either `--keep-rules` (promote contents) or `--delete-rules` (delete subtree); confirm exact scope and IDs. Names are exact literals, not slash paths; prefer IDs for duplicates. Discover each leaf help before using these options.

## MCP Rule Automation Is Not CLI Syntax

The operative contract is current #2840 with Rule Automation
Discover each required live method and field, not a version number, tool count, license or working HTTPS/CLI
Missing required capability stops the dependent step with its exact reason; no old-version admission, CLI/GUI substitute readback, timer or alternate bridge
Independent supported operations retain their own approvals; denied or unknown outcomes never permit a fallback
MCP fields are not CLI flags; inspect each required installed leaf without assuming parity

For temporary substitutions use the authoritative route admission in `proxyman-traffic-debugging`: dedicated Chrome-only and simultaneous sources have different gates
Retain disabled creation, complete safe `get_rule` content, positive/negative `test_rule_match`, finite activation TTL and required batch/wait capabilities
Missing required capability stops the dependent step, even on an exclusive route; do not invent CLI parity or rescue it through GUI/MCP, manual timers or broader routing
Preserve explicit interface requirements and all send, shared-state, trust, export and destructive approvals

## Safe CRUD Sequence

Apply the main skill's operation contract to every example: rule creation/verification is not send permission. Inspect global state, all ancestor folder gates and dormant competing rules before activation or auto-enabling creation. Preserve foreign state and ON tools. Every runtime/negative test below requires separate send authority and a safe controlled target; configuration-only verification must say runtime unverified. On denial or unknown completion, no retry or alternate-interface bypass.

1. **List** the family and preserve exact IDs.
2. **Get** the selected ID before update/delete when supported.
3. Define URL/method/path/query/GraphQL scope deliberately, and verify client/route evidence without assuming a CLI client-match field exists.
4. **Create** or **update** with version-matched flags under the operation contract. For temporary response tests, first satisfy temporary-test admission and create disabled when supported. For other create/update operations, preserve the explicitly authorized persistence and enabled state; temporary-test admission and cleanup do not apply. An authorized persistent SSL Proxying rule can be configured before decrypted target traffic exists; runtime verification remains separate.
5. List/get again and verify stable ID, complete safe content, enabled state and global/ancestor gates. Masked/truncated content is not equality evidence and must not be written back.
6. Observe only separately authorized fresh traffic through a permitted route. If runtime evidence is unavailable within CLI-only scope, report stored state and runtime unverified rather than using MCP/GUI or sending implicitly.
7. For **delete**, confirm the exact ID immediately before execution and verify absence.

Never infer an ID from list order or display name.

## Rule-Specific Checks

For Breakpoint, Map Local, Map Remote, and Scripting, distinguish stored configuration, effective activation and observed behavior. A successful JSON response alone proves neither applicability nor runtime; inspect a separately authorized fresh completed flow through a permitted route before claiming the debugging task works.

### SSL Proxying

- Prefer the narrowest exact host or wildcard.
- Record include/exclude and enabled state first.
- Use the exact same pattern for rollback.
- Verify a new HTTPS flow is decrypted.

### Map Local

- Distinguish a file/directory-backed rule from a literal response or captured-flow response.
- Prefer Map Local for a static status/body/type, safe response headers and fixed delay only when its installed leaf help supports the exact requested contract, including static 429 + synthetic X-Challenge or a static dependency. Otherwise use a permitted exact fallback, not invented MCP-equivalent flags. Scripting Mock is for required dynamics/conditions/sequences or an absent exact static capability; ordinary onResponse requires allowed upstream contact.
- In the reviewed unified CLI, Map Local exposes a host-local `path` and optional delay in addition to common URL/method/matching fields. Discover current help before deciding whether the installed build accepts the requested file or directory form.
- Validate every local path before execution.
- Paths resolve on the Proxyman computer. Confirm readability and avoid mapping secret-bearing repository or user files unintentionally.
- Discover update semantics and preserve the intended status, content type, headers and delay; do not rebuild from masked/truncated readback or assume omitted fields survive.
- For a directory rule, test both an existing resolved file and an intentional miss; current GUI behavior falls through to the real server when the file is absent.
- Verify the response, matched-tool evidence and requested delay on an authorized new flow. Do not change default delay, shared Network Condition or system routing for one exact response.

### Map Remote

- Record the original destination.
- Check scheme, host, port, path/query preservation, method scope, subpaths, and GraphQL operation.
- Treat `preserve-host` and `preserve-original-url` as different settings. The first changes the HTTP Host header; the second changes whether the original URL representation is retained while routing.
- By default, prefer the mapped Host header. Preserve the original Host only when the target upstream expects it.
- Explain that matching requests may reach a different system.
- For HTTP/HTTPS or WebSocket protocol changes, verify the actual connection, TLS/certificate behavior, and handshake rather than only the configured URL.
- Verify the configured rule, Summary Map URL, Host header, connected destination, and response.

### DNS Spoofing

- Record the original resolved destination and distinguish IP resolution changes from Map Remote URL/Host changes.
- Verify the rule and the captured connection destination.

### Breakpoint

- Confirm whether request, response, or both should pause.
- Avoid broad wildcards that can stop unrelated traffic.
- CLI CRUD does not perform Execute/Cancel/Abort. Discover a permitted completion route before creating pauses; current `proxyman-traffic-debugging` bounded response consent applies across interfaces when accessible, otherwise retain strict immediate exact consent. Never bulk-resolve or bypass denied/unknown completion through GUI/MCP.
- Manual inspection waits for the user. A valid bounded response-only run may complete through discovered permitted MCP resolution without a GUI/operator; revalidate each owned response pause, current flow/client/launch, exact step/action/edits and expiry. Cancel forwards the original; abort must match verified behavior. On expiry/failure disable only own unchanged temporary rule, verify, and report unresolved wait risk; disabling does not resolve pauses.
- Raw-message editing and Breakpoint templates are GUI capabilities; do not invent CLI subcommands for them.

### Scripting

- Read the current scripting snippet contract.
- Use canonical positional handlers and required return values.
- Validate input script path/content handling from help.
- The unified CLI accepts `--script-file`, `--phase`, `--mock-response`, and `--modify-websocket-messages` on create/update. Read leaf help for their values. Default WebSocket hooks are read-only; opt-in modification affects new connections and requires reconnecting. The canonical hook is `async function onWebsocket(context, url, request, response, message)`: return the edited message, null to drop, or no return for original; injection uses `sendToClient`/`sendToServer`. Ping/pong/close always forward. Read `docs://scripting/snippet-code` and the public Scripting docs for limits, WSS prerequisites, and verification; do not treat this as a fail-closed filter.
- Match body code to Content-Type: JSON/form objects, text strings, and binary data are different runtime types. Treat `rawBody` as read-only diagnosis.
- A stored script is not a runtime pass. Inspect only separately authorized matching traffic. For metadata-only lists, discover installed `rules scripting get` leaf help, then execute `rules scripting get <id> --json` through the host shell for only the current owned ID. Compare exact code without disclosing it; inspect phases, matching, types/returns, prerequisites and available diagnostics first. MCP has no console-read guarantee; only then ask for a minimal sanitized error if necessary.
- Mock Response should be verified to avoid upstream contact. File paths, environment permission, addons, and npm installation are separate host/GUI prerequisites.
- Current async helper and package behavior differs by platform. Fetch current docs before using `$http`, Axios, multipart, WebSocket, environment, or npm functionality.
- Test on a narrow URL before broadening the match.

### Interaction Order

Avoid overlapping rules when one is sufficient. Use current public docs and ordered Debugging Tools evidence on a fresh flow to establish a chain; do not promise private selection priorities or that every overlapping rule runs.

### Allow/Block List

- Explain the difference between hiding traffic and blocking a network request.
- A broad Allow List can make unrelated flows disappear from view.
- Verify both feature state and an expected included/excluded request.

### Network Condition

- Record the existing active profile.
- Only one condition can be active at a time in the reviewed product behavior.
- Verify with rule state and measured flow timing.

### Reverse Proxy

- Check that the local listener port is unused.
- Distinguish local listener address from remote destination.
- Verify a request through the listener and keep rollback instructions.

### Protobuf

- Establish an up-to-date `.desc` schema and fully qualified request/response message types before constructing the rule.
- Distinguish Auto, Single Message, and Delimited Message payload modes using current docs/help.
- Discover the reviewed `request-type`, optional `response-type`, payload, URL, and common matching inputs from current nested help; do not assume names across versions.
- Validate local descriptor/schema files and treat internal schemas as sensitive.
- Verify decoded request/response content on a fresh flow in Proxyman, not only CLI rule state.

## Independent Tool Toggles And Rule CRUD

Top-level `breakpoint`, `maplocal`, `map-remote`, and `scripting` toggle/open tools; `rules` performs CRUD
These are independent commands, not an older-build compatibility path
Do not invent Repeat/Compose, pause-resolution or descriptor-import CLI operations, or substitute another interface when CLI-only is required
