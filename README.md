# swjtu-linalg-review

面向**西南交通大学《线性代数》期末冲刺**的融合型 Agent Skill（低 Token 底层约束内核 + 详细网上老师讲解 + 真题精准预测）。

## 核心设计
1. **底层约束内核（[SKILL.md](./SKILL.md)）**：仅 ~200 tokens，采用 Progressive Disclosure 按需加载，严格隔离 `PREDICT` 与 `EXPLAIN` 状态（`slotLeak: 0`、`sharedModelsLeaked: 0`）。
2. **三大 GitHub Skill 逻辑融合（`references/`）**：
   - [explain-teacher.md](./references/explain-teacher.md)：融合 `whiteboard-tutor`（`Concept / Problem / Review` 三模式 + `wait-what` 降维重讲）与 `uni-tutor`（区分不耐烦与真卡壳）。
   - [predict-exam.md](./references/predict-exam.md)：融合 `uni-tutor`（`exam-brief` 考情锚定）与 `whiteboard-tutor/tutor`（出题前 4 步独立验算、按真实陷阱构造干扰项、零泄露并自动切回 `EXPLAIN`）。
   - [tutor-fsm.md](./references/tutor-fsm.md)：融合 `tutor-prime`（`S0–S6` 7 态自适应状态机、4 级提示阶梯、降低自由度、`=== TUTOR STATE` 跨会话协议）与 `uni-tutor`（`Pause ≠ Finish`）。
3. **双资产库（`assets/`）**：
   - **西南交大历年真题库（`assets/swjtu/`）**：基于 2019–2025 年 8 套 SWJTU《线性代数 A/B》期末真题与《线性代数公式大全》，涵盖 [exam-blueprint.md](./assets/swjtu/exam-blueprint.md)、[formula-sheet.md](./assets/swjtu/formula-sheet.md)、[question-bank-choice-fill.md](./assets/swjtu/question-bank-choice-fill.md)、[question-bank-calc-proof.md](./assets/swjtu/question-bank-calc-proof.md)。
   - **框框老师速成课库（`assets/kuangkuang/`）**：基于 B 站 [`BV1Ey4y147xn`](https://www.bilibili.com/video/BV1Ey4y147xn)（6 大讲次 22 种核心题型），涵盖 [course-outline.md](./assets/kuangkuang/course-outline.md) 与 [solving-templates.md](./assets/kuangkuang/solving-templates.md)。
