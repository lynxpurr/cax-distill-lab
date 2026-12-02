# AGENTS.md — cax-distill-lab 的 agent 操作协议

> 开工先读本件 → HANDOFF.md §1 启动检查 → 当前波次的 PLAN 预注册条目。
> 工具纪律（五件套门/gold 门/证据只增不改）见 ft-labkit 仓 AGENTS.md，不重述。

## 生命周期

```
doctor 全绿 → labkit wave <id> <名> → 填预注册（判决写死才许跑）
  → 实验与评测（run 脚本 + evalkit，gold 门先行）
  → labkit close <id>（收尾门：证据/判决落表/lessons 批次/晋升记录/git 提交）
```

## 红线（违者停，升给用户）

- gold 门未过就跑模型评测列
- 实验跑完后修改该波预注册判决原文
- 修改 reports/ 下已落盘证据
- 评测集数据流入训练集（增强只许源自 train）
- 教师 model id 未钉死（specs/01 F-8）就批量生成；教师 raw 输出未落 evidence
- 衍生语料/评测集/checkpoint 对外发布或传输（Dassault 版权，CONSTITUTION §3）
- 公开树混入语料/checkpoint/手册源件/本机绝对路径/内部代号（发布动作只走发布检查器）

## 本项目特有约定

- **判分插件**：tools/eval_plugin.py（W0 建，结构照 labkit/toy_plugin.py）；
  判分链三级 = L1 可执行 → L2 结构断言 → L3 数值等价（specs/12 §1）
- **评测集**：留出函数族脚本任务 + 手写金标 ≥20（specs/12 §5）；永不入训练
- **模型档位**：0.6B/1.7B canary → 8B 主（QLoRA）→ 14B W4 可选（specs/11 §1）
- **GPU 需求线**：doctor 兜底 8000 MiB；分波 NEED 实测进 run 脚本（8B QLoRA
  预计 ~13–14GB，跑前 GPU 双查并让常驻占用让位）
- **教师通道**：GLM-5.3 via bailian（F-8 W0 锚定后钉死）；密钥走
  DASHSCOPE_API_KEY / ADL_TEACHER_MODEL 环境变量（specs/91 §3）
- **外部只读借用**：ft-labkit（PYTHONPATH）· FT-lab `.venv-swift`+模型 ·
  FEM-lab .venv-train（crosscheck ref 半场）· Abaqus 本机许可
