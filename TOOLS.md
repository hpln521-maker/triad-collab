# 三方协作工具 / Agent tools

由本机 dsh-go 插件 `local-triad` 在引擎内注册，DSH 主控可直接调用。

## ask_doubao（豆包后备大脑）
- 参数：`prompt`（要交给豆包的内容）、可选 `model`（火山方舟模型 ID）
- 用途：说不清、需第二意见、概念澄清、跨语种材料、交叉复核
- 密钥：从 DSH 凭据服务的 `ARK_API_KEY` 读取，不入库、不回显

## github_ledger（GitHub 账本）
- `action=issue`：写入 Issue（title/body/label）
- `action=log`：追加本地时间线 log/triad.jsonl
- `action=sync`：git commit + push
- `action=issues`：列出全部 Issue

## App 原生入口
- 输入框胶囊「问豆包」「记入账本」
- 状态条与面板「三方协作」（对话详情 → 插件 / 全部功能）

## 协作流
1. 用户给出模糊诉求 → DSH 建 Issue（needs-clarification）
2. DSH 调 ask_doubao 得到结构化第二意见
3. DSH 汇总 → 回帖 Issue + decisions/，标 resolved 或 needs-human
4. sync 推送，下次会话从账本恢复
