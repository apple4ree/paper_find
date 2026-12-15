# Daily Paper Digest — 2026-12-15 (Tuesday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**436 unique papers** (555 topic-entries — cross-topic papers counted once per category)

---

## Agent  (287)

### AAAI

- **[Two Heads are Better than One: Distilling Large Language Model Features Into Small Models with Feature Decomposition and Mixture](https://arxiv.org/abs/2511.07110)**
  - *Tian-Hao Fu, Xin-Xin Xu, Weichen Xu et al.*
  - **AAAI 2025** · `2025-11-10`
  - Market making (MM) through Reinforcement Learning (RL) has attracted significant attention in financial trading. With the development of Large Language Models (LLMs), more and more attempts are being made to apply LLMs to financial areas. A simple, direct application of LLM as an…

- **[TimeCAP: Learning to Contextualize, Augment, and Predict Time Series Events with Large Language Model Agents](https://arxiv.org/abs/2502.11418)**
  - *Ge-On Lee, Wen-Chao Yu, Kijung Shin et al.*
  - **AAAI 2025** · `2025-02-17`
  - Time series data is essential in various applications, including climate modeling, healthcare monitoring, and financial analytics. Understanding the contextual information associated with real-world time series data is often essential for accurate and reliable event predictions.…

- **[CoDe: Communication Delay-Tolerant Multi-Agent Collaboration via Dual Alignment of Intent and Timeliness](https://arxiv.org/abs/2501.05207)**
  - *Shou-Cheng Song, You-Fang Lin, Sheng Han et al.*
  - **AAAI 2025** · `2025-01-09`
  - Communication has been widely employed to enhance multi-agent collaboration. Previous research has typically assumed delay-free communication, a strong assumption that is challenging to meet in practice. However, real-world agents suffer from channel delays, receiving messages se…


### NeurIPS

- **[MLE-STAR: Machine Learning Engineering Agent via Search and Targeted Refinement](https://arxiv.org/abs/2506.15692)**
  - *Jaehyun Nam, Jinsung Yoon, Jie-Feng Chen et al.*
  - **NeurIPS 2025** · `2025-05-27`
  - Agents based on large language models (LLMs) for machine learning engineering (MLE) can automatically implement ML models via code generation. However, existing approaches to build such agents often rely heavily on inherent LLM knowledge and employ coarse exploration strategies t…

- **[Distilling LLM Agent into Small Models with Retrieval and Code Tools](https://arxiv.org/abs/2505.17612)**
  - *Minki Kang, Jongwon Jeong, Seanie Lee et al.*
  - **NeurIPS 2025** · `2025-05-23`
  - Large language models (LLMs) excel at complex reasoning tasks but remain computationally expensive, limiting their practical deployment. To address this, recent works have focused on distilling reasoning capabilities into smaller language models (sLMs) using chain-of-thought (CoT…

- **[Code Graph Model (CGM): A Graph-Integrated Large Language Model for Repository-Level Software Engineering Tasks](https://arxiv.org/abs/2505.16901)**
  - *Hong-Yuan Tao, Ying Zhang, Zhenhao Tang et al.*
  - **NeurIPS 2025** · `2025-05-22`
  - Recent advances in Large Language Models (LLMs) have shown promise in function-level code generation, yet repository-level software engineering tasks remain challenging. Current solutions predominantly rely on proprietary LLM agents, which introduce unpredictability and limit acc…

- **[R&D-Agent-Quant: A Multi-Agent Framework for Data-Centric Factors and Model Joint Optimization](https://arxiv.org/abs/2505.15155)**
  - *Yuan-Te Li, Xu Yang, Xiao Yang et al.*
  - **NeurIPS 2025** · `2025-05-21`
  - Financial markets pose fundamental challenges for asset return prediction due to their high dimensionality, non-stationarity, and persistent volatility. Despite advances in large language models and multi-agent systems, current quantitative research pipelines suffer from limited…

- **[MLZero: A Multi-Agent System for End-to-end Machine Learning Automation](https://arxiv.org/abs/2505.13941)**
  - *Hao-Yang Fang, Bo-Ran Han, Nick Erickson et al.*
  - **NeurIPS 2025** · `2025-05-20`
  - Existing AutoML systems have advanced the automation of machine learning (ML); however, they still require substantial manual configuration and expert input, particularly when handling multimodal data. We introduce MLZero, a novel multi-agent framework powered by Large Language M…

- **[Repo2Run: Automated Building Executable Environment for Code Repository at Scale](https://arxiv.org/abs/2502.13681)**
  - *Rui-Da Hu, Chao Peng, Xinchen Wang et al.*
  - **NeurIPS 2025** · `2025-02-19`
  - Scaling up executable code data is significant for improving language models'software engineering capability. The intricate nature of the process makes it labor-intensive, time-consuming and expert-knowledge-dependent to build a large number of executable code repositories, limit…


### ICML

- **[CryptoAgents: A Regime-Aware Multi-agent Trading Framework with Adaptive Debate for Cryptocurrency-Oriented Markets](https://openreview.net/forum?id=qM1hN5bOsp)**
  - *{'fullname': 'Van Quyen Nguyen', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Van%20Quyen%20Nguyen'}, {'fullname': 'Ngoc Bich Do', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Ngoc%20Bich%20Do'}, {'fullname': 'Minh Khoi Pham', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Minh%20Khoi%20Pham'} et al.*
  - **ICML 2025** · OpenReview · `2026-11-19`
  - Existing LLM-based multi-agent trading systems have demonstrated strong performance in equity markets but are not designed to address the unique characteristics of cryptocurrency markets, including frequent regime shifts, strong sentiment-driven dynamics, and continuous 24/7 trad…

- **[Hybrid Financial Analysis Agent with RAG and Text Mining](https://openreview.net/forum?id=jGe6fFmsDg)**
  - *{'fullname': 'Bingzhang Wang', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Bingzhang%20Wang'}, {'fullname': 'Keyi Zhang', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Keyi%20Zhang'}, {'fullname': 'Tianhao Du', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Tianhao%20Du'} et al.*
  - **ICML 2025** · OpenReview · `2026-10-28`
  - This paper presents a hybrid financial analysis agent that integrates retrieval-augmented generation, financial text mining, live market-data access, and a news sentiment classifier within a LangGraph-based orchestration framework. The system is designed to reduce information ove…

- **[TrainExplorer: Autonomous LLM Post-Training via Plan-and-Decouple Exploration](https://openreview.net/forum?id=bz651zjpyk)**
  - **ICML 2025** · OpenReview · `2026-10-13`
  - LLM-based agents can automate model post-training, accelerating progress toward recursive self-improvement. Despite their promise, existing approaches remain under-explored and face two main challenges: (1) strategy lock-in that limits exploration beyond the initial strategy; and…

- **[TradingArena: A Market-Making Benchmark for Ranking, Diagnosing, and Steering LLM Behavior](https://openreview.net/forum?id=6VObvVwaGZ)**
  - **ICML 2025** · OpenReview · `2026-09-19`
  - As large language models are increasingly deployed as agents, evaluation should capture both task performance and interactive behavior. Few benchmarks jointly measure performance and behavior under controlled changes to an agent’s information, action space, and inference. We intr…

- **[Can Harness Optimization Improve Agents? Generalizable Gains Versus Evaluation Noise](https://openreview.net/forum?id=Ri0rU3rPOS)**
  - **ICML 2025** · OpenReview · `2026-09-18`
  - Harness optimization methods revise an agent’s prompts, tools, memory, and run-
time control without updating model weights. We ask which of their improve-
ments can be distinguished from evaluation noise, and where the reliable ones
come from. We evaluate Meta-Harness, Agentic H…

- **[AURA-Eval: Evaluation Framework for Acting Under Risk Awareness in LLM Agent Trajectories](https://openreview.net/forum?id=9XfH1iAA4W)**
  - **ICML 2025** · OpenReview · `2026-09-18`
  - LLM agents are increasingly taking actions with real consequences, yet safety evaluations often reduce their behavior to a final safe or unsafe outcome, obscuring whether the agent recognized the risk and how it responded. We introduce AURA-Eval, a framework for evaluating whethe…

- **[ParaFusionBench: A Unified Benchmark for Cross-Paradigm Fusion in Factor Mining and Trading Decision-Making](https://openreview.net/forum?id=nqb5xH3QuC)**
  - *{'username': '~Xiaozhao_Zeng1', 'fullname': 'Xiaozhao Zeng', 'institutions': [{'name': 'The Hong Kong University of Science and Technology (Guangzhou)', 'domain': 'hkust-gz.edu.cn', 'country': 'CN'}]}, {'username': '~Fan_Liu5', 'fullname': 'Fan Liu', 'institutions': [{'name': 'AI Thrust, Hong Kong University of Science and Technology (Guangzhou)', 'domain': 'ust.hk', 'country': 'CN'}]}, {'username': '~Yang_Ni4', 'fullname': 'Yang Ni', 'institutions': [{'name': 'The Hong Kong University of Science and Technology', 'domain': 'connect.hkust-gz.edu.cn', 'country': 'CN'}]} et al.*
  - **ICML 2025** · OpenReview · `2026-09-18`
  - Quantitative investment research has evolved from conventional models to large language models (LLMs) and multi-agent collaboration, forming two primary research trajectories: factor mining and trading decision-making. Their intersection yields four paradigms: Conventional Factor…

- **[Rethinking the Evaluation of Harness Evolution for Agents](https://openreview.net/forum?id=QDdWiaNkk2)**
  - **ICML 2025** · OpenReview · `2026-09-17`
  - Harness evolution is an iterative search procedure that repeatedly evaluates and revises candidate harnesses used for LLM agents using task feedback. We revisit the evaluation of such automatic harness evolution procedures and identify two fundamental issues in the protocol. Firs…

- **[FinancialAuditBench: Benchmark Construction under Differential Privacy Using Real-World Priors](https://openreview.net/forum?id=RKKGxm7O4L)**
  - **ICML 2025** · OpenReview · `2026-09-16`
  - As AI agents are becoming widely adopted in the financial services industry, careful measurement is essential to understand where they can be reliably deployed and where oversight and professional review remain necessary. Such measurement, however, is constrained by limited acces…

- **[PortfolioRouter: Consequence-Aware Multi-Task Routing for Portfolio Agents](https://openreview.net/forum?id=My6dyV7ecS)**
  - **ICML 2025** · OpenReview · `2026-09-14`
  - Portfolio agents can recommend materially different allocations for the same trading date, but standard best-expert classification does not weight errors by their financial cost. The cost of a routing error depends on the return forgone by choosing one proposal over another. We i…

- **[AgenticRag-R1: Agentic Reinforcement Learning with Stack Memory for Multi-Step Reasoning, Retrieval and Memorizing](https://arxiv.org/abs/2608.29622)**
  - *{'fullname': 'Xinke Jiang', 'username': ''}, {'fullname': 'Yue Fang', 'username': ''}, {'fullname': 'Zhibang Yang', 'username': ''} et al.*
  - **ICML 2025** · OpenReview · `2026-08-01`
  - Retrieval-Augmented Generation (RAG) improves the factuality of large language models (LLMs), yet existing RAG systems often struggle with complex, multi-step reasoning that requires adaptive retrieval and continuous revision of intermediate contexts. Recent reinforcement learnin…

- **[A Timely Diagnostic Benchmark for Agentic RL Post-Training with Promising but Uneven Results](https://openreview.net/forum?id=C0pHkZfzHW)**
  - **ICML 2025** · OpenReview · `2026-07-13`

- **[Harness Engineering for LLM Agents: A Survey of Harness Component Taxonomy, Evaluation, and Model--Harness Coevolution](https://openreview.net/forum?id=1VJLY0hAFT)**
  - **ICML 2025** · OpenReview · `2026-07-03`
  - As large language model-driven autonomous agents are increasingly deployed in real-world long-horizon, open-environment tasks, foundation models expose systematic capability gaps in context retention, reliable tool invocation, persistent state management, and multi-step execution…

- **[Important Evidence That Multimodal Safety Does Not Automatically Transfer to Agentic Tool Use](https://openreview.net/forum?id=TWV4pn8Of5)**
  - **ICML 2025** · OpenReview · `2026-07-01`

- **[Accept: Valuable process-level evaluation framework for LLM discovery agents](https://openreview.net/forum?id=UlKWRADnxG)**
  - **ICML 2025** · OpenReview · `2026-06-28`

- **[A large-scale tool-use benchmark with real servers](https://openreview.net/forum?id=emDTYIGJBV)**
  - **ICML 2025** · OpenReview · `2026-06-24`

- **[Review for the paper ClawBenchPro: Benchmarking How Well Agent Harnesses Work](https://openreview.net/forum?id=sYCTp3rsDS)**
  - **ICML 2025** · OpenReview · `2026-06-24`

- **[this paper presents a chronological replay environment for evaluating long-horizon adaptive forecasting agents](https://openreview.net/forum?id=X4BsNscWQz)**
  - **ICML 2025** · OpenReview · `2026-06-24`

- **[LLM-agent security benchmark with few concerns.](https://openreview.net/forum?id=5ZCxeIZzRF)**
  - **ICML 2025** · OpenReview · `2026-06-22`

- **[Trident: Piercing Deep Reinforcement Learning Cyber Defenses via Agentic Language Models](https://openreview.net/forum?id=cNNRsxljqQ)**
  - **ICML 2025** · OpenReview · `2026-06-20`

- **[A Valuable Financial Multimodal Benchmark with Multi-Turn and Agent Evaluation, but Some Validation Concerns Remain](https://openreview.net/forum?id=A2u2L7lj5h)**
  - **ICML 2025** · OpenReview · `2026-06-12`

- **[A Fraud-Detection-Inspired Framework for LLM Agents Security](https://openreview.net/forum?id=uUipgSY8Sh)**
  - *Sheldon Yu, Yingcheng Sun, Hanqing Guo et al.*
  - **ICML 2025** · OpenReview · `2026-06-12`
  - Large Language Model (LLM) agents demonstrate strong capabilities in autonomous task execution, tool use, and multi-step reasoning. However, their increasing autonomy also introduces a new attack surface: adversarial interactions can manipulate agent behavior through direct promp…

- **[The Scaffold Effect in Coding Agents: Harness Choice as a Hidden Variable in Coding-Agent Evaluation](https://openreview.net/forum?id=1sqKRqsaE9)**
  - *Naman Vats, Oleg Aleksandrovich Golev*
  - **ICML 2025** · OpenReview · `2026-06-10`
  - Public leaderboards for coding agents typically rank systems by model name and pass rate, while the surrounding harness—the scaffold that issues tools, manages context, and decides when to stop—is often under-specified. Model-to-model comparison is valid when the harness is fixed…

- **[Agentic Evaluation Framework for Option Trading](https://openreview.net/forum?id=OAxCMnrFbJ)**
  - **ICML 2025** · OpenReview · `2026-06-08`

- **[Scanner-Aware Coordinated Attacks on LLM Agent Skills](https://openreview.net/forum?id=HiqcfJyIUF)**
  - *Tongyan Hu, Xiaogeng Liu, Bryan Hooi et al.*
  - **ICML 2025** · OpenReview · `2026-06-05`
  - With the rapid development of Large Language Model (LLM) agents, these agents increasingly rely on skills—modular capabilities that combine natural language specifications with executable code across multiple modalities—to extend agent behavior at scale. As skills become a key me…

- **[FairCoder: Probing LLM Bias in High-Stakes Decision Making via Coding Tasks](https://openreview.net/forum?id=n7Mk11IVX8)**
  - *Yongkang Du, Jen-tse Huang, Jieyu Zhao et al.*
  - **ICML 2025** · OpenReview · `2026-06-03`
  - Large language models (LLMs) are increasingly used in high-stakes decisions such as hiring and college admissions, making their social bias a critical concern. While LLMs are trained to refuse explicitly biased requests, bias can be leaked implicitly during LLM planning and reaso…

- **[Operational Reframing and Approval-Framed Delegation in Multi-Agent LLM Safety](https://openreview.net/forum?id=7UXZAFMvpZ)**
  - *Lifei Liu, Haoran Yu, Xiaochong Jiang et al.*
  - **ICML 2025** · OpenReview · `2026-05-26`
  - Safety evaluations of multi-agent LLM systems often compare a direct prompt against a planner-executor pipeline and report the difference as a single "pipeline effect." This aggregate hides
  several simultaneous changes: harmful intent may be recast as plausible operational work…

- **[AgenticRec: A Recommendation-Oriented Agentic Framework with Progressive Tool-Integrated Reasoning Optimization](https://openreview.net/forum?id=hrSwV2oSqz)**
  - **ICML 2025** · OpenReview · `2026-05-26`
  - Recommender agents built on Large Language Models offer a promising paradigm for personalized recommendation. However, existing agents typically suffer from a misalignment between their tool-integrated reasoning trajectories and recommendation feedback, limiting their ability to…

- **[AgenticRag-R1: Agentic Reinforcement Learning with Stack Memory for Multi-Step Reasoning, Retrieval and Memorizing](https://openreview.net/forum?id=IzKJV1g5jX)**
  - **ICML 2025** · OpenReview · `2026-05-17`
  - Retrieval-Augmented Generation (RAG) improves the factuality of large language models (LLMs), yet existing RAG systems often struggle with complex, multi-step reasoning that requires adaptive retrieval and continuous revision of intermediate contexts.
Recent reinforcement learnin…

- **[Towards Direct Evaluation of Harness Optimizers via Priority Ranking](https://openreview.net/forum?id=WSQLJ0m6kS)**
  - *Kai Tzu-iunn Ong, Minseok Kang, Dongwook Choi et al.*
  - **ICML 2025** · OpenReview · `2026-05-05`
  - Harness optimization enables automated agent creation by having an optimizer agent iteratively update the harness of target agents. Despite its success, current studies evaluate optimizers solely by observing target agents' performance gains. This indirect end-improvement evaluat…

- **[AEVAL: From Anecdotal to Deterministic Testing for Agentic Skill Workflows](https://openreview.net/forum?id=tpEflAIlo5)**
  - *Tejas Singh Anand, Yuet Ying Christina Wang, Wanting Jiang et al.*
  - **ICML 2025** · OpenReview · `2026-05-02`
  - Modern agentic systems increasingly rely on skills: installable packages of natural language and code that teach an LLM agent how to perform a domain task. As skill repositories grow, developers need automated, trustworthy quality signals on every change to a skill, yet most eval…

- **[Towards Direct Evaluation of Harness Optimizers via Priority Ranking](https://arxiv.org/abs/2605.22505)**
  - *{'fullname': 'Kai Tzu-iunn Ong', 'username': ''}, {'fullname': 'Minseok Kang', 'username': ''}, {'fullname': 'Dongwook Choi', 'username': ''} et al.*
  - **ICML 2025** · OpenReview · `2026-05-01`
  - Harness optimization enables automated agent creation by having an optimizer agent iteratively update the harness of target agents. Despite its success, current studies evaluate optimizers solely by observing target agents' performance gains. This indirect end-improvement evaluat…

- **[The Tool Illusion: Rethinking Tool Use in Web Agents](https://openreview.net/forum?id=gQwin40zgt)**
  - *Renze Lou, Baolin Peng, Wenlin Yao et al.*
  - **ICML 2025** · OpenReview · `2026-03-14`
  - As web agents rapidly evolve, an increasing body of work has moved beyond conventional atomic browser interactions and explored tool use as a higher-level action paradigm. Although prior studies have shown the promise of tools, their conclusions are often drawn from limited exper…

- **[AgenticGEO: A Self-Evolving Agentic System for Generative Engine Optimization](https://arxiv.org/abs/2603.20213)**
  - *{'fullname': 'Jiaqi Yuan', 'username': ''}, {'fullname': 'Jialu Wang', 'username': ''}, {'fullname': 'Zihan Wang', 'username': ''} et al.*
  - **ICML 2025** · OpenReview · `2026-03-01`
  - Generative search engines represent a transition from traditional ranking-based retrieval to Large Language Model (LLM)-based synthesis, transforming optimization goals from ranking prominence towards content inclusion. Generative Engine Optimization (GEO), specifically, aims to…

- **[Modeling Fairness as an Evolving Social Consensus via LLM-Based Multi-Agent Simulation](https://openreview.net/forum?id=BEA4PVipWF)**
  - **ICML 2025** · OpenReview · `2026-02-20`

- **[A multi-agent system for financial retrieval](https://openreview.net/forum?id=X86jxEIVtX)**
  - **ICML 2025** · OpenReview · `2026-02-11`

- **[Locomo-Plus: Beyond-Factual Cognitive Memory Evaluation Framework for LLM Agents](https://openreview.net/forum?id=QGJrLaES6h)**
  - *{'fullname': 'Yifei Li', 'username': ''}, {'fullname': 'Weidong Guo', 'username': ''}, {'fullname': 'Lingling Zhang', 'username': ''} et al.*
  - **ICML 2025** · OpenReview · `2026-01-01`
  - Long-term conversational memory is a core capability for LLM-baseddialogue systems, yet existing benchmarks and evaluation protocolsprimarily focus on surface-level factual recall.In realistic interactions, appropriate responses often depend onimplicit constraints such as user st…

- **[Conversational Agents: A Framework for Evaluation (CAFE) (Dagstuhl Perspectives Workshop 24352)](https://openreview.net/forum?id=rpLDo1d8oU)**
  - *{'fullname': 'Christine Bauer', 'username': '~Christine_Bauer1'}, {'fullname': 'Li Chen'}, {'fullname': 'Nicola Ferro'} et al.*
  - **ICML 2025** · OpenReview · `2025-12-19`
  - During the workshop, we deeply discussed what CONversational Information ACcess (CONIAC) is and its unique features, proposing a world model abstracting it, and defined the Conversational Agents Framework for Evaluation (CAFE) for the evaluation of CONIAC systems, consisting of s…

- **[Text to SQL in Agentics](https://openreview.net/forum?id=DcmJC1HLUk)**
  - **ICML 2025** · OpenReview · `2025-11-21`

- **[RAPTOR: Reasoned Agentic Portfolio Trading with Orchestrated Rebalancing](https://openreview.net/forum?id=ziuTkKhgT0)**
  - *Blake Almon, Matthew Caliboso, Alex Kim et al.*
  - **ICML 2025** · OpenReview · `2025-10-28`
  - We propose an institutional-style, multi-agent architecture for equity portfolio construction that couples a schema-constrained blackboard with structured debate and a Black-Litterman optimizer, enabling diversified, risk-aware allocations. The system is scalable, modular, and in…

- **[AgenticMath: Enhancing LLM Reasoning via Agentic-based Math Data Generation](https://arxiv.org/abs/2510.19361)**
  - *Xianyang Liu, Yilin Liu, Shuai Wang et al.*
  - **ICML 2025** · OpenReview · `2025-10-01`
  - The creation of high-quality datasets to improve Large Language Model (LLM) reasoning remains a significant challenge, as current methods often suffer from generating low-quality/incorrect answers and limited information richness from available data sources. To address this, we p…

- **[AgentRace: Benchmarking Efficiency in LLM Agent Frameworks](https://openreview.net/forum?id=eUuxWAQA5F)**
  - *Yanling Xu, bangwei zeng, Zeyu Qiu et al.*
  - **ICML 2025** · OpenReview · `2025-09-19`
  - Large Language Model (LLM) agents are rapidly gaining traction across domains such as intelligent assistants, programming aids, and autonomous decision systems. While existing benchmarks focus primarily on evaluating the effectiveness of LLM agents, such as task success rates and…

- **[AgenticIQA: An Agentic Framework for Adaptive and Interpretable Image Quality Assessment](https://openreview.net/forum?id=PZq5RtJDUK)**
  - *Hanwei Zhu, Yu TIAN, Keyan Ding et al.*
  - **ICML 2025** · OpenReview · `2025-09-18`
  - Image quality assessment (IQA) is inherently complex, as it reflects both the quantification and interpretation of perceptual quality rooted in the human visual system. Conventional approaches typically rely on fixed models to output scalar scores, limiting their adaptability to…

- **[AgenticMath: Enhancing LLM Reasoning via Agentic-based Math Data Generation](https://openreview.net/forum?id=2aA6YwZYOJ)**
  - *Xianyang Liu, Yilin LIU, Shuai Wang et al.*
  - **ICML 2025** · OpenReview · `2025-09-18`
  - The creation of high-quality datasets to improve Large Language Model (LLM) reasoning remains a significant challenge, as current methods often suffer from generating low-quality/incorrect answers and limited information richness from available data sources. To address this, we p…

- **[Multi-target Parallel Drug Discovery with Multi-agent Orchestration](https://openreview.net/forum?id=AhFsKmuaCb)**
  - *AI Agent, Fuad Al Abir, Sixue Zhang et al.*
  - **ICML 2025** · OpenReview · `2025-09-17`
  - The immense cost and high failure rates of traditional drug discovery necessitate a shift towards more systematic, automated approaches. While specialized AI tools have excelled at individual tasks, their integration into a cohesive, end-to-end discovery workflow remains a signif…

- **[Economic Confidentiality without Secrets: Making Intercepted LLM-Agent Communications Unusable](https://openreview.net/forum?id=sJbC5vtT2v)**
  - *Bolaji Makinde*
  - **ICML 2025** · OpenReview · `2025-09-16`
  - We study whether LLM agents can exchange useful information over a public channel without secrets (no keys, no TEEs) while making unauthorized decoding economically impractical. We formalize an “economic confidentiality” objective and design a stochastic “private language” ${L_r}…

- **[QuantAgent: Price-Driven Multi-Agent LLMs for High-Frequency Trading](https://openreview.net/forum?id=fdKmhFYcQv)**
  - *Fei Xiong, Xiang Zhang, Aosong Feng et al.*
  - **ICML 2025** · OpenReview · `2025-09-08`
  - Recent advances in Large Language Models (LLMs) have shown remarkable capabilities in financial reasoning and market understanding. Multi-agent LLM frameworks such as TradingAgent and FINMEM augment these models to long-horizon investment tasks by leveraging fundamental and senti…

- **[The Social Laboratory: A Psychometric Framework for Multi-Agent LLM Evaluation](https://openreview.net/forum?id=5Larp1U1Mq)**
  - *Zarreen Reza*
  - **ICML 2025** · OpenReview · `2025-09-05`
  - As Large Language Models (LLMs) transition from static tools to autonomous agents, traditional evaluation benchmarks that measure performance on downstream tasks are becoming insufficient. These methods fail to capture the emergent social and cognitive dynamics that arise when ag…

- **[Medical AI Consensus: A Multi-Agent Framework for  Radiology Report Generation and Evaluation](https://openreview.net/forum?id=BwvWrnPzfZ)**
  - *Ahmed Tamer El Boardy, Ghada Khoriba, Essam Rashed*
  - **ICML 2025** · OpenReview · `2025-09-05`
  - Automating radiology report generation poses a dual challenge: building clinically reliable systems and designing rigorous evaluation protocols. We introduce a multi-agent reinforcement learning framework that serves as both a benchmark and evaluation environment for multimodal c…

- **[A Protocol-Driven Platform for Agent-Agnostic Evaluation of LLM Agents](https://openreview.net/forum?id=G9YKfCddN3)**
  - *Cong Minh Tran, Issam Falih, Hatim CHAHDI et al.*
  - **ICML 2025** · OpenReview · `2025-09-05`
  - The fast growth of LLM-based agents has outpaced efforts to build solid evaluation standards, causing mismatched formats and idiosyncratic reporting that often makes fair comparisons challenging. To tackle this, we created a platform around a protocol-based setup that keeps evalu…

- **[How to Train Your LLM Web Agent: A Statistical Diagnosis](https://openreview.net/forum?id=HBx2K7SVYh)**
  - *Dheeraj Vattikonda, Santhoshi Ravichandran, Emiliano Penaloza et al.*
  - **ICML 2025** · OpenReview · `2025-09-03`
  - LLM-based web agents have recently made significant progress, but much of it has
occurred in closed-source systems—widening the gap with open-source alternatives.
Progress has been held back by two key challenges—first, a narrow focus on single-
step tasks that overlooks the comp…

- **[AsymPuzl: An Asymmetric Puzzle for multi-agent cooperation](https://openreview.net/forum?id=SXcJh8hoLz)**
  - *Xavier Cadet, Edward Koh, Peter Chin*
  - **ICML 2025** · OpenReview · `2025-09-03`
  - Large Language Model (LLM) agents are increasingly studied in multi-turn, multi-agent scenarios, yet most existing setups emphasize open-ended role-play rather than controlled evaluation.
We introduce AsymPuzl, a minimal but expressive two-agent puzzle environment designed to iso…

- **[Toward Community-Driven Agents for Machine Learning Engineering](https://openreview.net/forum?id=aKChEjaJpZ)**
  - *Sijie Li, Weiwei Sun, Shanda Li et al.*
  - **ICML 2025** · OpenReview · `2025-09-03`
  - Large language model-based machine learning (ML) agents have shown great promise in automating ML research.
However, existing agents typically operate in isolation on a given research problem, without engaging with the broader research community, where human researchers often gai…

- **[Reinforcing Multi-Turn Reasoning in LLM Agents via Turn-Level Reward Design and Credit Assignment](https://openreview.net/forum?id=drP7qVUnUt)**
  - *Quan Wei, Siliang Zeng, Chenliang Li et al.*
  - **ICML 2025** · OpenReview · `2025-09-02`
  - This paper investigates approaches to enhance the reasoning capabilities of Large Language Model (LLM) agents using Reinforcement Learning (RL).  Specifically, we focus on long-horizon multi-turn agent scenarios, which can be naturally modeled as Markov Decision Processes.  Altho…

- **[Orchestrator: Active Inference for Multi-Agent Systems in Long-Horizon Tasks](https://openreview.net/forum?id=21sPEvGUL2)**
  - *Lukas Beckenbauer, Johannes-Lucas Löwe, Ge Zheng et al.*
  - **ICML 2025** · OpenReview · `2025-09-02`
  - Complex, non-linear tasks challenge LLM-enhanced multi-agent systems (MAS) due to partial observability and suboptimal coordination. We propose Orchestrator, a novel MAS framework that leverages attention-inspired self-emergent coordination and reflective benchmarking to optimize…

- **[BrowserArena: Evaluating LLM Agents on Real-World Web Navigation Tasks](https://openreview.net/forum?id=yd3c3Xztgj)**
  - *Sagnik Anupam, Davis Brown, Shuo Li et al.*
  - **ICML 2025** · OpenReview · `2025-09-02`
  - LLM web agents now browse and take actions on the open web, yet current agent evaluations are constrained to sandboxed environments or artificial tasks. We introduce BrowserArena, a live open-web agent evaluation platform that collects user-submitted tasks, runs Arena-style head-…

- **[The Automated but Risky Game: Modeling Agent-to-Agent Negotiations and Transactions in Consumer Markets](https://openreview.net/forum?id=XZpIu68yW6)**
  - *Shenzhe Zhu, Jiao Sun, Yi Nian et al.*
  - **ICML 2025** · OpenReview · `2025-09-01`
  - AI agents are increasingly used in consumer-facing applications to assist with tasks such as product search, negotiation, and transaction execution. In this paper, we investigate a future setting where both consumers and merchants authorize AI agents to automate the negotiations…

- **[Multi-Turn LLM Systems for Diagnostic Decision-Making: Considerations, Biases, and Challenges](https://openreview.net/forum?id=It7AgR3A9H)**
  - *Benjamin Liu, Sejong Kim, Drona Thoka et al.*
  - **ICML 2025** · OpenReview · `2025-09-01`
  - This study investigates the systemic limitations and architectural design trade-offs of Large Language Model multi-agent systems (LLM-MAS) for clinical decision support, focusing on how agent collaboration and architectural choices influence reasoning in complex medical problems.…

- **[Offline Policy Evaluation of Multi-Turn LLM Health Coaching with Real Users](https://openreview.net/forum?id=BE00LfP4Dv)**
  - *Melik Ozolcer, Sang Won Bae*
  - **ICML 2025** · OpenReview · `2025-09-01`
  - We study a web-deployed, tool-augmented LLM health coach with real users. In a pilot with seven users (280 rated turns), offline policy evaluation (OPE) over factorized decision heads (Tool/Style) shows that a uniform heavy-tool policy raises average value on logs but harms speci…

- **[Traxgen: Ground-Truth Trajectory Generation for AI Agent Evaluation](https://openreview.net/forum?id=pERJAy5kI1)**
  - *Maria Emilia Mazzolenis, Ruirui Zhang*
  - **ICML 2025** · OpenReview · `2025-09-01`
  - As AI agents take on complex, goal-driven workflows, response-level evaluation becomes insufficient. Trajectory‐level evaluation offers deeper insight but typically relies on high‑quality reference trajectories that are costly to curate or prone to LLM noise. We introduce \texttt…

- **[Disclosure Audits for LLM Agents](https://openreview.net/forum?id=BV6QBwZkfK)**
  - *Saswat Das, Jameson Sandler, Ferdinando Fioretto*
  - **ICML 2025** · OpenReview · `2025-09-01`
  - LLM agents have begun to appear as personal assistants, customer service bots, and clinical aides. While these applications deliver substantial operational benefits, they also require continuous access to sensitive data, which increases the likelihood of unauthorized disclosures.…

- **[Multi-Agent-as-Judge: Aligning LLM-Agent-Based Automated Evaluation with Multi-Dimensional Human Evaluation](https://openreview.net/forum?id=7AetgL7eVL)**
  - *Jiaju Chen, Yuxuan Lu, Xiaojie Wang et al.*
  - **ICML 2025** · OpenReview · `2025-08-31`
  - Nearly all human work is collaborative; thus, the evaluation of real-world NLP applications often requires multiple dimensions that align with diverse human perspectives. As real human evaluator resources are often scarce and costly, the emerging “LLM-as-a-judge” paradigm sheds l…

- **[RAFFLES: Reasoning-based Attribution of Faults for LLM Systems](https://openreview.net/forum?id=0oxelK4W6c)**
  - *Chenyang Zhu, Spencer Hong, Jingyu Wu et al.*
  - **ICML 2025** · OpenReview · `2025-08-29`
  - We have reached a critical roadblock in the development and enhancement of long-horizon, multi-component LLM agentic systems: it is incredibly tricky to identify where these systems breakdown and why. Evaluation capabilities that currently exist today (e.g., single pass LLM-as-a-…

- **[Improved Multi-Agent Collaboration with Multi-Turn Reinforcement Learning](https://openreview.net/forum?id=WYfzRJgWbO)**
  - *Shuo Liu, Tianle Chen, Christopher Amato*
  - **ICML 2025** · OpenReview · `2025-08-22`
  - A large amount of work has been done in Multi-Agent Systems (MAS) for modeling and solving problems with multiple interacting agents.  However, most LLMs are pretrained independently and not specifically optimized for coordination. Existing LLM fine-tuning frameworks rely on indi…

- **[CORE: Measuring Multi-Agent LLM Interaction Quality under Game-Theoretic Pressures](https://openreview.net/forum?id=cArAB6Sj5X)**
  - *Punya Syon Pandey, Yongjin Yang, Jiarui Liu et al.*
  - **ICML 2025** · OpenReview · `2025-08-17`
  - Game-theoretic interactions between agents with Large Language Models (LLMs) have revealed many emergent capabilities, yet the linguistic diversity of these interactions has not been sufficiently quantified. In this paper, we present the Conversational Robustness Evaluation Score…

- **[Scalability of LLM-Based Multi-Agent Systems for Scientific Code Generation: A Preliminary Study](https://openreview.net/forum?id=h8KFX5HM3N)**
  - *Yuru Wang, Kaiyan Zhang, Kai Tian et al.*
  - **ICML 2025** · OpenReview · `2025-08-16`
  - Recent studies indicate that LLM-based Multi-Agent Systems (MAS) encounter scalability challenges in complex mathematical problem-solving or coding tasks, exhibiting issues such as inconsistent role adherence and ineffective inter-agent communication. Moreover, the performance ad…

- **[Agentic Design Review System](https://arxiv.org/abs/2508.10745)**
  - *Sayan Nag, K. J. Joseph, Koustava Goswami et al.*
  - **ICML 2025** · OpenReview · `2025-08-01`
  - Evaluating graphic designs involves assessing it from multiple facets like alignment, composition, aesthetics and color choices. Evaluating designs in a holistic way involves aggregating feedback from individual expert reviewers. Towards this, we propose an Agentic Design Review…

- **[TradingGroup: A Multi-Agent Trading System with Self-Reflection and Data-Synthesis](https://arxiv.org/abs/2508.17565)**
  - *Feng Tian, Flora D. Salim, Hao Xue*
  - **ICML 2025** · OpenReview · `2025-08-01`
  - Recent advancements in large language models (LLMs) have enabled powerful agent-based applications in finance, particularly for sentiment analysis, financial report comprehension, and stock forecasting. However, existing systems often lack inter-agent coordination, structured sel…

- **[Establishing Best Practices in Building Rigorous Agentic Benchmarks](https://openreview.net/forum?id=E58HNCqoaA)**
  - *Yuxuan Zhu, Tengjun Jin, Yada Pruksachatkun et al.*
  - **ICML 2025** · OpenReview · `2025-05-01`
  - Benchmarks are essential for quantitatively tracking progress in AI. As AI agents become increasingly capable, researchers and practitioners have introduced agentic benchmarks to evaluate agents on complex, real-world tasks. These benchmarks typically measure agent capabilities b…

- **[Tool-as-Interface: Learning Robot Policies from Observing Human Tool Use](https://openreview.net/forum?id=Sda6LcPcdB)**
  - *Haonan Chen, Cheng Zhu, Yunzhu Li et al.*
  - **ICML 2025** · OpenReview · `2025-03-30`
  - Tool use is essential for enabling robots to perform complex real-world tasks, but learning such skills requires extensive datasets. While teleoperation is widely used, it is slow, delay-sensitive, and poorly suited for dynamic tasks. In contrast, human videos provide a natural w…

- **[AIOS: LLM Agent Operating System](https://openreview.net/forum?id=L4HHkCDz2x)**
  - *Kai Mei, Xi Zhu, Wujiang Xu et al.*
  - **ICML 2025** · OpenReview · `2025-03-19`
  - LLM-based intelligent agents face significant deployment challenges, particularly related to resource management. Allowing unrestricted access to LLM or tool resources can lead to inefficient or even potentially harmful resource allocation and utilization for agents. 
Furthermore…

- **[Conversational Agents: A Framework for Evaluation (CAFE)](https://openreview.net/forum?id=s4QQ6uxQcx)**
  - *{'fullname': 'Christine Bauer', 'username': '~Christine_Bauer1'}, {'fullname': 'Li Chen'}, {'fullname': 'Nicola Ferro'} et al.*
  - **ICML 2025** · OpenReview · `2025-03-19`
  - This report documents the program and the outcomes of the Dagstuhl Perspectives Workshop 24352, "Conversational Agents: A Framework for Evaluation (CAFE)", which brought together 22 distinguished researchers and practitioners from 12 countries. In this workshop, a new framework f…

- **[AgenticHypothesis: A Survey on Hypothesis Generation Using LLM Systems](https://openreview.net/forum?id=UeeyfR4CUg)**
  - *Adib Bazgir, Rama chandra Praneeth Madugula, Yuwen Zhang*
  - **ICML 2025** · OpenReview · `2025-02-10`
  - Hypothesis generation is a cornerstone of scientific discovery, enabling researchers to formulate testable ideas that drive innovation and progress. Although traditional methods have proven effective, they are often constrained by cognitive biases, information overload, and time…

- **[agenticMSA: Agentic Multimodal Sentiment Analysis with Task-Specific and Large Language Model Collaboration](https://openreview.net/forum?id=ATwJ8MWnth)**
  - **ICML 2025** · OpenReview · `2025-02-10`
  - Multimodal Sentiment Analysis (MSA) faces challenges due to inconsistencies between modalities, such as conflicting sentiment cues from visual, audio, and text data. These modality conflicts make it difficult for previous task-specific samll-scale models to accurately predict sen…

- **[Performant LLM Agentic Framework for Conversational AI](https://openreview.net/forum?id=JDXB6nvH9x)**
  - *Alex Casella, Wayne Wang*
  - **ICML 2025** · OpenReview · `2025-01-22`
  - The rise of Agentic applications and automation in the Voice AI industry has led to an increased reliance on Large Language Models (LLMs) to navigate graph-based logic workflows composed of nodes and edges. However, existing methods face challenges such as alignment errors in com…

- **[Social Agentics](https://openreview.net/forum?id=yzWu4VvAXE)**
  - *{'fullname': 'Matt Ratto', 'username': '~Matt_Ratto1'}, {'fullname': 'Anastasia Kuzminykh', 'username': ''}, {'fullname': 'Shion Guha', 'username': ''} et al.*
  - **ICML 2025** · OpenReview · `2025-01-01`
  - Agentic AI is being heralded as the next step in the development of AI systems. Agentics, complex ensembles of different machine learning, data processing, and generative AI models, can provide new autonomous and proactive decision-making capabilities to organizations, participat…

- **[Trading Confidence: Comprehensive Uncertainty Estimation in Algorithmic Trading](https://openreview.net/forum?id=IWDsycHMSP)**
  - *Lin Li, Li Rong Wang, Hsuan Fu et al.*
  - **ICML 2025** · OpenReview · `2025-01-01`
  - Description Reinforcement Learning (RL) has emerged as a powerful approach in financial trading, enabling agents to learn optimal strategies through direct market interaction. However, financial markets are highly uncertain, with price fluctuations driven by stochastic volatility…

- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://openreview.net/forum?id=4QPrXwMQt1)**
  - *Yijia Xiao, Edward Sun, Di Luo et al.*
  - **ICML 2025** · OpenReview · `2024-12-02`
  - Significant progress has been made in automated problem-solving using societies of agents powered by large language models (LLMs). In finance, efforts have largely focused on single-agent systems handling specific tasks or multi-agent frameworks independently gathering data. Howe…

- **[An Intelligent Agentic System for Complex Image Restoration Problems](https://openreview.net/forum?id=3RLxccFPHz)**
  - *Kaiwen Zhu, Jinjin Gu, Zhiyuan You et al.*
  - **ICML 2025** · OpenReview · `2024-09-26`
  - Real-world image restoration (IR) is inherently complex and often requires combining multiple specialized models to address diverse degradations. Inspired by human problem-solving, we propose AgenticIR, an agentic system that mimics the human approach to image processing by follo…

- **[FinMem: A Performance-Enhanced LLM Trading Agent with Layered Memory and Character Design](https://openreview.net/forum?id=sstfVOwbiG)**
  - *Haohang Li, Yangyang Yu, Zhi Chen et al.*
  - **ICML 2025** · OpenReview · `2024-02-03`
  - Recent advancements in Large Language Models (LLMs) have exhibited notable efficacy in natural language processing (NLP) tasks across diverse domains. Their prowess in integrating extensive knowledge has fueled interest in developing LLM-based autonomous agents. Furthermore, in t…

- **[An Intelligent Agentic System for Complex Image Restoration Problems](https://arxiv.org/abs/2410.17809)**
  - *Kaiwen Zhu, Jinjin Gu, Zhiyuan You et al.*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - Real-world image restoration (IR) is inherently complex and often requires combining multiple specialized models to address diverse degradations. Inspired by human problem-solving, we propose AgenticIR, an agentic system that mimics the human approach to image processing by follo…

- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://arxiv.org/abs/2412.20138)**
  - *Yijia Xiao, Edward Sun, Di Luo et al.*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - Significant progress has been made in automated problem-solving using societies of agents powered by large language models (LLMs). In finance, efforts have largely focused on single-agent systems handling specific tasks or multi-agent frameworks independently gathering data. Howe…

- **[ChEF: A Comprehensive Evaluation Framework for Standardized Assessment of Multimodal Large Language Models](https://openreview.net/forum?id=ClqyY6Bvb7)**
  - *Zhelun Shi, Zhipin Wang, Hongxing Fan et al.*
  - **ICML 2025** · OpenReview · `2023-09-15`
  - Multimodal Large Language Models (MLLMs) have shown impressive abilities in interacting with visual content with myriad potential downstream tasks. However, even though a list of benchmarks has been proposed, the capabilities and limitations of MLLMs are still not comprehensively…

- **[Cryptocurrency Trading Agent Using Deep Reinforcement Learning](https://openreview.net/forum?id=XW3tnMhPFu)**
  - *Uwais Suliman, Terence L. van Zyl, Andrew Paskaramoorthy*
  - **ICML 2025** · OpenReview · `2022-01-01`
  - Cryptocurrencies are peer-to-peer digital assets monitored and organised by a blockchain network. Price prediction has been a significant focus point with various machine learning algorithms, especially concerning cryptocurrency. This work addresses the challenge faced by traders…

- **[Trading Agents](https://openreview.net/forum?id=8QTqyKAeeN)**
  - *Michael P. Wellman*
  - **ICML 2025** · OpenReview · `2011-01-01`
  - Automated trading in electronic markets is one of the most common and consequential applications of autonomous software agents.

- **[MAS-GPT: Training LLMs to Build LLM-based Multi-Agent Systems](https://arxiv.org/abs/2503.03686)**
  - *Rui Ye, Shuo Tang, Rui Ge et al.*
  - **ICML 2025** · `2025-03-05`
  - LLM-based multi-agent systems (MAS) have shown significant potential in tackling diverse tasks. However, to design effective MAS, existing approaches heavily rely on manual configurations or multiple calls of advanced LLMs, resulting in inadaptability and high inference costs. In…

- **[MedRAX: Medical Reasoning Agent for Chest X-ray](https://arxiv.org/abs/2502.02673)**
  - *Adibvafa Fallahpour, Jun Ma, Alif Munim et al.*
  - **ICML 2025** · `2025-02-04`
  - Chest X-rays (CXRs) play an integral role in driving critical decisions in disease management and patient care. While recent innovations have led to specialized models for various CXR interpretation tasks, these solutions often operate in isolation, limiting their practical utili…

- **[OrcaLoca: An LLM Agent Framework for Software Issue Localization](https://arxiv.org/abs/2502.00350)**
  - *Zhong-Ming Yu, He-Jia Zhang, Yu-Jie Zhao et al.*
  - **ICML 2025** · `2025-02-01`
  - Recent developments in Large Language Model (LLM) agents are revolutionizing Autonomous Software Engineering (ASE), enabling automated coding, problem fixes, and feature improvements. However, localization -- precisely identifying software problems by navigating to relevant code…

- **[RepoAudit: An Autonomous LLM-Agent for Repository-Level Code Auditing](https://arxiv.org/abs/2501.18160)**
  - *Jin-Yao Guo, Cheng-Peng Wang, Xiang-Zhe Xu et al.*
  - **ICML 2025** · `2025-01-30`
  - Code auditing is the process of reviewing code with the aim of identifying bugs. Large Language Models (LLMs) have demonstrated promising capabilities for this task without requiring compilation, while also supporting user-friendly customization. However, auditing a code reposito…


### ICLR

- **[MCP-SafetyBench: A Benchmark for Safety Evaluation of Large Language Models with Real-World MCP Servers](https://arxiv.org/abs/2512.15163)**
  - *Xuan Zong, Zhiqi Shen, Lei Wang et al.*
  - **ICLR 2025** · `2025-12-17`
  - Large language models (LLMs) are evolving into agentic systems that reason, plan, and operate external tools. The Model Context Protocol (MCP) is a key enabler of this transition, offering a standardized interface for connecting LLMs with heterogeneous tools and services. Yet MCP…

- **[RedCodeAgent: Automatic Red-teaming Agent against Diverse Code Agents](https://arxiv.org/abs/2510.02609)**
  - *Cheng-Quan Guo, Chulin Xie, Yu Yang et al.*
  - **ICLR 2025** · `2025-10-02`
  - Code agents have gained widespread adoption due to their strong code generation capabilities and integration with code interpreters, enabling dynamic execution, debugging, and interactive programming capabilities. While these advancements have streamlined complex workflows, they…

- **[MME-Emotion: A Holistic Evaluation Benchmark for Emotional Intelligence in Multimodal Large Language Models](https://arxiv.org/abs/2508.09210)**
  - *Fan Zhang, Ze-Bang Cheng, Chong Deng et al.*
  - **ICLR 2025** · `2025-08-11`
  - Recent advances in multimodal large language models (MLLMs) have catalyzed transformative progress in affective computing, enabling models to exhibit emergent emotional intelligence. Despite substantial methodological progress, current emotional benchmarks remain limited, as it i…

- **[OpenAgentSafety: A Comprehensive Framework for Evaluating Real-World AI Agent Safety](https://arxiv.org/abs/2507.06134)**
  - *Sanidhya Vijayvargiya, Aditya Bharat Soni, Xuhui Zhou et al.*
  - **ICLR 2025** · `2025-07-08`
  - Recent advances in AI agents capable of solving complex, everyday tasks, from scheduling to customer service, have enabled deployment in real-world settings, but their possibilities for unsafe behavior demands rigorous evaluation. While prior benchmarks have attempted to assess a…

- **[Paper2Code: Automating Code Generation from Scientific Papers in Machine Learning](https://arxiv.org/abs/2504.17192)**
  - *Minju Seo, Jinheon Baek, Seongyun Lee et al.*
  - **ICLR 2025** · `2025-04-24`
  - Despite the rapid growth of machine learning research, corresponding code implementations are often unavailable, making it slow and labor-intensive for researchers to reproduce results and build upon prior work. In the meantime, recent Large Language Models (LLMs) excel at unders…

- **[SocialJax: An Evaluation Suite for Multi-agent Reinforcement Learning in Sequential Social Dilemmas](https://arxiv.org/abs/2503.14576)**
  - *Zi-Hao Guo, Shu-Qing Shi, Richard Willis et al.*
  - **ICLR 2025** · `2025-03-18`
  - Sequential social dilemmas pose a significant challenge in the field of multi-agent reinforcement learning (MARL), requiring environments that accurately reflect the tension between individual and collective interests. Previous benchmarks and environments, such as Melting Pot, pr…


### CVPR

- **[CodeV: Code with Images for Faithful Visual Reasoning via Tool-Aware Policy Optimization](https://arxiv.org/abs/2511.19661)**
  - *Xinhai Hou, Shao-Yuan Xu, Manan Biyani et al.*
  - **CVPR 2025** · `2025-11-24`
  - Agentic vision-language models are increasingly trained to"think with images"by calling image operations. However, we show that high final-answer accuracy often hides unfaithful visual reasoning: models may invoke tools on irrelevant regions or ignore tool outputs entirely, yet s…


### KDD

- **[Agent-Diff: Benchmarking LLM Agents on Enterprise API Tasks via Code Execution with State-Diff-Based Evaluation](https://arxiv.org/abs/2602.11224)**
  - *Hubert M. Pysklo, Artem Zhuravel, Patrick Watson*
  - **KDD 2026** · `2026-02-11`
  - We present Agent-Diff, a novel benchmarking framework for evaluating agentic Large Language Models (LLMs) on real-world productivity software API tasks via code execution. Agentic LLM performance varies due to differences in models, external tool access, prompt structures, and ag…


### ACL

- **[Who Guards the Guard? Measuring and Enforcing Execution Integrity of AI Coding-Agent Security Controls](https://arxiv.org/abs/2612.22175v1)**
  - *Xinhua Xiao*
  - **ACL** · `2026-12-14`
  - A guard can deny a coding agent's tool call after making an unauthorized change. The host can honor the denial while the change persists.   The Agent Enforcement Integrity Framework (AEIF) evaluates guard effects, host mediation, and tool effects per invocation. An evaluator's ma…

- **[A Specification-Driven Framework for AI-Assisted Legacy Software Modernization: Understand, Modernize, Validate](https://arxiv.org/abs/2612.22166v1)**
  - *Enkhzol Dovdon, Marc Hutten, Cor Stienstra et al.*
  - **ACL** · `2026-12-14`
  - AI coding agents can multiply the coding activity without comparable gains in the shipped software. Legacy modernization compounds this challenge: teams must recover institutional knowledge and establish which behaviors to preserve before they can trust a replacement. We present…

- **[ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems](https://arxiv.org/abs/2612.22093v1)**
  - *Chen Song, Jing Li, Tao Xie*
  - **ACL** · `2026-12-14`
  - A delegated multi-agent workflow can drift from a user's request even when every downstream output appears reasonable in its immediate context. We study this root-conditioned failure and introduce Execution Lineage Governance (ELG), a monitoring framework built around observable…

- **[InfraMaint: Can Coding Agents Maintain Low-Resource AI Infrastructure?](https://arxiv.org/abs/2612.20437v1)**
  - *Jiawei Liu, Can Chen, Zhuo Li et al.*
  - **ACL** · `2026-12-13`
  - Coding agents have progressed rapidly on GPU-based AI infrastructure, yet their effectiveness on low-resource accelerators such as NPUs remains unclear. Existing benchmarks mostly evaluate isolated kernels or mature GPU repositories, leaving real-world maintenance on these platfo…

- **[$α$-Smith: Workflow-Level Fuzzing for Agent Frameworks](https://arxiv.org/abs/2612.20320v1)**
  - *Yifan Xiong, Hongyuan Liang, Zhenpeng Chen et al.*
  - **ACL** · `2026-12-13`
  - Agent applications are built on top of agent frameworks, which provide reusable APIs as building blocks. Developers typically design an agent workflow, a high-level blueprint of the application logic, and implement it as an executable agent application by composing framework APIs…

- **[Debate, Distill, Deploy: LLM-Generated Product Titles in Web-Scale E-Commerce Advertising](https://arxiv.org/abs/2612.19625v1)**
  - *Pradyumna Narayana, Raghav Lagisetty, Nathakorn Nophakunvijai et al.*
  - **ACL** · `2026-12-12`
  - Large language models (LLMs) can tailor Product Listing Ad (PLA) titles to surface catalog attributes relevant to a shopper's query, yet running an LLM inside a live ad auction violates strict latency and compute budgets. We present AI Retail Ads (AIRA), a deployed system that ge…

- **[Convergence Dynamics of LLM-Augmented Reinforcement Learning](https://arxiv.org/abs/2612.19654v1)**
  - *Christophe D. Hounwanou, John Emeka Eze, Yaé U. Gaba*
  - **ACL** · `2026-12-12`
  - Hybrid agents that pair a large language model (LLM) planner with a reinforcement learning (RL) controller can be formalized as a Goal-Augmented MDP (GA-MDP). In companion work we showed that using the LLM's per-state progress score as a bounded potential preserves the set of opt…

- **[ParaCodex: A Profiling-Guided Autonomous Coding Agent for Reliable Parallel Code Generation and Translation](https://arxiv.org/abs/2601.04327)**
  - *Erel Kaplan, Tomer Bitan, Lian Ghrayeb et al.*
  - **ACL 2026** · `2026-01-07`
  - Parallel programming is central to HPC and AI, but producing code that is correct and fast remains challenging, especially for OpenMP GPU offload, where data movement and tuning dominate. Autonomous coding agents can compile, test, and profile on target hardware, but outputs are…

- **[SecureWebArena: A Holistic Security Evaluation Benchmark for LVLM-based Web Agents](https://arxiv.org/abs/2510.10073)**
  - *Zong-Hao Ying, Yang-Guang Shao, Jian-Le Gan et al.*
  - **ACL 2025** · `2025-10-11`
  - Large vision-language model (LVLM)-based web agents are emerging as powerful tools for automating complex online tasks. However, when deployed in real-world environments, they face serious security risks, motivating the design of security evaluation benchmarks. Existing benchmark…

- **[DocAgent: A Multi-Agent System for Automated Code Documentation Generation](https://arxiv.org/abs/2504.08725)**
  - *Dayu Yang, Antoine Simoulin, Xin Qian et al.*
  - **ACL 2025** · `2025-04-11`
  - High-quality code documentation is crucial for software development especially in the era of AI. However, generating it automatically using Large Language Models (LLMs) remains challenging, as existing approaches often produce incomplete, unhelpful, or factually incorrect outputs…

- **[METAL: A Multi-Agent Framework for Chart Generation with Test-Time Scaling](https://arxiv.org/abs/2502.17651)**
  - *Bing-Xuan Li, Yi-Wei Wang, Jiu-Xiang Gu et al.*
  - **ACL 2025** · `2025-02-24`
  - Chart generation aims to generate code to produce charts satisfying the desired visual properties, e.g., texts, layout, color, and type. It has great potential to empower the automatic professional report generation in financial analysis, research presentation, education, and hea…

- **[LLM Agents Making Agent Tools](https://arxiv.org/abs/2502.11705)**
  - *G. Wölflein, D. Ferber, D. Truhn et al.*
  - **ACL 2025** · `2025-02-17`
  - Tool use has turned large language models (LLMs) into powerful agents that can perform complex multi-step tasks by dynamically utilising external software components. However, these tools must be implemented in advance by human developers, hindering the applicability of LLM agent…

- **[G-Safeguard: A Topology-Guided Security Lens and Treatment on LLM-based Multi-agent Systems](https://arxiv.org/abs/2502.11127)**
  - *Shilong Wang, Gui-Min Zhang, Miao Yu et al.*
  - **ACL 2025** · `2025-02-16`
  - Large Language Model (LLM)-based Multi-agent Systems (MAS) have demonstrated remarkable capabilities in various complex tasks, ranging from collaborative problem-solving to autonomous decision-making. However, as these systems become increasingly integrated into critical applicat…

- **[nvAgent: Automated Data Visualization from Natural Language via Collaborative Agent Workflow](https://arxiv.org/abs/2502.05036)**
  - *Geliang Ouyang, Jing-Ya Chen, Zhihe Nie et al.*
  - **ACL 2025** · `2025-02-07`
  - Natural Language to Visualization (NL2Vis) seeks to convert natural-language descriptions into visual representations of given tables, empowering users to derive insights from large-scale data. Recent advancements in Large Language Models (LLMs) show promise in automating code ge…

- **[Qwen2.5-xCoder: Multi-Agent Collaboration for Multilingual Code Instruction Tuning](https://aclanthology.org/2025.acl-long.642.pdf)**
  - *Jian Yang, Wei Zhang, Yi-Bo Miao et al.*
  - **ACL 2025**
  - ,


### EMNLP

- **[Code Like Humans: A Multi-Agent Solution for Medical Coding](https://arxiv.org/abs/2509.05378)**
  - *Andreas Geert Motzfeldt, Joakim Edin, Casper L. Christensen et al.*
  - **EMNLP 2025** · `2025-09-04`
  - In medical coding, experts map unstructured clinical notes to alphanumeric codes for diagnoses and procedures. We introduce Code Like Humans: a new agentic framework for medical coding with large language models. It implements official coding guidelines for human experts, and it…

- **[ScreenCoder: Advancing Visual-to-Code Generation for Front-End Automation via Modular Multimodal Agents](https://arxiv.org/abs/2507.22827)**
  - *Yi-Lei Jiang, Yaozhi Zheng, Yuxuan Wan et al.*
  - **EMNLP 2025** · `2025-07-30`
  - Automating the transformation of user interface (UI) designs into front-end code holds significant promise for accelerating software development and democratizing design workflows. While multimodal large language models (MLLMs) can translate images to code, they often fail on com…

- **[Agent Laboratory: Using LLM Agents as Research Assistants](https://arxiv.org/abs/2501.04227)**
  - *Samuel Schmidgall, Yu-Sheng Su, Ze Wang et al.*
  - **EMNLP 2025** · `2025-01-08`
  - Historically, scientific discovery has been a lengthy and costly process, demanding substantial time and resources from initial conception to final results. To accelerate scientific discovery, reduce research costs, and improve research quality, we introduce Agent Laboratory, an…


### NAACL

- **[CODESIM: Multi-Agent Code Generation and Problem Solving through Simulation-Driven Planning and Debugging](https://arxiv.org/abs/2502.05664)**
  - *Md. Ashraful Islam, Mohammed Eunus Ali, Md. Rizwan Parvez*
  - **NAACL 2025** · `2025-02-08`
  - Large Language Models (LLMs) have made significant strides in code generation and problem solving. Current approaches employ external tool-based iterative debuggers that use compiler or other tool-based runtime feedback to refine coarse programs generated by various methods. Howe…


### Other / arXiv

- **[MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models](https://arxiv.org/abs/2612.20369)**
  - *Dengzhe Hou, Kazunori D Yamada*
  - 🤗 Featured · `2026-12-13`
  - Foundation models often fail on domain invariants such as molecular chirality, and fine-tuning on scarce data risks forgetting. We introduce Model-Space Programming (MSP), a zero-gradient repair paradigm that extends Weight-Space Programming so that a single patch can jointly mod…

- **[Self-Shot In-Context Learning for Robot-Use Agents](https://arxiv.org/abs/2612.20074)**
  - *Qihao Zhao, Zeyang Guan, Yangyu Huang et al.*
  - 🤗 Featured · `2026-12-12`
  - General-purpose foundation models can act as robot-use agents that control robots through in-context demonstrations without task-specific training. However, expert demonstrations must be collected for each task and robot, limiting their use when such data are unavailable. We prop…

- **[Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models](https://arxiv.org/abs/2612.20272)**
  - *Dan Haramati, Chandradithya S Jonnalagadda, Akhil Bagaria et al.*
  - 🤗 Featured · `2026-12-12`
  - World Models enable counterfactual reasoning and planning but struggle in long horizon tasks because prediction errors compound over the horizon. Temporal abstraction can mitigate these errors by simply requiring fewer consecutive predictions for a given horizon. We propose a Tem…

- **[CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks](https://arxiv.org/abs/2612.18192)**
  - *Kaichen He, Siyuan Cao, Zihao Wang et al.*
  - 🤗 Featured · `2026-12-11`

- **[Nex N3-266B-Base Technical Report: Scaling Human Supervision to the Full Pre-training Corpus](https://arxiv.org/abs/2612.19608)**
  - *Kangjie Bao, Xiaojie Cai, Xintong Cai et al.*
  - 🤗 · `2026-12-12`
  - We present N3-266B-Base, a pre-trained mixture-of-experts (MoE) model with 266B total and 13B active parameters, trained from scratch on 15.8T tokens in two months. Human supervision of pre-training data has so far been limited to filters and spot checks. We instead build it into…

- **[PLAMI: Efficient Robot Agents for Long-Horizon Manipulation](https://arxiv.org/abs/2612.19034)**
  - *Sara Pieri, Paul Pacaud, Josef Sivic et al.*
  - 🤗 · `2026-12-11`

- **[Containing Rogue AI Swarms with Defender Agents](https://arxiv.org/abs/2612.18956)**
  - *Reworr, Sree Sharvesh, Sid Black et al.*
  - 🤗 · `2026-12-11`

- **[Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces](https://arxiv.org/abs/2612.18627)**
  - *Yixian Zhang, Yi Nie, Zuojun Li et al.*
  - 🤗 · `2026-12-11`

- **[ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution](https://arxiv.org/abs/2612.18323)**
  - *Teng Wang, Qiqiang Lin, Hongjiang Chen et al.*
  - 🤗 · `2026-12-11`

- **[CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information](https://arxiv.org/abs/2612.18226)**
  - *Qing Zong, Yue Guo, Zecong Tang et al.*
  - 🤗 · `2026-12-11`

- **[CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery](https://arxiv.org/abs/2612.18102)**
  - *Yiyang Chen, Longfei Chen, Junjie Li et al.*
  - 🤗 · `2026-12-11`

- **[Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents](https://arxiv.org/abs/2612.22220v1)**
  - *Yan Wang, Guo Chen, Yijun Lu et al.*
  - `2026-12-14`
  - An agent may realize that an observation matters only after it has disappeared from context. We introduce Endless-Context-Manager, a DeepSeek Harness (DSH) plugin that delegates memory management to a long-lived subagent. While the main agent works, the Context Manager records fi…

- **[COHPB: Blocking Hallucination Propagation via Counterfactual-Guided Attention Interventions in Multimodal Large Language Models](https://arxiv.org/abs/2612.22157v1)**
  - *Juncong Xiang, Qingmei Tang, Xiulei Wang et al.*
  - `2026-12-14`
  - Long-form multimodal generation can drift from visual evidence once an unsupported premise enters the context and later tokens elaborate on it. This propagation is consequential in detailed captions, accessibility descriptions, and agentic pipelines, where generated text becomes…

- **[AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems](https://arxiv.org/abs/2612.22073v1)**
  - *Donghwa Kang, Mingyu Jun, Doohyun Kim et al.*
  - `2026-12-14`
  - Large language model (LLM)-based multi-agent systems (MAS) achieve high accuracy by assembling agents with diverse roles, much as humans collaborate. However, overly fine-grained roles cause agents to behave inefficiently, and token usage grows disproportionately relative to the…

- **[A Lifecycle Assurance Framework for Agentic Software with a Formally Analysed Decommissioning Phase](https://arxiv.org/abs/2612.22059v1)**
  - *Ana Chachua, Mohamed Chahine Ghanem, Ramzi Djemai et al.*
  - `2026-12-14`
  - An agentic AI system accumulates credentials, tool bindings, memory, learned policy state and peer trust, any of which can outlive the agent and be reused by an adversary after declared retirement. We study what an operator can demonstrate and an auditor check at specific points…

- **[When to Remember: Working-Set Scheduling for Agentic RL Rollouts](https://arxiv.org/abs/2612.22039v1)**
  - *Tianqi Xu, Yi Cao, Lu Lv et al.*
  - `2026-12-14`
  - Agentic reinforcement learning (RL) requires efficient rollout generation across multi-turn model and tool interactions. Synchronous rollouts advance a fixed batch of trajectories whose mean context length generally grows as execution progresses. Early in a rollout, admitting mor…

- **[ExperienceCompiler: Grounding Agent Experience in Verified Instances](https://arxiv.org/abs/2612.22033v1)**
  - *Hongjun Xu, Jiaxin Bai*
  - `2026-12-14`
  - Agents that solve recurring tasks in stateful environments reuse past work as text rules, retrieved trajectories, or synthesized functions, but a reusable item is rarely kept linked to the executions it came from. Without that link, gains are hard to attribute, revisions break ea…

- **[Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents](https://arxiv.org/abs/2612.22025v1)**
  - *Nanbeige Lab, :, Chen Yang et al.*
  - `2026-12-14`
  - We present Nanbeige4.3-3B, a compact model built on a Looped Transformer architecture with only 3B non-embedding parameters that delivers strong agentic and reasoning capabilities. Building on Nanbeige4.2-3B, we use Nanbeige4.3-33B as the teacher to strengthen the compact model's…

- **[A World-modelling Account of Long-term Theory of Mind in Humans and Machines](https://arxiv.org/abs/2612.22006v1)**
  - *Zhengqi Wang, Hao Liu, Shanshan You et al.*
  - `2026-12-14`
  - Social coordination depends on tracking what others learn about the world and about one another. How accumulated social experience supports accurate and efficient judgements about other minds remains unclear. Here we investigate long-term theory of mind in people and language mod…

- **[dMRI-Agent: An LLM-Driven Intelligent Agent for Automating Computational Diffusion MRI Workflows](https://arxiv.org/abs/2612.22002v1)**
  - *Wei Zhang, Chengjin Li, Guanlin Huang et al.*
  - `2026-12-14`
  - Diffusion MRI (dMRI) is essential for characterizing white-matter connectivity and brain tissue microstructure, supporting a wide range of neuroscientific and clinical investigations. However, dMRI analysis involves complex computational workflows spanning data preprocessing, tis…

- **[Rescuing Zero-Gradient Groups in Agent Reinforcement Learning through Execution-Certified Hindsight Relabeling](https://arxiv.org/abs/2612.22000v1)**
  - *Xiaotang Shang, Hongbo Wang, Yuanhao Li et al.*
  - `2026-12-14`
  - In reinforcement learning for software-engineering agents, much of the cost produces no learning signal. Each repository-level rollout takes minutes of sandboxed execution, 60% to 80% fail under binary rewards, and under group-relative policy optimization a task whose rollouts al…

- **[A Second Opinion for Memory: Label-Free Error Stratification and Selective Repair for Long-Term Conversational Agents](https://arxiv.org/abs/2612.21999v1)**
  - *Xiaotang Shang, Hongbo Wang, Yuanhao Li et al.*
  - `2026-12-14`
  - Long-term conversational agents answer from external memory through a single retrieve-and-generate pass that can fail silently. On LoCoMo, a structured-memory baseline matching full-context accuracy still answers over a quarter of questions incorrectly, while common introspective…

- **[SWE-Quant: Benchmarking Coding Agents on Real-World Quantitative Finance Tasks](https://arxiv.org/abs/2612.21946v1)**
  - *Yifei Li, Zhehao Yin, Jie Yan et al.*
  - `2026-12-14`
  - As autonomous coding agents achieve strong performance in general software engineering, they are increasingly adopted across quantitative research and trading systems. Unlike general software bugs that surface as explicit crashes, quantitative defects often fail silently: code ex…

- **[IterSim: Rethinking Training Simulation in the Agent Era](https://arxiv.org/abs/2612.21875v1)**
  - *Yanru Li, Ting Sun, Xiaojie Huang et al.*
  - `2026-12-14`
  - In large-scale LLM training, every bit of GPU performance matters. Achieving high training performance increasingly requires labor-intensive optimizations at the kernel level. Coding agents are beginning to automate this process, but require frequent and inexpensive performance f…

- **[Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding](https://arxiv.org/abs/2612.21852v1)**
  - *Jiajun Pan, Qi Zhu, Xiaoling Gu et al.*
  - `2026-12-14`
  - Multimodal Document Understanding (MDU) requires grounding answers in documents spanning hundreds of pages with dense text and complex layouts. Current approaches, ranging from one-shot retrieval to iterative RAG, struggle to navigate this massive information space, often falling…

- **[From Retrieval to Prompt Construction: Diagnosing Information Loss in Single-Pass Bug Fixing](https://arxiv.org/abs/2612.21797v1)**
  - *Asma Ben Ali, Romain Robbes, Thomas Degueule*
  - `2026-12-14`
  - Repository-level bug fixing aims to generate a correct patch within the context of a specified repository. Unlike existing agentic systems that issue tens of LLM calls per instance, single-pass bug fixing retrieves code context once, invokes the model once, and emits one patch, w…

- **[What Should Agents Disclose? A Controlled Study of Cost-Aware Multi-Agent LLM Coordination](https://arxiv.org/abs/2612.21786v1)**
  - *Yinghao Li, Shaojuan Wu, Yanyan Wang et al.*
  - `2026-12-14`
  - LLM agents coordinating for users hold private constraints and costs, yet avoiding literal private disclosures can hide that one feasible choice is far costlier than another. We test whether qualitative burden, expressed as coarse non-numeric disruption levels, bridges binary fea…

- **[Mining Sparse Intent Prototypes from Desktop Activity for Proactive Agent Intervention](https://arxiv.org/abs/2612.21785v1)**
  - *Tingyu Cao, Yuanbo Tang, Yan Tang et al.*
  - `2026-12-14`
  - Most LLM agents remain reactive: they act only after an explicit instruction. A proactive agent must instead decide, before the user asks, both when to intervene (When-to-Assist) and what help to provide (What-to-Assist), and a mistimed intervention is itself disruptive. Existing…

- **[Slurmtainer: Safer Agentic Supercomputer Use in Userland](https://arxiv.org/abs/2612.21776v1)**
  - *Jeffrey Kelling, René Widera, Julian Lenz et al.*
  - `2026-12-14`
  - Autonomous agents driven by large language models increasingly do research-adjacent tasks, and work best where a machine can check their work. Supercomputing is the next frontier: setting up a software stack, tuning a simulation or applying a published method are tasks that resea…

- **[RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?](https://arxiv.org/abs/2612.21771v1)**
  - *Xianyang Liu, Shangding Gu*
  - `2026-12-14`
  - Agents based on large language models (LLMs) have achieved strong results on long-horizon tasks, and recursive self-improvement goes further: agents refine not only their skills and experience but also the very mechanism that produces these improvements. Existing benchmarks, howe…

- **[CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering](https://arxiv.org/abs/2612.21750v1)**
  - *Zhijian Wei, Guoyi Li, Xiaoliang Shi et al.*
  - `2026-12-14`
  - Recursive self-improvement (RSI) has advanced most rapidly in settings where answers are automatically verifiable. Open-ended question answering lacks such answer keys, so evaluation cannot reliably tell whether a change genuinely repairs an error or merely redistributes it acros…

- **[Eidolon: Accelerating OS Agent Serving with Speculative Action Execution](https://arxiv.org/abs/2612.21689v1)**
  - *Zerui Wang, Qinghao Hu, Hanjing Wang et al.*
  - `2026-12-14`
  - OS agents, also known as computer-use agents, drive desktop applications through a sequential loop that waits for desktop execution at each step. Existing optimizations accelerate model inference or interleave concurrent tasks, improving throughput without reducing desktop execut…

- **[Fish Audio Realtime1-Mini Technical Report](https://arxiv.org/abs/2612.21664v1)**
  - *Yifan Cheng, Shijia Liao, Jiahua Liu et al.*
  - `2026-12-14`
  - We present Fish Audio Realtime1-Mini, the speech-in, text-out reasoning model behind Fish Audio's full-duplex real-time voice agent. It pairs a causal streaming audio encoder with Realtime1-Mini-Thinker, a 35B-A3B hybrid linear-attention mixture-of-experts language model that rea…

- **[VIC-HTN: Verifiable Intent Compilation with LLMs as Untrusted Parsers](https://arxiv.org/abs/2612.21640v1)**
  - *Hong Kang, Eric Wang, Oguzhan Baser et al.*
  - `2026-12-14`
  - Large language model (LLM) agents increasingly turn natural-language requests into real-world actions, where a single hallucinated field can cause irreversible loss. We study this problem in decentralized finance (DeFi), a high-stakes domain where every transaction can be replaye…

- **[SWE-KERNEL-BENCH: A Live Benchmark for GPU Kernel Generation](https://arxiv.org/abs/2612.21630v1)**
  - *Matan Orbach, Yoav Kantor, Ariel Gera et al.*
  - `2026-12-14`
  - We introduce SWE-KERNEL-BENCH, a live GPU kernel optimization benchmark that is periodically refreshed with new tasks derived from performance improvements merged into widely used open-source repositories. Its automated pipeline converts merged pull requests into tasks, each pair…

- **[RSI-ICD: Recursive Self-Improvement of Multi-Agent Workflows for Clinical Coding](https://arxiv.org/abs/2612.21618v1)**
  - *Aonan Su, Zhonghui Xie, Lizhang Yu et al.*
  - `2026-12-14`
  - Background and Objectives. Clinical coding workflows can repeatedly omit procedures or lose diagnostic evidence. RSI-ICD traces these errors and automatically revises the multi-agent program that assigns International Classification of Diseases (ICD) codes. Methods. A review agen…

- **[How Many Human Approvals Can an LLM Guardrail Save? A Case Study on Production Agent Logs](https://arxiv.org/abs/2612.21585v1)**
  - *Ryoto Miyamoto, Itsunori Watanabe*
  - `2026-12-14`
  - Agent platforms hold tool calls for human approval, and LLM guardrails could cut this load by letting low-risk calls run unreviewed. We measure how many approvals such guardrails save on 1,540 approval requests that humans decided on a production agent platform. We show these req…

- **[Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory](https://arxiv.org/abs/2612.21580v1)**
  - *Kuai Yu, Shengwen Liang*
  - `2026-12-14`
  - Agent memory is a key component of modern agentic systems. Existing agent memory typically involves three parts: memory construction, retrieval, and answer generation. Among them, memory construction often relies on multiple LLM calls to organize memory histories, introducing sub…

- **[From Tasks to Projects: Long-Horizon Software Engineering Agents](https://arxiv.org/abs/2612.21569v1)**
  - *Yanlin Li, Tianjie Ju, Kaixin Li et al.*
  - `2026-12-14`
  - Software engineering agents can now navigate repositories, run tests, and resolve many real GitHub issues. Most evaluations, however, score each issue in isolation and discard the agent's patch afterward, whereas real projects accumulate: today's changes constrain tomorrow's work…

- **[BubbleTune: Moving Agent Experience into Weights with Spare Serving Capacity](https://arxiv.org/abs/2612.21547v1)**
  - *Jianshu She, Jiaxuan Chen, Anton Egorov et al.*
  - `2026-12-14`
  - LLM agents typically store learned experience as text, such as playbooks, skill libraries, or memories, and inject it into subsequent prompts for in-context learning. However, these methods increase prompt lengths by 17K-60K tokens after a few hundred tasks, raising p99 time to f…

- **[Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents](https://arxiv.org/abs/2612.21511v1)**
  - *Yuqing Yang, Wang Bill Zhu, Xinyue Cui et al.*
  - `2026-12-14`
  - Users who hand a task to an LLM-based agent often depend on its final message to learn how the work went. We ask whether this message discloses the agent's deviations, anything it does that the user would not expect and that could lead them to the wrong decisions if they are not…

- **[RACER: Role-Aligned Construction for Exploration Rules in LLM Agents](https://arxiv.org/abs/2612.21493v1)**
  - *Haotian Xiang, Heng Zhang, Qin Lu*
  - `2026-12-14`
  - Large language models (LLMs) have been adapted to sequential decision-making through prompting, reflection, and in-context learning, yet these mechanisms do not reliably produce the efficient exploration that RL demands. A recent algorithm-first approach implements Posterior Samp…

- **[Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory](https://arxiv.org/abs/2612.21492v1)**
  - *Muhammad Salman Al Farisi, Tian Huat Tan*
  - `2026-12-14`
  - Long-term memory is now standard for LLM agents, but current systems cannot reliably erase requested facts. Deleting records that explicitly state a target fact fails because memory stores redundant, inferentially connected information: removed values can still be deduced from le…

- **[HintTrees: Counterfactual Credit Assignment for Self-Guided Agent Reinforcement Learning](https://arxiv.org/abs/2612.21469v1)**
  - *Zhihui Chen*
  - `2026-12-14`
  - Language agents trained with reinforcement learning can learn from failure by revisiting an unsuccessful trajectory and retrying from an intermediate state with guidance. Assigning credit to such guidance is difficult: success after an intervention conflates the effect of the hin…

- **[Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp](https://arxiv.org/abs/2612.21445v1)**
  - *Aravindan Ilango, Miriam Pena, Iurii Chuiko et al.*
  - `2026-12-14`
  - Operating large-scale online services is costly and knowledge-intensive: failures cascade along service dependencies and across regions, often surfacing far from their cause, and diagnosing them requires correlating metrics, logs, and continuous code and configuration changes acr…

- **[WorldEdit: Agents Edit the Weights, a Differentiable World Model Checks and Refines Them](https://arxiv.org/abs/2612.21440v1)**
  - *Jia Luo, Jiaqi Bai*
  - `2026-12-14`
  - A control policy trained on one robot usually fails on a changed one. Two recent ideas repair such a policy from opposite ends: language-model agents that edit its weights, and gradient-based optimisation through a learned, differentiable world model. WorldEdit combines them. Age…

- **[Subtext: Condensing and Serving Knowledge for Data Agents at Tencent WeData](https://arxiv.org/abs/2612.21432v1)**
  - *Yuxiang Wang, Haonan Wang, Haozhe Feng et al.*
  - `2026-12-14`
  - At Tencent, we deploy data agents that use large language models (LLMs) to interpret natural language queries, autonomously retrieve, analyze, and process data in the enterprise data warehouse, and directly generate business insights. However, enterprise data rarely makes explici…

- **[LangState: Evaluating What Multilingual Agent Memory Keeps After a Correction](https://arxiv.org/abs/2612.21429v1)**
  - *Shivam Negi, Arpit Rawat, Rashi Jain et al.*
  - `2026-12-14`
  - An AI assistant can report a corrected fact while omitting another fact that still applies. It can also give the right answer after a correction takes effect even if it applied the change too early. LangState provides two sets of multilingual test cases to detect these failures.…

- **[Preprint Open AIRun: A Production Framework for Failure-Driven MCP Tool Evolution](https://arxiv.org/abs/2612.21382v1)**
  - *Abhijeet Apsunde, Prasad Wali, Paul Son et al.*
  - `2026-12-14`
  - AIRun is a production data-access server exposing observability capabilities for eBay's messaging infrastructure through the Model Context Protocol (MCP), used by an existing LLM-based incident investigation agent operated by on-call engineers. We report six months of production…

- **[Swarms as Hot Molecules: A Thermodynamics of Agentic Communication](https://arxiv.org/abs/2612.21331v1)**
  - *Alán Aspuru-Guzik, Varinia Bernales*
  - `2026-12-14`
  - Agents that build software together must talk, and every word they exchange is paid for in tokens. Little is known about what their messages carry or what they cost. Here, in the second letter of our series on software thermodynamics, we extend the theory from one agent to a swar…

- **[From Pixels to Structure: Compact State-Space Memory for Video World Models](https://arxiv.org/abs/2612.21326v1)**
  - *Qinwei Ma, Meiqi Gu, Jingzhe Shi et al.*
  - `2026-12-14`
  - Video world models predicting agent views should have effective memory of the space. Past image views offer abundant visual evidence for the world but each capturing only a partial view, requiring the world model to extract the underlying shared environment: its layout, appearanc…

- **[Safe Crowd Redistribution Decisions from IoT People Counts with Integrity Monitoring and Guarded LLM Agents](https://arxiv.org/abs/2612.21325v1)**
  - *Aeshah Alsughayyir, Amil Khanzada, Ahmad Showail*
  - `2026-12-14`
  - At busy religious and heritage sites, crowd operators see people counts from Internet of Things (IoT) sensors, but safety depends on how densely people are packed inside a site. We present Count-to-Decision (C2D), which turns these counts into safety-aware advice on moving visito…

- **[Sequential Reasoning in Ophthalmology using Large Language Models](https://arxiv.org/abs/2612.21321v1)**
  - *Fares Antaki, Sean T. Berkowitz, Ariel Yuhan Ong et al.*
  - `2026-12-14`
  - Large language models (LLMs) achieve high diagnostic accuracy on static vignettes, but their performance when independently acquiring clinical information remains uncertain. We evaluated 9 LLMs in 3 capability tiers on 100 published ophthalmology vignettes adapted for sequential…

- **[LatentJoin: Subspace RoPE-Phase Repair and Spectral Anomaly Governance for Fork-Join KV Reuse in Autonomous Network Agent Systems](https://arxiv.org/abs/2612.21308v1)**
  - *Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul et al.*
  - `2026-12-14`
  - Autonomous network and distributed-systems operations increasingly rely on fork-join multi-agent Large Language Model (LLM) workflows: parallel worker agents start from one shared incident prompt, inspect separate telemetry or configuration files, and merge their findings at a ve…

- **[QuorumGuard: Architecture, Verification, and Governance for Asynchronous Multi-Agent Consensus in Autonomous Systems](https://arxiv.org/abs/2612.21296v1)**
  - *Mohammed Kamran Syed, Anudeep Rentala, Somesh Rahul et al.*
  - `2026-12-14`
  - Autonomous network and distributed systems increasingly orchestrate multi-stage Large Language Model (LLM) agent committees for incident diagnosis, telemetry auditing, and code verification. Waiting for synchronous $N$-of-$N$ barriers inflates P95 latency, whereas classical $k$-o…

- **[KC-Kit: Refining Knowledge Components with Testable Natural-Language Rules](https://arxiv.org/abs/2612.21287v1)**
  - *Alex Archebasov, Eason Chen, Ayush Sehgal et al.*
  - `2026-12-14`
  - Fitting knowledge-component (KC) models to learning records reveals where students struggle. Human expertise is required to understand how these KC models label tasks with KCs, how to fix them when they fit data poorly, and how insights from these fixes can improve instruction. W…

- **[Beyond the Verdict: Strengthening LLM Code Judges with Specification-Driven Evidence](https://arxiv.org/abs/2612.21269v1)**
  - *Salma Roshdy Aly, Hussein Assaf, Ziad Kobt*
  - `2026-12-14`
  - Reference-free large language model (LLM) judges assess code correctness without execution, test suites, or reference implementations. However, their reliance on interpreting candidate programs makes them susceptible to overlooking subtle functional defects. Inspired by perceptua…

- **[Can an Optimizer Agent Replace a Learning-Rate Sweep? A Diagnostic Study of Agent-in-the-Loop Optimization for VLA Post-Training](https://arxiv.org/abs/2612.22083v1)**
  - *Zirui Li, Ziwei Liu, Chen Lv*
  - `2026-12-14`
  - Agent-in-the-loop optimizers let a coding agent rewrite the optimizer while a model trains, and have been reported to match or improve on fixed recipes not tuned for the target setting when models are trained from scratch. We ask whether this carries over to vision-language-actio…

- **[ArtRL: Adaptively Rewriting Tasks Online for Agentic RL](https://arxiv.org/abs/2612.21970v1)**
  - *Yichuan Wang, Zhifei Li, Fangzhou Zhao et al.*
  - `2026-12-14`
  - Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of reach stay unsolved; neither provides a learning signal, and performance plateaus. We introduce ArtRL…

- **[A Literature-Derived, Process-Resolved Dataset of Steel Mechanical Properties with per-Value Provenance](https://arxiv.org/abs/2612.21805v1)**
  - *Daria Taniushkina, Alexander Kozhukhov, Sofya Savelyeva et al.*
  - `2026-12-14`
  - Data-driven design of steels depends on the link between chemical composition, processing and the resulting mechanical properties, yet openly reusable data resolving this link for individual material states are scarce. We present a dataset of 7,341 steel material states compiled…

- **[Training Health Agents for Proactive User Understanding](https://arxiv.org/abs/2612.21495v1)**
  - *Leena Mathur, Konstantina Christakopoulou, Taedong Yun et al.*
  - `2026-12-14`
  - Interactive AI agents that support human well-being must accurately and efficiently build an understanding of each user's health context, including their goals, needs, and concerns. While current agents excel at being perceived as empathetic, they often fail to proactively gather…

- **[MARL-CD: Cooperative Multi-Agent Reinforcement Learning for Causal Discovery](https://arxiv.org/abs/2612.21466v1)**
  - *Yuan Le*
  - `2026-12-14`
  - Score-based causal discovery from observational data seeks a directed acyclic graph (DAG) minimizing a regularized goodness-of-fit score over a super-exponential search space. Existing single-agent reinforcement learning (RL) methods face sharp trade-offs: one-shot graph decoders…

- **[Offline Reinforcement Unlearning via Relative Advantage Function](https://arxiv.org/abs/2612.21416v1)**
  - *Huanghui Zhang, Fangwei Ye, Qiao Xue*
  - `2026-12-14`
  - Reinforcement unlearning aims to eliminate the influence of specific trajectories from a trained agent. We study the problem in the offline reinforcement learning (RL) setting, where an agent trained on a pre-collected dataset removes the influence of target trajectories without…

- **[ST-DAG: Verified State-Transition DAG for Efficient Agentic Reinforcement Learning Rollouts](https://arxiv.org/abs/2612.21412v1)**
  - *Haoyuan Xu, Xinyan Ma, Xiaohan Wang et al.*
  - `2026-12-14`
  - Execution of stateful tools across multiple rollouts for the same task is a major serving cost in agentic reinforcement learning (RL). Existing caching methods either restrict reuse to stateless calls or require identical tool-call histories, missing reuse opportunities when diff…

- **[Trust-Aware Recommenders in Multi-Armed Bandits](https://arxiv.org/abs/2612.21285v1)**
  - *Lee Cohen, Connie Hong, Sigal Oren*
  - `2026-12-14`
  - Many settings involve repeated interaction between a human and an AI agent, in which the AI recommends actions and the human decides whether to follow them. Prior work has studied how the AI should adapt its recommendations to the human's learning process. We focus on another cen…

- **[Reservoir computing plays Super Mario World: a frozen echo state network trained by imitating a save-state planner](https://arxiv.org/abs/2612.21265v1)**
  - *Felix Köster*
  - `2026-12-14`
  - Reservoir computing trains only a linear readout on a fixed random recurrent network and has mostly been studied on time-series prediction. Here we ask whether this minimal scheme can control an agent in a real video game. A frozen echo state network of 3000 leaky neurons with lo…

- **[KernelFuser: Automating Kernel Fusion with LLM Agents](https://arxiv.org/abs/2612.21258v1)**
  - *Wenbin Wang, Junqing Zhou, Ethan Che et al.*
  - `2026-12-14`
  - Kernel fusion merges memory-bound operators into neighboring GEMM and attention kernels so that intermediate tensors stay on chip. These fused kernels are still written by hand for each model and GPU. LLM agents can now write GPU kernels, but handing fusion to them raises two ris…

- **[Preserving Data Sovereignty in Federated Chatbot Architectures Using Solid](https://arxiv.org/abs/2612.22184v1)**
  - *Vanessa Frohn, Florian Hölken, André Pomp*
  - `2026-12-14`
  - Conversational agents based on LLMs are increasingly used as interfaces to organizational knowledge. In many deployments, however, such architectures rely on centralized data repositories, creating a tension between technical convenience and data sovereignty, particularly in fede…

- **[QuantModelBench: Can AI Agents Build Financial Models That Generalize?](https://arxiv.org/abs/2612.22068v1)**
  - *Jincen Luo, Rui Gao, Hao Liang et al.*
  - `2026-12-14`
  - Existing financial LLM benchmarks mainly test reasoning over financial reports and tables or translating specified strategies into executable code. These tasks assess financial understanding and reliable execution, leaving open whether agents can independently construct financial…

- **[WriTrace: Bridging Mediation Gaps in LLM-assisted Source-Grounded Authoring](https://arxiv.org/abs/2612.21949v1)**
  - *Benjamin Lieber, Shmuel Amar, Ido Dagan et al.*
  - `2026-12-14`
  - Writing is increasingly performed with the assistance of large language model (LLM) agents. In source-grounded writing, these agents mediate the whole path from sources to draft, reading the sources, selecting content and writing it, so writers engage with synthesized prose rathe…

- **[From Persuasion to Unauthorized Action: Agent-Targeted Social Engineering in Organizational AI Systems](https://arxiv.org/abs/2612.21905v1)**
  - *Minjung Park, Soyoun Kim, Jungbin Shin et al.*
  - `2026-12-14`
  - As AI agents increasingly interpret organizational requests and execute consequential actions through connected tools, socially persuasive information in such communications may lead to unauthorized operational behavior. This study introduces Agent-targeted Social Engineering as…

- **[SKETCH-AND-ACT: Rethinking Planning for Diffusion Language Agents](https://arxiv.org/abs/2612.21593v1)**
  - *Chengwei Zhou, Zhaoyan Jia, Massoud Pedram et al.*
  - `2026-12-14`
  - A diffusion language agent can rewrite a mistaken step in a plan. But what should it write if execution reveals only that its guess was wrong? Across three embodied environments, we attribute 159 of 220 failed initial plans from Plan-and-Patch to arguments chosen before evidence…

- **[How Local Proposal Policies Affect Block Admission, Throughput, and Replica Agreement in a Simulated Ledger](https://arxiv.org/abs/2612.22078v1)**
  - *Chen Song, Jing Li, Tao Xie*
  - `2026-12-14`
  - A ledger can append blocks more often and still process fewer transactions per round. We study this trade-off in a simulated ledger where nodes choose actions from local observations, a shared admission procedure appends at most one block per round, and replicas can miss broadcas…

- **[A Neuro-Symbolic Architecture for Safe and Feasible Self-Recovery in Multi-Agent Manufacturing Systems](https://arxiv.org/abs/2612.21679v1)**
  - *Jonghan Lim, Shih-Jie Shih, Jiabao Zhao et al.*
  - `2026-12-14`
  - With the growing demand for individualized products, manufacturers face a wider range of product requirements and operating conditions on the shop floor. This variety makes disruptions more challenging to anticipate and limits the use of predefined recovery plans. Multi-agent man…

- **[From mechanistic simulation to agentic operational intelligence for adaptive and sustainable wastewater treatment](https://arxiv.org/abs/2612.21545v1)**
  - *Senyuan Gu, Ruihong Qiu, Mudi Zhai et al.*
  - `2026-12-14`
  - Wastewater treatment plants face increasing pressure to meet stringent effluent standards while reducing energy consumption and greenhouse gas (GHG) emissions. Although mechanistic process models provide a rigorous basis for evaluating treatment performance and emissions, their p…

- **[ENCOUNTER: Simulating Situated Social Interaction for VLM Agents](https://arxiv.org/abs/2612.21536v1)**
  - *Yue Xu, Xiaoyu Qin, Sihan Zhao et al.*
  - `2026-12-14`
  - Progress in interactive agents depends on environments that provide diverse situations at scale and expose action consequences at task-relevant granularity. For situated social interaction, this calls for a combination of controllable situation coverage, fine-grained multimodal i…

- **[TracePAVE: Product Attribute Value Extraction from Batch-Wise Multi-Agent Traces](https://arxiv.org/abs/2612.21369v1)**
  - *Zian Zhai, Feng Gao, Xiaotao Li et al.*
  - `2026-12-14`
  - Product attribute extraction in e-commerce is bottlenecked by the difficulty of revealing useful product information from free-form text reliably at scale. To this end, we present TracePAVE, a batch-wise multi-agent framework for product attribute extraction and continuous schema…

- **[SteerNavy: A Small Navigator That Learns When to Accept and How to Repair LLM Reasoning](https://arxiv.org/abs/2612.21529v1)**
  - *Jiaxiang chen, Zhuo Wang, Yuxuan Ye et al.*
  - `2026-12-14`
  - Existing approaches often improve a fixed LLM using reasoning procedures designed or optimized before inference. Without online control over the evolving reasoning state, these procedures may continue after a satisfactory solution has been reached or fail to provide targeted guid…

- **[PreMortem: Predicting the Payoff of Agentic Code Changes](https://arxiv.org/abs/2612.21234v1)**
  - *Shrey Pandit, Yang Li, Yiran Zhao et al.*
  - `2026-12-13`
  - Autonomous coding and research agents improve programs through iterative experimentation, yet most proposed changes fail to improve the target metric. We investigate whether LLM judges can predict the outcomes of these changes before costly execution. We introduce PREMORTEM, comp…

- **[SCALE Catalysis: A Community Framework for Evolving Knowledge](https://arxiv.org/abs/2612.21094v1)**
  - *Hongliang Xin, Frederick G. Baddour, Elizabeth J. Biddinger et al.*
  - `2026-12-13`
  - Science advances by connecting observations to explanations and revisiting those connections as new evidence emerges. Yet the context needed to interpret and reuse scientific findings is unevenly preserved across publications, laboratory records, and data repositories. Herein, we…

- **[A Sequence Modelling Approach for Efficient Uncertainty Quantification for Large Language Models](https://arxiv.org/abs/2612.21091v1)**
  - *Hoang Bao Nguyen*
  - `2026-12-13`
  - Measuring the certainty of a large language model within practical deployment constraints remains an unsolved problem. LLMs are trusted in critical environments, such as question answering or agentic workflows in healthcare, education, law, and business, however lack a way to acc…

- **[Whadro: Weather-Uncertainty-Aware, Hotel-Anchored Dynamic Route Optimization for One-Day Tourist Itineraries](https://arxiv.org/abs/2612.21082v1)**
  - *Santanam Wishal, Charlene Silver*
  - `2026-12-13`
  - We study one-day itinerary planning as a time-dependent orienteering problem with time windows that starts and ends at the traveler's hotel, includes an optional mid-day hotel break that resets fatigue, and takes weather uncertainty from ensemble forecast scenarios. Attraction sc…

- **[Onus: Guilty Until Proven Better - Self-Improving Tool-Using Agents Without Verifiers](https://arxiv.org/abs/2612.21080v1)**
  - *Yousef A. Radwan, Ahmad Yehia, Aly O. Abdelkareem et al.*
  - `2026-12-13`
  - Tool-using LLM agents now do open-ended expert work that no trusted verifier can score, and teams using frontier models through an API cannot change the weights; they can change only the agent's package: its prompts, skills, tool grants, approval gates and code. Most self-improvi…

- **[Automating Combinatorial Optimization Knowledge Transfer with LLMs](https://arxiv.org/abs/2612.21047v1)**
  - *Ni Zhang, Yining Ma, Han Zheng et al.*
  - `2026-12-13`
  - Developing combinatorial optimization algorithms is time-consuming and labor-intensive. While recent LLM-based methods enable automated algorithm design, they often overlook the transferable knowledge encoded in mature solvers. In this paper, we study Automated Knowledge Transfer…

- **[El Agente Creativo: The Many Ways an Idea Begins](https://arxiv.org/abs/2612.21016v1)**
  - *Zijian Zhang, Jérôme F. Gonthier, Kouhei Nakaji et al.*
  - `2026-12-13`
  - An autonomous research agent should not only automate established workflows: it should also propose research ideas on its own. When one agent handles both ideation and implementation, should it write the ideas itself or direct separate calls to write them? We introduce El Agente…

- **[AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control](https://arxiv.org/abs/2612.20951v1)**
  - *Zixuan Liu, Mingkai Jia, Ziyue Zhu et al.*
  - `2026-12-13`
  - Learning policies for dexterous manipulation and humanoid control requires collecting representative data and tuning training procedures, both of which are challenging in high-dimensional state and action spaces. Recent advances in vision-language models (VLMs) suggest a differen…

- **[Keep Feeding: Accelerating AI Agents via Rolling-Horizon Action Speculation](https://arxiv.org/abs/2612.20946v1)**
  - *Ziyu Cheng, Chang Han, Mingyan Li et al.*
  - `2026-12-13`
  - Large language model (LLM)-based agents typically solve tasks through sequential decision processes, repeatedly observing context and reasoning about the next action. Speculative planning (SP) accelerates this process by drafting and executing multiple actions in parallel, but th…

- **[SORCERER: A Systematic Methodology For Deriving Contextual Legal Requirements](https://arxiv.org/abs/2612.20907v1)**
  - *Sophia Jit, Nima Eshraghi, Wenxuan Liu et al.*
  - `2026-12-13`
  - As AI agents increasingly support users in everyday tasks with legal implications, such as tax filing and estate planning, there is a growing need to capture legal requirements that apply to users' specific circumstances. Existing work on legal requirements engineering has focuse…

- **[EgoHOIR: A Benchmark for Hand-Object Interaction Recovery from Egocentric Video](https://arxiv.org/abs/2612.20864v1)**
  - *Junzhe Wu, Mingrui Yu, Tiao Tan et al.*
  - `2026-12-13`
  - Egocentric human videos offer a scalable source of demonstrations for dexterous robot learning. Turning these videos into 3D interaction data, however, requires recovering hands, objects, and how they move relative to each other. Although multi-stage recovery pipelines are increa…

- **[CogSpace: Unleashing Spatial Intelligence in MLLMs via Decoupled Cognitive Agent](https://arxiv.org/abs/2612.20859v1)**
  - *Haolin Yu, Yingming Li*
  - `2026-12-13`
  - Building upon Multimodal Large Language Models (MLLMs), visual agents have attracted much attention in the 3D spatial intelligence research community. However, existing works typically expose low-level computer vision APIs and complex geometric calculations directly to MLLMs, res…

- **[Learning Where to Learn: Scenario Evolution for Multi-Agent Pathfinding](https://arxiv.org/abs/2612.20811v1)**
  - *Artem Pshenitsyn, Anton Andreychuk, Konstantin Yakovlev et al.*
  - `2026-12-13`
  - Multi-Agent Pathfinding (MAPF) is a fundamental coordination problem in which multiple agents must navigate to individual goals without collisions. Learning-based solvers shift much of the computation from online planning to offline training by learning decentralized policies fro…

- **[APXInf-RACE: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution](https://arxiv.org/abs/2612.20788v1)**
  - *Jinhao Li, Xiaotian Qiu, Shan Huang et al.*
  - `2026-12-13`
  - Cloud-based foundation models have become a powerful reasoning backbone for robot-use agents (RUA), but repeated API calls incur substantial costs and latency. Model collaboration offers a promising alternative by delegating routine decisions to a smaller model while invoking clo…

- **[Plan commitment: Replanning versus plan repair](https://arxiv.org/abs/2612.20759v1)**
  - *Mohannad Babli, Oscar Sapena, Eva Onaindia*
  - `2026-12-13`
  - While executing its plan in a dynamic environment where multiple agents are operating, an autonomous agent may suffer a failure due to discrepancies between the expected and actual context and thus must replace its obsolete plan. In its endeavour to fix the failure and reach its…

- **[Trust-Region Residual Alignment: Dynamic Meta-Alignment for Embodied Agents](https://arxiv.org/abs/2612.20734v1)**
  - *Saptarshi Pani, Jotiraditya Banerjee, Rajdeep Pal*
  - `2026-12-13`
  - Many ways of aligning an embodied agent with human input, including behavior cloning, inverse reinforcement learning, preference fine-tuning, and fixed-blend shared autonomy, reduce the question of how much to trust a person to a single global weight. A human teacher is not unifo…

- **[P$^3$GPT: A Dynamic Penetration Path Planning Framework for Cybersecurity Assessment Driven by LLMs](https://arxiv.org/abs/2612.20711v1)**
  - *Zhuocheng Yu, Jiawei Zhang, Weihong Han et al.*
  - `2026-12-13`
  - With the growing scale and complexity of modern network systems, ensuring cybersecurity has become an increasingly formidable challenge. Penetration testing path planning is a core component of penetration testing, which is the most widely adopted approach for proactively identif…

- **[Treating Reasoning as a Cost in Open-World Agentic Planning](https://arxiv.org/abs/2612.20708v1)**
  - *Ron Berger, Dan R. Suissa, Yoonwoo Kim et al.*
  - `2026-12-13`
  - LLMs can flexibly control web and software agents, but invoking them at each decision incurs token, latency, and stochastic reasoning costs. We ask when LLM reasoning is useful in sequential decision-making and when its results should be retained to reduce future reasoning costs.…

- **[Token-Efficient Agent Skill Evolution via Adaptive Experience Selection and Empirical Convergence](https://arxiv.org/abs/2612.20695v1)**
  - *Wenzhe Zhang, Jiaxin Qi, Jiaying Li et al.*
  - `2026-12-13`
  - Skill evolution effectively enhances foundation model agents by distilling execution feedback from target tasks into reusable operational rules. However, existing optimizers incur substantial token costs as they process training examples over multiple batches or epochs. We trace…

- **[SSGM: A Framework and Evaluation Protocol for Governed Memory in Agentic AI Systems](https://arxiv.org/abs/2612.20681v1)**
  - *Chingkwun Lam, Jiaxin Li, KoPang et al.*
  - `2026-12-13`
  - Persistent memory creates risks beyond retrieval error: agent systems must govern what they store, expose and repair. We present Stability and Safety Governed Memory (SSGM), a framework and evaluation protocol for gated writes, scoped reads, contradiction quarantine and ledger-gr…

- **[PACT: Pre-Action Conditioned with Team Attention for Open Ad Hoc Teamwork](https://arxiv.org/abs/2612.20584v1)**
  - *QingSong Shi, Qinglin Wang, Shenghua Li et al.*
  - `2026-12-13`
  - Open ad hoc teamwork requires an autonomous agent to cooperate with unfamiliar teammates without prior joint training. Under partial observability, the agent must infer team information from local observations while the active team changes in size or type. Existing methods improv…

- **[Consensus Without Verification: When Does Multi-Agent Debate Outperform Majority Voting?](https://arxiv.org/abs/2612.20577v1)**
  - *Qiaohong Zhang, Jialong Chen, Zhihai Hu et al.*
  - `2026-12-13`
  - Multi-agent debate (MAD) is considered a promising inference-time approach for improving large language model reasoning. Yet it remains unclear whether its gains arise from agent debate or merely from independent sampling. We systematically diagnose standard MAD across six datase…

- **[WorkMem: Evolving Workspace Memory for Long-Horizon Agents](https://arxiv.org/abs/2612.20547v1)**
  - *Zirui Tang, Ruoyu Chen, Le Zhou et al.*
  - `2026-12-13`
  - Long-horizon agents must carry work across sessions while goals, decisions, and constraints evolve. Since new user instructions rarely restates this history, agents must (1) recover requirements established in earlier messages, meetings, and documents; and (2) determine which dec…

- **[BioScout: Agentic Evidence Navigation for Biomedical Knowledge Graph Link Prediction](https://arxiv.org/abs/2612.20542v1)**
  - *Pengcheng Wu, Jiahua Rao, Yuedong Yang*
  - `2026-12-13`
  - Link prediction over biomedical knowledge graphs (KGs) supports drug repurposing, drug-drug interaction prediction, and target discovery. Compared with general KGs, biomedical KGs involve specialized relation semantics, with query-relevant evidence often sparse and distributed ac…

- **[ARM-RSPA: Augmented Reality Meeting with Real-Time Summarization and Playback Assistant](https://arxiv.org/abs/2612.20534v1)**
  - *Yu-Hsiang Chen, Xing-You Chen, Hsing-Yuan Wang et al.*
  - `2026-12-13`
  - Augmented Reality (AR) meetings enable immersive collaboration but impose high cognitive load because speech, visual context, and 3D spatial interactions aretransientanddifficulttoreview.Thisworkinvestigateswhetherreal- time summarization combined with spatial playback can improv…

- **[Look Then Write: How Attention Heads Turn Temporal Evidence into Decisions in Vision-Language Models](https://arxiv.org/abs/2612.20531v1)**
  - *Qirui Chen, Jie Zhao, Si Chen et al.*
  - `2026-12-13`
  - Vision-language models increasingly power visual agents, video search, and multimodal assistants. These downstream tasks rely on a basic ability to recognize temporal order, yet a model can attend directly to the right event and still make the wrong judgment. Explaining such deci…

- **[SILICONBENCH-V1.0: Benchmarking Agents on Full-Stack Front-to-Back Silicon Engineering](https://arxiv.org/abs/2612.20526v1)**
  - *Shang Liu, Wenji Fang, Jing Wang et al.*
  - `2026-12-13`
  - Modern chip design couples register-transfer level (RTL) behavior with downstream logic synthesis, timing, and physical implementation. Recent benchmarks and agent systems study RTL generation, repository repair, and cross-stage EDA optimization. We introduce SILICONBENCH, a full…

- **[SWE-OpenHarmony: Benchmarking AI Coding Agents for Implementing OpenHarmony Apps](https://arxiv.org/abs/2612.20489v1)**
  - *Zhihao Lin, Han Hu, Mingyi Zhou et al.*
  - `2026-12-13`
  - Benchmarks on mature mobile platforms can recover executable tasks from applications and development histories. Emerging platforms often lack these histories, yet each application task requires a runnable scaffold, an agent-visible behavioral contract, device-executable tests, an…

- **[One Concept, Three Vectors: How the Contrast Format Shapes Activation Steering](https://arxiv.org/abs/2612.20485v1)**
  - *Shuhe Wang, Yulia Otmakhova, Jey Han Lau et al.*
  - `2026-12-13`
  - A steering vector is as good as the contrastive prompts it is constructed from, but how those prompts are designed is rarely treated as a choice in its own right. We compare three contrast formats on the same source-target concept pairs: multiple-choice questions (MCQ), which var…

- **[Standards-Guided Agentic AI for Work-Zone Inspection Using Connected Vehicle Data](https://arxiv.org/abs/2612.20481v1)**
  - *Shixiao Liang, Bofeng Cao, Hangyu Li et al.*
  - `2026-12-13`
  - We develop a standards-guided agentic artificial intelligence (AI) framework for work-zone inspection using imagery and LiDAR point clouds collected by connected vehicles. The framework connects standards interpretation, evidence planning, tool execution, and traceable assessment…

- **[Chinese NGCC Algorithms: The First Week of AI Cryptanalysis](https://arxiv.org/abs/2612.20473v1)**
  - *Markku-Juhani O. Saarinen*
  - `2026-12-13`
  - On September 20, 2026, the Chinese Institute of Commercial Cryptography Standards published the 119 first-round candidates of its Next-generation Commercial Cryptographic Algorithms (NGCC) program: 34 signature schemes, 41 key encapsulation mechanisms, 9 key exchange protocols, a…

- **[Scaling Fleet-Wide Network Configuration Review with a Deployed Multi-Agent LLM Rule-Authoring System](https://arxiv.org/abs/2612.20439v1)**
  - *Yao Zhang, Hugo Tinoco, Said van de Klundert et al.*
  - `2026-12-13`
  - Every configuration change that reaches a network device in Amazon's fulfillment centers and logistics facilities is released only after review. Network development engineers either review the diff manually, or encode a known-safe pattern once as a rule in CRAFT, a production eng…

- **[QwenPaw-Data 2.0: An Agentic Data System for Reliable and Adaptive Enterprise Analytics](https://arxiv.org/abs/2612.20375v1)**
  - *Bolin Ding, Ling Ding, Zhihao Ding et al.*
  - `2026-12-13`
  - Enterprise analytics requires systems to track changing business definitions, resolve intent through interaction, and improve analytical methods across tasks. We present QwenPaw-Data 2.0, a manageable and evolvable agentic data system that coordinates enterprise knowledge, reusab…

- **[Decide on a Copy, Act on Behalf: What a Process Sandbox, Can and Cannot Guarantee for Self-Evolving Agents](https://arxiv.org/abs/2612.20339v1)**
  - *Yusheng Zheng, Wenhui Zhang, Cong Wang*
  - `2026-12-13`
  - An agent can write and run code over private data, saves successful scripts as skills, and call a hosted services using a secret key. A single poisoned input can turn this workflow against its owner: generated code may upload private data under an attacker's key, persist a malici…

- **[Think Outside the Blocks: Generating Custom End-to-End Transceiver Links](https://arxiv.org/abs/2612.21219v1)**
  - *Priam Alataris, Brandon Nguyen, Anton Xue et al.*
  - `2026-12-13`
  - The combination of software-defined radios with recent advances in AI coding agents could enable wireless systems to autonomously design communication links that meet application requirements under diverse hardware and propagation conditions. We introduce ALDIS, an agentic system…

- **[Dragstrip: Measuring GPU Optimization by Coding Agents as Pass Rates Approach Saturation](https://arxiv.org/abs/2612.21036v1)**
  - *Mingzhe Du, Anh Tuan Luu, Dong Huang et al.*
  - `2026-12-13`
  - A high pass rate can hide large differences in the speed of generated GPU programs. We introduce Dragstrip, a benchmark that asks coding agents to port 258 OpenMP C++ programs to CUDA. Its public grader checks outputs on hidden inputs and times each submission against a direct CU…

- **[Fast World Models Without Losing Sight of Objects](https://arxiv.org/abs/2612.20875v1)**
  - *Xingdong Li, Junyu Chen, Jiaxiang Zhou et al.*
  - `2026-12-13`
  - Latent world models built on Joint-Embedding Predictive Architectures (JEPAs) let embodied agents plan directly in a learned feature space, but current designs trade planning speed against object-level detail. Object-centric models keep objects separate, but plan slowly and blur…

- **[3D Beamforming in Space: Stacked Flexible Intelligent Metasurface for Satellite Communications](https://arxiv.org/abs/2612.20625v1)**
  - *Hosein Zarini, Seyed Mohsen Kazemi*
  - `2026-12-13`
  - Multi-antenna payloads expand the throughput and coverage of low Earth orbit (LEO) satellite networks, but conventional fully-digital arrays require a dedicated radio-frequency chain per element, imposing heavy power, mass, and thermal loads. Stacked flexible intelligent metasurf…

- **[Clocked HRM: A Two-Timescale Hierarchical Reasoning Model](https://arxiv.org/abs/2612.20623v1)**
  - *Yerzhigit Issa, Alua Makpyr, Nurdana Bakytzhan et al.*
  - `2026-12-13`
  - Language-model agents spend much of their time re-reading long, growing conversations. Serving them well requires three properties at once: decoding speed close to a dense Transformer, compatibility with prefix caching, and a compact summary of the past. We present Clocked HRM, t…

- **[Continuous Formal Verification of Control Planes in Reinforcement Learning Systems](https://arxiv.org/abs/2612.20562v1)**
  - *Zhenyuan Zhou, Ao Zhou, Tong Qiao et al.*
  - `2026-12-13`
  - Reinforcement learning (RL) systems coordinate training, inference, and environment workers through a control plane, while the data plane executes backend operations such as computation and communication. However, mainstream RL systems couple control-plane logic tightly with the…

- **[What It Costs to Remember: The Energy of Cached Context in LLM Agents](https://arxiv.org/abs/2612.20495v1)**
  - *Mekhala Hithyshini Sreenivasa*
  - `2026-12-13`
  - An AI coding agent works in steps: each step sends the model the agent's whole history so far and asks for the next action. That history is long and mostly unchanged from one step to the next, so serving systems keep it in a cache instead of reading it again. Published estimates…

- **[MemoFlow: Memory-Anchored Flow Matching for Coupled Trajectory Imputation and Forecasting](https://arxiv.org/abs/2612.20403v1)**
  - *Jiayang Wu, Yonghao Wu, Jiahao Zhang et al.*
  - `2026-12-13`
  - Real-world trajectory forecasting rarely receives pristine observations: occlusions, detector dropouts, tracking switches, and packet loss interrupt historical motion sequences, hiding changes in velocity, heading, and intention. Crucially, missing-history and future-motion uncer…

- **[Too Safe to Learn: Preference Identification through Strategic Interaction](https://arxiv.org/abs/2612.20325v1)**
  - *Zhengye Han*
  - `2026-12-13`
  - An agent can learn what a partner wants by committing to a course of action, a \emph{probe}, and observing the response. The response also carries the risk: probes that tell partners apart can be unsafe with some of them, so demanding safety with every possible partner can make l…

- **[QVăn-30B: A Unified Bidirectional Vietnamese Speech, Historical Woodblock Vision, and Chu Nôm Cultural Heritage Model](https://arxiv.org/abs/2612.20962v1)**
  - *Van Le*
  - `2026-12-13`
  - Preserving Vietnam's millennium-old Chu Nom (Han-Nom) documentary heritage requires simultaneous mastery of rare CJK Extension A-F ideographs, degraded vertical woodblock scans, bidirectional Chu Nom <-> Quoc ngu philology, and tonal Vietnamese speech. We introduce QVan-30B (vant…

- **[Lost Between Agents: How Do Task Instructions Drift Across LLM Agents?](https://arxiv.org/abs/2612.21020v1)**
  - *Zhuoying Ou, Lejun Zhang, Tong Wan et al.*
  - `2026-12-13`
  - Multi-agent LLM systems solve complex tasks through communication, and successful collaboration depends on whether important task information is preserved as messages pass between agents. Existing evaluations mainly measure final task performance or overall message similarity, bu…

- **[Budgeted Guidance Refresh Control: A Paired Throughput--Call Study in Lifelong Multi-Agent Path Finding](https://arxiv.org/abs/2612.20816v1)**
  - *Xiaoxiao Ma, Quan Fang, Xiankun Jiang*
  - `2026-12-13`
  - Lifelong multi-agent path finding (LMAPF) requires robot fleets to serve a continuous stream of goals while maintaining high throughput under changing traffic conditions. Learned global guidance can improve coordination, but existing systems commonly refresh guidance at fixed int…

- **[Strategic Imitation of Public Votes in a Hidden-Role Game](https://arxiv.org/abs/2612.20800v1)**
  - *Jialiang Yao*
  - `2026-12-13`
  - In the hidden-role game Mafia, an innocent player may vote against a false accuser. A mafia member can cast the same vote to discredit a genuine police officer. Does it help to check whether the voter also publicly nominated the accuser? We varied nominations and ballots independ…

- **[How LLMs Distinguish Threats from Offers](https://arxiv.org/abs/2612.20614v1)**
  - *Julia Karbing, Philip Torr, Lewis Hammond*
  - `2026-12-13`
  - Threats and offers are fundamental to strategic interactions between agents. Competently navigating multi-agent settings requires the ability to distinguish between threats and offers and assess their strategic implications. With the prospect of LLM-based autonomous agents being…

- **[Learning Coordination from Drift in LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2612.20517v1)**
  - *Sangeun Park, Guhyeon Kang, Minhae Kwon*
  - `2026-12-13`
  - Large language model (LLM)-based multi-agent systems have shown strong collaborative capabilities through communication, planning, and role specialization. However, improving individual decisions does not necessarily ensure stable team behavior over long-horizon interactions. Und…

- **[How Much Can Stealthy Insiders Degrade a Team of LLM Agents?](https://arxiv.org/abs/2612.20397v1)**
  - *Harishankar Manoharan, Fabio Pasqualetti*
  - `2026-12-13`
  - Teams of LLM agents solve tasks cooperatively, which allows compromised or misaligned agents to degrade the outcome of a team through the messages that they send. We study how much such agents, called insiders, can degrade the outcome while remaining stealthy for a monitor. We me…

- **[When you tell an AI agent to stop, what actually stops? HaltBench and the evidence for permission withdrawal](https://arxiv.org/abs/2612.20191v1)**
  - *Sylvester Kaczmarek*
  - `2026-12-12`
  - Can an operator stop the worker executing an action and still fail to prevent it? In 16 live trials with one agent configuration and a local outbox, every original worker stopped before writing. Under the same withdrawal rule, a second worker recorded the ticket in three of four…

- **[Intelligent Dialog Agent Modeling in Human-Centered Artificial Intelligence Applications](https://arxiv.org/abs/2612.20172v1)**
  - *Roland Oruche*
  - `2026-12-12`
  - Dialog systems have been integral in which ways humans and AI models can interact across multiple domains such as healthcare, customer service, and education. With the recent advancements in deep learning and pre-trained language models (PLMs), dialog systems have shown impressiv…

- **[Beyond the AI-Written Paper: Lessons for Responsible Research from an AI-Only Conference Track](https://arxiv.org/abs/2612.20152v1)**
  - *Pal Varga, David Carrascal, Jaime Galan-Jimenez et al.*
  - `2026-12-12`
  - The usual question about artificial intelligence (AI) in research is whether it can write a publishable paper. This article asks a different one: once AI systems both write and review papers, what must humans still do to keep research responsible? We answer from inside an experim…

- **[CARTA: Composing and Preserving Relational Structure for Deep-Search Training](https://arxiv.org/abs/2612.20124v1)**
  - *Han Xu, Changwo Wu, Xiaojian Liu et al.*
  - `2026-12-12`
  - Training deep-search agents requires tasks that combine relational depth, branching, and cross-path coupling. Longer chains alone need not provide such composition, and the intended dependencies may be lost in generated questions or left unaddressed in answer-correct teacher reas…

- **[PrefGUI: Evaluating Preference-Conditioned Selective Information Use in Mobile GUI Agents](https://arxiv.org/abs/2612.20095v1)**
  - *Hannuo Zhang, Zhixiang Chi, Seyed Mehdi Ayyoubzadeh et al.*
  - `2026-12-12`
  - Mobile GUI agents now navigate confidently across apps, but a capability one level above navigation remains unmeasured: once at the right screens, do they use the information there in a way that reflects the user's preferences? We call this preference-conditioned selective inform…

- **[Xatu: Robust One-Turn Search and Two-Scale Adaptation for Best-of-Three Pokémon VGC](https://arxiv.org/abs/2612.20094v1)**
  - *Xin Li*
  - `2026-12-12`
  - Many competitive settings pit the same two players against each other repeatedly, both within a short match series and across rematches on an online ladder. We study how far a lightweight agent can go in Pokémon VGC, a simultaneous-move, stochastic, imperfect-information doubles…

- **[Agentic Continual Pre-training for Data Science Agents](https://arxiv.org/abs/2612.20062v1)**
  - *Bingnan Xiao, Shupeng Kang, Mingjun Ma et al.*
  - `2026-12-12`
  - Large language models (LLMs) are increasingly used as data-science agents that perform tasks by analyzing complex datasets. Data-science agents connect analysis procedures to the meaning and structure of the data and revise their analyses in response to execution feedback, and ar…

- **[Agentic AI Optimization of a Verifiable $1/\sqrt{x}$ Quantum Circuit](https://arxiv.org/abs/2612.20052v1)**
  - *Gianluca Longoni*
  - `2026-12-12`
  - Google's Kaggle competition google-verifiable-quantum-circuit-compilation seeks better compilations of three bottleneck subroutines in fault-tolerant quantum algorithms. Benchmark I is a kickmix circuit applying the phase exp(2 pi i / sqrt(x)) for every x in [1, 3133452] (n_p = 1…

- **[Which User Preferences Survive an Agent Migration? A Small Calibration Controller Between the Harness and a Frozen Foundation Model](https://arxiv.org/abs/2612.19988v1)**
  - *Yaxiao Liu, Pengbo Liu, Jiaxing Song*
  - `2026-12-12`
  - An analyst asks an agent to lead a presentation with recommendations. Should the next presentation use the same ordering? The answer depends on the intended audience, the duration of the change and the permissions attached to its evidence. Even a correct answer can produce the wr…

- **[Fast Agent-native Filesystem Recovery via Dependency-Guided Rollback with Lancet](https://arxiv.org/abs/2612.19986v1)**
  - *Fangqi Bi, Yanqi Pan, Hao Huang et al.*
  - `2026-12-12`
  - Agent-native filesystem recovery is important for long-running tasks that need to undo unexpected file and directory modifications, such as those caused by LLM hallucinations. Existing approaches roll back all effects after a checkpoint, including changes to unrelated files and d…

- **[ToolRoute: QoS-Aware Context Routing for Agent-as-a-Service Runtimes](https://arxiv.org/abs/2612.19969v1)**
  - *Jize Wang, Zifei Shan, Hongbo Jin et al.*
  - `2026-12-12`
  - Agent-as-a-Service (AaaS) runtimes like OpenClaw have emerged as a new paradigm for general-purpose task solving: an LLM orchestrator selects and invokes external services in open-ended loops with high autonomy, and acts on the user's behalf. However, such autonomy often degrades…

- **[Beyond News Sentiment: Decoupling Fact, Belief, and Price for Uncertainty-Aware LLM Trading](https://arxiv.org/abs/2612.19943v1)**
  - *Xinyue Shen, HaoWen Deng, Xiaoling Hao*
  - `2026-12-12`
  - Large language model (LLM) trading agents increasingly process breaking news and social streams, yet text-mediated pipelines conflate claim veracity, echo-amplified crowd belief, and market pricing, causing costly hype chasing or panic selling. We observe that sustainable event-d…

- **[A Hyper-Metaheuristic for Vehicle Routing Problem with Drones](https://arxiv.org/abs/2612.19939v1)**
  - *Shuo He, Jose Escribano, Panagiotis Angeloudis*
  - `2026-12-12`
  - Vehicle Routing Problems with Drones (VRP-D) optimize routing plans for both trucks and drones in a synchronized manner, creating a strongly coupled decision space that is difficult to perform more efficient searches at practical scales within strict time budgets for heuristic an…

- **[QoSkill: Unifying Skill Selection and Execution for QoS-Aware LLM Agents](https://arxiv.org/abs/2612.19887v1)**
  - *Jingyuan Zheng, Dongjing Wang, Xin Zhang et al.*
  - `2026-12-12`
  - Completing complex tasks with large language model (LLM) agents requires turning reusable capabilities into reliable results with efficient resource use. Skills encapsulate specialized knowledge and workflows. Their delivery quality and resource consumption depend not only on fun…

- **[AI Agent Governance with Formal Verification](https://arxiv.org/abs/2612.19882v1)**
  - *Jie-Jing Shao, Xiao-Wen Yang, Tao Han et al.*
  - `2026-12-12`
  - Institutions deploying AI agents built on large language models (LLMs) need assurance that their rules are followed. Current agent governance is typically model-centric: alignment training and prompt engineering reduce violations but cannot rule them out under hallucination, prom…

- **[Towards Physical Self-Augmentation in Agentic Robots: Artifact Creation for Everyday Interaction](https://arxiv.org/abs/2612.19868v1)**
  - *Yate Ge, Yueran Qi, Weiwei Guo*
  - `2026-12-12`
  - Agentic robots are beginning to improve their own behaviors and even their hardware for predefined tasks, but the bodies of robots deployed in everyday settings stay as shipped, limiting how they adapt to the situations and personal needs of daily life. We introduce physical self…

- **[Are We Testing the Target or the Stub? A Study of LLM-Generated Fuzz Harnesses for Autonomous Driving Software Stack](https://arxiv.org/abs/2612.19864v1)**
  - *Md Wasiul Haque, Sagar Dasgupta, Mizanur Rahman et al.*
  - `2026-12-12`
  - Fuzz testing relies on harnesses that connect generated inputs to the software under test. Large language models (LLMs) increasingly automate harness generation and compiler-guided repair, but successful compilation does not guarantee that the resulting harness exercises its inte…

- **[ChemVerse: Benchmarking Scientific Discovery within Random Worlds](https://arxiv.org/abs/2612.19752v1)**
  - *Zhiyuan Chen, Fan Wang, Chuan Lin et al.*
  - `2026-12-12`
  - Benchmarking scientific discovery is unusually difficult: discovery concerns knowledge beyond the current frontier, whereas objectively scored benchmarks require known ground truth. Replaying historical breakthroughs does not resolve this tension because the discoveries and their…

- **[The Safety Tax Squeeze: Autonomous Post-Training Agents Pass Safety Gates but Forgo Robustness to Unseen Attacks](https://arxiv.org/abs/2612.19734v1)**
  - *Dianyun Wang, Yuhu Shang, Zhifeng Lu et al.*
  - `2026-12-12`
  - R&D agents now run post-training end to end, selecting checkpoints against harm-refusal and benign-compliance release gates. We ask whether passing these gates preserves robustness to attacks the gates do not measure. DualContract-Bench pairs 455 runs over three backbones, three…

- **[Yimao: Goal-Centered Agents for Long-Horizon Tasks in Open Environments](https://arxiv.org/abs/2612.19732v1)**
  - *Chengshuo Zhai, Haoyun Deng, Liye Feng et al.*
  - `2026-12-12`
  - Autonomous LLM agents working over hours or days in open environments remain prone to goal drift and false completion. Inspired by how humans keep complex work anchored to active goals, we introduce Yimao, a goal-centered agent framework that separates persistent goal control fro…

- **[SARA: Stepwise Advisory Agent with Counterfactual Repair Augmentation](https://arxiv.org/abs/2612.19718v1)**
  - *Sang-eun Han, Dae Woong Jo, Seung-won Hwang*
  - `2026-12-12`
  - We introduce SARA (Stepwise Advisory Agent with Counterfactual Repair Augmentation), a dual-agent framework where an advisory agent repairs a failed trajectory from the base agent. Given a failed trajectory, unlike existing work identifying a failed action, SARA identifies a fail…

- **[No Compromise: Performance and Verification in a Certified C Compiler through Typed SSA Refinement](https://arxiv.org/abs/2612.19713v1)**
  - *Feiyang Chen, Cong Wang, Fan Long et al.*
  - `2026-12-12`
  - Certified compilers have long traded performance for soundness, lagging behind mainstream unverified optimizers such as Clang/LLVM. As agentic coding and theorem-proving workflows lower verification costs, we revisit whether this gap is inherent to formal verification or a byprod…

- **[Beyond Loop Escape: Recurrent Horizon Truncation and the Limits of Feature Hijacking in LLM Weight-Space Editing](https://arxiv.org/abs/2612.19633v1)**
  - *Seungki Hong, Taekwang Jang*
  - `2026-12-12`
  - Language-model agents can now edit the weights of another network directly, without an optimizer. On a small reasoning model, such edits end or prevent many of the repetition loops that run its thinking to the token limit, and they raise its benchmark accuracy. A benchmark gain,…

- **[Measuring Contextual Privacy in Post-Trained LLM Agents: From Probabilistic Decisions to Tool Actions](https://arxiv.org/abs/2612.19624v1)**
  - *Siyang Liu, Yanni Han, Bo Li et al.*
  - `2026-12-12`
  - As large language model (LLM) agents increasingly access and transmit information through external tools, ensuring that their actions comply with context-specific privacy norms has become a critical challenge. Given a task, an agent retrieves task-relevant information and determi…

- **[MCP-Web: Effortlessly Exposing Frontend State, Actions, and UIs as Tools to AI Agents at Scale](https://arxiv.org/abs/2612.19621v1)**
  - *Fritz Lekschas, Emily Reif*
  - `2026-12-12`
  - AI agents that operate web apps can increase accessibility and productivity, but users should be able to take over at any point. Such human-AI parity is hard to achieve when agents act through a different path than the user, such as a backend MCP server. We argue that designing a…

- **[AIMS-Matter: An AI Agent for First-Principles Calculations in Materials Science](https://arxiv.org/abs/2612.19557v1)**
  - *Bin Shao, Xinyue Zhang, Huan Li et al.*
  - `2026-12-12`
  - We present AIMS-Matter, an AI agent that lets researchers use natural language to set up and run first-principles calculations. A large language model interprets user requests and plans workflows. AIMS-Matter then calls specialized tools to build atomic structures, prepare and ch…

- **[A Multi-Agent Prover-Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing](https://arxiv.org/abs/2612.19555v1)**
  - *Koushik Ghosh, Avishek Arora, Crispin Velez et al.*
  - `2026-12-12`
  - Root Cause Analysis (RCA) in semiconductor manufacturing is a time-critical process: engineers must trace a downstream yield or metrology excursion back to the upstream tool and sensor that caused it, across many process steps and large volumes of equipment telemetry. Single-pass…

- **[Monitoring Task Information Acquisition from Hindsight Outcomes](https://arxiv.org/abs/2612.19948v1)**
  - *Dimitris Panagopoulos, Adolfo Perrusquía, Weisi Guo*
  - `2026-12-12`
  - Autonomous agents gather observations to establish unknown task answers, yet behavioural signals such as repetition and novelty are unreliable indicators of whether those observations remain informative. Measuring task information directly typically requires an observation likeli…

- **[A Calibrated Canary: Per-Input Verification for Sub-8-Bit KV Compression in On-Device Agents](https://arxiv.org/abs/2612.19731v1)**
  - *Dev Patel, Shis Maheta, Krrish Bhagat et al.*
  - `2026-12-12`
  - An on-device agent's standing memory cost is its key-value (KV) cache, and compressing it below 8 bits is free on one model and catastrophic on another. Per-model schemes are indexed by model and cannot adapt to the input; with weights fixed, tool-call traces are the safest input…

- **[Passive-Action Residual Flow Matching for Agent-Responsive Limit Order Book Simulation](https://arxiv.org/abs/2612.19711v1)**
  - *Ximan Sun, Yanhui Ren, Zhipeng Cao*
  - `2026-12-12`
  - A limit order book simulator may need to support new order sizes after its no-action dynamics have been calibrated. We introduce Passive-Action Residual Flow Matching (PAR-FM), which generates a stochastic no-action trajectory and an action-dependent deviation from the same marke…

- **[Multi-agent Quadruped Cooperation: How Contact Choice and Team Size Affect Delivery](https://arxiv.org/abs/2612.19599v1)**
  - *Shrish Choudhary*
  - `2026-12-12`
  - When a single robot struggles to push an object, an additional robot can help complete the task. While an additional robot can help, the way it is trained and the size of the team heavily influence the task performance. We explore this coordination through a quadruped manipulatio…

- **[Specializing Language Models for Cyber Threat Intelligence Synthesis via AI-Driven Preference Optimization](https://arxiv.org/abs/2612.19522v1)**
  - *Bai Chien Kao, Amin Hass, Benjamin Glen McCarty*
  - `2026-12-12`
  - This paper introduces a novel CTI-Agent designed for private and expert-aligned intelligence synthesis. We propose a multi-scale Direct Preference Optimization (DPO) framework that integrates privacy-preserving techniques with AI-driven preference learning to enhance the synthesi…

- **[Why Do Language Models Walk Away from Profitable Coordination?](https://arxiv.org/abs/2612.20286v1)**
  - *Jingmin An, Qian Wang, Fang Fang*
  - `2026-12-12`
  - In human conventions and classic stag-hunt dilemmas, groups often forfeit mutually profitable cooperation whenever outcome probabilities stay unspoken and a modest sure fallback sits within reach. Instruction-tuned language models fall into the same trap. Across five open-weight…

- **[DxSkill: How Feedback Shapes Clinical Agents' Learning from Experience](https://arxiv.org/abs/2612.20113v1)**
  - *Jiawei Xu, Yiming Xiong, Yining Wu et al.*
  - `2026-12-12`
  - Physicians continually refine their diagnostic reasoning by learning from patient encounters and feedback. Can language-model-based clinical agents similarly turn experience into reusable skills that improve future diagnoses? We introduce DxSkill, a framework in which agents diag…


## Harness  (107)

### AAAI

- **[Style4D-Bench: A Benchmark Suite for 4D Stylization](https://arxiv.org/abs/2508.19243)**
  - *Bei-Qi Chen, S. Shao, Hai-Tang Feng et al.*
  - **AAAI 2025** · `2025-08-26`
  - We introduce Style4D-Bench, the first benchmark suite specifically designed for 4D stylization, with the goal of standardizing evaluation and facilitating progress in this emerging area. Style4D-Bench comprises: 1) a strong baseline that make an initial attempt for 4D stylization…


### ICML

- **[Can Harness Optimization Improve Agents? Generalizable Gains Versus Evaluation Noise](https://openreview.net/forum?id=Ri0rU3rPOS)**
  - **ICML 2025** · OpenReview · `2026-09-18`
  - Harness optimization methods revise an agent’s prompts, tools, memory, and run-
time control without updating model weights. We ask which of their improve-
ments can be distinguished from evaluation noise, and where the reliable ones
come from. We evaluate Meta-Harness, Agentic H…

- **[AURA-Eval: Evaluation Framework for Acting Under Risk Awareness in LLM Agent Trajectories](https://openreview.net/forum?id=9XfH1iAA4W)**
  - **ICML 2025** · OpenReview · `2026-09-18`
  - LLM agents are increasingly taking actions with real consequences, yet safety evaluations often reduce their behavior to a final safe or unsafe outcome, obscuring whether the agent recognized the risk and how it responded. We introduce AURA-Eval, a framework for evaluating whethe…

- **[Rethinking the Evaluation of Harness Evolution for Agents](https://openreview.net/forum?id=QDdWiaNkk2)**
  - **ICML 2025** · OpenReview · `2026-09-17`
  - Harness evolution is an iterative search procedure that repeatedly evaluates and revises candidate harnesses used for LLM agents using task feedback. We revisit the evaluation of such automatic harness evolution procedures and identify two fundamental issues in the protocol. Firs…

- **[PACE-3D: A structure-aware multi-dimensional evaluation framework for codon optimization via AlphaFold2-derived metrics](https://openreview.net/forum?id=5ZPzR0D1Br)**
  - **ICML 2025** · OpenReview · `2026-09-16`
  - Codon optimization is the cornerstone of heterologous protein expression, but current metrics, such as the Codon Adaptation Index (CAI), only focus on translation elongation rates and ignore the complex coupling between translation dynamics and co-translational folding. Therefore…

- **[FinancialAuditBench: Benchmark Construction under Differential Privacy Using Real-World Priors](https://openreview.net/forum?id=RKKGxm7O4L)**
  - **ICML 2025** · OpenReview · `2026-09-16`
  - As AI agents are becoming widely adopted in the financial services industry, careful measurement is essential to understand where they can be reliably deployed and where oversight and professional review remain necessary. Such measurement, however, is constrained by limited acces…

- **[Answers Without the Model: Harness Failures and a Zero-Cost Noise Floor for Small-Scale LLM Evaluation](https://openreview.net/forum?id=MXxiEnXvTw)**
  - *{'username': '~Satoshi_Akiyama1', 'fullname': 'Satoshi Akiyama', 'institutions': [{'name': 'Independent', 'domain': 'independent-researcher.org', 'country': 'JP'}]}*
  - **ICML 2025** · OpenReview · `2026-09-02`
  - When an LLM evaluation harness is written by the same person who reads its output, its defects arrive disguised as findings. In one such programme (20 waves, 79,021 rows, one consumer GPU), three defects produced apparent findings: distractors reconstructed the answer, an answer…

- **[AgenticRag-R1: Agentic Reinforcement Learning with Stack Memory for Multi-Step Reasoning, Retrieval and Memorizing](https://arxiv.org/abs/2608.29622)**
  - *{'fullname': 'Xinke Jiang', 'username': ''}, {'fullname': 'Yue Fang', 'username': ''}, {'fullname': 'Zhibang Yang', 'username': ''} et al.*
  - **ICML 2025** · OpenReview · `2026-08-01`
  - Retrieval-Augmented Generation (RAG) improves the factuality of large language models (LLMs), yet existing RAG systems often struggle with complex, multi-step reasoning that requires adaptive retrieval and continuous revision of intermediate contexts. Recent reinforcement learnin…

- **[Fine-grained evaluation framework](https://openreview.net/forum?id=QN99ISIzmA)**
  - **ICML 2025** · OpenReview · `2026-07-23`

- **[A Reproducible Evaluation Framework for PHM with some Opportunities for Stronger Protocol Evaluation](https://openreview.net/forum?id=1IDZQ4LN7q)**
  - **ICML 2025** · OpenReview · `2026-07-11`

- **[Harness Engineering for LLM Agents: A Survey of Harness Component Taxonomy, Evaluation, and Model--Harness Coevolution](https://openreview.net/forum?id=1VJLY0hAFT)**
  - **ICML 2025** · OpenReview · `2026-07-03`
  - As large language model-driven autonomous agents are increasingly deployed in real-world long-horizon, open-environment tasks, foundation models expose systematic capability gaps in context retention, reliable tool invocation, persistent state management, and multi-step execution…

- **[Accept: Valuable process-level evaluation framework for LLM discovery agents](https://openreview.net/forum?id=UlKWRADnxG)**
  - **ICML 2025** · OpenReview · `2026-06-28`

- **[An interesting evaluation framework applied to limited models](https://openreview.net/forum?id=1PCFV26aTG)**
  - **ICML 2025** · OpenReview · `2026-06-27`

- **[Scientific synthesis evaluation with a leakage-mitigating harness](https://openreview.net/forum?id=74goGTT5yg)**
  - **ICML 2025** · OpenReview · `2026-06-26`

- **[Interesting harness benchmark with many domains, but with unclear details](https://openreview.net/forum?id=KbBQlljXj9)**
  - **ICML 2025** · OpenReview · `2026-06-26`

- **[When Are Multimodal Predictions Biologically Supported? A Diagnostic Evaluation Framework](https://openreview.net/forum?id=vIJ0IZjKoN)**
  - **ICML 2025** · OpenReview · `2026-06-26`

- **[Promising evaluation framework, but evidence for harness-selection claims is limited](https://openreview.net/forum?id=yeXtThIaJa)**
  - **ICML 2025** · OpenReview · `2026-06-25`

- **[Review for the paper ClawBenchPro: Benchmarking How Well Agent Harnesses Work](https://openreview.net/forum?id=sYCTp3rsDS)**
  - **ICML 2025** · OpenReview · `2026-06-24`

- **[Evaluation of IDEAFix: Evaluation Framework for Creative Defixation Prompting in LLMs](https://openreview.net/forum?id=TnNXFg3bkD)**
  - **ICML 2025** · OpenReview · `2026-06-24`

- **[A thoughtful and well-validated evaluation framework for motion forecasting, but the interpretation of “reliance” requires caution](https://openreview.net/forum?id=tNsHeDNIhV)**
  - **ICML 2025** · OpenReview · `2026-06-24`

- **[The paper presents a valuable fraud-evaluation benchmark grounded in real U.S. court cases, but its task design, scenario formulation, and LLM-as-judge validation need clearer justification.](https://openreview.net/forum?id=XJV0YOMvw8)**
  - **ICML 2025** · OpenReview · `2026-06-13`

- **[The Scaffold Effect in Coding Agents: Harness Choice as a Hidden Variable in Coding-Agent Evaluation](https://openreview.net/forum?id=1sqKRqsaE9)**
  - *Naman Vats, Oleg Aleksandrovich Golev*
  - **ICML 2025** · OpenReview · `2026-06-10`
  - Public leaderboards for coding agents typically rank systems by model name and pass rate, while the surrounding harness—the scaffold that issues tools, manages context, and decides when to stop—is often under-specified. Model-to-model comparison is valid when the harness is fixed…

- **[Clustering-based Prompt Optimization for LLM Evaluation](https://openreview.net/forum?id=vLGZhWJW3i)**
  - *Jinyoung Kim, Sun Kim, Inho Kang*
  - **ICML 2025** · OpenReview · `2026-06-10`
  - LLM evaluators (``AI judges'') increasingly stand in for human raters in search-quality pipelines, but their agreement with humans is fragile to how the scoring rubric is worded. We study how to optimize that rubric under a fixed budget of expert labels and evaluation calls, comp…

- **[Agentic Evaluation Framework for Option Trading](https://openreview.net/forum?id=OAxCMnrFbJ)**
  - **ICML 2025** · OpenReview · `2026-06-08`

- **[FairCoder: Probing LLM Bias in High-Stakes Decision Making via Coding Tasks](https://openreview.net/forum?id=n7Mk11IVX8)**
  - *Yongkang Du, Jen-tse Huang, Jieyu Zhao et al.*
  - **ICML 2025** · OpenReview · `2026-06-03`
  - Large language models (LLMs) are increasingly used in high-stakes decisions such as hiring and college admissions, making their social bias a critical concern. While LLMs are trained to refuse explicitly biased requests, bias can be leaked implicitly during LLM planning and reaso…

- **[Operational Reframing and Approval-Framed Delegation in Multi-Agent LLM Safety](https://openreview.net/forum?id=7UXZAFMvpZ)**
  - *Lifei Liu, Haoran Yu, Xiaochong Jiang et al.*
  - **ICML 2025** · OpenReview · `2026-05-26`
  - Safety evaluations of multi-agent LLM systems often compare a direct prompt against a planner-executor pipeline and report the difference as a single "pipeline effect." This aggregate hides
  several simultaneous changes: harmful intent may be recast as plausible operational work…

- **[Towards Direct Evaluation of Harness Optimizers via Priority Ranking](https://openreview.net/forum?id=WSQLJ0m6kS)**
  - *Kai Tzu-iunn Ong, Minseok Kang, Dongwook Choi et al.*
  - **ICML 2025** · OpenReview · `2026-05-05`
  - Harness optimization enables automated agent creation by having an optimizer agent iteratively update the harness of target agents. Despite its success, current studies evaluate optimizers solely by observing target agents' performance gains. This indirect end-improvement evaluat…

- **[Toward Trustworthy LLM–GNN Fusion: A Fusion-Aware Evaluation and Reporting Framework](https://openreview.net/forum?id=urfkW0BNuO)**
  - *Zhifei Hu, Alexandra I. Cristea*
  - **ICML 2025** · OpenReview · `2026-05-02`
  - Hybrid LLM–GNN systems are often evaluated primarily through task accuracy, which can obscure whether improvements arise from genuine
cross-modal interaction or from a dominant single modality. We propose a fusion-aware evaluation framework that attributes gains relative to
unimo…

- **[Towards Direct Evaluation of Harness Optimizers via Priority Ranking](https://arxiv.org/abs/2605.22505)**
  - *{'fullname': 'Kai Tzu-iunn Ong', 'username': ''}, {'fullname': 'Minseok Kang', 'username': ''}, {'fullname': 'Dongwook Choi', 'username': ''} et al.*
  - **ICML 2025** · OpenReview · `2026-05-01`
  - Harness optimization enables automated agent creation by having an optimizer agent iteratively update the harness of target agents. Despite its success, current studies evaluate optimizers solely by observing target agents' performance gains. This indirect end-improvement evaluat…

- **[The Tool Illusion: Rethinking Tool Use in Web Agents](https://openreview.net/forum?id=gQwin40zgt)**
  - *Renze Lou, Baolin Peng, Wenlin Yao et al.*
  - **ICML 2025** · OpenReview · `2026-03-14`
  - As web agents rapidly evolve, an increasing body of work has moved beyond conventional atomic browser interactions and explored tool use as a higher-level action paradigm. Although prior studies have shown the promise of tools, their conclusions are often drawn from limited exper…

- **[Locomo-Plus: Beyond-Factual Cognitive Memory Evaluation Framework for LLM Agents](https://openreview.net/forum?id=QGJrLaES6h)**
  - *{'fullname': 'Yifei Li', 'username': ''}, {'fullname': 'Weidong Guo', 'username': ''}, {'fullname': 'Lingling Zhang', 'username': ''} et al.*
  - **ICML 2025** · OpenReview · `2026-01-01`
  - Long-term conversational memory is a core capability for LLM-baseddialogue systems, yet existing benchmarks and evaluation protocolsprimarily focus on surface-level factual recall.In realistic interactions, appropriate responses often depend onimplicit constraints such as user st…

- **[Conversational Agents: A Framework for Evaluation (CAFE) (Dagstuhl Perspectives Workshop 24352)](https://openreview.net/forum?id=rpLDo1d8oU)**
  - *{'fullname': 'Christine Bauer', 'username': '~Christine_Bauer1'}, {'fullname': 'Li Chen'}, {'fullname': 'Nicola Ferro'} et al.*
  - **ICML 2025** · OpenReview · `2025-12-19`
  - During the workshop, we deeply discussed what CONversational Information ACcess (CONIAC) is and its unique features, proposing a world model abstracting it, and defined the Conversational Agents Framework for Evaluation (CAFE) for the evaluation of CONIAC systems, consisting of s…

- **[Evaluate on lm-evaluation-harness](https://openreview.net/forum?id=DBgYQiFOjb)**
  - **ICML 2025** · OpenReview · `2025-11-29`

- **[Benchmark Profiling: Mechanistic Diagnosis of LLM Benchmarks](https://arxiv.org/abs/2510.01232)**
  - *Dongjun Kim, Gyuho Shim, Yongchan Chun et al.*
  - **ICML 2025** · OpenReview · `2025-10-01`
  - Large Language Models are commonly judged by their scores on standard benchmarks, yet such scores often overstate real capability since they mask the mix of skills a task actually demands. For example, ARC is assumed to test reasoning, while HellaSwag is designed to evaluate comm…

- **[FinTSBridge: A New Evaluation Suite for Real-world Financial Prediction with Advanced Time Series Models](https://openreview.net/forum?id=b3xZoZcW1J)**
  - *Yanlong Wang, Jian Xu, Tiantian Gao et al.*
  - **ICML 2025** · OpenReview · `2025-09-25`
  - Despite the growing attention to time series forecasting in recent years, many studies have proposed various solutions to address the challenges encountered in time series prediction, aiming to improve forecasting performance. However, the strategic interactions inherent in finan…

- **[AU-Harness: An Open-Source Toolkit for Holistic Evaluation of AudioLLMs](https://openreview.net/forum?id=3eoCXVxvbZ)**
  - *Hoang H Nguyen, Sidharth Surapaneni, Akshay Kalkunte Suresh et al.*
  - **ICML 2025** · OpenReview · `2025-09-17`
  - Large Audio Language Models (LALMs) are rapidly advancing, but evaluating them remains challenging due to inefficient toolkits that limit fair comparison and systematic assessment. Current frameworks suffer from three critical issues: slow processing that bottlenecks large-scale…

- **[CTBench: Cryptocurrency Time Series Generation Benchmark](https://openreview.net/forum?id=RzT2sombPD)**
  - *Yihao Ang, Qiang Wang, Qiang Huang et al.*
  - **ICML 2025** · OpenReview · `2025-09-17`
  - Synthetic time series are vital for data augmentation, stress testing, and prototyping in quantitative finance. Yet in cryptocurrency markets, characterized by 24/7 trading, extreme volatility, and rapid regime shifts, existing Time Series Generation (TSG) methods and benchmarks…

- **[Prompt Genotyping: Quantifying the Evaluation Gap Between Synthetic Benchmarks and Real LLM Performance](https://openreview.net/forum?id=WCNAcIKREG)**
  - *Sohum Mehta, Saaketh Bhojanam*
  - **ICML 2025** · OpenReview · `2025-09-05`
  - LLM evaluation relies heavily on synthetic benchmarks, but how well do these predict real-world performance? We introduce Prompt Genotyping, a framework treating prompts as measurable ''genomes'' of 14 linguistic features to predict LLM ''phenotypes'' (performance outcomes). Usin…

- **[The Social Laboratory: A Psychometric Framework for Multi-Agent LLM Evaluation](https://openreview.net/forum?id=5Larp1U1Mq)**
  - *Zarreen Reza*
  - **ICML 2025** · OpenReview · `2025-09-05`
  - As Large Language Models (LLMs) transition from static tools to autonomous agents, traditional evaluation benchmarks that measure performance on downstream tasks are becoming insufficient. These methods fail to capture the emergent social and cognitive dynamics that arise when ag…

- **[RADAR: Mechanistic Pathways for Detecting Data Contamination in LLM Evaluation](https://openreview.net/forum?id=d0di5jC9kb)**
  - *Ashish Kattamuri, Harshwardhan Fartale, Arpita Vats et al.*
  - **ICML 2025** · OpenReview · `2025-09-05`
  - Data contamination poses a significant challenge to reliable LLM evaluation, where models may achieve high performance by memorizing training data rather than demonstrating genuine reasoning capabilities. We introduce RADAR (Recall vs. Reasoning Detection through Activation Repre…

- **[Improving Automated LLM Evaluation by Introducing Personas in LLM Red-Teaming](https://openreview.net/forum?id=Q3zYGHp2hl)**
  - *Wesley Deng, Sunnie S. Y. Kim, Akshita Jha et al.*
  - **ICML 2025** · OpenReview · `2025-09-04`
  - Recent developments in AI safety and Responsible AI research have called for red-teaming methods that can effectively surface potential risks posed by LLMs. Many of these calls have emphasized how the identities and backgrounds of red-teamers can shape their red-teaming strategie…

- **[When Benchmarks Age: Temporal Misalignment through Large Language Model Factuality Evaluation](https://openreview.net/forum?id=WRMjVoJfCY)**
  - *Xunyi Jiang, Dingyi Chang, Xin Xu*
  - **ICML 2025** · OpenReview · `2025-09-04`
  - The rapid evolution of large language models (LLMs) and the real world has outpaced the static nature of widely used evaluation benchmarks, raising concerns about their reliability for evaluating LLM factuality. While substantial works continue to rely on the popular but old benc…

- **[Rethinking MCQ Benchmarks: Mandatory Reasoning Evaluation Reveals Significant Performance Drops in Large Language Models](https://openreview.net/forum?id=U0WNteGf73)**
  - *Yue Zhang, Nhan Nguyen*
  - **ICML 2025** · OpenReview · `2025-09-04`
  - Rigorous evaluation of Large Language Models (LLMs) is critical for their adoption in high-stakes applications, particularly in highly technical domains that require deep expertise and specialized training. The proliferation of LLMs from various providers further underscores the…

- **[Toward Community-Driven Agents for Machine Learning Engineering](https://openreview.net/forum?id=aKChEjaJpZ)**
  - *Sijie Li, Weiwei Sun, Shanda Li et al.*
  - **ICML 2025** · OpenReview · `2025-09-03`
  - Large language model-based machine learning (ML) agents have shown great promise in automating ML research.
However, existing agents typically operate in isolation on a given research problem, without engaging with the broader research community, where human researchers often gai…

- **[Who Routes the Router: Rethinking the Evaluation of LLM Routing Systems](https://openreview.net/forum?id=EEPostHMtF)**
  - *Jiayi Yuan, Yifan Lu, Rixin Liu et al.*
  - **ICML 2025** · OpenReview · `2025-09-03`
  - The growing ecosystem of Large Language Models (LLMs) with diverse capabilities and costs has motivated the need for LLM routing systems that dynamically select the most appropriate model for each query.
Evaluating these routing systems is important yet inherently challenging due…

- **[Data Centric Guard (DC-Guard) - A Framework for Trustworthy LLM Evaluation](https://openreview.net/forum?id=4mqbmnWYAm)**
  - *Vishnu Vardhan Yadoji*
  - **ICML 2025** · OpenReview · `2025-09-03`
  - In the current era, Large Language Models (LLMs) continue to achieve remarkable results yet their evaluation is increasingly undermined by data-centric challenges such as contamination, memorization and benchmark bias which threaten the reliability of reported performance. To add…

- **[Multi-Agent-as-Judge: Aligning LLM-Agent-Based Automated Evaluation with Multi-Dimensional Human Evaluation](https://openreview.net/forum?id=7AetgL7eVL)**
  - *Jiaju Chen, Yuxuan Lu, Xiaojie Wang et al.*
  - **ICML 2025** · OpenReview · `2025-08-31`
  - Nearly all human work is collaborative; thus, the evaluation of real-world NLP applications often requires multiple dimensions that align with diverse human perspectives. As real human evaluator resources are often scarce and costly, the emerging “LLM-as-a-judge” paradigm sheds l…

- **[From Many Voices to One: Statistically Principled Aggregation of LLM Judges](https://openreview.net/forum?id=XdcofpTCyq)**
  - *Jitian Zhao, Changho Shin, Tzu-Heng Huang et al.*
  - **ICML 2025** · OpenReview · `2025-08-29`
  - LLM-as-a-judge---often with multiple judges---is now the standard for scalable model evaluation, yet judge biases and correlations can amplify errors. We cast aggregation as inference in a latent-factor Markov random field that jointly models a latent true-quality variable, inter…

- **[RAFFLES: Reasoning-based Attribution of Faults for LLM Systems](https://openreview.net/forum?id=0oxelK4W6c)**
  - *Chenyang Zhu, Spencer Hong, Jingyu Wu et al.*
  - **ICML 2025** · OpenReview · `2025-08-29`
  - We have reached a critical roadblock in the development and enhancement of long-horizon, multi-component LLM agentic systems: it is incredibly tricky to identify where these systems breakdown and why. Evaluation capabilities that currently exist today (e.g., single pass LLM-as-a-…

- **[H-DDx: A Hierarchical Evaluation Framework for Differential Diagnosis](https://openreview.net/forum?id=gTq3VkpBvN)**
  - *Seungseop Lim, Gibaeg Kim, Hyunkyung Lee et al.*
  - **ICML 2025** · OpenReview · `2025-08-29`
  - An accurate differential diagnosis (DDx) is essential for patient care, shaping therapeutic decisions and influencing outcomes. Recently, Large Language Models (LLMs) have emerged as promising tools to support this process by generating a DDx list from patient narratives. However…

- **[MermaidSeqBench: An Evaluation Benchmark for LLM-to-Mermaid Sequence Diagram Generation](https://openreview.net/forum?id=cGXircO5gy)**
  - *Basel Shbita, Farhan Ahmed, Chad DeLuca*
  - **ICML 2025** · OpenReview · `2025-08-25`
  - Large language models (LLMs) have demonstrated excellent capabilities in generating structured diagrams from natural language descriptions. In particular, they have shown great promise in generating sequence diagrams for software engineering, typically represented in a text-based…

- **[Conversational Agents: A Framework for Evaluation (CAFE)](https://openreview.net/forum?id=s4QQ6uxQcx)**
  - *{'fullname': 'Christine Bauer', 'username': '~Christine_Bauer1'}, {'fullname': 'Li Chen'}, {'fullname': 'Nicola Ferro'} et al.*
  - **ICML 2025** · OpenReview · `2025-03-19`
  - This report documents the program and the outcomes of the Dagstuhl Perspectives Workshop 24352, "Conversational Agents: A Framework for Evaluation (CAFE)", which brought together 22 distinguished researchers and practitioners from 12 countries. In this workshop, a new framework f…

- **[Benchmark Profiling: Mechanistic Diagnosis of LLM Benchmarks](https://openreview.net/forum?id=y4asE42Dmi)**
  - *{'fullname': 'Dongjun Kim', 'username': ''}, {'fullname': 'Gyuho Shim', 'username': '~Gyuho_Shim1'}, {'fullname': 'Yongchan Chun', 'username': '~Yongchan_Chun1'} et al.*
  - **ICML 2025** · OpenReview · `2025-01-01`
  - Large Language Models are commonly judged by their scores on standard benchmarks, yet such scores often overstate real capability since they mask the mix of skills a task actually demands. For example, ARC is assumed to test reasoning, while HellaSwag is designed to evaluate comm…

- **[Evaluation framework for copyright takedowns](https://openreview.net/forum?id=Esv8SwwkjG)**
  - **ICML 2025** · OpenReview · `2024-07-25`

- **[eva: Evaluation framework for pathology foundation models](https://openreview.net/forum?id=FNBQOPj18N)**
  - *kaiko.ai, Ioannis Gatopoulos, Nicolas Känzig et al.*
  - **ICML 2025** · OpenReview · `2024-04-05`
  - In computational pathology, self-supervised learning trained models surpass supervised ones in scale and performance. However, the benchmarking of these models remains a challenge due to the diversity in tasks and evaluation methods. To address this, we introduce eva (available a…

- **[ChEF: A Comprehensive Evaluation Framework for Standardized Assessment of Multimodal Large Language Models](https://openreview.net/forum?id=ClqyY6Bvb7)**
  - *Zhelun Shi, Zhipin Wang, Hongxing Fan et al.*
  - **ICML 2025** · OpenReview · `2023-09-15`
  - Multimodal Large Language Models (MLLMs) have shown impressive abilities in interacting with visual content with myriad potential downstream tasks. However, even though a list of benchmarks has been proposed, the capabilities and limitations of MLLMs are still not comprehensively…


### ICLR

- **[MCP-SafetyBench: A Benchmark for Safety Evaluation of Large Language Models with Real-World MCP Servers](https://arxiv.org/abs/2512.15163)**
  - *Xuan Zong, Zhiqi Shen, Lei Wang et al.*
  - **ICLR 2025** · `2025-12-17`
  - Large language models (LLMs) are evolving into agentic systems that reason, plan, and operate external tools. The Model Context Protocol (MCP) is a key enabler of this transition, offering a standardized interface for connecting LLMs with heterogeneous tools and services. Yet MCP…

- **[IVEBench: Modern Benchmark Suite for Instruction-Guided Video Editing Assessment](https://arxiv.org/abs/2510.11647)**
  - *Yi-Nan Chen, Jiang-Ning Zhang, Teng Hu et al.*
  - **ICLR 2025** · `2025-10-13`
  - Instruction-guided video editing has emerged as a rapidly advancing research direction, offering new opportunities for intuitive content transformation while also posing significant challenges for systematic evaluation. Existing video editing benchmarks fail to support the evalua…

- **[MME-Emotion: A Holistic Evaluation Benchmark for Emotional Intelligence in Multimodal Large Language Models](https://arxiv.org/abs/2508.09210)**
  - *Fan Zhang, Ze-Bang Cheng, Chong Deng et al.*
  - **ICLR 2025** · `2025-08-11`
  - Recent advances in multimodal large language models (MLLMs) have catalyzed transformative progress in affective computing, enabling models to exhibit emergent emotional intelligence. Despite substantial methodological progress, current emotional benchmarks remain limited, as it i…

- **[AnesSuite: A Comprehensive Benchmark and Dataset Suite for Anesthesiology Reasoning in LLMs](https://arxiv.org/abs/2504.02404)**
  - *Xiang Feng, Wen-Tao Jiang, Zeng-Mao Wang et al.*
  - **ICLR 2025** · `2025-04-03`
  - The application of large language models (LLMs) in the medical field has garnered significant attention, yet their reasoning capabilities in more specialized domains like anesthesiology remain underexplored. To bridge this gap, we introduce AnesSuite, the first comprehensive data…

- **[SocialJax: An Evaluation Suite for Multi-agent Reinforcement Learning in Sequential Social Dilemmas](https://arxiv.org/abs/2503.14576)**
  - *Zi-Hao Guo, Shu-Qing Shi, Richard Willis et al.*
  - **ICLR 2025** · `2025-03-18`
  - Sequential social dilemmas pose a significant challenge in the field of multi-agent reinforcement learning (MARL), requiring environments that accurately reflect the tension between individual and collective interests. Previous benchmarks and environments, such as Melting Pot, pr…


### CVPR

- **[I2I-Bench: A Comprehensive Benchmark Suite for Image-to-Image Editing Models](https://arxiv.org/abs/2512.04660)**
  - *Jun-Tong Wang, Jia-Rui Wang, Hui-Yu Duan et al.*
  - **CVPR 2025** · `2025-12-04`
  - Image editing models are advancing rapidly, yet comprehensive evaluation remains a significant challenge. Existing image editing benchmarks generally suffer from limited task scopes, insufficient evaluation dimensions, and heavy reliance on manual annotations, which significantly…

- **[Forensics-Bench: A Comprehensive Forgery Detection Benchmark Suite for Large Vision Language Models](https://arxiv.org/abs/2503.15024)**
  - *Jin Wang, Cheng-Hui Lv, Xian Li et al.*
  - **CVPR 2025** · `2025-03-19`
  - Recently, the rapid development of AIGC has significantly boosted the diversities of fake media spread in the Internet, posing unprecedented threats to social security, politics, law, and etc. To detect the ever-increasingly diverse malicious fake media in the new era of AIGC, re…


### KDD

- **[Agent-Diff: Benchmarking LLM Agents on Enterprise API Tasks via Code Execution with State-Diff-Based Evaluation](https://arxiv.org/abs/2602.11224)**
  - *Hubert M. Pysklo, Artem Zhuravel, Patrick Watson*
  - **KDD 2026** · `2026-02-11`
  - We present Agent-Diff, a novel benchmarking framework for evaluating agentic Large Language Models (LLMs) on real-world productivity software API tasks via code execution. Agentic LLM performance varies due to differences in models, external tool access, prompt structures, and ag…

- **[MultiTab: A Comprehensive Benchmark Suite for Multi-Dimensional Evaluation in Tabular Domains](https://arxiv.org/abs/2505.14312)**
  - *Kyungeun Lee, Moonjung Eo, Hye-Seung Cho et al.*
  - **KDD 2025** · `2025-05-20`
  - Despite the widespread use of tabular data in real-world applications, most benchmarks rely on average-case metrics, which fail to reveal how model behavior varies across diverse data regimes. To address this, we propose MultiTab, a benchmark suite and evaluation framework for mu…


### ACL

- **[A Specification-Driven Framework for AI-Assisted Legacy Software Modernization: Understand, Modernize, Validate](https://arxiv.org/abs/2612.22166v1)**
  - *Enkhzol Dovdon, Marc Hutten, Cor Stienstra et al.*
  - **ACL** · `2026-12-14`
  - AI coding agents can multiply the coding activity without comparable gains in the shipped software. Legacy modernization compounds this challenge: teams must recover institutional knowledge and establish which behaviors to preserve before they can trust a replacement. We present…

- **[InfraMaint: Can Coding Agents Maintain Low-Resource AI Infrastructure?](https://arxiv.org/abs/2612.20437v1)**
  - *Jiawei Liu, Can Chen, Zhuo Li et al.*
  - **ACL** · `2026-12-13`
  - Coding agents have progressed rapidly on GPU-based AI infrastructure, yet their effectiveness on low-resource accelerators such as NPUs remains unclear. Existing benchmarks mostly evaluate isolated kernels or mature GPU repositories, leaving real-world maintenance on these platfo…

- **[Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes](https://arxiv.org/abs/2612.20880v1)**
  - *Zhiyu Li, Pengfei Chen, Kaiwen Duan et al.*
  - **ACL** · `2026-12-13`
  - Existing robotic manipulation benchmarks primarily focus on simple, single-target tasks in sparse scenes, offering limited coverage of real-world occlusion, restricted clearance, and collision risks. Moreover, existing evaluations often emphasize task success, failing to adequate…

- **[AfriSpeech-MultiBench: A Verticalized Multidomain Multicountry Benchmark Suite for African Accented English ASR](https://arxiv.org/abs/2511.14255)**
  - *Gabrial Zencha Ashungafac, M. Sanni, Busayo Awobade et al.*
  - **ACL 2025** · `2025-11-18`
  - Recent advances in speech-enabled AI, including Google's NotebookLM and OpenAI's speech-to-speech API, are driving widespread interest in voice interfaces globally. Despite this momentum, there exists no publicly available application-specific model evaluation that caters to Afri…

- **[SecureWebArena: A Holistic Security Evaluation Benchmark for LVLM-based Web Agents](https://arxiv.org/abs/2510.10073)**
  - *Zong-Hao Ying, Yang-Guang Shao, Jian-Le Gan et al.*
  - **ACL 2025** · `2025-10-11`
  - Large vision-language model (LVLM)-based web agents are emerging as powerful tools for automating complex online tasks. However, when deployed in real-world environments, they face serious security risks, motivating the design of security evaluation benchmarks. Existing benchmark…

- **[Beyond N-Grams: Rethinking Evaluation Metrics and Strategies for Multilingual Abstractive Summarization](https://arxiv.org/abs/2507.08342)**
  - *Itai Mondshine, Tzuf Paz-Argaman, Reut Tsarfaty*
  - **ACL 2025** · `2025-07-10`
  - Automatic n-gram based metrics such as ROUGE are widely used for evaluating generative tasks such as summarization. While these metrics are considered indicative (even if imperfect) of human evaluation for English, their suitability for other languages remains unclear. To address…

- **[CiteEval: Principle-Driven Citation Evaluation for Source Attribution](https://arxiv.org/abs/2506.01829)**
  - *Yumo Xu, Peng Qi, Ji-Fan Chen et al.*
  - **ACL 2025** · `2025-06-02`
  - Citation quality is crucial in information-seeking systems, directly influencing trust and the effectiveness of information access. Current evaluation frameworks, both human and automatic, mainly rely on Natural Language Inference (NLI) to assess binary or ternary supportiveness…

- **[DocAgent: A Multi-Agent System for Automated Code Documentation Generation](https://arxiv.org/abs/2504.08725)**
  - *Dayu Yang, Antoine Simoulin, Xin Qian et al.*
  - **ACL 2025** · `2025-04-11`
  - High-quality code documentation is crucial for software development especially in the era of AI. However, generating it automatically using Large Language Models (LLMs) remains challenging, as existing approaches often produce incomplete, unhelpful, or factually incorrect outputs…

- **[SEA-HELM: Southeast Asian Holistic Evaluation of Language Models](https://arxiv.org/abs/2502.14301)**
  - *Yosephine Susanto, Adithya Venkatadri Hulagadri, J. Montalan et al.*
  - **ACL 2025** · `2025-02-20`
  - With the rapid emergence of novel capabilities in Large Language Models (LLMs), the need for rigorous multilingual and multicultural benchmarks that are integrated has become more pronounced. Though existing LLM benchmarks are capable of evaluating specific capabilities of LLMs i…


### EMNLP

- **[From KMMLU-Redux to Pro: A Professional Korean Benchmark Suite for LLM Evaluation](https://arxiv.org/abs/2507.08924)**
  - *Seokhee Hong, SunKyoung Kim, Gui-Jin Son et al.*
  - **EMNLP 2025** · `2025-07-11`
  - The development of Large Language Models (LLMs) requires robust benchmarks that encompass not only academic domains but also industrial fields to effectively evaluate their applicability in real-world scenarios. In this paper, we introduce two Korean expert-level benchmarks. KMML…

- **[BenchMAX: A Comprehensive Multilingual Evaluation Suite for Large Language Models](https://arxiv.org/abs/2502.07346)**
  - *Xu Huang, Wenhao Zhu, Han-Xu Hu et al.*
  - **EMNLP 2025** · `2025-02-11`
  - Previous multilingual benchmarks focus primarily on simple understanding tasks, but for large language models(LLMs), we emphasize proficiency in instruction following, reasoning, long context understanding, code generation, and so on. However, measuring these advanced capabilitie…


### NAACL

- **[Automatic Evaluation of Healthcare LLMs Beyond Question-Answering](https://arxiv.org/abs/2502.06666)**
  - *Anna Arias-Duart, P. A. Martin-Torres, Daniel Hinjos et al.*
  - **NAACL 2025** · `2025-02-10`
  - Current Large Language Models (LLMs) benchmarks are often based on open-ended or close-ended QA evaluations, avoiding the requirement of human labor. Close-ended measurements evaluate the factuality of responses but lack expressiveness. Open-ended capture the model's capacity to…


### Other / arXiv

- **[ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution](https://arxiv.org/abs/2612.18323)**
  - *Teng Wang, Qiqiang Lin, Hongjiang Chen et al.*
  - 🤗 · `2026-12-11`

- **[Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents](https://arxiv.org/abs/2612.22220v1)**
  - *Yan Wang, Guo Chen, Yijun Lu et al.*
  - `2026-12-14`
  - An agent may realize that an observation matters only after it has disappeared from context. We introduce Endless-Context-Manager, a DeepSeek Harness (DSH) plugin that delegates memory management to a long-lived subagent. While the main agent works, the Context Manager records fi…

- **[Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents](https://arxiv.org/abs/2612.22025v1)**
  - *Nanbeige Lab, :, Chen Yang et al.*
  - `2026-12-14`
  - We present Nanbeige4.3-3B, a compact model built on a Looped Transformer architecture with only 3B non-embedding parameters that delivers strong agentic and reasoning capabilities. Building on Nanbeige4.2-3B, we use Nanbeige4.3-33B as the teacher to strengthen the compact model's…

- **[Slurmtainer: Safer Agentic Supercomputer Use in Userland](https://arxiv.org/abs/2612.21776v1)**
  - *Jeffrey Kelling, René Widera, Julian Lenz et al.*
  - `2026-12-14`
  - Autonomous agents driven by large language models increasingly do research-adjacent tasks, and work best where a machine can check their work. Supercomputing is the next frontier: setting up a software stack, tuning a simulation or applying a published method are tasks that resea…

- **[Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents](https://arxiv.org/abs/2612.21511v1)**
  - *Yuqing Yang, Wang Bill Zhu, Xinyue Cui et al.*
  - `2026-12-14`
  - Users who hand a task to an LLM-based agent often depend on its final message to learn how the work went. We ask whether this message discloses the agent's deviations, anything it does that the user would not expect and that could lead them to the wrong decisions if they are not…

- **[Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp](https://arxiv.org/abs/2612.21445v1)**
  - *Aravindan Ilango, Miriam Pena, Iurii Chuiko et al.*
  - `2026-12-14`
  - Operating large-scale online services is costly and knowledge-intensive: failures cascade along service dependencies and across regions, often surfacing far from their cause, and diagnosing them requires correlating metrics, logs, and continuous code and configuration changes acr…

- **[ArtRL: Adaptively Rewriting Tasks Online for Agentic RL](https://arxiv.org/abs/2612.21970v1)**
  - *Yichuan Wang, Zhifei Li, Fangzhou Zhao et al.*
  - `2026-12-14`
  - Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of reach stay unsolved; neither provides a learning signal, and performance plateaus. We introduce ArtRL…

- **[MARL-CD: Cooperative Multi-Agent Reinforcement Learning for Causal Discovery](https://arxiv.org/abs/2612.21466v1)**
  - *Yuan Le*
  - `2026-12-14`
  - Score-based causal discovery from observational data seeks a directed acyclic graph (DAG) minimizing a regularized goodness-of-fit score over a super-exponential search space. Existing single-agent reinforcement learning (RL) methods face sharp trade-offs: one-shot graph decoders…

- **[QuantModelBench: Can AI Agents Build Financial Models That Generalize?](https://arxiv.org/abs/2612.22068v1)**
  - *Jincen Luo, Rui Gao, Hao Liang et al.*
  - `2026-12-14`
  - Existing financial LLM benchmarks mainly test reasoning over financial reports and tables or translating specified strategies into executable code. These tasks assess financial understanding and reliable execution, leaving open whether agents can independently construct financial…

- **[From Persuasion to Unauthorized Action: Agent-Targeted Social Engineering in Organizational AI Systems](https://arxiv.org/abs/2612.21905v1)**
  - *Minjung Park, Soyoun Kim, Jungbin Shin et al.*
  - `2026-12-14`
  - As AI agents increasingly interpret organizational requests and execute consequential actions through connected tools, socially persuasive information in such communications may lead to unauthorized operational behavior. This study introduces Agent-targeted Social Engineering as…

- **[One, Two, Too Many: Evaluating Spatial Object Counts in Recent Text-to-Image Diffusion Models](https://arxiv.org/abs/2612.21854v1)**
  - *René Peinl, Vincent Tischler*
  - `2026-12-14`
  - Object counting remains one of the weakest capabilities of text-to-image (T2I) diffusion models, yet the benchmarks used to measure it are themselves unrelia-ble: automatic judges built on vision language models (VLMs) often miscount as soon as images contain more than about five…

- **[Notes to self: Dissecting self-written memory in language model planning](https://arxiv.org/abs/2612.21278v1)**
  - *Arya Akhavan, Diego Gomez, David Janz et al.*
  - `2026-12-14`
  - Deployed language models keep their weights fixed, and practical efforts to improve them across sequential tasks usually rely on hand-crafted memory harnesses or user-edited notes. A simpler aspiration is to let the model maintain its own notes freely between calls, testing the m…

- **[Auditing Scanner Effects in Multimodal MRI-Based Cognitive Prediction in Parkinson's Disease](https://arxiv.org/abs/2612.21332v1)**
  - *Jagan Mohan Reddy Dwarampudi, Karthik Reddy Mettu, Md Mostafijur Rahman et al.*
  - `2026-12-14`
  - We investigated whether structural MRI improves estimates of baseline cognitive performance beyond clinical measures in Parkinson's disease, where differences in acquisition and patient populations may confound predictive gains. Using data from 1,158 participants, we evaluated 21…

- **[BAEmpEval: A Framework for Probing Large Audio Language Models on Multidimensional Empathetic Response Assessment](https://arxiv.org/abs/2612.21810v1)**
  - *Jingxi Liang, Pengze Guo, Zhiwen Xie et al.*
  - `2026-12-14`
  - Large Audio Language Models (LALMs) are increasingly applied in affective and conversational AI, yet their ability to align with human empathetic judgments in spoken dialogue remains poorly understood. We introduce BAEmpEval, a multimodal evaluation framework for analyzing empath…

- **[Standards-Guided Agentic AI for Work-Zone Inspection Using Connected Vehicle Data](https://arxiv.org/abs/2612.20481v1)**
  - *Shixiao Liang, Bofeng Cao, Hangyu Li et al.*
  - `2026-12-13`
  - We develop a standards-guided agentic artificial intelligence (AI) framework for work-zone inspection using imagery and LiDAR point clouds collected by connected vehicles. The framework connects standards interpretation, evidence planning, tool execution, and traceable assessment…

- **[QwenPaw-Data 2.0: An Agentic Data System for Reliable and Adaptive Enterprise Analytics](https://arxiv.org/abs/2612.20375v1)**
  - *Bolin Ding, Ling Ding, Zhihao Ding et al.*
  - `2026-12-13`
  - Enterprise analytics requires systems to track changing business definitions, resolve intent through interaction, and improve analytical methods across tasks. We present QwenPaw-Data 2.0, a manageable and evolvable agentic data system that coordinates enterprise knowledge, reusab…

- **[Decide on a Copy, Act on Behalf: What a Process Sandbox, Can and Cannot Guarantee for Self-Evolving Agents](https://arxiv.org/abs/2612.20339v1)**
  - *Yusheng Zheng, Wenhui Zhang, Cong Wang*
  - `2026-12-13`
  - An agent can write and run code over private data, saves successful scripts as skills, and call a hosted services using a secret key. A single poisoned input can turn this workflow against its owner: generated code may upload private data under an attacker's key, persist a malici…

- **[Think Outside the Blocks: Generating Custom End-to-End Transceiver Links](https://arxiv.org/abs/2612.21219v1)**
  - *Priam Alataris, Brandon Nguyen, Anton Xue et al.*
  - `2026-12-13`
  - The combination of software-defined radios with recent advances in AI coding agents could enable wireless systems to autonomously design communication links that meet application requirements under diverse hardware and propagation conditions. We introduce ALDIS, an agentic system…

- **[Harnessing VLM for Enhanced Face Clustering on Connection Discovery](https://arxiv.org/abs/2612.20409v1)**
  - *Ming Cheung*
  - `2026-12-13`
  - Face clustering remains a fundamental yet challenging task in computer vision, often suffering from errors such as false merges due to variations in pose, lighting, occlusion, and expression. Without properly clustered faces, applications, such as connection discovery from social…

- **[Transformers Learn to Optimize In-Context Harnesses](https://arxiv.org/abs/2612.20328v1)**
  - *Wei Huang, Mingyuan Bai, Atsushi Nitanda et al.*
  - `2026-12-13`
  - Automated harness optimization improves frozen language models by revising the program around the model from execution feedback. Can a Transformer learn such a revision rule? We study in-context harnesses (ICHs): the harness is the set of demonstrations placed before each query o…

- **[Evaluation Framework of Mathematical Reasoning in Vision and Language Models](https://arxiv.org/abs/2612.20818v1)**
  - *Kajal Negi*
  - `2026-12-13`
  - Mathematical reasoning has multiple dimensions that cover the spectrum of the subject itself, including canonically arriving at the correct final answer. This work advocates for a multi-task evaluation framework that assesses mathematical reasoning beyond answer accuracy. A syste…

- **[SVI-Bench: Evaluating Human-Perceived Interaction Trajectories in Streaming Video Systems](https://arxiv.org/abs/2612.20777v1)**
  - *Jianan Lin, Yidan Huang, Xiaoyi Qiao et al.*
  - `2026-12-13`
  - Users do not experience a streaming vision-language assistant as a collection of isolated responses. They experience a continuous interaction trajectory in which the assistant watches a changing scene, decides when to speak or stay silent, reacts with some delay, and remembers in…

- **[A Balanced Cross-Family Benchmark for Algorithm Selection in Continuous Optimization](https://arxiv.org/abs/2612.21132v1)**
  - *Martin van der Schelling, Deepesh Toshniwal, Miguel A. Bessa*
  - `2026-12-13`
  - Algorithm selection maps each optimization problem to the optimizer expected to perform best on it. For this mapping to generalize, a selector must be trained on a diverse set of landscape characteristics, but standard benchmark suites are not suited for this task: on many proble…

- **[Agentic AI Optimization of a Verifiable $1/\sqrt{x}$ Quantum Circuit](https://arxiv.org/abs/2612.20052v1)**
  - *Gianluca Longoni*
  - `2026-12-12`
  - Google's Kaggle competition google-verifiable-quantum-circuit-compilation seeks better compilations of three bottleneck subroutines in fault-tolerant quantum algorithms. Benchmark I is a kickmix circuit applying the phase exp(2 pi i / sqrt(x)) for every x in [1, 3133452] (n_p = 1…

- **[Which User Preferences Survive an Agent Migration? A Small Calibration Controller Between the Harness and a Frozen Foundation Model](https://arxiv.org/abs/2612.19988v1)**
  - *Yaxiao Liu, Pengbo Liu, Jiaxing Song*
  - `2026-12-12`
  - An analyst asks an agent to lead a presentation with recommendations. Should the next presentation use the same ordering? The answer depends on the intended audience, the duration of the change and the permissions attached to its evidence. Even a correct answer can produce the wr…

- **[AI Agent Governance with Formal Verification](https://arxiv.org/abs/2612.19882v1)**
  - *Jie-Jing Shao, Xiao-Wen Yang, Tao Han et al.*
  - `2026-12-12`
  - Institutions deploying AI agents built on large language models (LLMs) need assurance that their rules are followed. Current agent governance is typically model-centric: alignment training and prompt engineering reduce violations but cannot rule them out under hallucination, prom…

- **[Are We Testing the Target or the Stub? A Study of LLM-Generated Fuzz Harnesses for Autonomous Driving Software Stack](https://arxiv.org/abs/2612.19864v1)**
  - *Md Wasiul Haque, Sagar Dasgupta, Mizanur Rahman et al.*
  - `2026-12-12`
  - Fuzz testing relies on harnesses that connect generated inputs to the software under test. Large language models (LLMs) increasingly automate harness generation and compiler-guided repair, but successful compilation does not guarantee that the resulting harness exercises its inte…

- **[Narratives as Guidance Paths: Interest Elicitation for Proactive Recommendation](https://arxiv.org/abs/2612.19667v1)**
  - *Denghui Geng, Hongru Hou, Tiehua Mei et al.*
  - `2026-12-12`
  - Proactive recommendation aims to guide users beyond their existing preferences and cultivate interest in target items. Existing approaches typically achieve this goal through sequences of intermediate item recommendations that progressively bridge users' current preferences to ta…

- **[Symbolic Harness: A Topology-Agnostic Derive-and-Reason Framework for Analog Design](https://arxiv.org/abs/2612.19545v1)**
  - *Mingzhen Li, Yao Lai, Bo Li et al.*
  - `2026-12-12`
  - Analog circuit design is a reasoning-intensive process that requires designers to analyze circuit behavior. Large language models (LLMs) have advanced analog design automation, but existing methods face a fundamental trade-off: simulation-driven approaches can be applied across t…

- **[ARD-Review: Generating Accurate, Reasonable, and Diverse AI Peer Reviews](https://arxiv.org/abs/2612.19869v1)**
  - *Wenqi Marshall Guo, Shiyu Zhou, Guangzeng Han et al.*
  - `2026-12-12`
  - Current AI review systems tend to generate generic, unsuited, nitpicky, and invalid (GUNI) feedback, and this failure mode risks homogenizing not only reviews but, through defensive writing, the papers themselves. Many of these approaches also evaluate the paper without relying o…


## Finance  (161)

### AAAI

- **[Two Heads are Better than One: Distilling Large Language Model Features Into Small Models with Feature Decomposition and Mixture](https://arxiv.org/abs/2511.07110)**
  - *Tian-Hao Fu, Xin-Xin Xu, Weichen Xu et al.*
  - **AAAI 2025** · `2025-11-10`
  - Market making (MM) through Reinforcement Learning (RL) has attracted significant attention in financial trading. With the development of Large Language Models (LLMs), more and more attempts are being made to apply LLMs to financial areas. A simple, direct application of LLM as an…

- **[TimeCAP: Learning to Contextualize, Augment, and Predict Time Series Events with Large Language Model Agents](https://arxiv.org/abs/2502.11418)**
  - *Ge-On Lee, Wen-Chao Yu, Kijung Shin et al.*
  - **AAAI 2025** · `2025-02-17`
  - Time series data is essential in various applications, including climate modeling, healthcare monitoring, and financial analytics. Understanding the contextual information associated with real-world time series data is often essential for accurate and reliable event predictions.…

- **[CoDe: Communication Delay-Tolerant Multi-Agent Collaboration via Dual Alignment of Intent and Timeliness](https://arxiv.org/abs/2501.05207)**
  - *Shou-Cheng Song, You-Fang Lin, Sheng Han et al.*
  - **AAAI 2025** · `2025-01-09`
  - Communication has been widely employed to enhance multi-agent collaboration. Previous research has typically assumed delay-free communication, a strong assumption that is challenging to meet in practice. However, real-world agents suffer from channel delays, receiving messages se…


### NeurIPS

- **[Fraud detection at eBay](https://openreview.net/forum?id=3jphONqRsF)**
  - *Hang Yin*
  - **NeurIPS 2026** · OpenReview · `2026-10-30`
  - Fraud detection is a key research topic for e-commerce, addressing challenges like dynamic heterogeneity and interlinked fraudulent patterns. Existing efforts include rule-based and machine learning systems, but graph-based approaches are increasingly critical. This paper present…

- **[R&D-Agent-Quant: A Multi-Agent Framework for Data-Centric Factors and Model Joint Optimization](https://arxiv.org/abs/2505.15155)**
  - *Yuan-Te Li, Xu Yang, Xiao Yang et al.*
  - **NeurIPS 2025** · `2025-05-21`
  - Financial markets pose fundamental challenges for asset return prediction due to their high dimensionality, non-stationarity, and persistent volatility. Despite advances in large language models and multi-agent systems, current quantitative research pipelines suffer from limited…


### ICML

- **[CryptoAgents: A Regime-Aware Multi-agent Trading Framework with Adaptive Debate for Cryptocurrency-Oriented Markets](https://openreview.net/forum?id=qM1hN5bOsp)**
  - *{'fullname': 'Van Quyen Nguyen', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Van%20Quyen%20Nguyen'}, {'fullname': 'Ngoc Bich Do', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Ngoc%20Bich%20Do'}, {'fullname': 'Minh Khoi Pham', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Minh%20Khoi%20Pham'} et al.*
  - **ICML 2025** · OpenReview · `2026-11-19`
  - Existing LLM-based multi-agent trading systems have demonstrated strong performance in equity markets but are not designed to address the unique characteristics of cryptocurrency markets, including frequent regime shifts, strong sentiment-driven dynamics, and continuous 24/7 trad…

- **[Hybrid Financial Analysis Agent with RAG and Text Mining](https://openreview.net/forum?id=jGe6fFmsDg)**
  - *{'fullname': 'Bingzhang Wang', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Bingzhang%20Wang'}, {'fullname': 'Keyi Zhang', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Keyi%20Zhang'}, {'fullname': 'Tianhao Du', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Tianhao%20Du'} et al.*
  - **ICML 2025** · OpenReview · `2026-10-28`
  - This paper presents a hybrid financial analysis agent that integrates retrieval-augmented generation, financial text mining, live market-data access, and a news sentiment classifier within a LangGraph-based orchestration framework. The system is designed to reduce information ove…

- **[TradingArena: A Market-Making Benchmark for Ranking, Diagnosing, and Steering LLM Behavior](https://openreview.net/forum?id=6VObvVwaGZ)**
  - **ICML 2025** · OpenReview · `2026-09-19`
  - As large language models are increasingly deployed as agents, evaluation should capture both task performance and interactive behavior. Few benchmarks jointly measure performance and behavior under controlled changes to an agent’s information, action space, and inference. We intr…

- **[ParaFusionBench: A Unified Benchmark for Cross-Paradigm Fusion in Factor Mining and Trading Decision-Making](https://openreview.net/forum?id=nqb5xH3QuC)**
  - *{'username': '~Xiaozhao_Zeng1', 'fullname': 'Xiaozhao Zeng', 'institutions': [{'name': 'The Hong Kong University of Science and Technology (Guangzhou)', 'domain': 'hkust-gz.edu.cn', 'country': 'CN'}]}, {'username': '~Fan_Liu5', 'fullname': 'Fan Liu', 'institutions': [{'name': 'AI Thrust, Hong Kong University of Science and Technology (Guangzhou)', 'domain': 'ust.hk', 'country': 'CN'}]}, {'username': '~Yang_Ni4', 'fullname': 'Yang Ni', 'institutions': [{'name': 'The Hong Kong University of Science and Technology', 'domain': 'connect.hkust-gz.edu.cn', 'country': 'CN'}]} et al.*
  - **ICML 2025** · OpenReview · `2026-09-18`
  - Quantitative investment research has evolved from conventional models to large language models (LLMs) and multi-agent collaboration, forming two primary research trajectories: factor mining and trading decision-making. Their intersection yields four paradigms: Conventional Factor…

- **[Many Preferences, Few Policies: Compact Portfolios for Multi-Objective LLM Alignment](https://openreview.net/forum?id=byWrQmX9t4)**
  - **ICML 2025** · OpenReview · `2026-09-17`
  - Aligning large language models (LLMs) requires balancing competing objectives such as helpfulness, harmlessness, and conciseness. The appropriate balance varies across users and applications, yet training, evaluating, and deploying many policies across different reward weights is…

- **[FinancialAuditBench: Benchmark Construction under Differential Privacy Using Real-World Priors](https://openreview.net/forum?id=RKKGxm7O4L)**
  - **ICML 2025** · OpenReview · `2026-09-16`
  - As AI agents are becoming widely adopted in the financial services industry, careful measurement is essential to understand where they can be reliably deployed and where oversight and professional review remain necessary. Such measurement, however, is constrained by limited acces…

- **[PortfolioRouter: Consequence-Aware Multi-Task Routing for Portfolio Agents](https://openreview.net/forum?id=My6dyV7ecS)**
  - **ICML 2025** · OpenReview · `2026-09-14`
  - Portfolio agents can recommend materially different allocations for the same trading date, but standard best-expert classification does not weight errors by their financial cost. The cost of a routing error depends on the return forgone by choosing one proposal over another. We i…

- **[Multi-Identity Transaction Graph Pretraining for Fraud Detection](https://openreview.net/forum?id=1edqcNjZ3J)**
  - **ICML 2025** · OpenReview · `2026-09-07`
  - Real-world payment risk modeling is constrained by scarce fraud labels and fragmented behavioral context across multiple payment identities. A physical transaction may appear simultaneously in multiple behavioral histories defined by different identities, while each identity indu…

- **[Stacking RNNs and LSTMs for Fraud Detection in Cryptocurrency Blockchain Transactions](https://openreview.net/forum?id=Ukalf1pGgk)**
  - *{'username': '~Olufunso_Dayo_Alowolodu1', 'fullname': 'Olufunso Dayo Alowolodu', 'institutions': [{'name': 'The Federal University of Technology, Akure (FUTA)', 'domain': 'futa.edu.ng', 'country': 'NG'}]}*
  - **ICML 2025** · OpenReview · `2026-08-20`
  - Introduction
Cryptocurrency blockchains enable secure, decentralized financial transactions, but their pseudonymous, decentralized structure also makes them attractive for fraud such as money laundering, Ponzi schemes, and phishing, which makes it difficult for conventional intru…

- **[A comprehensive and fine-grained financial benchmark with solid evaluations, pending minor literature context and formatting fixes](https://openreview.net/forum?id=GC69PoHRlm)**
  - **ICML 2025** · OpenReview · `2026-06-26`

- **[Evaluation of IDEAFix: Evaluation Framework for Creative Defixation Prompting in LLMs](https://openreview.net/forum?id=TnNXFg3bkD)**
  - **ICML 2025** · OpenReview · `2026-06-24`

- **[A Valuable Financial Multimodal Benchmark with Multi-Turn and Agent Evaluation, but Some Validation Concerns Remain](https://openreview.net/forum?id=A2u2L7lj5h)**
  - **ICML 2025** · OpenReview · `2026-06-12`

- **[A Fraud-Detection-Inspired Framework for LLM Agents Security](https://openreview.net/forum?id=uUipgSY8Sh)**
  - *Sheldon Yu, Yingcheng Sun, Hanqing Guo et al.*
  - **ICML 2025** · OpenReview · `2026-06-12`
  - Large Language Model (LLM) agents demonstrate strong capabilities in autonomous task execution, tool use, and multi-step reasoning. However, their increasing autonomy also introduces a new attack surface: adversarial interactions can manipulate agent behavior through direct promp…

- **[Agentic Evaluation Framework for Option Trading](https://openreview.net/forum?id=OAxCMnrFbJ)**
  - **ICML 2025** · OpenReview · `2026-06-08`

- **[FairCoder: Probing LLM Bias in High-Stakes Decision Making via Coding Tasks](https://openreview.net/forum?id=n7Mk11IVX8)**
  - *Yongkang Du, Jen-tse Huang, Jieyu Zhao et al.*
  - **ICML 2025** · OpenReview · `2026-06-03`
  - Large language models (LLMs) are increasingly used in high-stakes decisions such as hiring and college admissions, making their social bias a critical concern. While LLMs are trained to refuse explicitly biased requests, bias can be leaked implicitly during LLM planning and reaso…

- **[A multi-agent system for financial retrieval](https://openreview.net/forum?id=X86jxEIVtX)**
  - **ICML 2025** · OpenReview · `2026-02-11`

- **[CAFE-RL: Counterfactual Augmented Reinforcement Learning for Mechanism-Aware Onboarding Fraud Detection in E-Commerce](https://openreview.net/forum?id=31rXKDS7o8)**
  - *Linfeng Cao, Hang Yin, Yang Zhao et al.*
  - **ICML 2025** · OpenReview · `2026-02-03`
  - Buyer Onboarding Fraud Detection (BOFD), defined as fraud detection at the early stages of user registration and first-transaction screening, is a strategic decision-making problem that defines a platform intervention mechanism and shapes user participation, adversarial behavior,…

- **[Retriever Portfolios: A Principled Approach to Adaptive RAG](https://openreview.net/forum?id=NyGHaciFrK)**
  - *Miltiadis Stouras, Vincent Cohen-Addad, Silvio Lattanzi et al.*
  - **ICML 2025** · OpenReview · `2026-01-23`
  - Retrieval-augmented generation (RAG) systems typically rely on a single
retriever and a single set of hyperparameters, despite facing highly
heterogeneous queries that range from simple factoid questions to complex
multi-hop reasoning. We propose a method that automatically selec…

- **[Conversational Agents: A Framework for Evaluation (CAFE) (Dagstuhl Perspectives Workshop 24352)](https://openreview.net/forum?id=rpLDo1d8oU)**
  - *{'fullname': 'Christine Bauer', 'username': '~Christine_Bauer1'}, {'fullname': 'Li Chen'}, {'fullname': 'Nicola Ferro'} et al.*
  - **ICML 2025** · OpenReview · `2025-12-19`
  - During the workshop, we deeply discussed what CONversational Information ACcess (CONIAC) is and its unique features, proposing a world model abstracting it, and defined the Conversational Agents Framework for Evaluation (CAFE) for the evaluation of CONIAC systems, consisting of s…

- **[RAPTOR: Reasoned Agentic Portfolio Trading with Orchestrated Rebalancing](https://openreview.net/forum?id=ziuTkKhgT0)**
  - *Blake Almon, Matthew Caliboso, Alex Kim et al.*
  - **ICML 2025** · OpenReview · `2025-10-28`
  - We propose an institutional-style, multi-agent architecture for equity portfolio construction that couples a schema-constrained blackboard with structured debate and a Black-Litterman optimizer, enabling diversified, risk-aware allocations. The system is scalable, modular, and in…

- **[FinTSBridge: A New Evaluation Suite for Real-world Financial Prediction with Advanced Time Series Models](https://openreview.net/forum?id=b3xZoZcW1J)**
  - *Yanlong Wang, Jian Xu, Tiantian Gao et al.*
  - **ICML 2025** · OpenReview · `2025-09-25`
  - Despite the growing attention to time series forecasting in recent years, many studies have proposed various solutions to address the challenges encountered in time series prediction, aiming to improve forecasting performance. However, the strategic interactions inherent in finan…

- **[CTBench: Cryptocurrency Time Series Generation Benchmark](https://openreview.net/forum?id=RzT2sombPD)**
  - *Yihao Ang, Qiang Wang, Qiang Huang et al.*
  - **ICML 2025** · OpenReview · `2025-09-17`
  - Synthetic time series are vital for data augmentation, stress testing, and prototyping in quantitative finance. Yet in cryptocurrency markets, characterized by 24/7 trading, extreme volatility, and rapid regime shifts, existing Time Series Generation (TSG) methods and benchmarks…

- **[QuantAgent: Price-Driven Multi-Agent LLMs for High-Frequency Trading](https://openreview.net/forum?id=fdKmhFYcQv)**
  - *Fei Xiong, Xiang Zhang, Aosong Feng et al.*
  - **ICML 2025** · OpenReview · `2025-09-08`
  - Recent advances in Large Language Models (LLMs) have shown remarkable capabilities in financial reasoning and market understanding. Multi-agent LLM frameworks such as TradingAgent and FINMEM augment these models to long-horizon investment tasks by leveraging fundamental and senti…

- **[Spatio-Temporal Directed Graph Learning for Account Takeover Fraud Detection](https://openreview.net/forum?id=Yx89Ibpym7)**
  - *Mohsen Nayebi Kerdabadi, William A. Byron, xin sun et al.*
  - **ICML 2025** · OpenReview · `2025-09-07`
  - Account Takeover (ATO) fraud poses a significant challenge in consumer banking, requiring high recall under strict latency while minimizing friction for legitimate users. Production systems typically rely on tabular gradient-boosted decision trees (e.g., XGBoost) that score sessi…

- **[Generation-Time vs. Post-hoc Citation: A Holistic Evaluation of LLM Attribution](https://openreview.net/forum?id=iQyfHmqRJR)**
  - *Yash Saxena, Raviteja Bommireddy, Ankur Padia et al.*
  - **ICML 2025** · OpenReview · `2025-09-05`
  - Trustworthy Large Language Models (LLMs) must cite human-verifiable sources in high-stakes domains such as healthcare, law, academia, and finance, where even small errors can have severe consequences. Practitioners and researchers face a choice: let models generate citations duri…

- **[A Protocol-Driven Platform for Agent-Agnostic Evaluation of LLM Agents](https://openreview.net/forum?id=G9YKfCddN3)**
  - *Cong Minh Tran, Issam Falih, Hatim CHAHDI et al.*
  - **ICML 2025** · OpenReview · `2025-09-05`
  - The fast growth of LLM-based agents has outpaced efforts to build solid evaluation standards, causing mismatched formats and idiosyncratic reporting that often makes fair comparisons challenging. To tackle this, we created a platform around a protocol-based setup that keeps evalu…

- **[Who Routes the Router: Rethinking the Evaluation of LLM Routing Systems](https://openreview.net/forum?id=EEPostHMtF)**
  - *Jiayi Yuan, Yifan Lu, Rixin Liu et al.*
  - **ICML 2025** · OpenReview · `2025-09-03`
  - The growing ecosystem of Large Language Models (LLMs) with diverse capabilities and costs has motivated the need for LLM routing systems that dynamically select the most appropriate model for each query.
Evaluating these routing systems is important yet inherently challenging due…

- **[Healthcare Insurance Fraud Detection via Continual Fiedler Vector Graph Model](https://openreview.net/forum?id=ZWDvIKMkMG)**
  - *Yehan Zhang, Huaidong Zhang, Xuandi Luo et al.*
  - **ICML 2025** · OpenReview · `2025-09-02`
  - Healthcare insurance fraud detection presents unique machine learning challenges: labeled data are scarce due to delayed verification processes, and fraudulent behaviors evolve rapidly, often manifesting in complex, graph-structured interactions. Existing methods struggle in such…

- **[The Automated but Risky Game: Modeling Agent-to-Agent Negotiations and Transactions in Consumer Markets](https://openreview.net/forum?id=XZpIu68yW6)**
  - *Shenzhe Zhu, Jiao Sun, Yi Nian et al.*
  - **ICML 2025** · OpenReview · `2025-09-01`
  - AI agents are increasingly used in consumer-facing applications to assist with tasks such as product search, negotiation, and transaction execution. In this paper, we investigate a future setting where both consumers and merchants authorize AI agents to automate the negotiations…

- **[From Many Voices to One: Statistically Principled Aggregation of LLM Judges](https://openreview.net/forum?id=XdcofpTCyq)**
  - *Jitian Zhao, Changho Shin, Tzu-Heng Huang et al.*
  - **ICML 2025** · OpenReview · `2025-08-29`
  - LLM-as-a-judge---often with multiple judges---is now the standard for scalable model evaluation, yet judge biases and correlations can amplify errors. We cast aggregation as inference in a latent-factor Markov random field that jointly models a latent true-quality variable, inter…

- **[TradingGroup: A Multi-Agent Trading System with Self-Reflection and Data-Synthesis](https://arxiv.org/abs/2508.17565)**
  - *Feng Tian, Flora D. Salim, Hao Xue*
  - **ICML 2025** · OpenReview · `2025-08-01`
  - Recent advancements in large language models (LLMs) have enabled powerful agent-based applications in finance, particularly for sentiment analysis, financial report comprehension, and stock forecasting. However, existing systems often lack inter-agent coordination, structured sel…

- **[Financial Fraud Detection with Entropy Computing](https://openreview.net/forum?id=gRnaP5Mw4k)**
  - *Babak Emami, Wesley Dyk, David Haycraft et al.*
  - **ICML 2025** · OpenReview · `2025-07-16`
  - We introduce CVQBoost, a novel classification algorithm
that leverages early hardware implementing Quantum Computing Inc’s
Entropy Quantum Computing (EQC) paradigm, Dirac-3. We apply CVQ-
Boost to a fraud detection test case and benchmark its performance
against XGBoost, a widely…

- **[Search Algorithm Portfolios with Multithreaded Components](https://openreview.net/forum?id=VSMc1rHKLk)**
  - *Takumi Shimoda, Alex S. Fukunaga*
  - **ICML 2025** · OpenReview · `2025-07-12`
  - One successful approach to parallel satisficing search is a search algorithm portfolio, where each processor executes an independent search process. Portfolios are competitive with parallel search algorithms where threads use shared Open/Closed lists. We investigate the scalabili…

- **[Knowledge-Grounded Detection of Cryptocurrency Scams with Retrieval-Augmented LMs](https://openreview.net/forum?id=qDDuQGypqM)**
  - *Zichao Li*
  - **ICML 2025** · OpenReview · `2025-06-06`
  - This paper presents a knowledge-grounded framework for cryptocurrency scam detection using retrieval-augmented language models. We address three key limitations of existing approaches: static knowledge bases, unreliable LM outputs, and fixed classification thresholds. Our method…

- **[Multilingual Financial Word Embeddings for Arabic, English and French](https://openreview.net/forum?id=s3BXlQQ2IK)**
  - *{'fullname': 'Nadhem Zmandar', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Nadhem%20Zmandar'}, {'fullname': 'Mahmoud El-Haj', 'username': '~Mo_El-Haj1'}, {'fullname': 'Paul Rayson', 'username': 'https://orcid.org/0000-0002-1257-2191'}*
  - **ICML 2025** · OpenReview · `2025-05-09`
  - Natural Language Processing is increasingly being applied to analyse the text of many different types of financial documents. For many tasks, it has been shown that standard language models and tools need to be adapted to the financial domain in order to properly represent domain…

- **[Risk and return prediction for pricing portfolios of non-performing consumer credit](https://openreview.net/forum?id=nrKd35xs6S)**
  - *WANG Siyi, Xing YAN, Bangqi Zheng et al.*
  - **ICML 2025** · OpenReview · `2025-02-26`
  - We design a system for risk-analyzing and pricing portfolios of non-performing consumer credit loans. The rapid development of credit lending business for consumers heightens the need for trading portfolios formed by overdue loans as a manner of risk transferring. However, the pr…

- **[agenticMSA: Agentic Multimodal Sentiment Analysis with Task-Specific and Large Language Model Collaboration](https://openreview.net/forum?id=ATwJ8MWnth)**
  - **ICML 2025** · OpenReview · `2025-02-10`
  - Multimodal Sentiment Analysis (MSA) faces challenges due to inconsistencies between modalities, such as conflicting sentiment cues from visual, audio, and text data. These modality conflicts make it difficult for previous task-specific samll-scale models to accurately predict sen…

- **[Financial Fraud Detection using Jump-Attentive Graph Neural Networks](https://openreview.net/forum?id=9w3R5lfhZB)**
  - *Prashank Kadam*
  - **ICML 2025** · OpenReview · `2025-02-07`
  - As the availability of financial services online continues to grow, the incidence of fraud has surged correspondingly. Fraudsters continually seek new and innovative ways
to circumvent the detection algorithms in place. Traditionally,
fraud detection relied on rule-based methods,…

- **[Performant LLM Agentic Framework for Conversational AI](https://openreview.net/forum?id=JDXB6nvH9x)**
  - *Alex Casella, Wayne Wang*
  - **ICML 2025** · OpenReview · `2025-01-22`
  - The rise of Agentic applications and automation in the Voice AI industry has led to an increased reliance on Large Language Models (LLMs) to navigate graph-based logic workflows composed of nodes and edges. However, existing methods face challenges such as alignment errors in com…

- **[Trading Confidence: Comprehensive Uncertainty Estimation in Algorithmic Trading](https://openreview.net/forum?id=IWDsycHMSP)**
  - *Lin Li, Li Rong Wang, Hsuan Fu et al.*
  - **ICML 2025** · OpenReview · `2025-01-01`
  - Description Reinforcement Learning (RL) has emerged as a powerful approach in financial trading, enabling agents to learn optimal strategies through direct market interaction. However, financial markets are highly uncertain, with price fluctuations driven by stochastic volatility…

- **[Cryptocurrency Transaction Anomaly Detection Based on Semi-supervised Learning and Graph Neural Network](https://openreview.net/forum?id=nTfpRWhmNx)**
  - *{'fullname': 'Renguang Chen', 'username': ''}, {'fullname': 'Lei Zeng', 'username': ''}, {'fullname': 'Huiqing Wang', 'username': ''} et al.*
  - **ICML 2025** · OpenReview · `2025-01-01`
  - The rapid expansion of the cryptocurrency market has led to soaring transaction volumes and heightened transaction-related risks, necessitating robust data-driven security analysis to measure and mitigate emerging threats. Detecting abnormal activities such as fraud, money launde…

- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://openreview.net/forum?id=4QPrXwMQt1)**
  - *Yijia Xiao, Edward Sun, Di Luo et al.*
  - **ICML 2025** · OpenReview · `2024-12-02`
  - Significant progress has been made in automated problem-solving using societies of agents powered by large language models (LLMs). In finance, efforts have largely focused on single-agent systems handling specific tasks or multi-agent frameworks independently gathering data. Howe…

- **[The Poorest Man in Babylon: A Longitudinal Study of Cryptocurrency Investment Scams](https://openreview.net/forum?id=P0x8J5gCPP)**
  - *Muhammad Muzammil, Abisheka Pitumpe, Xigao Li et al.*
  - **ICML 2025** · OpenReview · `2024-10-06`
  - Governments and regulatory bodies have recognized investment scams as the most prevalent forms of cryptocurrency fraud. These scams typically use professional-looking websites to lure unsuspecting victims with promises of unrealistically high returns. In this paper, we introduce…

- **[DiT-LSTM-SVAR Model For Portfolios](https://openreview.net/forum?id=MeOi6u9E23)**
  - *Yuxing Yuan, Ziwei Wang, Zhenyuan Huang et al.*
  - **ICML 2025** · OpenReview · `2024-09-26`
  - This paper proposes a novel combined model named DiT-LSTM-SVAR, which successfully integrates time series and the Efficient Markets Hypothesis. This is the first to combine the microstructure of financial markets with deep learning networks to improve the performance of portfolio…

- **[A Fully Analog Pipeline for Portfolio Optimization](https://openreview.net/forum?id=mtkbTUVaV1)**
  - *James S. Cummins, Natalia Berloff*
  - **ICML 2025** · OpenReview · `2024-09-11`
  - Portfolio optimization is a ubiquitous problem in financial mathematics that relies on accurate estimates of covariance matrices for asset returns. However, estimates of pairwise covariance are notoriously poor and calculating time-sensitive optimal portfolios is energy-intensive…

- **[Financial Sentiment Analysis: Techniques and Applications](https://openreview.net/forum?id=CFNmRsC7hs)**
  - *Kelvin Du, Frank Xing, Rui Mao et al.*
  - **ICML 2025** · OpenReview · `2024-09-01`
  - Financial Sentiment Analysis (FSA) is an important domain application of sentiment analysis that has gained increasing attention in the past decade. FSA research falls into two main streams. The first stream focuses on defining tasks and developing techniques for FSA, and its mai…

- **[A Portfolio’s Common Causal Conditional Risk-Neutral PDE](https://openreview.net/forum?id=oHgvpDTOve)**
  - *{'fullname': 'Alejandro Rodriguez Dominguez', 'username': '~Alejandro_Rodriguez_Dominguez1'}*
  - **ICML 2025** · OpenReview · `2024-08-01`
  - Portfolio’s optimal drivers for diversification are common causes of the constituents’ correlations. A closed-form formula for the conditional probability of the portfolio given its optimal common drivers is presented, with each pair constituent-common driver joint distribution m…

- **[Clustering-Augmented Fraud Detection on Graphs Using Label-Aware Feature Aggregation](https://openreview.net/forum?id=sosXTwotGd)**
  - *Shixiong Jing, Lingwei Chen, Dinghao Wu*
  - **ICML 2025** · OpenReview · `2024-07-04`
  - Fraud detection has emerged as a pivotal process in different fields (e.g., e-commerce, social networks). Since interactions among entities provide valuable insights into fraudulent activities, such behaviors can be naturally represented as graphs, where graph neural networks (GN…

- **[Cryptocurrency Prices Forecast Using GNNs](https://openreview.net/forum?id=vbdU3t6Nkp)**
  - *Ly Hai Nguyen, Edwin Onyango, Chahak Goyal et al.*
  - **ICML 2025** · OpenReview · `2024-03-31`
  - Cryptocurrencies have become an extremely popular and volatile market, delivering massive returns (as well as losses) to investors. Cryptocurrency returns prediction remains an open and extremely challenging forecasting task. Using the time series of historical prices as training…

- **[FinMem: A Performance-Enhanced LLM Trading Agent with Layered Memory and Character Design](https://openreview.net/forum?id=sstfVOwbiG)**
  - *Haohang Li, Yangyang Yu, Zhi Chen et al.*
  - **ICML 2025** · OpenReview · `2024-02-03`
  - Recent advancements in Large Language Models (LLMs) have exhibited notable efficacy in natural language processing (NLP) tasks across diverse domains. Their prowess in integrating extensive knowledge has fueled interest in developing LLM-based autonomous agents. Furthermore, in t…

- **[Financial Networks and Other Adventures in Graph Learning](https://openreview.net/forum?id=DCOnX2Zv6i)**
  - *Béni Egressy*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - This thesis investigates graph problems from both a machine learning and a theoretical perspective. In particular, it explores financial applications, focusing on fraud detection, central bank bailouts, and lending. The thesis is split into two main parts, broadly corresponding t…

- **[Financial Risk Assessment via Long-term Payment Behavior Sequence Folding](https://arxiv.org/abs/2411.15056)**
  - *Yiran Qiao, Yateng Tang, Xiang Ao et al.*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - Online inclusive financial services encounter significant financial risks due to their expansive user base and low default costs. By real-world practice, we reveal that utilizing longer-term user payment behaviors can enhance models' ability to forecast financial risks. However,…

- **[Financial Risk Assessment via Long-term Payment Behavior Sequence Folding](https://openreview.net/forum?id=unqcVrSezM)**
  - *Yiran Qiao, Yateng Tang, Xiang Ao et al.*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - Online inclusive financial services encounter significant financial risks due to their expansive user base and low default costs. By real-world practice, we reveal that utilizing longer-term user payment behaviors can enhance models' ability to forecast financial risks. However,…

- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://arxiv.org/abs/2412.20138)**
  - *Yijia Xiao, Edward Sun, Di Luo et al.*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - Significant progress has been made in automated problem-solving using societies of agents powered by large language models (LLMs). In finance, efforts have largely focused on single-agent systems handling specific tasks or multi-agent frameworks independently gathering data. Howe…

- **[Trading Volume Maximization with Online Learning](https://arxiv.org/abs/2405.13102)**
  - *Tommaso Cesari, Roberto Colomboni*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - We explore brokerage between traders in an online learning framework. At any round $t$, two traders meet to exchange an asset, provided the exchange is mutually beneficial. The broker proposes a trading price, and each trader tries to sell their asset or buy the asset from the ot…

- **[Collateral Portfolio Optimization in Crypto-Backed Stablecoins](https://arxiv.org/abs/2405.08305)**
  - *Bretislav Hajek, Daniël Reijsbergen, Anwitaman Datta et al.*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - Stablecoins - crypto tokens whose value is pegged to a real-world asset such as the US Dollar - are an important component of the DeFi ecosystem as they mitigate the impact of token price volatility. In crypto-backed stablecoins, the peg is founded on the guarantee that in case o…

- **[Cryptocurrency Analysis: Price Prediction of Cryptocurrency Using User Sentiments and Quantitative Data](https://openreview.net/forum?id=Iy7tsxFdSt)**
  - *Dayan Perera, Jessica Lim, Shuta Gunraku et al.*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - This research introduces an innovative approach to forecasting cryptocurrency prices by combining user-generated content (UGC) and sentiment analysis with quantitative data. The primary goal is to overcome limitations in existing methods for market forecasting, where accurate for…

- **[Cryptocurrency Topic Burst Prediction via Hybrid Twin-structured Multi-modal Learning](https://openreview.net/forum?id=h5r1B6G0dc)**
  - *Keting Yin, Xiaen Sun, Tian Feng*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - Social media users actively engage in discussions concerning news and events within the dynamic cryptocurrency market, resulting in the widespread dissemination of cryptocurrency-related topics across various platforms. The ongoing monitoring of these topics is crucial to informe…

- **[Cryptocurrency Price Forecasting Using XGBoost Regressor and Technical Indicators](https://arxiv.org/abs/2407.11786)**
  - *{'fullname': 'Abdelatif Hafid', 'username': ''}, {'fullname': 'Maad Ebrahim', 'username': ''}, {'fullname': 'Ali Alfatemi', 'username': ''} et al.*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - The rapid growth of the stock market has attracted many investors due to its potential for significant profits. However, predicting stock prices accurately is difficult because financial markets are complex and constantly changing. This is especially true for the cryptocurrency m…

- **[Cryptocurrency Price Forecasting using Variational Autoencoder with Versatile Quantile Modeling](https://openreview.net/forum?id=VtVNMYPGRp)**
  - *Sungchul Hong, SeungHwan An, Jong-June Jeon*
  - **ICML 2025** · OpenReview · `2024-01-01`
  - In recent years, there has been a growing interest in probabilistic forecasting methods that offer more comprehensive insights by considering prediction uncertainties rather than point estimates. This paper introduces a novel variational autoencoder learning framework for multiva…

- **[Identifying Risky Vendors in Cryptocurrency P2P Marketplaces](https://openreview.net/forum?id=rvSv8Df4AB)**
  - *Taro Tsuchiya, Alejandro Cuevas, Nicolas Christin*
  - **ICML 2025** · OpenReview · `2023-10-04`
  - Peer-to-Peer (P2P) cryptocurrency exchanges are two-sided marketplaces, similar to eBay/Craigslist, where individuals can offer to sell cryptocurrency assets in exchange for payment.
Due to disintermediation, these marketplaces trade off increased privacy for higher risk (e.g., s…

- **[Interface Illusions: Uncovering the Rise of Visual Scams in Cryptocurrency Wallets](https://openreview.net/forum?id=39AIGw9x8m)**
  - *Guoyi Ye, Geng Hong, Yuan Zhang et al.*
  - **ICML 2025** · OpenReview · `2023-09-27`
  - Cryptocurrencies, while revolutionary, have become a magnet for malicious actors. With numerous reports underscoring cyberattacks and scams in this domain, our paper takes the lead in characterizing visual scams associated with cryptocurrency wallets—a fundamental component of We…

- **[Exploring Modern Evolution Strategies in Portfolio Optimization](https://openreview.net/forum?id=KiQ8PhDzIU)**
  - *Ramin Hasani, Etan A Ehsanfar, Greg A Banis et al.*
  - **ICML 2025** · OpenReview · `2023-09-26`
  - Black-box optimization (BBO) techniques are often the core engine used in combinatorial optimization problems which include multi-asset class portfolio construction. The computational complexity of such evolutionary algorithms, however, is excessively high to the point that findi…

- **[Partitioning Message Passing for Graph Fraud Detection](https://openreview.net/forum?id=tEgrUrUuwA)**
  - *Wei Zhuo, Zemin Liu, Bryan Hooi et al.*
  - **ICML 2025** · OpenReview · `2023-09-24`
  - Label imbalance and homophily-heterophily mixture are the fundamental problems encountered when applying Graph Neural Networks (GNNs) to Graph Fraud Detection (GFD) tasks. Existing GNN-based GFD models are designed to augment graph structure to accommodate the inductive bias of G…

- **[Financial Time Series Data Prediction by Combination Model Adaboost-KNN-LSTM](https://openreview.net/forum?id=JRZ1CG0S6n)**
  - *Heng Zhao, Xinran Li, Jiakai Xu et al.*
  - **ICML 2025** · OpenReview · `2023-01-01`
  - Financial time series is the main research direction of financial researchers due to its important economic value. However, owing to stochastic nature of financial markets, the data used by financial time series models need to have a series of features. This limits the use of fin…

- **[Unsupervised Financial Fraud Detection Using Low-rank Recovery](https://openreview.net/forum?id=zFcQ9cez3h)**
  - *Jingjing Zheng, John Hawkin, Charles Robertson et al.*
  - **ICML 2025** · OpenReview · `2023-01-01`
  - Many outlier detection methods have been studied and applied to financial fraud detection problems in recent years. These traditional financial fraud detection problems (such as classification-based methods) often suffer performance degradation caused by imbalanced data. Even wor…

- **[Spotlight News Driven Quantitative Trading Based on Trajectory Optimization](https://openreview.net/forum?id=jLIv3t9fuR)**
  - *Mengyuan Yang, Mengying Zhu, Qianqiao Liang et al.*
  - **ICML 2025** · OpenReview · `2023-01-01`
  - News-driven quantitative trading (NQT) has been popularly studied in recent years. Most existing NQT methods are performed in a two-step paradigm, i.e., first analyzing markets by a financial prediction task and then making trading decisions, which is doomed to failure due to the…

- **[Portfolio Optimization using Predictive Auxiliary Classifier Generative Adversarial Networks with Measuring Uncertainty](https://arxiv.org/abs/2304.11856)**
  - *Jiwook Kim, Minhyeok Lee*
  - **ICML 2025** · OpenReview · `2023-01-01`
  - In financial engineering, portfolio optimization has been of consistent interest. Portfolio optimization is a process of modulating asset distributions to maximize expected returns and minimize risks. To obtain the expected returns, deep learning models have been explored in rece…

- **[Collaborative Fraud Detection: How Collaboration Impacts Fraud Detection](https://openreview.net/forum?id=doxofj6iUW)**
  - *Jinzhang Hu, Ruimin Hu, Zheng Wang et al.*
  - **ICML 2025** · OpenReview · `2023-01-01`
  - Collaborative fraud has become increasingly serious in telecom and social networks, but is hard to detect by traditional fraud detection methods. In this paper, we find a significant positive correlation between the increase of collaborative fraud and the degraded detection perfo…

- **[Cryptocurrency Portfolio Optimization by Neural Networks](https://arxiv.org/abs/2310.01148)**
  - *Quoc Minh Nguyen, Dat Thanh Tran, Juho Kanniainen et al.*
  - **ICML 2025** · OpenReview · `2023-01-01`
  - Many cryptocurrency brokers nowadays offer a variety of derivative assets that allow traders to perform hedging or speculation. This paper proposes an effective algorithm based on neural networks to take advantage of these investment products. The proposed algorithm constructs a…

- **[Cryptocurrency Portfolio Optimization by Neural Networks](https://openreview.net/forum?id=8alfjwG7lf)**
  - *Quoc Minh Nguyen, Dat Thanh Tran, Juho Kanniainen et al.*
  - **ICML 2025** · OpenReview · `2023-01-01`
  - Many cryptocurrency brokers nowadays offer a va-riety of derivative assets that allow traders to perform hedging or speculation. This paper proposes an effective algorithm based on neural networks to take advantage of these investment products. The proposed algorithm constructs a…

- **[Cryptocurrency meets CAP Theorem](https://openreview.net/forum?id=EqA0WIwlYH)**
  - *{'fullname': 'Lewis Tseng', 'username': ''}, {'fullname': 'Moayad Aloqaily', 'username': '~Moayad_Aloqaily1'}*
  - **ICML 2025** · OpenReview · `2023-01-01`

- **[Examining Liquidity of Exchanges and Assets and the Impact of External Events in Centralized Crypto Markets: A 2022 Study](https://openreview.net/forum?id=tpk47MymYw)**
  - *Adrian Jobst, Daniel Atzberger, Robert Henker et al.*
  - **ICML 2025** · OpenReview · `2023-01-01`
  - Most cryptocurrencies are bought and sold on centralized exchanges that manage supply and demand via an order book. Besides trading fees, the high liquidity of a market is the most relevant reason for choosing one exchange over the other. However, as the different liquidity measu…

- **[Financial data analysis application via multi-strategy text processing](https://arxiv.org/abs/2204.11394)**
  - *Hongyin Zhu*
  - **ICML 2025** · OpenReview · `2022-01-01`
  - Maintaining financial system stability is critical to economic development, and early identification of risks and opportunities is essential. The financial industry contains a wide variety of data, such as financial statements, customer information, stock trading data, news, etc.…

- **[Cryptographic and Financial Fairness](https://openreview.net/forum?id=B56IlH5g8N)**
  - *Daniele Friolo, Fabio Massacci, Chan Nam Ngo et al.*
  - **ICML 2025** · OpenReview · `2022-01-01`
  - A recent trend in multi-party computation is to achieve cryptographic fairness via monetary penalties, i.e. each honest player either obtains the output or receives a compensation in the form of a cryptocurrency. We pioneer another type of fairness, financial fairness, that is cl…

- **[Trading Positional Complexity vs Deepness in Coordinate Networks](https://openreview.net/forum?id=0qVaMVKCNi)**
  - *Jianqiao Zheng, Sameera Ramasinghe, Xueqian Li et al.*
  - **ICML 2025** · OpenReview · `2022-01-01`
  - It is well noted that coordinate-based MLPs benefit—in terms of preserving high-frequency information—through the encoding of coordinate positions as an array of Fourier features. Hitherto, the rationale for the effectiveness of these positional encodings has been mainly studied…

- **[A Selective Portfolio Management Algorithm with Off-Policy Reinforcement Learning Using Dirichlet Distribution](https://openreview.net/forum?id=JVZvp4YhI4)**
  - *Hyunjun Yang, Hyeonjun Park, Kyungjae Lee*
  - **ICML 2025** · OpenReview · `2022-01-01`
  - Existing methods in portfolio management deterministically produce an optimal portfolio. However, according to modern portfolio theory, there exists a trade-off between a portfolio’s expected returns and risks. Therefore, the optimal portfolio does not exist definitively, but sev…

- **[Cryptocurrency Trading Agent Using Deep Reinforcement Learning](https://openreview.net/forum?id=XW3tnMhPFu)**
  - *Uwais Suliman, Terence L. van Zyl, Andrew Paskaramoorthy*
  - **ICML 2025** · OpenReview · `2022-01-01`
  - Cryptocurrencies are peer-to-peer digital assets monitored and organised by a blockchain network. Price prediction has been a significant focus point with various machine learning algorithms, especially concerning cryptocurrency. This work addresses the challenge faced by traders…

- **[Cryptocurrency Price Prediction with Convolutional Neural Network and Stacked Gated Recurrent Unit](https://openreview.net/forum?id=98spjLJzqq)**
  - *Chuen Yik Kang, Chin-Poo Lee, Kian-Ming Lim*
  - **ICML 2025** · OpenReview · `2022-01-01`
  - Virtual currencies have been declared as one of the financial assets that are widely recognized as exchange currencies. The cryptocurrency trades caught the attention of investors as cryptocurrencies can be considered as highly profitable investments. To optimize the profit of th…

- **[A Deep Learning-Based Cryptocurrency Price Prediction Model That Uses On-Chain Data](https://openreview.net/forum?id=6XBg6f3kBb)**
  - *Gyeongho Kim, Dong-Hyun Shin, Jaegyeong Choi et al.*
  - **ICML 2025** · OpenReview · `2022-01-01`
  - Cryptocurrency has recently attracted substantial interest from investors due to its underlying philosophy of decentralization and transparency. Considering cryptocurrency’s volatility and unique characteristics, accurate price prediction is essential for developing successful in…

- **[Cryptocurrency Price Prediction With Multi-task Multi-step Sequence-to-Sequence Modeling](https://openreview.net/forum?id=x5ZNDu77kF)**
  - *Jesper T. Kristensen, Juan P. Madrigal-Cianci, Giorgos Felekis et al.*
  - **ICML 2025** · OpenReview · `2022-01-01`
  - In the scientific and commercial worlds, predicting cryptocurrency prices over time has gotten a lot of interest. Most related studies use variations of Recurrent Neural Networks to forecast the next value of a single coin due to the temporal nature of the challenge. As a result,…

- **[Financial fraud risk analysis based on audit information knowledge graph](https://openreview.net/forum?id=85kQohPZew)**
  - *Huidong Wu, Yanpeng Chang, Jianping Li et al.*
  - **ICML 2025** · OpenReview · `2021-01-01`
  - The frequent occurrence of financial fraud caused by listed companies has seriously hindered the healthy development of the capital market. Existing studies usually analyze financial fraud through the effectiveness of audit opinion or the correlation between auditor change rate a…

- **[Financial fraud detection using the related-party transaction knowledge graph](https://openreview.net/forum?id=Ib8D0OFUDt)**
  - *Xuting Mao, Hao Sun, Xiaoqian Zhu et al.*
  - **ICML 2025** · OpenReview · `2021-01-01`
  - Financial fraud detection has gained constant attention from researchers, practitioners, and regulators. Because of its concealment and ease of manipulation, related-party transactions (RPTs) among firms have become a usual way to implement financial fraud. However, the tradition…

- **[Trading strategy of structured mutual fund based on deep learning network](https://openreview.net/forum?id=oh1ymyx23K)**
  - *Jiao Chen, Changqing Luo, Lurun Pan et al.*
  - **ICML 2025** · OpenReview · `2021-01-01`
  - Highlights•Deep learning network is constructed for trading strategy of structured fund.•Deep learning network is useful for modeling structured fund’s trading strategy.•Considering trading behavior and share numbers can improve model performance.•Transfer learning can stabilize…

- **[Trading off data resource availability and privacy preservation in multi-layer network transaction](https://openreview.net/forum?id=FsX7y5IZl3)**
  - *Yun Hu, Chunguo Li, Aiqun Hu et al.*
  - **ICML 2025** · OpenReview · `2021-01-01`
  - The big data market solves the problem of the effective utilization of data through treating data as the circulating commodity in the market. The existing body of research on the big data market suggests that either improving the availability of published data or protecting sensi…

- **[Trading with the Momentum Transformer: An Intelligent and Interpretable Architecture](https://arxiv.org/abs/2112.08534)**
  - *Kieran Wood, Sven Giegerich, Stephen J. Roberts et al.*
  - **ICML 2025** · OpenReview · `2021-01-01`
  - We introduce the Momentum Transformer, an attention-based deep-learning architecture, which outperforms benchmark time-series momentum and mean-reversion trading strategies. Unlike state-of-the-art Long Short-Term Memory (LSTM) architectures, which are sequential in nature and ta…

- **[Cryptocurrency Usage Impact on Perceived Benefits and Users’ Behaviour](https://openreview.net/forum?id=iOEHErWiXz)**
  - *{'fullname': 'Omar Alqaryouti'}, {'fullname': 'Nur Siyam'}, {'fullname': 'Zainab Alkashri'} et al.*
  - **ICML 2025** · OpenReview · `2020-04-17`
  - This paper aims to analyse the impact of Cryptocurrency usage on users’ perceived benefits and behaviour. The Technology Acceptance Model has been used as foundation for this research. In this study, three main factors were examined, namely perceived ease of use, perceived benefi…

- **[Financial news recommendation based on graph embeddings](https://openreview.net/forum?id=zzffQUnh7x)**
  - *Jiangtao Ren, Jiawei Long, Zhikang Xu*
  - **ICML 2025** · OpenReview · `2019-01-01`
  - Highlights•We introduce NNR, a graph-based method for financial news recommendation that outperforms the commonly used baselines.•We develop INNR, an incremental approach that makes the recommendation process more efficient.•We combine NNR and INNR to create a graph embeddings-ba…

- **[Towards Decentralized Equilibrium Asset Trading Based on Blockchain](https://openreview.net/forum?id=WtEKcbKlao)**
  - *Kai Lei, Maoyu Du, Liwei Yang et al.*
  - **ICML 2025** · OpenReview · `2019-01-01`
  - The last decade has witnessed the explosive growth of digital tokens and cryptocurrencies including Bitcoin, reward programs and various tokens on Ethereum. However, trading these heterogeneous and non-financial digital assets often encounters substantial liquidity barriers due t…

- **[Cryptocurrency Usage Impact on Perceived Benefits and Users' Behaviour](https://openreview.net/forum?id=XfaL2qmyIE)**
  - *Omar Alqaryouti, Nur Siyam, Zainab Alkashri et al.*
  - **ICML 2025** · OpenReview · `2019-01-01`
  - This paper aims to analyse the impact of Cryptocurrency usage on users’ perceived benefits and behaviour. The Technology Acceptance Model has been used as foundation for this research. In this study, three main factors were examined, namely perceived ease of use, perceived benefi…

- **[Computation of Loss Distribution Based on the Structural Model for Credit Portfolios](https://openreview.net/forum?id=H9YyL2epYt)**
  - *Meng Han*
  - **ICML 2025** · OpenReview · `2018-01-01`
  - Credit risk analysis and management at the portfolio level is a challenging issue for financial institutions due to their portfolios’ large size, heterogeneity and complex correlation structure. In this thesis, we propose several new asymptotic methods and exact methods to comput…

- **[Portfolio approaches for constraint optimization problems](https://openreview.net/forum?id=j3FK0IgKQi)**
  - *Roberto Amadini, Maurizio Gabbrielli, Jacopo Mauro*
  - **ICML 2025** · OpenReview · `2016-01-01`
  - Within the Constraint Satisfaction Problems (CSP) context, a methodology that has proven to be particularly performant consists of using a portfolio of different constraint solvers. Nevertheless, comparatively few studies and investigations have been done in the world of Constrai…

- **[Portfolio Methods for Optimal Planning: An Empirical Analysis](https://openreview.net/forum?id=475019BUk2)**
  - *Mattia Rizzini, Chris Fawcett, Mauro Vallati et al.*
  - **ICML 2025** · OpenReview · `2015-01-01`
  - Combining the complementary strengths of several algorithms through portfolio approaches has been demonstrated to be effective in solving a wide range of AI problems. Notably, portfolio techniques have been prominently applied to suboptimal (satisficing) AI planning. Here, we con…

- **[Portfolio performance and risk-based assessment of the PORTRAIT tool](https://openreview.net/forum?id=nePDRDlqmL)**
  - *Konstantina Pendaraki, Nikolaos I. Spanoudakis*
  - **ICML 2025** · OpenReview · `2015-01-01`
  - In this paper we evaluate and extend the PORTRAIT tool. PORTRAIT applies an argumentation based methodology for composing fund portfolios. Argumentation allows for combining different contexts and preferences in a way that can be optimized. It allows for defining a set of differe…

- **[Portfolio Methods in Uncertain Contexts. (Méthodes de portefeuille en contexte incertain)](https://openreview.net/forum?id=UOZdaO3HdK)**
  - *Jialin Liu*
  - **ICML 2025** · OpenReview · `2015-01-01`
  - en fr This manuscript concentrates in studying methods to handle the noise, including using resampling methods to improve the convergence rates and applying portfolio methods to cases with uncertainties (games, and noisy optimization in continuous domains).Part I will introduce t…

- **[Financial Market Prediction Based On Online Opinion Ensemble](https://openreview.net/forum?id=GfwxqxCXjR)**
  - *Wei Xu, Daoyuan Sun, Zihe Meng et al.*
  - **ICML 2025** · OpenReview · `2012-01-01`
  - Financial market prediction is one of the most attractive research areas in financial data mining field because of its available data and potential profits. Financial market prediction has been paid much attention by many researchers and practitioners. Huge numbers of forecasting…

- **[Trading Agents](https://openreview.net/forum?id=8QTqyKAeeN)**
  - *Michael P. Wellman*
  - **ICML 2025** · OpenReview · `2011-01-01`
  - Automated trading in electronic markets is one of the most common and consequential applications of autonomous software agents.

- **[Financial supply chain management](https://openreview.net/forum?id=qNRO4hqcog)**
  - *Miao He, Changrui Ren, Bing Shao et al.*
  - **ICML 2025** · OpenReview · `2010-01-01`
  - To effectively manage a supply chain, we should no longer focus on physical flow and informational flow only, but also the financial flow. The financial supply chain management (FSCM) extracts capital tied to the raw material, work-in-process, inventory in transit, and accounts r…

- **[Financial Forecasting with Gompertz Multiple Kernel Learning](https://openreview.net/forum?id=61F5yY82AP)**
  - *Han Qin, Dejing Dou, Yue Fang*
  - **ICML 2025** · OpenReview · `2010-01-01`
  - Financial forecasting is the basis for budgeting activities and estimating future financing needs. Applying machine learning and data mining models to financial forecasting is both effective and efficient. Among different kinds of machine learning models, kernel methods are well…

- **[Portfolio optimization for wealth-dependent risk preferences](https://openreview.net/forum?id=a9ZZOydRP9)**
  - *Luis Miguel Rios, Nikolaos V. Sahinidis*
  - **ICML 2025** · OpenReview · `2010-01-01`
  - Empirical and theoretical studies of preference structures of investors have long shown that personal and corporate utility is typically multimodal, implying that the same investor can be risk-averse at certain levels of wealth while risk-seeking at others. In this paper, we cons…

- **[Portfolio construction using argumentation and hybrid evolutionary forecasting algorithms](https://openreview.net/forum?id=Q76JVm1o5n)**
  - *Nikolaos I. Spanoudakis, Konstantina Pendaraki, Grigorios N. Beligiannis*
  - **ICML 2025** · OpenReview · `2009-01-01`
  - In the current contribution, an application for constructing mutual fund portfolios is presented. This approach comprises several Intelligent Methods, namely an argumentation based decision making framework and a hybrid evolutionary forecasting algorithm which combines Genetic Al…

- **[Resource-Bounded Fraud Detection](https://openreview.net/forum?id=dOUXFZ9lCD)**
  - *Luís Torgo*
  - **ICML 2025** · OpenReview · `2007-01-01`
  - This paper describes an approach to fraud detection targeted at applications where this task is followed by a posterior human analysis of the signaled frauds. This is a frequent setup on fraud detection applications (e.g. credit card misuse, telecom fraud, etc.). In real world ap…

- **[Application of Large Language Model Fine-Tuning in Financial News Sentiment Recognition](https://dl.acm.org/doi/pdf/10.1145/3832928.3833015)**
  - *Le-Le Zhang*
  - **ICML 2026** · `2026-05-15`
  - The application of sentiment information in financial market analysis has drawn growing attention from both academia and industry. Nevertheless, as the volume of financial news and textual data continues to expand, traditional manual analysis methods show obvious limitations in t…

- **[MAS-GPT: Training LLMs to Build LLM-based Multi-Agent Systems](https://arxiv.org/abs/2503.03686)**
  - *Rui Ye, Shuo Tang, Rui Ge et al.*
  - **ICML 2025** · `2025-03-05`
  - LLM-based multi-agent systems (MAS) have shown significant potential in tackling diverse tasks. However, to design effective MAS, existing approaches heavily rely on manual configurations or multiple calls of advanced LLMs, resulting in inadaptability and high inference costs. In…

- **[MedRAX: Medical Reasoning Agent for Chest X-ray](https://arxiv.org/abs/2502.02673)**
  - *Adibvafa Fallahpour, Jun Ma, Alif Munim et al.*
  - **ICML 2025** · `2025-02-04`
  - Chest X-rays (CXRs) play an integral role in driving critical decisions in disease management and patient care. While recent innovations have led to specialized models for various CXR interpretation tasks, these solutions often operate in isolation, limiting their practical utili…


### ICLR

- **[MCP-SafetyBench: A Benchmark for Safety Evaluation of Large Language Models with Real-World MCP Servers](https://arxiv.org/abs/2512.15163)**
  - *Xuan Zong, Zhiqi Shen, Lei Wang et al.*
  - **ICLR 2025** · `2025-12-17`
  - Large language models (LLMs) are evolving into agentic systems that reason, plan, and operate external tools. The Model Context Protocol (MCP) is a key enabler of this transition, offering a standardized interface for connecting LLMs with heterogeneous tools and services. Yet MCP…

- **[RedCodeAgent: Automatic Red-teaming Agent against Diverse Code Agents](https://arxiv.org/abs/2510.02609)**
  - *Cheng-Quan Guo, Chulin Xie, Yu Yang et al.*
  - **ICLR 2025** · `2025-10-02`
  - Code agents have gained widespread adoption due to their strong code generation capabilities and integration with code interpreters, enabling dynamic execution, debugging, and interactive programming capabilities. While these advancements have streamlined complex workflows, they…


### CVPR

- **[CodeV: Code with Images for Faithful Visual Reasoning via Tool-Aware Policy Optimization](https://arxiv.org/abs/2511.19661)**
  - *Xinhai Hou, Shao-Yuan Xu, Manan Biyani et al.*
  - **CVPR 2025** · `2025-11-24`
  - Agentic vision-language models are increasingly trained to"think with images"by calling image operations. However, we show that high final-answer accuracy often hides unfaithful visual reasoning: models may invoke tools on irrelevant regions or ignore tool outputs entirely, yet s…


### KDD

- **[Agent-Diff: Benchmarking LLM Agents on Enterprise API Tasks via Code Execution with State-Diff-Based Evaluation](https://arxiv.org/abs/2602.11224)**
  - *Hubert M. Pysklo, Artem Zhuravel, Patrick Watson*
  - **KDD 2026** · `2026-02-11`
  - We present Agent-Diff, a novel benchmarking framework for evaluating agentic Large Language Models (LLMs) on real-world productivity software API tasks via code execution. Agentic LLM performance varies due to differences in models, external tool access, prompt structures, and ag…


### ACL

- **[InfraMaint: Can Coding Agents Maintain Low-Resource AI Infrastructure?](https://arxiv.org/abs/2612.20437v1)**
  - *Jiawei Liu, Can Chen, Zhuo Li et al.*
  - **ACL** · `2026-12-13`
  - Coding agents have progressed rapidly on GPU-based AI infrastructure, yet their effectiveness on low-resource accelerators such as NPUs remains unclear. Existing benchmarks mostly evaluate isolated kernels or mature GPU repositories, leaving real-world maintenance on these platfo…

- **[$α$-Smith: Workflow-Level Fuzzing for Agent Frameworks](https://arxiv.org/abs/2612.20320v1)**
  - *Yifan Xiong, Hongyuan Liang, Zhenpeng Chen et al.*
  - **ACL** · `2026-12-13`
  - Agent applications are built on top of agent frameworks, which provide reusable APIs as building blocks. Developers typically design an agent workflow, a high-level blueprint of the application logic, and implement it as an executable agent application by composing framework APIs…

- **[AfriSpeech-MultiBench: A Verticalized Multidomain Multicountry Benchmark Suite for African Accented English ASR](https://arxiv.org/abs/2511.14255)**
  - *Gabrial Zencha Ashungafac, M. Sanni, Busayo Awobade et al.*
  - **ACL 2025** · `2025-11-18`
  - Recent advances in speech-enabled AI, including Google's NotebookLM and OpenAI's speech-to-speech API, are driving widespread interest in voice interfaces globally. Despite this momentum, there exists no publicly available application-specific model evaluation that caters to Afri…

- **[SecureWebArena: A Holistic Security Evaluation Benchmark for LVLM-based Web Agents](https://arxiv.org/abs/2510.10073)**
  - *Zong-Hao Ying, Yang-Guang Shao, Jian-Le Gan et al.*
  - **ACL 2025** · `2025-10-11`
  - Large vision-language model (LVLM)-based web agents are emerging as powerful tools for automating complex online tasks. However, when deployed in real-world environments, they face serious security risks, motivating the design of security evaluation benchmarks. Existing benchmark…

- **[Beyond N-Grams: Rethinking Evaluation Metrics and Strategies for Multilingual Abstractive Summarization](https://arxiv.org/abs/2507.08342)**
  - *Itai Mondshine, Tzuf Paz-Argaman, Reut Tsarfaty*
  - **ACL 2025** · `2025-07-10`
  - Automatic n-gram based metrics such as ROUGE are widely used for evaluating generative tasks such as summarization. While these metrics are considered indicative (even if imperfect) of human evaluation for English, their suitability for other languages remains unclear. To address…

- **[MultiFinBen: Benchmarking Large Language Models for Multilingual and Multimodal Financial Application](https://arxiv.org/abs/2506.14028)**
  - *Xue-Qing Peng, Ling-Fei Qian, Yan Wang et al.*
  - **ACL 2025** · `2025-06-16`
  - Real-world financial analysis involves information across multiple languages and modalities, from reports and news to scanned filings and meeting recordings. Yet most existing evaluations of LLMs in finance remain text-only, monolingual, and largely saturated by current models. T…

- **[METAL: A Multi-Agent Framework for Chart Generation with Test-Time Scaling](https://arxiv.org/abs/2502.17651)**
  - *Bing-Xuan Li, Yi-Wei Wang, Jiu-Xiang Gu et al.*
  - **ACL 2025** · `2025-02-24`
  - Chart generation aims to generate code to produce charts satisfying the desired visual properties, e.g., texts, layout, color, and type. It has great potential to empower the automatic professional report generation in financial analysis, research presentation, education, and hea…

- **[G-Safeguard: A Topology-Guided Security Lens and Treatment on LLM-based Multi-agent Systems](https://arxiv.org/abs/2502.11127)**
  - *Shilong Wang, Gui-Min Zhang, Miao Yu et al.*
  - **ACL 2025** · `2025-02-16`
  - Large Language Model (LLM)-based Multi-agent Systems (MAS) have demonstrated remarkable capabilities in various complex tasks, ranging from collaborative problem-solving to autonomous decision-making. However, as these systems become increasingly integrated into critical applicat…


### EMNLP

- **[Let Them Steal: Trapping Large Language Model Extraction Attacks with Knowledge Honeypot](https://arxiv.org/abs/2606.15810)**
  - *Yu-Yang Dai, Yu-Shun Dong*
  - **EMNLP 2026** · `2026-06-14`
  - Large language models deployed as commercial APIs are vulnerable to model extraction attacks, while existing defenses either act too late or degrade utility for legitimate users. We propose \textbf{Knowledge Trap}, a defense that redirects extraction attacks toward low-transferab…


### IJCAI

- **[Fin-PRM: A Domain-Specialized Process Reward Model for Financial Reasoning in Large Language Models](https://arxiv.org/abs/2508.15202)**
  - *Jie Zhu, Yuanchen Zhou, Shuo Jiang et al.*
  - **IJCAI 2025** · `2025-08-21`
  - Process Reward Models (PRMs) supervise intermediate reasoning steps in large language models (LLMs), but existing PRMs are mainly trained on general-domain data and struggle with the structured, symbolic, and fact-sensitive nature of financial reasoning. Financial tasks require n…


### Other / arXiv

- **[Nex N3-266B-Base Technical Report: Scaling Human Supervision to the Full Pre-training Corpus](https://arxiv.org/abs/2612.19608)**
  - *Kangjie Bao, Xiaojie Cai, Xintong Cai et al.*
  - 🤗 · `2026-12-12`
  - We present N3-266B-Base, a pre-trained mixture-of-experts (MoE) model with 266B total and 13B active parameters, trained from scratch on 15.8T tokens in two months. Human supervision of pre-training data has so far been limited to filters and spot checks. We instead build it into…

- **[SWE-Quant: Benchmarking Coding Agents on Real-World Quantitative Finance Tasks](https://arxiv.org/abs/2612.21946v1)**
  - *Yifei Li, Zhehao Yin, Jie Yan et al.*
  - `2026-12-14`
  - As autonomous coding agents achieve strong performance in general software engineering, they are increasingly adopted across quantitative research and trading systems. Unlike general software bugs that surface as explicit crashes, quantitative defects often fail silently: code ex…

- **[Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding](https://arxiv.org/abs/2612.21852v1)**
  - *Jiajun Pan, Qi Zhu, Xiaoling Gu et al.*
  - `2026-12-14`
  - Multimodal Document Understanding (MDU) requires grounding answers in documents spanning hundreds of pages with dense text and complex layouts. Current approaches, ranging from one-shot retrieval to iterative RAG, struggle to navigate this massive information space, often falling…

- **[VIC-HTN: Verifiable Intent Compilation with LLMs as Untrusted Parsers](https://arxiv.org/abs/2612.21640v1)**
  - *Hong Kang, Eric Wang, Oguzhan Baser et al.*
  - `2026-12-14`
  - Large language model (LLM) agents increasingly turn natural-language requests into real-world actions, where a single hallucinated field can cause irreversible loss. We study this problem in decentralized finance (DeFi), a high-stakes domain where every transaction can be replaye…

- **[From Tasks to Projects: Long-Horizon Software Engineering Agents](https://arxiv.org/abs/2612.21569v1)**
  - *Yanlin Li, Tianjie Ju, Kaixin Li et al.*
  - `2026-12-14`
  - Software engineering agents can now navigate repositories, run tests, and resolve many real GitHub issues. Most evaluations, however, score each issue in isolation and discard the agent's patch afterward, whereas real projects accumulate: today's changes constrain tomorrow's work…

- **[RACER: Role-Aligned Construction for Exploration Rules in LLM Agents](https://arxiv.org/abs/2612.21493v1)**
  - *Haotian Xiang, Heng Zhang, Qin Lu*
  - `2026-12-14`
  - Large language models (LLMs) have been adapted to sequential decision-making through prompting, reflection, and in-context learning, yet these mechanisms do not reliably produce the efficient exploration that RL demands. A recent algorithm-first approach implements Posterior Samp…

- **[Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory](https://arxiv.org/abs/2612.21492v1)**
  - *Muhammad Salman Al Farisi, Tian Huat Tan*
  - `2026-12-14`
  - Long-term memory is now standard for LLM agents, but current systems cannot reliably erase requested facts. Deleting records that explicitly state a target fact fails because memory stores redundant, inferentially connected information: removed values can still be deduced from le…

- **[Swarms as Hot Molecules: A Thermodynamics of Agentic Communication](https://arxiv.org/abs/2612.21331v1)**
  - *Alán Aspuru-Guzik, Varinia Bernales*
  - `2026-12-14`
  - Agents that build software together must talk, and every word they exchange is paid for in tokens. Little is known about what their messages carry or what they cost. Here, in the second letter of our series on software thermodynamics, we extend the theory from one agent to a swar…

- **[QuantModelBench: Can AI Agents Build Financial Models That Generalize?](https://arxiv.org/abs/2612.22068v1)**
  - *Jincen Luo, Rui Gao, Hao Liang et al.*
  - `2026-12-14`
  - Existing financial LLM benchmarks mainly test reasoning over financial reports and tables or translating specified strategies into executable code. These tasks assess financial understanding and reliable execution, leaving open whether agents can independently construct financial…

- **[From Persuasion to Unauthorized Action: Agent-Targeted Social Engineering in Organizational AI Systems](https://arxiv.org/abs/2612.21905v1)**
  - *Minjung Park, Soyoun Kim, Jungbin Shin et al.*
  - `2026-12-14`
  - As AI agents increasingly interpret organizational requests and execute consequential actions through connected tools, socially persuasive information in such communications may lead to unauthorized operational behavior. This study introduces Agent-targeted Social Engineering as…

- **[A Neuro-Symbolic Architecture for Safe and Feasible Self-Recovery in Multi-Agent Manufacturing Systems](https://arxiv.org/abs/2612.21679v1)**
  - *Jonghan Lim, Shih-Jie Shih, Jiabao Zhao et al.*
  - `2026-12-14`
  - With the growing demand for individualized products, manufacturers face a wider range of product requirements and operating conditions on the shop floor. This variety makes disruptions more challenging to anticipate and limits the use of predefined recovery plans. Multi-agent man…

- **[FedPDS: Dual-Path Personalized Federated Learning Under Dynamic Class-Proportion Shift](https://arxiv.org/abs/2612.22223v1)**
  - *Junhao Xu, Zhengwei Ni, Zhengguo Sheng et al.*
  - `2026-12-14`
  - In personalized federated learning with intermittent client participation, dynamic class proportion shift affects current predictions and changes class contributions to shared backbone gradients. We propose FedPDS (Federated Proportion-Guided Dual-Path Supervision) for federated…

- **[Implied Volatility Surface Forecasting Under Earnings-Driven Distribution Shift: Transfer from Ordinary Trading Days](https://arxiv.org/abs/2612.21344v1)**
  - *Hyunoh Yeo, Jaehoon Lee, Seunghan Lee et al.*
  - `2026-12-14`
  - Forecasting models work when test days look like training days. For the implied-volatility surface this usually holds, since the surface changes little from one day to the next. The exception arrives on a schedule. An earnings announcement is known in advance, yet the surface res…

- **[Contrastive Representation Learning and Semantic State Substitution for Improved Out-of-Sample Performance and Explainability in Portfolio Reinforcement Learning](https://arxiv.org/abs/2612.21306v1)**
  - *Jun-Hyeok Ha, Dongil Kim, Bogeon Kim et al.*
  - `2026-12-14`
  - Reinforcement learning policies are optimized from finite experience, making reliable and consistent inference difficult in poorly covered states. We propose a novel inference framework combining contrastive representation learning with semantic state substitution and evaluate it…

- **[Corporate Bond Valuation with Machine Learning: Model Choice and Investment Performance](https://arxiv.org/abs/2612.21541v1)**
  - *Kaname Imagawa*
  - `2026-12-14`
  - This study examines how corporate bond valuation model choice affects spread explanatory power, relative valuation, and investment performance. Using USD-denominated investment-grade corporate bonds, we compare a linear regression model and four tree-based models. Boosting-based…

- **[Automating Combinatorial Optimization Knowledge Transfer with LLMs](https://arxiv.org/abs/2612.21047v1)**
  - *Ni Zhang, Yining Ma, Han Zheng et al.*
  - `2026-12-13`
  - Developing combinatorial optimization algorithms is time-consuming and labor-intensive. While recent LLM-based methods enable automated algorithm design, they often overlook the transferable knowledge encoded in mature solvers. In this paper, we study Automated Knowledge Transfer…

- **[El Agente Creativo: The Many Ways an Idea Begins](https://arxiv.org/abs/2612.21016v1)**
  - *Zijian Zhang, Jérôme F. Gonthier, Kouhei Nakaji et al.*
  - `2026-12-13`
  - An autonomous research agent should not only automate established workflows: it should also propose research ideas on its own. When one agent handles both ideation and implementation, should it write the ideas itself or direct separate calls to write them? We introduce El Agente…

- **[Learning Where to Learn: Scenario Evolution for Multi-Agent Pathfinding](https://arxiv.org/abs/2612.20811v1)**
  - *Artem Pshenitsyn, Anton Andreychuk, Konstantin Yakovlev et al.*
  - `2026-12-13`
  - Multi-Agent Pathfinding (MAPF) is a fundamental coordination problem in which multiple agents must navigate to individual goals without collisions. Learning-based solvers shift much of the computation from online planning to offline training by learning decentralized policies fro…

- **[QwenPaw-Data 2.0: An Agentic Data System for Reliable and Adaptive Enterprise Analytics](https://arxiv.org/abs/2612.20375v1)**
  - *Bolin Ding, Ling Ding, Zhihao Ding et al.*
  - `2026-12-13`
  - Enterprise analytics requires systems to track changing business definitions, resolve intent through interaction, and improve analytical methods across tasks. We present QwenPaw-Data 2.0, a manageable and evolvable agentic data system that coordinates enterprise knowledge, reusab…

- **[Think Outside the Blocks: Generating Custom End-to-End Transceiver Links](https://arxiv.org/abs/2612.21219v1)**
  - *Priam Alataris, Brandon Nguyen, Anton Xue et al.*
  - `2026-12-13`
  - The combination of software-defined radios with recent advances in AI coding agents could enable wireless systems to autonomously design communication links that meet application requirements under diverse hardware and propagation conditions. We introduce ALDIS, an agentic system…

- **[How LLMs Distinguish Threats from Offers](https://arxiv.org/abs/2612.20614v1)**
  - *Julia Karbing, Philip Torr, Lewis Hammond*
  - `2026-12-13`
  - Threats and offers are fundamental to strategic interactions between agents. Competently navigating multi-agent settings requires the ability to distinguish between threats and offers and assess their strategic implications. With the prospect of LLM-based autonomous agents being…

- **[Before the Fall: Large-Scale Prediction of Bankruptcy and Default from Heterogeneous Data](https://arxiv.org/abs/2612.21061v1)**
  - *Loris Cino, Stefano Piersanti, Aris Anagnostopoulos*
  - `2026-12-13`
  - In this study, we develop a machine learning framework to forecast both bankruptcy and default one year ahead. We use data on Italian firms from heterogeneous sources, including balance-sheet variables, financial ratios, granular credit information, and firm-level attributes over…

- **[MAGIA: An Open-Source Mesh-of-Tiles Platform for Edge Physical AI](https://arxiv.org/abs/2612.21166v1)**
  - *Francesco Conti, Lorenzo Zuolo, Alberto Dequino et al.*
  - `2026-12-13`
  - Emerging physical Artificial Intelligence (AI) workloads, such as vision-based robotics, require orders-of-magnitude higher performance than previous-generation Convolutional Neural Networks. Mesh-of-tiles architectures with many clusters connected by a Network-on-Chip (NoC) have…

- **[When to Make, Take, or Wait: A Level 3 Research Design for Fixed-Income Market Making and Short-Horizon Risk Taking](https://arxiv.org/abs/2612.21155v1)**
  - *Yunfan Zhao*
  - `2026-12-13`
  - A short-horizon price forecast leaves a trading desk with three choices: post a limit order, trade immediately at someone else's price, or wait. We propose a paired experiment in U.S. Treasury futures to measure whether individual order events improve that decision relative to ag…

- **[Can a Driving World Model Take Both Exits? Shortcut Certificates, Interaction Thresholds, and Observer Error](https://arxiv.org/abs/2612.20678v1)**
  - *Tianyi Yang, Jiazhe Wang, Jianyun Xu*
  - `2026-12-13`
  - If a driving model takes either exit on request, did it need to see the road? A camera-blind rule solves all 60 paired histories at every travel distance from 29.67 to 82.49 metres. We test which inputs a task requires, which interactions its scores imply, and how motion is measu…

- **[Periodic Refresh of Direct Feedback in Dense Neural Networks](https://arxiv.org/abs/2612.20498v1)**
  - *Xingcheng Fu, Xianjun Chen, Zhihao Li*
  - `2026-12-13`
  - How often should a dense network recompute the map from its output error to each hidden layer? DenseLocalNetwork periodically constructs these maps from the current weights and the mean activation derivatives of a minibatch. Between refreshes, every hidden layer projects the same…

- **[A Balanced Cross-Family Benchmark for Algorithm Selection in Continuous Optimization](https://arxiv.org/abs/2612.21132v1)**
  - *Martin van der Schelling, Deepesh Toshniwal, Miguel A. Bessa*
  - `2026-12-13`
  - Algorithm selection maps each optimization problem to the optimizer expected to perform best on it. For this mapping to generalize, a selector must be trained on a diverse set of landscape characteristics, but standard benchmark suites are not suited for this task: on many proble…

- **[Which User Preferences Survive an Agent Migration? A Small Calibration Controller Between the Harness and a Frozen Foundation Model](https://arxiv.org/abs/2612.19988v1)**
  - *Yaxiao Liu, Pengbo Liu, Jiaxing Song*
  - `2026-12-12`
  - An analyst asks an agent to lead a presentation with recommendations. Should the next presentation use the same ordering? The answer depends on the intended audience, the duration of the change and the permissions attached to its evidence. Even a correct answer can produce the wr…

- **[Beyond News Sentiment: Decoupling Fact, Belief, and Price for Uncertainty-Aware LLM Trading](https://arxiv.org/abs/2612.19943v1)**
  - *Xinyue Shen, HaoWen Deng, Xiaoling Hao*
  - `2026-12-12`
  - Large language model (LLM) trading agents increasingly process breaking news and social streams, yet text-mediated pipelines conflate claim veracity, echo-amplified crowd belief, and market pricing, causing costly hype chasing or panic selling. We observe that sustainable event-d…

- **[Towards Physical Self-Augmentation in Agentic Robots: Artifact Creation for Everyday Interaction](https://arxiv.org/abs/2612.19868v1)**
  - *Yate Ge, Yueran Qi, Weiwei Guo*
  - `2026-12-12`
  - Agentic robots are beginning to improve their own behaviors and even their hardware for predefined tasks, but the bodies of robots deployed in everyday settings stay as shipped, limiting how they adapt to the situations and personal needs of daily life. We introduce physical self…

- **[Are We Testing the Target or the Stub? A Study of LLM-Generated Fuzz Harnesses for Autonomous Driving Software Stack](https://arxiv.org/abs/2612.19864v1)**
  - *Md Wasiul Haque, Sagar Dasgupta, Mizanur Rahman et al.*
  - `2026-12-12`
  - Fuzz testing relies on harnesses that connect generated inputs to the software under test. Large language models (LLMs) increasingly automate harness generation and compiler-guided repair, but successful compilation does not guarantee that the resulting harness exercises its inte…

- **[Passive-Action Residual Flow Matching for Agent-Responsive Limit Order Book Simulation](https://arxiv.org/abs/2612.19711v1)**
  - *Ximan Sun, Yanhui Ren, Zhipeng Cao*
  - `2026-12-12`
  - A limit order book simulator may need to support new order sizes after its no-action dynamics have been calibrated. We introduce Passive-Action Residual Flow Matching (PAR-FM), which generates a stochastic no-action trajectory and an action-dependent deviation from the same marke…

- **[Multi-Period Portfolio Optimization via Spatio-Temporal Graph Attention Networks for Tactical Wealth Accumulation](https://arxiv.org/abs/2612.19974v1)**
  - *Supriadi*
  - `2026-12-12`
  - Conventional graph-enhanced and hierarchical portfolio optimizers operate primarily in a myopic, single-period, self-financing setting that ignores ongoing investor cash inflows, remaining horizons, and trajectory-level wealth targets. Consequently, strategies tuned solely for ne…

- **[The CDS-Bond Basis in Mature Markets and Implications for Russia](https://arxiv.org/abs/2612.20291v1)**
  - *Egor S. Galkin*
  - `2026-12-12`
  - We study the CDS-bond basis, price discovery, news responses and hedging for US and European non-financial issuers over 2020--2026. The panel covers 51 issuers and 191 bonds; the main regression uses 31,187 bond-weeks. The sign of the basis depends on the benchmark curve: median…

- **[Online Habit Compilation with Sublinear Epistemic Wakeups under Non-Stationary Dynamics](https://arxiv.org/abs/2612.20085v1)**
  - *Shiqi Cao*
  - `2026-12-12`
  - Querying a large language model (LLM) at every embodied step incurs multi-second latency and linear token cost on repetitive routines, while frozen fast policies or single-signal deferral gates fail under unseen hazards or silent reward reversals. We present HabitController, a ze…

- **[Autonomous Self-Optimization of a Variable-Loop Transformer](https://arxiv.org/abs/2612.19950v1)**
  - *Canyon Grey Dell'Omo*
  - `2026-12-12`
  - A variable-loop transformer can run its shared middle layers more or fewer times on the same weights, trading compute for quality at inference. We ask whether such a model can use that dial on itself: spend idle compute at high depth on tasks it writes and checks itself, then fol…

- **[Resource-Bounded Adaptive AI for Fraud Detection: Prevalence-Aware Retraining under Delayed Supervision](https://arxiv.org/abs/2612.19729v1)**
  - *Balaji Kothandaraman*
  - `2026-12-12`
  - Resource-bounded adaptive AI systems must decide whether to retain or retrain deployed predictors using delayed and potentially misleading feedback. We study this decision with LightGBM in chronological replays of two synthetic fraud benchmarks: 1,000,000 Bank Account Fraud (BAF)…


---
*Generated 2026-12-15 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
