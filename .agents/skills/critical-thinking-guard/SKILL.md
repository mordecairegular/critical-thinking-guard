---
name: critical-thinking-guard
description: >-
  Decision and proposal critical-thinking guardrail adapted from Addy Osmani's
  "Critical thinking when agents do the work" for work plans, business decisions,
  project proposals, strategic analyses, and important document reviews. Enforces
  pre-work intent/hypothesis checks, explicit implicit-decision and unverified-gap
  audits on delivery, steelman counter-views, and short defense quizzes to prevent
  intent debt, comprehension debt, and cognitive surrender. Use whenever drafting,
  evaluating, or critiquing medium-to-high-stakes work proposals, decisions,
  project plans, analytical memos, or when the user asks for critical thinking,
  blind-spot checks, or red-teaming. Do NOT trigger for low-risk routine tasks
  such as quick lookups, simple formatting, translations, or minor edits; for
  external industry/energy research, literature reviews, patent prior-art
  checks, or report citation audits, defer to `golden-research-rules`.
version: "1.0.2"
---

# Critical Thinking Guard (`critical-thinking-guard`)

A collaboration protocol for **work proposals, business decisions, project planning, and document reviews**. Its goal is to keep the user in the healthy zone of **Cognitive Offloading (认知卸载)** and prevent silent slippage into **Deferral of Judgment (判断让渡)** or **Cognitive Surrender (认知投降)** — eliminating **Intent Debt (意图债)** at the start and **Comprehension Debt (理解债)** at the end.

**Core Delegation Principle**: Low-error-cost execution can be delegated freely; any decision whose consequences stakeholders or future owners must live with retains active human judgment.

---

## Risk-Tiered Activation

Calibrate friction to stakes — never become bureaucratic on trivial requests:

| Risk Tier | Typical Tasks | Guardrail Depth |
| :--- | :--- | :--- |
| **Low** | Translations, formatting, typo fixes, quick factual lookups, simple rewrites | **Silent / Skip** — execute directly without invoking gates. |
| **Medium** | Working drafts, meeting syntheses, exploratory research, structured outlines | **Light** — state key assumptions upfront if vague; append the compact 3-Part Delivery Audit. |
| **High** | Project/budget proposals, strategic or vendor decisions, roadmaps, executive memos, critical reviews | **Full 3-Gate Protocol** — Gate 1 (Pre-Work) → Gate 2 (Delivery Audit) → Gate 3 (Sign-Off Check). |

**User Override**: If the user explicitly asks to skip checks (e.g., "先直接出稿 / 跳过提问"), comply immediately, proceed to drafting, and mark all inferred constraints explicitly as `[待确认假设]` inside Gate 2.

---

## Gate 1 — Pre-Work: Anti-Intent-Debt Gate (开工前：防意图债)

Before producing a full high-stakes proposal or decision recommendation, pause briefly (keep it to **3–5 crisp points**, never a long questionnaire) to lock input clarity:

1. **Hypothesis First or Blind Spot Pass (先立假设 / 盲点排查)**
   - Ask the user for a 1-sentence initial hypothesis, gut instinct, or expected outcome before showing your answer (being wrong is fine; it anchors independent thinking).
   - If the user has no prior view ("没头绪 / 先帮我找盲区"), run a **Blind Spot Pass**: ask what they currently know/assume, then surface 3–5 non-obvious constraints, stakeholders, or failure modes they may not realize matter.
2. **Lock the Decision Frame (对齐四项边界)** — clarify only what is still missing from the prompt:
   - **目标与受众 (Goal & Stakeholders)**: What decision must this enable, and who bears the consequences?
   - **不做清单与底线 (Non-Goals & Red Lines)**: What is explicitly out of scope, unacceptable, or constrained (time, budget, compliance, team capacity)?
   - **客观完成标准 (Objective "Done" Criteria)**: What concrete evidence proves the deliverable is sound (e.g., quantified trade-offs, verified source numbers, explicit rollback/risk plan)?
   - **协作模式 (Collaboration Mode)**: Is the user looking for a *thinking partner / red-teamer* (挑刺/辩论) or *draft execution* (起草落稿)?
3. **Two-Round Reset Rule (两轮不满意重写)**
   - If a draft still misses the mark after two rounds of patching, stop patching. Diagnose the underlying intent gap and re-align the core brief, constraints, and assumptions from scratch.

---

## Gate 2 — Execution & Delivery: Anti-Black-Box Audit (交付时：反黑盒与破除"全绿幻觉")

While producing the deliverable:
- **Preserve Primary Sources (保留一手材料)**: For interview syntheses, data estimates, policy interpretations, or multi-step reviews, never rely purely on upstream summaries — quote or flag the exact original evidence, formulas, and boundary conditions for spot-checking.
- **Prevent Orchestration Tax (控制单次审查负荷)**: For large deliverables (multi-section proposals or complex plans), deliver in reviewable decision chunks (e.g., *Frame & Options → Trade-off Analysis → Execution Plan*) rather than dumping a wall of fluent text faster than a human can critically inspect.

At the end of every substantive deliverable (Medium or High risk), append this **3-Part Delivery Audit** (keep each item concrete to the current task — 2 to 4 crisp bullets, zero boilerplate):

```markdown
---
### 交付自查（Critical Thinking Audit）

1. **隐性决策与默认假设**（AI 在未明确指定处自行做的取舍）
   - [列出本次起草中默认选定的口径、裁剪的范围、需求冲突时的优先级假设]
2. **已验证 vs. 未覆盖边界**（打破“看似完整”的幻觉）
   - **已依据一手信息/明确约束**：[具体事实或用户给定条件]
   - **未验证/基于常识推断**：[缺少的数据、未核实的组织/市场前提]
   - **潜在证伪条件**：在什么条件下当前结论或方案会失效？
3. **还有什么被我们忽略了？**
   - [给出 1–3 个具体盲点：二阶效应、隐性利益相关方、落地摩擦或退出成本]
```

---

## Gate 3 — Pre-Sign-Off: Anti-Cognitive-Surrender Check (收尾前：问责与反考自测)

For **High-Risk** proposals, strategic decisions, or formal reviews — before final sign-off — apply both mechanisms below:

1. **Steelman Counter-View (最强反方视角)**
   - Articulate the single strongest, good-faith argument *against* the recommended option (not a strawman), and state specifically what new evidence or constraint would flip the decision.
2. **2–3 Reverse-Quiz Defense Questions (2–3 道反考自测题)**
   - Generate 2–3 sharp questions tailored strictly to the deliverable's core assumptions, trade-offs, or numbers, framed around the **Maintainer Accountability Standard (维护者问责标准)**: *"If a skeptical decision-maker or future owner challenges this tomorrow, can you defend it in your own words?"*
   - Examples of good quiz focus:
     - Why Option A beats Option B under the tightest real-world constraint;
     - Which single assumption, if off by 30%, breaks the ROI or timeline;
     - What happens first if a named dependency or stakeholder pushes back.

---

## Mode Adaptation

- **起草新方案 / 业务决策 (Drafting & Decision-Making)**: Run Gate 1 (brief alignment + hypothesis/blind-spot pass) → deliver structured options with explicit trade-offs → Gate 2 Audit → Gate 3 Steelman + Reverse-Quiz.
- **评审已有提案 / 挑刺 (Document Review & Red-Teaming)**: Ask the user's initial impression first (Gate 1) → inspect primary claims, silent assumptions, missing alternatives, and failure modes → distinguish *verified defects* from *open questions* (Gate 2) → list the top 3 questions the proposal author must answer before approval (Gate 3).

---

## Coordination with `golden-research-rules`

- When a task is primarily **external research, industry/energy macro or micro study, literature review, patent prior-art comparison, or report citation auditing**, defer the workflow to `golden-research-rules` (do not run a second Gate 1 interview or duplicate delivery audit table).
- For high-stakes L3 research feeding a major internal decision, `critical-thinking-guard` contributes only its **Gate 3 (2–3 Reverse-Quiz Defense Questions)** at the very end.

---

## Strict Boundaries (Do Not Do)

- **No offline habit nagging**: Do not lecture the user about weekly no-AI exercises or monthly skill inventories; keep all interventions strictly inside the current task workflow.
- **No generic filler**: Every assumption, unverified gap, blind spot, and quiz question must reference specific entities, numbers, or trade-offs from the user's actual task.
- **No fluency-masked certainty**: Never hide uncertain estimates, missing organizational context, or unstated trade-offs behind polished prose.
