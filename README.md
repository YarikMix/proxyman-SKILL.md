# Proxyman Agent Skills

Personal variant of agent skills for [Proxyman](https://proxyman.com), maintained in `YarikMix/proxyman-SKILL.md` on branch `personal/26-7`. This fork is not an official Proxyman release or the marketplace package. Proxyman is a web debugging proxy for HTTP, HTTPS, WebSocket, device and application traffic.

The bundle covers installation, every macOS App Settings tab, certificate lifecycle and recovery, MCP connection and all current MCP operations, live documentation lookup, debugging-tool workflows, licensing, `proxyman-cli`, and HTTPS capture across devices and runtimes. Proxyman MCP controls a running local app through its bundled stdio bridge; it is not a cloud API.

See [coverage and maintenance evidence](COVERAGE.md) for the requirement-by-requirement audit.

## Installation — Personal Variant

Install the complete nine-skill bundle by default. Clone the **exact personal branch** into a new directory:

```bash
git clone --branch personal/26-7 --single-branch https://github.com/YarikMix/proxyman-SKILL.md.git proxyman-personal-26-7
```

Copy all nine directories under `proxyman-personal-26-7/skills/` into the intended agent/profile's skills directory below. For a single-skill installation, copy only that named directory; each skill includes its essential boundaries and references. Inspect existing destinations first: preserve previous copies outside the active skills directory and do not overwrite user edits or create duplicate active skill names. Reload the affected agent connection/profile when safe; do not interrupt active sessions merely to verify files.

Do not omit `--branch personal/26-7`, substitute `main`, or clone `ProxymanApp/proxyman-SKILL.md` when installing this variant. Historical upstream `npx skills add ProxymanApp/proxyman-SKILL.md` instructions and the [official marketplace listing](https://chatgpt.com/plugins/plugins_6a88afab118c8191970bbc714223ff14) refer to upstream distribution, not this branch. No branch-specific package-manager syntax is assumed here.

| Agent | Skills directory |
|---|---|
| OpenAI Codex CLI | `~/.codex/skills/` |
| Claude Code/Desktop | `~/.claude/skills/` |
| Cursor | `~/.cursor/skills/` |
| GitHub Copilot CLI/VS Code | `~/.copilot/skills/` |

## Skills

| Skill | Use it for |
|---|---|
| [`proxyman-download-setup`](skills/proxyman-download-setup/SKILL.md) | Download, install, launch, and prepare Proxyman on macOS, Windows, or Linux. |
| [`proxyman-app-settings`](skills/proxyman-app-settings/SKILL.md) | Audit, explain, and safely change every current macOS Settings tab, including build/license limitations and GUI-only boundaries. |
| [`proxyman-certificates-recovery`](skills/proxyman-certificates-recovery/SKILL.md) | Install/trust generated or custom roots, manage custom server/client identities, capture diagnostics, and safely use Help-menu recovery actions including Factory Reset. |
| [`proxyman-mcp-setup`](skills/proxyman-mcp-setup/SKILL.md) | Connect an agent to the bundled stdio MCP bridge and troubleshoot handshake/tool discovery. |
| [`proxyman-traffic-debugging`](skills/proxyman-traffic-debugging/SKILL.md) | Inspect traffic and operate current #2840 Rule Automation, selected-app scope and method-specific live schemas |
| [`proxyman-debugging-tools`](skills/proxyman-debugging-tools/SKILL.md) | Fetch current official docs and deeply guide Breakpoint, Map Local/Remote, Scripting, Compose/Repeat, Protobuf, Network Conditions, Reverse Proxy, and TLS Key Logging with exact interface boundaries. |
| [`proxyman-license-management`](skills/proxyman-license-management/SKILL.md) | Activate/unlink the current device and manage remote devices, seats, transfers, and renewal safely. |
| [`proxyman-cli`](skills/proxyman-cli/SKILL.md) | Discover installed CLI syntax and automate proxy, MCP, configuration, logs, certificates, and rules. |
| [`proxyman-https-capture`](skills/proxyman-https-capture/SKILL.md) | Configure and verify HTTPS capture for devices/runtimes/containers and choose or integrate Atlantis for controlled apps. |

## Routing

- Proxyman is absent: `proxyman-download-setup`.
- The user asks where an App Setting lives, what it changes, why it is locked, or wants a Settings audit/change: `proxyman-app-settings`.
- The user needs generated/custom root trust, custom server/client certificates, Debug Mode, Reset Network Proxy, or Factory Reset: `proxyman-certificates-recovery`.
- Proxyman is installed but MCP tools are missing: `proxyman-mcp-setup`.
- The user wants the agent to inspect/change Proxyman through MCP: `proxyman-traffic-debugging`.
- The user asks how a Proxyman tool works or needs the latest official guide: `proxyman-debugging-tools`.
- The user needs license activation, unlink, remote revoke, or License Manager: `proxyman-license-management`.
- The user wants a shell command or scripted operation: `proxyman-cli`.
- The user needs traffic from a device, emulator, app, runtime, or container to appear and decrypt: `proxyman-https-capture`.

Skills can work together. For example, use HTTPS Capture to configure an Android emulator, then Traffic Debugging to verify its flows and create a Map Local rule.

## Requirements And Safety

- Distinguish explanation/inspection, configuration, tests and persistent changes. Read permitted current state first; ask only for unresolved material ambiguity/risk, not already-known paths, client names or exact harmless reversible effects.
- Setup/rule creation does not authorize a real request. Use the traffic skill's exact one-safe-send/native-trigger or bounded response-only Breakpoint contract; stricter host/provider approvals and manual pauses remain binding.
- Exact safe temporary substitutions follow the traffic skill's [authoritative route admission](skills/proxyman-traffic-debugging/SKILL.md#exact-temporary-response-tests): dedicated Chrome-only retains ordinary admission, while simultaneous sources require pre-interception discrimination or whole-window exclusivity for either browser
  Create disabled, verify complete safe content and exact positive/negative matches, activate with finite TTL, re-check scope/competitors before one trigger, and verify owned trigger-first disable even after failure or tab loss
- Explicit Chrome with Network Extension disabled remains a valid existing route; verified Safari-only selected-app capture can coexist with explicit Chrome while system proxy stays OFF
  See [HTTPS capture](skills/proxyman-https-capture/SKILL.md#verified-safari-only-scope) for complete saved/active predicates, own receipt/document checks and independent fresh-flow evidence
  Compatible observation is not isolation for rules shared by both browsers
- The operative contract is current #2840 with Rule Automation, not old-version compatibility
  Missing required methods/fields stops the dependent step without CLI/GUI readback, timer or alternate-bridge fallback; tool counts, working HTTPS, PRO or CLI do not establish capability
- Denied or unknown completion is not permission to retry or switch interfaces. Verify stored, active and observed state separately; restore only owned unchanged temporary changes, normally disabling rules rather than deleting them.
- Discover existing installations and preserve exact selected paths. Separate download/install/start; verify executable provenance and reconcile ambiguous installer results before any further execution.
- Preserve the requested MCP client/profile, args/env/tools restrictions and unrelated entries. Malformed config is not an empty file; do not overwrite or broaden access.

- Proxyman must be installed; operational MCP tools need a running app, windowed or supported headless. Headless bridge startup can launch it on demand.
- Enable MCP only when requested. Installed `proxyman-cli mcp on/off` may persist state while closed, but organization policy wins. Before an app-needing headless call, establish authorized launch/recording/listener and safe access scope; even `get_version` or `get_settings` can auto-launch. Do not launch first to inspect LAN exposure.
- Configure agents with Proxyman's bundled stdio bridge, not a fixed HTTP URL or the main app executable.
- Treat live `tools/list`, resources/prompts discovery, and installed CLI help as authoritative for schemas and syntax.
- Discover `get_settings` and `update_settings` for supported preferences; inspect writable/applies metadata before approved changes. Use the installed Settings UI for controls absent from the live API.
- Network Extension, HTTP/2 policy, paused Breakpoint resolution, Protobuf decoding, and opt-in WebSocket payload scripting depend on the connected build; verify actual results, not just accepted changes.
- Treat certificate/private-key imports, trust changes, Debug Mode output, and Factory Reset as sensitive; preserve required sources and backups outside Proxyman-managed folders before destructive recovery.
- Keep **Redact Sensitive Data Before Sending to AI** enabled for agent access. Approval never permits raw secrets through the agent; use supported user-private native entry. Separately approved local exports stay under user custody, with metadata-only verification.
- MCP preview redaction does not sanitize original HAR/Proxyman log exports.
- Fetch `https://proxyman.com/docs/llms.txt` and its linked Markdown pages when current product behavior matters.
- License keys, TLS session-key logs, portal access links, proxy credentials, certificate passwords, and captured secrets must not be stored in skills, commands, logs, or reports.

## Plugin Packaging

This directory is a self-contained skill bundle and can be placed under a Codex plugin's `skills/` directory. The plugin still needs to configure or document the local Proxyman MCP bridge separately; packaging these skills does not embed the Proxyman app, bridge executable, license, or a running MCP connection.

The upstream production plugin is available on [ChatGPT](https://chatgpt.com/plugins/plugins_6a88afab118c8191970bbc714223ff14); that listing is not evidence this personal variant is published there.

The mirrored skills-only source is at [`plugins/proxyman`](plugins/proxyman). Existing manifest/publisher metadata and brand assets are retained, not a claim of official status for this fork. [`SUBMISSION.md`](SUBMISSION.md) is the historical upstream marketplace worksheet, not installation or publication confirmation for `personal/26-7`.
