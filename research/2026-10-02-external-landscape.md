# 外部实践扫描：LLM × Abaqus 脚本生成 / 蒸馏（pre-W0 调研）

> 建仓批同日外部调研（2026-10-02，网络检索锚定）。回答四问：社区/公司实践、
> 高校论文、公开数据集、开源仓库。所有链接当日可访问；结论性判断标 [judgment]。

## 0. 一句话结论

[judgment] "用 LLM 生成 Abaqus 脚本"已有实践（agent/RAG 驱动闭源大模型为主，
2025–2026 集中出现），但**"蒸馏/微调进开源小模型"在 Abaqus 域没有公开先例**；
最接近的方法学先例是 ALL-FEM（FEniCS 域，微调 3B–120B 生成 FE 代码）。
**公开的"指令→Abaqus 脚本"SFT 数据集不存在**——本项目的语料自产前提
（charter §2"基座头部空间"）被外部证据反向印证。

## 1. 学术论文（按相关度排序）

| 工作 | 机构 | 与本项目关系 |
|---|---|---|
| [ALL-FEM](https://arxiv.org/abs/2603.21011)（arXiv 2603.21011，CMAME 系） | Deotale 等 | **方法学同构**：微调 3B–120B 生成 FEniCS FE 代码；语料 1000+ 验证脚本（500+ 专家 + 多 LLM 合成×过滤管线）；agentic 框架下最佳 71.79% 代码级成功。结论"小模型+适度验证数据微调即可靠产 FEM 代码"直接支持本项目立项逻辑。域是 FEniCS 非 Abaqus；数据/代码未见公开链接 |
| [AbaqusAgent](https://arxiv.org/html/2606.00138v1)（UT Arlington + RPI） | Sarker, Pan 等 | **同域不同路**：六 agent + FAISS 混合检索，Claude Opus 4.6，**无微调**；50 例评测 86% 成功率（RAG 覆盖内 92.5% vs 外 60%）；RAG 库=104 个 benchmark manual 问题（合规存疑，见 §5）。[开源](https://github.com/LIRAM-LIN/AbaqusAgent) |
| [ModSolAgent](https://ieeexplore.ieee.org/document/11452232)（IEEE Access 2026-03） | 大连理工（李子骥/葛鸿伟，检索所得） | 同域 LLM agent 生成 Abaqus Python 脚本；其"distilled Abaqus knowledge base"蒸馏的是**知识库不是模型**（术语撞车，引用时注意区分）。未找到公开代码 |
| [ChronoBench/SimBench](https://github.com/uwsbel/ChronoBench)（UW-Madison，IEEE Access 2026，BSD-3） | SBEL | 仿真器脚本生成**基准**：102 任务/34 物理系统，3000+ 专家评分对话，规则化 J-LLM 判分器；框架明示可扩展 Abaqus/ANSYS。对 M0 判分设计是最近参照（其 LLM-judge 路线本项目已拒入主判据，D-05） |
| [AutoFEA](https://arxiv.org/html/2509.11447v1)（AAAI） | — | LLM+GNN 生成 FEA 输入卡；copilot 形态非微调 |
| [FeaGPT](https://sciety.org/articles/activity/10.21203/rs.3.rs-8562963/v1)（Research Square 预印本） | — | 对话式几何-网格-仿真端到端，预印本未同行评审 |
| [多 agent 端到端 FEA](https://arxiv.org/html/2504.09754v1)、[LLM-Abaqus 决策平台](https://link.springer.com/article/10.1007/s12206-026-0633-y)、[LLM 网格生成](https://link.springer.com/article/10.1007/s12206-026-0334-6)、[LLM+FEA 优化](https://www.mdpi.com/2076-3417/15/18/10123) | 多家 | 周边：结构分析信息抽取、图文决策、网格、优化，均 prompt/agent 层 |
| [FRAME](https://openreview.net/forum?id=2TdYc5V4jU) | — | FEA **结果解读**（多模态）基准+微调数据，任务向不同 |

## 2. 公司/社区实践

- 厂商全部走闭源产品线，无微调细节披露：
  [Ansys AI / Engineering Copilot（AnsysGPT）](https://ansys.synopsys.com/products/ai)（Synopsys 旗下）、
  [Dassault SIMULIA R2026x Virtual Companions / Generative Experiences](https://blog.3ds.com/brands/simulia/engineering-workflows-evolve-simulia-virtual-companions-generative-experiences)（Abaqus 母公司，agentic 平台 + Aura 助手）、
  MathWorks Simulink Copilot。
- 社区：[CAE Assistant 的 Abaqus×LLM 实践文](https://caeassistant.com/blog/abaqus-ai-applications)（OpenAI API 直连生成脚本）、
  [r/fea 讨论](https://www.reddit.com/r/fea/comments/1wt912j/future_of_fea_in_ai_era)。
- GitHub 业余/研究仓（agent 层，见 §4 列表）。

## 3. 公开数据集 —— 诚实结论：无可直接用的指令→脚本 SFT 对

- HF 搜 "abaqus" 仅两个：
  [daoddee/abaqus_ai](https://huggingface.co/datasets/daoddee/abaqus_ai)（Abaqus 2025
  文档文本预分词成 chat 模板，**非脚本对**；且为无许可证转载专有文档——
  **勿用**，版权与质量双雷）、
  [zengchen00001/LiftGCN_FEA_abaqus_datasets](https://huggingface.co/datasets/zengchen00001/LiftGCN_FEA_abaqus_datasets)（GNN 结果数据）。
- 相邻（结果/几何向，非脚本生成）：
  [cmudrc/SFEM](https://huggingface.co/datasets/cmudrc/SFEM)（16k CAD+FEA 结果）、
  [bimwerxfea](https://huggingface.co/datasets/chrisvnz/bimwerxfea)、
  [HF finite-element-analysis 标签页](https://huggingface.co/datasets?other=finite-element-analysis)、
  [SIFBench](https://arxiv.org/html/2506.01173v2)（疲劳）、
  [figshare ~400MB .cae](https://figshare.com/s/e11b321633f0a6309b3c)。
  注：[microsoft/FEA-Bench](https://huggingface.co/datasets/microsoft/FEA-Bench) 是联邦工程基准，与有限元无关（同名巧合）。
- Kaggle 无 Abaqus 脚本语料（检索确认）。
- [judgment] 原材料三条路：① GitHub topic
  [abaqus-python-script](https://github.com/topics/abaqus-python-script)（用户脚本，
  许可证逐仓核查）；② Abaqus 官方文档/benchmark manual（私有许可 → 仅私有实验，
  charter §3 版权边界已覆盖，衍生品不外传）；③ 教师蒸馏自产（本项目主路）。

## 4. 开源仓库参考

同域（均为 agent/prompt 层，无微调）：
- [LIRAM-LIN/AbaqusAgent](https://github.com/LIRAM-LIN/AbaqusAgent)（论文配套，最完整）
- [Farhad-Davaripou/FEA_Assisted_Agent](https://github.com/Farhad-Davaripou/FEA_Assisted_Agent)（Abaqus+OpenAI，输入卡/执行/后处理）
- [Tomsabay/abaqus_agent](https://github.com/Tomsabay/abaqus_agent)（侧重求解设置核查）
- [YangCinto/abaqus-mcp-opencode](https://github.com/YangCinto/abaqus-mcp-opencode)（MCP 通道参数化研究，需 Win+Abaqus/CAE）
- [Cai-aa/CAE-Agent-Hub](https://github.com/Cai-aa/CAE-Agent-Hub)（几何/草图/装配子 agent 路由）
- [JinxinDev/Intelligent-Structural-Optimization](https://github.com/JinxinDev/Intelligent-Structural-Optimization)（LangChain+Abaqus+NSGA-II）

基础设施（对 M0 直接有用）：
- [bessagroup/rvesimulator](https://github.com/bessagroup/rvesimulator)（**无 GUI 跑任意 Python-Abaqus 脚本**——M0 无头执行冒烟的成熟先例）
- [uwsbel/ChronoBench](https://github.com/uwsbel/ChronoBench)（评测/判分框架设计参照）

微调工具链：本仓已用 ms-swift（skill: ms-swift-finetune），无需外部引入。

## 5. 对本项目的映射 [judgment]

1. **新颖性成立**：Abaqus 域微调小模型无人做；ALL-FEM 在邻域（FEniCS）验证
   "小模型+适度验证语料"可行 → 立项三支柱之"基座头部空间"有外部佐证。
2. **W2 对照锚**：AbaqusAgent 的 86%（Claude Opus 4.6 + RAG + agent 自纠 15 轮）
   可作大模型天花板定性参照；任务设置不同（输入卡 vs 脚本、50 例 vs 留出集），
   不可直接比数，报告引用须注明口径差异。
3. **版权红线外部印证**：daoddee 数据集证明了"文档直接入库散播"的雷；
   AbaqusAgent 的 benchmark manual RAG 库同样越线（学术披露不等于授权）。
   本项目 ragflow 语料仅限私有实验，衍生模型不发布——charter §3 已写死，W0 免重申。
4. **M0**：rvesimulator 证明社区有无头执行 Abaqus 的成熟做法；M0 go/no-go
   冒烟若遇阻力可参考其 runner 设计。
5. **评测设计差异声明**：ChronoBench 走 LLM-judge，本项目主判据=可执行验证门
   （D-05 已拒 LLM 裁判）——报告中作为"两种判分哲学"对照提及即可。
