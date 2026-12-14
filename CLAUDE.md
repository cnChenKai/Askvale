# Askvale：HarmonyOS 开发约束

始终用中文沟通。完整任务见 `PROMPT.md`，进度见 `docs/DEVELOPMENT_STATUS.md`；工具与官方资料规则见 `docs/HARMONYOS_TOOLING.md`。

## 必须先查官方正文

凡新增或修改依赖 HarmonyOS／ArkTS／ArkUI 的 API、组件属性、生命周期、权限、网络、后台、安全存储、设备适配或构建配置，**无论是否自认为熟悉，都必须先取得当前版本适用的华为官方文档依据**。训练记忆、已有源码和其他 AI 的回答不能代替核验。

1. 读取项目的 SDK／API 配置，固定 HarmonyOS SDK `26.0.0` Release（HarmonyOS 7），compileSdkVersion、targetSdkVersion、compatibleSdkVersion 及两处工程 modelVersion 均为 `26.0.0`。保持 runtimeOS 为 HarmonyOS；首版不兼容鸿蒙 6，不擅自降级或切换 26.0.1／Beta。
2. 首选官方 `harmonyos_developer_knowledge`：用 `searchDocuments` 检索，再用返回的 `parent` 调用 `getDocumentsById` 获取正文。工具参数按本机实际发现的 schema，不凭记忆猜。
3. 核对方法签名、参数、返回值、since 版本、权限、SystemCapability、设备与行为变化，再对照本地 SDK。搜索词包含 `26.0.0` 不等于结果经过了版本过滤；历史 API 23 依据须复核。
4. 在 `docs/API_EVIDENCE.md` 按功能记录官方来源、适用版本和实现结论。只有链接、搜索摘要或官网 JavaScript 提示不算已读正文。
5. 同版本、同用法的有效证据可复用。SDK 升级、编译错误或来源冲突时重新查证。无法取得依据时标注待核实，隔离相关实现，继续其他可执行工作，不猜 API。

官方知识服务：`https://connect-api.cloud.huawei.com/api/developerknowledge/mcp`。Kiro 配置模板为 `.kiro/settings/mcp.json.example`，合并时保留已有配置。

服务不可用时使用官网正文、已安装 DevEco CLI 的 `docs search`／`docs read` 或本机 SDK。社区问答包装与旧 CodeGenie 工具只能作为可选帮助，不能假装本机已安装；生成式问答不是 API 原文。

## 命令行优先，工具按需安装

- 当前阶段先使用 Git、Kiro 与远程知识 MCP；完整 DevEco Studio 不是源码工作前提。
- 需要构建时优先 DevEco CLI 稳定版与独立 Command Line Tools，核对实际 Node、CLT、SDK、JDK 和项目版本。CLI 不内置全部工具链。Windows 推荐独立 CLT `26.0.0.865`，内含 26.0.0 Release SDK，配套 Hvigor 6.26.9、ohpm 26.0.0.630、Node 24.14.1；实际安装与 Java 环境按官方配套核对。已有本地 `build-profile.json5` 时，仅原位修改 `app.products` 的三个 SDK 字段为 `26.0.0`，保留签名及其他配置，不覆盖本机文件；缺失时才从 example 复制。 M0 必须审查跨版本变更与第三方依赖，执行真实构建及回归。
- CLI 基础构建和本地 `serve mcp`／LSP 的依赖不同。本次核对的稳定版本地语言服务仍需 Studio，此可选能力不阻塞其他开发。
- 仓库 `hvigorw.cmd`／`.ps1` 是旧 Studio 包装。未找到 Studio 不能证明工程必须装 IDE；优先直接调用 CLI／CLT，必要时最小化适配包装，避免递归调用自己。
- 不猜 `devecocli init --agent kiro`，不使用 `--force` 覆盖已有规则或 MCP 配置。
- 仅在具体任务确需 Studio 专属功能、且轻量替代不足时，说明官方依据或真实错误、替代尝试与所需组件，再评估安装。

## 验证和变更边界

API 依据、编译通过与真机可用分别记录。缺少工具或设备时不能伪报通过，继续独立任务并列出缺口。保留用户修改、原始版权和第三方许可，不提交签名、凭据、私人数据或本机路径。SIWC 安全与协议要求按 `PROMPT.md`、`docs/SIWC_NOTES.md` 执行。

