# 鸿蒙 API 与工具链依据

## 用法

新增或修改依赖 HarmonyOS 平台行为的实现前，先检索并阅读华为官方正文，再补充下表。记录按功能／API 组归并，不必逐行建档。已读取、版本适用且仍有效的记录可以复用；SDK 升级、文档冲突或相关编译错误出现时重新核对。

检索摘要、模型记忆、社区代码和另一个 AI 的回答不能单独作为平台结论。官网显示 JavaScript 提示也不等于读到了文档。查询与取全文的方法见 [HARMONYOS_TOOLING.md](./HARMONYOS_TOOLING.md)。

## API 实施记录

当前提交只完善开发约束和工具接入，尚未进行新的应用 API 适配。实施时删除示例行或新增实际记录。

| 日期／任务 | API／行为与源码位置 | 官方文档标题、URL 或可复取 ID | 适用 SDK／since 版本 | 权限／SystemCapability／生命周期限制 | 采用的实现与验证结果 |
| --- | --- | --- | --- | --- | --- |
| 待实施 | 示例：本地回调监听 | 填实际读过的官方正文，不填猜测链接 | 核对本机 SDK，未知则写待核实 | 根据原文记录，不适用则注明 | 区分文档确认、编译、mock、真机 |

## 工具接入核查记录

### 2026-12-14 · 官方知识 MCP

- 依据：[华为官方接入文档](https://developer.huawei.com/consumer/cn/doc/start/hosknowledgemcp-0000002664603963/)。
- 远端地址：`https://connect-api.cloud.huawei.com/api/developerknowledge/mcp`。
- 本次在准备文档的环境中完成只读 `tools/list`、`searchDocuments`、`getDocumentsById` 验证；请求未携带账号令牌或 Cookie。
- 实际发现工具为 `searchDocuments` 和 `getDocumentsById`。工具参数存在嵌套对象，应使用实时 schema，不能凭记忆省略包装层。
- 示例查询取得 [Navigation 页面路由](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-navigation-jump) 的正文。此记录验证检索与全文链路，不表示 Askvale 的 Navigation 实现或目标设备已经验证。
- 开发者本机 Kiro 尚需合并配置并确认连接。当前环境的网络成功不替代本机连通性检查。

### 2026-12-14 · DevEco CLI 的轻量路径

- 官方安装入口：[DevEco 产品页](https://developer.huawei.com/consumer/cn/deveco-studio/)。
- 实现依据：[项目 README](https://gitcode.com/openharmony-sig/deveco-cli/blob/develop/README.md) 与 [npm 固定版本元数据](https://registry.npmjs.org/@deveco/deveco-cli/1.3.1-stable) 对应的官方发布包。本次只读取包信息、README 和相关实现，未执行安装。
- 该稳定版支持独立 Command Line Tools 路径 `DEVECO_CLI_CLT_PATH`；CLI 不包含完整 SDK 工具链。其本地 LSP／MCP 路径仍检查 Studio 依赖。
- 版本标签可能变化。执行时重新确认版本、对应 README、CLT／JDK 要求；不把 develop 分支新增能力当成已安装稳定版能力。
- Askvale 的 `6.1.0(23)` 工程与所选 CLT 的实际兼容性、Windows 构建和真机运行仍待本地验证。
