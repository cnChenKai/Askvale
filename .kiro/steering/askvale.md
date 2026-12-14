---
inclusion: always
---

# Askvale 项目规则

Askvale（言汀）是基于 Cube Chat 的独立 HarmonyOS 原生 AI 客户端。使用 ArkTS / ArkUI，保留多服务商接入，接入官方 SIWC。先完成 HarmonyOS 7 手机闭环，再验证平板与电脑。

开始任务时读取根目录 `PROMPT.md` 和 `docs/DEVELOPMENT_STATUS.md`；涉及授权或推理时同时读取 `docs/SIWC_NOTES.md`。这些文件提供任务、协议来源和进度，不代表功能已经实现。

- 用中文沟通。先读现有源码和本地修改，再实施小范围、可验证的变更；不要停在计划或伪代码。
- 每个阶段更新进度、真实验证结果和下一步。受阻时继续独立任务，明确缺少什么，不伪造构建或真机通过。
- API、SDK 和模型能力不凭记忆猜测。查本地 SDK 与官方资料；`CLAUDE.md` 所列 MCP 仅在实际可用时使用。
- 运行在 HarmonyOS 7 上与提升 `compatibleSdkVersion` 是不同决策，不盲目升级或重写现有工程。
- ChatGPT SIWC 与 API Key provider、华为账号互相独立。遵循当前官方文档，使用 Askvale 自己的身份，不复制其他客户端身份。
- SIWC 凭据不得写入 `provider.apiKey`、明文 Preferences、日志、导出、二维码、WebDAV 或系统备份；先实现保护和隔离，再保存真实凭据。
- 保留原始 MIT 版权、Git 历史和第三方 NOTICE。清理上游用户入口时不得删除应保留的归属说明。
- 不自动切换计费方式，不自动轮换账号规避限额。模型与额度显示基于实际响应。
- 不覆盖用户本地改动，不提交签名和秘密；未明确授权时不推送、发布、上架或向上游提 PR。
- 人工签名、浏览器登录和真机操作需要开发者参与时，给出明确步骤；不得让用户粘贴密码或令牌到聊天。
