# critical-thinking-guard

面向**工作方案、业务决策、项目规划与重要文档评审**的批判性思维协作护栏 Skill（基于 Addy Osmani《Critical thinking when agents do the work》核心方法封装）。

## 核心机制

按任务风险自动分级（低风险日常琐事静默跳过，中高风险按级启用），通过三道护栏防止“意图债（Intent Debt）”“理解债（Comprehension Debt）”与“认知投降（Cognitive Surrender）”：

1. **开工前（防意图债）**：邀请先写一句初始假设或做一轮盲点排查（Blind Spot Pass），对齐目标与受众、不做清单、客观完成标准与协作模式；支持“先出初稿”快速放行并将 AI 补全的约束显式标为 `[待确认假设]`。
2. **交付时（反黑盒与破除全绿幻觉）**：保留一手材料核查习惯、按可审查粒度分段交付，并强制附上三项自查：
   - 隐性决策与默认假设清单
   - 已验证 vs. 未覆盖边界与潜在证伪条件
   - 固定补盲追问：“还有什么被我们忽略了？”
3. **收尾前（问责与反考自测）**：针对高风险决策提供最强反方视角（Steelman）与 2–3 道贴合当前方案的反考自测题，确保你能自信地为产出辩护。

## 在 Antigravity 中部署

- **本地所有项目全局生效**：将 [`.agents/skills/critical-thinking-guard/SKILL.md`](.agents/skills/critical-thinking-guard/SKILL.md) 复制到：
  - Windows：`%USERPROFILE%\.gemini\config\skills\critical-thinking-guard\SKILL.md`
  - macOS / Linux：`~/.gemini/config/skills/critical-thinking-guard/SKILL.md`
- **仅单个项目 / 远程会话生效**：保留本仓库结构，将该文件放到项目根目录下的 `.agents/skills/critical-thinking-guard/SKILL.md`。

## 快速测试话术

- “帮我拟一份下季度的重点项目立项方案，用批判性思维帮我把关一下。”
- “我这里有一份团队提交的改版提案，帮我挑刺并找找盲点。”
