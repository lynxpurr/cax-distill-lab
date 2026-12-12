# SPEC-INDEX — 规格事实源路由器

> 本件只路由不双写。每类规格的"事实源在哪、怎么机器验证、怎么改"一表化。
> 本仓出生即采用 specs/ 拆分形态（FEM-lab 谱系 × labkit 契约合流：charter 留
> CONSTITUTION，决策/风险留 PLAN §3/§5 追加制表格，specs/ 只放台账与设计件）。

| 规格类型 | 事实源 | 可执行验证 | 变更路径 |
|---|---|---|---|
| 项目契约（charter/Gate） | CONSTITUTION.md | 人工 + PLAN §2 验收 | 变更记录追加 |
| 锚定事实台账（F-xx） | specs/01-anchored-facts.md | 复核状态列（✓/◇） | 追加新行不删旧行 |
| 数据管线规格 | specs/10-data-design.md（§8 实现状态） | datacheck 三查 + 验证门 exit 0 | 所属波次开跑后冻结设计层 |
| 训练规格 | specs/11-training-design.md（§5 实现状态）+ specs/w*.json + output/*/args.json | runscript 五件套门 + 末步硬门 | 改超参=新 run 新目录 |
| 评测规格 | specs/12-eval-design.md（§6 实现状态；D-23/D-24）+ tools/eval_plugin.py | evalkit gold + mutant 四型 | 判分口径改动必须重过 G0 门 |
| 环境规格 | specs/91-environment.md | labkit doctor 五查 | 追加制 |
| 实验规格（预注册 R#） | PLAN.md §4 波次条目 | labkit close（判决落表检查） | 校准块只改设计层 |
| 决策记录（D-xx） | PLAN.md §3 | — | 追加制 |
| 风险登记（RK-xx） | PLAN.md §5 | — | 追加制 |
| 数据规格 | data/PROVENANCE.md | 公开边界声明（本快照无数据） | PROVENANCE 追加 |
| 操作流程 | .agents/skills/cax-distill-lab/SKILL.md | — | 与代码同 commit |
| 域结论 | notes/map.md | — | 波次戳追加制 |
| 方法论 | notes/playbook.md | — | 晋升管道（ft-labkit docs/lessons-distillation.md） |
| 过程教训 | notes/lessons.md | labkit close（批次检查） | 追加批制 |
| 波次证据 | reports/<波次>/ | 证据只增不改 | rejudge 落新文件 |
