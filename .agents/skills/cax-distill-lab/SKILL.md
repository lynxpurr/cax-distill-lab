# cax-distill-lab — 操作路由（仓内 skill）

> 只路由不双写：本件告诉 agent 在这个仓里标准动作走哪；细节事实源见指针。

## §1 开工序
HANDOFF.md §1 五步启动检查 → doctor 全绿（PYTHONPATH 指 ft-labkit）→ 读当前波次预注册。

## §2 资产坐标
判分插件 tools/eval_plugin.py（W0 建）· run 规格 tools/spec-*.json 与 specs/w*.json ·
证据 reports/<波>/（教师 raw 落 <波>/teacher_raw/）· 账本 notes/{lessons,playbook,map}.md ·
数据指纹 data/{PROVENANCE.md,SHA256SUMS} ·
设计件 specs/{01-anchored-facts,10-data-design,11-training-design,12-eval-design,91-environment}.md。

## §3 教师生成标准动作（本仓域动作，纪律 specs/10 §3）
model id 未钉死（specs/01 F-8）不许批量生成 → 生成参数与批指纹落 evidence →
raw 输出全量进 reports/<波>/teacher_raw/（只增不改）→ 可执行验证门过滤后语料
才进 data/ 并登 PROVENANCE。密钥只走环境变量（specs/91 §3）；prompt 模板族住
本仓 tools/（D-07 域规则不入 labkit）。

## §4 训练标准动作
runscript 生成（五件套门）→ GPU 预检拒跑不静默 OOM → 跑完 args.json 核对 +
末步 ckpt 核对。canary（0.6B/1.7B）先行 shakeout，绿了才上 8B（specs/11 §1）。
enable_thinking=False 硬性；swift 命令细节与坑 → skill: ms-swift-finetune。

## §5 评测标准动作
gold 子命令门先行（不过禁跑模型）→ prep → infer → score → table；三臂同检索
配置同 prompt 同采样参数（specs/12 §4）。证据只增不改；口径修订走 rejudge。

## §6 波次闭环
wave（预注册写死才许跑）→ 实验 → close（证据/判决落表/lessons 批次/晋升记录/git 提交）。

## §7 红线
AGENTS.md 红线节 + ft-labkit AGENTS.md §3 + 本仓特有：教师未钉版本即批量生成、
衍生语料/ckpt 外传（Dassault 版权）——违者停。

## §8 维护约定
判分/数据/超参改动与本文件同 commit；swift 升级先重对拍（crosscheck）。

