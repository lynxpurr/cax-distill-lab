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

- **F-5 Abaqus 执行环境**（◇ W0 锚）：安装路径 / 版本 / 许可形态 / 无头命令
  （`abaqus python` vs `abaqus cae noGUI`）与冒烟结果（建 model + 读 odb 断言）。
  锚定结果回填本行并追加指针。
- **F-6 手册语料**（◇ W0 锚）：Abaqus Scripting User's Guide + Example Problems
  的获取渠道 / 精确版本号 / 规模（页数或条目数）/ 格式（PDF/HTML）/ 存放位置与
  sha256 指纹。版权状态 = Dassault 专有，私有实验用（D-08）。
- **F-7 Qwen3-8B（与 14B）权重**（◇ W0 锚）：FT-lab / FEM-lab / med-diag-lab 三家 models 档位
  盘点；缺则 ModelScope 下载计划 + 磁盘预算（models dirs 见 labkit.toml）。

## 教师通道

- **F-8 教师 = GLM-5.3 走 bailian**（◇ W0 锚）：精确 model id、API 形态（兼容
  模式/OpenAI 协议）、当日冒烟响应元数据样本（10 对）。锚定后钉死进
  ADL_TEACHER_MODEL 环境变量与 D-03 台账；改动 = 新数据批。参考技能：
  bailian-cli / bailian-docs-llm-wiki。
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
