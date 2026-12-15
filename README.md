# 医疗智能体论文精选

**简体中文** · [English](README.en.md)

**20 篇论文 · 6 个方向 · 2024–2026**　首版整理于 2026-12-15。

从问诊、病历操作到影像工具，关注智能体如何获取信息、执行动作，以及如何发现失败。

[CSV 题录](papers.csv) · [BibTeX 引用](papers.bib) · [选读指南](#guide) · [筛选与更新](#scope)

<a name="topics"></a>

## 方向索引

| 方向 | 篇数 | 论文编号 |
| --- | --- | --- |
| [问诊与序贯决策](#s1) | 5 | 01–05 |
| [电子病历与工具执行](#s2) | 4 | 06–09 |
| [多智能体协作与对照](#s3) | 4 | 10–13 |
| [医院仿真与交互训练](#s4) | 3 | 14–16 |
| [影像与专科工具](#s5) | 2 | 17–18 |
| [临床评测方法与边界](#s6) | 2 | 19–20 |

<a name="guide"></a>

## 从哪篇开始

[English](README.en.md#guide) · [返回目录](#topics)

| 研究问题 | 建议对读 | 阅读时记录 |
| --- | --- | --- |
| 如何从模拟问诊走向门诊？ | [AMIE](#p01) → [门诊研究](#p02) | 谁在监督，谁能干预，终点是什么 |
| 如何评估病历操作？ | [MedAgentBench](#p07) → [v2](#p08) | 接口、记忆和任务难度各改变了什么 |
| 多智能体值不值得？ | [MedAgents](#p10) → [MedAgentBoard](#p12) → [成本对照](#p13) | 同等预算下的收益、延迟与失败率 |
| 如何评价胸片工具？ | [MedRAX](#p17) → [肺结节检测](#p18) | 区分问答准确率、病灶检出和临床适用性 |

<a name="s1"></a>

## 01 · 问诊与序贯决策

[English](README.en.md#s1) · [返回目录](#topics)

| 论文 | 来源与类型 | 阅读价值 | 局限与建议 |
| --- | --- | --- | --- |
| <a name="p01"></a>**01 · AMIE**<br>[Towards conversational diagnostic artificial intelligence](https://doi.org/10.1038/s41586-025-08866-7) | Nature · 2025<br>模拟问诊<br>[预印本](https://arxiv.org/abs/2401.05654) | 用自我对话训练问诊，再让标准化患者与系统或医生文字交流。适合研究病史采集和沟通质量。 | 同步文字对话可能改变医生表现，需与真实就诊分开看。 |
| <a name="p02"></a>**02 · AMIE 门诊研究**<br>[Conversational diagnostic artificial intelligence in ambulatory primary care: a prospective feasibility study](https://doi.org/10.1016/s0140-6736(26)01535-7) | The Lancet · 2026<br>前瞻性可行性 | 114 人入组，98 人完成 AI 对话和就诊。医生全程监督，门诊医生提前收到记录和摘要。 | 单中心、单臂。零次触发安全中止仍伴随一次被记录的幻觉，无法证明无监督安全或改善患者结局。 |
| <a name="p03"></a>**03 · AgentClinic**<br>[AgentClinic: a multimodal benchmark for tool-using clinical AI agents](https://doi.org/10.1038/s41746-026-02674-7) | npj Digital Medicine · 2026<br>交互基准<br>[预印本](https://arxiv.org/abs/2405.07960) | 将问答改造成信息不完整的多轮任务，观察模型如何询问患者、收集多模态证据和使用工具。 | 患者模拟器会影响信息披露。复现时应固定模拟器并保存对话轨迹。 |
| <a name="p04"></a>**04 · Sequential Diagnosis**<br>[Sequential Diagnosis with Language Models](https://arxiv.org/abs/2506.22405) | arXiv · 2025<br>序贯基准 | 将 304 个 NEJM 疑难病例改造成逐步获取信息的任务，可同时研究诊断准确性、检查成本和停止时机。 | 疑难病例的疾病分布与基层门诊不同，成本设定也会改变策略排序。 |
| <a name="p05"></a>**05 · MedChain**<br>[Medchain: Bridging the Gap Between LLM Agents and Clinical Practice with Interactive Sequence](https://arxiv.org/abs/2412.01605) | arXiv · 2024<br>工作流基准 | 用 12,163 个病例覆盖五个流程阶段。适合追踪某一步的信息遗漏如何影响下一步。 | 建议分别报告各阶段表现和端到端成功率，防止最终分数掩盖上游错误。 |

<a name="s2"></a>

## 02 · 电子病历与工具执行

[English](README.en.md#s2) · [返回目录](#topics)

| 论文 | 来源与类型 | 阅读价值 | 局限与建议 |
| --- | --- | --- | --- |
| <a name="p06"></a>**06 · EHRAgent**<br>[EHRAgent: Code Empowers Large Language Models for Few-shot Complex Tabular Reasoning on Electronic Health Records](https://doi.org/10.18653/v1/2024.emnlp-main.1245) | EMNLP · 2024<br>多表推理<br>[预印本](https://arxiv.org/abs/2401.07128) | 把病历问题拆成代码执行步骤，利用报错迭代修订。适合拆解规划、执行反馈和记忆各自的贡献。 | 程序成功运行仍可能选错患者、时间窗或字段，需要单独核对查询语义。 |
| <a name="p07"></a>**07 · MedAgentBench**<br>[MedAgentBench: A Virtual EHR Environment to Benchmark Medical LLM Agents](https://doi.org/10.1056/aidbp2500144) | NEJM AI · 2025<br>虚拟病历<br>[预印本](https://arxiv.org/abs/2501.14654) · [代码](https://github.com/stanfordmlgroup/MedAgentBench) | 在兼容 FHIR 的病历环境中执行 10 类共 300 项任务。适合从答案评分转向任务完成度评测。 | 虚拟环境未覆盖各医院的权限和操作流程。读操作与修改记录应分开统计。 |
| <a name="p08"></a>**08 · MedAgentBench v2**<br>[MedAgentBench v2: Improving Medical LLM Agent Design](https://doi.org/10.1142/9789819824755_0025) | Pacific Symposium on Biocomputing · 2026<br>工具与记忆 | 改进工具接口、提示和失败记忆，并新增 300 个多步骤任务。可用来研究接口设计对执行失败的影响。 | 任务集和实现同时变化。要归因到记忆机制，应在同一任务集上逐项消融。 |
| <a name="p09"></a>**09 · HealthFlow**<br>[HealthFlow: automating electronic health record analysis via a strategically self-evolving multi-agent framework](https://doi.org/10.1038/s41746-026-03097-0) | npj Digital Medicine · 2026<br>病历数据分析 | 把既往分析经验整理成可复用的知识，支持多智能体完成病历分析流程。适合研究跨任务经验迁移。 | 生成可执行分析产物后仍需审核队列定义、变量时序和统计假设。 |

<a name="s3"></a>

## 03 · 多智能体协作与对照

[English](README.en.md#s3) · [返回目录](#topics)

| 论文 | 来源与类型 | 阅读价值 | 局限与建议 |
| --- | --- | --- | --- |
| <a name="p10"></a>**10 · MedAgents**<br>[MedAgents: Large Language Models as Collaborators for Zero-shot Medical Reasoning](https://doi.org/10.18653/v1/2024.findings-acl.33) | ACL Findings · 2024<br>角色讨论<br>[预印本](https://arxiv.org/abs/2311.10537) · [代码](https://github.com/gersteinlab/MedAgents) | 从专家选择、独立分析到讨论共识，提供无需训练的多角色推理基线。 | 多角色可共享同一模型偏差。建议加入等调用预算的单模型多次采样对照。 |
| <a name="p11"></a>**11 · MDAgents**<br>[MDAgents: An Adaptive Collaboration of LLMs for Medical Decision-Making](https://doi.org/10.52202/079017-2522) | NeurIPS · 2024<br>自适应协作 | 根据问题复杂度决定协作方式。可研究哪些病例值得增加专家角色。 | 分别统计难度路由错误和后续推理错误，并报告额外调用成本。 |
| <a name="p12"></a>**12 · MedAgentBoard**<br>[MedAgentBoard: Benchmarking Multi-Agent Collaboration with Conventional Methods for Diverse Medical Tasks](https://doi.org/10.52202/085713-4851) | NeurIPS · 2025<br>横向比较<br>[预印本](https://arxiv.org/abs/2505.12371) | 将协作方法、单模型与传统方法放在四类医疗任务中比较。适合为新方法选择强基线。 | 不同任务指标含义不同，应分任务阅读结果，避免用总排名判断临床价值。 |
| <a name="p13"></a>**13 · 通用智能体对照**<br>[Benchmarking large language model-based agent systems for clinical decision tasks](https://doi.org/10.1038/s41746-026-02443-6) | npj Digital Medicine · 2026<br>成本与可靠性 | 比较 OpenManus、Manus 与基础模型。作者报告准确率收益有限，令牌用量超过 10 倍，延迟超过 2 倍。 | 结论依赖被测系统、版本及任务。复现实验还应记录工具失败和残留幻觉。 |

<a name="s4"></a>

## 04 · 医院仿真与交互训练

[English](README.en.md#s4) · [返回目录](#topics)

| 论文 | 来源与类型 | 阅读价值 | 局限与建议 |
| --- | --- | --- | --- |
| <a name="p14"></a>**14 · AI Hospital**<br>[AI Hospital: Benchmarking Large Language Models in a Multi-agent Medical Interaction Simulator](https://arxiv.org/abs/2402.09742) | arXiv · 2024<br>中文病历仿真<br>[代码](https://github.com/LibertFan/AI_Hospital) | 用中文病历驱动患者、检查员等角色，分开评价症状采集、检查建议和诊断。 | 需要核对模拟患者是否泄露诊断，以及自动评分与医生评分的一致性。 |
| <a name="p15"></a>**15 · Agent Hospital**<br>[Agent Hospital: A Simulacrum of Hospital with Evolvable Medical Agents](https://arxiv.org/abs/2405.02957) | arXiv · 2024<br>仿真训练 | 让医生、护士、患者共同模拟诊疗过程，研究医生智能体如何通过大量虚拟病例积累经验。 | 训练与评测若依赖相近的生成器，可能高估迁移能力。 |
| <a name="p16"></a>**16 · MedAgentSim**<br>[MedAgentSim: Self-evolving Multi-agent Simulations for Realistic Clinical Interactions](https://doi.org/10.1007/978-3-032-05114-1_35) | LNCS · 2025<br>自演化仿真 | 围绕临床交互构建自演化多智能体模拟。与 Agent Hospital 对读时可比较交互设计和学习目标。 | 重点核查独立测试集和外部医生评价。此条仅核对题录。 |

<a name="s5"></a>

## 05 · 影像与专科工具

[English](README.en.md#s5) · [返回目录](#topics)

| 论文 | 来源与类型 | 阅读价值 | 局限与建议 |
| --- | --- | --- | --- |
| <a name="p17"></a>**17 · MedRAX**<br>[MedRAX: Medical Reasoning Agent for Chest X-ray](https://arxiv.org/abs/2502.02673) | arXiv · 2025<br>胸片工具调用<br>[代码](https://github.com/bowang-lab/MedRAX) | 动态组合胸片分析模型。ChestAgentBench 涵盖 7 类共 2,500 个问题，可区分选错工具与解释错误。 | 影像问答分数无法直接表示临床筛查中的漏诊率。 |
| <a name="p18"></a>**18 · 胸片肺结节检测**<br>[A comparative accuracy study of multimodal LLMs, VLM and agent-based framework for pulmonary nodule detection on chest radiographs](https://doi.org/10.3389/fdgth.2025.1674835) | Frontiers in digital health · 2025<br>专病比较 | 将多模态模型、视觉语言模型与智能体框架放到肺结节检测任务中比较。作者认为准确度仍不足以支持临床实施。 | 单中心、小样本，使用 PNG，提示策略也有差异。不能和 ChestAgentBench 直接比数值。 |

<a name="s6"></a>

## 06 · 临床评测方法与边界

[English](README.en.md#s6) · [返回目录](#topics)

| 论文 | 来源与类型 | 阅读价值 | 局限与建议 |
| --- | --- | --- | --- |
| <a name="p19"></a>**19 · 临床决策局限**<br>[Evaluation and mitigation of the limitations of large language models in clinical decision-making](https://doi.org/10.1038/s41591-024-03097-1) | Nature Medicine · 2024<br>方法学对照 | 从主动获取信息、遵循指南等角度检验大模型的临床决策能力。适合据此建立错误分类表。 | 这是临床决策评测参照，不能把特定模型的结果外推到所有智能体。 |
| <a name="p20"></a>**20 · 知识与实践差距**<br>[Knowledge-Practice Performance Gap in Clinical Large Language Models: Systematic Review of 39 Benchmarks](https://doi.org/10.2196/84120) | JMIR · 2025<br>系统综述 | 梳理 39 个基准，帮助区分知识记忆题、实践任务和临床就绪度。 | 覆盖范围比智能体更广。用于设计评价维度，不能替代具体系统的临床验证。 |

<a name="scope"></a>

## 筛选与更新说明

[English](README.en.md#scope) · [返回目录](#topics)

| 项目 | 说明 |
| --- | --- |
| 检索 | 精选书目，未做穷尽式系统检索。围绕 AgentClinic、MedAgentBench、MedRAX、MDAgents、临床决策和对话诊断等主题检索 Crossref、Europe PMC 或核对 arXiv 记录。 |
| 范围 | 优先收录交互机制明确、有可复用评测、强对照或真实场景验证的研究。最后一组提供评测方法参照。排除纯静态问答榜单、无关同名项目和论文评议。 |
| 版本 | 同一工作合并展示，优先链接已匹配的出版版本。arXiv 按首次提交年份标注，仅表示此处引用该版本。期刊年份取题录卷期年，可能与上线年份不同。 |
| 证据 | 导读依据公开题录、摘要和相关版本整理，包含编者建议。未逐篇阅读全文或运行代码。代码链接取自作者摘要。模拟器表现、回顾性结果与前瞻性患者结局应分开解释。 |
| 更新 | 核对 DOI 或 arXiv 编号，补充研究场景、对照、阅读价值和局限。保留引用键，同步更新两版 README、两份 CSV 和共享 BibTeX。请勿提交患者数据或未经许可的全文。 |
