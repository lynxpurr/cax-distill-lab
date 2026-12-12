# 10 — 数据管线设计（教师生成 → 验证过滤 → 切分）

> 黑盒指令蒸馏的数据面规格。事实源：本件；实现住本仓 tools/（域规则不入 labkit，
> D-07）；管线骨架用 labkit.augment ModeSpec（F-11）。所属波次开跑后本件设计层
> 冻结（校准块纪律）。

## 1. 语料源与切块

- 源 = Abaqus Scripting 文档（F-6 待锚）。**签名保持切块**：API 参考按
  "一个函数/对象一个 chunk"，签名 + 参数表 + 示例不分离；叙述章节按小节切。
- chunk 元数据 `{section_id, func_family, text}`——切分与留出都以 `func_family`
  为单位（D-12），**不许按 chunk 随机切**（防同族跨集泄漏）。
- **ragflow 定位 = 语料加工厂**（D-16）：DeepDoc 负责大 PDF → 结构化文本；
  其通用切块**不保证**签名完整——输出必须过本仓规范化后处理，重组为
  `{section_id, func_family, text}`（签名+参数表+示例不分离），抽检签名完整率
  作为加工出口门（RK-13）。

## 2. 模板族（六类；配额在 W1 预注册冻结）

| 族 | 形态 | 针对的失败轴 |
|---|---|---|
| how-to 建模流程 | 需求 → 完整脚本 | 基础能力 |
| 参数/API 查询 | "X 函数怎么传参" → 答案+最小例 | 事实命中 |
| 错误诊断 | 报错信息 → 修复 | 域鲁棒 |
| 歧义+追问 | 缺参需求 → 结构化追问 JSON | FEM-lab"不追问"轴（F-10） |
| 脚本补全 | 给定前缀 → 补全 | 代码补全形态 |
| ODB 后处理 | 结果查询 → 脚本 | 域宽度 |

- 每族配额 + 负样本配额（不可能任务 → 拒答/追问）显式写入 W1 spec json；
  凑不满大声失败（augment quota 纪律，零静默缩水）。
- 多样性轴显式枚举交叉（载荷类型/单位制/材料/几何族/歧义类型…），对抗 RK-3
  （FEM-lab 同型失败：分布窄不是数据量问题）。
- **参数化任务空间**（D-14 约束①）：任务从可枚举空间采样——几何族（梁/板/壳/
  含孔板/小型装配体）× 载荷类型 × 单位制 × 材料库 × 歧义类型，显式交叉。
- **规模与长度上限**（D-14 约束④）：mesh 封顶使评测 job 秒级完成；典型脚本
  ≤~2k token，import/样板骨架由模板注入，教师与学生只生成有效载荷段
  （与 specs/11 §2 seq 预算耦合）。

## 3. 教师生成协议

- prompt 结构 = 检索锚（top-k chunk）+ 任务规格（模板族 + 多样性轴采样）。
- 参数全记录：model id（钉死，D-03）、temperature、self-consistency k（默认 3，
  脚本类任务取可执行多数）、批时间戳、批指纹。
- **raw 输出全量落 evidence**（reports/<波>/teacher_raw/，只增不改）——过滤与
  统计永远可回溯；教师升级时旧批整体作废重生成，不混批。

## 4. 验证门（augment ModeSpec 的 audit 挂载点）

- 脚本类：无头执行 0 错 + 结构断言（预期对象存在）+ 资源上限（超时/内存）。
- QA 类：答案中的 API 事实须能对回锚定 chunk（锚定匹配，非裁判）；对不回 = 废。
- 追问类：追问 JSON 合法 + 所指缺失参数确属手册意义上的必需参数（锚定表查）。
- 通过率按族统计入 reports——通过率本身是教师质量与模板可执行性的读数，
  W1 判决的一部分。

## 5. 数据 schema（jsonl）

```
{id, template_family, func_family, manual_refs: [section_id…],
 teacher_meta: {model, version, params, raw_path},
 verification: {status, detail},
 messages: [{role, content}…]}
```

SFT 条目与教师 raw 的映射经 `teacher_meta.raw_path` 永远可回溯。

## 6. 切分与泄漏

- 留出集：手册章节/函数族级 15%±；含手写金标脚本任务（specs/12 §2）；同族不许
  跨集。
- 泄漏三查照用（labkit.datacheck）：同族跨集 / 跨集向量重复 / 合成×外部重叠
  （教师吐留出章节原文即拦）。
- 评测集永不入训练（data/PROVENANCE 边界声明）。

## 7. 规模与出口

- 目标：过滤后 5k–15k 条（族配额 W1 预注册写死）。
- W1 出口 = 语料落 data/ + SHA256SUMS + PROVENANCE 登记（RK-10 中途止损点）。

## 8. 实现状态（W1/W4，2026-12-04/05）

- W1 落地：5,175 条（train 4,415 = 4,300 脚本 + 115 QA；holdout 760；eval 30）；
  主批 qwen3.8-max 3,005 + DeepSeek 官方 `deepseek-flash` 重跑 874 + 补量 1,148；
  验收 L1∧L2∧L3（1e-6）；泄漏三查（prompt/id/参数键）0 重叠；eval 参数泄漏排除 63 条。
- 生成器：`reports/W1/scale/gen_scale.py`（六族 × 五提示族 × 参数网格；分片/重跑/补量）；
  骨架库 `reports/W1/scale/skeletons/`（6/6 过 L1/L2/L3）。
- W4 增强：8,708 条 = W1 4,415（移除 negative 7）+ 4,300 条**确定性歧义变体**
  （cube "顶面/底面"→assistant 用 y；几何 prompt 删 "分析步 Step-1"→assistant 仍建步）；
  变体复用已 L3 验证的 assistant，不重跑教师。
- 偏差记录：QA 1,240 条按唯一 prompt 去重后 115 条（20/10/10% 配额未按原样满足）；
  代理/配额故障的通道切换见 PLAN D-22 与 playbook §7。
