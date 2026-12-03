# Lessons（过程教训账本）

> 追加批制：`## YYYY-MM-DD · XX批（主题）`；按"形状"归档不按波次。
> 晋升管道见 ft-labkit docs/lessons-distillation.md：
> 同型第二次出现必晋升一级（L2 playbook → L3 skill → L4 护栏代码）。
> 每批末尾必带"晋升记录"行（无晋升写"晋升记录：无（首现，留观）"）。

## 2026-10-02 · 01批（建仓）

- 建仓即采用"出生即拆分"specs 形态（FEM-lab 谱系 × labkit 契约合流：charter 留
  CONSTITUTION、决策/风险留 PLAN §3/§5 追加制表格、specs/ 只放台账与设计件，
  单一事实源不双写）——区别于 dogfood/femgen 的"PLAN 膨胀后再拆"。动因：
  知识密集型蒸馏项目的数据/训练/评测三设计件必须建仓批定盘。若实例 #4 再用
  此形态，应晋升为 template 默认（改写 ft-labkit template/specs/README.md 的
  触发条件表述）。
- 建仓即跑 labkit doctor，全绿才开工。
晋升记录：无（首现，留观）

## 2026-12-02 · W0批（Abaqus 锚定与 G0）

- **ODB 探针三件**：① `abaqus cae noGUI=<script>.py` 是建模+提交+ODB 的正确
  形态（`abaqus python` 只有纯 Python，无 CAE kernel）；② 探针用
  `abaqus python` 读 ODB（不烧 CAE token）；③ ODB 的 step 对象在
  `odb.close()` 后失效——帧数/字段必须在 close 前取；step/instance 名保持
  Abaqus 大小写（`Step-1`/`CUBE-1`）。出处：reports/W0/abaqus-smoke/ 三次
  失败与修正。
- **教师 GLM-5.3 强制 thinking**：token-plan 池的 `glm-5.3` 拒绝
  `enable_thinking=false`（HTTP 400 "restricted to True"）；content 在
  `message.content`、推理在 `message.reasoning_content`。生成预算须覆盖
  reasoning——2048 token 下 2/10 冒烟截断。W1 生成协议须显式设 max_tokens
  并只取 content。出处：reports/W0/teacher-smoke/。
- **2024 文档结构**：3DEXPERIENCE 世代无独立 "Scripting User's Guide" 目录；
  等价内容 = `SIMACAECAERefMap`（CAE User's Guide，含 scripting 章节）+
  `SIMACAECMDRefMap`（Scripting Reference Guide）+ `SIMACAEEXARefMap`
  （Example Problems Guide）；HTML 文档用目录 manifest 指纹（2900 files /
  41.7MB / af1a8cc8…）。出处：reports/W0/manual-anchor/。
- **G0 判分链**：20 金标 100% 满分、4 型 mutant ×20 全判错；脚本契约
  （job = eval_job、实例 CUBE-1、步 Step-1）是 L2 可判的前提。出处：
  reports/W0/g0/（gold-20.jsonl + g0.log）。
晋升记录：ODB 探针规则 → notes/playbook.md §5（首现即晋升：域执行契约是
W1 判分链的地基，不等第二现）。
