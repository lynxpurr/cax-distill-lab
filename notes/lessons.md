# Lessons（过程教训账本）

> 追加批制：`## YYYY-MM-DD · XX批（主题）`；按"形状"归档不按波次。
> 晋升管道见 ft-labkit docs/lessons-distillation.md：
> 同型第二次出现必晋升一级（L2 playbook → L3 skill → L4 护栏代码）。
> 每批末尾必带"晋升记录"行（无晋升写"晋升记录：无（首现，留观）"）。

## 2026-10-02 · 01批（建仓）

- 建仓即采用"出生即拆分"specs 形态（FEM-lab 谱系 × labkit 契约合流：charter 留
  CONSTITUTION、决策/风险留 PLAN §3/§5 追加制表格、specs/ 只放台账与设计件，
  单一事实源不双写）——区别于 dogfood/femgen 的"PLAN 膨胀后再拆"。动因：
  知识密集型蒸馏项目的数据/训练/评测三设计件必须建仓批定盘。若实例 #4 再用
  此形态，应晋升为 template 默认（改写 ft-labkit template/specs/README.md 的
  触发条件表述）。
- 建仓即跑 labkit doctor，全绿才开工。
晋升记录：无（首现，留观）

## 2026-12-02 · W0批（Abaqus 锚定与 G0）

- **ODB 探针三件**：① `abaqus cae noGUI=<script>.py` 是建模+提交+ODB 的正确
  形态（`abaqus python` 只有纯 Python，无 CAE kernel）；② 探针用
  `abaqus python` 读 ODB（不烧 CAE token）；③ ODB 的 step 对象在
  `odb.close()` 后失效——帧数/字段必须在 close 前取；step/instance 名保持
  Abaqus 大小写（`Step-1`/`CUBE-1`）。出处：reports/W0/abaqus-smoke/ 三次
  失败与修正。
- **教师 GLM-5.3 强制 thinking**：token-plan 池的 `glm-5.3` 拒绝
  `enable_thinking=false`（HTTP 400 "restricted to True"）；content 在
  `message.content`、推理在 `message.reasoning_content`。生成预算须覆盖
  reasoning——2048 token 下 2/10 冒烟截断。W1 生成协议须显式设 max_tokens
  并只取 content。出处：reports/W0/teacher-smoke/。
- **2024 文档结构**：3DEXPERIENCE 世代无独立 "Scripting User's Guide" 目录；
  等价内容 = `SIMACAECAERefMap`（CAE User's Guide，含 scripting 章节）+
  `SIMACAECMDRefMap`（Scripting Reference Guide）+ `SIMACAEEXARefMap`
  （Example Problems Guide）；HTML 文档用目录 manifest 指纹（2900 files /
  41.7MB / af1a8cc8…）。出处：reports/W0/manual-anchor/。
- **G0 判分链**：20 金标 100% 满分、4 型 mutant ×20 全判错；脚本契约
  （job = eval_job、实例 CUBE-1、步 Step-1）是 L2 可判的前提。出处：
  reports/W0/g0/（gold-20.jsonl + g0.log）。
晋升记录：ODB 探针规则 → notes/playbook.md §5（首现即晋升：域执行契约是
W1 判分链的地基，不等第二现）。

## 2026-12-04 · W1批（教师通道与 scale）

- **token-plan 月度配额会静默耗尽**：`bl` 返回 429 `insufficient_quota`（reset 12-12
  16:00 UTC），但批量脚本的 call-fail 分支 `continue` 跳过了每 25 条的进度打印——分片
  日志冻结在 675/950，看着像卡死，实际 samples 仍在增长。教训：进度打印必须覆盖
  call-fail 分支；监控看 samples 行数而不是日志末行。出处：
  reports/W1/scale/scale-5k-shard-*.log vs shard-*/samples.jsonl。
- **DeepSeek 官方 deepseek-flash 是可靠的配额应急通道**：OpenAI 兼容
  `https://api.deepseek.com/v1/chat/completions`；关闭思考用 `thinking:{"type":"disabled"}`
  （`enable_thinking:false` 无效，返回空 content + reasoning）；直连需
  `requests.Session().trust_env=False` 剥代理。骨架注入 + ≤1 repair 下重跑接受率
  47.4%、补量 52.2%，8 分片 ~2400 条/h，成本 ~1k token/条。出处：
  reports/W1/scale/retry-deepseek/ + topup/。
- **cube 的"顶面/底面"是轴歧义**：W0 cube gold 用 y=0/y=1，但契约只写"顶面/底面"，
  模型自然选 z → L3 恒挂；checkpoint 500 里 cube 0/77。scale 契约改为显式
  `y=0/y=1` 后 cube 接受率升到 46–74%。教训：判分契约里的面必须给坐标轴，否则
  测到的是口径猜测不是 API 知识。出处：reports/W1/scale/checkpoint-500/summary.json
  vs scale-5k/summary.json。
- **QA 通道的唯一 prompt 上限**：API 20 topic × 5 template = 100 个唯一 prompt；
  1,240 条 QA 按 prompt 去重后仅 115 条。重复 prompt 对 SFT 只是加权，不进语料。
  教训：配额按"唯一 prompt"规划，生成前先算笛卡尔积。出处：
  reports/W1/scale/qa/summary.json + data/sft-summary.json。
- **eval 参数泄漏三查**：除 prompt/id 外，必须按 (geom, load, E, ν, mesh) 参数键
  比对——同参数不同措辞仍是泄漏。本次排除 63 条，三查 0 重叠。出处：
  reports/W1/close/build_sft.py。
晋升记录：外部教师通道故障（代理瞬断 W2 / 配额耗尽 W1）同型二现 → 晋升
notes/playbook.md §7 教师通道韧性。

## 2026-12-04 · W3批（蒸馏臂与评测口径）

- **判分链的空 think 前缀假红**：swift infer 的 Qwen3 非思考输出以 `<think>\n\n</think>`
  开头，`extract_code` 把前缀当代码 → 首判 B/C 双 0（L1=0）。剥前缀后 B 的真实 L1=16/30。
  教训：评测链首跑先做单题端到端 sanity；解析器要剥模板前缀。出处：
  reports/W3/eval-B.jsonl 前后两版。
- **训练/评测格式错配是 SFT 泛化的头号杀手**：训练用通用 system + 契约 user，评测用
  家族 system（W0/H1 格式）；B 在几何 10 条全 L1 失败（省略 StaticStep、pressure 放
  Initial）。教训：SFT 的 system 直接复用评测任务的 system；错配要在训练前比对
  （本次模板对拍只查 token 级，没查 system 分布）。出处：reports/W3/infer-b.jsonl beam-0。
- **轴歧义第二次咬人（W1 已记）**：主评测 cube 用"顶面/底面"（gold=y），模型选 z，
  U2=0.188× 泊松；显式 y 诊断 5/20（25%）。教训：评测契约与训练契约的轴必须一致；
  判分前跑契约一致性检查。出处：reports/W3/eval-B vs eval-CUBE-Y。
- **3 epochs 过拟合**：train loss 0.097 / token_acc 0.977，held-out 0；降 epoch/lr
  或增多样性。出处：reports/W3/train-b.log + eval-B。
- **8B QLoRA 容量边界**：能学 cube 骨架（显式契约 5/20），几何/契约泛化不足；
  skill 实证 8B QLoRA 可能弱于 4B bf16 LoRA，W4 可换档对拍。
- **评测实现必须与 bench 同源（D-23）**：eval-heldout 构建时 cube 任务用了短 fallback
  system，丢了 H1 bench 的 CUBE-1/Step-1 契约；B/C 与 A 不是同一提示 → 首版 0/30 作废；
  修正为 bench 同源后 C=9/30（30%）→ H2 成立。教训：评测集 system/user 必须从 bench
  任务对象直接取（`item.get("system", SYSTEM)` + `item["prompt"]`），不可另写 fallback；
  已加 L4 护栏 `reports/W3/check_eval_prompts.py`（评测集 vs bench 提示 diff，0 mismatch
  才放行）。出处：reports/W3/eval-B/C vs eval-BBENCH/CBENCH。
- **同分布 80% vs OOD 30% 的拆解**：holdout 60 条 B 臂 48/60（L1/L2 60/60）→ 蒸馏模型已
  学会语料；OOD 30% 的差距主要来自评测提示分布（cube 轴歧义、几何 system 缺 Step-1、
  措辞/格式），不是能力缺失。教训：报 OOD 读数必须同时报同分布读数，否则会把
  "分布迁移"误读成"没学会"。出处：reports/W3/eval-holdout-B-summary.json vs eval-CBENCH。
晋升记录：评测链解析与格式对齐 → notes/playbook.md §3；评测集与 bench 同源检查 →
L4 护栏 reports/W3/check_eval_prompts.py（防第三次）。

## 2026-12-05 · W4批（契约鲁棒性）

- **歧义措辞增强能完全消除契约型 OOD 差距**：W3 歧义 30 条 B 5/30、C 9/30，taxonomy 全为
  step/axis；把 "顶面/底面"→y、几何 prompt 删 Step-1 的 4,300 条变体加入训练 + 1 epoch/lr 1e-4
  后，B/C 均 **30/30（100%）**。教训：契约型失败优先用确定性措辞增强（复用已 L3 验证的
  assistant，不重跑教师），而不是换模型/扩算力。出处：reports/W4/train-w4.log + evaiv2-W4-*。
- **显式集天花板是"能力饱和"信号**：显式 60 条两版均 60/60；有区分度的是歧义/新措辞集。
  评测设计把"同格式"与"新措辞"分开，后者才是迭代主读数。出处：W4-V2-* vs W4-AMB-*。
- **1 epoch 已到平台**：4 checkpoint 轨迹 21/21/21/21（holdout-30），该数据量下早期即饱和；
  后续提升靠更难数据/更大模型，不是多训。出处：eval-holdout-W4-CP*。
- **holdout 轻微波动（48→47/60）在噪声内**：保留 CI，不以单点 1 条判退化。
晋升记录：契约鲁棒性增强 → notes/playbook.md §2 训练工程（确定性措辞增强）。
