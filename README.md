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

> **开发状态：项目初始化。** Askvale 基于 [Cube Chat](https://github.com/LongLiveY96/chatcube) 的开源快照独立开发。本次初始化整理了项目说明与开发任务，应用代码仍是上游基线；Askvale 品牌改造、ChatGPT 登录和 HarmonyOS 7 真机验证尚未完成。仓库中的上游截图、图标、版本号和历史更新记录不代表 Askvale 已发布版本。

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

### 准备环境

1. 安装 Git、Kiro，以及能支持项目 SDK 的 DevEco Studio。Kiro 负责编辑与开发任务，DevEco Studio 提供 HarmonyOS SDK、构建、签名和调试环境。
2. 当前 `build-profile.json5.example` 中的 `targetSdkVersion` 和 `compatibleSdkVersion` 均为 `6.1.0(23)`。先检查本机 SDK 并建立可构建基线，再决定是否升级；不要根据“HarmonyOS 7”名称猜测 API 数字。
3. 准备鸿蒙真机或合适的模拟器。系统浏览器 OAuth 回调、切后台和设备凭据保护需要真机验证。

### 克隆和配置

在 PowerShell 中执行：

```powershell
git clone https://github.com/cnChenKai/Askvale.git
cd Askvale
if (!(Test-Path build-profile.json5)) {
    Copy-Item build-profile.json5.example build-profile.json5
}
```

用 DevEco Studio 打开仓库根目录，安装所需 SDK、同步依赖，并配置你自己的调试签名。示例中的证书路径和密码只是占位值，不能直接使用；`build-profile.json5` 已被 Git 忽略。

再用 Kiro 打开**同一个仓库根目录**，发送：

```text
请完整读取 PROMPT.md、README.md、docs/SIWC_NOTES.md 和 docs/DEVELOPMENT_STATUS.md。
按照 PROMPT.md 执行 Askvale 开发，从 M0 的环境和上游基线检查开始，随后推进首版任务。
直接修改代码并验证，不要只输出计划。保留现有未提交修改，每完成一个阶段更新进度文件。
需要我完成签名、账号登录或真机操作时，再给出具体步骤；其余可执行工作继续推进。
```

[`.kiro/steering/askvale.md`](./.kiro/steering/askvale.md) 提供简短的项目常驻规则。自定义 Kiro agent 可能需要显式配置 steering 资源，首次仍请发送上面的启动指令。机制说明见 [Kiro 官方文档](https://kiro.dev/docs/steering/)。

### 构建入口

仓库已有 Windows 包装脚本。在 SDK、依赖和签名配置有效后，可先检查任务，再尝试构建：

```powershell
.\hvigorw.cmd tasks --no-daemon
.\hvigorw.cmd assembleHap --no-daemon
```

脚本会查找本机 DevEco Studio，非默认安装位置可配置 `DEVECO_STUDIO_HOME`。具体构建参数以本机任务列表和工具版本为准。`CLAUDE.md` 中列出的华为问答、CodeGenie MCP 是可选工具，仓库不包含它们的安装或授权；未配置时使用官方文档和本机构建工具。

## 开发路线

| 阶段 | 交付结果 |
| --- | --- |
| M0 · 基线检查 | 确认 SDK、依赖、源码结构与构建结果，记录问题 |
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
| `docs/DEVELOPMENT_STATUS.md` | 可续接的阶段记录与验收结果 |

## 反馈与贡献

欢迎通过 [Issues](https://github.com/cnChenKai/Askvale/issues) 提交问题或建议。报告问题时说明设备、系统版本、复现步骤和脱敏日志，不要提交账号令牌、API Key、签名证书或私人对话内容。

## 上游与许可证

感谢 [LongLiveY96/chatcube](https://github.com/LongLiveY96/chatcube) 及其贡献者提供的原生客户端基础。Askvale 基于该项目继续开发，保留 Git 历史和原始 [MIT 许可证](./LICENSE)，包括 `Copyright (c) 2026 longlivey`。

`CHANGELOG.md` 与既有发布记录目前属于上游历史。上游的商店、邀测、赞助和社群不作为 Askvale 的下载或支持渠道；新版本的发布信息以本仓库为准。
