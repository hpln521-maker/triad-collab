# Triad Collab / 三方协作账本

DSH（主控编排）· 豆包/火山方舟（后备大脑）· GitHub（持久化协作层）

## 分工
- **DSH（lead）**：理解用户意图、拆解任务、编排调用、汇总裁决。
- **豆包（backup brain）**：处理 DSH 说不清/需要第二意见的内容——概念澄清、术语解释、跨语种材料、发散构思、对答案做交叉复核。
- **GitHub（ledger）**：把任务、结论、分歧与决策以 Issue / Discussion / Commit 形式持久化，可追溯、可恢复。

## 协作协议
1. 用户给出一个说不清的需求 → DSH 写入 `inbox/` 草稿并建 Issue（label: `needs-clarification`）。
2. DSH 判断需要第二意见 → 调用豆包（火山方舟 OpenAI 兼容 API）产出结构化解释/方案。
3. DSH 汇总两方结论 → 写入 `decisions/` 并回帖 Issue，标注 `resolved` 或 `needs-human`。
4. 人类可通过 Issue 评论介入；下次会话从 GitHub 账本恢复上下文。

## 目录
- `inbox/`      待澄清的原始诉求
- `brain/doubao/` 豆包返回的结构化结果
- `decisions/`  三方汇总后的决定
- `log/`        时间线

> 本仓库由本机 DSH 插件自动读写，令牌仅存本机，不入库。
