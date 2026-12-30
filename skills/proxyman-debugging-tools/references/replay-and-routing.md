# Replay And Routing Workflows

Use this reference for Compose, Repeat, Network Conditions, and Reverse Proxy. Fetch each linked official page first; use live MCP schemas and installed CLI help for exact inputs.

## Compose And Repeat

These features all send requests, but they are not interchangeable:

- **Repeat** immediately resends one or more selected captured HTTP/HTTPS requests with the same request data. It is useful for checking a new server response without returning to the originating client.
- **Edit & Repeat** starts from a captured request, lets the user change it, and then sends it.
- **Compose** builds a request independently of a captured flow. The GUI supports richer editors, templates, cURL import, and history according to the current [Compose documentation](https://proxyman.com/docs/advanced-features/compose).

The exact GUI Repeat action is documented at [Repeat](https://proxyman.com/docs/advanced-features/repeat). It is HTTP/HTTPS-oriented; do not promise WebSocket replay.

### Send Authority

Use the main skill's operation contract regardless of interface. Inspection, rules, drafts and documentation are not sends. Only the exact current one-safe-GET instruction meeting every condition permits one autonomous send; all others need fresh exact approval. Re-read the unchanged current source/draft and launch, method/destination/content/purpose and matching routes/rules immediately before sending; use explicit IDs, never GUI selection. Incomplete evidence means no autonomous send. A UI instruction is not permission to substitute replay. Respect stricter installed and host/provider policy. Denied/unknown means permitted reads, not retry or another bridge.

### GUI

- Repeat: select the intended flow or flows and use the Flow/context-menu Repeat action. Inspect method, host, body, and credentials before resending a state-changing or production request.
- Edit & Repeat: open the selected flow with Edit & Repeat, change only the intended fields, send, and compare the new response.
- Compose: open Tools > Compose, enter URL/method/headers/query/body or use a supported template/import, then send and inspect the resulting flow/history.

Matching Breakpoint, Map Local, and Scripting rules can affect a repeated request. Include that fact when a repeated result differs from the original.

### MCP

Discover the live tools first. In macOS 26.7.0:

- **Repeat:** inspect exact source IDs with `get_flow_detail`, then use `repeat_flows` with explicit `flow_ids` after authorization. Omitting IDs uses the GUI selection: do not rely on an unknown selection. It resends HTTP/HTTPS through Proxyman, skips WebSocket requests, and returns source/new flow IDs. The limit is 20 requests, sequentially, with a 150-second starting window; report sent, sent without capture, skipped, not sent and unknown separately; never automatically retry, including explicitly not-sent entries.
- **Edit & Repeat:** `create_compose_http_from_flow` creates an in-memory draft, not a send. Inspect with `get_compose_http`, edit with `update_compose_http`, then call `send_compose_http` only when authorized.
- **Compose:** `create_compose_http` creates a blank draft or imports `curl` when supported by the discovered schema. Draft creation/import is not network execution.

Before sending a state-changing request, confirm the exact destination, method, body, credentials and duplicate-operation risk. “Repeat my checkout POST” without a target and permission is not permission to choose and send one.

If required `repeat_flows` is absent, stop the dependent send without an alternate GUI/CLI bridge or silent Compose substitution
Denial or unknown completion never permits fallback; HTTP Compose is not WebSocket replay or the full GUI editor/history

### Verification

Compare original/new flow identity, method/URL/body, matched tools, response and timing through the originally selected supported interface
For MCP comparison require `diff_flows` with exactly two IDs and `side:"response"`; `approximate:true` marks an imprecisely diffed large block
Missing required MCP Diff capability stops that dependent comparison without switching to GUI/CLI
For an independently selected GUI-only Repeat workflow, inspect the original and fresh repeated flow in the GUI and use its supported Diff action or request/response views to compare them; MCP access is not a prerequisite
Neither interface permits another send merely to complete comparison, and a successful send alone does not prove expected server behavior

## Network Conditions

Network Conditions simulate adverse networks for a URL scope or, when supported, system-wide. Current preset profiles can model bandwidth, delay, and packet loss; exact profile names come from the live UI/schema, not from a remembered list. The public guide is [Network Conditions](https://proxyman.com/docs/advanced-features/network-throttling).

Use the normal proxy path. Atlantis traffic is inspection-only and is not modified by Network Conditions.

### GUI

1. Open Tools > Network Conditions or the selected flow's context action.
2. Choose the narrowest intended URL/domain scope, or explicitly choose system-wide behavior.
3. Select a preset profile and enable the rule.
4. Generate several comparable requests; preset bandwidth can vary within a range.
5. Disable the rule after the test unless the user wants it to persist.

Do not invent custom bandwidth/loss values when the installed build exposes presets only.

### MCP

1. Call `list_network_conditions` and record feature state, existing IDs, scopes, profiles, and the active condition.
2. Use the current `create_network_condition` schema for a new URL/profile and optional system-wide scope, or `update_network_condition` with an exact returned ID.
3. Only one condition can be active in the reviewed behavior; activating one can displace the previous active condition.
4. Verify by listing again and measuring fresh flow timing/behavior.
5. Restore the previous active condition or disable/delete the test rule according to the requested cleanup. Confirm immediately before deletion.

For CLI automation discover current `rules network-condition` nested help before constructing flags

## Reverse Proxy

Reverse Proxy opens a local Proxyman listener and forwards traffic to a remote host so Proxyman can capture clients that cannot use an HTTP proxy. It is useful for localhost-oriented or proxy-unaware clients. Read the current [Reverse Proxy documentation](https://proxyman.com/docs/advanced-features/reverse-proxy).

### Plan The Mapping

Establish:

- remote host and port;
- unused local listener port, or permission for Proxyman to choose one;
- whether the upstream is HTTP or HTTPS according to the installed behavior;
- whether the original Host header must be preserved;
- which client URL will be changed to the local listener.

Confirm upstream TLS behavior from current public docs and the captured connection; do not infer it solely from a port number. Preserve Host only when the upstream expects it; a mismatched Host can be rejected.

### GUI Or MCP

1. Read/list existing mappings and avoid a listener collision.
2. Create the local-port-to-remote-host mapping. MCP uses `list_reverse_proxies`, `create_reverse_proxy`, and `update_reverse_proxy`; use generic live rule toggle/delete operations only when the connected schema exposes Reverse Proxy for them.
3. Point the client at `http://localhost:<local-port>` or the actual reachable listener address required by that client.
4. Generate a known request and inspect the captured flow.
5. Verify remote destination, TLS behavior, Host header, response, and matched Breakpoint/Map Local/Scripting rules.
6. Disable/delete the temporary entry and restore the client's original URL when cleanup was requested.

For CLI automation discover current `rules reverse-proxy` nested help
Record prior mappings before update and never infer identity from a display name

## HTTP Policy And Network Extension

Read `docs://http2/overview` and `docs://network-extension/overview` before the dependent operations

- Read `get_http_version_mode` / `get_proxy_status`; `set_http_version_mode` takes `http1_only` or `prefer_http2`. Changing mode closes active HTTP, WebSocket and SSE connections; reapplying the same mode does not. Prefer HTTP/2 permits fallback, not guaranteed H2.
- Verify fresh flow `requestHttpVersion`, `responseHttpVersion`, and `upstreamHttpVersion` separately. Detail `summary.tls.alpn` is client-facing; `summary.tls.upstreamAlpn` is upstream. Missing upstream metadata is unknown, not HTTP/1.1. HTTP 200 alone does not establish gRPC success: inspect headers and trailers.
- Current #2840 Network Extension requires direct edition, macOS 26+ and Pro for installation/capture
- Read status before/after approved mutations, including `set_network_extension_scope`, and after human approval; saved/accepted selection is not active capture
- Use `proxyman-https-capture` for exact saved/active Safari-only predicates, disabled-extension Chrome admission, receipt/document ownership and fresh independent browser flows
- Installation does not enable capture; enable/disable/retry and scope management retain explicit authority and must never broaden to All apps to prepare a test
- Acceptance is not activation: only `captureActive: true` confirms provider acknowledgement. Relay `nextStep`, approval/restart requirements to the user; do not bypass macOS approval.
- Capture stops the helper system proxy; both cannot be enabled simultaneously. Disabling/uninstalling closes provider connections; system proxy restoration follows Auto Override at Launch (not enabled headless). HTTPS still needs CA trust and SSL Proxying; reconnect existing clients.
- A transparent H2-only client can remain HTTP/2 under `http1_only`. Inspect actual protocols, not policy alone.
- CLI equivalents are `http-version status`, `http-version set <mode>`, and `network-extension status|install|uninstall|enable|disable|retry`. These require the running app and work with MCP disabled. Discover each leaf's help before execution.
- Missing required tools/fields stops the dependent operation; no GUI/CLI compatibility substitute, automatic update or system-proxy emulation
