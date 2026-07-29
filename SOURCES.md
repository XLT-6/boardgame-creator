# 来源与改写说明

## 直接研究的原型

- 注册表仓库：`majiayu000/claude-skill-registry`
- 原型名称：`boardgame-design`
- 注册表路径：`skills/productivity/boardgame-design/`
- 注册表页面：https://github.com/majiayu000/claude-skill-registry/tree/main/skills/productivity/boardgame-design
- 上游仓库：`fil512/upship`
- 上游路径：`.claude/skills/boardgame-design/`
- 上游页面：https://github.com/fil512/upship/tree/main/.claude/skills/boardgame-design
- 上游作者标记：`fil512`
- 获取与核查日期：2026-07-29

注册表目录实际只包含 `SKILL.md` 与 `metadata.json`；其中 `SKILL.md` 声称存在三个 `references/` 文件，但镜像未收录。依据 metadata 的 `source_url`，另行完整阅读上游同目录的：

- `SKILL.md`
- `references/eurogame-principles.md`
- `references/balance-methodology.md`
- `references/design-checklist.md`

## 许可证与归属

注册表根目录为 MIT，但仓库声明该许可证仅适用于注册表代码/流水线，`skills/**` 的第三方内容保留原许可证与版权，不被重新许可。原型 `metadata.json` 明确记录：

- `license: NOASSERTION`
- `copyright: Copyright belongs to upstream author(s)`
- `distribution: restricted`
- 未经上游明确许可，不应按 MIT 内容复用。

上游 `fil512/upship` 仓库根目录未展示独立许可证文件。基于未知/受限许可证，本 Skill 不复制原型段落、示例或专有的 UP SHIP! 检查项，只吸收抽象工作方法并进行独立中文重写。本文件保留来源与归属说明。

## 原型分析

### 触发与流程

原型通过“设计机制、阵营平衡、资源经济、规则清晰度、试玩与系统迭代”触发。主流程覆盖核心循环、资源经济、非对称阵营、平衡、分阶段试玩和规则书。

### 可保留并重写的方法

- 从核心循环、关键约束和张力点建立设计；
- 用来源、消耗与转换分析资源流和行动经济；
- 检查机会成本、严格优势、滚雪球、先手与陷阱选项；
- 采用单人、引导式、陌生人/盲测的递进试玩；
- 观察行为并记录时长、决策、胜率和规则疑问；
- 一次改变一个主要变量；
- 区分实际平衡与感知公平；
- 让规则按游玩顺序组织并覆盖时序与边界情况。

### 不适合作为通用标准的内容

原型以德式策略游戏为默认，倾向低随机、无淘汰、间接冲突、多胜利路线、可预测时长、阵营至少三条策略、资源稀缺与效率优化。这些可用于部分策略游戏，却不适合直接约束欺骗、派对、叙事、战术冲突、淘汰制或高戏剧性游戏。

### 原型缺口

缺少对谈判与承诺、撒谎与信誉、隐藏信息的可推理性、合作游戏的单人指挥、派对节奏、叙事分支、直接攻击后的参与感、团队沟通、轻量家庭门槛以及混合类型取舍的系统方法。本 Skill 为这些体验增加独立分支。

## 其他说明

参考文件中列出的第三方文章仅作为上游原型自身的参考书目被观察，本 Skill 未复制其文本，也不依赖其内容才能运行。示例均为本 Skill 新写的简化原型，只用于展示流程。
