# CAx Distill Lab — CAx 脚本助手的黑盒指令蒸馏实验场

**面向 CAx（CAD/CAE/CAM）脚本助手的黑盒指令蒸馏。** 教师 LLM 在文档检索锚定下生成任务样本，可执行验证门过滤，小模型在通过过滤的样本上微调。**引擎 #1：Abaqus。**

[English](README.md)

> **这里的"蒸馏"指什么：** 黑盒**指令**蒸馏——教师出文本、验证门出 SFT 语料，没有 logit，没有 KL。不是 logit 意义上的知识蒸馏。

## 状态

一期，引擎 #1（Abaqus）：**已收官（W0–W6；末波 2026-12-08，收官决策 2026-12-12）**——数据管线、H1 基线、三臂蒸馏、契约鲁棒性、未见世界泛化、容量/数据规模对拍。本公开仓是方法、治理模板与评测设计的快照；数据集、模型 checkpoint 与专有文档均**不发布**。

| 引擎 | 状态 | 说明 |
|---|---|---|
| Abaqus（Python 脚本） | 一期已收官（W0–W6） | 首个引擎实例；无头执行是判分真值源 |
| 其他 CAx 引擎（COMSOL、Marc…） | 路线图 | 按引擎逐个扩展；方法是引擎无关的 |

## 实验设计

主场景：**参数化"一句话建模"**——一句话需求映射为可执行的 Abaqus Python 脚本，四约束见 PLAN D-14。

| 臂 | 模型 | 推理时检索 | 回答的问题 |
|---|---|---|---|
| A | 基座 | 是（BM25） | 基座本来就会多少？ |
| B | 蒸馏 | 否 | 蒸馏把什么放进了权重？ |
| C | 蒸馏 | 是（BM25） | 检索在蒸馏之上还能加什么？ |

主判据：**留出脚本任务的可执行通过率**——L1 无头执行 0 错 ∧ L2 结构断言 ∧ L3 数值等价。主判据不引入 LLM 裁判。B/C 同 checkpoint（D-13），三臂设计不翻倍训练预算。

"没有提升"是合法的预注册结果。学生上限 = 教师质量 × 过滤质量；黑盒蒸馏不能修复一个出错的教师。

## 目前结果

Benchmark：30 条 held-out 任务（20 cube + 10 几何族），严格 L1∧L2∧L3 first-shot，无 LLM 裁判。

| 臂 | 模型 | 可用率 |
|---|---|---|
| A | 通用 LLM + BM25（5 模型 × 4 检索条件中的最好） | 2/30（6.7%） |
| B | 蒸馏 8B（QLoRA） | 5/30（16.7%） |
| C | 蒸馏 8B + BM25 | 9/30（30.0%） |

随后做了一次契约鲁棒性迭代：把"顶面/底面"等歧义措辞与省略分析步名的提示加入训练（assistant 脚本已过验证，不重跑教师）。同一 benchmark 上 B/C 达到 30/30（100%），同分布 holdout 78%、显式契约 60/60。这是**本 benchmark 口径**的结果：其提示格式已被增强覆盖。

**一期终读数（W5，未见世界）。** 40 条未见族任务上，蒸馏可泛化的是*契约鲁棒性*——未见措辞族 10/10（含英文）——而*结构*不可：未见单位制、长 ODB 链与新几何族 zero-shot 32.5%，确定性按族增强（不重跑教师）后到 87.5%；训练设计空间之外的真·全新几何族保持 0/8。结论：**引擎的覆盖按族计价**。

**一期终读数（W6，容量与数据规模）。** 同语料/配方/步数的五臂对拍（4B bf16 LoRA ×{100%,50%,25%} 数据、8B QLoRA、14B QLoRA）：E5 覆盖随容量单调升（85% → 87.5% → 92.5%）；歧义护栏**吃数据不吃容量**（随数据缩减回退，不随模型变小回退）；真·全新族的首次稳定非零只在 14B 出现（3/8）；覆盖对数据量鲁棒——25% 语料即达 8B 水平。晋升 checkpoint：r3（8B QLoRA）；14B 臂记为容量前沿工件与二期载体。训练总成本：单张 16GB 卡上 10 个 adapter 约 28 GPU 时。

Caveat：L3 与参考 ODB 做 1e-6 相对比较，等价的替代建模可能被判错；全新族评测小（n=8）；全部臂为单 seed；8B/14B 均为 4bit QLoRA，14B 潜力未完全兑现。

## 仓库地图

- `CONSTITUTION.md` — 不可妥协约束；`PLAN.md` — 决策/风险/预注册；`HANDOFF.md` — 会话交接
- `SPEC-INDEX.md` — 路由表；`specs/` — 锚定事实与数据/训练/评测/环境设计
- `notes/` — 教训、playbook、地图；`research/` — 外部调研
- `tools/` — run 脚本与判分插件（W0 起生长）；`data/` — 只有来源声明（无数据）
- `.agents/skills/cax-distill-lab/` — 本仓的 agent 操作路由

详细规格以中文为准；英文 README 是入口。

## 快速开始

```bash
git clone https://github.com/lynxpurr/cax-distill-lab.git && cd cax-distill-lab
git clone https://github.com/lynxpurr/ft-labkit.git ../ft-labkit
export PYTHONPATH="$PWD/../ft-labkit:$PYTHONPATH"
cp labkit.toml.example labkit.toml   # 填入本机路径
python3 -m labkit doctor
```

需要 Linux、Python 3.11+，以及本机已授权的 Abaqus 安装（执行门用）。教师密钥走环境变量
`DASHSCOPE_API_KEY`，仓库不存任何密钥（PLAN D-09）。

## 边界

- **仅供研究。** 不是生产工程工具。生成的脚本必须由合格工程师复核后才能用于真实分析。
- **无关联声明。** Abaqus 是 Dassault Systèmes 的注册商标。本项目是独立研究项目，与 Dassault Systèmes 无隶属、背书或赞助关系。
- **不发布数据与权重。** 衍生语料、评测集、checkpoint 均不发布（CONSTITUTION §3，D-08）；公开的只有方法、治理与代码。
- **诚实边界。** 黑盒蒸馏没有 logit；教师是钉版本的 API；教师分布变化按新数据批处理。

## 相关公开项目

- [ft-labkit](https://github.com/lynxpurr/ft-labkit) — 实验脚手架：预注册、只增不改证据、门
- [med-diag-lab](https://github.com/lynxpurr/med-diag-lab) — 同一作者的公开微调实验场
- [vericax](https://github.com/lynxpurr/vericax) — 面向 CAx agent 的产物级验证基准
- [cae-gym](https://github.com/lynxpurr/cae-gym) — CAE deck 生成的 solver-in-the-loop RLVR 环境

## 许可证

Apache-2.0。见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。