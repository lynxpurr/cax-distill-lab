# Playbook（操作级方法论）

> 从 lessons 蒸馏出的可执行规则：一条 = 触发条件 + 动作 + 出处指针。
> 项目级规则写这里；跨项目规则晋升到 ft-labkit（仓/docs/skill）。

## §1 开工序与判决纪律

- 规则：新 session 按 HANDOFF §1 五步启动检查走，跳步=停。
  出处：三仓惯例（med HANDOFF）。

## §2 训练工程

- 规则：max_length/步数/显存需求实测不估算；NEED=实测峰值+余量。
  出处：med 三次 OOM（ft-labkit docs/methodology.md §8）。

## §3 评测

- 规则：评测器与 gold 门先行；判分口径改动必须重过 gold 门+阴性对照。
  出处：FEM-lab 符号盲事故。
- 规则：等价验证用锚带判据（同数据同流程历史读数 ±容差落带），不设绝对
  阈值；带外先配方要素 diff；args.json 对锚逐项 diff 不等带外也做（diff
  即缺陷探测器）；单点等价后可按列/变体扩证。
  出处：ft-labkit 07/09 批（三次实践）。
- 规则：外部判分依赖（solver 快照/venv）在 data/PROVENANCE 钉 commit SHA
  ——pip file:// 无版本记录，blob 指纹比对可无侵入定位；重钉必重跑锚带。
  出处：ft-labkit 08 批 + 一次 G3 实操。

## §4 检查与 GPU 操作律（晋升项，跨项目携带）

- 规则：存在性/匹配检查防自匹配（pgrep 模式拼串、正则锚语义位，检查者自身
  不得命中判据）；进程名匹配用 `xxx[.]yyy` 方括号形态，`pkill -f` 禁用与
  自身命令行同串的模式。出处：ft-labkit 02 批 + labkit instance #1 01 批 + 更早的容量轴研究
  第三现（pkill 自杀事故）。
- 规则：重载训练起跑前卸载可卸第三方（`ollama ps`/`ollama stop <model>`），
  比等窗口可靠——轮换型第三方会中途上卡触顶。出处：医疗域实录 + 14B OOM。
- 规则：验收谓词锚定被验对象本身（进程表而非绝对 free；无活监听而非无 TCP
  残留）。出处：ft-labkit 04 批。

## §5 Abaqus 执行与 ODB 探针（W0 晋升）

- 建模+提交+ODB：`abaqus cae noGUI=<script>.py`；纯 Python 用 `abaqus python`
  （无 CAE kernel）。
- ODB 探针：`abaqus python probe.py` + `odbAccess.openOdb`（不烧 CAE token）；
  step/instance 名保持 Abaqus 大小写（如 `Step-1`/`CUBE-1`）；帧数/字段在
  `odb.close()` 前取；`fieldOutputs["U"]` 缺失按 L2 失败处理。
- 判分契约：job 名、实例名、步名写进系统提示（如 eval_job/CUBE-1/Step-1），
  L2 才能做精确对象集断言。

## §6 本仓落点速查

（随波次追加。）
