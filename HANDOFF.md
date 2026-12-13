# HANDOFF — 会话交接

> 新 session 先读 §0 一页纸，再从 §1 顺序执行。事实源冲突以 PLAN.md 为准；方法论 →
> notes/playbook.md；操作路由 → .agents/skills/cax-distill-lab/SKILL.md；工具纪律 →
> ft-labkit AGENTS.md。

## 0. 现状一页纸（2026-12-13 · 一期收官完毕，清扫批收尾）

- **阶段：W0–W6 + 收官批 + 清扫批全部落地，一期闭合零悬挂**；公开仓 main 已推
  `809071e`（W5+W6 快照 `2df2854` + README 双语一期终态），**本地另有 `16964f8`
  待用户确认推送**（收官文档同步 + skill 名/仓外路径清洗；scan PASS、与提交态
  导出逐字节一致）；私有 develop `1ff3ed3` 已推。
- **下一 session 首项**：无必做项——等两件事之一：①用户确认推 `16964f8`
  （推后 preopen --published + §7 映射补行）；②用户定向二期（D-27 入口：E5b 扩尺
  16–24 条 → 14B 载体抽象语料 → 14B bf16 复核；GPU 归 他线项目 至约 12-18，勿动）。
- **W6 终态**（容量对拍 + 规模消融，五臂全矩阵 = 4B bf16 LoRA ×{100,50,25}% +
  8B QLoRA r3 基线 + 14B QLoRA；同 r3 语料/配方/1193 步；探索性读数闭合）：
  - **族间抽象（E5b，主读数）**：4B-100 **1/8** / 4B-50、4B-25 0/8 / 8B 0/8 /
    **14B 3/8=37.5%**（lsec 2/2、dome 1/2、ell/ring 0）——容量方向证据成立，
    但族级抽象仍部分（4/8 族非零），"几何 API 元能力"开关未出现。
  - **覆盖保持（E5 B 臂）随容量单调升**：85→85→87.5→87.5→**92.5%**（14B 全臂
    最高、B 族单位 10/10 唯一满分）；C 臂同趋势。
  - **护栏分轴**：歧义 30 = 27/23/22/26/**23**——契约保持**吃数据不吃容量**
    （4B 规模轴 27→23→22 单调回退；14B 不升反降）；显式 60 五臂全满、
    holdout 48/60 五臂全平。
  - **规模消融**：覆盖对数据量极鲁棒（4B-25% 即达 8B 水平 87.5%），
    护栏与抽象信号不鲁棒（100% 的 1/8 在 50% 消失）。
- **语料/checkpoint**（本地，D-08 不发布）：消融语料 50%/25%（seed 42，
  PROVENANCE 已登）；w6-4b-lora-{100,50pct,25pct}、w6-14b-qlora 五套 adapter。
- **管线加固**：泄漏复跑改 backup/restore（检查器写死输出路径覆写 W5 原件一例，
  已还原+新读数存 W6 名下）——详见 notes/lessons.md W6 批。
- **决策已落（2026-12-12 用户"按建议执行"）**：D-26 双轨记档（r3 保持一期最优、
  14B 记容量前沿工件=二期抽象载体）；D-27 一期收官（W7 不开）+ 二期入口清单
  （E5b 扩尺 → 14B 抽象语料 → 14B bf16 复核）。14B/8B loss 对比措辞已修正
  （"量化惩罚"是假设不是测量，成因未消融）。
- **收官批全部完成（2026-12-13）**：A 臂补测落地（E5 BM25 2/40=5% → +15pp 分量成立
  r3 +82.5pp/14B +87.5pp，不改判决，PLAN W5 补测行 + `c11792f`）；一期总结件
  reports/phase-1-closeout.md；公开仓两连推（`2df2854` W5+W6 快照、`809071e` README
  双语一期终态，均 preopen --published PASS，映射 §7）。**一期全链闭合，无悬挂。**
  二期入口见 D-27；GPU 归 他线项目 训练占用（约至 12-18，他线任务勿动）。
- **红线**：不变（D-08 数据/评测/checkpoint 不发布；公开树无私有痕迹；外发只草拟；
  破坏性操作逐项授权）。

## 1. 启动检查（顺序固定）

1. **GPU 双查**：free MiB + compute-apps 进程表（`python3 -m labkit.gpu` 或 nvidia-smi）
2. **数据指纹**：`cd data && sha256sum -c SHA256SUMS`（私有侧；公开快照无数据）
3. **载具可跑**：swift bin 在位（`$HOME/projects/FT-lab/.venv-swift/bin/swift`）；`labkit doctor` 全绿
4. **模型在位**：Qwen3-8B（`$HOME/projects/FT-lab/models/Qwen3-8B`）、教师通道可用
5. **读 §0/§4 末尾锚 + 红线**（ft-labkit AGENTS.md §3 + 本仓 AGENTS.md）
6. **公开仓状态**：`git -C $HOME/projects/cax-distill-lab log --oneline -2` 应为
   `809071e`（若见 `16964f8` 则推送已完成）；不要未经确认推送

## 2. 当前阶段卡（一期收官批 2026-12-12 → A 臂落地后收官完毕）

- **W6 终态**（探索性读数闭合，五臂全矩阵）：E5b 族间抽象 4B-100 1/8、4B-50/25 0、
  8B 0、**14B 3/8**（容量方向证据成立、族级抽象仍部分）；E5 覆盖随容量单调升至
  **92.5%**（14B）；歧义护栏吃数据不吃容量（27/23/22/26/23）；覆盖对数据规模
  极鲁棒（4B-25% = 8B 水平）。
- **一期收官（D-26/D-27，2026-12-12）**：r3 保持最优、14B 前沿工件双轨；W7 不开；
  一期总结件 reports/phase-1-closeout.md。**收官批余项**：A 臂补测（automation
  2026-12-13 00:10 CST，GPU 不占用——他线训练任务占用至约 12-18，勿动）；
  公开仓 W5+W6 同步（§5，push 前单独确认）。
- 二期入口（按序）：E5b 扩尺 16–24 条 → 14B 载体抽象语料 → 14B bf16 复核。

## 3. 波次队列

| 波 | 状态 | 入口报告 |
|---|---|---|
| W0 五查门（G-M0） | **done 2026-12-02（五查全绿，中）** | reports/W0/ |
| W1 数据管线（教师生成+验证过滤+切分） | **done 2026-12-04（pilot 5/8；5,175 过滤；train 4,415/holdout 760/eval 30）** | reports/W1/ + data/SHA256SUMS |
| W2 双基线锚定（H1 benchmark） | **done 2026-12-03（H1 成立：best strong-RAG 2/30 = 6.7%）** | reports/W2/ |
| W3 蒸馏三臂判决（G-D，一期收官） | **done 2026-12-04（中：C 9/30=30% vs A 6.7%，+23.3pp；D-23 修正后）** | reports/W3/ |
| W4 蒸馏鲁棒性（歧义措辞增强 + 1 epoch） | **done 2026-12-05（中：歧义 30/30、显式 60/60、holdout 78.3%）** | reports/W4/ |
| W5 未见世界泛化（新措辞/单位/长链/新几何 + 容量/规模） | **done 2026-12-07（原判不中→r3 增强 87.5%→E5b 0/8 族间不外推；容量对拍转下 session）** | reports/W5/ |
| W6 capacity-scaling（4B/14B 容量对拍 + 100/50/25% 规模消融） | **done 2026-12-08（E5b 14B 3/8 容量方向证据；E5 92.5% 新高；护栏吃数据不吃容量；覆盖 25% 数据即达）** | reports/W6/ |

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
  PLAN §4 W4 + reports/W4/eval-v2-report.md
- 2026-12-05 · 评测 v2 分维（D-24）：显式 60/60 饱和、歧义 30 为判别集；taxonomy
  step/axis；CI/taxonomy/l3_tol 入判分器；checkpoint 轨迹受 save_total_limit 限制记档 ·
  PLAN D-24 + reports/W4/eval-v2-report.md
- 2026-12-05 · 公开仓同步：main `9108970` → `a74abca`（W1–W4 快照）；scan + preopen --published PASS；映射记录在私有侧
- 2026-12-05 · 新 session 预检收尾：SHA256SUMS 重算对齐 W3 修正（eval-heldout `89149e83`，PROVENANCE 本已同步；清单仅覆盖 W1 三件套，W4 语料等未入清单为已知项）；私有 develop 积压提交（W1 收口以来）推送 origin · 本件 §1/§4
- 2026-12-05 · W5 开波（`labkit wave W5 generalization-unseen`）：R-W5 预注册 = E5 未见族（措辞/单位/长链/新几何，≥40 条各 ≥8）主判据 ≥50% 且 ≥A+15pp 且四族非零；护栏显式 60/歧义 30/holdout 不回退；容量对拍与规模消融为探索性不设线；阈值待用户审定 · PLAN §4 W5 + reports/W5/
- 2026-12-05 · W5 阈值冻结（用户"照单"）+ E5 评测集入库：40 条四族全建（build_e5.py，五轮本机 API 探针：FieldOutputRequest/BaseSolidCylinder/轴对称判死、2D 用 faces、print 进 rpy）；泄漏三查 0；自检门金标 40/40 + mutant 88/88；W4 ckpt-545 B/C 臂 zero-shot 跑批中；A 臂待 API（12-12 重置或 DeepSeek 通道） · reports/W5/ + data/e5-*.jsonl + PLAN §4 W5
- 2026-12-06 · W5 判决**不中**：zero-shot B 32.5%（13/40）/ C 25%（10/40）< 50%；四族 A 措辞 10/10（**泛化成立**）/ B 单位 2/10 / C 长链 1/10 / **D 新几何 0/10**（四族非零违反）；归因 = 措辞契约鲁棒泛化 ≠ 结构维度零样本；分支（按族增强重训 vs 诚实停止）待用户定 · PLAN §4 W5 判决行 + reports/W5/eval-e5-ZS-*
- 2026-12-06 · 用户批准按族增强方案（三段）+ 蓝图照单：Stage 1 语料 3,513 条（D/B/C，确定性无教师）生成；泄漏三查对 E5+W1 全 0（system 正典共享为设计，已记档）；抽样无头验证 75/75；合并 sft-w5-train 12,221 条；w5-qlora 重训点火（764 步） · reports/W5/w5enh-* + w5-enhance-blueprint.md + data/sft-w5-train.jsonl
- 2026-12-07 · 复测 r1/r2 + 管线双坑修复（swift result_path 追加写 / eval_holdout 越界）+ OOM 修复（Abaqus 求解内核孤儿 37.6G → eval_runner 进程组终止，实证见 journalctl）：r1 E5 80% 但歧义 16/30（全显式语料致删步遗忘）→ 孪生 3,513 修复；r2 E5 85%、歧义 20/30（8 失败全非 cube 删步，ElemType 风格迁移实证） （提交号私有侧可查）
- 2026-12-07 · 复测 r3（E5 87.5%、歧义 26/30 最优）/ r4（倒退 80%、22/30 → 容量瓶颈实证，止损）；**Stage 1 收官（D-25，用户接受建议）：r3 = w5-qlora-r3 checkpoint-1193 定为最优**，歧义 86.7% 轻微回退如实记录，容量问题转 4B/14B 对拍 （提交号私有侧可查）
- 2026-12-07 · Stage 2 E5b 开工：真·全新四族（L 形/样条穹顶/椭圆/圆环内压，探针判死旋转体/球体）8/8 建成；泄漏 0；自检门金标 8/8 + mutant 16/16；r3 零样本判分中 · reports/W5/build_e5b.py + e5b.jsonl + e5b-selftest.json
- 2026-12-07 · 文档盘点校准（本次）：快照 reports/W5/doc-snapshot-2026-12-07/；重写 HANDOFF §0/§2/§3；specs/12 §6 补 W5 实现状态；lessons W5 批（四管线事故 + 追加制编辑违规 ×5）；PROVENANCE 补 r3/r4 语料与 e5b · 本件 + specs/12 + notes/lessons.md + data/PROVENANCE.md
- 2026-12-07 · W5 收线（用户批准 a 方案，容量对拍转下一 session）：终态三级链（措辞泛化 ✓/逐族覆盖 ✓/E5b 0/8 族间不外推 ✗）；A 臂未测省略（不影响判决，12-12 后可补）；labkit close 门 + 私有仓 push + skill 维护随收线执行 · PLAN §4 W5 收线行 + 本件 §0/§2
- 2026-12-07 · 收尾批：lessons W5 批 + 经验沉淀到仓外共享 skill（私有侧）（进程组终止/swift 追加写/管道吞错/追加制规程/主机本地日期/迭代收敛预算，均在仓外）；卫生清扫：公开树私有痕迹扫描仅存量 ft-labkit 工具引用（12-05 preopen PASS 既有态，W5 同步时按 §5 流程重扫）、12-08 日期残留仅 doc-snapshot 快照件（历史证据保留）、待填 0、未推送 0 · notes/lessons.md + 仓外 skill 目录（私有侧）+ 本行
- 2026-12-08 · W6 开波（用户 D1=a）：预注册 R-W6 探索性三考卷（E5b 0/8 基线冻结）+ 4B 模板门 qwen3_nothinking 全等 + 消融语料 50/25%（seed 42）+ 4B bf16 LoRA 100% 点火 · PLAN §4 W6 + reports/W6/ （提交号私有侧可查）
- 2026-12-08 · W6 全臂收官：4B-100（E5 85%/歧义 90%/**E5b 1/8**）→ 4B-50（85%/76.7%/0）→ 4B-25（87.5%/73.3%/0）→ 14B 探针过（峰 13.5GB 无 offload）→ 14B QLoRA 6h26m（**E5 92.5% 全臂最高/歧义 76.7%/E5b 3/8**）；判决落表：容量买覆盖余量+部分族间迁移、非抽象开关；护栏吃数据不吃容量；泄漏复跑覆写事故 1 起（backup/restore 修复） · PLAN §4 W6 判决行 + reports/W6/ （提交号私有侧可查）
- 2026-12-12 · 一期收官批（用户"按建议执行"）：D-26 双轨记档（r3 最优 + 14B 容量前沿工件）/ D-27 一期收官 + 二期入口（E5b 扩尺→14B 抽象语料→14B bf16）；14B/8B loss"量化惩罚"措辞修正（同为 4bit，成因未消融）；A 臂补测载具 run_e5_arm_a.py + 探针实测 429（重置 16:00 UTC）→ automation 排 12-13 00:10 CST；一期总结件 reports/phase-1-closeout.md（矩阵+模型卡+28.2 GPU·h 成本账+caveats）；注意：GPU 被他线训练任务占用至约 12-18（勿动） · PLAN §3 D-26/D-27 + reports/phase-1-closeout.md + 本件 §0/§2
- 2026-12-13 · A 臂补测落地（automation 00:10 CST 批）：E5 B 口径 BM25 **2/40=5%**（A1/B1/C0/D0；exec28+geo10）→ **+15pp 分量成立**（r3 +82.5pp、14B +87.5pp），与 W2 H1 同量级；探针过 + 40/40 零失败；不改任何已落判决 · PLAN §4 W5 补测行 + reports/W5/eval-e5-E5-A-BM25-* + `c11792f`
- 2026-12-13 · 一期收官完毕：收官批五项全落（D-26/D-27、措辞修正、总结件、公开仓 `2df2854`+`809071e` 两推、A 臂补测）；无悬挂 · 本件 §0/§2
- 2026-12-13 · 清扫批（用户盘点指令）：快照 doc-snapshot-2026-12-13/ → specs/11 §6 + specs/12 §8 补 W5/W6 实现状态、map.md M1 一期终态戳（杠杆×失败轴五条）、PLAN 变更记录 3 行、lessons 收官批（母本刷新/扫描器窄面/配额排程/skill 名泄漏）；skills：public-release-gate 新增 2026-12-12/13 节 + 扩展扫类别补 skill 名（`06f313a`/`5d9f6ea`，只提交自己的文件）；公开树扫出 skill 名 ×3 → transforms 清洗 → 公开克隆本地 `16964f8` 待确认推送；导出器 allowlist 走 git archive HEAD（未提交改动不进树，实测复盘记档） · reports/doc-snapshot-2026-12-13/ + `1ff3ed3` + 本件 §0/§1

