# 购物助手

技能包位于 [`shopping-helper/`](shopping-helper/)。

核验在售商品、价格、卖家和交易条件时，优先复用已登录用户日常浏览器的受控通道（如 `web-access` CDP，覆盖 Claude Code、Codex 与 Antigravity）；未配置 `web-access` 时使用当前 Agent 自带浏览器，并按需在窗口内登录。产品规格、成分备案、国标/抽检报告和独立评测等产品事实优先通过官网与公开权威源核实，电商浏览器聚焦于入围候选的串行核价与 SKU 核验。

会话中首次打开电商页面前，Skill 会展示一条提示：说明将通过浏览器访问电商页核实价格与规格，可能使用登录态且平台可能触发验证码或临时限流，遇到时需用户手动处理。Skill 给出的建议仅供参考，价格和库存以下单时的订单确认页为准，是否购买由用户自行决定。

行为评估用例位于 [`shopping-helper/evals/cases.yaml`](shopping-helper/evals/cases.yaml)，覆盖隐式触发、品类/产品线梳理、购买必要性与时机、安全门禁与局部报告识破、SPU/SKU 与免邮门槛陷阱、跨平台（含拼多多百亿补贴）比价、跨平台浏览器串行节流、登录态漂移、常驻偏好隐私与提醒时机，以及失败恢复。

Skill 支持在用户目录 `~/.shopping-helper/profile.md`（Windows 为 `%USERPROFILE%\.shopping-helper\profile.md`）保存脱敏常驻偏好（城市级常驻地、常用平台/会员、家庭或宠物画像、消费红线），跨项目与跨平台通用且不进入仓库；仅在用户明确确认后创建或更新。

在本项目中使用该 Skill 时，Agent 会按 [`AGENTS.md`](AGENTS.md) 自动把每次咨询和推荐结果记录到 `records/`。该目录只保存在本地，不提交到仓库。Claude Code 通过 [`CLAUDE.md`](CLAUDE.md) 引用同一份规则。

若同时在 Claude Code、Codex、Antigravity 中通过外部技能仓库或本地拷贝（如 `.claude/skills/`、`.agents/skills/`）加载该 Skill，修改 [`shopping-helper/`](shopping-helper/) 后记得同步刷新各平台的安装副本。
