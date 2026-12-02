# 91 — 环境与依赖

> 事实源：本件；机器读数变更走追加。doctor（labkit 五查）在项目根跑，
> `export PYTHONPATH=$HOME/projects/ft-labkit:$PYTHONPATH`（源仓 venv 不许
> pip install labkit，dogfood 两次静默失败实录的防线）。

## 1. 机器

- 本地工作站 · RTX 5070 Ti 16GB（sm_120，cu128，F-1）· 建仓日空闲 ~11.4GB（存在常驻
  占用；8B 波次跑前 GPU 双查并让位）

## 2. 栈与借用（全部只读）

| 件 | 来源 | 形态 |
|---|---|---|
| labkit | ft-labkit（develop） | PYTHONPATH，禁止 pip install |
| swift 训练栈 | FT-lab `.venv-swift` | labkit.toml [engine] |
| ref jinja 半场 | FEM-lab `.venv-train` | labkit.toml [engine]（crosscheck 用） |
| 模型档 | FT-lab / FEM-lab / med-diag-lab models | labkit.toml [models]；8B 待锚（F-7） |
| Abaqus 执行 | 本机许可（F-5 W0 锚定） | 锚定后此处补命令与环境变量 |
| 教师 API | bailian（GLM-5.3，F-8 W0 锚定） | 环境变量（§3），不走 path |
| ragflow（本地） | 语料加工：DeepDoc 解析手册 PDF → 规范化 chunk | W0/W1 用后即走，非判分链依赖（D-16） |

## 3. 环境变量契约（D-09）

- `DASHSCOPE_API_KEY`：教师密钥（不落任何 tracked 文件）
- `ADL_TEACHER_MODEL`：钉死的教师 model id（W0 锚定后冻结；改动 = 新数据批，
  D-03）
- `LABKIT_*`：labkit 配置覆盖（ft-labkit 惯例）

## 4. 数据指纹

- 公开快照不含数据文件；私有侧指纹账本不随快照发布。
- 教师 raw 输出只进 reports/（证据层，只增不改），不进 data/；验证过滤后的
  SFT 语料落 data/ 带指纹 + PROVENANCE 登记。
- 手册原文（专有版权）是否入 git：W0 定盘（倾向原文留安装目录/本地 untracked，
  只登指纹——PROVENANCE 备案）。

## 5. 远端与备份

- GitHub 公开仓 lynxpurr/cax-distill-lab（方法/治理/代码快照；
  数据集与权重不发布）。
- 任何已推送分支禁止 force push / rebase 改历史（家族纪律，reports/ 历史同属
  证据）。main = 稳定快照（建仓基线），develop = 集成线，波次 work 在
  feature/* 分支。
