# Askvale · 言汀：Kiro 开发任务

## 任务与交付

你是本仓库的实施开发者。请在现有 Cube Chat Fork 上直接开发 **Askvale（言汀）**：使用 ArkTS / ArkUI，保留多服务商接入，通过 OpenAI 官方 Sign in with ChatGPT（SIWC）使用用户授权的 ChatGPT 套餐。

先完成 HarmonyOS 7 手机上的可靠登录与多轮对话，再完善平板和鸿蒙电脑。保持现有架构中可复用的部分，不另起一个 Flutter、Android 或网页聊天壳工程。

**本任务要求修改代码、构建、验证和持续记录，不止提交方案。** 按 M0—M6 推进。M0—M5 是首版主线；在关键设备或账号条件暂缺时，可继续独立的实现工作，但把真实验证标记为待完成。

开始前完整读取：

1. `README.md`：产品方向与当前公开状态。
2. `docs/SIWC_NOTES.md`：官方协议入口、边界和资料。
3. `docs/DEVELOPMENT_STATUS.md`：已完成工作、阻塞和下一步。
4. `docs/HARMONYOS_TOOLING.md` 与 `docs/API_EVIDENCE.md`：强制官方资料依据、知识 MCP 接入及轻量工具链路线。
5. `CLAUDE.md`：与本任务一致的开发约束。
6. 当前目录及相关子目录中实际存在的开发约束。

用户最新明确要求优先于本文中可调整的产品选择。发现协议或 SDK 资料变化时更新文档与实现，不把本提示词当成不会变化的官方规范。

## 一、已确定的产品决策

| 项目 | 决策 |
| --- | --- |
| 名称 | Askvale；中文名“言汀” |
| 仓库 | `https://github.com/cnChenKai/Askvale` |
| 定位 | 原生、开源、本地优先的多模型 AI 客户端 |
| 技术 | ArkTS / ArkUI；遵循现有工程模式 |
| SDK 与最低系统 | HarmonyOS SDK `26.0.0` Release（HarmonyOS 7），compileSdkVersion、targetSdkVersion、compatibleSdkVersion 及两处工程 modelVersion 均为 `26.0.0`。保持 runtimeOS 为 HarmonyOS；首版不兼容鸿蒙 6，不擅自降级或切换 26.0.1／Beta。 |
| 开发环境 | 官方文档先行；Kiro + 远程知识 MCP；构建按需使用 DevEco CLI／独立 CLT，完整 Studio 按具体必要性评估 |
| 身份 | 独立于 Cube Chat、OpenAI、华为的应用 |
| 包名建议 | `io.github.cnchenkai.askvale`；若开发者已创建应用身份或签名，以其真实配置为准 |
| 平台顺序 | 鸿蒙手机 → 平板 → 鸿蒙电脑；不能因有响应式布局就宣称全部验证完成 |
| 授权方式 | 官方 OSS SIWC 直连，与 API Key 模式分开 |
| 数据原则 | 本地管理；模型调用所需内容发往所选服务商；同步为用户选择 |
| 许可 | 保留 MIT 原始版权、Git 历史及第三方 NOTICE |

品牌色可先使用深松绿 `#123C36`、翡翠绿 `#35B89A`、薄荷青 `#A7E8D4`、暖瓷白 `#F5F7F4`、墨青黑 `#101E1C`。保证对比度、深浅色和可读性，保留上游主题选择。正式图标由开发者另行提供；缺少素材时做清楚标记的简洁占位图，不阻塞核心开发，也不使用 OpenAI 或上游图标冒充 Askvale。

## 二、工作方式

- 先检查 `git status`，保留现有未提交修改。可创建独立的本地工作分支；不重置历史、不覆盖开发者配置。未经另行授权不推送、发布、上架或向上游提 PR。
- 开始每个阶段时只说明目标和关键不确定性，然后实施。完成后更新进度文件，写出真实验证结果与下一步，继续可执行任务。
- 小范围修改，沿用现有 MVVM／服务组织方式。先解决能阻碍登录和聊天的实际问题，不大规模重排无关代码、不升级全部依赖。
- 查询代码优先用 `rg`。对新增或修改的 ArkTS／ArkUI API、权限、SDK、网络、后台、安全存储及构建行为，**无论是否自认为熟悉，都必须先获取适用版本的华为官方正文依据**，并核对本机 SDK；OpenAI 协议以当前官方文档为依据。
- 不假设 Node 的 `http`、`crypto`、`Buffer`、文件系统或浏览器 DOM API 可在 ArkTS 应用中运行。文档示例先做平台适配；新增依赖须检查鸿蒙支持、许可和包大小。
- 默认接入官方 `harmonyos_developer_knowledge`，先 `searchDocuments`，再用返回 `parent` 调用 `getDocumentsById` 获取正文；参数以实时 schema 为准。搜索摘要、模型记忆、社区例子和其他 AI 的回答不能单独作为 API 证据。
- 实现前把符号、官方来源、since／适用版本、权限和关键限制写入 `docs/API_EVIDENCE.md`，同版本有效证据可复用。工具不可用时读官网正文、CLI 文档或 SDK；缺少依据就标注待核实，隔离相关实现，继续其他工作，不猜 API。
- 查询返回的“最新文档”仍须匹配本项目 SDK，搜索词里的 `26.0.0` 不是服务端版本过滤；历史 API 23 依据须重新核对。相关编译失败或文档冲突时先核对定义和版本，不连续试猜。
- 当前阶段尽量不安装完整 DevEco Studio。先使用远程知识 MCP 和轻量 CLI／独立工具链；某个可选 LSP 功能不可用，或旧包装未找到 Studio，不应阻塞全部开发。
- 无法编译、没有设备或账号时如实记录，并继续其他互不依赖的工作。缺少工具不等于通过验收，mock 不等于真实授权成功。
- 只有签名、账户交互、设备调试和必须由开发者决定的外部权限才请求人工参与。一次列清必要步骤，其他实现选择自行合理决定。
- 不输出真实 token、授权 URL、私人提示词、证书或密码。调试只保留脱敏的错误类别、请求 ID、耗时和状态。

## 三、仓库基线与必须检查的路径

文档初始化基线：`fd729d0f5c607763adc8ce054ad29171c66c78dc`。后续执行应重新读取当前文件，不假设行号和内容不变。

下表中 `ets/` 表示 `entry/src/main/ets/`。

| 范围 | 路径 | 已观察到的基线问题或复用价值 |
| --- | --- | --- |
| SDK | `build-profile.json5.example`、`hvigor/hvigor-config.json5`、`oh-package.json5` | 上游为 `6.1.0(23)`；Askvale 已将模板和开发态配置设为 `26.0.0`，迁移构建与 API 适配待验证 |
| 应用身份 | `AppScope/app.json5`、两级资源目录 | 仍是上游包名、vendor、名称和图标 |
| 模块 | `entry/src/main/module.json5` | 仅 `phone`、`tablet`，含上游华为 client ID |
| 启动与登录 | `ets/entryability/EntryAbility.ets`、`ets/pages/LoginPage.ets`、`ets/services/AccountService.ets` | 当前以华为账号状态决定能否进入主页，不是 ChatGPT 登录 |
| Provider | `ets/models/ChatModels.ets`、`ets/config/PresetProviders.ets`、`ets/viewmodels/ProviderViewModel.ets` | 复用选择和配置 UI，新增独立认证方式 |
| 请求 | `ets/services/AIApiService.ets`、`ets/services/HttpService.ets` | 已有 Responses/SSE，但通用参数、任意 URL/header 和日志不能直接用于 SIWC |
| 会话 | `ets/viewmodels/ChatViewModel.ets`、`ets/pages/chat/`、`ets/services/ChatTaskOrchestratorService.ets` | 复用发送、停止和状态处理；审查所有附加模型请求 |
| 服务装配 | `ets/services/ServiceRegistry.ets` | 按现有生命周期注册新增服务 |
| 数据库／偏好 | `ets/services/DatabaseService.ets`、`ets/services/PreferencesService.ets` | 旧 API Key 存在普通字段中，不能用来保存 SIWC token |
| 导出／分享／同步 | `ets/services/ImportExportService.ets`、`ProviderShareCodec.ets`、`WebDAVSyncService.ets` | 旧导出可包含 API Key，必须排除 SIWC 凭据 |
| 系统备份 | `entry/src/main/resources/base/profile/backup_config.json`、`ets/entrybackupability/` | 当前允许备份恢复，需明确排除凭据文件和相应恢复数据 |
| 大屏布局 | `ets/config/LayoutProfile.ets`、`ets/pages/Index.ets`、`ets/pages/ChatPage.ets` | 已有布局基础，优先增量适配 |
| 测试 | `entry/src/ohosTest/ets/test/` | 已有模板入口，不代表业务已覆盖 |

### 不可直接复用的细节

1. `AIApiService` 上游 Responses 请求会带 `max_output_tokens` 等字段，存在基于模型名称猜能力的逻辑。SIWC 要使用独立白名单序列化，不能仅把 token 当成 API Key 填进去。
2. `AIApiService` 有 URL 和请求正文日志，`HttpService` 有响应头／错误正文日志。新增认证和 SIWC 请求必须先隔离或脱敏这些路径。
3. 旧导出默认行为可能包含 secrets；分享还可能带自定义 headers。SIWC 的敏感数据不能进入这些通用对象，即便用户选择“包含 API Key”也不导出 OAuth 凭据。
4. `AccountService` 的华为账户与 ChatGPT 注册互不等价，不共享“已登录”布尔值或存储空间。
5. `chatbox.db`、`chatbox_preferences`、分享格式中的 `chatcube` 可能属于持久化或兼容标识。区分它们与界面文案，不能全局替换造成数据损坏。

## 四、M0：官方资料与轻量开发基线

### 实施

1. 先检查 Git 工作区、Windows 与 Kiro，读取项目实际 SDK、构建配置和依赖。把资料查询与源码工作启动起来，不以安装完整 IDE 为开始条件。
2. 将 `.kiro/settings/mcp.json.example` 的官方知识服务条目合并到本机 `.kiro/settings/mcp.json`，保留已有配置；确认 Kiro 实际发现工具。完成一次“搜索 → 返回 parent → 取正文”的只读自检，并核对 since 版本。配置未生效时记录具体操作，不伪称已经连接。
3. 读取 `docs/HARMONYOS_TOOLING.md`。需要 CLI 时检测 Node/npm，使用官方 `@deveco/deveco-cli@stable`，记录实际版本和帮助；按需安装，不执行覆盖用户配置的广泛 init。Kiro 可以直接通过终端调用 CLI，不能猜自动安装目标名。
4. 使用包含 HarmonyOS SDK `26.0.0` Release 的独立 Command Line Tools。Windows 推荐独立 CLT `26.0.0.865`，内含 26.0.0 Release SDK，配套 Hvigor 6.26.9、ohpm 26.0.0.630、Node 24.14.1；实际安装与 Java 环境按官方配套核对。 不得自动回退 API 23 或采用其他 API 版本；CLI 调度不兼容时优先直接调用匹配 CLT 的原生入口。
5. 已有本地 `build-profile.json5` 时，仅原位修改 `app.products` 的三个 SDK 字段为 `26.0.0`，保留签名及其他配置，不覆盖本机文件；缺失时才从 example 复制。 两处工程 `modelVersion` 同样为 `26.0.0`，`runtimeOS` 保持 `HarmonyOS`。同步根目录及模块现有依赖。调试签名优先使用当前 CLI／官方命令行流程及开发者自己的材料。缺少签名与编译能力不足分别记录。
6. 检查旧 `hvigorw.cmd`／`.ps1`：当前包装查找 Studio，不代表项目必须使用 Studio。优先直接调用已安装 CLI／CLT 的真实入口；需要改包装时增加显式 CLT 路径并保留原模式，避免同名脚本递归和硬编码个人路径。
7. 核对 product/module 和工具版本后尝试构建。例如当前 default／entry 配置可采用：

```powershell
devecocli build --help
devecocli build --product default --modules entry --build-mode debug
```

8. 使用 CLT 原生命令时按其官方文档与本机任务列表执行，不把仓库的 Studio 包装误认为独立 CLT 入口。记录真实工具链路径、版本、命令、返回码和脱敏错误，区分上游问题、环境缺失与本次回归。
9. 本次核对的稳定版 `1.3.1-stable` 的 `devecocli serve mcp`／LSP 仍依赖 Studio；这是可选本地语言服务，不是远程文档 MCP 的依赖。此时先用文档、SDK 与构建反馈推进，不为了启用它就安装完整 IDE；版本变化后重新核对。
10. 仅在当前任务确需已核实的 Studio 专属功能、且轻量替代不足时，说明官方依据／实际错误、尝试过的替代、需要的版本和组件，再评估安装。缺设备、签名或浏览器人工授权不自动构成 IDE 必须性。
11. 按官方升级指导审查跨版本（6.1.0→6.1.1→26.0.0）API 变更、废弃接口、版本判断（如 sdkApiVersion）、ArkUI、ArkWeb、权限、网络、生命周期、后台和安全存储；核对 `@cangjie-tpc/markdown_hybrid` 及原生库、`@lyb/media-preview`、Hypium/Hamock 和 `entry/hvigorfile.ts` 的旧测试产物兼容逻辑。先保留原依赖及 lockfile，确有不兼容才按证据最小调整，用 ohpm 重新生成锁文件，不猜虚拟机版本、不关闭检查或降级 SDK 掩盖错误。 详见 [华为升级适配指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/upgrade-adaptation/)。
12. 检查 `.gitignore`，不提交签名、token、本机配置和生成物。纯源码阶段可以继续，但所有未执行的编译和真机项明确标记待验证；后续必须补齐首版验收。

### 完成标准

官方资料查询链路与本地环境记录可复现，已有平台决策附证据；用 26.0.0 Release SDK 完成真实 debug 构建，检查生成包 SDK 元数据及关键路径回归；若受阻，记录具体错误或缺少的工具／签名条件，继续独立任务，但 M0 保持未完成。不能将环境缺失写为“编译通过”，也不能把完整 Studio 变成默认前提。

## 五、M1：建立独立的 Askvale 应用

### 实施

1. 修改显示名、应用身份、资源、通知、分享页脚和关于页。版本号使用独立的开发版本策略，不把上游 1.3.1 当成 Askvale 已发布版本。新 bundle 对应独立应用和沙箱，不能直接读取 Cube Chat 私有数据；已有数据通过用户主动导出／导入迁移。Askvale 身份确定后保持包名与签名稳定，后续 `versionCode` 单调增长。
2. 解除启动时对上游华为账号的强制依赖。未登录 ChatGPT 也能进入主页、查看本地数据、使用 API Key 服务商。处理华为 client ID／账号 SDK 相关配置的保留或移除，保证启动与构建正常；不要冒用上游应用 ID。
3. 搜索包名、`Cube Chat`、`ChatCube`、作者域名与 UI 中的推广链接。至少检查：

   - `BackgroundRunGuardService.ets`、`ChatNotificationService.ets` 的硬编码 bundle；
   - `AboutPage.ets`、`InvitationPage.ets`、`SupportDevelopmentPage.ets`；
   - `LoginPage.ets`、`PrivacyPolicyPage.ets` 的旧隐私协议；
   - `ConversationExportService.ets`、`ShareService.ets`、`WebDAVService.ets`；
   - 中文／默认字符串、桌面卡片、二维码和资源中的上游入口。

4. 取消上游邀测、赞助、社群、返利和更新入口作为 Askvale 的用户入口。反馈指向本仓库。保留代码归属、LICENSE、第三方 NOTICE 和标注清楚的历史记录，不做粗暴字符串替换。
5. 在用户可见页面提供真实的本地数据、服务商传输和账号处理说明。缺少正式隐私页面时可以实现应用内说明，不编造发布地址或法律主体。
6. 新增独立的 ChatGPT 接入入口，准备账号和权限状态 UI；此时没有实现授权就显示开发状态，不能用假登录结果。

### 完成标准

应用以独立 Askvale 身份启动，基础浏览和至少一种已有 API Key 服务商可用；登录门槛及旧入口已处理，MIT 归属保持完整。开发者没有可用 API Key 时先完成 mock 回归，将真实服务测试标为待验证；不要求为验证购入服务或把密钥粘贴到聊天中。

## 六、M2：先打通安全的官方授权

这是首版最关键的验证阶段。开始前阅读 `docs/SIWC_NOTES.md` 的 S1、S2、S6、S9，以及当前 SDK 的网络、生命周期和安全存储资料。

### 建议的职责划分

可以使用下列名称，也可依现有结构调整；目标是职责分离，不是为了目录数量进行重构。

| 模块 | 责任 |
| --- | --- |
| `SiwcAuthService` | 授权事务、PKCE、回调、换码、身份验证 |
| `LoopbackCallbackServer` | 仅本机的短生命周期 HTTP 回调与资源清理 |
| `SiwcAccountStore` | 账号元数据、issued ID、host ID、激活状态 |
| `SecureCredentialStore` | 受保护凭据读写、原子替换、删除和备份隔离 |
| `SiwcTokenManager` | 有效期、单次并发刷新、撤销、失效处理 |
| `SiwcProvider`／`SiwcTransport` | 专用模型目录和推理请求，与 API Key 路线隔离 |

普通 provider 对象最多保留 `authMode` 和账号记录引用，不持有可导出的 OAuth token。按 `(issuer, verified subject, issued client ID)` 区分注册；相同邮箱不合并账号或工作区。

### 先做好保护，再接收真实 token

1. 查明 HUKS／安全资产服务的当前能力、密文长度、访问控制与备份行为。可采用设备保护的密钥配合认证加密和应用私有文件；验证随机数、nonce／IV 和认证失败处理。不自行发明加密算法，不把短数据存储当作无限长度 token 仓库。
2. 保证凭据原子保存，恢复时能识别损坏或不属于当前设备的状态。保护能力不可用时明确报错，不降级到明文。临时 code、verifier 和 pending auth 尽量只保存在内存中。
3. 在通用导出、同步、分享、系统备份及日志中加入明确隔离；先用测试数据确认覆盖，再操作真实账号。
4. 认证／推理请求不能继承任意用户 base URL 或 custom headers。正式凭据只发往文档允许的 HTTPS 来源；禁止跨源重定向携带 Authorization。本地 HTTP 仅用于官方 loopback 回调。

### 授权流程

实现 S1 的完整公开客户端流程，包括新的 state／nonce／PKCE、稳定 host ID、首次注册与重登的区别、issued client ID 验证、ID token 验签和返回 scope 检查。

回调监听仅绑定本机，校验路径、方法、实际端口和请求大小；处理网络拆包、拒绝授权、伪造 state、重复回调和超时。无关的 favicon 请求或错误请求不能误触发换码，也不能轻易关闭正常事务。成功、取消和失败都释放监听、连接、计时器和临时状态。

打开系统浏览器进行用户交互，不在应用内收集密码、Cookie 或要求粘贴 token。回调页面不加载外部资源，也不回显敏感参数。新登录验证完整成功后再替换活动账号，失败不得破坏已有账号。

真机先验证“启动监听 → 切浏览器 → 完成授权 → 收到回调 → 回到应用”的最小链路，再投入大规模界面美化。不要假定自定义 scheme、device-code 或借用其他客户端 ID 是可用的替代路线。后台行为必须依据 HarmonyOS 官方能力和实际验证，不通过虚构后台用途保活。

### 完成标准

- 真机完成有效登录，并能显示经过验证的账号与套餐权限状态；缺少推理 scope 的账号不允许推理。
- 相同注册重登和新增账号互不覆盖；取消或错误回调不会污染已保存身份。
- 关闭重开应用后能安全恢复已授权状态；日志和所有备份／分享路径中没有 token。
- 若缺设备或登录操作，代码与 mock 测试可继续，但本阶段必须标记“待真机授权验证”。

## 七、M3：实现多轮流式对话

依据 S3、S4、S10 实施，不将一般 OpenAI SDK 示例不加区分地移植到 SIWC。

1. 动态获取模型，按当前账户的目录结构展示并保存选择；切换注册时刷新目录。模型不可用时给出选择入口，不静默换到另一个模型。只显示经过确认的能力和可调参数。
2. 用专用白名单构造 SIWC Responses 请求。最小文本闭环先通过，再逐个加入支持的能力；不把共享 provider 的任意 JSON 参数拼进来。
3. 把应用的系统提示转换成此路线接受的指令形式。HTTP 每轮发送必要上下文，不能以服务端会话存储替代本地历史。
4. 复用现有消息 UI，但独立保存能重放的 Responses 输出项。展示文本不等于完整协议历史；正确处理 reasoning、最终输出及之后可能启用的工具关联。编辑、重试、删除和截断时维护历史一致性，不重复附加半成品事件。
5. 实现有状态 SSE 解析：处理 UTF-8 字符跨块、LF／CRLF、多行 data、一次接收多个事件、一个事件拆成多次接收、注释和未知事件。只有有效的 `response.completed` 才标记成功；HTTP 200、`[DONE]` 或 EOF 不单独代表成功。`response.failed`、`response.incomplete`、`error`、用户取消与异常断流分别处理。
6. 保留“停止生成”、已收到的部分文本和可理解的错误状态。输出开始后不自动重发整轮，避免重复请求；重试由明确操作触发。
7. 支持新建、选择模型、至少三轮对话、重新进入会话和应用重启。消息中保存使用的 provider／注册引用，避免后台操作误用另一个账户；跨账号继续旧会话须明确用户的发送选择。
8. 审查自动标题、摘要、建议问题、翻译等所有附加推理入口。SIWC 首版默认关闭未获明确同意的后台／自动请求，或通过清楚的设置启用；它们也必须走同一 token manager、能力和错误处理。
9. 用官方规范的登录入口和简洁的“使用 ChatGPT 套餐”状态区分 API Key 模式，提供用量入口。账号权限错误不得偷偷切换计费方式。

### 范围控制

首版优先文本多轮。保留其他 provider 已有附件、工具与生图功能；在 SIWC 下隐藏或禁用未经当前协议验证的能力，并说明原因。手机核心稳定后再按模型能力加入图片、文件和客户端执行工具。不要通过隐藏错误把不支持的功能伪装成可用。

### 完成标准

真实账号的动态模型列表、连续多轮、停止、重进会话能完成；完整协议状态可正确重放。普通 API Key 的原有对话路径不因新增 SIWC 受损。

## 八、M4：账户生命周期、恢复和回归

1. 按 S2、S5、S6 实现到期处理与刷新。每个注册的并发请求共享一次刷新结果；成功原子替换 token 集合，防止旋转竞争、旧响应覆盖和刷新死循环。
2. 登出、切换账户和取消登录均停止对应请求，清除相关内存缓存和 pending transaction；切换或取消不删除其他已保存注册的受保护凭据。通过会话代次或等价机制，防止在途刷新／推理回调把已登出的账号重新写回。用户聊天数据的保留或删除由明确操作决定。
3. 登出按官方撤销流程处理。网络不可用时仍可完成本地登出，如实区分“本地已退出”和“远端撤销未确认”。
4. 按真实状态码、错误码和数据结构处理失败。401 不能无限刷新；403 资格／政策问题不循环授权；429 不编造恢复时间；503 使用有界退避。临时故障不清除仍可能有效的凭据。
5. 处理流中错误、后台被系统终止和重启恢复，避免发送任务永远停在“正在生成”。后台续收先有明确设置和必要授权；不保证系统允许无限后台。
6. 检查导出 JSON/ZIP、服务商分享、二维码、WebDAV、系统备份恢复、日志及诊断。即便导出选择“包含密钥”，SIWC 凭据及其密文也不能离开设备。host ID 也不能复制为另一设备的 host ID；恢复出的 provider 引用若缺少本机有效注册，应显示需要重新授权。
7. 普通 API Key 的导出策略可在兼容现有格式的前提下改为默认不含密钥、明确选择；不得悄悄删除用户配置或破坏旧备份导入。

### 有意义的验证

优先使用现有测试框架，围绕新增的认证、请求构造和并发状态写测试，不为简单文案创建形式化测试。禁止以字符串搜索源码代替行为验证。

| 测试范围 | 必须覆盖 |
| --- | --- |
| OAuth | PKCE 已知向量；state／nonce 不匹配；伪签名、错误 issuer／audience、过期 ID token；缺 issued ID；用户拒绝；回调重放；scope 缺失 |
| 账号 | 同邮箱不同注册；新登录失败不覆盖旧账户；退出或切换中发生迟到回调 |
| 凭据 | 保护读写、原子替换、密文损坏、安全能力失败、日志和备份不泄露 |
| 刷新 | 同账号并发只刷新一次；旋转更新；终结错误与网络错误区分；登出竞争 |
| 请求 | 动态模型解析；请求白名单；上游 temperature／max_output_tokens／custom headers 不泄入；不向任意 URL 发 token |
| 流式 | 中文跨块、多事件、多行 data、unknown event、completed／failed／incomplete／error、异常断流、取消、部分输出后失败 |
| 历史 | 三轮对话；重启恢复；编辑／重试后不重放半成品；账号引用不串用 |
| 回归 | 原有一种 API Key provider、会话读写、备份导入、基础页面与主题 |

使用脱敏 fixture 和 mock 服务验证故障路径，真实 token 不写入测试样例或快照。通用 TypeScript 测试通过不能代替 ArkTS 构建和真机网络验证。没有设备时清楚保留该验证缺口。

## 九、M5：HarmonyOS 7 手机首版验收

1. 检查新安装、升级、首次打开、无登录／无网络、恢复网络和重启流程。
2. 验证系统浏览器登录、应用前后台、键盘与安全区、返回导航、浅深色、大字体、横竖屏和长回复滚动。
3. 完成 `docs/DEVELOPMENT_STATUS.md` 中的首版验收清单，记录真实设备型号和系统版本，不提交个人设备 ID。
4. 运行实际构建和必要回归，记录命令、返回码、产物路径以及未验证范围。可生成本地调试 HAP；签名证书、配置和秘密保持本地。
5. 更新 README 中状态、运行步骤与实际能力。Askvale 已有截图才能作为新品牌展示；旧截图要标注来源或替换。更新独立的版本记录，同时保留上游历史。

**完成定义：** 在目标手机上，用户能安装 Askvale、主动通过官方流程授权、选择真实可用模型、连续多轮对话、停止回复、重启恢复、正确登出；账号凭据不会随备份或日志外泄。没有真机证据就不能宣称手机首版全部完成。

## 十、M6：平板与鸿蒙电脑

手机主线通过后，沿用现有布局适配平板和鸿蒙电脑。核实电脑对应的官方设备类型、SDK、API 可用性与签名要求，再修改 module 声明；不要只加一个字符串就标记支持。

检查分栏／导航、窗口缩放、键盘快捷键、鼠标／触控板、焦点、文件选择和窗口生命周期。每种设备分别检查浏览器回调、token 保护与网络行为；不能把手机成功结果直接当成电脑验证。

设备暂缺时完成可静态检查的适配，明确列出未验项目。共享聊天可以继续利用经过审查的导出／WebDAV，但**OAuth 凭据不跨设备同步**，每台设备独立授权。同步增强与新工具不阻塞已经验证的首版。

## 十一、每次交付和中断恢复

在 `docs/DEVELOPMENT_STATUS.md` 维护任务状态、关键决策、具体变更、验证证据、剩余缺口和下一条可执行任务。新会话先读它，再读本提示词，继续未完成阶段，不重新启动整套设计。

阶段汇报使用以下结构，保持简洁：

1. 本轮实现了什么，涉及哪些核心文件。
2. 实际验证了什么：命令、结果及 mock／模拟器／真机范围。
3. 尚未验证或受阻的事项，以及原因。
4. 下一步会继续执行什么；确需人工时给出准确操作。

提交前检查 diff，只包含本任务相关改动，不包含本机配置、生成日志或秘密。按最小可靠闭环推进，不能以 UI 占位、伪代码、TODO 或绕过官方授权来宣布任务完成。
