# HTTPS Capture Path Matrix

Fetch `https://docs.proxyman.com/llms.txt` and the linked page for current steps. Use this table to select, not replace, the official guide.

| Target | Preferred path | Built-in MCP guidance | Official page |
|---|---|---|---|
| Standalone Proxyman for iOS app | On-device VPN capture and Proxyman iOS certificate | Desktop MCP does not control this app; use its GUI | [Proxyman for iOS](https://docs.proxyman.com/proxyman-ios/vpn-and-proxyman-certificate) |
| Already configured dedicated Chrome/profile | Preserve explicit localhost proxy, actual port and no DIRECT fallback; target trust and SSL Proxying | Verify fresh own document flow with extension disabled or the main skill's verified Safari-only active scope, system proxy OFF | [Manual Setup](https://docs.proxyman.com/automatic-setup/manual-setup) |
| Explicitly selected Safari MCP | Existing Safari-only selected-app extension scope, localhost listener, system proxy OFF | Verify every saved/active predicate, owned receipt/document and independent fresh decrypted Safari flow; no system-route replacement | [Network Extension](https://proxyman.com/docs/advanced-features/network-extension.md) |
| macOS host apps/browsers | System proxy/Helper Tool, host CA trust, host-scoped SSL Proxying | proxy/certificate/SSL tools; automatic/manual setup | [macOS](https://docs.proxyman.com/debug-devices/macos) |
| macOS apps ignoring proxy settings | Direct edition, macOS 26+, Pro: Network Extension plus CA trust/SSL host | `docs://network-extension/overview`; inspect `get_network_extension_status`, then approved install/enable | [Network Extension](https://proxyman.com/docs/advanced-features/network-extension.md) |
| Windows host | Proxyman proxy setup and Windows certificate trust | use live platform tool discovery | [Windows certificate](https://docs.proxyman.com/proxyman-windows/install-certificate) |
| Linux host | App/system proxy plus distro trust store; use live app guidance | use live platform tool discovery | fetch current Manual Setup/platform guidance |
| iPhone/iPad/Vision Pro device | Wi-Fi manual proxy to reachable host, device CA trust, SSL host | `docs://setup/ios-device`; `answer_setup_question` | [iOS Device](https://docs.proxyman.com/debug-devices/ios-device) |
| iOS/iPadOS/visionOS simulator | Certificate trust plus simulator proxy path | `docs://setup/ios-simulator`; `list_ios_simulators`; installer targets all booted, not a UDID | [iOS Simulator](https://docs.proxyman.com/debug-devices/ios-simulator) |
| Apple TV/Watch | Device/simulator-specific trust and proxy path | `docs://setup/tvos-watchos` | [tvOS & watchOS](https://docs.proxyman.com/debug-devices/tvos-and-watchos) |
| Android physical device | Wi-Fi proxy, Android/app-appropriate CA trust, SSL host | `docs://setup/android-device` | [Android Device & Emulator](https://docs.proxyman.com/debug-devices/android-device) |
| Google APIs Android emulator | Guided script selects `adb root` path | `docs://setup/android-emulator`; `run_guided_setup` | [Automatic Android Emulator](https://docs.proxyman.com/debug-devices/android-device/automatic-script-for-android-emulator) |
| Android Studio Google Play AVD | Explicit-consent temporary Magisk path where supported | same, with separate override/revert consent | [Google Play AVD with Magisk](https://docs.proxyman.com/debug-devices/android-device/google-play-android-emulator-with-magisk) |
| Firefox | Guided browser setup or manual browser proxy/trust | `docs://setup/firefox`; guided Firefox action | [Firefox](https://docs.proxyman.com/debug-devices/firefox) |
| Chrome/current or new profile | Guided automation when supported | automatic setup; guided Chrome actions | [Automatic Setup](https://docs.proxyman.com/automatic-setup/automatic-setup) |
| Node/Python/Ruby terminal | Injected terminal/Automatic Setup; otherwise explicit proxy + CA | automatic/manual resources, terminal tools | [Automatic Setup](https://docs.proxyman.com/automatic-setup/automatic-setup), [Manual Setup](https://docs.proxyman.com/automatic-setup/manual-setup) |
| Go/Rust/Java | Explicit client proxy and runtime trust store | setup question/search; manual resource | language page from live index |
| React Native/Flutter | Native platform path plus framework-specific proxy/trust behavior | setup question/search | [React Native](https://docs.proxyman.com/debug-devices/react-native), [Flutter](https://docs.proxyman.com/debug-devices/flutter) |
| Electron | Electron injection when live tool supports target | `inject_electron` | [ElectronJS](https://docs.proxyman.com/debug-devices/electronjs) |
| Next.js server-side fetch | Node/server runtime path, not browser-only setup | manual/automatic runtime guidance | [NextJS fetch](https://docs.proxyman.com/debug-devices/nextjs-fetch) |
| Docker | Reachable host-gateway address, container proxy env, container/runtime CA | setup question plus current docs | [Docker](https://docs.proxyman.com/debug-devices/docker) |
| API clients | Client-specific proxy and CA settings | setup question/search | [HTTP Clients](https://docs.proxyman.com/debug-devices/http-clients) |
| iOS-family app the user can instrument | Atlantis when proxy/certificate setup is undesirable or a VPN blocks it | `docs://setup/atlantis`; Atlantis prompt/screen; read [Atlantis capture](atlantis.md) | [Atlantis for iOS](https://docs.proxyman.com/atlantis/atlantis-for-ios) |
| Android debug app using a supported HTTP client | Atlantis Android instrumentation when the current official repository supports the client | no reviewed Android Atlantis MCP setup resource; read [Atlantis capture](atlantis.md) | [Atlantis repository](https://github.com/ProxymanApp/atlantis) |
| localhost target | Explicit proxy or Reverse Proxy | localhost resource; Reverse Proxy tools | [Localhost troubleshooting](https://docs.proxyman.com/troubleshooting/couldnt-see-any-request-from-localhost-server) |

Supporting examples and setup troubleshooting:

- [Sample Android Project](https://docs.proxyman.com/debug-devices/android-device/sample-android-project)
- [Demo iOS & Android](https://docs.proxyman.com/debug-devices/demo-ios-and-android)
- [Automatic/Manual Setup Troubleshooting](https://docs.proxyman.com/automatic-setup/troubleshooting)

## MCP Setup Resources

Use discovery, then read only what the target needs:

- `docs://setup/ios-device`
- `docs://setup/ios-simulator`
- `docs://setup/android-device`
- `docs://setup/android-emulator`
- `docs://setup/tvos-watchos`
- `docs://setup/automatic-setup`
- `docs://setup/manual-setup`
- `docs://setup/firefox`
- `docs://setup/atlantis`
- `docs://troubleshooting/vpn`
- `docs://troubleshooting/localhost`
- `docs://troubleshooting/third-party-libraries`

### Existing Dedicated Browser Route

Select the existing explicit route before changing routing
After the app-access gate verify current launch, live source/recording, actual localhost listener/port, proxy/bypass behavior and the own fresh decrypted HTTPS document/origin flow
Current #2840 admits explicit Chrome with Network Extension confirmed disabled or verified Safari-only active scope; see the main skill
For the simultaneous route require `127.0.0.1:9090`, system proxy OFF and every saved/active selection predicate, not just captureEnabled
Observe authorized traffic or one separately authorized safe trigger; do not generate a writing baseline or change routing/trust

A dedicated proxy route is not an ACL, tab/PID lock or proof of no upstream contact
Temporary substitutions follow the traffic skill's authoritative route admission: ordinary dedicated Chrome-only admission is distinct from the stricter simultaneous-source gate for either browser
Provably nonmatching traffic is allowed; an observed indistinguishable competitor invalidates admission, while unexcluded simultaneous sources permit observation only
Revalidate after route/client/VPN/launch/document/scope changes; on conflict stop and clean up only owned unchanged rules
Do not inspect foreign tabs/bodies or replace routing to manufacture isolation

### Apple Simulator Versus Physical iPhone

`list_ios_simulators` is read-only discovery, not trust inspection. `install_ios_simulator_certificate` accepts `destination` and `restart_simulators` (default false). `destination: "simulators"` installs/trusts every booted simulator, with no UDID argument; `destination: "xcode_preview"` targets the separate Xcode Preview environment, not one selected simulator. Discover the current booted set and intended destination before trust approval. When only one of several running simulators is approved, use a verified exact-target official manual route or obtain separate approval to adjust the booted set; never silently shut down another target or include Preview. Already-running apps need restarting; app/simulator restart is separately disruptive. Reconcile partial/unknown installation state without blind retries.

Physical iPhones require profile installation and full trust on the phone plus Wi-Fi proxy routing (`proxyAddressForDevices` from `get_proxy_status`). Neither Mac CA trust nor simulator automation establishes phone trust. Atlantis is separate controlled-app instrumentation without proxy/CA setup; it does not enable modifying traffic with debugging rules.

## Selection Rules

1. Prefer a target-supported proxy/trust configuration over disabling TLS verification.
2. Prefer app-provided automation when it identifies the exact active target and offers a revert.
3. Use manual steps when automation cannot identify the target, lacks permission, or does not support the runtime.
4. Use Atlantis only for an app the user controls and can instrument. It is not a generic capture route for arbitrary App Store or Play Store apps.
5. Do not root a physical Android device or production environment as a default troubleshooting step.
6. For certificate pinning, change the user's own debug build or use its debug trust configuration. Do not silently bypass security in a third-party/production app.
7. Use an exact host for SSL Proxying first; broaden only when evidence requires it.

## Verification Request

Follow `proxyman-traffic-debugging`'s authorization contract for any send or native trigger; permission to configure an endpoint is not permission to request it. Observe already-authorized traffic where possible, never probe arbitrary third-party hosts. Verify fresh HTTPS method/URL, status, readable content and client/source in the current launch/time window. Old decryption or HTTP visibility alone proves neither the current HTTPS route nor capture. Report setup-only when no runtime test is authorized.
