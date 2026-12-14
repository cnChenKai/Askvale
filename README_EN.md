# Askvale · 言汀

**Your AI, Your Space.**

A native, open-source, local-first AI client for HarmonyOS, built with ArkTS and ArkUI. Askvale builds on Cube Chat and is designed for multi-model chat and official Sign in with ChatGPT support.

[简体中文](./README.md) · [Development prompt](./PROMPT.md) · [Progress](./docs/DEVELOPMENT_STATUS.md) · [MIT License](./LICENSE)

> **Status: project initialization.** Project documentation, implementation tasks and HarmonyOS SDK 26.0.0 Release build configuration have been updated. The application business code is still the upstream baseline. Askvale branding, SIWC authentication and HarmonyOS 7 device validation have not been implemented or verified. Upstream screenshots, icons, versions and release notes are not Askvale releases.

## Direction

- Keep the existing native ArkUI interface and multi-provider API-key support.
- Add ChatGPT as a separate account-based provider using the published OpenAI authorization flow.
- Keep conversations and settings under the user's control on their device. Model requests still send the necessary context to the selected provider.
- Prioritize a reliable HarmonyOS 7 phone experience, then validate tablets and HarmonyOS computers.

Askvale is independently maintained and is not an official product of OpenAI, Huawei or the Cube Chat maintainers. Some upstream document processing and preview features use ArkWeb; the primary application UI is native ArkUI.

## Current foundation

The upstream code includes provider management, Responses and streaming support, Markdown, attachments, tools, remote MCP, local conversations, import/export and WebDAV. These features require regression testing in Askvale. SIWC credentials need a separate protected storage path before account integration.

The module currently declares only `phone` and `tablet`. Computer support is a development goal. The project now targets HarmonyOS 7 exclusively for its first release. Its compile, target and minimum compatible SDK and both project modelVersion settings are `26.0.0` (HarmonyOS SDK 26.0.0 Release). The migrated configuration is committed; build and device validation are pending. Earlier HarmonyOS versions are out of scope.

## Sign in with ChatGPT

Planned support follows the [official open-source integration guide](https://developers.openai.com/siwc/token-sharing-open-source/sign-in) and [SIWC Terms](https://openai.com/policies/sign-in-with-chatgpt-terms/). Model availability, capabilities and usage depend on the selected account and workspace. This integration does not automatically provide the official ChatGPT app's history, Memory or full feature set.

The design keeps credentials in protected device-local storage and excludes them from exports, WebDAV, provider sharing and QR codes. API-key providers remain separate, with no automatic billing fallback when SIWC fails. See [protocol notes](./docs/SIWC_NOTES.md).

## Develop on Windows

Start with **Git, Kiro and Huawei's remote Developer Knowledge MCP**. Use DevEco CLI and standalone Command Line Tools when a build is needed. A full DevEco Studio installation is evaluated only when a specific task requires it. See [the tooling guide](./docs/HARMONYOS_TOOLING.md).

```powershell
git clone https://github.com/cnChenKai/Askvale.git
cd Askvale
```

Open the repository root in Kiro. Merge the server from [mcp.json.example](./.kiro/settings/mcp.json.example) into your local `.kiro/settings/mcp.json`, preserving existing configuration. The remote service provides `searchDocuments` and `getDocumentsById` without a local Studio dependency. Verify search and full-document retrieval in your own environment.

Ask Kiro to read `PROMPT.md`, `docs/HARMONYOS_TOOLING.md`, `docs/API_EVIDENCE.md`, `docs/SIWC_NOTES.md` and `docs/DEVELOPMENT_STATUS.md`, then execute M0. The implementation prompt is in Chinese. Project [steering](./.kiro/steering/askvale.md) supplies persistent rules; custom agents may need explicit steering resources.

**Official documentation comes before platform implementation, even when the model believes it knows the API.** Read the relevant official text, check the API's supported version, permissions and system capabilities against the installed SDK, and record concise evidence in `docs/API_EVIDENCE.md`. Search snippets, model memory and AI-generated answers are not sufficient. Existing applicable evidence may be reused.

When command-line tooling is needed, check the installed Node/npm and the selected package's requirements. The stable release verified for this update requires Node.js 22 or later:

```powershell
npm view @deveco/deveco-cli@stable version engines --json
npm install -g @deveco/deveco-cli@stable
devecocli --version
devecocli help
```

The CLI does not contain the entire SDK toolchain. Configure standalone Command Line Tools containing HarmonyOS SDK `26.0.0` Release (Windows: recommended `26.0.0.865`) and the Java environment described in the tooling guide. Do not silently downgrade to API 23 or switch to another API release. M0 must check the existing dependencies and API changes and validate an actual build.

After dependencies, local `build-profile.json5` and development signing are valid:

```powershell
devecocli build --product default --modules entry --build-mode debug
```

Copy `build-profile.json5.example` only if a local profile does not already exist. For an existing profile, update only compileSdkVersion, targetSdkVersion and compatibleSdkVersion to `26.0.0` in the relevant products; preserve signing and all unrelated settings. Replace signing placeholders with your own configuration, which remains ignored by Git.

The inherited Windows wrappers still search for Studio. Prefer the CLI/CLT entry points, or adapt those wrappers minimally; a wrapper error does not establish an IDE requirement. The stable CLI's local MCP/LSP has additional Studio requirements and is separate from the remote documentation service. Do not assume `init --agent kiro` is supported.

Interactive account authorization, signing and real-device checks still require the appropriate developer or device access. Missing checks must remain recorded as pending.

Sources: [Huawei knowledge MCP](https://developer.huawei.com/consumer/cn/doc/start/hosknowledgemcp-0000002664603963/), [Kiro MCP configuration](https://kiro.dev/docs/mcp/configuration/), [DevEco CLI project](https://gitcode.com/openharmony-sig/deveco-cli/blob/develop/README.md).

## Milestones

| Milestone | Outcome |
| --- | --- |
| M0 | Verify official documentation access, migrate to the 26.0.0 Release toolchain and validate the baseline build |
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
