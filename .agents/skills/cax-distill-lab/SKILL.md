# cax-distill-lab — 操作路由（仓内 skill）

> 只路由不双写：本件告诉 agent 在这个仓里标准动作走哪；细节事实源见指针。

## §1 开工序
HANDOFF.md **§0 一页纸**（主读数/下一步/红线）→ §1 五步启动检查 → doctor 全绿
（PYTHONPATH 指 ft-labkit）→ 读当前波次预注册（PLAN §4）。新 session 先看 §0。

## §2 资产坐标
- 判分：`tools/eval_plugin.py`（W0）· `tools/eval_runner.py` + `eval_probe.py`（L1/L2/L3）
- 分维 v2：`reports/W4/eval_v2.py`（taxonomy/CI/l3_tol）· `reports/W3/eval_b.py`、
  `reports/W3/eval_holdout.py` · 同源护栏 `reports/W3/check_eval_prompts.py`
- 生成：`reports/W1/scale/gen_scale.py`（六族 × 五提示族；分片/重跑/补量）·
  `run_scale.sh` / `run_retry.sh` / `run_topup.sh` · 骨架库 `reports/W1/scale/skeletons/`
- 训练/推理：`reports/W3/check_template.py` · `reports/W4/run_eval_w4.sh` ·
  `output/w3-b-qlora`、`output/w4-qlora`
- 数据：`data/{sft-train,sft-holdout,eval-heldout,sft-w4-train}.jsonl` + `SHA256SUMS` + PROVENANCE
- 证据：`reports/<波>/`；设计件 `specs/{01,10,11,12,91}`；账本 `notes/{lessons,playbook,map}`
- 公开：`$HOME/projects/cax-distill-lab`（快照 `a74abca`）+ `私有侧目录`

## §3 教师生成标准动作（本仓域动作，纪律 specs/10 §3）
model id 未钉死（specs/01 F-8）不许批量生成 → 生成参数与批指纹落 evidence →
raw 全量进 `reports/<波>/teacher_raw/` 或 `scale/<批次>/raw/`（只增不改）→
L1∧L2∧L3 过滤后语料才进 `data/` 并登 PROVENANCE。密钥只走环境变量。
- 通道：主 qwen3.8-max（非 thinking + D-14 骨架注入 + ≤1 repair）；API/ambiguity glm-5.3；
  配额/代理故障切 DeepSeek 官方 `deepseek-flash`（`thinking:{"type":"disabled"}`、
  `requests.Session().trust_env=False`）；见 D-22 与 playbook §7。
- 契约鲁棒增强（W4）：可对已 L3 验证样本做**确定性措辞变体**（cube "顶面/底面"→assistant
  用 y；几何 prompt 删 "分析步 Step-1"→assistant 仍建步），不重跑教师。

## §4 训练标准动作
Qwen3-8B QLoRA：r16/α32、4bit bnb、max_length 1792（token p99 1163 / max 1771）、
bs1×accum16、gradient_checkpointing；1–3 epochs / lr 1e-4–2e-4；
`save_steps` + `save_total_limit ≥4`（轨迹评测需要）。
模板 = `--template qwen3 --enable_thinking false`；训练前跑 `check_template.py`
（官方 jinja vs swift 文本+掩码边界全等）。8B bf16 装不进 16GB；推理用
`swift infer` 4bit + `--adapters`，输出先剥空 `<think>` 前缀再判分。
教训：~8.7k 语料 1 epoch 在 step 140 即平台；W3 的 3 epochs/loss 0.097 更过拟合。

## §5 评测标准动作
同一 30 任务主判据（L1∧L2∧L3 first-shot、无 repair、无 LLM judge）；评测提示必须与
bench 任务对象逐字一致（D-23；`check_eval_prompts.py` 0 mismatch 才放行）；分维 v2
报 L1/L2/L3 + taxonomy + l3_tol + Wilson CI；显式 60 已饱和，歧义 30 / 新族才是判别集。
证据只增不改；口径修订走 rejudge/新文件。

## §6 波次闭环
`labkit wave`（预注册写死才许跑）→ 实验 → `labkit close`（证据/判决落表/lessons 批次/
晋升记录/git 提交）。

## §7 红线
AGENTS.md 红线 + ft-labkit AGENTS.md §3 + 本仓特有：教师未钉版本即批量生成、
衍生语料/评测集/ckpt 外传（D-08）、公开仓未经确认推送——违者停。
外部发帖只草拟不代发（用户级 policy）。

## §8 维护约定
判分/数据/超参改动与本文件同 commit；swift 升级先重对拍；
公开快照同步按 `私有侧文档 §5`（保留公开历史；scan/preopen 全过后、
用户确认再 push；映射记 §7）。

