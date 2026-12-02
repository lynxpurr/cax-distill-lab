# specs/ — 知识文档族（出生即拆分形态）

> 本仓建仓即采用 FEM-lab 谱系的拆分形态（触发条件在建仓批提前满足：知识密集型
> 蒸馏项目，数据/训练/评测三设计件必须建仓即定盘）。与 labkit 契约的合流原则：
> **charter 留 CONSTITUTION.md，决策/风险留 PLAN.md §3/§5（追加制表格，单一
> 事实源），specs/ 只放台账与设计件，不与上述双写**。

## 命名空间

- 01 锚定事实台账（F-xx，带 ✓/◇ 复核状态）
- 10-12 领域设计件（数据管线 / 训练 / 评测）
- 91 环境件
- w*.json 波次 run 规格（runscript 入参，一 run 一 spec）
- NNN-NNN 单元规格（feature 级；波次内工作单元多时启用，
  templates/spec-template.md 起草）

## 生命周期状态机

draft → active → done（done 前回填验证记录）。设计件在所属波次开跑后冻结
设计层（校准块纪律：预注册有误只许改后续波设计层）。
