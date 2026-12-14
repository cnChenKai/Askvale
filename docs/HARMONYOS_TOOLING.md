# 鸿蒙官方文档与轻量开发工具

核对日期：**2026-12-14**。当前项目采用“官方资料先行、命令行优先、按需安装”的开发方式。完整 DevEco Studio 不是开始修改 Askvale 的前置条件。

## 0. 固定 HarmonyOS 7 Release 构建基线

HarmonyOS SDK `26.0.0` Release（HarmonyOS 7），compileSdkVersion、targetSdkVersion、compatibleSdkVersion 及两处工程 modelVersion 均为 `26.0.0`。保持 runtimeOS 为 HarmonyOS；首版不兼容鸿蒙 6，不擅自降级或切换 26.0.1／Beta。

| 项目 | 固定配置／推荐工具 |
| --- | --- |
| compileSdkVersion | 26.0.0 |
| targetSdkVersion | 26.0.0 |
| compatibleSdkVersion | 26.0.0 |
| hvigor/hvigor-config.json5 与根 oh-package.json5 的 modelVersion | 26.0.0 |
| runtimeOS | HarmonyOS |
| Windows 独立 Command Line Tools | 26.0.0.865（推荐） |
| 配套 Hvigor / ohpm / Node | 6.26.9 / 26.0.0.630 / 24.14.1 |

依据：[华为版本概览](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-2600/)、[配套表](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/deveco-studio-new-features-2600/)、[build-profile 字段说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile-app/)、[升级适配指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/upgrade-adaptation/)。已有本地 `build-profile.json5` 时，仅原位修改 `app.products` 的三个 SDK 字段为 `26.0.0`，保留签名及其他配置，不覆盖本机文件；缺失时才从 example 复制。

迁移后的配置尚未通过真实构建。M0：按官方升级指导审查跨版本（6.1.0→6.1.1→26.0.0）API 变更、废弃接口、版本判断（如 sdkApiVersion）、ArkUI、ArkWeb、权限、网络、生命周期、后台和安全存储；核对 `@cangjie-tpc/markdown_hybrid` 及原生库、`@lyb/media-preview`、Hypium/Hamock 和 `entry/hvigorfile.ts` 的旧测试产物兼容逻辑。先保留原依赖及 lockfile，确有不兼容才按证据最小调整，用 ohpm 重新生成锁文件，不猜虚拟机版本、不关闭检查或降级 SDK 掩盖错误。 使用配套工具实际构建并检查 HAP SDK 元数据与关键功能。

## 1. 强制规则：先获取依据，再实现平台行为

对 ArkTS／ArkUI API、组件属性、生命周期、权限、SystemCapability、系统版本差异、网络、后台、安全存储、签名和构建配置，执行以下流程：

1. **即使认为自己熟悉，也必须先查官方资料。** 训练记忆只用于形成查询，不作为平台能力或 API 签名的最终依据。
2. 通过官方知识 MCP 检索，取得相关文档正文；核对当前工程和本机 SDK 的版本。需要多个文档时批量读取。
3. 确认方法签名、参数、返回值、since 版本、权限、系统能力和适用设备。文档未说明的行为不得自行补成事实，须查 SDK 或做验证。
4. 在 [API_EVIDENCE.md](./API_EVIDENCE.md) 按功能记录简短结论与来源，再实施代码，最后用真实构建或设备检查验证。
5. 找不到依据时标记“待核实”，隔离依赖该结论的代码，继续其他可执行工作。不得用一连串猜测修改替代资料查询。

已存在且版本适用的证据可以复用，不要求每轮重复查询。纯文案、Markdown 和不涉及平台行为的普通重构无需额外平台检索。相关 SDK 升级、诊断错误或来源冲突出现后，必须重新核对。搜索词含“26.0.0”只影响相关性，不代表结果经过硬性版本过滤；必须阅读 since／版本说明。

**证据优先级：** 当前版本华为官方 API／指南正文与本机 SDK 声明 → 官方示例和发行说明 → 可追溯的第一方工具实现。社区文章、Context7 的其他资料库、AI 问答只能帮助找到线索，不能替代前两项。OpenHarmony 文档仅在确认所述能力适用于目标 HarmonyOS SDK 后使用。

## 2. 首选：华为官方“鸿蒙开发者知识 MCP”

这是华为提供的远程文档服务，可供支持 MCP 的客户端连接，不需要本机安装 DevEco Studio。它提供官方开发文档的搜索和全文获取。参见 [官方说明](https://developer.huawei.com/consumer/cn/doc/start/hosknowledgemcp-0000002664603963/)。

| 工具 | 用途 |
| --- | --- |
| `searchDocuments` | 检索 API、指南、版本说明等，返回相关片段和文档标识 |
| `getDocumentsById` | 按搜索结果的 `parent` 标识读取正文，支持批量获取 |

固定的接入地址为：

```text
https://connect-api.cloud.huawei.com/api/developerknowledge/mcp
```

### Kiro 项目配置

仓库提供 [mcp.json.example](../.kiro/settings/mcp.json.example)。按 [Kiro 官方配置文档](https://kiro.dev/docs/mcp/configuration/)，将对应 server 条目合并到本机 `.kiro/settings/mcp.json`：

```json
{
  "mcpServers": {
    "harmonyos_developer_knowledge": {
      "url": "https://connect-api.cloud.huawei.com/api/developerknowledge/mcp",
      "disabled": false
    }
  }
}
```

Kiro 使用 `url` 定义远程服务。不要照搬其他客户端的 `type`、`transport` 或 `mcp` 顶层结构；按本机 Kiro 版本确认格式。已有文件时只合并这一项，保留其他服务、凭据和设置。实际 `mcp.json` 已被 Git 忽略，模板不含秘密。

当前官方示例不要求 API Key，本次不带鉴权信息也成功验证了搜索和全文调用。若将来服务返回鉴权要求或错误，按官方说明诊断，不添加猜测的令牌。

### 连接后必须做一次只读自检

- 查看当前工具列表和实际 schema；工具名可能由 Kiro 加前缀，以实际发现结果为准。
- 搜索一个具体问题，如“26.0.0 TCPSocketServer 回环监听、关闭及权限”，不要只搜索“鸿蒙开发”。
- 用返回的 `parent` 调用全文工具，确认得到正文，记录文档标题、URL／ID 与版本依据。
- 本次服务的参数存在大小写敏感的嵌套对象。由客户端根据 schema 调用，不自行猜测扁平 `query`／`names` 参数。

**凡涉及平台 API 或行为的实现，必须阅读相关官方正文，无论搜索片段看起来是否足够。** 页面标题、网址、搜索摘要和 JavaScript 提示均不算读取正文；同版本、同用法的有效正文证据可以复用。服务暂不可用时，改用官方文档页面、CLI 文档或本机 SDK，并在进度中记录查询缺口。

## 3. DevEco CLI、工具链和本地语言服务的区别

| 组件 | 本项目如何使用 | 完整 Studio 是否为前置 |
| --- | --- | --- |
| 官方远程知识 MCP | 默认文档查询渠道 | 否 |
| DevEco CLI 的文档命令 | 已安装 CLI 时的补充查询入口 | 不应为了查询而安装 Studio |
| DevEco CLI 的基础 build／run | 优先使用独立 Command Line Tools，检查版本匹配 | 当前稳定版有独立 CLT 路径 |
| 独立 Command Line Tools（CLT） | 提供 SDK、ohpm、Hvigor、hdc 等构建与设备工具 | 可单独下载安装 |
| DevEco CLI 本地 `serve mcp`／LSP | 当前阶段可不启用，后续按实际需要评估 | 本次核对的稳定版仍依赖 Studio |
| DevEco Studio | 只在确需其图形化或专属能力时评估 | 按具体阻塞决定 |

CLI 是工具调度入口，独立 SDK 工具链仍需另行准备。CLI 的 CLT 最低版本要求不等于项目 SDK；本项目已固定 `26.0.0` Release，按上方配套表选择工具链。

来源：[DevEco CLI 项目](https://gitcode.com/openharmony-sig/deveco-cli/blob/develop/README.md)、[官方命令手册](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-deveco-cli-options/)、[获取 Command Line Tools](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-commandline-get/)。develop 文档可能领先稳定发行，优先核对已安装版本的帮助和随包资料。

## 4. Windows 的按需准备顺序

### A. 现在即可开始：Git、Kiro 与远程知识 MCP

先完成克隆、源码阅读、官方文档查询、品牌改造和能独立验证的逻辑。尚未安装 SDK 时把 ArkTS 构建标记为待执行，不要求安装整个 IDE 才能开始。

### B. 需要命令入口时安装 DevEco CLI

先检查本机 Node/npm 与目标发行的要求，再安装官方稳定渠道：

```powershell
node --version
npm --version
npm view @deveco/deveco-cli@stable version engines --json
npm install -g @deveco/deveco-cli@stable
devecocli --version
devecocli help
```

记录实际版本，不假定 `stable` 永远指向同一发行。本次核对的 `1.3.1-stable` 要求 Node.js 22 及以上；执行时重新核对所选发布包的要求。无需安装另一个 AI 编程客户端 DevEco Code 来替换 Kiro。

已安装 CLI 后可按当前命令帮助查询文档：

```powershell
devecocli docs search "TCPSocketServer"
devecocli docs read --help
```

将搜索返回的真实文档标识交给 `docs read`，按当前版本的格式读取；不要虚构文档 ID。查询在线／本地资料的选项以安装版本为准。官方概览中的示意命令不能代替实际 `devecocli` 帮助。

### C. 需要编译时准备独立工具链

从 [华为下载中心](https://developer.huawei.com/consumer/cn/download/) 取得适用于 Windows 的 Command Line Tools，检查所选发行的 SDK、Node、JDK 与签名工具要求。按实际下载包的目录配置，不伪造 Studio 安装目录。

本次核对的 CLI 稳定版支持 CLT **26.0.0 及以上**，可用以下环境变量指定真实根目录：

```powershell
$env:DEVECO_CLI_CLT_PATH = "D:\HarmonyOS\command-line-tools"
```

上面只是路径示例，应替换为包含 `version.txt` 的实际 CLT 根目录。构建／签名还需要可用的 JDK/JBR；[官方流水线文档](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-command-line-building-app/) 对 CLT 26.0.0 及以上推荐 JDK 21。先检查现有 `JAVA_HOME`／PATH，合理配置，不覆盖其他工程的环境。

**Askvale 基线现为 `26.0.0` Release。** Windows 推荐独立 CLT `26.0.0.865`，内含 26.0.0 Release SDK，配套 Hvigor 6.26.9、ohpm 26.0.0.630、Node 24.14.1；实际安装与 Java 环境按官方配套核对。 若 CLI 不能调度所选 CLT，优先直接调用匹配工具链的 `ohpm`／`hvigorw`。不回退 API 23，不自动替换为 26.0.1 或 Beta；真正不兼容的依赖和 API 按官方依据处理。

在环境、依赖、本地 build-profile 的三个 SDK 值已更新且签名配置有效后，先读取命令帮助，再构建实际 entry 模块：

```powershell
devecocli build --help
devecocli build --product default --modules entry --build-mode debug
devecocli device list
```

未配置调试签名时区分编译失败和签名缺失；按当前 CLI 的签名帮助或官方命令行签名流程使用开发者自己的材料。需要浏览器账号确认时由开发者完成，不提交证书、密码或本地配置。不要把“需要签名”直接等同于“必须安装 IDE”。

### D. 现有构建包装脚本的处理

仓库的 `hvigorw.cmd`／`hvigorw.ps1` 当前依赖 DevEco Studio 安装目录，是继承的包装方式。脚本提示未找到 Studio，仅证明此包装未适配，不证明工程无法用 CLT 构建。

执行 M0 时优先直接调用已安装 CLI／CLT 的入口；确有需要再最小化修改包装，使其支持显式 CLT 路径并保持原 Studio 路径兼容。通过已解析的工具绝对路径调用，避免同名 `hvigorw` 递归调用仓库脚本。保留真实退出码，不写入个人路径。

### E. 何时才评估完整 Studio

仅在具体任务需要已确认的 Studio 专属功能、且独立工具链不能完成该步骤时，说明：当前任务、官方依据或真实错误、已尝试的轻量替代、需要的版本和组件。不要因为缺少可选 LSP／预览能力，就停止所有开发或把完整 IDE 变成默认前提。

## 5. Agent 集成与旧工具说明

- 远程知识 MCP 和 `devecocli serve mcp` 是两个不同服务：前者读官方资料，后者提供本地代码分析等能力。不能把一个的前置条件套到另一个上。
- 可使用 CLI 自带 Skill，但先查看当前版本支持的 agent 名和安装路径。本次核对的稳定版尚不支持 `init --agent kiro`；develop 中出现的 `kiro-cli` 不代表稳定版或 Kiro IDE 已支持自动配置。不要默认执行 `init --force` 覆盖现有配置；项目规则与用户修改必须保留。
- 历史 `ask-huawei-qa` 是社区对网页 AI 问答的包装，回答可提供线索，不能冒充 API 原文。`codegenie-mcp`／`harmonyos_knowledge_search` 等旧名称不代表本机已有工具，也不是本远程服务的标准工具名。
- 此次不增加第三方文档爬虫、本地向量库或完整 IDE。后续遇到实际缺口再评估，优先使用已验证的官方渠道。

## 6. 执行结果如何记录

在 `DEVELOPMENT_STATUS.md` 分别记录：知识 MCP 自检、CLI 版本、CLT/SDK/JDK、实际构建命令、签名状态、设备验证。API 结论放入 `API_EVIDENCE.md`。读取资料、写完代码、通过编译、真机可用是不同状态，分别记录证据。
