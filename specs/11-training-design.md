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
