# HANDOFF — 会话交接

> 新 session 从 §1 开始顺序执行。事实源冲突以 PLAN.md 为准；方法论 → notes/playbook.md；
> 操作路由 → .agents/skills/cax-distill-lab/SKILL.md；工具纪律 → ft-labkit AGENTS.md。

## 1. 启动检查（顺序固定）

1. **GPU 双查**：free MiB + compute-apps 进程表（`python3 -m labkit.gpu` 或 nvidia-smi；
   需求线分波型——见各 run 脚本 NEED 注释）
2. **数据指纹**：公开快照不含数据文件（见 data/PROVENANCE.md）
3. **载具可跑**：swift bin 在位（labkit doctor 全绿）
4. **模型在位**：本波用到档位的目录存在
5. **读交接锚**（§4 末尾 3 条）与红线（ft-labkit AGENTS.md §3 + 本仓 AGENTS.md）

## 2. 当前阶段卡（W0 已收口 2026-12-02 → W1 待开）

- 状态：**W0 五查全绿（G-M0 中）**；证据 reports/W0/；specs/01 F-5~F-8 全部 ✓。
- 读数：F-5 `abaqus cae noGUI` exit 0（8 elems/27 nodes，max|U2|=7.31e-3）；
  F-6 2900 files/41.7MB（manifest af1a8cc8…）；F-7 0.6B/1.7B/8B(5 shards)/
  14B(8 shards) 在位；F-8 `glm-5.3` 10/10 rc=0（thinking 强制）；G0 gold 20/20 +
  mutants 80/80 判错（四型齐全）。
- 下一步：`labkit wave W1 data-pipeline` 填预注册（判决写死才许跑）。

## 3. 波次队列

| 波 | 状态 | 入口报告 |
|---|---|---|
| W0 五查门（G-M0） | **done 2026-12-02（五查全绿，中）** | reports/W0/ |
| W1 数据管线（教师生成+验证过滤+切分） | 待开（labkit wave） | — |
| W2 双基线锚定（零样本 + 基座+BM25 臂） | 待开 | — |
| W3 蒸馏三臂判决（G-D，一期收官） | 待开 | — |
| W4 扩展（14B / 教师 ablation / 数据规模消融，任选一） | 候选（W3 中 ∧ 预算余） | — |

## 4. 交接锚（追加制，收工回填：日期 · 事件 · 指针）

- 2026-10-02 · 建仓（labkit new + 建仓批 spec 文档族 + 远端 + 族仓清单增行） · PLAN §3 D-01
- 2026-10-02 · 场景定盘修订落档（D-14~D-16：一句话建模四约束 / 中链节奏 / ragflow 分工） · PLAN §3
- 2026-10-02 · 选域决策落档（D-17）：不换冷僻域（COMSOL/Marc）——黄金不等式
  （教师热/学生冷/验证便宜）论证；W2 若头部空间不足 → 收紧任务空间冷轴
  （RK-14，阈值 R-W2 冻结）；冷僻域记 W4/下一实例候选 · PLAN §3 +
  CONSTITUTION §4.8
- 2026-10-02 · pre-W0 外部景观调研存档（四问：社区/公司实践·论文·公开数据集·
  开源仓库；结论=同域全在 agent/RAG 层无微调先例、无公开指令→脚本语料、
  daoddee/abaqus_ai 勿用、ALL-FEM 为邻域方法先例） ·
  research/2026-10-02-external-landscape.md + specs/01 F-13~F-16
- 2026-10-02 · 三关键环认知校准存档（测试用例集/训练数据集/测试脚手架三环
  = W0–W2 实际内容；补第 0 环无头执行地基 + 三处补强：真值三件套与评测先
  冻结、验证门与切分泄漏、G0 双门与阶段仪表化；判分链一鱼两吃交错顺序见
  件内依赖图） · research/2026-10-02-key-links-analysis.md
- 2026-12-02 · 公开发布批方案落档（D-18：cax-distill-lab + 保留 distill；私有事实源 +
  公开快照；Apache-2.0；数据/权重不发布） · 私有侧文档 + PLAN §3 D-18
- 2026-12-02 · W0 五查收口（G-M0 中）：Abaqus 2024 无头冒烟 / 手册 HTML 锚定 /
  glm-5.3 教师 10 对 / 模型档位全在位 / G0 gold 20 + mutant 80 全绿 ·
  reports/W0/ + specs/01 F-5~F-8 + PLAN §4 W0 判决

