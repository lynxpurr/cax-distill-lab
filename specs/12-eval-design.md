# 12 — 评测设计（执行判分 + 三臂协议）

> 事实源：本件；判分实现 = tools/eval_plugin.py（W0 建，EvalPlugin 结构照
> labkit/toy_plugin.py）。判分口径改动必须重过 G0 门（gold+mutant）并记 PLAN。

## 1. 判分链（脚本任务，主判据，三级分轴）

1. **L1 可执行**：生成脚本无头执行（F-5 锚定命令）0 错，资源上限内完成
2. **L2 结构断言**：任务规格声明的预期对象（model/part/step/fieldOutput…）存在
3. **L3 数值等价**：关键结果 vs 金标容差比对（口径仿 FEM-lab"求解等价"：金标
   脚本与生成脚本各跑一遍，比对象集与数值，不比文本）

主指标 = L1∧L2∧L3 合成通过率；三级分轴读数用于定位失败轴（与 notes/map.md
坐标系对齐）。

### 1.1 管线阶段仪表化（D-14 约束② / D-15）

- **中链主判分任务**（W1-W3）：几何→材料→装配→边界→网格→提交→ODB 提取，
  单分析步。判分器逐段断言——part 存在 ∧ section 指派 ∧ 网格统计落带 ∧
  job 完成 ∧ 场输出在 ∧ 提取数值对金标容差——**段级通过率 = 失败轴**，
  端到端复合错误率不再淹没三臂读数（RK-11）。
- **端到端全链**：W3 附加读数列 + W4 集成演示（同阶段仪表兜底归因）。
- **报告边界**：叙述性报告不进主判据（D-05/D-14）；近期确定性模板填数
  （数字由脚本提取），W4 可选"数字锚定报告臂"（报告数值须与 ODB 提取值
  一致，事实匹配口径）。

## 2. gold 门与 mutant 门（G0，红线级）

- **gold**：手写金标脚本任务集（≥20 条，覆盖六模板族 × 主要函数族）过判分器
  必须 100% 满分；金标集入库只增不改（reports 证据 + data 指纹）。
- **mutant 四型**（必须判错，否则判分器废）：
  ① 幅值篡改（载荷/材料参数改幅值）
  ② 符号篡改（方向/符号翻转）
  ③ 错集（增删对象）
  ④ 缺对象（删除必需 step/output）

## 3. QA 辅助读数（不判刑）

- 手册锚定事实匹配：答案断言对回留出 chunk 的事实（抽取式对照，非 LLM 裁判，
  D-05）；命中率分轴报告，只作读数不作判决。

## 4. 三臂协议（W3 判决实验）

| 臂 | 模型 | 推理配置 |
|---|---|---|
| A | 基座 Qwen3-8B | +BM25 检索 top-k（锚 chunk 进 prompt） |
| B | 蒸馏 ckpt（与 C 同一 ckpt） | 无检索 |
| C | 蒸馏 ckpt（与 B 同一 ckpt） | +同款 BM25 同参数 |

- 检索器实现与 k / 切块参数钉死，三臂严格同配置（RK-9）；同一评测集、同一
  prompt 模板、同采样参数。
- **R-W3 预注册**（跑前冻结）：主判据量化阈值（W2 双基线锚定后写死）+ 双向
  枚举——过 → W4 扩展；不过 → 数据侧归因分支（分布/过滤阈值/教师质量）或
  诚实停止。判决"不中"是合法资产（CONSTITUTION §3）。
- 在线抽验：console_live G-L2-1（deploy adapter 臂与 evalkit swift infer 同
  ckpt 同 prompt 逐字一致 ∧ 双臂真异）。

## 5. 评测集构成

- 脚本任务（主判据）：留出函数族生成 + 手写金标（specs/10 §6 切分纪律；
  数据永不入训练）。
- 通用能力回归：30–50 条通用问答前后测（掉幅 <10pp，辅助读数）。

## 6. 实现状态（W2–W4；D-23/D-24）

- 主判据（W2/W3/W4 同一 30 任务）：L1∧L2∧L3 first-shot，无 repair，无 LLM judge；
  L3 = u_min/u_max 与参考 ODB 1e-6 相对；A 6.7%、W3 C 30%、W4 B/C 100%（caveat 见 PLAN W4）。
- D-23：评测提示必须与 bench 任务对象逐字一致（`item.get("system", SYSTEM)` +
  `item["prompt"]`）；L4 护栏 `reports/W3/check_eval_prompts.py`（0 mismatch 才放行）。
- D-24 评测 v2：双契约（显式 60 / 歧义 30）+ L1/L2/L3/l3_tol/rel_err/taxonomy/Wilson CI；
  显式集饱和（60/60）、歧义集为判别集；taxonomy step/axis 暴露契约型失败。
- 已知缺口：`geometry-10` 源 system 无 "分析步 Step-1"（L2 却要求）；W5 新评测集须补齐；
  W0/H1 历史读数保留不改。
- 证据：`reports/W2/bench*`、`reports/W3/eval-*`、`reports/W4/evalv2-*` + `eval-v2-report.md`。

## 7. 实现状态（W5；E5/E5b + eval_e5）

- **E5 未见族评测集**（2026-12-05，40 条四族 ×10）：A 未见措辞 / B 单位制（m·Pa、µm·kPa、
  GPa、cm → mm–N–MPa）/ C 长链 ODB（RF 合力、Mises、极值节点、双步、复合——extract
  标记断言）/ D 新几何（CPS4R、CPE4R、T3D2+集中力、圆柱、楔形）；参数全取训练网格外值；
  system 契约一律含"分析步 Step-1"（§6 的 geometry-10 缺口自此补齐，历史读数不改）。
  门：泄漏三查 0 + 自检门（金标 40/40 + mutant 88/88）。轴对称因本机 API 判死改平面应变。
- **E5b 真·全新族**（2026-12-07，8 条）：L 形剖面 / 样条穹顶 / 椭圆截面柱（z 轴 U3）/
  2D 圆环内压——不在 W1 六族、w5enh 五族与 E5；门同上（泄漏 0 + 8/8 + mutant 16/16）。
  用途：覆盖增强后的「第 6 族外推」读数。
- **eval_e5 驱动器**（reports/W5/eval_e5.py，D-24 同源扩展）：C 族 extract 数值断言
  （print 标记自 stdout.log + abaqus.rpy 解析，容差 1e-3）；taxonomy 增 unit-slip
  （u 比值 ≈1e±3/±6 判单位滑档）/ extract-missing / extract-numeric / geometry-exec；
  金标自检 + mutant 模式（G0 纪律的 E5 对应物）；结果行按 user 内容前缀配对
  （防上游乱序，实测 swift 保序但配不上即硬失败）。
- **判分管线加固（2026-12-06/07 实证事故）**：eval_runner 进程组终止（Abaqus 求解内核孤儿
  37.6G 触发系统 OOM）；infer 前 rm -f（swift --result_path 追加写）；eval_holdout
  ids[i] 越界防护。判分口径本身未变（数值比对、无 LLM judge）。
- **W5 读数分层**：原判（W4 zero-shot）不中（32.5%、D 0/10）→ 增强 r1–r4（r3 最优：
  E5 87.5%、歧义 86.7% 轻微回退）→ E5b 外推读数。同一判分器/期望值贯穿。
- 证据：`reports/W5/`（e5.jsonl、e5b.jsonl、eval-e5-*、w5enh-*、round1/ 快照）。

## 8. 实现状态（W6 三考卷 + A 臂补测，2026-12-08/13）

- **W6 三考卷口径**（R-W6 探索性）：E5 40 条覆盖保持（B 臂主读、C 臂同报）+ E5b 8 条
  族间抽象（对照 0/8 基线）+ 歧义 30 护栏；同批附带显式 60 / holdout 60。评测链
  `reports/W6/run_w6_eval_{4b,14b}.sh`（三考卷 + 附带一条链；rm -f 前置、泄漏复跑
  backup/restore 保 W5 原件）。
- **4B nothinking 输出形态**：无 think 前缀，判分器 strip 正则幂等无害；14B 维持
  qwen3 + enable_thinking false + 4bit 推理。
- **A 臂补测**（2026-12-13，`reports/W5/run_e5_arm_a.py`）：W2 口径逐字（bl --prime、
  t=0.2、max 4096、BM25 top-4 拼接于 prompt 后）；输出行按 user 前缀对齐复用 eval_e5
  判分。读数 2/40=5%（exec 28 / geometry-exec 10）→ +15pp 分量成立（r3 +82.5pp）。
- **W6 读数**（详见 PLAN §4 W6 判决行）：E5 覆盖 85→85→87.5→87.5→92.5% 随容量单调；
  E5b 0→1→0→0→3/8；歧义 27/23/22/26/23（吃数据不吃容量）；显式五臂全满、holdout 全平。
