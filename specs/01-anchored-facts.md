# 01 — 锚定事实台账（anchored facts）

> 每条事实带状态（已锚 ✓ / 待锚 ◇）与复核指针。待锚条目 = W0（G-M0）工作项；
> 待锚项清零前不许开数据波（PLAN §2 反目标④）。改写历史结论 = 追加新行，不删旧行。

## 硬件与环境

- **F-1 GPU**（✓）：RTX 5070 Ti 16GB（sm_120），cu128 栈验证通过
  ——FEM-lab Phase 0（FEM-lab `reports/2026-09/phase0-env.md`）。
  建仓日空闲 ~11.4GB（存在常驻占用；波次 NEED 线以跑前 GPU 双查实测为准）。
- **F-2 14B QLoRA 本机可行**（✓）：med-diag `output/med-d/14b-dpo-s3` 先例
  ——med-diag-lab README 状态快照（2026-09-30 收官）。
- **F-3 bf16 全参本机不可行**（✓）：0.77 tok/s CPU 墙，升级路径 ≥32GB 显存
  ——med-diag-lab 项目终态账（同上）。本仓 QLoRA-only 的依据。
- **F-4 Qwen3 0.6B/1.7B 本机在位**（✓）：FEM-lab `models/`（ModelScope 来源）。

## 域资产

- **F-5 Abaqus 执行环境**（✓ W0 锚）：Abaqus 2024（Internal 6.24-1），安装
  `<Abaqus install root>`；无头命令 = `abaqus cae noGUI=<script>.py`
  （`abaqus python` 仅纯 Python，无 CAE kernel）；许可 = Flexnet localhost `cae`
  token（9998/9999 可用）；冒烟 = C3D8R cube（8 elems/27 nodes）→ StaticJob →
  读 ODB U 场（2 frames，max|U2|=7.31e-3），exit 0。证据
  reports/W0/abaqus-smoke/（smoke.py / result.json / stdout.log / summary.json /
  smoke_job.sta）。注意：ODB 的 step 对象在 `odb.close()` 后失效，取帧数须在
  close 前。
- **F-6 手册语料**（✓ W0 锚）：本机 Abaqus 2024 英文文档集
  `$HOME/SIMULIA/Documentation/2024/English`，格式 HTML（3DEXPERIENCE 文档地图）：
  `SIMACAECAERefMap`（Abaqus/CAE User's Guide，含 scripting 章节）、
  `SIMACAECMDRefMap`（Abaqus Scripting Reference Guide）、`SIMACAEEXARefMap`
  （Abaqus Example Problems Guide）。规模 = 2900 files / 41,732,821 B；整集
  manifest sha256 = `af1a8cc8…a3c35d`；分图指纹见
  reports/W0/manual-anchor/anchor.json。2024 世代无独立 "Scripting User's
  Guide" 目录——等价内容见上。版权 = Dassault 专有，私有实验用（D-08）；源件
  不入 git（W0 裁定）。
- **F-7 Qwen3-8B（与 14B）权重**（✓ W0 锚）：0.6B/1.7B 在 `FEM-lab/models`，
  8B/14B 在 `FT-lab/models`；尺寸/文件数/结构见
  reports/W0/model-inventory/inventory.json。8B = 5 shards / 16.4GB bf16
  （QLoRA 主档在位）；14B = 8 shards / 29.6GB（W4 可选）；0.6B/1.7B = canary；
  med-diag models 目录为空。无需下载计划。

## 教师通道

- **F-8 教师 = GLM-5.3 走 bailian**（✓ W0 锚）：model id = `glm-5.3`（token-plan
  池，`/models` 返回 23；控制台口径 26）；API = OpenAI 兼容 chat completions，
  base `https://token-plan.cn-beijing.maas.aliyuncs.com`，经 `bl text chat
  --prime --workspace-id <workspace-id>`；**thinking 强制开启**
  （`enable_thinking=false` → HTTP 400 "restricted to True"），content 在
  `message.content`、推理在 `message.reasoning_content`——生成预算须覆盖
  reasoning（2048 下 2/10 截断：pairs 01/08）。10 对冒烟 10/10 rc=0；证据
  reports/W0/teacher-smoke/（raw smoke-*.json + summary.json）；密钥只走
  env/config，不进仓。钉死进 `ADL_TEACHER_MODEL`。
- **F-9 教师备选 MiMo**（◇ 留观，W4 前锚定即可）：可用接入通道与版本策略。
  不阻塞主线（D-11）。

## 方法论资产（已锚，防再踩）

- **F-10 FEM-lab G1 失败归因**（✓）：合成训练分布过窄（OOD 结构退化）+ 基座固有
  不追问——FEM-lab `reports/2026-09/pilot-g1.md`。本仓数据模板族与多样性轴的
  设计输入（specs/10 §2）。
- **F-11 labkit 能力面**（✓）：九门 + evalkit 骨架（插件结构照 labkit/toy_plugin.py）
  + augment ModeSpec（pool/make/quota/audit，零 RNG，配额凑不满大声失败）+
  datacheck 泄漏三查 + console/console_live 双臂一致性门（G-L2-1）
  ——ft-labkit AGENTS.md §2 与 labkit/ 源码。
- **F-12 外部依赖钉版本纪律**（✓）：ft-labkit notes/lessons.md 09/10 批升
  L2 playbook §3——本仓教师依赖的域适配见 PLAN D-03。

## 外部景观（pre-W0 调研）

> 事实源：research/2026-10-02-external-landscape.md（链接 2026-10-02 当日核访问；
> 含社区/公司、论文、数据集、仓库四问全表）。

- **F-13 无公开"指令→Abaqus 脚本"SFT 语料**（✓）：HF 全站搜 "abaqus" 仅 2 个
  数据集，其一 daoddee/abaqus_ai = 文档文本预分词堆（非脚本对）且无许可证转载
  Dassault 专有文档——版权+内容双雷，**勿用**；Kaggle 同无。语料自产前提
  （charter §2 头部空间论证）获外部印证。
- **F-14 同域已有工作全在 agent/RAG 层**（✓）：AbaqusAgent（UT Arlington+RPI，
  Claude Opus 4.6 + 六 agent + FAISS RAG，**无微调**，50 例 86% 成功，开源）/
  ModSolAgent（大连理工，IEEE Access 2026-03，其"distilled knowledge base"
  蒸馏的是知识库非模型——术语撞车）/ Ansys·Dassault·MathWorks 闭源产品线。
  Abaqus 域"微调开源小模型"无公开先例 → 新颖性锚；86% 可作 W2 大模型天花板
  **定性**参照（任务口径不同，报告引用须注明不可比数）。
- **F-15 ALL-FEM 邻域方法先例**（✓）：arXiv 2603.21011——FEniCS 域微调
  3B–120B，语料 1000+ 验证脚本（500+ 专家 + 多 LLM 合成×过滤），agentic 框架下
  最佳 71.79% 代码级成功。"小模型 + 适度可验证语料"路线的邻域可行性证据；
  数据/代码未见公开。
- **F-16 无头执行先例**（✓）：bessagroup/rvesimulator（开源，无 GUI 跑任意
  Python-Abaqus 脚本）——F-5（◇）M0 冒烟遇阻时的参照实现。
