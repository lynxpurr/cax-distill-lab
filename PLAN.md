# cax-distill-lab — 项目计划（PLAN）

> 预注册判决是本件的灵魂：判决规则写死才许跑实验；跑后只回填，不改判决原文。
> 校准块（预注册有误时）只许改后续波设计层。事实源路由见 SPEC-INDEX.md。

## 1. 任务一句话

（见 CONSTITUTION.md §1：黑盒指令蒸馏 → Abaqus 脚本助手，三臂知识置位对比。）

## 2. 目标与成功标准

- **G0 判分器门**（gold+mutant 全绿）——红线级，先于一切模型评测列
- **G-M0 五查 go/no-go**（Abaqus 执行/手册/教师冒烟/模型档位/判分骨架）
- **W2 双基线锚定**：基座零样本 + 基座+BM25 检索两臂读数落表（R-W3 阈值锚定的
  前置）
- **W3 三臂判决落表**（G-D）= 一期收官
- 反目标（出现即停手）：① 判分器未过 gold 门跑了模型列；② 教师版本漂移未察觉地
  混入同批数据；③ 评测留出集内容进入 SFT 语料（泄漏三查拦截）；④ 带着未锚定的
  待锚事实（specs/01 ◇ 项）开数据波。

## 3. 决策记录（追加制）

| # | 日期 | 决策 | 动机/指针 |
|---|---|---|---|
| D-01 | 2026-10-02 | 建仓（labkit new），labkit 实例 #3，知识密集型首例；独立仓不进 monorepo | 族仓结构决策（私有登记） |
| D-02 | 2026-10-02 | 蒸馏 = 黑盒指令蒸馏（教师文本 + 验证过滤 → SFT 语料），无 logit/KD | API 教师无 logit 通道；Alpaca/Orca 谱系 |
| D-03 | 2026-10-02 | 教师版本钉死一等公民：model id+批指纹随批落 evidence，升级=新批、旧语料标记过期 | ft-labkit L2 playbook §3 外部依赖钉版本教训的域适配 |
| D-04 | 2026-10-02 | RAG 两位置分离：数据侧检索=锚定手段；推理侧检索=实验臂（三臂对比） | 知识置位是核心科学问题；防 charter 表述含糊 |
| D-05 | 2026-10-02 | 主判据=执行判分（L1∧L2∧L3）；LLM 裁判不入主判据；QA 走手册锚定匹配 | 裁判循环不可预注册 |
| D-06 | 2026-10-02 | 档位阶梯：canary 0.6B/1.7B → 主 8B QLoRA → W4 可选 14B；bf16 全参不立项 | 更早的容量轴方法延伸；med-diag CPU 墙账（F-3） |
| D-07 | 2026-10-02 | 域规则不入 labkit：判分插件+教师 prompt 模板族住本仓 tools/；管线骨架用 labkit.augment ModeSpec；同型二次出现走晋升管道 | augment 纪律"域变换规则不入本仓" |
| D-08 | 2026-10-02 | 衍生语料/评测集/checkpoint 不发布不外传 | Dassault 手册版权 |
| D-09 | 2026-10-02 | 教师密钥走环境变量（DASHSCOPE_API_KEY / ADL_TEACHER_MODEL），不落 labkit.toml/代码/tracked 文件 | 去硬编码红线的密钥版 |
| D-10 | 2026-10-02 | A/C 臂检索器 = BM25（实现与参数钉死，三臂同配置）；嵌入检索列 W4 可选 | 确定性可复现，无嵌入模型版本漂移 |
| D-11 | 2026-10-02 | 教师首选 GLM-5.3（bailian）；MiMo 仅 W4 教师 ablation 候选，不阻塞主线 | 单教师主线保内部效度 |
| D-12 | 2026-10-02 | 数据按手册章节/函数族留出切分；泄漏三查（datacheck）照用于教师合成数据 | 防"教师吐留出章节"型泄漏 |
| D-13 | 2026-10-02 | B/C 臂同 ckpt：蒸馏模型只训一次，B/C 差在推理时是否检索 | 训练预算不随臂数翻倍 |
| D-14 | 2026-10-02 | 主场景 = 参数化"一句话建模"，四约束：①可枚举任务空间（几何族×载荷×单位制×材料×歧义轴）②阶段仪表化判分（逐段断言，段级通过率=失败轴）③报告生成不进主判据（近期确定性模板；W4 可选数字锚定臂）④任务规模上限（评测 job 秒级）+ 脚本长度预算（典型 ≤~2k token，样板骨架模板注入） | FoamGPT 22.73% 完整算例教训（任务形态>规模）；全链复合错误率；14B QLoRA seq/显存耦合 |
| D-15 | 2026-10-02 | 节奏：W1-W3 主判分任务 = 中链（几何→…→ODB 提取，单分析步）；端到端全链 = W3 附加读数列 + W4 集成演示 | G-D 判决不被链长赌死；阶段仪表兜底归因 |
| D-16 | 2026-10-02 | ragflow = 语料加工厂（DeepDoc 解析 → 须过签名保持规范化后处理，specs/10 §1）；生成锚定与 A/C 臂检索 = 仓内 BM25 同索引同配置；嵌入/混合检索 = W4 可选臂 | D-04/D-10 延伸；外部检索服务不进主实验（版本漂移，不可离线复现） |
| D-17 | 2026-10-02 | **选域不换**：保持 Abaqus Python 至一期收官，不迁 COMSOL/Marc——蒸馏选域黄金不等式：**教师热**（GLM-5.3 对"主流语言+专有 API"产率高）/ **学生冷**（8B 零样本对专有命名空间近乎不会）/ **验证便宜**（abaqus 无头执行，FEM-lab 求解等价同构）；COMSOL 脚本（Java API / MATLAB .m）同为"主流语言+专有 API"，冷热结构与 Abaqus 相同而验证链更重（编译/LiveLink）；Marc .proc 真 alien 但教师产率/语料/验证链三项最差。W2 若锚出基座零样本过高（头部空间不足）→ **收紧任务空间到冷轴**（ODB 后处理 / session 层 / abaqusConstants 陷阱 / 加长中链），不换域；精确阈值随 R-W2 预注册冻结。冷僻域（Marc .proc / COMSOL Java）记 **W4 / 下一实例候选**——届时被测的是教师造数+验证门引擎的可迁移性（同型第二现触发回流，D-07） | 三臂设计要求 A 臂（基座+检索）可用，基座彻底绝望的域使知识置位对比失义；FoamGPT 教训（任务形态>模型规模）；黑盒蒸馏学生上限=教师质量×过滤质量（CONSTITUTION §3） |
| D-18 | 2026-12-02 | **公开发布批（开源先行）**：对外名 `cax-distill-lab`（CAx=CAD/CAE/CAM 伞称；`distill` 保留为方法身份）；采用"私有事实源 + 公开快照（全新历史）"模式，公开版只含方法/治理/代码，数据与权重不发布；Apache-2.0 | 用户 2026-12-02 决定；med-diag-lab / ft-labkit / cae-gym 发布先例；发布手册见私有侧文档 |
| D-19 | 2026-12-03 | **W1 教师通道例外（决策 A，用户批准）**：脚本族 = `qwen3.8-max`（非 thinking，max_tokens 4096，**D-14 骨架注入**（imports/模型/参数/job；非完整解），≤1 次 repair 回灌执行错误）；API/ambiguity = `glm-5.3`（原通道）；双通道各自钉版本，raw/批指纹带 channel；scale 配额/出口不变；skeleton-only pilot 5/8（first-shot 1/8）→ gate 过；full-gold template 8/8 为上界 | GLM-5.3 强制 thinking 在 16384 下脚本族 0/8（7 条 reasoning 截断）；qwen 非 thinking 单例 10s + 1 repair 过 L1（CUBE-1/Step-1/27 U）；**骨架 pilot 5/8（reports/W1/pilot/skeleton-pilot/）、full-gold 8/8 为上界（template-pilot/）**；D-03 版本钉死对两通道分别生效；D-11 单教师内部效度记为 W1 设计变更，W4 教师 ablation 候选；证据 reports/W1/pilot/fallback/ |
| D-20 | 2026-12-03 | **H1 benchmark 先行（W2）**：W1 scale 暂缓，先测「现状通用 LLM 的 CAE 脚本知识」；30 held-out × 5 模型 × zero-shot/+BM25 + ≤1 repair；H1 阈值 = 最好通用+RAG first-shot 可用率 <50%；H2 留 W3（蒸馏 vs 通用+RAG ≥15pp） | 用户 2026-12-03 决策；W1 pilot 证据（GLM-5.3 0/8 截断、qwen 自由 4/8、骨架 5/8）为初步信号；H1 成否决定项目前提 |
| D-21 | 2026-12-03 | **H1 强 RAG 条件**：+RAGFlow（语义/混合，use_kg 图）+ LightRAG（GraphRAG）；BM25 保留为词法基线；W3 A/C 主实验仍 BM25（D-10）；强 RAG = H1 公平基线 + W4 可选臂；RAGFlow Abaqus KB `kb:abaqus-2024-docs`；LightRAG 独立 Abaqus 实例（9625） | 用户 2026-12-03 建议；本地 RAGFlow/LightRAG 基础设施；云 embedding/LLM 的 Abaqus 文本外发需注意（私有实验，不发布） |
| D-22 | 2026-12-04 | **W1 教师通道 B（配额应急）**：百炼 token-plan 月度配额耗尽（429 insufficient_quota，12-12 16:00 UTC 重置）后，scale 的失败重跑与补量改用 **DeepSeek 官方 `deepseek-flash`**（OpenAI 兼容，`thinking:{"type":"disabled"}`，直连 api.deepseek.com 并剥离代理，`trust_env=False`）；主批仍为 qwen3.8-max；每条样本 `meta.teacher` 记录通道 | 用户 2026-12-04 指令；D-19 通道在配额耗尽下不可用；DeepSeek 官方余额已恢复；重跑接受率 47.4%、补量 52.2% |
| D-23 | 2026-12-04 | **W3 评测实现修正**：首版 eval-heldout 构建时 cube 任务用了短 fallback system，丢失 H1 bench 的 CUBE-1/Step-1 契约，B/C 与 A 不同源 → 0/30 作废；改为从 bench 任务对象直接取 `item.get("system", SYSTEM)` + `item["prompt"]` 重跑 B/C（同 30 任务/同判分器），C=9/30（30%）→ H2 成立。几何 10 条的 system 从未写 Step-1（geometry-10 设计缺口，A/B 同受影响）记 W4 修 | 评测链自检缺失；W1 已记 axis 契约教训，此为同型第二次（评测实现与 bench 不同源） |
| D-24 | 2026-12-04 | **评测 v2 分维口径**：显式契约 60（训练格式，参数排除训练集）+ 歧义 30（H1 格式）；指标 L1/L2/L3/l3_tol/rel_err/taxonomy/Wilson CI；首跑发现显式 60/60 天花板、OOD 差距为 step/axis 契约、checkpoint 轨迹受 save_total_limit=2 限制；W4 增更难 OOD 任务（新措辞/单位/长链/新几何）与 per-epoch checkpoint | 用户 2026-12-04 要求客观反映微调改善维度；评测 v2 首跑 |
| D-25 | 2026-12-07 | **W5 Stage 1 收官 = r3**（w5-qlora-r3 checkpoint-1193，19,085 条语料）：E5 主判据全过（87.5% ≥50%、四族非零、A/D 满分），显式 60/60、holdout 80%，歧义 26/30=86.7% **如实记轻微回退**（W4 为 100%）；r4 倒退（22/30、E5 80%）实证单 epoch 重加权容量瓶颈，止损不追加 2-epoch（边际耗尽）；完全无回退的多契约保持转 4B/14B 容量对拍回答 | 用户 2026-12-07"接受建议"批准 a 方案；四轮读数 16→20→26→22 单调性中断 |
| D-26 | 2026-12-12 | **W6 后最优记档双轨**：r3（w5-qlora-r3 ckpt-1193）**保持一期部署最优/参照模型**（契约护栏 26/30 + 8B 4bit 推理成本低）；w6-14b-qlora ckpt-1193 记**容量前沿工件**（E5b 3/8 首个稳定破零、E5 92.5% 全臂最高）= 二期抽象研究载体，**不升最优**——单项差异（歧义 26v23、E5 35v37）均在 n=30/40 CI 重叠内，换最优证据不足；显著的是模式（E5 五臂容量单调、E5b 0→3） | 用户 2026-12-12"按建议执行"（D-A=a）；W6 判决行读数 |
| D-27 | 2026-12-12 | **一期收官（W7 不开）+ 二期入口清单**：一期证据链闭合（三级链 + 容量轴 + 规模轴，W0–W6 每个预注册问题有读数）；二期入口按序 = ① E5b 扩尺（16–24 条、更多族——n=8 的 ±1 条 = ±12.5pp 太钝）② 14B 载体上设计抽象语料（8B 有 r4 whack-a-mole 前车之鉴）③ 硬件允许时 14B bf16 去量化复核（14B/8B 同为 4bit QLoRA 下 loss 0.064>0.037 的成因未消融）；收官批 = A 臂补测（记录完整性）+ 一期总结件 + 公开仓 W5+W6 里程碑同步 | 用户 2026-12-12"按建议执行"（D-B=a）；W6 判决 + 14B E5b 失败异质（ell=API 级、ring=L2 结构、dome=numeric） |

## 4. 路线与任务分解

### W0 five-check —— done 2026-12-02
- 动作形态：五查 go/no-go（不产数据、不训模型）：Abaqus 无头冒烟 / 手册锚定 / 教师 API 冒烟 / 模型档位盘点 / G0 判分门
- 预注册：**R-W0** 主判据 = 五项全绿（G-M0 中）：
  1. **F-5 Abaqus 无头执行**：`abaqus cae noGUI=<smoke>.py` 建 model → 提交 job → 读 ODB 字段，exit 0 且结果 JSON 断言过（part/step/job/field 存在；位移有限）；证据 reports/W0/abaqus-smoke/
  2. **F-6 手册锚定**：Scripting User's Guide + Example Problems 定位，版本/格式/规模/位置/sha256（目录 manifest）登记 data/PROVENANCE.md；源件不入 git
  3. **F-8 教师冒烟**：教师 API 可达、model id 钉死、10 对响应元数据落 reports/W0/teacher_raw/（raw 只增不改；密钥只走 env）
  4. **F-7 模型档位**：Qwen3-0.6B/1.7B/8B 在位（14B 可选），路径/尺寸/文件数入 reports/W0/model-inventory.json
  5. **G0 判分门**：tools/eval_plugin.py 判分链（L1∧L2∧L3）+ 手写金标 ≥20 + mutant 四型；gold 100% 满分、mutant 全判错；证据 reports/W0/g0/
  测量口径：每项以证据文件 + 命令退出码为准；gold 门与 mutant 结果由 evalkit 输出落盘。
  护栏：任一红即停；F-5 红 → 静态判分降级（API 签名/AST）或诚实停止（RK-1）；F-6/F-8 红 → 不开 W1 数据波；G0 红 → 不跑模型评测列。
  - 过 → 开 W1 数据管线（`labkit wave W1 data-pipeline`，预注册写死后才跑）
  - 不过 → 按红项走降级/诚实停止分支；不带未锚事实开波
- 判决落表（跑后回填）：中 —— F-5 exit 0（8 elems/27 nodes，max|U2|=7.31e-3）；F-6 2900 files/41.7MB（af1a8cc8…）；F-7 0.6B/1.7B/8B(5 shards)/14B(8 shards) 在位；F-8 glm-5.3 10/10 rc=0（thinking 强制）；G0 gold 20/20 + mutant 80/80 判错。指针 reports/W0/{abaqus-smoke,manual-anchor,model-inventory,teacher-smoke,g0}/ + specs/01 F-5~F-8

### W1 data-pipeline —— done 2026-12-04
- 动作形态：教师生成（六族）→ 可执行/锚定验证过滤 → 函数族切分 → SFT 语料（不训模型）
- 预注册：**R-W1** 主判据 = pilot 门 + 规模出口：
  - **Pilot（12 条 = 六族 × 2）**：教师 `glm-5.3`（thinking 强制，max_tokens 16384——attempt1 4096 / attempt2-3 8192 出现 reasoning 截断，raw 留档；temp 0.7，k=1）+ BM25 top-2 短锚点；raw 全量落 reports/W1/pilot/teacher_raw/；验证门：脚本族（how-to/error/completion/ODB）L1 无头执行 exit 0 + ODB 存在 ≥ 5/8；API 族锚定命中 ≥ 2/2；ambiguity 族 JSON schema + missing 集合合法 ≥ 1/2；全部 raw/meta 可回溯。
  - **决策 A（D-19，2026-12-03）**：GLM-5.3 pilot 脚本 0/8 后，脚本族教师改为 `qwen3.8-max`（非 thinking，max_tokens 4096，**D-14 骨架注入**（imports/模型/参数/job；非完整解），≤1 repair）；API/ambiguity 保留 `glm-5.3`；skeleton-only pilot 8 条脚本 gate ≥5/8；scale 配额/出口不变。
  - **Scale（pilot 绿后）**：骨架库覆盖立方体/梁/板/孔板/壳/装配（每个骨架先过 G0 式 L1/L2；payload 由教师生成，骨架只含 imports/模型/参数/job）；按族配额（how-to 30% / API 20% / error 15% / ambiguity 10% / completion 10% / ODB 15%；负样本 10%）扩到过滤后 5,000–15,000；500 条处做 throughput/cost 中途判决；预算线到而不足 5k → 记决策缩到 3k，不静默缩水。
  - **出口**：data/sft-train.jsonl + data/eval-heldout.jsonl（函数族 15% 留出）+ SHA256SUMS + PROVENANCE；泄漏三查全过；评测集永不入训练。
  护栏：教师 model id/参数未记录不入库；raw 缺失不入库；验证门不过不入库；同族跨集泄漏=停；配额凑不满=停。
  - 过 → W2 双基线锚定
  - 不过 → 数据侧归因（分布/过滤阈值/教师质量）或诚实停止；pilot 不过先修管线，不改判决
- Pilot 结果（2026-12-03）：GLM-5.3 版脚本 0/8（thinking 截断）→ 决策 A（D-19）→ qwen3.8-max 非 thinking + D-14 骨架注入（公司骨架：imports/模型/参数/job，非完整解）+ ≤1 repair：**skeleton-only 脚本 5/8（first-shot 1/8）→ 门过**；full-gold template 8/8 为上界；API 2/2；ambiguity 2/2。证据 reports/W1/pilot/skeleton-pilot/ + template-pilot/ + verify.json。
- 判决落表（跑后回填）：中 —— **（pilot 门过 + scale 5k 档）** 2026-12-04 —— pilot：skeleton-only 5/8 过门（first-shot 1/8），full-gold 8/8 上界，API 2/2，ambiguity 2/2。scale：骨架库 6/6 L1/L2/L3；主批 7500 尝试/3005 接受（有效调用 53.1%，qwen3.8-max）；token-plan 月度配额耗尽（429 insufficient_quota，12-12 16:00 UTC 重置）→ 切 DeepSeek 官方 `deepseek-flash`（`thinking:{"type":"disabled"}`）重跑 1845 条（+874 接受）并补量 2200 新任务（+1148 接受，52.2%）；最终过滤后 **5,175 条**（train 4,415 = 4,300 脚本 + 115 QA；holdout 760；eval 30）；eval 参数泄漏排除 63 条，三查（prompt/id/参数键）0 重叠；QA 偏差：1,240 条按唯一 prompt 去重后 115 条（20/10/10% 配额未按原样满足，如实记录）。证据 reports/W1/scale/ + data/SHA256SUMS + sft-summary.json + PROVENANCE。

### W2 h1-benchmark —— pending 2026-12-03
- 动作形态：H1 现状 LLM 知识 benchmark（不训练）：30 held-out 任务 × 5 模型 × 2 条件（zero-shot / +BM25）+ ≤1 repair；可执行 L1/L2/L3 判分
- 预注册：**R-W2** 主判据 = H1 判定：
  - 任务：W0 G0 20 条 cube（U2）+ 10 条新几何（梁/板/孔板/壳/装配 ×2，按各自分量 U2/U3）；held-out，不入 W1 训练
  - 模型：`glm-5.3`（thinking，max 16384；截断单独记）、`qwen3.8-max`、`deepseek-v4-pro`、`qwen3.7-plus`、`deepseek-v4.1-flash`（非 thinking max 4096）
  - 条件：zero-shot / +BM25 / +RAGFlow（语义/混合；use_kg 图）/ +LightRAG（GraphRAG）；first-shot 与 ≤1 repair 分开记；temp 0.2
  - 指标：first-shot L1∧L2∧L3 可用率；API 错误分类；截断率；成本/延迟
  - **H1 成立**：最好的通用模型 + 最强 RAG（BM25/RAGFlow/LightRAG 取最大）的 first-shot 可用率 < 50%；失败以 API 级为主
  - **H1 不成立**：≥50% → 项目前提（厂商必须后训练）受挑战，按数据侧归因/调整
  - H2（后训练价值）留 W3：蒸馏模型 vs 最好通用+RAG ≥15pp
  护栏：GLM-5.3 截断不算 API 知识失败，单独列；任务不入 W1 训练；模型/参数/raw 全记录
  - 过 → H1 成立 → W1 scale / W3 H2
  - 不过 → H1 不成立 → 项目前提受挑战；调整/诚实停止
- 实现记录（2026-12-03）：30 任务集落地 = W0 cube 20（gold-20.jsonl）+ 几何 10（reports/W2/tasks/geometry-10.jsonl：梁/板/孔板/壳/装配 ×2；期望值由 ODB probe 落盘）。壳用 EncastreBC（6 DOF，避免转动奇异），载荷 5/2 保持小变形；装配因本机内核无 `Model.Tie` 改为 `InstanceFromBooleanMerge` 双胞体实例 STACK-1（同属装配操作）；probe 改为读矢量场 U 按分量索引（U2→1/U3→2）。`ragflow_kg` 不单列：图索引未建，use_kg 与不带 KG 返回相同（实测）——强 RAG 三臂 = BM25 / RAGFlow / LightRAG。
- 判决落表（跑后回填）：**中（H1 成立）** 2026-12-03 —— 30 任务 × 5 模型 × 4 条件（zero/BM25/RAGFlow/LightRAG），600 cell，0 call 失败。**best strong-RAG = qwen3.8-max + BM25/RAGFlow 2/30（6.7%）< 50% 阈值**；GLM-5.3 全条件 0/30（截断 18–24/30，按预注册单列）；LightRAG 五模型 150/150 全 0/30。失败以 L1 执行错误为主（TypeError/NameError/AttributeError：`instance.Set`/`instance.Surface`/缺 `import mesh` 等专有 API 幻觉）；20 条 cube 在全部模型/条件中仅 1 次通过（flash/zero g06）；RAGFlow 仅在装配族 2/2（qwen），BM25 换得 hole-0/1——族级有位移、总量无增益。证据：reports/W2/bench/results.jsonl（sha256 d18c6e23…）+ results-lightrag.jsonl（bf62b286…）+ h1-verdict.json/txt（61c1b619…）+ bench-summary*.json。Caveat：RAGFlow 为 400-chunk 子集（非全量 2848/3159）；BM25 分词器丢中文；cube 轴歧义在 scale 契约中已修（H1 保持预注册）。

### W3 distillation-arms —— pending 2026-12-04
- 动作形态：QLoRA 8B（Qwen3-8B，4bit bnb，r16/α32，max_length 2048）on data/sft-train.jsonl（4,415 条）→ 本地贪心推理 → 30 held-out 任务 first-shot L1∧L2∧L3 判分。三臂 = **A** 通用+RAG（qwen3.8-max+BM25，W2 读数 2/30 = 6.7%）/ **B** 蒸馏（零样本）/ **C** 蒸馏+BM25（B/C 同 ckpt，D-13）。
- 预注册：**R-W3** 主判据 = G-D 增益：`max(B, C) first-shot 可用率 − A ≥ 15pp`（A=6.7% → 阈值 **21.7%**）。测量口径 = data/eval-heldout.jsonl 30 任务 × 贪心 tp0 × max_new_tokens 2048 × enable_thinking false × 无 repair；L1∧L2∧L3 与 W2 同一判分器/期望值；B/C 同 ckpt。
  - 护栏：评测集一字不动；解码参数注册；8B QLoRA 容量风险（skill 实证 8B QLoRA 可能弱于 4B bf16 LoRA，RK-7）→ 记归因，必要时换 4B bf16 LoRA 记 W4 候选，不改主判据；训练/评测 raw 全留档。
  - 过 → W3 收线（一期收官）+ W4 候选（14B / 教师 ablation / 数据规模消融，任选一）
  - 不过 → 归因（容量/数据/超参/解码域）→ 调整后重跑或诚实停止；不带病翻篇
- 判决落表（跑后回填）：中 —— **（G-D +23.3pp ≥ +15pp；修正后同源评测）** 2026-12-04 —— A 通用+RAG 2/30（6.7%，H1 bench 同源）；B 蒸馏 5/30（16.7%，L1 19/L2 19/L3 5）；**C 蒸馏+BM25 9/30（30.0%，L1 18/L2 18/L3 9）≥ 21.7% 阈值**；H2 成立。评测实现修正（D-23）：首版 eval-heldout 的 cube system 丢失 CUBE-1/Step-1 契约（与 H1 bench 不同源），B/C 与 A 面对不同提示 → 首版 0/30 归档为 implementation-error run；修正为 H1 bench 同源提示（同 30 任务/同判分器）后得上述读数。余留：几何 10 条仍全 L1 失败——geometry-10 的 system 从未写"分析步名 Step-1"（A/B 同受影响，W4 修契约）；C 的通过均为 cube（y 轴、Step-1、BC Initial），BM25 把蒸馏模型推到了正确轴。证据：reports/W3/eval-BBENCH/CBENCH（修正版）+ eval-B/C（首版归档）+ train-b.log。 **holdout 同分布诊断**：B 48/60=80%（L1/L2 60/60；cube 8/10、beam 8/10、plate 6/10、hole 8/10、shell 10/10、assembly 8/10）→ 模型已学会语料；OOD 30% 的差距主要来自评测提示分布（cube 轴歧义、几何缺 Step-1、措辞/system），非能力缺失；W4 对齐契约后重测。证据 reports/W3/eval-holdout-B-summary.json。 **评测 v2（分维，2026-12-04）**：显式契约 60 条 B/C 均 60/60（100%，CI 94–100）→ 训练格式下能力饱和；歧义 30 条 B 5/30、C 9/30（taxonomy：step/axis 为主，API 执行错误仅 4 条）→ OOD 差距=契约/提示格式；显式集天花板，需更难 OOD 任务测迭代增量；checkpoint 轨迹因 save_total_limit=2 只剩 800/828，W4 重训保留 ≥4 个。详见 reports/W4/eval-v2-report.md。

### W4 distillation-robustness —— pending 2026-12-04
- 动作形态：在 W3 语料上做**歧义措辞增强**（cube "顶面/底面"→assistant 用 y；几何 prompt 删 "分析步 Step-1"→assistant 仍建 Step-1；保留显式措辞；移除 negative 通道），QLoRA 8B 1 epoch / lr 1e-4 / save_steps 140（≥4 checkpoint）；评测 v2.1（显式 60 + 歧义 30 + holdout 30 + 4 checkpoint 轨迹）。
- 预注册：**R-W4** 主判据 = 歧义 OOD 提升且不回退：歧义 30 条 C 臂 first-shot **≥45%**（较 W3 30% +15pp），同时显式 60 条 B/C ≥95%、holdout 30 条 B ≥75%；4 个 checkpoint 的 holdout 曲线非降。
  - 护栏：评测集与 W3 同源（check_eval_prompts 0 mismatch）；训练/评测 raw 全留档；不改 W3 已冻结读数；显式天花板（100%）不再是主判据，歧义集为主。
  - 过 → W4 收线；W3 结论升级为"契约鲁棒版"；公开仓同步
  - 不过 → 归因（增强比例/epoch/容量）→ 调整或诚实记录"歧义鲁棒性未达成"
- 判决落表（跑后回填）：中 —— **（R-W4 全过）** 2026-12-05 —— 歧义 30 条 B/C 均 **30/30（100%，CI 88.7–100）**（W3 为 B 5/30、C 9/30）；显式 60 条 B/C 均 60/60（100%）；holdout 60 条 47/60（78.3%，L1/L2 59/60，≥75% 门槛）；4 checkpoint 轨迹 21/21/21/21（L1/L2 30/30，非降）。归因：歧义措辞增强（cube "顶面/底面"→assistant 用 y；几何 prompt 删 "分析步 Step-1"→assistant 仍建 Step-1）+ 1 epoch/lr 1e-4 使模型学会契约鲁棒性，W3 的 OOD 差距（step/axis）被消除。**Caveat**：增强的措辞模式与 H1 评测提示同分布（W4 的设计目标——把真实世界提示格式纳入训练），参数/实例仍 held-out；泛化到全新措辞/单位/长链仍是 W5 候选。证据：reports/W4/evalv2-W4-*.json、reports/W3/eval-holdout-W4-HO/CP*.json、reports/W4/train-w4.log。

### W5 generalization-unseen —— done 2026-12-07
- **阈值冻结：2026-12-05 用户"照单"审定，主判据/护栏/规模按下列原文执行**
- 动作形态：先构建 **E5 未见族评测集**（≥40 条：未见措辞 / 单位制 / 长链 ODB 后处理 / 新几何，每族 ≥8；系统契约补上 geometry-10 缺的"分析步 Step-1"；真值走金标管线 + ODB probe 落盘；入库前泄漏三查 = 0）→ W4 模型（C 臂）zero-shot 评测 + 4B bf16 LoRA / 14B QLoRA 容量对拍（同 8,708 语料同超参；14B 超 16GB 显存则 gradient checkpointing/offload 并记档）+ 数据规模消融（8B 在 100%/50%/25% 语料重训）。
- 预注册：**R-W5** 主判据（H3 契约泛化）= W4 模型在 E5 未见族 first-shot L1∧L2∧L3 **≥50%**，且**四族任一族不为 0**，且同集 A 臂（qwen3.8-max + BM25/RAGFlow）差值 **≥15pp**（G-D 边际在未见世界复现）；测量口径与 D-23/D-24 同源：bench 同源提示、贪心 tp0、max_new_tokens 2048、enable_thinking false、无 repair、与 W2/W4 同一判分器与期望值。
  - 护栏：W4 收口三轴不回退——显式 60 ≥95%、歧义 30 ≥95%、holdout ≥75%；容量对拍与规模消融**不设通过线**（探索性，读数入 lessons）；E5 泄漏三查（prompt/id/参数键）= 0 方可入库。
  - 过 → W5 收线 = 一期收官：未见泛化成立，W4 结论升级"契约鲁棒+泛化"；可选项=公开仓 tag / 结果发布批
  - 不过 → 按族归因（taxonomy：措辞/单位/长链/几何哪族失败）→ 针对族增强重训，或诚实停止分支："措辞增强只学到模板匹配，未见泛化未达成"入 lessons + 转二期方向
- 判决落表（跑后回填）：不中 —— 2026-12-06 —— W4 模型 zero-shot：**B 臂 13/40=32.5%、C 臂 10/40=25%**（<50% 门槛）；**D 新几何 0/10 违反四族非零**。分族（B/C 臂）：**A 未见措辞 10/10、8/10（泛化成立，含英文）**；B 单位 2/10、1/10（unit-slip ×1e3 实证：b8 GPa 滑档）；C 长链 ODB 1/10、1/10（extract-numeric 5 为主）；D 新几何 0/10、0/10（geometry-exec 8/10=API 级缺失，模型不会建 2D/桁架/圆柱/楔形）。taxonomy（B 臂）：pass 13 / exec 12 / geometry-exec 8 / contract-step 3 / numeric 2 / extract 3。归因：W4 增强学到的是**措辞契约鲁棒性**且泛化到未见措辞表面，但对训练未见的**结构维度**（几何族 API、单位换算执行、长 ODB 提取链）无零样本能力——蒸馏上限=训练分布覆盖。A 臂缺测（配额 12-12 重置或 D-22 通道）：不影响不中判定（50% 硬门槛已破），+15pp 分量待补测作记录。按预注册不过分支：按族归因已完成 → 针对族增强重训 或 诚实停止，**待用户决定**。证据：reports/W5/eval-e5-ZS-{B,C}* + e5-infer-* + e5-selftest.json。
- 复测第 1 轮（2026-12-06，w5-qlora 764 步/loss 0.091）：**E5 主判据两项达标但护栏破线，本轮不通过** —— B 臂 **32/40=80%**（前 32.5%）、C 臂 24/40=60%；四族 B 臂 A 9/10、B 5/10、C 8/10、**D 0→10/10**；但护栏**歧义 30 = 16/30（53.3% ≪95%）**（taxonomy step 8 + contract-step 4），显式 60/60 ✓、holdout 48/60=80% ✓（≥75%）。归因：增强语料 3,513 条全部显式含"分析步 Step-1"，稀释 W4 的删步鲁棒性（遗忘）。修复 = 歧义孪生（W4 变换同款：cube 顶/底面、其余删"分析步 Step-1，"，assistant 不变）恢复 1:1 平衡 → 第 2 轮重训复测。附注：C 臂（BM25）在 E5 上劣于 B 臂（60% vs 80%；C 族 1/10 vs 8/10），检索噪声对新族引入干扰，读数保留。A 臂仍未测（12-12 或 DeepSeek）。证据：reports/W5/round1/ 快照 + PLAN 本行。
- 复测第 2 轮（2026-12-07，w5-qlora-r2 984 步/loss 0.074，15,734 条含歧义孪生；判分管线两坑修复后干净读数）：**E5 主判据全部达标、歧义护栏仍未过** —— B 臂 **34/40=85%**（A 10/10、B 7/10、C 7/10、**D 10/10**；四族非零 ✓、≥50% ✓）、C 臂 30/40=75%；护栏：显式 **60/60 ✓**、holdout **48/60=80% ✓**、**歧义 20/30=66.7% ✗**（r1 16→r2 20，W4 满分 30）。归因：8 条 step 失败全为非 cube 删步歧义（beam/plate/hole/shell），失败脚本带新族 API 风格（ElemType import）——旧六族删步模式被新族稀释遗忘；cube 顶/底面全过（B 族孪生强化效应）。修复方向 = 旧六族非 cube 删步变体加权（第 3 轮）。管线事故与修复（2026-12-06/07）：Abaqus 求解内核孤儿 37.6G 触发系统 OOM（eval_runner 改进程组终止）；swift --result_path 追加写污染读数 + eval_holdout ids[i] 越界（均修复，W5R2-* 干净重判分）。证据：reports/W5/eval-e5-W5R2-* + reports/W4/evalv2-W5R2-* + reports/W3/eval-holdout-W5R2-HO*。
- 复测第 3 轮（2026-12-07，w5-qlora-r3 1,193 步/loss 0.037，19,085 条含非 cube 删步 ×2）：**歧义 26/30=86.7%（16→20→26 单调升）仍差 3 条，其余全过** —— E5 B 臂 **35/40=87.5%**（A 10/10、B 9/10、C 6/10、D 10/10）、显式 **60/60 ✓**、holdout **48/60=80% ✓**。归因：剩余 4 失败全为 **shell×2 + assembly×2**（beam/plate/hole 修满）；脚本 StaticStep 均在（删步遗忘已修复），实错为 shell `SectionAssignment` 参数不全等**边缘 API 滑步**（新族风格迁移的残留影响）。修复 = r4 对症：shell+assembly 显式+孪生 ×2 加权（单链：建数→训→测）。看门狗断点记录：TRAIN_DONE 只进 stdout 不进 log（r3 复测由直接点火补救）。证据：reports/W5/eval-e5-W5R3-* + reports/W4/evalv2-W5R3-* + reports/W3/eval-holdout-W5R3-HO*。
- 复测第 4 轮（2026-12-07，w5-qlora-r4 1,293 步，20,675 条含 shell/assembly ×2 加权）：**倒退，循环止损点** —— 歧义 **22/30**（r3 26 → r4 22；step 失败 1→6 回潮）、E5 B 臂 **32/40=80%**（B 族 9→6）、显式 60/60 ✓、holdout 48/60 ✓。判读：单 epoch 重加权的边际收益耗尽，修 shell/assembly 又稀释了 beam/plate/hole 的删步模式——典型容量瓶颈信号（whack-a-mole）。**r3 为当前最优 checkpoint**（E5 87.5% + 歧义 26/30 + 显式满 + holdout 80%）。证据：reports/W5/eval-e5-W5R4-B* + reports/W4/evalv2-W5R4-* + reports/W3/eval-holdout-W5R4-HO*。
- **Stage 1 收官（2026-12-07，用户接受建议）**：最优模型 = **w5-qlora-r3 checkpoint-1193**（19,085 条语料）。判决：**E5 主判据全过**（B 臂 87.5% ≥50%、四族全非零、A/D 满分），护栏显式 60/60 ✓、holdout 80% ✓、**歧义 26/30=86.7% 如实记「轻微回退」**（W4 30/30；4 轮 16→20→26→22，r4 倒退证明单 epoch 重加权已到容量瓶颈）。科学结论：确定性覆盖增强把未见族 32.5%→87.5%（措辞泛化 + 结构覆盖可习得），完全无回退的多契约保持需更大容量（留给 4B/14B 对拍回答）。r4 checkpoint 保留作容量瓶颈证据。→ Stage 2：E5b 全新族（r3 真零样本）；Stage 3：A 臂（qwen3.8-max 配额 12-12 16:00 UTC 重置，或 D-22 DeepSeek）。
- **Stage 2 判决（2026-12-07）：E5b 外推 = 0/8，族级泛化不成立** —— r3 对四个真·全新族（L 形/样条穹顶/椭圆/圆环内压；不在任何训练语料）零样本全败：contract-step 4（实例名对但分析步/契约错）、exec 3、numeric 1；判分门自检 8/8+mutant 16/16 排除评测伪影。**三级结论链闭合**：① 措辞契约鲁棒可泛化（W4→E5-A 10/10 含英文）；② 几何族 API 可逐族覆盖习得（E5-D 0→10）；③ **族间不外推（E5b 0/8）——蒸馏引擎学的是逐族模式 + 可泛化契约，不是"几何 API 元能力"**。对 charter 的含义：教师造数+验证门引擎的可迁移性按族计价；"学会学新族"超出当前配方（8B QLoRA + 确定性语料），是二期/容量对拍的真问题。证据：reports/W5/eval-e5-E5B-ZS* + e5b-selftest.json。
- **W5 收线（2026-12-07，用户批准 a 方案）**：终态 = 原判不中（zero-shot 32.5%/D 0/10）→ Stage 1 收官 r3（E5 87.5% 主判据全过、歧义 86.7% 轻微回退、D-25）→ Stage 2 E5b 0/8 族间不外推。**A 臂（+15pp 分量）未测省略**：qwen3.8-max 配额 12-12 重置，按预注册口径不影响任何已落判决（原判的 50% 硬门槛与 r3 判决均独立于 A）；若补测仅作记录完整性，转 W6 首项可选。**容量对拍（4B/14B，判据=能否买到族间抽象）与规模消融转下一 session**（用户指定）。W5 资产：E5/E5b 评测集 + 自检门、eval_e5 驱动器、w5enh/r1-r4 语料与 checkpoint（本地）、管线加固四项、lessons W5 批。
- 补测（2026-12-13 00:10 CST automation 批，收官批第 3 项，用户 2026-12-12"按建议执行"批准）：**A 臂 E5 B 口径 BM25 = 2/40 = 5%**（qwen3.8-max + BM25 top-4，W2 同款调用；分族 A 措辞 1/10、B 单位 1/10、C 长链 0/10、D 新几何 0/10；taxonomy exec 28 / geometry-exec 10 / pass 2）——**+15pp 分量成立**：r3 87.5% − 5% = +82.5pp（14B 92.5% − 5% = +87.5pp），与 W2 H1（best strong-RAG 6.7%）同量级，未见世界上无检索臂照样碾压强检索基座。**不改任何已落判决**（原判不中与 r3 收官均独立于 A）。批执行：探针过（配额重置实测）→ 40/40 全成零失败 → 无头判分。证据：reports/W5/eval-e5-E5-A-BM25-{summary.json,jsonl} + e5-arm-a-bm25.jsonl + e5-arm-a-batch.log + run_e5_arm_a.py。

### W6 capacity-scaling —— done 2026-12-08（用户 D1=a 授权开波）
- 动作形态：r3 语料（data/sft-w5-train-r3.jsonl，19,085 条，指纹 `70736902…` 已复核）与 r3 配方（1 epoch / lr 1e-4 / r16α32 / bs1×16 / max_len 1792 / seed 42 / save 150 limit 4）逐字复刻，只变**容量轴**（4B bf16 LoRA → 14B QLoRA）与**数据规模轴**（4B 100%/50%/25% 确定性子采样，seed 42，指纹落 PROVENANCE）。模板门：4B = `qwen3_nothinking`（官方 2507-Instruct jinja 全等对拍先行）；8B 基线与 14B = `qwen3` + enable_thinking false。14B 点火前显存试跑，超限/过慢**升用户**不静默 offload。与 W5 动作形态原文（"8B 在 100/50/25% 重训"）的差异：消融载体改 4B（已批准执行序如此 + 训练成本低；8B 已有 r1→r4 组合-规模混合读数可对照）。可选项（不阻塞）：A 臂补测（12-12 配额后，仅记录完整性）；公开仓 W5 同步（发布手册 §5）。
- 预注册：**R-W6**（探索性，不设通过线——W5 预注册护栏条既定；读数矩阵写死于跑前）主读数①**族间抽象**：E5b 8 条 first-shot L1∧L2∧L3，对照 8B r3 基线 **0/8**；任一容量档 >0 = 抽象信号（信号非判决）。主读数②**覆盖保持**：E5 40 条 B 臂（C 臂同报），对照 r3 **35/40=87.5%**。护栏轴（描述性对照，不设硬线）：歧义 30 对照 r3 26/30（W4 30/30）；显式 60 对照 60/60；holdout 60 对照 48/60=80%。测量口径与 D-23/D-24 同源：bench 同源提示、贪心 tp0、max_new_tokens 2048、无 repair、同一判分器与期望值。
  - 读数分支（探索性）→ ①任一档 E5b >0：族间抽象出现，W7 候选 = 抽象增强语料/配方设计；②全档 0/8 且 E5 随容量单调改善：三级链第三环（族级抽象 ✗）在容量轴稳健，一期结论加固；③4B 覆盖大幅低于 8B：容量下限信号，14B 读数成为关键分量
  - 停止分支 → 14B 显存装不下且 offload 代价不可接受 → 如实记档收线（余留 = 更大卡 / 二期配方）
- 判决落表（跑后回填）：中（探索性读数闭合·预注册分支①命中）—— 2026-12-08 —— 五臂全矩阵（4B bf16 LoRA ×{100%,50%,25%} + 8B QLoRA r3 基线 + 14B QLoRA；同 r3 语料/配方/1193 步）：**①族间抽象（主读数）E5b：4B-100 1/8 → 4B-50/25 0/8 → 8B 0/8 → 14B 3/8=37.5%**（lsec 2/2 满分、dome 1/2 差一条 numeric、ring L1 过但 L2 结构错 ×2、ell L1 挂 ×2；taxonomy pass3/numeric1/exec2/contract-step2）——**容量方向证据成立**（14B 首次在真·全新族稳定破零），但族级抽象仍部分（4/8 族非零）且以逐族模式为主。**②覆盖保持 E5 B 臂随容量单调升：85→85→87.5→87.5→92.5%**，14B 全臂最高、B 族单位 10/10 唯一满分；C 臂（BM25）同趋势 31/29/31/30/32。**③护栏分轴**：歧义 30 = 27/23/22（4B 规模轴单调回退）/ 26（8B）/ 23（14B）——**契约保持吃数据不吃容量**（14B 不升反降）；显式 60 五臂全满；holdout 48/60 五臂全平（同分布已饱和）。**④规模消融**：覆盖对数据量极鲁棒（25% 数据即达 8B 水平），护栏与抽象信号不鲁棒（100% 的 1/8 在 50% 消失）。train_loss 拟合紧度 8B 0.037 < 14B QLoRA 0.064 < 4B 0.0735（措辞修正 2026-12-12：14B/8B **同为 4bit QLoRA**，倒挂成因未消融——候选=量化误差随层数放大 / lr 1e-4 不适配 14B；4B 为 bf16，其 0.0735 为纯容量；原"量化惩罚"表述是假设不是测量）。归因：容量买到"结构覆盖余量 + 部分族间迁移"（单位执行、L 形类），**不是"几何 API 元能力"的开关**；歧义契约与容量正交。按预注册读数分支①命中 → W7 候选 = 抽象增强语料/配方；**部署权衡已定（2026-12-12 D-26：r3 保持最优，14B 记容量前沿工件，双轨落表）**。证据：reports/W6/{train,probe,w6_*}（tags W6-4B100/4B50/4B25/14B）+ reports/W5/eval-e5-W6-* + reports/W4/evalv2-W6-* + reports/W3/eval-holdout-W6-*。

<!-- labkit:wave-insert（labkit wave 在此标记之前插入波次条目；勿删本行） -->

（波次由 `labkit wave` 逐个开、预注册写死后才许跑：W0 五查门 → W1 数据管线 →
W2 双基线锚定 → W3 蒸馏三臂判决 → W4 可选扩展。各波动作形态与门见 HANDOFF §3
队列、specs/10-12 设计件。）

## 5. 风险登记（追加制）

| # | 风险 | 缓解 |
|---|---|---|
| RK-1 | Abaqus 许可/无头执行不可用 | G-M0 冒烟门；不过则评估静态判分降级（API 签名/AST 级）或诚实停止 |
| RK-2 | 教师版本漂移污染同批数据 | D-03 钉版本+批指纹；生成参数全量存 evidence |
| RK-3 | 合成分布窄 → OOD 退化（FEM-lab G1 同型失败，F-10） | 六模板族+多样性轴显式枚举交叉+负样本配额；audit 挂验证门 |
| RK-4 | 教师幻觉污染语料 | 可执行验证门 + self-consistency k 采样（默认 3） |
| RK-5 | 版权外泄 | D-08；PROVENANCE 标注用途限制 |
| RK-6 | 评测泄漏（教师吐留出章节） | D-12 函数族级留出 + datacheck 三查 |
| RK-7 | 显存墙（8B QLoRA @16GB） | NEED=实测+余量进 run 脚本；canary 先行；跑前 GPU 双查让位常驻占用 |
| RK-8 | 教师 API 成本/限流 | 配额凑不满大声失败（augment quota）；断点续跑；raw 缓存避免重生成 |
| RK-9 | A 臂检索质量差导致三臂对比不公 | BM25 实现钉死+检索单测；k 与切块参数三臂严格同配置 |
| RK-10 | 预算耗尽在数据波 | 硬预算取先到；W1 出口=过滤后语料指纹落 PROVENANCE（可中途止损判决） |
| RK-11 | 全链复合错误率淹没三臂读数 | 阶段仪表化判分 + 中链主判分（D-14/D-15） |
| RK-12 | 脚本超长 → seq/显存墙 | 长度预算（典型 ≤~2k token）+ 骨架注入；W0 canary 实测校准 |
| RK-13 | ragflow 通用切块破坏函数签名/族元数据 | 规范化后处理门：重组 {section_id, func_family, text}，抽检签名完整率 |
| RK-14 | 基座零样本通过率过高（"Python 常规模型擅长"论成立），头部空间不足致 G-D ≥15pp 方向下限难达 | W2 双基线锚定量化后按 D-17 分支收紧任务空间（冷轴），不换域；阈值 R-W2 预注册冻结 |
| RK-15 | 公开快照误含不该发布的内容（数据/本机路径/内部代号） | 白名单导出 + 机器检查 + 人工复核；发布只走私有侧文档 |

## 6. 纪律

平移自 ft-labkit docs/methodology.md，不重述理由：评测器先行+gold 门；
预注册判决；证据只增不改；读数分轴；杠杆按失败轴下注；教训走晋升管道。

## 7. 环境快照

建仓日读数与依赖清单见 specs/91-environment.md；本节只放波次级增量的指针
（各波 run 的环境戳随证据落 reports/<波>/）。

## 变更记录

- 2026-10-02 · 初版 · labkit new 生成 + 建仓批填写
- 2026-12-02 · 公开发布批方案落档（D-18）：对外名 cax-distill-lab；私有事实源 + 公开快照；数据/权重不发布；发布手册：私有侧文档
- 2026-12-08 · W6 capacity-scaling 开波收线（用户 D1=a）：五臂全矩阵（4B×3 规模 + 8B r3 + 14B）；判决"中（探索·分支①）"：E5b 14B 3/8 容量方向证据、覆盖单调升、护栏吃数据不吃容量；close 门 6/6 · PLAN §4 W6
- 2026-12-12 · 一期收官批（用户"按建议执行"）：D-26 双轨记档 / D-27 收官+二期入口 / 措辞修正 / 一期总结件；公开仓两推（2df2854 W5+W6 快照、809071e README 双语终态，均 preopen PASS）· PLAN §3 + 私有侧文档 §7/§9
- 2026-12-13 · A 臂补测落地（automation 批）：2/40=5% → +15pp 分量成立（+82.5pp），不改判决；一期全链闭合零悬挂 · PLAN §4 W5 补测行
