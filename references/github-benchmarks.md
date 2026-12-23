# GitHub 同类 Skill 调研与长期演进路线

## 一、GitHub 调研对标（可借鉴架构模式）
1. **`jhuang165/whiteboard-tutor`（`academic-tutor/SKILL.md`）**
   - **核心借鉴**：极简路由表（Router Table）。主 `SKILL.md` 只做意图分类与模块分发，不承载具体学科内容。
2. **`r-walloner/academic-ai-skills`（`uni-tutor/SKILL.md`）**
   - **核心借鉴**：`exam-brief.md`（真题考情锚定）+ `references/` 按需加载 + 长对话边界防漂移（Re-anchoring）。
3. **`JuliusBrussee/caveman`**
   - **核心借鉴**：极低 Token 输出约束，剔除无意义过渡语，直接提升 TTFT。
4. **`microsoft/SkillOpt`**
   - **核心借鉴**：基于评测轨迹（Trajectory-driven edits）持续压缩与校准 Skill 约束。

## 二、本项目“三步走”长期演进路线
1. **Step 1：历年真题考点频次聚类**
   - 将本地完整的《线性代数》历年真题集（含期中/期末 A、B 卷）按 T1–T16 题位归档，标注每年固定必考题与高频变式题。
2. **Step 2：套路模板固化（与框框老师逻辑融合）**
   - 针对每个高频题位，将“框框老师口诀 + SWJTU 阅卷踩分点”固化为最小化模板，持续压缩冗余描述，确保 `slotLeak: 0`。
3. **Step 3：预测出题与准确率回流验证**
   - 用最近年份真题做 Hold-out 验证：测试 `PREDICT` 模式的题目覆盖度，以及 `EXPLAIN` 模式在 选/填/计/解 4 类题上的 TTFT 与一次正确率。
