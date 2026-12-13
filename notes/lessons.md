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

## 2026-12-05 · W0–W4 复盘（跨波）

- **评测即代码：实现错误会伪装成能力结论**。W3 首版 0/30 是 eval-heldout 的 cube system
  丢了 CUBE-1/Step-1（与 bench 不同源），修正后 30%；W4 的 100% 也取决于评测口径。
  教训：先验评测链（prompt 同源、解析剥前缀、单题 sanity），再读能力。
- **分布 > 模型规模**。W3→W4 没换模型、没多训（3→1 epoch），只加 4,300 条歧义措辞，
  OOD 从 30%→100%；W3 的 loss 更低却 OOD 更差。教训：契约型失败先修数据口径。
- **显式集饱和不是胜利，是新评测集的起点**。60/60 天花板说明"同格式"已无区分度；
  迭代主读数要放新措辞/新分布。
- **训练信号与目标能力脱钩**：loss/token_acc 只测拟合；holdout 测同分布；OOD 测契约。
  三张考卷分开报，缺一就会误读。
- **外部依赖要有 B 通道**：代理瞬断（W2）→直连+重试；配额耗尽（W1）→DeepSeek 官方；
  已沉淀 playbook §7。
- **公开快照是一等交付物**：每次同步走 exporter+scan+preopen，映射记账；数据/权重永不入公开树。
晋升记录：跨波复盘三条（评测同源 / 分布优先 / 三张考卷）→ notes/playbook.md §1 与 §3。

## 2026-12-07 · W5 批（未见族判决 + 增强迭代 + 管线事故）

- **零样本读数要按族分维，合成读数会撒谎**：W4 模型 E5 总分 32.5% 背后是 A 措辞
  10/10 与 D 新几何 0/10 的两极——"契约鲁棒泛化到新措辞（含英文）"与"结构维度
  零样本为零"同时成立。预注册的"四族非零"护栏正是为暴露这一点。
- **覆盖增强有效且有传递性上限**：确定性语料（无教师）把 E5 32.5%→87.5%；但
  多契约同时保持撞容量墙——r1-r4 歧义 16→20→26→22（修一族漏一族，r4 倒退止损）。
  教训：数据加权是手术刀不是万金油，>2 轮仍不收敛就换假设（容量）而不是加剂量。
- **管线长跑必埋进程卫生坑（全部实证）**：① subprocess timeout 只杀直接子进程，
  Abaqus 求解内核孙进程成孤儿膨胀 37.6G 触发系统 OOM（把桌面 app 都带崩了）——凡是
  "启动器+kernel"结构的工具都要 start_new_session + killpg；② swift --result_path
  对已存在文件是追加写——两轮读数叠成 80 行污染判分，infer 前必须 rm -f；
  ③ 越界防护：行数超过 id 表直接 IndexError 崩掉整条护栏链，还被管道 tail 吞了
  退出码——链式脚本要 set -eo pipefail；④ "完成标记"echo 到 stdout 不进 log，
  下游看门狗永远等不到——接力锚要么进日志文件要么同链串行。
- **追加制文档的编辑纪律**：同一会话内 5 次把"追加新行"写成"替换旧行"（PLAN 判决
  行），每次靠记忆回滚。教训：追加前先 tail 读现状、以"新增行"为 new_string 的
  主体、改完 grep -c 验证行数。
- **判分器扩展的自检门可以复用**：eval_e5 的 gold+mutant 自检模式（金标 100% +
  mutant 全判错）对任何新断言类型（extract 标记）都是廉价保险，扩展口径时先跑它。
晋升记录：管线卫生四坑 → 仓外共享 skill；覆盖/容量
分界 → PLAN W5 判决行 + D-25。

## 2026-12-08 · W6 批（容量对拍 + 规模消融）

- **容量买到的是覆盖余量和部分迁移，不是抽象开关**：五臂同语料同配方同 1193 步，
  E5 覆盖随容量单调升（85→87.5→92.5%），E5b 族间抽象 14B 才破零（3/8，lsec 满分
  dome 半、ell/ring 仍 0）——"更大模型"改进的是结构维度的覆盖余量与近邻族迁移，
  族级元能力仍是逐族计价。歧义护栏与容量正交（23-27/30 五臂横盘）但吃数据
  （27→23→22 随规模缩减单调回退）：**契约保持是数据现象，覆盖是容量现象**。
- **覆盖对数据量极鲁棒，别急着加数据**：4B 在 25% 数据（4,771 条）即达 8B r3 同
  水平（E5 87.5%）；r3 级覆盖不需要 19k 语料，加数据买的是护栏（歧义）不是覆盖。
- **检查器写死输出路径会覆写历史证据**：check_e5_leakage.py 固定写
  reports/W5/e5-leakage-report.json，W6 复跑把 W5 的 40 条报告覆盖成 8 条版——
  幸亏 git 可还原。处置：backup → 复跑 → 新读数 cp 到本波名下 → 还原原件；
  任何"复跑旧检查器"的链都先看它写哪、有没有写死路径。
- **跨模型家族换模板要走对拍门，且推理端差异要一起记**：4B-2507-Instruct 是
  nothinking 家族（官方 jinja 无 think 块、swift 用 qwen3_nothinking 全等），
  推理不需要 --enable_thinking、输出无 think 前缀（判分器 strip 正则为幂等无害）；
  8B/14B 混合思考家族维持 qwen3+enable_thinking false。换模型=模板门+输出形态
  两处核查，只查其一会在判分端炸。
- **显存探针先行换来零浪费点火**：14B QLoRA 3 步探针（峰值 13,481/15,826 MiB、
  20.3s/it）把"是否 offload、全程多久"变成点火前已知数——长训前先花 15 分钟
  探针，比中途 OOM 重启省一轮。
晋升记录：检查器覆写坑 → 仓外共享 skill；容量/数据
分界 → PLAN W6 判决行。

## 2026-12-13 · 收官批（发布边界与配额排程）

- **同步批必含公开母本刷新**：W5+W6 快照推完后公开 README 的 Status 仍写"W0–W4
  closed"——导出器只搬运母本，母本没人刷就原样过期。发现路径是读者视角核对
  （README 声明 vs 仓内 PLAN 状态）。同步 checklist 末行固定加一条：母本
  README/README.zh 的 Status 与 Results 是否反映最新里程碑。
- **扫描器禁则窄于真实泄漏面**：FORBIDDEN_PATTERNS 拦住了 Abaqus 求解内核，但拦不住私有
  commit 短哈希（×14 处）与他线项目代号（他线项目）。每次同步跑扩展扫（短哈希/他线
  名/配额态/绝对路径），修复出口放在**导出器 transforms**（私有件保真、公开件清洗），
  不在源文件自审——自审会悄悄降级私有记录的指针价值。
- **配额门控 API 批的排程模式**：探针实测（429 + 重置点原样回传）→ automation 排到
  重置后 → 触发时先复探针再放批、QUOTA 自停不硬跑。本次 40/40 零失败落地；排程
  prompt 里写死红线（不动 GPU）与失败处置（报告并停，不自行改期）。
- **skill 名与仓外路径会搭 lessons 晋升行流出**（清扫批实测第四坑）：W5/W6 批的
  "晋升记录：→ skill 名（私有侧）"把私有 skill 名与 用户级 skill 目录/
  路径带进了公开树（12-05 PASS 后新增面，扫描器不拦）。扩展扫类别 +skill 名/仓外
  路径；清洗出口同样在导出器 transforms（4 条）。
晋升记录：发布边界两坑 → public-release-gate skill；配额排程模式 → 同 skill
（batch/quota 条目）。
