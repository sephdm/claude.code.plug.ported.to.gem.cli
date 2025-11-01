---
description: 将 Claude Code Plugin 转换为 Gemini CLI Extension 的命令
argument-hint: "<plugin-path>"
model: sonnet
---

请使用 plugin2extension:ccp-to-gce-converter 这个 agent 来将参数 $1 指定的 Claude Code Plugin 转换为 Gemini CLI Extension。

具体操作：

1. 使用 Task 工具，subagent_type 设置为 "plugin2extension:ccp-to-gce-converter"
2. 在 prompt 中说明需要转换的 CCP 路径是：$1
3. 让 agent 按照其内部定义的转换规则执行完整的转换流程
