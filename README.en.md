# Awesome Medical Agents

[简体中文](README.md) · **English**

**20 papers · 6 topics · 2024–2026**　First compiled on 2026-12-15.

From consultations and electronic health records to imaging tools, this collection examines how agents gather information, act on it and detect failures.

[CSV bibliography](papers.en.csv) · [BibTeX citations](papers.bib) · [Reading guide](#guide) · [Selection and updates](#scope)

<a name="topics"></a>

## Topics

| Topic | Papers | Paper IDs |
| --- | --- | --- |
| [Consultations and sequential decisions](#s1) | 5 | 01–05 |
| [Electronic health records and tool use](#s2) | 4 | 06–09 |
| [Multi-agent collaboration and comparisons](#s3) | 4 | 10–13 |
| [Hospital simulation and interactive training](#s4) | 3 | 14–16 |
| [Imaging and specialist tools](#s5) | 2 | 17–18 |
| [Clinical evaluation and its limits](#s6) | 2 | 19–20 |

<a name="guide"></a>

## Reading guide

[简体中文](README.md#guide) · [Back to topics](#topics)

| Research question | Read together | What to look for |
| --- | --- | --- |
| How does simulation translate to primary care? | [AMIE](#p01) → [Primary care study](#p02) | Who supervises, who can intervene and which outcomes count? |
| How should EHR actions be evaluated? | [MedAgentBench](#p07) → [v2](#p08) | What changed in the interface, memory and task difficulty? |
| When does collaboration pay off? | [MedAgents](#p10) → [MedAgentBoard](#p12) → [Cost comparison](#p13) | Compare gains, latency and failure rates at equal budgets. |
| How should chest X-ray tools be evaluated? | [MedRAX](#p17) → [Nodule detection](#p18) | Distinguish question answering, lesion detection and clinical utility. |

<a name="s1"></a>

## 01 · Consultations and sequential decisions

[简体中文](README.md#s1) · [Back to topics](#topics)

| Paper | Venue and study type | Why read it | Limitations and suggestions |
| --- | --- | --- | --- |
| <a name="p01"></a>**01 · AMIE**<br>[Towards conversational diagnostic artificial intelligence](https://doi.org/10.1038/s41586-025-08866-7) | Nature · 2025<br>Simulated consultations<br>[Preprint](https://arxiv.org/abs/2401.05654) | AMIE trained through self-play. Standardized patients then chatted by text with AMIE or physicians, allowing comparison of history taking and communication. | Live text chat may affect physician performance. Interpret these results separately from in-person visits. |
| <a name="p02"></a>**02 · AMIE in primary care**<br>[Conversational diagnostic artificial intelligence in ambulatory primary care: a prospective feasibility study](https://doi.org/10.1016/s0140-6736(26)01535-7) | The Lancet · 2026<br>Prospective feasibility study | Of 114 participants, 98 completed both the AI conversation and the visit. Physicians supervised all conversations. Clinicians received transcripts and summaries before each visit. | This single-center, single-arm study recorded one hallucination despite no safety stops. It cannot establish safety without supervision or improved patient outcomes. |
| <a name="p03"></a>**03 · AgentClinic**<br>[AgentClinic: a multimodal benchmark for tool-using clinical AI agents](https://doi.org/10.1038/s41746-026-02674-7) | npj Digital Medicine · 2026<br>Interactive benchmark<br>[Preprint](https://arxiv.org/abs/2405.07960) | The benchmark turns static questions into conversations with missing information. It tests how agents interview patients, gather multimodal evidence and use tools. | The patient simulator affects what information the agent receives. Keep it fixed and save dialogue logs when replicating results. |
| <a name="p04"></a>**04 · Sequential Diagnosis**<br>[Sequential Diagnosis with Language Models](https://arxiv.org/abs/2506.22405) | arXiv · 2025<br>Sequential benchmark | Agents gather information step by step in 304 challenging NEJM cases. This lets researchers study diagnostic accuracy, testing costs and when to stop. | The case mix differs from primary care. Cost assumptions can change how strategies rank. |
| <a name="p05"></a>**05 · MedChain**<br>[Medchain: Bridging the Gap Between LLM Agents and Clinical Practice with Interactive Sequence](https://arxiv.org/abs/2412.01605) | arXiv · 2024<br>Workflow benchmark | The dataset spans five stages of care across 12,163 cases. It helps trace how omissions at one stage affect the next. | Report results for each stage alongside end-to-end success so that final scores do not hide earlier errors. |

<a name="s2"></a>

## 02 · Electronic health records and tool use

[简体中文](README.md#s2) · [Back to topics](#topics)

| Paper | Venue and study type | Why read it | Limitations and suggestions |
| --- | --- | --- | --- |
| <a name="p06"></a>**06 · EHRAgent**<br>[EHRAgent: Code Empowers Large Language Models for Few-shot Complex Tabular Reasoning on Electronic Health Records](https://doi.org/10.18653/v1/2024.emnlp-main.1245) | EMNLP · 2024<br>Multi-table reasoning<br>[Preprint](https://arxiv.org/abs/2401.07128) | The agent breaks EHR questions into code execution steps and revises code after errors. This helps isolate the contributions of planning, execution feedback and memory. | Code can run successfully on the wrong patient, time window or field. Check what the query actually retrieves. |
| <a name="p07"></a>**07 · MedAgentBench**<br>[MedAgentBench: A Virtual EHR Environment to Benchmark Medical LLM Agents](https://doi.org/10.1056/aidbp2500144) | NEJM AI · 2025<br>Virtual EHR<br>[Preprint](https://arxiv.org/abs/2501.14654) · [Code](https://github.com/stanfordmlgroup/MedAgentBench) | Agents perform 300 tasks across 10 categories in a FHIR-compatible EHR. This shifts evaluation from answer quality to task completion. | The virtual environment cannot capture every hospital’s permissions and workflows. Score record retrieval and modification separately. |
| <a name="p08"></a>**08 · MedAgentBench v2**<br>[MedAgentBench v2: Improving Medical LLM Agent Design](https://doi.org/10.1142/9789819824755_0025) | Pacific Symposium on Biocomputing · 2026<br>Tools and memory | The authors revised tool interfaces and prompts, added memory of past failures and introduced 300 new multi-step tasks. The benchmark helps study how interface design affects execution failures. | Both tasks and implementation changed. Test one component at a time on the same tasks to isolate the effect of memory. |
| <a name="p09"></a>**09 · HealthFlow**<br>[HealthFlow: automating electronic health record analysis via a strategically self-evolving multi-agent framework](https://doi.org/10.1038/s41746-026-03097-0) | npj Digital Medicine · 2026<br>EHR analysis | The framework turns experience from earlier analyses into reusable knowledge for multi-agent EHR workflows. It offers a way to study transfer across tasks. | Even when the analysis runs, review cohort definitions, the timing of variables and statistical assumptions. |

<a name="s3"></a>

## 03 · Multi-agent collaboration and comparisons

[简体中文](README.md#s3) · [Back to topics](#topics)

| Paper | Venue and study type | Why read it | Limitations and suggestions |
| --- | --- | --- | --- |
| <a name="p10"></a>**10 · MedAgents**<br>[MedAgents: Large Language Models as Collaborators for Zero-shot Medical Reasoning](https://doi.org/10.18653/v1/2024.findings-acl.33) | ACL Findings · 2024<br>Role-based discussion<br>[Preprint](https://arxiv.org/abs/2311.10537) · [Code](https://github.com/gersteinlab/MedAgents) | Expert selection, independent analysis and discussion toward consensus form a multi-role reasoning baseline that requires no training. | Roles can share the same model biases. Compare against repeated sampling from one model with the same number of calls. |
| <a name="p11"></a>**11 · MDAgents**<br>[MDAgents: An Adaptive Collaboration of LLMs for Medical Decision-Making](https://doi.org/10.52202/079017-2522) | NeurIPS · 2024<br>Adaptive collaboration | The system chooses how agents collaborate based on problem complexity. It helps identify cases that warrant additional expert roles. | Separate errors in complexity-based routing from later reasoning errors and report the cost of additional calls. |
| <a name="p12"></a>**12 · MedAgentBoard**<br>[MedAgentBoard: Benchmarking Multi-Agent Collaboration with Conventional Methods for Diverse Medical Tasks](https://doi.org/10.52202/085713-4851) | NeurIPS · 2025<br>Comparative benchmark<br>[Preprint](https://arxiv.org/abs/2505.12371) | The benchmark compares collaboration, single models and conventional methods across four medical task categories. It helps researchers select strong baselines. | Metrics mean different things across tasks. Evaluate each task separately before drawing conclusions about clinical value. |
| <a name="p13"></a>**13 · General-purpose agents**<br>[Benchmarking large language model-based agent systems for clinical decision tasks](https://doi.org/10.1038/s41746-026-02443-6) | npj Digital Medicine · 2026<br>Cost and reliability | The authors compared OpenManus and Manus with base models. They reported modest accuracy gains, over 10 times the token use and more than twice the latency. | The findings depend on systems, versions and tasks. Track tool failures and remaining hallucinations in replication studies. |

<a name="s4"></a>

## 04 · Hospital simulation and interactive training

[简体中文](README.md#s4) · [Back to topics](#topics)

| Paper | Venue and study type | Why read it | Limitations and suggestions |
| --- | --- | --- | --- |
| <a name="p14"></a>**14 · AI Hospital**<br>[AI Hospital: Benchmarking Large Language Models in a Multi-agent Medical Interaction Simulator](https://arxiv.org/abs/2402.09742) | arXiv · 2024<br>Simulation with Chinese records<br>[Code](https://github.com/LibertFan/AI_Hospital) | Chinese medical records inform patient and examiner roles. The benchmark scores symptom collection, test recommendations and diagnoses separately. | Check whether simulated patients reveal the diagnosis and whether automated scores agree with physician ratings. |
| <a name="p15"></a>**15 · Agent Hospital**<br>[Agent Hospital: A Simulacrum of Hospital with Evolvable Medical Agents](https://arxiv.org/abs/2405.02957) | arXiv · 2024<br>Simulation training | Doctors, nurses and patients simulate care together. Researchers can study how physician agents learn from large numbers of virtual cases. | Similar generators for training and evaluation may overstate how well learning transfers. |
| <a name="p16"></a>**16 · MedAgentSim**<br>[MedAgentSim: Self-evolving Multi-agent Simulations for Realistic Clinical Interactions](https://doi.org/10.1007/978-3-032-05114-1_35) | LNCS · 2025<br>Self-evolving simulation | This study models clinical interactions through self-evolving multi-agent simulation. Compare its interaction design and learning objectives with Agent Hospital. | Look for independent test sets and external physician assessments. Only the bibliographic record was checked for this entry. |

<a name="s5"></a>

## 05 · Imaging and specialist tools

[简体中文](README.md#s5) · [Back to topics](#topics)

| Paper | Venue and study type | Why read it | Limitations and suggestions |
| --- | --- | --- | --- |
| <a name="p17"></a>**17 · MedRAX**<br>[MedRAX: Medical Reasoning Agent for Chest X-ray](https://arxiv.org/abs/2502.02673) | arXiv · 2025<br>Chest X-ray tools<br>[Code](https://github.com/bowang-lab/MedRAX) | MedRAX combines chest X-ray models dynamically. ChestAgentBench covers 2,500 questions in seven categories and helps distinguish tool selection errors from interpretation errors. | Image question-answering scores do not directly measure missed cases in clinical screening. |
| <a name="p18"></a>**18 · Pulmonary nodule detection**<br>[A comparative accuracy study of multimodal LLMs, VLM and agent-based framework for pulmonary nodule detection on chest radiographs](https://doi.org/10.3389/fdgth.2025.1674835) | Frontiers in digital health · 2025<br>Condition-specific comparison | The study compares multimodal language models, vision-language models and an agent framework for detecting nodules on chest X-rays. The authors judged accuracy insufficient for clinical use. | The study used a small single-center sample, PNG images and different prompting strategies. Scores are not directly comparable with ChestAgentBench. |

<a name="s6"></a>

## 06 · Clinical evaluation and its limits

[简体中文](README.md#s6) · [Back to topics](#topics)

| Paper | Venue and study type | Why read it | Limitations and suggestions |
| --- | --- | --- | --- |
| <a name="p19"></a>**19 · Clinical decision-making limits**<br>[Evaluation and mitigation of the limitations of large language models in clinical decision-making](https://doi.org/10.1038/s41591-024-03097-1) | Nature Medicine · 2024<br>Methodological reference | The study examines how language models gather information and follow guidelines in clinical decisions. It can inform an error taxonomy. | Use this as an evaluation reference. Findings for particular models may not generalize to all agents. |
| <a name="p20"></a>**20 · Knowledge–practice gap**<br>[Knowledge-Practice Performance Gap in Clinical Large Language Models: Systematic Review of 39 Benchmarks](https://doi.org/10.2196/84120) | JMIR · 2025<br>Systematic review | The review covers 39 benchmarks and helps distinguish knowledge recall, practical tasks and clinical readiness. | The review extends beyond agents. Use it to choose evaluation criteria. Individual systems still need clinical validation. |

<a name="scope"></a>

## Selection and updates

[简体中文](README.md#scope) · [Back to topics](#topics)

| Item | Details |
| --- | --- |
| Search | This is a curated collection, not an exhaustive systematic review. We searched Crossref and Europe PMC or checked arXiv records for AgentClinic, MedAgentBench, MedRAX, MDAgents, clinical decision-making and diagnostic dialogue. |
| Scope | We favor clearly defined interactions, reusable evaluations, strong comparisons or real-world validation. The last section provides methodological references. We exclude static QA leaderboards, unrelated namesakes and peer review reports. |
| Versions | We group versions of the same work and link to the published paper when matched. The arXiv year marks initial submission and identifies the version cited here. Journal issue years may differ from online publication dates. |
| Evidence | Notes draw on public records, abstracts and related versions and include editorial suggestions. We did not read every full text or run the code. Code links come from author abstracts. Interpret simulation results, retrospective findings and prospective patient outcomes separately. |
| Updates | Verify the DOI or arXiv ID. Describe the setting, comparisons, relevance and limitations. Preserve citation keys and update both READMEs, both CSVs and the shared BibTeX file together. Do not submit patient data or unauthorized full texts. |
