# Proxyman Plugin

Personal Proxyman workflow variant for ChatGPT and Codex from `YarikMix/proxyman-SKILL.md`, branch `personal/26-7`; not an official Proxyman release or confirmation of marketplace publication. This skills-only package covers installation, MCP, capture, debugging, settings, certificates, CLI and licensing. Existing publisher metadata is retained unchanged.

## Install This Variant

Use a new directory and the exact personal branch, never an implicit default branch or upstream:

```bash
git clone --branch personal/26-7 --single-branch https://github.com/YarikMix/proxyman-SKILL.md.git proxyman-personal-26-7
```

Follow the root [manual installation instructions](../../README.md#installation--personal-variant) for the intended client/profile. The default is all nine skills from `skills/`; preserve existing copies and user edits before replacement, avoiding duplicate active names. Historical upstream package-manager instructions and the official marketplace listing do not install this personal branch. This skills-only mirror does not install or start Proxyman or configure MCP automatically.

## Runtime model

- The plugin itself contains skills and static references only.
- Proxyman remains a separately installed desktop application.
- Operational MCP workflows use the stdio bridge bundled with the user's local Proxyman installation, with windowed or supported headless startup.
- The operative contract is current #2840 with Rule Automation and selected-app capture
  Discover each required method and field, not tool counts, version labels or CLI parity; missing required capability stops the dependent step without old compatibility paths
- The package does not contain the Proxyman application, a license, credentials, captured traffic, or a hosted MCP server.

## Included skills

- `proxyman-download-setup`
- `proxyman-app-settings`
- `proxyman-certificates-recovery`
- `proxyman-mcp-setup`
- `proxyman-traffic-debugging`
- `proxyman-debugging-tools`
- `proxyman-license-management`
- `proxyman-cli`
- `proxyman-https-capture`

The source skill bundle is maintained at `../../skills/`. Keep the packaged `skills/` tree byte-for-byte synchronized with it before publishing a new version.

## Privacy and safety

Captured traffic can contain credentials and personal data. Keep Proxyman MCP redaction enabled for agent access; approval never permits raw secrets through tools, screenshots, clipboard, shell or config. Secret entry stays in supported native user-private prompts outside agent observation. Nonsecret updates must provably preserve existing credentials without exposing them. Sensitive local exports and destructive changes require exact approval; verify exported file metadata, not secret contents. Local export does not authorize agent disclosure.

Inspection does not authorize configuration or sends; exact harmless reversible requests need no redundant question. Preserve required system/trust/account/provider approvals. Never retry or switch bridges after denial/unknown completion; clean up only owned unchanged temporary state and distinguish saved, active and observed results. Preserve MCP client restrictions, discover existing app paths, reconcile ambiguous installers/activation and gate headless auto-launch/listener exposure before apparent read calls. Actual sends and bounded response-only Breakpoints follow the traffic skill's narrow contracts, not blanket setup permission.

Explicit Chrome remains valid with Network Extension disabled and system proxy OFF, and can coexist with verified Safari-only selected-app capture
Use `proxyman-https-capture` for complete saved/active scope, receipt/document checks and each browser's fresh flow; compatible capture does not isolate shared rules

For exact authorized safe temporary substitutions follow `proxyman-traffic-debugging`'s authoritative route admission
Dedicated Chrome-only retains ordinary admission without a marker or proof of future exclusivity; simultaneous sources require pre-interception discrimination or whole-window exclusivity for either browser
Disabled creation, complete safe content, exact match/miss tests and finite activation TTL are mandatory
Re-check scope/competitors before one trigger and disable verified own unchanged rules on every outcome, including lost tab receipt
Missing required capability stops the step without old admission, CLI/GUI readback, timers or alternate bridges
Production/auth/secret, real pauses, sends and shared OFF→ON retain their stricter boundaries

The repository's `SUBMISSION.md` is the unchanged historical upstream marketplace worksheet, not proof of personal-branch publication. See the root `EVALS.md` and `COVERAGE.md` for synthetic expectations and verification limits.
