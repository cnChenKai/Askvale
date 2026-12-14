# Askvale · 言汀

**Your AI, Your Space.**

A native, open-source, local-first AI client for HarmonyOS, built with ArkTS and ArkUI. Askvale builds on Cube Chat and is designed for multi-model chat and official Sign in with ChatGPT support.

[简体中文](./README.md) · [Development prompt](./PROMPT.md) · [Progress](./docs/DEVELOPMENT_STATUS.md) · [MIT License](./LICENSE)

> **Status: project initialization.** This revision establishes the project documentation and implementation tasks. The application code is still the upstream baseline. Askvale branding, SIWC authentication and HarmonyOS 7 device validation have not been implemented or verified. Upstream screenshots, icons, versions and release notes are not Askvale releases.

## Direction

- Keep the existing native ArkUI interface and multi-provider API-key support.
- Add ChatGPT as a separate account-based provider using the published OpenAI authorization flow.
- Keep conversations and settings under the user's control on their device. Model requests still send the necessary context to the selected provider.
- Prioritize a reliable HarmonyOS 7 phone experience, then validate tablets and HarmonyOS computers.

Askvale is independently maintained and is not an official product of OpenAI, Huawei or the Cube Chat maintainers. Some upstream document processing and preview features use ArkWeb; the primary application UI is native ArkUI.

## Current foundation

The upstream code includes provider management, Responses and streaming support, Markdown, attachments, tools, remote MCP, local conversations, import/export and WebDAV. These features require regression testing in Askvale. SIWC credentials need a separate protected storage path before account integration.

The module currently declares only `phone` and `tablet`. Computer support is a development goal. The build-profile example targets and requires `6.1.0(23)`; validate the installed SDK before changing either SDK value. The HarmonyOS marketing version does not determine an API number by itself.

## Sign in with ChatGPT

Planned support follows the [official open-source integration guide](https://developers.openai.com/siwc/token-sharing-open-source/sign-in) and [SIWC Terms](https://openai.com/policies/sign-in-with-chatgpt-terms/). Model availability, capabilities and usage depend on the selected account and workspace. This integration does not automatically provide the official ChatGPT app's history, Memory or full feature set.

The design keeps credentials in protected device-local storage and excludes them from exports, WebDAV, provider sharing and QR codes. API-key providers remain separate, with no automatic billing fallback when SIWC fails. See [protocol notes](./docs/SIWC_NOTES.md).

## Develop on Windows

Install Git, Kiro and a DevEco Studio installation with the SDK needed by this project. Kiro edits the project; DevEco provides the HarmonyOS build, signing and debugging tools.

```powershell
git clone https://github.com/cnChenKai/Askvale.git
cd Askvale
if (!(Test-Path build-profile.json5)) {
    Copy-Item build-profile.json5.example build-profile.json5
}
```

Open the repository root in DevEco Studio, synchronize dependencies, install the required SDK and configure your own development signing. The example certificate paths and passwords are placeholders. Local `build-profile.json5` is already ignored by Git.

Open the same folder in Kiro and ask it to read `PROMPT.md`, `README.md`, `docs/SIWC_NOTES.md` and `docs/DEVELOPMENT_STATUS.md`, then execute the milestones beginning with M0. The implementation prompt is in Chinese and contains the authoritative project task list.

The repository includes [Kiro steering](./.kiro/steering/askvale.md). If using a custom agent, explicitly configure the steering resources when required by [Kiro's documentation](https://kiro.dev/docs/steering/).

Once the environment is configured:

```powershell
.\hvigorw.cmd tasks --no-daemon
.\hvigorw.cmd assembleHap --no-daemon
```

Set `DEVECO_STUDIO_HOME` for a non-default DevEco location. Confirm build arguments with the installed toolchain. Huawei QA and CodeGenie MCP tools mentioned in `CLAUDE.md` are optional and are not installed by cloning this repository.

Signing, interactive account authorization and device checks may need developer participation. Browser loopback callbacks and application background behavior must be tested on a real device.

## Milestones

| Milestone | Outcome |
| --- | --- |
| M0 | Inspect and build the upstream baseline |
| M1 | Establish Askvale identity and remove upstream account gating |
| M2 | Validate official authorization with protected credential storage |
| M3 | Deliver dynamic models and multi-turn streaming chat |
| M4 | Verify refresh, logout, error handling and backup isolation |
| M5 | Complete the HarmonyOS 7 phone acceptance checks |
| M6 | Validate tablet and computer behavior |

See [PROMPT.md](./PROMPT.md) for implementation details and [DEVELOPMENT_STATUS.md](./docs/DEVELOPMENT_STATUS.md) for evidence and outstanding work.

## Contributing and attribution

Use this repository's [Issues](https://github.com/cnChenKai/Askvale/issues) for feedback. Remove credentials, signing material and private conversation content from reports.

Askvale is based on [LongLiveY96/chatcube](https://github.com/LongLiveY96/chatcube). Its Git history and original [MIT License](./LICENSE), including `Copyright (c) 2026 longlivey`, are retained. The existing changelog and release notes describe upstream history. Upstream store, beta, community and donation links are not Askvale distribution or support channels.
