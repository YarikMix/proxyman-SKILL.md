---
name: "proxyman-https-capture"
description: "Use when setting up or diagnosing Proxyman HTTPS capture for desktop apps, Apple or Android devices and simulators, browsers, runtimes, containers, or controlled apps using Atlantis."
---

# Proxyman HTTPS Capture

Choose the least invasive working capture path for the user's exact device, runtime, network, and Proxyman platform. Normal proxy capture has three independent requirements: route traffic through Proxyman, trust the Proxyman CA, and enable SSL Proxying for the target host. Atlantis is an instrumentation alternative that forwards inspected traffic to Proxyman without that proxy/CA/SSL-Proxying path; apply its separate limits and verification.

Use `proxyman-mcp-setup` if tools are absent, `proxyman-traffic-debugging` to inspect captured flows, `proxyman-certificates-recovery` for the host Mac's generated/custom root lifecycle or custom server/client identities, and `proxyman-debugging-tools` when current official documentation is needed beyond the setup flow.

## Before Any App Access

First inspect permitted non-launching process and selected bridge/config metadata, without reading secrets. Before any potentially app-needing operation (including MCP connection, resource discovery, help/status calls, CLI app operations or GUI opening), prove the selected instance is running and authorized for reuse, or establish exact startup/recording/listener authority and prove localhost-only or an explicitly approved IP allowlist **before** startup. A closed app behind a `--headless` bridge can start recording and a listener on an apparent read. Unknown running state or unprovable access scope means stop at static findings; never launch first to inspect safety. Reuse an authorized running instance without restarting capture. Non-launching local CLI help and public docs remain independent. Saved `mcp on` is not launch permission; organization locks and host/provider approvals still apply.


## Operation Boundary

Distinguish explanation, diagnosis, setup and a live capture test. Inspect permitted current state first; do not ask the user for facts available through status, settings, target discovery or existing flow detail. Use `proxyman-traffic-debugging`'s operation and send-authorization contract for actual requests, native client triggers and cleanup; setup alone never authorizes sending. If that skill is unavailable, continue harmless supported reads, but do not infer broader permission to mutate or send.

An exact harmless reversible setup request needs no duplicate question; leave already-correct state unchanged. Trust, network/system proxy, cross-app launch/injection, rooting, restart and interruption retain their specific approvals. Record prior state and affected targets before each change, read back afterward, and separate saved configuration, active capture and observed result. On denial or unknown completion, inspect permitted state without retry or another bridge. Restore only owned unchanged temporary state, not previous capture/configuration; report residual effects.

## Private Data Boundary

Never request, read, receive or pass passwords, private keys, tokens or captured secrets through agent tools, screenshots, clipboard, shell or config, even with approval. Keep agent-visible data redacted. Use supported native user-private prompts outside agent observation; configure nonsecret fields only when existing credentials are provably preserved without exposure. Separately approved local exports stay under user custody: verify existence/permissions/size only, never secret contents.

## Gather The Minimum Context

Establish from permitted reads before asking one question about any remaining material ambiguity:

- host OS running Proxyman and app version;
- target type, OS/runtime version, physical vs simulator/emulator, and debug vs production build;
- how the target connects to the host and whether a VPN, MDM, firewall, proxy, or certificate pinning is present;
- target hostname and whether HTTP is visible but HTTPS is opaque, or no traffic appears at all;
- any explicitly required interface; otherwise choose a supported path with the same effect, scope and permissions, without asking a routine method question.

Do not install certificates, root an emulator, alter system proxy, inject a shell/app, or restart a target until the user approves that action.

## Universal Capture Model

Diagnose in this order:

1. **Reachability:** target can reach the host running Proxyman.
2. **Routing:** inspect the exact target's HTTP and HTTPS routes independently, including proxy host/port, bypass/exclusions and VPN. Visible HTTP does not prove an HTTPS route.
3. **Recording:** Proxyman is recording and the source/client is visible.
4. **Trust:** target trusts the correct Proxyman root CA in the relevant store.
5. **SSL Proxying:** target host is included and not excluded.
6. **Application behavior:** library proxy bypass, localhost special case, VPN, pinning, QUIC/HTTP3, or a custom trust store.

Do not treat certificate installation as proof that routing works, or SSL Proxying as proof that the target trusts the CA.

## Existing Dedicated Browser Route

On current #2840 with Rule Automation, an already configured dedicated Chrome Beta agent browser with an explicit localhost proxy and no DIRECT fallback remains valid when Network Extension is confirmed disabled and system proxy is OFF
It also remains compatible with the verified Safari-only extension scope below, but both browsers then supply traffic to shared rules
For an already configured `chrome-agents` Chrome Beta session, preserve its existing CDP 9333 and explicit proxy route; do not launch or reconfigure it merely to satisfy this description
Verify each browser independently with its own fresh harmless decrypted HTTPS flow for the current client, document, origin and launch
Flags, PAC, CONNECT, an arbitrary PID, another client's flow or past capture do not establish this evidence
Leave working routing and trust unchanged; do not enable system capture, inject/relaunch, substitute browsers or transfer one browser's proof to another

The route is not a tab/PID lock or independent proof of no upstream contact. For exact temporary substitutions and conflict handling use `proxyman-traffic-debugging`'s contract; harmless capture explanation does not require installing it. Read [capture paths](references/capture-paths.md) for the route checks. A missing automation field at 26.7.0/260700 is not a reason to reinstall, purchase, reset trust or change proxy settings.

## Choose A Path

Read [capture paths](references/capture-paths.md) for the decision matrix and official page links. Read [Atlantis capture](references/atlantis.md) when the user asks what Atlantis is, needs capture while a VPN blocks the normal proxy, or wants to integrate Atlantis into an app.

- Already configured dedicated browser/profile with explicit proxy: preserve that route and verify its fresh flow as above, with Network Extension confirmed disabled or the verified Safari-only scope below
- Safari explicitly selected through Safari MCP: use the selected-app route below, not a system-proxy replacement
- Desktop browser/app actually relying on system proxy: use system proxy plus host certificate trust.
- macOS app ignoring system proxy: consider the Network Extension on direct-edition macOS 26+ with Pro. Read the workflow below; enabled/awaiting approval is not active capture.
- iOS/iPadOS/Vision Pro device: use Wi-Fi manual proxy and device certificate trust; for a supported app that can include an instrumentation library, consider Atlantis when proxy/certificate setup is undesirable or a VPN blocks the normal route.
- Apple simulator: discover `list_ios_simulators`; `install_ios_simulator_certificate` installs/trusts on every booted simulator, not a selected UDID. If only one is authorized, use a target-specific manual path instead. See [capture paths](references/capture-paths.md).
- tvOS/watchOS: follow the physical/simulator-specific official path.
- Android physical device: manual Wi-Fi proxy plus user/system CA strategy appropriate to OS and app policy.
- Android emulator: prefer Proxyman's guided automation for an active compatible AVD; read [Android emulator safety](references/android-emulator.md).
- Terminal runtime or browser without an existing working explicit route: prefer Automatic Setup/injection when supported and authorized; otherwise use explicit proxy variables/options and the runtime CA bundle/store from [runtime capture](references/runtime-capture.md).
- Localhost: use explicit proxy configuration or Reverse Proxy; many clients intentionally bypass the system proxy.
- Docker/VM/subsystem: use the host address reachable from that network namespace, not blindly `127.0.0.1`.

## MCP-Guided Workflow

1. `get_version` and `get_proxy_status`.
2. `answer_setup_question` with the exact target, platform, runtime, VPN, and symptom.
3. Read the returned citations and use `list_setup_workflows` when the target is ambiguous.
4. For a normal proxy path, check `get_certificate_status` and `get_ssl_proxying_list`. For Atlantis, read `docs://setup/atlantis` and do not force certificate or SSL Proxying setup.
5. Use a relevant built-in resource or prompt. Setup resources are listed in the capture-path reference.
6. Compare current routing/bypass, CA identity/trust and SSL includes/excludes against the exact target. If a valid CA exists, do not install/regenerate it for diagnosis: in the reviewed macOS 26.7 path automatic installation always rotates the CA; `generate_only` is not trust. Use the certificate skill's exact replacement/dependency approval procedure if needed.
7. Explain only the missing changes and their concrete targets/effects. Obtain the specific required approvals before supported `run_guided_setup`, injection, proxy, certificate or SSL actions, preserving OS/provider approvals; do not use blanket setup consent. Read back each changed state.
8. Establish current launch, exact client and test time window. Observe an already-authorized request, or perform one separately authorized safe native trigger/send under `proxyman-traffic-debugging`; otherwise report setup configured but capture unverified.
9. Find the fresh HTTPS flow with `filter_flows` using host/client and inspect `get_flow_detail`; bind it to the current launch/client/time, not just its numeric ID. An old decrypted flow is not evidence for this test.
10. Verify HTTPS body visibility, TLS/certificate summary and target identity. Report configured, active and observed outcomes separately, including absent route/flow evidence and limitations.

If the MCP setup index has no exact match, fetch the current official page through `proxyman-debugging-tools` rather than forcing a generic fallback result.

## Network Extension: Apps Ignoring Proxy Settings

Read `docs://network-extension/overview`, discover `get_proxy_status`, `get_network_extension_status` and `set_network_extension_scope` in the live schema without changing state
The operative contract is current #2840 with Rule Automation, not compatibility with older builds
Network Extension installation/capture requires direct edition, macOS 26+ and Pro; unsupported hosts do not establish this route
A missing required method or field stops the dependent step with the exact limitation; do not replace it with CLI, GUI, a timer, installation or routing changes
Independent supported platform/setup operations remain available under their own approvals

### Verified Safari-Only Scope

For simultaneous selected Safari and explicit Chrome capture, require the existing localhost listener at `127.0.0.1:9090`, live source and recording, target CA trust and SSL Proxying, and all of these observed fields
Unknown or absent values are not false

- `systemProxyEnabled:false`
- `captureEnabled:true`, `captureActive:true`, `scopeApplied:true`
- `captureMode:"selected"`, `activeCaptureMode:"selected"`
- `selectedApps:["com.apple.Safari"]`, `activeApps:["com.apple.Safari"]` as arrays of bundle ID strings, with no additional app
- `selectedDomains:[]`, `activeDomains:[]`, `capturesSystemProcesses:false`
- `operationPending:false`, `approvalRequired:false`, `restartRequired:false`

Saved selection is not active selection; app and domain selection are not an intersection, and empty selection captures nothing
All apps, an additional domain, system processes or unknown scope does not establish this route
No `HTTPSEnable=1` or PAC change is required; never turn on All apps first to configure scope
`set_network_extension_scope` is a management capability, not permission to change it for a test

When the user explicitly selects Safari MCP, open an owned new tab and retain its receipt plus exact URL/document identity
Revalidate ownership before action and cleanup, and correlate WebKit to Safari rather than treating every WebKit process as Safari
App selection does not isolate tabs
If the receipt or binding is lost, do not repeat the action, choose a positional tab or close an unknown tab; report the remaining tab while still cleaning up verified own unchanged rules
A route, client, VPN, launch, document or capture-scope change invalidates prior flow evidence and requires fresh verification
Do not replace an unproved route with All apps, DIRECT, another browser or system proxy

- `captureEnabled` is saved intent; only `captureActive: true` acknowledges provider capture. Inspect `installed`, `approvalRequired`, `restartRequired`, `operationPending`, and `nextStep`.
- No changes authorized: report status/prerequisites and stop before installation, enabling, retry, trust, restart or test traffic.
- With exact approval, `install_network_extension` installs/updates without enabling. Relay `nextStep`; the user must approve in System Settings or restart when required. MCP cannot approve for them.
- `set_network_extension_enabled` with `enabled: true` needs a listening proxy and installs if needed. It turns the system proxy off; they cannot run together. An accepted request is not completed installation or capture.
- Read status immediately before and after every scope, install, enable, retry, disable or uninstall operation, and again after user action, distinguishing saved, accepted and active state including scope
- If `operationPending`, approval or restart is outstanding, relay `nextStep` and wait; do not retry, switch modes or stop existing capture for a status check
- Use `retry_network_extension` only for a known completed failure after resolving its cause and obtaining exact retry approval, never for unknown completion
- After disabling, re-read capture and proxy status; do not assume active capture stopped or system proxy remained OFF
- HTTPS still needs the client's CA trust and matching SSL Proxying. Generate-only CA is not trusted by Mac apps. Only new connections are redirected: reconnect a controlled client only with interruption authority, then verify an authorized fresh flow's app/PID, host, response and readable HTTPS body.
- Capture persists across launches. For rollback, record prior state; disabling with `enabled: false` closes provider connections but retains installation. System proxy then follows Auto Override at Launch, never enabled automatically headless. Uninstall is a separate approved removal and may need approval/restart.

## GUI Workflow

1. Open Proxyman's Setup or Certificate guide for a normal proxy target. For Atlantis, follow the dedicated integration reference instead.
2. Use the proxy host/port shown by the running app; do not hardcode a common port.
3. Follow the target-specific routing and certificate steps from the current official page.
4. Enable SSL Proxying only for the required host or wildcard.
5. Verify with a fresh separately authorized request under the operation boundary; without one report setup only, not successful capture.
6. Document remaining state and restoration boundaries. Proxy/trust/boot-image changes need their own authority; do not perform destructive rollback or stop pre-existing capture automatically.

## Failure Triage

- **Nothing appears:** recording/routing/reachability/client-source problem.
- **HTTP appears, HTTPS does not:** only the HTTP route is established. Inspect the target's HTTPS route/bypass separately, then trust, SSL includes/excludes, pinning, HTTP3/QUIC or custom CA stores before asking for a change.
- **TLS error:** verify the correct CA, full trust, host include/exclude, app pinning, and date/time. Do not disable TLS verification as the default fix.
- **Current HTTPS is readable but the response rule is wrong:** inspect method/URL/query, rule content and global/ancestor gates, then the specific live automation fields. A rule miss or absent field is not a CA/trust failure; do not reset certificates, system proxy or the app.

- **Only some libraries missing:** the library likely bypasses environment/system proxy or uses a separate trust store.
- **Device cannot connect:** verify same network or routable host address, firewall/access control, current port, and VPN/Private Relay behavior.
- **Localhost missing:** use Reverse Proxy or explicit proxy settings with a non-loopback target address.
- **VPN conflict on iOS:** read the Atlantis decision path for a build the user controls instead of repeatedly changing the device proxy.
- **Android app rejects user CA:** use a debug network security configuration or a controlled compatible emulator system-CA path. Do not advise bypassing pinning in a production app.

## Verification Checklist

Report setup configuration separately from capture verification. Capture is verified only when:

- the expected target/client is identifiable;
- the test request and response appear;
- HTTPS headers/body are readable through the intended path: decrypted for normal proxy capture or forwarded by the expected Atlantis source;
- no unrelated hosts were unnecessarily enabled for SSL Proxying when the normal proxy path was used;
- the user knows the rollback path;
- limitations such as pinning, production builds, VPN, root/Magisk, or unsupported automation are stated.
