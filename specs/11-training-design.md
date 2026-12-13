# 11 — 训练设计（canary → 8B QLoRA 主线）

> 事实源：本件 + specs/w*.json（每 run 一 spec，入库）+ output/*/args.json（训练
> 快照）。改超参 = 新 run 新目录，不改历史。

## 1. 档位阶梯（D-06）

| 阶 | 模型 | 角色 | 通过条件 |
|---|---|---|---|
| canary | Qwen3-0.6B / 1.7B | 管线 shakeout：数据加载/模板渲染/判分链全通，小步数 | evalkit 列可出 + 判分链无异常 |
| 主 | Qwen3-8B QLoRA | B/C 臂唯一一次训练（D-13） | W3 三臂判决 |
| W4 | Qwen3-14B QLoRA | 容量扩展（可选，W3 中 ∧ 预算余） | W4 预注册 |

## 2. 训练配置起点（W3 波次 spec 冻结）

- QLoRA，配方起点平移 fl 谱系同族 run（锚 femgen/med 的 args.json 后定；8B 档
  lr 起点比 1.7B 档降一档）。max_length 按数据实测长度分布定（脚本类长尾，
  W1 出口有分布读数）。
- **enable_thinking=False 硬性**（FEM-lab 关键判断 2 平移 + 更早容量轴研究的 nothinking 教训）：
  训练数据格式与推理配置一致；首次训练前模板对拍（crosscheck 双半场）先行。
- seed 固定入 spec；bs/accum/NEED 由实测定（不估算，playbook §2）。
- **脚本长度预算与场景耦合**（D-14 约束④）：任务族设计保证典型脚本 ≤~2k
  token（样板骨架模板注入，只训有效载荷段）；max_length 取实测分布 P99+
  余量，不乐观截断（RK-12）。

## 3. 工程门（照用 labkit）

- run 脚本由 runscript 生成（五件套门，spec 入库）；幂等 = 末步 ckpt 存在才算
  完成；末步硬门动态计算核对；GPU 预检 NEED = 实测峰值 + 余量。
- 8B QLoRA 预计 NEED ~13–14GB（W0 canary 实测校准此数）——16GB 卡需独占，
  跑前 GPU 双查并让常驻占用让位（specs/91 §1）。

## 4. 数据格式

- swift jsonl（messages）；教师原始输出与 SFT 条目经 `teacher_meta.raw_path`
  可回溯（specs/10 §5）。
- nothinking 模板对齐：crosscheck 官方 jinja vs swift 实效 encode 双半场通过
  才开训。

## 5. 实现状态（W3/W4，2026-12-04/05）

- W3：Qwen3-8B QLoRA（r16/α32，4bit bnb，max_length 1792，bs1×accum16，3 epochs，
  lr 2e-4，828 步，2h36m，loss 0.097，峰值 8.87 GiB）；checkpoint-828。
- W4：同栈 1 epoch / lr 1e-4 / 545 步 / 1h43m / loss 0.116 / 峰值 9.52 GiB；
  save_steps 140 + save_total_limit 4（轨迹 140/280/420/545）。
- 模板对拍：Qwen3 原始版非思考 = `--template qwen3 --enable_thinking false`；官方 jinja
  vs swift encode 文本+掩码边界全等（`reports/W3/check_template.py`）。
- 推理：swift infer 4bit + `--adapters`（8B bf16 装不进 16GB）；输出需剥空 `<think>` 前缀。
- 教训：1 epoch 在 ~8.7k 语料上 step 140 即到平台；`save_total_limit=2` 会删掉轨迹所需的
  中间 checkpoint（W3 只剩 800/828，W4 改为 4 个）。

## 6. 实现状态（W5 增强迭代 + W6 容量对拍，2026-12-06/08）

- W5 四轮（8B QLoRA 同栈）：r1 764 步（12,221 条）/ r2 984 步（15,734 条含歧义孪生）/
  **r3 1,193 步（19,085 条含非 cube 删步 ×2；loss 0.037、3h48m）= D-25 选定最优** /
  r4 1,293 步（20,675 条；倒退 22/30 止损）。教训：单 epoch 重加权 >2 轮不收敛即容量瓶颈。
- W6 五臂（同 r3 语料/配方/1193 步，只变容量与数据规模）：
  - 4B bf16 LoRA（Qwen3-4B-Instruct-2507）：模板门 `qwen3_nothinking`（官方 2507 jinja
    全等，`reports/W6/check_template_4b.py` TEMPLATE_OK）；100% 1,193 步 2h16m 峰值
    11.03GB loss 0.0735；50%/25% = 597/299 步（1h06m/33m，loss 0.0915/0.1214）。
  - 14B QLoRA（4bit bnb，模板 qwen3 同 8B）：显存探针先行（3 步峰值 13,481 MiB/
    15,826，无 offload）→ 全量 1,193 步 6h26m loss 0.064。
  - 拟合紧度 8B 0.037 < 14B 0.064 < 4B 0.0735：14B/8B 同为 4bit 的倒挂**未消融**
  （候选：量化误差随层数放大 / lr 1e-4 不适配 14B；D-26 措辞修正记档）；4B 为 bf16 纯容量。
- 二期入口（D-27）：E5b 扩尺 → 14B 载体抽象语料 → 硬件允许时 14B bf16 复核。
