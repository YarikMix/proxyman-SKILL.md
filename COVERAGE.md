# Proxyman Skill Coverage

Public-contract refresh reviewed on 2026-12-17 for macOS 26.7.0 build 260700 / CLI 1.11.0. The earlier 2026-08-21 source-based audit is preserved separately below; it is not a current implementation certification.

See [routing evaluations](EVALS.md) for direct, indirect, incomplete, safety, and non-trigger cases.

## Requirement Checklist

| Requirement | Primary skill | Coverage |
|---|---|---|
| Every macOS App Settings tab | `proxyman-app-settings` | General, Workspace, Appearance, Privacy, Tools, GitHub, Products, MCP, and Advanced; every reviewed visible control/action, build and license gates, shared/disabled settings, external/account effects, GUI/MCP/CLI boundaries, verification, restart behavior, and rollback. |
| Root/custom certificates, diagnostics, and destructive recovery | `proxyman-certificates-recovery` | Generated CA automatic/manual installation and trust; custom root/server/client role selection, formats, matching, replacement, GUI/MCP/CLI boundaries, passphrase handling, live-connection interruption, Copy Debug Info, Debug Mode, Reset Network Proxy, Help Advanced folders/actions, exact Factory Reset scopes, external backups, and post-reset verification. |
| Entire reviewed Proxyman MCP surface | `proxyman-traffic-debugging` | Stable 119-tool snapshot with unchanged annotations, 19 static resources, one resource template and five prompts; separate Rule Automation beta +4 overlay (123 total), per-method field discovery, disabled creation/TTL/content/match/observation decisions. Paused resolution, flow identity/cursors, Diff/JQ, folders, replay, archive/headless sources, exports and disclosure boundaries remain applicable. |
| Fetch docs for debugging tools and provide step-by-step GUI/MCP/CLI guidance | `proxyman-debugging-tools` | Live `llms.txt` discovery, direct Markdown fetch, official citations, capability mapping, all 125 indexed pages linked across the package, missing-capability boundaries, verification, and rollback. |
| Deep Breakpoint, Map Local, Map Remote, and Scripting workflows | `proxyman-debugging-tools`, `proxyman-traffic-debugging`, `proxyman-cli` | Tool-selection criteria, matching defaults, full GUI/MCP/CLI boundaries, literal/captured/file/directory mapping, Host/TLS routing, Breakpoint interaction, script body/runtime/platform rules, observable matched-tool behavior, positive/negative verification, rollback, and failure triage. |
| Atlantis, Protobuf, Network Conditions, Compose/Repeat, TLS Key Logging, and Reverse Proxy | existing capture/debugging/traffic/CLI skills | Purpose and selection boundaries, detailed GUI workflows, exact MCP/CLI parity limits, verification, rollback, Atlantis integration/troubleshooting, Protobuf descriptor/message setup, replay semantics, throttling scope, Reverse Proxy mapping, and source-grounded TLS-key/Wireshark handling. |
| License activation, unlink, revoke, transfer, seats, and License Manager | `proxyman-license-management` | GUI/CLI/portal routing, key secrecy, remote-device removal, local-vs-remote verification, corporate proxy, and failure triage. |
| Complete reviewed `proxyman-cli` use | `proxyman-cli` | Version-matched help, all 26 top-level commands and 11 rule groups, 77 rule action help paths, HTTP policy, Network Extension, Factory Reset, imports/exports, logs, certificates, license, safety, and execution reporting. |
| HTTPS capture for common devices, runtimes, and frameworks | `proxyman-https-capture` | All 28 indexed device/automatic/Atlantis/Windows setup pages linked in the snapshot; macOS/Windows/Linux, Apple devices/simulators/tvOS/watchOS, Android physical/emulator with adb/Magisk, browsers, Node/Python/Ruby/Go/Java/Rust, React Native/Flutter, Docker/WSL, Electron, Next.js, HTTP clients, VPN/Atlantis, and localhost. |
| Install and connect prerequisites | `proxyman-download-setup`, `proxyman-mcp-setup` | Existing/custom installation discovery, verified artifact/install/start boundaries, exact bridge and client/profile scope, non-destructive config merge, headless startup/access gate, organization policy, separate saved/readiness/flow evidence and specialist routing. |

## Personal-Branch Autonomy Instruction Update — 2026-12-20

This is a personal documentation variant on `YarikMix/proxyman-SKILL.md`, branch `personal/26-7`, not an official release. The nine standalone skills and plugin mirrors retain the existing product/CLI snapshot and metadata. The root README documents exact-branch manual installation; historical upstream marketplace material is not a personal-branch installation route.

The instruction changes cover three layers:

- Operations: read-first diagnosis, no redundant questions for exact harmless reversible effects, shared-tool/folder isolation, exact one-safe-send/native-trigger boundaries, bounded response-only Breakpoint consent, owned temporary cleanup and no denial/unknown-result bridge bypass.
- Capture/trust/settings: distinguish HTTP from current HTTPS evidence, route/client/launch/time verification, Network Extension pending/approval state, all-booted simulator versus Preview scope, CA rotation versus generation/trust, interruption and publication boundaries.
- Bootstrap/account: discover existing/custom/Setapp/versioned installations, separate verified download/install/start, reconcile ambiguous execution, preserve the named MCP profile and restrictions/encoding, reject malformed-file replacement, gate headless first-call startup/LAN exposure, respect MCP organization policy, protect license keys and reconcile local versus remote activation/seat results.

`EVALS.md` records synthetic regression expectations for all three layers, including missing-capability paths. Source audit RED found hazardous examples and incomplete decision rules; it is not an observed behavioral failure. Fresh-agent behavioral GREEN and integrated checks belong to the controller and remain pending here. No installer, live traffic, app, MCP/trust/profile or license operation was executed for this instruction update. Static mirror/YAML checks alone do not certify runtime behavior or all platforms.

## MCP Rule Automation Instruction Update — 2026-12-22

The traffic-debugging protocol covers temporary response rules while preserving the stable inventory; the December 17 evidence is not retrospectively attributed to beta. Stable and beta may share macOS 26.7.0/260700; each live method/field must be discovered. Four separate overlay names are documented without invented annotations or CLI parity: `get_rule`, `test_rule_match`, `toggle_rules`, `wait_for_flow`.

The supplied capability observations establish safe-content readback limits (redaction or 256 KB truncation), 1–50 dry-run samples, ordered non-atomic switching after whole-group validation, and a 0–120000 ms wait. Existing-method guidance covers Map Local safe headers and 0–600000 ms delay, patch versus legacy rebuilding, disabled creation and 1–604800 second activation TTL when exposed. These are scoped capability facts, not proof of every beta workflow at runtime.

The accepted decision is exact safe temporary substitution on a verified dedicated client route without a marker or proof of exclusive future silence, provided disabled creation, complete safe readback and TTL exist and matching competitors are absent. Provably disjoint traffic is allowed; indistinguishable competitors invalidate admission/results. Missing wait/batch retains the path; missing disabled creation/TTL retains stricter legacy isolation. Stored content, effective applicability/expiry, observed HTTP/UI/retries, and trigger-first cleanup are separate checks. Actual pauses and explicit no-upstream requirements keep their stricter isolation; sends, global activation, trust and secrets gain no permission.

`EVALS.md` names source-audit RED gaps and expected decisions for static 429/dependencies, no-marker routing, disjoint neighbors, competition, partial schemas, both update paths, unverified content, uncertain batch results and cursor loss. Fresh-agent decision GREEN and integrated validation are controller-owned; implementation source review/static checks alone do not certify them. No app, traffic, installation, settings or publication action is part of this documentation task.

## Public Evidence Reviewed — 2026-12-17

- Complete paginated MCP discovery: 119 tools with annotations, 19 resources, one resource template and five prompts with required/optional arguments. Annotation counts: read-only 40, destructive 16, idempotent 28, open-world 1; flags are not permission grants.
- Read-only version metadata and CLI root/rules/leaf help: macOS 26.7.0 build 260700 / CLI 1.11.0, 26 top-level commands and 11 rule groups.
- Official [documentation index](https://proxyman.com/docs/llms.txt): 125 indexed pages; linked automation, headless, HTTP/2, Network Extension, Scripting and setup contracts, plus official Atlantis sources.
- Every skill was audited, including unchanged references and agent metadata. Existing controls and historical implementation details without a public delta were retained, not re-certified from private sources.
- `EVALS.md` retains the upstream routing-table format and adds current/missing-capability regressions, including Map Remote original-URL versus Host preservation. Synthetic retrieval/application evaluations and static inventory checks do not constitute runtime testing of every operation.
- No captured traffic, private app sources, device access, installation, settings/rule changes, replay, or publication were used for this refresh. Advertised capabilities remain distinct from tested behavior.

## Historical Evidence — 2026-08-21

The following is the prior audit's evidence record, retained as dated context only. No private source inspection was performed for the 2026-12-17 refresh. Current public discovery supersedes its old interface counts and automation limitations.

- `NSProxy/mcp-server/MCPServer.swift`: tool schemas, annotations, resources, prompts, strict validation, CLI help, and bridge behavior.
- `NSProxy/ProxymanCore/ProxymanCore/Core/Services/MCPHTTPServer/MCPSetupKnowledgeBase.swift`: target workflows, built-in setup index, Android automation, Magisk consent/revert, and CLI guidance.
- `ToolService.swift`, `HTTPHandler.swift`, `ExchangeHandler.swift`, and flow debugging-tool metadata: Map Local/Remote/Scripting/Breakpoint selection, composition, request/response execution order, mock/local upstream bypass, and observable tool ordering.
- `NSProxy/ProxymanCore/ProxymanCore/Core/Services/TLSKeyLogging/TLSKeyLoggingService.swift`, TLS configuration factory, GUI, and tests: key-log scope, file/folder behavior, persisted state, output evidence, and GUI-only boundary.
- app-side MCP provider/source-list code: active workspace/sidebar flow collection, deduplication, saved/imported/Atlantis/remote sources, and client metadata.
- `NSProxy/proxyman-cli/main.swift`, `RuleCommandCLI.swift`, and license CLI implementation: top-level commands, rule families, MCP state, and activation/unlink semantics.
- `Preferencer.swift`, the Preferences storyboard, all nine preference controllers/SwiftUI views, and their backing configuration/services: exact tab order, current controls, persistence, license/build gates, external destinations, disabled/coming-soon behavior, and observable side effects.
- certificate dashboard/custom-certificate controllers, `CertificateService`, `CustomCertificatesService`, `CertificateImporter`, `RootCertificateManager`, `AppDebugger`, Help-menu wiring, and certificate CLI commands: root trust/import behavior, server/client roles and matching, live-connection closure, diagnostic state, reset scopes, backup deletion, and interface boundaries.
- `https://docs.proxyman.com/llms.txt`, current Breakpoint/Map Local/Map Remote/Scripting pages, and the official Atlantis repositories: 119 official pages at review time plus current modification workflows, instrumentation integration, and limits.
- `EVALS.md`: direct, incomplete, safety, and negative routing cases covering all Settings tabs and the requested advanced features, including feature-specific execution and failure boundaries for Breakpoint, Map Local, Map Remote, and Scripting.

## Coverage Boundary

The package routes ordinary Proxyman setup, App Settings, certificate/recovery, capture, traffic-debugging, automation, and license-management requests to live product discovery. This audit does not establish a measured percentage of user-request coverage.

It intentionally does not:

- hardcode every MCP schema or CLI flag when the running/installed build can provide exact versioned data;
- claim MCP/CLI parity for GUI-only features;
- automate authenticated License Manager actions without a documented API;
- bypass certificate pinning or root physical devices by default;
- guarantee platform-specific actions when the live server/build does not expose them;
- treat the bundled MCP setup knowledge base as the complete public documentation site.

## Maintenance Checklist

When the product changes:

1. Compare MCP `tools/list` with the tool catalog and add/remove entries and workflow semantics.
2. Compare resources/prompts discovery with the resources reference.
3. Compare `proxyman-cli --help` and `rules --help` with the CLI catalogs.
4. Re-fetch `llms.txt`; update only routing snapshots because the skill must still fetch live pages at use time.
5. Recheck official Atlantis sources and public TLS Key Logging/settings contracts; use the installed UI where discovery lacks a capability.
6. Recheck License and License Manager behavior without freezing price/seat/term facts.
7. Re-inventory public Settings metadata and installed UI controls; preserve dated historical claims when no accessible current source can verify them.
8. Recheck public certificate/recovery docs and version-matched CLI help before changing trust, matching, diagnostics, or Factory Reset claims.
9. Re-run every skill validator, local-link check, source-to-catalog counts, and `git diff --check`.
