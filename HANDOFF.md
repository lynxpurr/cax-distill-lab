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

## 2. 当前阶段卡（W4 收口 2026-12-05 → 公开仓同步/W5）

- 状态：**W3 G-D 中（修正后同源评测）**：A 2/30（6.7%）；B 5/30（16.7%）；
  **C 9/30（30.0%）≥ 21.7% 阈值**，H2 成立（+23.3pp）。QLoRA 8B（Qwen3-8B，8.87 GiB，
  828 步，train loss 0.097）。
- 评测实现修正（D-23）：首版 eval-heldout 的 cube system 丢失 CUBE-1/Step-1 契约（与 H1 bench
  不同源）→ 0/30 作废；改为 bench 同源提示重跑（同任务/同判分器）得上述读数。首版归档。
- holdout 同分布诊断：B 48/60=80%（L1/L2 60/60）→ 模型已学会语料；OOD 30% 差距来自评测分布
  （轴/Step-1/措辞），非能力缺失。
- 余留：几何 10 条仍全 L1 失败（geometry-10 system 从未写 Step-1，A/B 同受影响）；
  W4 修契约 + 清理 error/negative 反例 + 降 epoch/lr；公开仓 W1/W2/W3 定稿后同步。

## 3. 波次队列

| 波 | 状态 | 入口报告 |
|---|---|---|
| W0 五查门（G-M0） | **done 2026-12-02（五查全绿，中）** | reports/W0/ |
| W1 数据管线（教师生成+验证过滤+切分） | **done 2026-12-04（pilot 5/8；5,175 过滤；train 4,415/holdout 760/eval 30）** | reports/W1/ + data/SHA256SUMS |
| W2 双基线锚定（H1 benchmark） | **done 2026-12-03（H1 成立：best strong-RAG 2/30 = 6.7%）** | reports/W2/ |
| W3 蒸馏三臂判决（G-D，一期收官） | **done 2026-12-04（中：C 9/30=30% vs A 6.7%，+23.3pp；修正后同源评测 D-23）** | reports/W3/ |
| W4 蒸馏鲁棒性（歧义措辞增强 + 1 epoch） | **done 2026-12-05（中：歧义 30/30、显式 60/60、holdout 78.3%）** | reports/W4/ |
| W5 扩展（全新措辞/单位/长链 / 14B / 教师 ablation / 数据规模消融，任选一） | 候选 | — |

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
- 2026-12-03 · W2 H1 判决（H1 成立）：30 任务 × 5 模型 × 4 条件 = 600 cell；
  best strong-RAG = qwen3.8-max + BM25/RAGFlow 2/30（6.7%）< 50%；LightRAG 五模型
  150/150 全 0；GLM 截断 18–24/30 单列；失败以 L1 API 幻觉为主 ·
  PLAN §4 W2 + reports/W2/h1-verdict.txt + reports/W2/bench/
- 2026-12-03 · W1 scale 前置：六族骨架库 6/6 L1/L2/L3 + 生成器（L1/L2/L3 过滤、分片）；
  500 条 checkpoint：47.7% 接受、123 条/h、2.34k tok/条 · reports/W1/scale/
- 2026-12-04 · W1 收口（pilot 门过 + scale 5k 档）：主批 3005 + DeepSeek 重跑 874 +
  补量 1148；train 4,415 / holdout 760 / eval 30；泄漏三查 0；配额应急通道 D-22 ·
  PLAN §4 W1 + data/SHA256SUMS + notes/lessons.md W1批
- 2026-12-04 · W3 G-D 中（修正后同源评测）：QLoRA 8B（828 步）；A 2/30、B 5/30、
  **C 9/30=30%**（+23.3pp）；首版 0/30 因 eval-heldout 的 cube system 丢失 CUBE-1/Step-1
  （D-23）归档；余留几何契约 Step-1 缺口 · PLAN §4 W3 + reports/W3/ + notes/lessons.md W3批
- 2026-12-05 · W4 收口（中）：歧义措辞增强 8,708 条 + 1 epoch/lr 1e-4；歧义 30 条
  B/C 30/30、显式 60/60、holdout 47/60、轨迹 21×4；W3 的 step/axis OOD 差距消除 ·
  PLAN §4 W4 + reports/W4/eval-v2-report.md（待补 W4 读数）

