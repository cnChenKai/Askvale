---
inclusion: always
---

# Askvale 项目规则

Askvale（言汀）是基于 Cube Chat 的独立 HarmonyOS 原生 AI 客户端。使用 ArkTS / ArkUI，保留多服务商接入，接入官方 SIWC。先完成 HarmonyOS 7 手机闭环，再验证平板与电脑。

开始任务时读取根目录 `PROMPT.md`、`docs/DEVELOPMENT_STATUS.md` 和 `docs/HARMONYOS_TOOLING.md`；涉及授权或推理时同时读取 `docs/SIWC_NOTES.md`。这些文件提供任务、协议来源和进度，不代表功能已经实现。

- 用中文沟通。先读现有源码和本地修改，再实施小范围、可验证的变更；不要停在计划或伪代码。
- 每个阶段更新进度、真实验证结果和下一步。受阻时继续独立任务，明确缺少什么，不伪造构建或真机通过。
- **所有新增／修改的 HarmonyOS 平台行为，必须先查华为官方正文，即使自认为熟悉。** 训练记忆、已有源码、搜索摘要和 AI 问答不能替代依据。
- 首选官方 `harmonyos_developer_knowledge`：`searchDocuments` 检索，再用结果 `parent` 调用 `getDocumentsById` 读正文；入参按当前发现的 schema，不凭记忆猜。核对 since 版本、权限、SystemCapability、设备与本机 SDK。
- 实现前在 `docs/API_EVIDENCE.md` 按功能记录官方来源和适用版本。有效记录可复用；没有证据时标注待核实，继续其他任务。搜索词包含 `26.0.0` 不代表结果都适用该版本；旧 API 23 依据须复核。
- **轻量工具优先：** Git／Kiro／官方远程知识 MCP 即可开始；需要构建时优先 DevEco CLI 与独立 Command Line Tools。未发现 Studio 或旧包装脚本失败，不构成安装完整 IDE 的理由。
- CLI 基础构建、独立 CLT 和本地 MCP／LSP 的依赖分别核对。当前稳定版的本地语言服务仍需 Studio，此可选能力不阻塞其他开发；不要猜 `init --agent kiro` 或强制覆盖配置。
- 模型与 CLI／SDK 能力按当前官方资料和实际版本验证。完整 Studio 仅在具体任务确需且轻量替代不足时说明依据后评估。
- **固定开发基线：** HarmonyOS SDK `26.0.0` Release（HarmonyOS 7），compileSdkVersion、targetSdkVersion、compatibleSdkVersion 及两处工程 modelVersion 均为 `26.0.0`。保持 runtimeOS 为 HarmonyOS；首版不兼容鸿蒙 6，不擅自降级或切换 26.0.1／Beta。已有本地 `build-profile.json5` 时，仅原位修改 `app.products` 的三个 SDK 字段为 `26.0.0`，保留签名及其他配置，不覆盖本机文件；缺失时才从 example 复制。
- M0 使用配套独立 CLT，优先实际迁移构建和回归；Windows 推荐独立 CLT `26.0.0.865`，内含 26.0.0 Release SDK，配套 Hvigor 6.26.9、ohpm 26.0.0.630、Node 24.14.1；实际安装与 Java 环境按官方配套核对。 不因构建失败自动降级。
- ChatGPT SIWC 与 API Key provider、华为账号互相独立。遵循当前官方文档，使用 Askvale 自己的身份，不复制其他客户端身份。
- SIWC 凭据不得写入 `provider.apiKey`、明文 Preferences、日志、导出、二维码、WebDAV 或系统备份；先实现保护和隔离，再保存真实凭据。
- 保留原始 MIT 版权、Git 历史和第三方 NOTICE。清理上游用户入口时不得删除应保留的归属说明。
- 不自动切换计费方式，不自动轮换账号规避限额。模型与额度显示基于实际响应。
- 不覆盖用户本地改动，不提交签名和秘密；未明确授权时不推送、发布、上架或向上游提 PR。
- 人工签名、浏览器登录和真机操作需要开发者参与时，给出明确步骤；不得让用户粘贴密码或令牌到聊天。
