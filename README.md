<h1 align="center">Askvale · 言汀</h1>

<p align="center"><strong>Your AI, Your Space.</strong></p>

<p align="center">
面向 HarmonyOS 的原生、开源、本地优先 AI 客户端。<br>
基于 ArkTS 与 ArkUI，保留多模型对话能力，计划接入官方 Sign in with ChatGPT。
</p>

<p align="center">
<a href="./README_EN.md">English</a> ·
<a href="./PROMPT.md">开发任务</a> ·
<a href="./docs/DEVELOPMENT_STATUS.md">开发进度</a> ·
<a href="./LICENSE">MIT License</a>
</p>

> **开发状态：项目初始化。** Askvale 基于 [Cube Chat](https://github.com/LongLiveY96/chatcube) 的开源快照独立开发。项目说明、开发任务及 26.0.0 Release 构建配置已更新，应用业务代码仍是上游基线；Askvale 品牌改造、ChatGPT 登录和 HarmonyOS 7 真机验证尚未完成。仓库中的上游截图、图标、版本号和历史更新记录不代表 Askvale 已发布版本。

## Askvale 要做什么

让鸿蒙用户在原生界面中选择模型、组织对话、管理自己的数据。项目优先完成 HarmonyOS 7 手机上的日常使用，再完善平板与鸿蒙电脑体验。

- **原生交互：** 沿用 ArkTS / ArkUI 工程，完善适合手机与大屏的布局。
- **多种接入方式：** 保留自带 API Key 的服务商接入，新增独立的 ChatGPT 账号接入方式。
- **官方授权：** 计划通过 OpenAI 公布的 SIWC 开源客户端流程使用符合条件的 ChatGPT 套餐。
- **本地优先：** 对话和设置由用户在设备上管理；调用模型时，所需上下文仍会发送给用户选择的服务商。同步和工具访问由用户配置。
- **独立品牌：** Askvale 与 Cube Chat 分别维护，不是 OpenAI、华为或上游作者的官方产品。

## 已有基础与开发目标

以下“已有基础”指仓库中存在对应上游代码，不等于已经在 Askvale 上完成回归测试。

| 能力 | 当前状态 |
| --- | --- |
| ArkUI 对话界面、手机和平板布局 | 已有上游实现，待回归 |
| OpenAI / Anthropic / Gemini 等协议与自定义服务商 | 已有上游实现，待回归 |
| Responses、流式回复、Markdown、附件、工具与远端 MCP | 已有上游实现，具体能力依服务商而异 |
| 本地会话、导入导出、WebDAV | 已有上游实现；接入 SIWC 前须隔离凭据 |
| Askvale 名称、图标、包名和隐私说明 | 待改造 |
| 官方 Sign in with ChatGPT | 待实现与真机验证 |
| HarmonyOS 7 手机 | 首要适配和验收目标 |
| HarmonyOS 7 平板 | 在手机闭环之后验证 |
| 鸿蒙电脑 | 后续目标；当前模块仅声明 `phone`、`tablet` |

核心 UI 为原生 ArkUI。上游也使用 ArkWeb 处理部分文档或预览场景，后续会按实际需要保留或优化这些组件。

## 关于 ChatGPT 登录

SIWC 是独立的账号授权方式，与 OpenAI API Key 分开管理。开发将遵循 [OpenAI 开源接入文档](https://developers.openai.com/siwc/token-sharing-open-source/sign-in) 和 [SIWC 条款](https://openai.com/policies/sign-in-with-chatgpt-terms/)。

计划支持账号授权、动态模型列表、流式对话以及安全的凭据刷新。可用模型、功能和额度以 OpenAI 返回结果及账号／工作区权限为准。它不会自动带来官方 ChatGPT 的聊天历史、Memory 或完整应用功能。

ChatGPT 凭据将保存在设备本地的受保护存储中，不进入聊天备份、WebDAV、服务商分享或二维码。其他 API Key 接入仍可独立使用；应用不会在 SIWC 失败后自动切换到另一个计费方式。

协议事实与官方资料见 [SIWC_NOTES.md](./docs/SIWC_NOTES.md)。在完成真机验收前，请将这一能力视为开发目标。

## 在 Windows 上开始开发

当前采用 **Kiro + 华为官方知识 MCP + 按需准备的 DevEco CLI／独立 Command Line Tools**。完整 DevEco Studio 按具体必要性评估，开始阅读和修改源码不要求先安装整个 IDE。完整配置见 [HARMONYOS_TOOLING.md](./docs/HARMONYOS_TOOLING.md)。

### 1. 克隆并用 Kiro 打开

```powershell
git clone https://github.com/cnChenKai/Askvale.git
cd Askvale
```

先准备 Git 和 Kiro。项目已将构建基线设为 **HarmonyOS SDK `26.0.0` Release（HarmonyOS 7），compileSdkVersion、targetSdkVersion、compatibleSdkVersion 及两处工程 modelVersion 均为 `26.0.0`。保持 runtimeOS 为 HarmonyOS；首版不兼容鸿蒙 6，不擅自降级或切换 26.0.1／Beta。** Windows 推荐独立 CLT `26.0.0.865`，内含 26.0.0 Release SDK，配套 Hvigor 6.26.9、ohpm 26.0.0.630、Node 24.14.1；实际安装与 Java 环境按官方配套核对。 配置已更新，迁移构建与真机验证待 M0 完成。

### 2. 接入官方知识 MCP

华为的远程知识服务提供 `searchDocuments` 和 `getDocumentsById`，可搜索并读取官方文档，不依赖本机 Studio。使用仓库中的 [配置模板](./.kiro/settings/mcp.json.example)：

```powershell
if (!(Test-Path .kiro/settings/mcp.json)) {
    Copy-Item .kiro/settings/mcp.json.example .kiro/settings/mcp.json
}
```

已有配置时让 Kiro 合并 `harmonyos_developer_knowledge` 条目，保留其他服务。保存后检查连接，并完成一次搜索与取全文。真实配置被 Git 忽略；模板只包含公开服务地址。接入依据见 [华为官方说明](https://developer.huawei.com/consumer/cn/doc/start/hosknowledgemcp-0000002664603963/) 和 [Kiro 配置文档](https://kiro.dev/docs/mcp/configuration/)。

### 3. 给 Kiro 的启动指令

```text
请完整读取 PROMPT.md、README.md、docs/HARMONYOS_TOOLING.md、
docs/API_EVIDENCE.md、docs/SIWC_NOTES.md 和 docs/DEVELOPMENT_STATUS.md。
按更新后的 M0 开始：先检查工作区，合并并验证华为官方知识 MCP，再按需准备 CLI／独立工具链。
所有新增或修改的鸿蒙平台行为，即使你认为自己熟悉，也必须先查官方正文、核对版本并记录依据。
当前尽量不装完整 DevEco Studio；不要因为旧包装脚本或可选 LSP 依赖它就停止开发。
直接修改代码并验证，每完成一个阶段更新进度；缺少构建或真机条件时如实列出，继续独立任务。
```

[`.kiro/steering/askvale.md`](./.kiro/steering/askvale.md) 提供常驻规则。自定义 agent 可能需要显式配置 steering 资源，首次仍请发送上面的启动指令。机制说明见 [Kiro 官方文档](https://kiro.dev/docs/steering/)。

### 4. 需要构建时再准备工具链

DevEco CLI 当前稳定发行要求 Node.js 22 及以上。先查实际版本，再安装和查看帮助：

```powershell
npm view @deveco/deveco-cli@stable version engines --json
npm install -g @deveco/deveco-cli@stable
devecocli --version
devecocli help
```

CLI 调用的 SDK／构建工具需要另行准备，优先使用包含 `26.0.0` Release SDK 的独立 Command Line Tools。按 [工具指南](./docs/HARMONYOS_TOOLING.md) 检查 CLT、工程 SDK、JDK、依赖和调试签名；配置有效后可执行：

```powershell
devecocli build --product default --modules entry --build-mode debug
```

已有本地 `build-profile.json5` 时，仅原位修改 `app.products` 的三个 SDK 字段为 `26.0.0`，保留签名及其他配置，不覆盖本机文件；缺失时才从 example 复制。 示例签名占位值不能直接使用，真实配置保持本地。现有依赖、新 SDK 行为与构建结果仍需 M0 验证。

仓库继承的 `hvigorw.cmd`／`.ps1` 仍查找 Studio，其失败不等于项目必须安装完整 IDE。Kiro 会优先使用 CLI／CLT 入口，必要时最小化适配包装。本地语法分析 MCP 与远程知识 MCP 的依赖不同，详见工具指南。

系统浏览器 OAuth 回调、切后台和凭据保护仍需要真机验证；工具链轻量化不改变这些验收要求。

## 官方文档约束

项目要求新增或修改鸿蒙平台实现前，取得官方正文依据，核对 since 版本、权限、系统能力和本机 SDK，并写入 [API_EVIDENCE.md](./docs/API_EVIDENCE.md)。有效记录可以复用；没有证据时明确标注待核实，继续其他可执行工作。

搜索摘要、模型记忆和 AI 问答不能代替正文。搜索词包含 `26.0.0` 也不保证返回内容适用于该版本。规则同时写入 `PROMPT.md`、Kiro steering 和 `CLAUDE.md`，并通过开发记录与验收清单检查。

## 开发路线

| 阶段 | 交付结果 |
| --- | --- |
| M0 · 资料与轻量基线 | 验证官方知识查询，完成 26.0.0 Release 工具链、API 迁移与基线构建检查 |
| M1 · 独立应用 | 修改品牌与应用身份，解除上游华为登录门槛，整理外部入口 |
| M2 · 授权验证 | 安全凭据基础、系统浏览器登录、本地回调和身份校验 |
| M3 · 对话闭环 | 动态模型、专用 SIWC 请求适配、多轮流式对话 |
| M4 · 稳定性 | 刷新、退出、错误恢复、备份隔离与回归验证 |
| M5 · 手机验收 | 在 HarmonyOS 7 真机上完成首版检查，生成可复现构建说明 |
| M6 · 多设备完善 | 验证平板与鸿蒙电脑，逐项记录尚缺的设备测试 |

详细任务和验收标准见 [PROMPT.md](./PROMPT.md)。本阶段先保证登录和日常聊天可靠；同步增强、更多工具和视觉细节随后推进。

## 仓库导航

| 路径 | 用途 |
| --- | --- |
| `AppScope/` | 应用身份、名称和图标 |
| `entry/src/main/module.json5` | 设备类型、权限、Ability 与元数据 |
| `entry/src/main/ets/pages/`、`components/` | 页面与界面组件 |
| `entry/src/main/ets/services/` | 请求、账户、数据库、备份及工具服务 |
| `entry/src/main/ets/models/`、`viewmodels/`、`state/` | 数据模型、状态和业务协调 |
| `entry/src/main/resources/` | 字符串、配置和原始资源 |
| `entry/src/ohosTest/` | 现有设备测试入口 |
| `PROMPT.md` | 交给 Kiro 的完整实施任务 |
| `docs/HARMONYOS_TOOLING.md` | 官方文档查询与轻量工具链配置 |
| `docs/API_EVIDENCE.md` | 平台 API 的官方依据与验证结果 |
| `docs/DEVELOPMENT_STATUS.md` | 可续接的阶段记录与验收结果 |

## 反馈与贡献

欢迎通过 [Issues](https://github.com/cnChenKai/Askvale/issues) 提交问题或建议。报告问题时说明设备、系统版本、复现步骤和脱敏日志，不要提交账号令牌、API Key、签名证书或私人对话内容。

## 上游与许可证

感谢 [LongLiveY96/chatcube](https://github.com/LongLiveY96/chatcube) 及其贡献者提供的原生客户端基础。Askvale 基于该项目继续开发，保留 Git 历史和原始 [MIT 许可证](./LICENSE)，包括 `Copyright (c) 2026 longlivey`。

`CHANGELOG.md` 与既有发布记录目前属于上游历史。上游的商店、邀测、赞助和社群不作为 Askvale 的下载或支持渠道；新版本的发布信息以本仓库为准。
