# SIWC 协议参考与实现边界

核对日期：**2026-12-14**。本文件记录开发入口和容易误用的差异，不是冻结的协议规范。实施前重新阅读官方正文；文档有变化时更新本文件，记录影响。未实现的接口不得在 README 中描述为已经可用。

## 官方资料

| 编号 | 资料 | 用途 |
| --- | --- | --- |
| S1 | [Registration and sign-in](https://developers.openai.com/siwc/token-sharing-open-source/sign-in) | OSS 动态注册、回调、换码、身份验证 |
| S2 | [Accounts and sessions](https://developers.openai.com/siwc/token-sharing-open-source/profiles-and-sessions) | 账号隔离、刷新、登出和撤销 |
| S3 | [Models and inference](https://developers.openai.com/siwc/token-sharing-open-source/models-and-inference) | 模型目录与 Responses 流 |
| S4 | [Preview limitations](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations) | 本路线的参数和能力限制 |
| S5 | [Errors and recovery](https://developers.openai.com/siwc/token-sharing-open-source/errors-and-recovery) | 资格、额度、网络及刷新错误 |
| S6 | [Token reference](https://developers.openai.com/siwc/token-sharing-open-source/token-reference) | 返回字段、有效期与刷新元数据 |
| S7 | [SIWC UI/UX guidelines](https://developers.openai.com/siwc/ui-ux-guidelines) | 登录按钮、套餐使用和额度提示 |
| S8 | [SIWC Terms](https://openai.com/policies/sign-in-with-chatgpt-terms/) | 应用身份、凭据、用途和用户控制 |
| S9 | [On your website](https://developers.openai.com/siwc/website) | S1 引用的 OIDC discovery / ID token 验签说明；不照搬商业客户端注册流程 |
| S10 | [Reasoning models](https://developers.openai.com/api/docs/guides/reasoning) | 多轮 reasoning 状态与可重放输出 |
| S11 | [Using your ChatGPT plan in other apps and sites](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites) | 套餐与工作区用量说明；注意 OSS 和商业应用的区别 |

## 1. 授权与身份

以下为 S1、S9 的接入要点，完整字段及错误分支以原文为准。

| 项目 | 当前官方入口／值 |
| --- | --- |
| 授权端点 | `https://auth.openai.com/api/accounts/authorize` |
| 换码和刷新端点 | `https://auth.openai.com/api/accounts/oauth/token` |
| OIDC discovery | `https://auth.openai.com/.well-known/openid-configuration` |
| 首次注册 | `client_id=dynamic_agent_client`、`agent_name_hint=Askvale`、稳定的 `ext_agent_host_id` |
| 资源 | `https://api.openai.com/v1` |
| 申请 scope | `openid profile email offline_access resource.invoke chatgpt.tokens.use.direct` |
| 回调 | `http://127.0.0.1:<port>/auth/callback` |

每次登录使用新的随机 `state`、`nonce` 和 PKCE `S256`。先启动本地监听，再打开系统浏览器；同次授权与换码必须使用完全相同的 redirect URI。后续只改变端口，不改 host、scheme 或路径。

首次回调下发的 **issued client ID** 才用于换码与保存。重登复用对应 issued ID，不再发送 `agent_name_hint`；回调若带另一个 client ID，应拒绝。换码遇到 `invalid_grant` 时丢弃 code，以本次已获得的 issued ID 重新授权，不反复新建注册。这是无 client secret 的公开客户端流程，不借用其他应用身份。

通过官方 JWKS 验签，校验 issuer、有效期、本次 nonce，以及 ID token 的 audience 是否对应 issued client ID（不是 resource），再接受 `sub`。重登的新身份必须匹配所选账号。只解码 JWT 不够。按已验证身份及 issued ID 隔离注册，不以邮箱识别工作区。以 token 端点返回的 scope 判断权限；只有获得 `chatgpt.tokens.use.direct` 才启用套餐推理。

## 2. 凭据生命周期

依据 S2、S6：同一设备的 host ID 保持稳定；多个注册分别保存，不混用 client ID 和 token。普通重登不会更换注册绑定的工作区。

刷新使用对应 issued ID 和 refresh token，遵循响应中的有效期及刷新元数据。同一注册只允许一个刷新操作；收到旋转后的 token 时原子更新整组凭据。暂时断网或服务故障不等于令牌永久失效。

登出先停止该账号的请求，再尝试 discovery 提供的 revocation endpoint，随后清理本地凭据。无法确认远端撤销时如实提示，可由用户到 ChatGPT 设置断开；不伪报撤销成功。保留必要的账号注册映射可用于再次登录。

## 3. 模型与对话

依据 S3：用 OAuth Bearer 请求 `GET https://api.openai.com/v1/models`。此路线返回 `models` 数组，读取 `slug`、`display_name`、`visibility`；展示 `visibility == "list"`，保持服务端顺序。不是通用 API 的 `data[].id` 解析方式。

推理使用 `POST https://api.openai.com/v1/responses`，选择当前账号可用的模型。最小请求由 `model`、`input` 数组、`store: false`、`stream: true` 构成。不要调用 ChatGPT `backend-api`，也不要从旧 Codex 实现复制特殊请求头。

## 4. 与通用 Responses 的差异

依据 S4：HTTP 多轮由客户端发送必要历史，不使用 `previous_response_id` 或 `conversation`。系统指令使用 `instructions` 或 developer 消息，不能直接沿用显式 system message item。

当前不接受 `temperature`、`top_p`、`max_output_tokens`、`max_tool_calls`、`background`、`metadata`、`prompt`、`truncation` 等通用参数。实施时读取完整限制表，使用字段白名单，不靠删掉少数已知字段维持兼容。

图片／文件输入需模型支持；Files 上传、音视频输入、图像生成、Code Interpreter、托管 MCP、`tool_search` 等不在当前路线支持范围。函数工具的结构也需按本路线文档另行适配。上游有对应 UI，不代表可以在 SIWC 下启用。

依据 S10：把展示文本与协议历史分开，保存需要重放的已完成输出项及关联信息；涉及 encrypted reasoning、assistant phase、工具结果时保持协议语义。具体 `include` 字段和默认行为以当前官方文档与实测为准。

## 5. 错误、用量和界面

依据 S5、S7、S11：套餐权限不足时可以保留已登录身份，但不发推理；无资格或政策限制不应陷入循环授权。429 限额错误应引导用户查看 [ChatGPT Usage](https://chatgpt.com/settings/usage)，不能凭错误码编造重置时间。503 只做有界恢复，临时故障不清空账号。

接口可能在流开始前返回非标准 `detail` 结构，也可能在部分输出后失败。错误处理保留状态码、错误码和请求 ID。不要自动把失败请求转到 API Key 计费，或自动换账号绕过限额。

首次启用时说明使用 ChatGPT 套餐；模型选择／输入区域显示当前通道，并提供用量入口。额度涉及套餐中的适用 allowance／credits，Business 还受工作区规则约束；不承诺“普通聊天无限额度”。

## 6. Askvale 的本地实现要求

以下为项目工程设计，需用本地 SDK 和真机验证，不是官方对 HarmonyOS 的兼容性保证。

- 回调服务只绑定 `127.0.0.1`，使用实际监听端口，校验方法、路径、Host 和 state。处理拒绝授权、重复回调、端口占用、超时、切后台和返回应用，并及时释放连接。参考 [华为 Socket API](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-socket/)。
- 不假定 SIWC 支持自定义 URL scheme 或 device-code。loopback 真机验证失败时记录具体条件，继续排查官方支持的方案。
- 先核对 [Asset Store Kit](https://developer.huawei.com/consumer/cn/doc/harmonyOS-guides/asset-store-kit-overview/) 的长度与访问限制，不假定整个 JWT／token 集合能放入短数据存储。可评估 HUKS 管理密钥、认证加密和应用私有文件的组合；不能退回明文保存。
- token 不进入旧 provider 的 `apiKey`、普通 Preferences、自定义请求头、日志、导出、WebDAV 或系统备份。host ID 不是 token，但属于当前安装运行环境，也不随备份或同步复制到另一设备；新设备生成自己的 host ID 并重新授权。
- 账号数据只用于 Askvale 的已授权功能，不做通用代理。后台或自动请求需要清楚说明并取得明确同意；不设置使用用户自身 ChatGPT 套餐的付费门槛。依据 S8 执行。

## 待真机确认

1. 当前鸿蒙浏览器能否完成本机 loopback 跳转，应用后台期间监听是否存活。
2. ArkTS crypto／JWKS 验证、凭据保护及大 token 长度是否满足要求。
3. 账号的实际 scope、模型目录、动态参数能力与错误结构。
4. SSE 拆包、中文编码、取消、后台限制和长回复的表现。

将结果写入 `docs/DEVELOPMENT_STATUS.md`，区分文档确认、mock 验证、模拟器验证和真机验证。
