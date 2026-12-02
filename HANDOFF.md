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

## 2. 当前阶段卡（W0 · 五查 go/no-go）

- 范围：G-M0 五项全锚（CONSTITUTION §5）——
  ①Abaqus 无头执行冒烟：安装路径/版本/许可/命令形态（specs/01 F-5）
  ②手册获取+登记 PROVENANCE（F-6）：ragflow DeepDoc 加工 → 签名保持规范化
  （specs/10 §1，D-16）
  ③教师 API 冒烟 10 对：钉 model id + 响应元数据样本落 reports/W0/（F-8）
  ④模型档位盘点：0.6B/1.7B 在位确认，8B 落位或下载计划（F-7）
  ⑤判分插件骨架（tools/eval_plugin.py）+ 手写金标 ≥20 + mutant 四型 → G0 门首跑
- 方案：specs/10-12 的 W0 前置项；specs/01 待锚项（◇）逐一改 ✓ 并落指针
- 时序（带门）：M0 五查 → doctor 全绿 → `labkit wave W1 data-pipeline` 填预注册
  （判决写死才许跑）
- 交付定义：五项证据落 reports/W0/ + specs/01 待锚项清零 + 本卡回填 + lessons 批次

## 3. 波次队列

| 波 | 状态 | 入口报告 |
|---|---|---|
| W0 五查门（G-M0） | pending（建仓批已出口径） | reports/W0/ |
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

