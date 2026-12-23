# Codex → Sonnet

任务：独立审查共享文档的权限、审批、测试边界和待确认项。

输入：阅读 MASTER_CONTEXT、DEVELOPMENT_RULES、DECISIONS、CURRENT_TASK 及相关文档。

输出：将发现、依据和建议写入 .ai/reports/sonnet/。默认只读，禁止修改共享状态文件。 报告由审查者本人提交，或经明确授权由 Codex 代为存档。报告建议须经用户批准后才能成为正式决定。

## 共同规则

所有 AI，包括 Codex、Claude、DeepSeek 和 ChatGPT，均不得执行 Roblox 游戏内测试或声称完成实际游戏测试。静态检查必须明确标为静态检查。游戏内测试由用户本人执行，未经用户实际测试不得标记功能通过游戏测试。

用户测试记录须包含测试日期、被测提交哈希、测试内容、测试结果和用户反馈。

只有用户本人针对具体事项的明确表态才构成批准。沉默、默认同意、合并 PR 和其他 AI 的转述均不构成批准。审查建议须经用户明确批准才能成为正式决定。

Codex 在用户授权范围内维护共享状态。Claude 和 DeepSeek 默认只读，可在各自报告目录提交独立报告，或由 Codex 经明确授权代为存档。审查者不得修改 DECISIONS.md、PROGRESS.md、CURRENT_TASK.md 或 MASTER_CONTEXT.md。

AI 游戏内测试未执行。用户是否已完成游戏测试：待用户提供记录。用户实际测试结果：尚未提供。收到用户记录后按日期、提交哈希、内容、结果和反馈记录；AI 不得声称自行执行测试。静态检查不能替代用户测试，未经用户实际测试不得标记功能为最终完成。

Gameplay testing: NOT PERFORMED — RESERVED FOR USER.
