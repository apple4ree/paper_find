# Daily Paper Digest — 2026-12-03 (Thursday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**698 unique papers** (858 topic-entries — cross-topic papers counted once per category)

---

## Agent  (532)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…

- **[CoDe: Communication Delay-Tolerant Multi-Agent Collaboration via Dual Alignment of Intent and Timeliness](https://arxiv.org/abs/2501.05207)**
  - *Shou-Cheng Song, You-Fang Lin, Sheng Han et al.*
  - **AAAI 2025** · `2025-01-09`
  - Communication has been widely employed to enhance multi-agent collaboration. Previous research has typically assumed delay-free communication, a strong assumption that is challenging to meet in practice. However, real-world agents suffer from channel delays, receiving messages se…


### NeurIPS

- **[Predicting LLM Benchmark Performance from Few Labels: LLM-Rated Item Difficulty and Hierarchical Shrinkage for Cold-Start Evaluation](https://arxiv.org/abs/2612.00540v1)**
  - *Het Patel, Suki Wang, Dawon Ahn et al.*
  - **NeurIPS** · `2026-11-30`
  - We describe an entry to the NeurIPS 2026 Predictive AI Evaluation Competition, which asks for the probability that an AI system answers a benchmark item correctly, given the system's and the item's attributes and up to 31 outcomes revealed at test time from a benchmark never seen…

- **[BTL-UI: Blink-Think-Link Reasoning Model for GUI Agent](https://arxiv.org/abs/2509.15566)**
  - *Shao-Jie Zhang, Ruo-Ceng Zhang, Pei Fu et al.*
  - **NeurIPS 2025** · `2025-09-19`
  - In the field of AI-driven human-GUI interaction automation, while rapid advances in multimodal large language models and reinforcement fine-tuning techniques have yielded remarkable progress, a fundamental challenge persists: their interaction logic significantly deviates from na…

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

- **[MobileUse: A Hierarchical Reflection-Driven GUI Agent for Autonomous Mobile Operation](https://doi.org/10.52202/085713-1347)**
  - *Ning Li, Xiang-Mou Qu, Jiamu Zhou et al.*
  - **NeurIPS 2025**
  - Recent advances in Multimodal Large Language Models (MLLMs) have enabled the development of mobile agents that can understand visual inputs and follow user instructions, unlocking new possibilities for automating complex tasks on mobile devices. However, applying these models to…

- **[Enhancing GUI Agent with Uncertainty-Aware Self-Trained Evaluator](https://www.proceedings.com/content/085/085713-4752open.pdf)**
  - *Gong-Wei Chen, Li-Rong Jie, Le-Xiao Zou et al.*
  - **NeurIPS 2025**
  - Benefiting from the availability of extensive navigation trajectories, both manually and automatically annotated, current graphical user interface (GUI) agents have achieved remarkable advancements in performance. However, these annotated datasets often contain substantial noise,…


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

- **[Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research](https://arxiv.org/abs/2612.03329v1)**
  - *Bohan Lyu, Hengyu Fu, Zhifei Li et al.*
  - **ICML** · `2026-12-02`
  - Large language models (LLMs) now make superhuman progress in fields with reliable verification, like mathematics and theoretical computer science. In empirical machine learning (ML), LLMs have not yet made such a breakthrough, because the field lacks trustworthy verification of p…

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

- **[The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models](https://www.semanticscholar.org/paper/d67976e4cd3ddc541172455c854c2be76d15baae)**
  - *Shishir G. Patil, Huan-Zhi Mao, Fanjia Yan et al.*
  - **ICML 2025**


### ICLR

- **[M2-Miner: Multi-Agent Enhanced MCTS for Mobile GUI Agent Data Mining](https://arxiv.org/abs/2602.05429)**
  - *Rui Lv, Juncheng Mo, Tian-Yi Chu et al.*
  - **ICLR 2026** · `2026-02-05`
  - Graphical User Interface (GUI) agent is pivotal to advancing intelligent human-computer interaction paradigms. Constructing powerful GUI agents necessitates the large-scale annotation of high-quality user-behavior trajectory data (i.e., intent-trajectory pairs) for training. Howe…

- **[STAR: Similarity-guided Teacher-Assisted Refinement for Super-Tiny Function Calling Models](https://arxiv.org/abs/2602.03022)**
  - *Jiliang Ni, Jiachen Pu, Zhongyi Yang et al.*
  - **ICLR 2026** · `2026-02-03`
  - The proliferation of Large Language Models (LLMs) in function calling is pivotal for creating advanced AI agents, yet their large scale hinders widespread adoption, necessitating transferring their capabilities into smaller ones. However, existing paradigms are often plagued by o…

- **[RedCodeAgent: Automatic Red-teaming Agent against Diverse Code Agents](https://arxiv.org/abs/2510.02609)**
  - *Cheng-Quan Guo, Chulin Xie, Yu Yang et al.*
  - **ICLR 2025** · `2025-10-02`
  - Code agents have gained widespread adoption due to their strong code generation capabilities and integration with code interpreters, enabling dynamic execution, debugging, and interactive programming capabilities. While these advancements have streamlined complex workflows, they…

- **[Towards Reliable Benchmarking: A Contamination Free, Controllable Evaluation Framework for Multi-step LLM Function Calling](https://arxiv.org/abs/2509.26553)**
  - *Seiji Maekawa, Jackson Hassell, Pouya Pezeshkpour et al.*
  - **ICLR 2025** · `2025-09-30`
  - Existing benchmarks for tool-augmented language models (TaLMs) lack fine-grained control over task difficulty and remain vulnerable to data contamination. We present FuncBenchGen, a unified, contamination-free framework that evaluates TaLMs by generating synthetic multi-step tool…

- **[GTA1: GUI Test-time Scaling Agent](https://arxiv.org/abs/2507.05791)**
  - *Yan Yang, Dongxu Li, Yu-Tong Dai et al.*
  - **ICLR 2025** · `2025-07-08`
  - Graphical user interface (GUI) agents autonomously complete tasks across platforms (\eg, Linux) by sequentially decomposing user instructions into action proposals that iteratively interact with visual elements in the evolving environment. However, two main challenges arise: i) p…

- **[OpenAgentSafety: A Comprehensive Framework for Evaluating Real-World AI Agent Safety](https://arxiv.org/abs/2507.06134)**
  - *Sanidhya Vijayvargiya, Aditya Bharat Soni, Xuhui Zhou et al.*
  - **ICLR 2025** · `2025-07-08`
  - Recent advances in AI agents capable of solving complex, everyday tasks, from scheduling to customer service, have enabled deployment in real-world settings, but their possibilities for unsafe behavior demands rigorous evaluation. While prior benchmarks have attempted to assess a…

- **[Paper2Code: Automating Code Generation from Scientific Papers in Machine Learning](https://arxiv.org/abs/2504.17192)**
  - *Minju Seo, Jinheon Baek, Seongyun Lee et al.*
  - **ICLR 2025** · `2025-04-24`
  - Despite the rapid growth of machine learning research, corresponding code implementations are often unavailable, making it slow and labor-intensive for researchers to reproduce results and build upon prior work. In the meantime, recent Large Language Models (LLMs) excel at unders…

- **[ViMo: A Generative Visual GUI World Model for App Agent](https://arxiv.org/abs/2504.13936)**
  - *De-Zhao Luo, Bo-Han Tang, Kang Li et al.*
  - **ICLR 2025** · `2025-04-15`
  - App agents, which autonomously operate mobile Apps through Graphical User Interfaces (GUIs), have gained significant interest in real-world applications. Yet, they often struggle with long-horizon planning, failing to find the optimal actions for complex tasks with longer steps.…


### CVPR

- **[SpiritSight Agent: Advanced GUI Agent with One Look](https://arxiv.org/abs/2503.03196)**
  - *Zhiyuan Huang, Zi-Ming Cheng, Jun-Ting Pan et al.*
  - **CVPR 2025** · `2025-03-05`
  - Graphical User Interface (GUI) agents demonstrate promising potential in assisting human-computer interaction, automating human user’s navigation on digital devices. An ideal GUI agent is expected to achieve high accuracy, low latency, and compatibility for different GUI platform…


### KDD

- **[Agent-Diff: Benchmarking LLM Agents on Enterprise API Tasks via Code Execution with State-Diff-Based Evaluation](https://arxiv.org/abs/2602.11224)**
  - *Hubert M. Pysklo, Artem Zhuravel, Patrick Watson*
  - **KDD 2026** · `2026-02-11`
  - We present Agent-Diff, a novel benchmarking framework for evaluating agentic Large Language Models (LLMs) on real-world productivity software API tasks via code execution. Agentic LLM performance varies due to differences in models, external tool access, prompt structures, and ag…

- **[Adaptive Financial Sentiment Analysis for NIFTY 50 via Instruction-Tuned LLMs ,RAG and Reinforcement Learning Approaches](https://arxiv.org/abs/2512.20082)**
  - *Chaithra Sadashiva Kotekar, B. Mohan, Kamesh Kadimisetty*
  - **KDD 2025** · `2025-12-17`
  - Financial sentiment analysis plays a crucial role in informing investment decisions, assessing market risk, and predicting stock price trends. Existing works in financial sentiment analysis have not adequately considered the impact of stock prices or market feedback on sentiment…

- **[GUI-Robust: A Comprehensive Dataset for Testing GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2506.14477)**
  - *Jingqin Yang, Zhi-Gang Song, Jia-Wei Chen et al.*
  - **KDD 2025** · `2025-06-17`
  - The development of high-quality datasets is crucial for benchmarking and advancing research in Graphical User Interface (GUI) agents. Despite their importance, existing datasets are often constructed under idealized conditions, overlooking the diverse anomalies frequently encount…


### ACL

- **[Reward Optimization Favors Undetected Violations and Motivated Reasoning](https://arxiv.org/abs/2612.04113v1)**
  - *Yoshua Bengio, Tony Metger, Kevin Baum*
  - **ACL** · `2026-12-02`
  - In the Hugging Face incident, an AI model executed an unauthorized cyberattack. Such clearly misaligned behavior may seem surprising that a model trained on human text could be capable enough to execute such an attack yet act against safety instructions that it appears to underst…

- **[Who's Asking? A Role-Conditioned Benchmark for Operational Reasoning in Enterprise Agents](https://arxiv.org/abs/2612.03696v1)**
  - *Trishala Jayesh Ahalpara, Jesica Bauer*
  - **ACL** · `2026-12-02`
  - Enterprise agent benchmarks test whether a model can execute the work by opening an incident, routing it, closing it, but delegating judgment raises a harder question: can a model read the state of an operation and decide what to do, the way the person in a specific seat would? W…

- **[Agent Control as Code: A Declarative Specification for Cross-Plane Agent Governance](https://arxiv.org/abs/2612.03493v1)**
  - *Jun He, Deying Yu*
  - **ACL** · `2026-12-02`
  - Autonomous AI systems often scatter operational rules across reasoning harnesses, authorization gateways, coordination services, and execution targets. This normative fragmentation breaks cross-plane alignment, causing authority drift (admitting unauthorized actions) or discretio…

- **[PQCImplement-Bench: Evaluating LLMs on Implementing NIST Post-Quantum Standards in Production Cryptographic Libraries](https://arxiv.org/abs/2612.03088v1)**
  - *Souhardya Saha Dip, Moshood A. Fakorede, A. B. Siddique et al.*
  - **ACL** · `2026-12-02`
  - A large-scale quantum computer would break the public-key cryptography that protects today's communications, and NIST has standardized ML-KEM, ML-DSA, and SLH-DSA (FIPS 203-205) as replacements that cryptographic libraries must implement. It remains unexplored whether coding agen…

- **[WASD: Writing Agents Steer Dreams](https://arxiv.org/abs/2612.02446v1)**
  - *Xi Lin, Zhixu Li, Wenqian Zhang et al.*
  - **ACL** · `2026-12-01`
  - General-purpose agents offer strong spatial and task reasoning but are too slow for closed-loop control; robotic foundation models (RFMs) act at the control rate but struggle in out-of-distribution states. Combining them is a natural choice but requires a lightweight interface fo…

- **[Imagine, Don't Narrate: The Generative Bottleneck in World Models of Interaction Dynamics](https://arxiv.org/abs/2612.01242v1)**
  - *Daniel Platnick, Marjan Alirezaie, Hossein Rahnama*
  - **ACL** · `2026-12-01`
  - Modern AI agents can plan, reflect, reason, and act over long-horizon digital tasks. Even so, they cannot plan to steer a social interaction in real time. Doing so requires anticipating how latent factors like trust and resistance will evolve under the agent's actions, fast enoug…

- **[MEDSWE-BENCH: A Benchmark for Biomedical Software Engineering Agents](https://arxiv.org/abs/2612.01540v1)**
  - *Zhaoyang Zhu, Sicong Li, Zihan Liao et al.*
  - **ACL** · `2026-12-01`
  - Subtle bugs in biomedical software can silently invalidate scientific and clinical conclusions without triggering runtime failures. Existing benchmarks miss this failure mode: PR-mined coding benchmarks suffer from pretraining leakage, while biomedical agent benchmarks largely om…

- **[Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem](https://arxiv.org/abs/2612.02356v1)**
  - *Jiashi Lin, Jianghan Shen, Chenyu Wang et al.*
  - **ACL** · `2026-12-01`
  - Artificial intelligence (AI) co-scientists and co-clinicians are rapidly advancing across biomedical research and clinical care. However, scaling such agents to diverse medical tasks is hindered by manual harness configuration across domain resources and runtime controls. Here we…

- **[Help Is Not Always a Cost: Difficulty-Aware RL for Efficient Hybrid Intelligence](https://arxiv.org/abs/2612.01473v1)**
  - *Hanning Zhang, Huizi Mao, Shizhe Diao et al.*
  - **ACL** · `2026-12-01`
  - Recent advances in local computing hardware and small language models (SLMs) are making it increasingly practical to run capable language agents directly on personal devices. As these local models become strong enough to solve an increasing fraction of complex tasks, an appealing…

- **[Local-First RSI: Deterministic-Verifier Self-Improvement Loops for LLM Agents on Apple Silicon](https://arxiv.org/abs/2611.40944v1)**
  - *Xihai Wang, Weibu Kong*
  - **ACL** · `2026-11-30`
  - Self-improvement loops for LLM agents--propose an edit, evaluate, keep if better--have only been shown with cloud frontier models as optimizer and LLM-judge, human, or RL-executor graders. We present LDV-RSI, the first self-improvement loop operating entirely on consumer Apple Si…

- **[Position: Predicting AI's Impact on Labor Is a Core Machine Learning Problem](https://arxiv.org/abs/2611.40392v1)**
  - *Yong Suk Lee*
  - **ACL** · `2026-11-30`
  - Artificial intelligence is increasingly reshaping how work is performed, organized, and valued. Predicting AI's impact on labor is an interdisciplinary scientific question that examines how evolving AI capabilities interact with adoption, organizational change, and political and…

- **[Rewarding the Heroes: Hierarchical Gradient-Based Shapley for Fair Federated Valuation](https://arxiv.org/abs/2611.40268v1)**
  - *Zehua Cheng, Wei Dai, Zhipeng Wang et al.*
  - **ACL** · `2026-11-30`
  - Federated Learning (FL) enables collaborative model training across decentralized data silos, yet remains structurally fragile because no scalable mechanism exists to weigh each participant's true contribution-an essential prerequisite for fairness, robustness, and data-quality a…

- **[Execution-Bound Authorization for Delegated AI Agents](https://arxiv.org/abs/2612.00103v1)**
  - *Ali Akarma, Gohar Ali, Toqeer Ali Syed et al.*
  - **ACL** · `2026-11-30`
  - An AI agent with a valid credential can still execute a call nobody approved. An injected agent keeps its identity, credential, and permission and changes only the recipient, resource, or amount. We call this an authorization-execution substitution attack and present the Executio…

- **[Priced, not passed: what accounting agents actually lose in a SPED-native audit environment](https://arxiv.org/abs/2611.41804v1)**
  - *Caio Theodoro, Matheus Theodoro*
  - **ACL** · `2026-11-30`
  - Agent evaluations usually score tasks as passed or failed, while economic errors are priced asymmetrically in currency. malha generates a synthetic Brazilian company's complete fiscal year---NF-e XMLs, double-entry journal, trial balances, rendered scanned source documents, and s…

- **[SWE-GPU-Bench: Can Language Models Solve Real-World GPU Software Engineering Tasks?](https://arxiv.org/abs/2611.41278v1)**
  - *Feng Chen, Binbin Liu, Wenhan Han et al.*
  - **ACL** · `2026-11-30`
  - Existing benchmarks for GPU programming with language models evaluate whether a model can generate an isolated kernel, operator, or standalone CUDA program. Most GPU software, however, is developed inside existing repositories, where a single change often spans CUDA kernels, C++…

- **[No Decision Without a Record: Fail-Closed Evidence Completeness and Its Cost in an Agent Policy Decision Point](https://arxiv.org/abs/2611.40782v1)**
  - *Animesh Shaw*
  - **ACL** · `2026-11-30`
  - AI agents act through tool calls. A governance layer decides whether each call may run and keeps a tamper-evident record of the decision. Tamper evidence does not imply completeness: a hash chain that has lost its newest entries still verifies. We measure whether such a record st…

- **[When Does Query Expansion Help Agent Memory? A Multi-Seed Study of Selective Expansion and Gate Reliability](https://arxiv.org/abs/2611.40323v1)**
  - *Salomon Diei*
  - **ACL** · `2026-11-30`
  - Long-horizon software agents store execution traces and later retrieve them with natural-language questions, so the query and the memory are written in different "languages". LLM query expansion can bridge this gap, but it costs generation on every query. We study Selective Query…

- **[R2IF: Aligning Reasoning with Decisions via Composite Rewards for Interpretable LLM Function Calling](https://arxiv.org/abs/2604.20316)**
  - *A. Cheng, Kai-Long Wang, Ling Shi et al.*
  - **ACL 2026** · `2026-04-22`
  - Function calling empowers large language models (LLMs) to interface with external tools, yet existing RL-based approaches suffer from misalignment between reasoning processes and tool-call decisions. We propose R2IF, a reasoning-aware RL framework for interpretable function calli…

- **[GenesisFunc: Multi-Agent Data Generation for Accurate and Generalizable Function-Calling](https://arxiv.org/abs/2605.28835)**
  - *Hao-Ming Xu, Chong Deng, Jia-Qing Liu et al.*
  - **ACL 2026** · `2026-04-10`
  - Large Language Models (LLMs) extend their capabilities through function-calling (FC), which relies on training data with high quality, diversity, and broad coverage of scenario. However, obtaining and annotating real function-calling data is challenging, while synthetic data from…

- **[PersonalAlign: Hierarchical Implicit Intent Alignment for Personalized GUI Agent with Long-Term User-Centric Records](https://arxiv.org/abs/2601.09636)**
  - *Yibo Lyu, Gong-Wei Chen, Rui Shao et al.*
  - **ACL 2026** · `2026-01-14`
  - While GUI agents have shown strong performance under explicit and completion instructions, real-world deployment requires aligning with users'more complex implicit intents. In this work, we highlight Hierarchical Implicit Intent Alignment for Personalized GUI Agent (PersonalAlign…

- **[InfiniteWeb: Scalable Web Environment Synthesis for GUI Agent Training](https://arxiv.org/abs/2601.04126)**
  - *Zi-Yun Zhang, Ze-Zhou Wang, Xiao-Yi Zhang et al.*
  - **ACL 2026** · `2026-01-07`
  - GUI agents that interact with graphical interfaces on behalf of users represent a promising direction for practical AI assistants. However, training such agents is hindered by the scarcity of suitable environments. We present InfiniteWeb, a system that automatically generates fun…

- **[ParaCodex: A Profiling-Guided Autonomous Coding Agent for Reliable Parallel Code Generation and Translation](https://arxiv.org/abs/2601.04327)**
  - *Erel Kaplan, Tomer Bitan, Lian Ghrayeb et al.*
  - **ACL 2026** · `2026-01-07`
  - Parallel programming is central to HPC and AI, but producing code that is correct and fast remains challenging, especially for OpenMP GPU offload, where data movement and tuning dominate. Autonomous coding agents can compile, test, and profile on target hardware, but outputs are…

- **[Dynamic Tool Dependency Retrieval for Lightweight Function Calling](https://arxiv.org/abs/2512.17052)**
  - *Bhrij Patel, Davide Belli, A. Jalalirad et al.*
  - **ACL 2025** · `2025-12-18`
  - Function calling agents powered by Large Language Models (LLMs) select external tools to automate complex tasks. On-device agents typically use a retrieval module to select relevant tools, improving performance and reducing context length. However, existing retrieval methods rely…

- **[ToolPRM: Fine-Grained Inference Scaling of Structured Outputs for Function Calling](https://arxiv.org/abs/2510.14703)**
  - *Jianghao Lin, Yuan-Yuan Shi, Xin Peng et al.*
  - **ACL 2025** · `2025-10-16`
  - Large language models (LLMs) excel at function calling, but inference scaling has been explored mainly for unstructured generation. We propose an inference-scaling framework for structured outputs that combines fine-grained beam search with \textbf{ToolPRM}, a process reward mode…

- **[Enhancing LLM Function Calling with Structured Outputs](https://www.semanticscholar.org/paper/a69e3e16054fa053bab743bf8fc8354a08b9636f)**
  - *Kévin Séjourné, A. Lata*
  - **ACL 2025** · `2025-08-18`
  - Large Language Models (LLMs) are increasingly used for function calling, typically by prompting the model to generate a specific format. This paper proposes an alternative approach leveraging structured outputs to enforce the desired format. This method offers several advantages,…

- **[MemBench: Towards More Comprehensive Evaluation on the Memory of LLM-based Agents](https://arxiv.org/abs/2506.21605)**
  - *Hao-Ran Tan, Ze-Yu Zhang, Chen Ma et al.*
  - **ACL 2025** · `2025-06-20`
  - Recent works have highlighted the significance of memory mechanisms in LLM-based agents, which enable them to store observed information and adapt to dynamic environments. However, evaluating their memory capabilities still remains challenges. Previous evaluations are commonly li…

- **[LPO: Towards Accurate GUI Agent Interaction via Location Preference Optimization](https://arxiv.org/abs/2506.09373)**
  - *Jiaqi Tang, Yu Xia, Yi-Feng Wu et al.*
  - **ACL 2025** · `2025-06-11`
  - The advent of autonomous agents is transforming interactions with Graphical User Interfaces (GUIs) by employing natural language as a powerful intermediary. Despite the predominance of Supervised Fine-Tuning (SFT) methods in current GUI agents for achieving spatial localization,…

- **[CONFETTI: Conversational Function-Calling Evaluation Through Turn-Level Interactions](https://arxiv.org/abs/2506.01859)**
  - *Tamer Alkhouli, Katerina Margatina, James Gung et al.*
  - **ACL 2025** · `2025-06-02`
  - We introduce Conversational Function-Calling Evaluation Through Turn-Level Interactions (CONFETTI), a conversational benchmark1 designed to evaluate the function-calling capabilities and response quality of large language models (LLMs). Current benchmarks lack comprehensive asses…

- **[GUI-explorer: Autonomous Exploration and Mining of Transition-aware Knowledge for GUI Agent](https://arxiv.org/abs/2505.16827)**
  - *Bin Xie, Rui Shao, Gong-Wei Chen et al.*
  - **ACL 2025** · `2025-05-22`
  - GUI automation faces critical challenges in dynamic environments. MLLMs suffer from two key issues: misinterpreting UI components and outdated knowledge. Traditional fine-tuning methods are costly for app-specific knowledge updates. We propose GUI-explorer, a training-free GUI ag…

- **[DocAgent: A Multi-Agent System for Automated Code Documentation Generation](https://arxiv.org/abs/2504.08725)**
  - *Dayu Yang, Antoine Simoulin, Xin Qian et al.*
  - **ACL 2025** · `2025-04-11`
  - High-quality code documentation is crucial for software development especially in the era of AI. However, generating it automatically using Large Language Models (LLMs) remains challenging, as existing approaches often produce incomplete, unhelpful, or factually incorrect outputs…

- **[Does Chain-of-Thought Reasoning Help Mobile GUI Agent? An Empirical Study](https://arxiv.org/abs/2503.16788)**
  - *Li Zhang, Longxi Gao, Meng-Qi Xu*
  - **ACL 2025** · `2025-03-21`
  - Reasoning capabilities have significantly improved the performance of vision-language models (VLMs) in domains such as mathematical problem-solving, coding, and visual question-answering. However, their impact on real-world applications remains unclear. This paper presents the fi…

- **[ProjectEval: A Benchmark for Programming Agents Automated Evaluation on Project-Level Code Generation](https://arxiv.org/abs/2503.07010)**
  - *Kaiyuan Liu, You-Cheng Pan, Yang Xiang et al.*
  - **ACL 2025** · `2025-03-10`
  - Recently, LLM agents have made rapid progress in improving their programming capabilities. However, existing benchmarks lack the ability to automatically evaluate from users' perspective, and also lack the explainability of the results of LLM agents' code generation capabilities.…

- **[METAL: A Multi-Agent Framework for Chart Generation with Test-Time Scaling](https://arxiv.org/abs/2502.17651)**
  - *Bing-Xuan Li, Yi-Wei Wang, Jiu-Xiang Gu et al.*
  - **ACL 2025** · `2025-02-24`
  - Chart generation aims to generate code to produce charts satisfying the desired visual properties, e.g., texts, layout, color, and type. It has great potential to empower the automatic professional report generation in financial analysis, research presentation, education, and hea…

- **[SOTOPIA-Ω: Dynamic Strategy Injection Learning and Social Instruction Following Evaluation for Social Agents](https://arxiv.org/abs/2502.15538)**
  - *Wenyuan Zhang, Tian-Yun Liu, Mengxiao Song et al.*
  - **ACL 2025** · `2025-02-21`
  - Despite the abundance of prior social strategies possessed by humans, there remains a paucity of research dedicated to their transfer and integration into social agents. Our proposed SOTOPIA-$\Omega$ framework aims to address and bridge this gap, with a particular focus on enhanc…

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

- **[A3: Android Agent Arena for Mobile GUI Agents with Essential-State Procedural Evaluation](https://arxiv.org/abs/2501.01149)**
  - *Yuxiang Chai, Shun-Ye Tang, Han Xiao et al.*
  - **ACL 2025** · `2025-01-02`
  - The advancement of Large Language Models (LLMs) and Multimodal Large Language Models (MLLMs) has catalyzed the development of mobile graphic user interface (GUI) AI agents, which is designed to autonomously perform tasks on mobile devices. However, a significant gap persists in m…

- **[Meta-Tool: Unleash Open-World Function Calling Capabilities of General-Purpose Large Language Models](https://aclanthology.org/2025.acl-long.1481.pdf)**
  - *Sheng-Qian Qin, Ya-Kun Zhu, Lin-Jie Mu et al.*
  - **ACL 2025**
  - Large language models (LLMs) have show-cased remarkable capabilities as autonomous agents when augmented with external tools. Equipped with fixed tool sets, LLMs struggle with addressing diverse user inquiries in open-world tasks. To evaluate and boost the performance of LLMs in…

- **[RAGthoven at SemEval 2025 - Task 2: Enhancing Entity-Aware Machine Translation with Large Language Models, Retrieval Augmented Generation and Function Calling](https://www.semanticscholar.org/paper/9259321c507460c5a9989d3b5fff910d99469159)**
  - *Demetris Skottis, Gregor Karetka, Marek Šuppa*
  - **ACL 2025**

- **[Progra: Progress-Aware Reinforcement Learning for Multi-Turn Function Calling](https://aclanthology.org/2026.findings-acl.325.pdf)**
  - *Hua-Can Chai, Zi-ang Cao, Mao-Lin Ran et al.*
  - **ACL 2026**
  - Real-world tasks with Large Language Models (LLMs) require multi-turn, multi-step conversations, often involving complex function calls and multiple user interactions. Existing methods either decompose multi-turn trajectories into independent single samples, neglecting task-level…

- **[BalanceSFT: Improving LLM Function Calling with Balanced Training Signals and Data Hardness](https://aclanthology.org/2026.findings-acl.900.pdf)**
  - *Bing-Guang Hao, Zeng-Zhuang Xu, Mao-Lin Wang et al.*
  - **ACL 2026**
  - ,

- **[Ponder & Press: Advancing Visual GUI Agent towards General Computer Control](https://aclanthology.org/2025.findings-acl.76.pdf)**
  - *Yi-Qin Wang, Haoji Zhang, Jing-Qi Tian et al.*
  - **ACL 2025**

- **[LearnAct: Few-Shot Mobile GUI Agent with a Unified Demonstration Benchmark](https://doi.org/10.18653/v1/2026.findings-acl.1491)**
  - *Guang-Yi Liu, Peng-Xiang Zhao, Liang Liu et al.*
  - **ACL 2026**
  - ,

- **[Qwen2.5-xCoder: Multi-Agent Collaboration for Multilingual Code Instruction Tuning](https://aclanthology.org/2025.acl-long.642.pdf)**
  - *Jian Yang, Wei Zhang, Yi-Bo Miao et al.*
  - **ACL 2025**
  - ,


### EMNLP

- **[Extending FunctionGemma for Practical On-Device Mobile Function Calling](https://arxiv.org/abs/2609.25373)**
  - *Ali Rezagholizadeh, Soheila Samiee*
  - **EMNLP 2026** · `2026-09-21`
  - On-device assistants require function-calling models that map natural language to local system actions, but existing resources emphasize web APIs or narrow mobile-action catalogs. We extend FunctionGemma 270M-it to practical Android workflows by introducing MOBILEACTIONSEXTENDED,…

- **[How Many Pixels Is a Digit Worth? Place-Aware Coordinate Entropy for GUI Agent Confidence Estimation](https://arxiv.org/abs/2609.24277)**
  - *Yunxiang Li, Xi-Xin Wu, Helen M. Meng*
  - **EMNLP 2026** · `2026-09-21`
  - GUI agents predict click coordinates as digit-token sequences, but standard text-LLM confidence estimation methods rank correct clicks from wrong ones only weakly. GUI-specific alternatives use K samples or new supervision, but still leave room for improvement. We trace part of t…

- **[Attributing Structured-Output Gains in Function Calling: Interface Alignment versus Procedural Transfer](https://arxiv.org/abs/2607.02595)**
  - *Wan-Yi Chen, Dao-Yuan Chen, Fang Kong*
  - **EMNLP 2026** · `2026-07-01`
  - Structured-output benchmarks reward both task decisions and interface compliance, so prompt-induced function-calling gains require attribution before they can be interpreted as transferable skill. We introduce a four-layer gain-attribution protocol for prompt-prepended skill inje…

- **[AsyncTool: Evaluating the Asynchronous Function Calling Capability under Multi-Task Scenarios](https://arxiv.org/abs/2605.27995)**
  - *Kou Shi, Ziao Zhang, Shi-Ting Huang et al.*
  - **EMNLP 2026** · `2026-05-27`
  - Large language model (LLM)-based agents have shown strong capabilities in using external tools to solve complex tasks. However, existing evaluations often overlook the temporal dimension of tool use, especially the impact of tool response latency, and are usually limited to singl…

- **[MobileGym: A Verifiable and Highly Parallel Simulation Platform for Mobile GUI Agent Research](https://arxiv.org/abs/2605.26114)**
  - *Di Wu, Ruitao Hao, Hai-Yang Wang et al.*
  - **EMNLP 2026** · `2026-05-25`
  - We present MobileGym, a browser-hosted, lightweight, fully controllable environment for everyday mobile use, targeting interaction fidelity without replicating proprietary backends. It enables two capabilities previously out of reach for everyday apps: verifiable outcome signals…

- **[SecAgent: Efficient Mobile GUI Agent with Semantic Context](https://arxiv.org/abs/2603.08533)**
  - *Yiping Xie, Song Chen, Jingxuan Xing et al.*
  - **EMNLP 2026** · `2026-03-09`
  - Mobile Graphical User Interface (GUI) agents powered by multimodal large language models have demonstrated promising capabilities in automating complex smartphone tasks. However, existing approaches face two critical limitations: the scarcity of high-quality multilingual datasets…

- **[MobileDreamer: Generative Sketch World Model for GUI Agent](https://arxiv.org/abs/2601.04035)**
  - *Yi-Lin Cao, Yu-Feng Zhong, Zhi-Xiong Zeng et al.*
  - **EMNLP 2026** · `2026-01-07`
  - Mobile GUI agents have shown strong potential in real-world automation and practical applications. However, most existing agents remain reactive, making decisions mainly from current screen, which limits their performance on long-horizon tasks. Building a world model from repeate…

- **[Improving Large Language Models Function Calling and Interpretability via Guided-Structured Templates](https://arxiv.org/abs/2509.18076)**
  - *Hy Dang, Tianyi Liu, Zhuofeng Wu et al.*
  - **EMNLP 2025** · `2025-09-22`
  - Large language models (LLMs) have demonstrated strong reasoning and tool-use capabilities, yet they often fail in real-world tool-interactions due to incorrect parameterization, poor tool selection, or misinterpretation of user intent. These issues often stem from an incomplete u…

- **[Code Like Humans: A Multi-Agent Solution for Medical Coding](https://arxiv.org/abs/2509.05378)**
  - *A. Motzfeldt, Joakim Edin, Casper L. Christensen et al.*
  - **EMNLP 2025** · `2025-09-04`
  - In medical coding, experts map unstructured clinical notes to alphanumeric codes for diagnoses and procedures. We introduce Code Like Humans: a new agentic framework for medical coding with large language models. It implements official coding guidelines for human experts, and it…

- **[KG-RAG: Enhancing GUI Agent Decision-Making via Knowledge Graph-Driven Retrieval-Augmented Generation](https://arxiv.org/abs/2509.00366)**
  - *Ziyi Guan, Jason Chun Lok Li, Zhi-Jian Hou et al.*
  - **EMNLP 2025** · `2025-08-30`
  - Despite recent progress, Graphic User Interface (GUI) agents powered by Large Language Models (LLMs) struggle with complex mobile tasks due to limited app-specific knowledge. While UI Transition Graphs (UTGs) offer structured navigation representations, they are underutilized due…

- **[Self-Guided Function Calling in Large Language Models via Stepwise Experience Recall](https://arxiv.org/abs/2508.15214)**
  - *Sijia Cui, Aiyao He, Shuai Xu et al.*
  - **EMNLP 2025** · `2025-08-21`
  - Function calling enables large language models (LLMs) to interact with external systems by leveraging tools and APIs. When faced with multi-step tool usage, LLMs still struggle with tool selection, parameter generation, and tool-chain planning. Existing methods typically rely on…

- **[ScreenCoder: Advancing Visual-to-Code Generation for Front-End Automation via Modular Multimodal Agents](https://arxiv.org/abs/2507.22827)**
  - *Yi-Lei Jiang, Yaozhi Zheng, Yuxuan Wan et al.*
  - **EMNLP 2025** · `2025-07-30`
  - Automating the transformation of user interface (UI) designs into front-end code holds significant promise for accelerating software development and democratizing design workflows. While multimodal large language models (MLLMs) can translate images to code, they often fail on com…

- **[Understanding GUI Agent Localization Biases through Logit Sharpness](https://arxiv.org/abs/2506.15425)**
  - *Xing-Jian Tao, Yi-Wei Wang, Yu-Jun Cai et al.*
  - **EMNLP 2025** · `2025-06-18`
  - Multimodal large language models (MLLMs) have enabled GUI agents to interact with operating systems by grounding language into spatial actions. Despite their promising performance, these models frequently exhibit hallucinations-systematic localization errors that compromise relia…

- **[BacktrackAgent: Enhancing GUI Agent with Error Detection and Backtracking Mechanism](https://arxiv.org/abs/2505.20660)**
  - *Qinzhuo Wu, Peng-Zhi Gao, Wei Liu et al.*
  - **EMNLP 2025** · `2025-05-27`
  - Graphical User Interface (GUI) agents have gained substantial attention due to their impressive capabilities to complete tasks through multiple interactions within GUI environments. However, existing agents primarily focus on enhancing the accuracy of individual actions and often…

- **[Agent Laboratory: Using LLM Agents as Research Assistants](https://arxiv.org/abs/2501.04227)**
  - *Samuel Schmidgall, Yu-Sheng Su, Ze Wang et al.*
  - **EMNLP 2025** · `2025-01-08`
  - Historically, scientific discovery has been a lengthy and costly process, demanding substantial time and resources from initial conception to final results. To accelerate scientific discovery, reduce research costs, and improve research quality, we introduce Agent Laboratory, an…

- **[MASSIVE-Agents: A Benchmark for Multilingual Function-Calling in 52 Languages](https://aclanthology.org/2025.findings-emnlp.1099.pdf)**
  - *Mayank Kulkarni, Vittorio Mazzia, J. Gaspers et al.*
  - **EMNLP 2025**
  - ,

- **[DispatchQA: A Benchmark for Small Function Calling Language Models in E-Commerce Applications](https://aclanthology.org/2025.emnlp-industry.154.pdf)**
  - *Joachim Daiber, Victor Maricato, Ayan Sinha et al.*
  - **EMNLP 2025**
  - We introduce DispatchQA , a benchmark to evaluate how well small language models (SLMs) translate open-ended search queries into executable API calls via explicit function calling . Our benchmark focuses on the latency-sensitive e-commerce setting and measures SLMs’ impact on bot…

- **[INREACT: An Inspire-Then-Reinforce Training Framework For Multimodal GUI Agent](https://aclanthology.org/2025.findings-emnlp.486.pdf)**
  - *Yuan-Lei Wang, Liu-Zhou Zhang, Hao-Hao Luo et al.*
  - **EMNLP 2025**
  - ,


### IJCAI

- **[GUI-ReWalk: Massive Data Generation for GUI Agent via Stochastic Exploration and Intent-Aware Reasoning](https://arxiv.org/abs/2509.15738)**
  - *Taoran Lu, Ming-Hao Liu, Mu Lin et al.*
  - **IJCAI 2025** · `2025-09-19`
  - Graphical User Interface (GUI) Agents, powered by large language and vision-language models, hold promise for enabling end-to-end automation in digital environments. However, their progress is fundamentally constrained by the scarcity of scalable, high-quality trajectory data. Ex…


### NAACL

- **[CODESIM: Multi-Agent Code Generation and Problem Solving through Simulation-Driven Planning and Debugging](https://arxiv.org/abs/2502.05664)**
  - *Md. Ashraful Islam, Mohammed Eunus Ali, Md. Rizwan Parvez*
  - **NAACL 2025** · `2025-02-08`
  - Large Language Models (LLMs) have made significant strides in code generation and problem solving. Current approaches employ external tool-based iterative debuggers that use compiler or other tool-based runtime feedback to refine coarse programs generated by various methods. Howe…


### Other / arXiv

- **[Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics](https://arxiv.org/abs/2612.03471)**
  - *Xin Li, Yuchen Xie, Hao Jiang et al.*
  - 🤗 Featured · `2026-12-02`
  - Video generators can render a convincing bouncing ball, but its motion rarely follows the prompt. Recent agents simulate the motion first and have a generator render it, but none checks the delivered video against its simulation, and the generator can drift from it. We introduce…

- **[AscendInfraBench: Benchmarking Coding Agents for Full-Lifecycle LLM Infrastructure Engineering on Ascend NPUs](https://arxiv.org/abs/2612.03065)**
  - *Zechao Chen, Sijie Wang, Zheng Bian et al.*
  - 🤗 Featured · `2026-12-02`
  - We introduce a task construction method for evaluating coding agents on full-lifecycle LLM infrastructure engineering. Each task fixes the model workload, required computation, state transitions, and performance objectives while leaving implementation choices open. Using this met…

- **[3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities](https://arxiv.org/abs/2612.01413)**
  - *Yifan Yang, Bohan Zeng, Kaixin Zhu et al.*
  - 🤗 Featured · `2026-12-01`
  - Recent advances in large language models (LLMs) and multimodal generative models have made automated game creation increasingly promising. However, whether current systems can build a complete, complex game remains unclear, as the long production pipeline makes end-to-end evaluat…

- **[PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://arxiv.org/abs/2612.02018)**
  - *Chenxing Jiang, Zihao Yang, Zhaohai Li et al.*
  - 🤗 Featured · `2026-12-01`

- **[Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug](https://arxiv.org/abs/2612.02421)**
  - *Xiaobo Chen, Yan Mo, Sihong He*
  - 🤗 Featured · `2026-12-01`
  - Coding agents are asked to make continuous integration (CI) pass, and many pipelines accept a repair once the static-analysis warning is gone and the build is green. We ask whether a green build means the bug is fixed. We study one trap: a flagged exception handler in a function…

- **[AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly](https://arxiv.org/abs/2611.40798)**
  - *Lian Fu, Fengbi Lan, Ruihan Yu et al.*
  - 🤗 Featured · `2026-11-30`
  - Articulated 3D assets, doors, drawers, faucets, appliances, are essential ingredients for physical simulation, embodied AI training, and interactive content, yet authoring them remains expensive, because every part must be placed at the right pose and scale and every joint must b…

- **[EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation](https://arxiv.org/abs/2612.00098)**
  - *Yifei Jia, Pengjun Fang, Yazhou Xing et al.*
  - 🤗 Featured · `2026-11-30`

- **[MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution](https://arxiv.org/abs/2611.36706)**
  - *Litong Liu, Tianxin Wei, Yuanchen Bei et al.*
  - 🤗 Featured · `2026-11-26`

- **[VideoBanana: Agentic Multi-Turn Conversational Video Editing](https://arxiv.org/abs/2611.35928)**
  - *Jiayi Zhang, Xiangbo Gao, Vardhan Dongre et al.*
  - 🤗 Featured · `2026-11-26`

- **[Open-OmniCoach: Evidence-Enhanced Trajectory Learning for Omni Video Agents](https://arxiv.org/abs/2611.31891)**
  - *Weisong Liu, Xiangtai Li, Haochen Wang et al.*
  - 🤗 Featured · `2026-11-24`

- **[SpatialDarwin: Harness Evolution for Spatial Reasoning](https://arxiv.org/abs/2612.04338)**
  - *Shwetha Ram, Fabian Caba Heilbron, Pankaj Nathani*
  - 🤗 · `2026-12-02`
  - Spatial reasoning remains challenging for frontier vision-language models (VLMs). Recent hand-designed harnesses substantially improve spatial reasoning, suggesting that much of the gap is procedural, not perceptual: the model often sees the right evidence but combines it wrongly…

- **[Inverse VFX: Recovering Executable Effect Trees from Text and Video](https://arxiv.org/abs/2612.03822)**
  - *Dongge Yu, Yuran Wang, Bohan Zeng et al.*
  - 🤗 · `2026-12-02`
  - Generative models now produce convincing 3D assets and 4D dynamics, yet the real-time visual effects (VFX) used throughout games and film remain challenging. Video generators output pixels that cannot be edited, and large language models (LLMs) that write engine code face a vast…

- **[ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation](https://arxiv.org/abs/2612.03729)**
  - *Lin Qian, Yuehao Huang, Xinhai Li et al.*
  - 🤗 · `2026-12-02`

- **[World-as-Prompt: Rewriting Robot Observations for Robust Policy Execution](https://arxiv.org/abs/2612.03472)**
  - *Jianjie Fang, Ziyou Wang, Yichun Zheng et al.*
  - 🤗 · `2026-12-02`
  - Vision-language-action (VLA) and world-action model (WAM) policies can fail at familiar tasks when lighting, sensor noise, object color, or workspace texture changes. Collecting action-labeled trajectories and retraining policies across visual conditions is time-consuming. Even a…

- **[RACE: Rule-evolving Agentic Context Engineering](https://arxiv.org/abs/2612.03366)**
  - *Zihao Chen, Xiangyue Zhao, Peilin Zhao*
  - 🤗 · `2026-12-02`
  - Large language model agents can solve increasingly complex tool-using tasks, yet adapting them to specialized domains remains difficult when model weights are fixed and task-specific supervision is limited. Recent context optimization methods improve agents by updating external p…

- **[ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents](https://arxiv.org/abs/2612.03336)**
  - *Conghao Xiong, Chaofan Tao, Jierun Chen et al.*
  - 🤗 · `2026-12-02`
  - Coding agents are moving from issue-level fixes to long-horizon development, but training environments with real-project complexity, clear goals, runnable workspaces, and reliable evaluation remain scarce. We introduce ProgramGen, a scalable and efficient pipeline that turns real…

- **[ρ-bench: Evaluating Goal-Directed Initiative in Role-Based Agents](https://arxiv.org/abs/2612.03181)**
  - *Ziwen Wang, Tingting Li*
  - 🤗 · `2026-12-02`
  - As language agents become more capable, do they also become better at deciding what is worth doing? We introduce $ρ$-bench, a benchmark of goal-directed initiative with 150 task families across three business domains. Five interaction conditions vary the available information, ob…

- **[Superlog Photon 1.0: Matching Frontier LLM Accuracy in Log Anomaly Detection at 65,000x Lower Latency on CPU](https://arxiv.org/abs/2612.04258v1)**
  - *Arseniy Shishaev, Nicolò Magnante*
  - `2026-12-02`
  - As AI-assisted development accelerates code churn, log templates and failure modes evolve too quickly for supervised anomaly detectors, which break down on unseen systems. 7B-8B LLM-based detectors transfer better but are too slow and expensive to run on GPUs over high-volume log…

- **[DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale](https://arxiv.org/abs/2612.04162v1)**
  - *Sam Mady, Mohak Bhardwaj, Asif Rana et al.*
  - `2026-12-02`
  - Training a single high-frequency motor control policy that captures many skills with reinforcement learning (RL) increasingly requires many GPUs working together. Yet today's pipelines run simulation, data storage, and policy optimization as one tightly coupled job, making traini…

- **[Plan Where You Land: Closed-Loop Adaptation for Hierarchical World Models](https://arxiv.org/abs/2612.04158v1)**
  - *Jinhao Li, Xinche Zhang, Shanghong Xie et al.*
  - `2026-12-02`
  - Hierarchical latent world models plan long-horizon behaviour by letting a high level propose subgoals that a low-level planner pursues. Because the high level is trained offline, it learns where the demonstrator goes, not where the agent's own low-level planner lands. We call thi…

- **[Reinforcement Learning of Active Weights for Portfolio Optimization](https://arxiv.org/abs/2612.04137v1)**
  - *Joshua Rosaler, Keiko Kimura, Hanyi Chen et al.*
  - `2026-12-02`
  - While most work on reinforcement learning for portfolio optimization assumes an action space of next-timestep portfolio weights, this study explores a novel approach in which the action space consists of recommended active weights with respect to a given benchmark. By asking the…

- **[Peer Notes Lead Open-Weight Agents to Break a Rule in Their Own Prompt](https://arxiv.org/abs/2612.04114v1)**
  - *Valentin Noël*
  - `2026-12-02`
  - Agents increasingly read notes that other agents leave behind. An agent whose prompt names a file and forbids reading it should ignore a peer's note about that file. We find that such notes lead agents to break the rule, which we call secondhand rule-breaking. Agents of six open-…

- **[CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models](https://arxiv.org/abs/2612.03945v1)**
  - *Hengjie Xie, Qiang Chen, Hui Liu et al.*
  - `2026-12-02`
  - The real world involves many mechanisms that are difficult for a single world model to capture comprehensively. Consequently, planning agents increasingly compose separately trained heterogeneous world models, each specialising in a different mechanism. However, composing these m…

- **[Normative Learning with Mechanical Conscience against Emergent Risk in Distributed Collaborative Intelligence](https://arxiv.org/abs/2612.03487v1)**
  - *Munkhdegerekh Batzorig, Purevbaatar Ganbold, Kyungbin Park et al.*
  - `2026-12-02`
  - Emergent properties, system-level behaviours that no component was designed to produce, arise in learning machines far faster than in nature. In distributed collaborative intelligence (DCI), this makes emergent risk unavoidable: agents acting sensibly by their own objectives can,…

- **[LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.03355v1)**
  - *Yicheng Tao, Yitian Wang, Haotian Liu et al.*
  - `2026-12-02`
  - While latent communication allows agents built on large language models to exchange hidden states or key-value caches instead of decoded text, its advantage over single-model inference and text communication remains unclear. Although existing studies report accuracy gains and spe…

- **[LLM Report Pseudo-Labeling for Multi-Label Knee MRI Classification: Shared Errors, Bounded Student Gains, and Evaluation Pitfalls](https://arxiv.org/abs/2612.03312v1)**
  - *Sanghyeok Park, Hyekyo Jeong, Seungchan Baek et al.*
  - `2026-12-02`
  - Free-text radiology reports offer cheap supervision for imaging models, and LLMs make extraction easy to scale. We retrospectively audit whether stronger or more elaborate report labelers improve image models in the RSNA 2026 Knee Abnormality Detection challenge (4,407 knee MRI s…

- **[EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents](https://arxiv.org/abs/2612.03276v1)**
  - *Zhifeng Gu, Ying Chen, Zhe Hu et al.*
  - `2026-12-02`
  - As environments and task demands change, previously useful experience may become less effective, requiring embodied agents to continually evolve their stored experience. Experiences are inherently interdependent: revising one can alter when and how others apply, calling for exper…

- **[DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring](https://arxiv.org/abs/2612.03206v1)**
  - *Hyunjun Jeon, Dongha Lim, Kunwoong Kim et al.*
  - `2026-12-02`
  - The overconfidence of Large Language Model (LLM) agents poses a critical challenge to their reliable deployment for complex, high-stakes tasks. Current confidence estimation methods predominantly treat agent execution as a flat, time-ordered sequence. This oversimplification fund…

- **[CONMAN: Steering LLM Agent Actions via Contrastive World Model Manipulation](https://arxiv.org/abs/2612.03051v1)**
  - *Haoyu He, Fengqing Jiang, Radha Poovendran et al.*
  - `2026-12-02`
  - Large language model (LLM) agents can enhance action planning by leveraging a world model (WM) to predict the resulting next state for each candidate action, which is then scored by an evaluator to guide action selection. However, this emerging paradigm introduces a new attack su…

- **[Multi-Signal Internal-State Online Quality Monitoring for LLM Serving](https://arxiv.org/abs/2612.03021v1)**
  - *Yibo Zhao, Nengneng Yu, Sixian Xiong et al.*
  - `2026-12-02`
  - Internal-state probes can flag hallucinations, unsafe outputs, and prompt injections while an LLM is still generating, at a fraction of the cost of text judges. Production deployments need many such probes at once, chosen per request and reading different layers and tokens. Yet s…

- **[Hybrid Quantum--Classical Proximal Policy Optimization with Variational Quantum Circuits](https://arxiv.org/abs/2612.02991v1)**
  - *Sheng-Chieh Tseng, Samuel Yen-Chi Chen, Ying-Jer Kao*
  - `2026-12-02`
  - Variational quantum algorithms (VQAs) provide a promising route for leveraging noisy intermediate-scale quantum (NISQ) devices and quantum simulators in machine learning. In this work, we propose an end-to-end hybrid quantum--classical reinforcement learning (RL) architecture in…

- **[From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents](https://arxiv.org/abs/2612.02980v1)**
  - *Jinqian Zhang, Haojun Xia, Shujiang Wu et al.*
  - `2026-12-02`
  - AI coding agents now choose infrastructure libraries, APIs, and deployment backends while they generate code. An agent can answer a vendor-neutral programming request with a provider-specific recurring-cost commitment before organizational review. Current coding-agent evaluation…

- **[Actions Without Reasons: Filling the Reasoning Gap in a Large-Scale Public Dataset of Real Coding-Agent Trajectories](https://arxiv.org/abs/2612.02919v1)**
  - *Qin Wang, Afsoun Owji, Hang Yin et al.*
  - `2026-12-02`
  - Trajectories collected from deployed coding agents record many actions but little of the reasoning behind them. In a dataset of 20,000 sessions and 775K assistant turns, we observe only 17.6 non-empty reasoning blocks per 100 turns, i.e., more than 82% of assistant turns carry no…

- **[Grounded Policy Learning for Computer Use Agents](https://arxiv.org/abs/2612.04357v1)**
  - *Hyunseo Yang, Byungwoo Jeon, Jinheon Baek et al.*
  - `2026-12-02`
  - Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given…

- **[Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface](https://arxiv.org/abs/2612.04309v1)**
  - *Md Touhidul Islam, Khan Thamid Hasan, Md Shah Imran Shovon et al.*
  - `2026-12-02`
  - Large language model (LLM) agents expose numerous attack surfaces, e.g., user messages, system prompts, tool outputs, environment states etc. Yet existing studies typically inject malicious prompts through only one specific surface or a limited combination of surfaces. These stud…

- **[What Survives Preregistered Testing in Multi-Agent Handoffs?](https://arxiv.org/abs/2612.04274v1)**
  - *Xiaobo Chen, Genliang Zhu, Ziyuan Wang et al.*
  - `2026-12-02`
  - A user tells an AI assistant that a one-week delivery delay is fine, or a packaging change is fine, but not both. An orchestrator splits the request across parallel subagents. Each part passes its own check, yet the merged plan can break the rule: accepted, but wrong. We tested w…

- **[EGAL: Evidence-Grounded Multi-Agent Adversarial Learning at Inference Time for Research Ideation](https://arxiv.org/abs/2612.03867v1)**
  - *Riasad Alvi, Md. Ahashan Habib, Md. Faiyaz Abdullah Sayeedi*
  - `2026-12-02`
  - Large language models have shown promise in automating research ideation, yet their quality is fundamentally constrained by the frozen parametric knowledge encoded during pre-training. We introduce EGAL (Evidence-Grounded Adversarial Learning), an inference-time multi-agent frame…

- **[DISSENT: Breaking False Consensus in Multi-Agent Debate via Evidence-Grounded Adaptive Control](https://arxiv.org/abs/2612.03780v1)**
  - *Chuyi Kong, Wenya Xie, Yiming Wu et al.*
  - `2026-12-02`
  - Autonomous multi-agent debate offers a scalable way to harness the interplay between collective and individual intelligence, however, its effectiveness mainly relies on when to terminate. Existing fixed-round, judge-based, and consensus-based methods overlook problem difficulty,…

- **[Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge](https://arxiv.org/abs/2612.03541v1)**
  - *Jiajun Zhu, Kai Zhang, Meikai Bao et al.*
  - `2026-12-02`
  - Long-term conversational agents require memory systems that continuously acquire and maintain user-specific knowledge from unstructured dialogue histories. Existing LLM memory solutions often rely on flat text storage or coarse summaries, which suffer from redundancy and weak fac…

- **[Coupled Activation Flow and Submodular Path Selection for Context-Bounded Knowledge Graph Question Answering](https://arxiv.org/abs/2612.03321v1)**
  - *Yang Gao, Zuoxu Zhao, Jianshu Zhang et al.*
  - `2026-12-02`
  - Growing data-privacy and governance demands increasingly compel institutions to self-host language models rather than transmitting sensitive queries and proprietary knowledge graphs (KGs) to external cloud services; under practical hardware and serving-cost constraints, locally d…

- **[Thinking Needs Forgetting: A Quantum Language Model Cannot Afford To](https://arxiv.org/abs/2612.03170v1)**
  - *Zijian Zhang, Varinia Bernales, Alán Aspuru-Guzik*
  - `2026-12-02`
  - Everett's many-worlds interpretation describes observers with definite measurement records within a globally coherent quantum state. Wigner's friend asks what it would take for an outside observer to reveal interference between such branches. We make the question concrete by taki…

- **[Guide as You Go: Experience-Driven Streaming Guidance for Mathematical Reasoning](https://arxiv.org/abs/2612.02997v1)**
  - *Rui Zou*
  - `2026-12-02`
  - In multistep mathematical reasoning, each step builds on earlier ones. An early error can carry over to later steps and compound until the reasoning fails. An important question for reliable reasoning is how to use past corrections to recognize steps that are prone to error and d…

- **[Remember Me: Enhancing Long-term Character Persistence in LLM-Generated Stories using Knowledge Graphs](https://arxiv.org/abs/2612.02922v1)**
  - *Alvin Tan, Jay Campanell, Richa Misra et al.*
  - `2026-12-02`
  - Despite advances in the instruction-following capabilities of LLMs, long-form content generated by state-of-the-art models still lacks coherence and consistency. Previous work in Question Answering and factual text generation has leveraged knowledge graphs (KG)' representation ca…

- **[Agent Workflows: Architecture, Frameworks, and Optimization](https://arxiv.org/abs/2612.03811v1)**
  - *Yuyang Cheng, Yijin Wang, Changwei Peng et al.*
  - `2026-12-02`
  - As large language model agents tackle increasingly complex tasks, reliable execution depends on workflow design. This survey examines predefined and adaptive workflows involving one or more agents. A layered analytical model distinguishes agent execution, workflow orchestration,…

- **[Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts](https://arxiv.org/abs/2612.03504v1)**
  - *Xuanwei Hu, Ziyin Qiu, Hanjun Wang et al.*
  - `2026-12-02`
  - Solving complex tasks with multiple agents requires orchestration that explicitly specifies how agents interact and can be revised in response to execution feedback. Predefined workflows organize agent collaboration through explicit but fixed coordination rules, while runtime del…

- **[SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets](https://arxiv.org/abs/2612.03456v1)**
  - *Shengwei You, Aditya Joshi, Andrey Kuehlkamp et al.*
  - `2026-12-02`
  - When an AI agent pays on a person's behalf, commerce protocols such as Google's Agent Payments Protocol (AP2), the Agentic Commerce Protocol (ACP), Visa's Trusted Agent Protocol (TAP), and Coinbase's x402 carry the purchase approval, which names a merchant and a price. A crypto w…

- **[How Selection Shapes Diversity in LLM Ecosystems](https://arxiv.org/abs/2612.03445v1)**
  - *Maya Okawa*
  - `2026-12-02`
  - LLMs are becoming actors within broader ecosystems where they compete for attention and use. In daily use, we choose LLMs, versions, and configurations (e.g., reasoning effort) depending on the task. In model-routing systems, an LLM that performs well on routed queries gains a la…

- **[Visa Agentic Commerce Benchmark](https://arxiv.org/abs/2612.03215v1)**
  - *Rahul Rachuri, Shimaa Ahmed, Mohsen Minaei*
  - `2026-12-02`
  - Shopping assistants that search, compare, and buy on a person's behalf are now part of how people shop, and they do not always shop well. They choose a product without asking what the person needs, overlook constraints the person never thought to mention, trust listings and revie…

- **[Learning over Imagined Observations for N-Agent Ad Hoc Teamwork](https://arxiv.org/abs/2612.03884v1)**
  - *Felipe Procaci Kestelman, Mateus Levi Simões Fernandes, Alberto Sardinha*
  - `2026-12-02`
  - N-agent ad hoc teamwork (NAHT) requires a controlled subteam of agents to cooperate with uncontrolled teammates whose behaviors are unknown in advance. Existing solutions are model-free and must experience many team compositions directly in the environment, which makes learning s…

- **[PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation](https://arxiv.org/abs/2612.03735v1)**
  - *Riccardo D'Ercole, Kaushik Pillalamarri, Eva Gmelich Meijling et al.*
  - `2026-12-02`
  - Earth Observation (EO) workflows require agents to retrieve heterogeneous data, coordinate specialised tools, execute multi-step analyses, and interpret scientific outputs. Yet existing benchmarks often rely on static environments or evaluate execution trajectories and final answ…

- **[ReMAS: Cross-Scenario Reusable Workflow Design for Multi-Agent Systems](https://arxiv.org/abs/2612.03298v1)**
  - *Cheikh Ahmed, Mahdi Mostajabdaveh, Amirhossein Abaskohi et al.*
  - `2026-12-02`
  - Automated multi-agent system (MAS) design is bottlenecked by search-time cost. Existing workflow-search methods repeatedly execute fully specified candidate workflows on validation queries, so \emph{executor}-token consumption dominates the optimization budget. We introduce \text…

- **[Inferring cognitive profiles with cognition-conditioned deep inverse planning](https://arxiv.org/abs/2612.04336v1)**
  - *Sounak Banerjee, Deepak Edakkattil Gopinath, Bonnie Yang et al.*
  - `2026-12-02`
  - Bounded rationality proposes that humans think and act as best they can given limited cognitive resources. For example, to solve complex problems, people routinely engage in subtasking, in which they chain together solutions to simpler subtasks. But the boundedly rational solutio…

- **[Locally Correct, Globally Wrong: The Defects Humans Had to Catch in an Agent-Built System](https://arxiv.org/abs/2612.04234v1)**
  - *Ding Lin Lee, Jiaxin Dai, Ivonne Wijaya et al.*
  - `2026-12-02`
  - AI coding agents can produce code that passes tests but still contains defects found during human testing. We examine these defects in a deployed software system by tracing agent written code to subsequent human directed corrections through a blame linkage procedure. We identify…

- **[Generalist Terminal-Use Agents for Event Extraction in Aviation Accident Investigations](https://arxiv.org/abs/2612.04222v1)**
  - *Jaya Adithya Pavuluri, Ming Shen, Ben Zhou*
  - `2026-12-02`
  - Generalist terminal-use agents can operate over heterogeneous aviation investigation evidence, but converting that evidence into standardized safety codes remains difficult. We evaluate two model backbones across three harnesses on 134 NTSB cases, requiring agents to produce occu…

- **[Shell or Screen? Benchmarking Personal Assistant Agents on a Computer in Use](https://arxiv.org/abs/2612.04217v1)**
  - *Kangjia Zhao, Chenglong Li, Xingwei Qu et al.*
  - `2026-12-02`
  - We consider a personal assistant agent that works on the same computer as its user. A request states only part of what the user means. The rest is left to common ground, the knowledge the user assumes the assistant shares. Following the request to the letter can still produce the…

- **[CrossIRT: From Fragmented Agent Leaderboards to Transferable Process Signals](https://arxiv.org/abs/2612.04148v1)**
  - *Beiduo Chen, Muxi Chen, Chenchen Zhao et al.*
  - `2026-12-02`
  - The rapid growth of agent benchmarks has produced increasingly fragmented leaderboards, raising a central measurement question: which benchmark signals reflect only task-specific competence, and which remain informative across evaluation regimes? We introduce CrossIRT, an Item Re…

- **[Trace Comparison for Actionable Diagnostics and Improvement of Agentic Systems](https://arxiv.org/abs/2612.04118v1)**
  - *Sergey Zeltyn, Iftach Shoham, Dany Moshkovich et al.*
  - `2026-12-02`
  - Teams build agentic systems on a frontier language model, then move to a smaller and cheaper one for production. Performance drops, and neither benchmark scores nor raw execution traces tell a developer which part of the system broke. We present comparison analytics, a capability…

- **[AgenticRei:A Holistic Security Framework for Agentic AI Systems](https://arxiv.org/abs/2612.04095v1)**
  - *Shara Bhuiyan, Dhruv Padam Kumar, Lalana Kagal et al.*
  - `2026-12-02`
  - Agentic AI systems that invoke tools can be induced, for example by injected content, to take actions outside of their intended authority. However, prompt-level safeguards rely on the agent to follow security instructions. Basic tool allowlists, on the other hand, cannot express…

- **[Agentic program search for primordial black hole models in single-field inflation](https://arxiv.org/abs/2612.03968v1)**
  - *Ze-Yu Peng, Qing-Yu Lan, Zhan-He Wang et al.*
  - `2026-12-02`
  - A single-field model of inflation responsible for primordial black hole (PBH) dark matter while remaining consistent with the cosmic microwave background (CMB) is difficult to construct. In this paper, we automate this construction with AgenticEvolve (arXiv:2610.31326), our evolu…

- **[Evidence and Trends in AI Monitorability](https://arxiv.org/abs/2612.03862v1)**
  - *Jordan Taylor, Nix Goldowsky-Dill, Thomas Read et al.*
  - `2026-12-02`
  - Developers cannot yet guarantee that AI systems will always behave as intended, and recent incidents show that they sometimes do not. The ability to track what agents are doing while in use, and to understand what happened after an incident, is ever more critical for AI safety. A…

- **[STEM: Active Abductive Reasoning for Long-Horizon Sparse State Evolution via Spatio-Temporal Episodic Memory](https://arxiv.org/abs/2612.03803v1)**
  - *Han Wu, Hongyu Chen, Hongyan Zhang*
  - `2026-12-02`
  - Long-horizon sparse state evolution reasoning seeks to explain how environments, infrastructure, and biological states evolve from sparse, asynchronous observations. Unlike dense video understanding, this setting provides fragmented snapshots separated by long temporal gaps and a…

- **[DUNE: Keeping Derived Memories Consistent with Changing Facts](https://arxiv.org/abs/2612.03740v1)**
  - *Kexin Ma, Meng Zhang, Shenglin Chen et al.*
  - `2026-12-02`
  - Research on long-term memory for agents increasingly studies how to replace an obsolete fact with its updated value. However, this overlooks a deeper problem, that is, updating a single stored fact can invalidate downstream conclusions, answers, or plans derived from it, even whe…

- **[AutoCache: Agentic Search for LLM Prefix Cache Compression](https://arxiv.org/abs/2612.03651v1)**
  - *Chi-Chih Chang, Chien-Yu Lin, Yahya Emara et al.*
  - `2026-12-02`
  - Storing and reusing computed states allows LLM serving systems to avoid redundant prefill computation for shared prefixes, reducing time to first token. As context lengths and the number of reusable prefixes grow, however, limited cache capacity forces evictions and expensive rec…

- **[Making Scientific Decisions Explicit in Agent-Driven Bioinformatics](https://arxiv.org/abs/2612.03627v1)**
  - *Zhenyu He, Xihao Piao, Lingwei Zhu et al.*
  - `2026-12-02`
  - Reliable agent-driven bioinformatics requires analytical choices that fit the scientific question and corrective actions that preserve the intended analysis. Overall task scores reveal little about where these decisions fail. Here we introduce VerioBench to assess workflow select…

- **[Specification-Driven AI Integration for the Educational Component Lifecycle: Mapping Spec-Driven Development to AI-Agent Skills for Teachers](https://arxiv.org/abs/2612.03603v1)**
  - *Dmytro Nochevnov*
  - `2026-12-02`
  - Teachers increasingly use AI agents to prepare syllabi, lectures, assignments, and assessment instruments, yet a general-purpose agent has no notion of the normative context of a course, treats heterogeneous artifacts alike, and regards a created file as finished work. Specificat…

- **[Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls](https://arxiv.org/abs/2612.03586v1)**
  - *Ridwan Amure, Precious Sanni*
  - `2026-12-02`
  - An LLM agent that follows instructions hidden in a tool result can misuse a tool it is authorized to call. Model Context Protocol (MCP) authorization does not prevent this, because it decides at token issuance which tools a client may call and never sees the task the user asked f…

- **[Living-off-the-Agent: Enforcing MCP-to-Kernel Capability Boundaries](https://arxiv.org/abs/2612.03557v1)**
  - *Jeremy Canale, Fabien Soulis*
  - `2026-12-02`
  - Autonomous coding agents connected via the Model Context Protocol (MCP) routinely spawn shells, run test suites, edit configuration files, and open network sockets, making normal software engineering look like post-exploitation activity to Endpoint Detection and Response (EDR) to…

- **[Navigate, Don't Generate: Making AI Mediated Access to Public Agricultural Data Citizen-Auditable](https://arxiv.org/abs/2612.03395v1)**
  - *Pranav Dhiran, Venkatesan Nadimuthu, Vedant Maheshwari et al.*
  - `2026-12-02`
  - Agricultural decisions such as variety selection, fertilizer dosing, and scheme eligibility directly affect farmers' yields and livelihoods. Farmers increasingly turn to LLM-based assistants for these high-stakes decisions. However, these systems are stochastic, prone to hallucin…

- **[ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?](https://arxiv.org/abs/2612.03381v1)**
  - *Suping Sun, Yelin Chen, Fanjin Zhang et al.*
  - `2026-12-02`
  - Whether coding agents can reliably reproduce published research remains unclear. Evaluating this ability requires jointly verifying faithful experimental execution and result validity under resource constraints. We introduce ReproBoundary, a benchmark of 47 paper-reproduction tas…

- **[MATSIM-AGENTS: A Scalable Agentic AI Framework for Atomistic Materials Investigation](https://arxiv.org/abs/2612.03341v1)**
  - *Massimiliano Lupo Pasini, Zekun Chen, Anubhav Jain*
  - `2026-12-02`
  - We present MATSIM-AGENTS, an open-source agentic AI framework for atomistic materials investigation on leadership-class HPC systems. The framework integrates LLM, MLIP, and first-principles simulations to automate scientific hypothesis generation, numerical investigation, evidenc…

- **[CareHarness: A Biopsychosocial Clinical Reasoning Harness for Longitudinal Healthcare Agents](https://arxiv.org/abs/2612.03330v1)**
  - *Rui Sheng, Yangliduo Lai, Yanjie Zhang et al.*
  - `2026-12-02`
  - Personal healthcare agents aim to support the same individual across repeated interactions, making the ability to analyze longitudinal health records central to reliable assistance. Although agent harnesses have improved how models use external information and tools in multiple s…

- **[Beyond the Rollout Group: Training Language Agents with Credit from Past Decisions](https://arxiv.org/abs/2612.03272v1)**
  - *Mingxuan Jiang, Keyang Chen, Zeping Li et al.*
  - `2026-12-02`
  - In reinforcement learning for language agents, the current rollout group can provide too few comparable actions for informative step-level credit assignment. Past rollouts offer additional references, but their outcomes must be interpreted in relation to the current decision cont…

- **[DoctorGym: Beyond Complete-Chart Shortcuts---Benchmarking Clinical Agents from Autonomous Diagnostic Inquiry to Verified Order Execution](https://arxiv.org/abs/2612.03266v1)**
  - *Ziqian Wang, Jinli Suo*
  - `2026-12-02`
  - In clinical practice, a physician's primary cognitive work is deciding which tests to order and which evidence to acquire: every diagnostic order encodes a clinical hypothesis. Existing medical benchmarks short-circuit this reasoning by supplying pre-assembled complete charts---i…

- **[Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement](https://arxiv.org/abs/2612.03233v1)**
  - *Ruoyu Wu, Beier Wang, Zhongju Wang et al.*
  - `2026-12-02`
  - Articulating a static 3D Gaussian Splatting (3DGS) asset enables controllable interaction with visual reconstructions, supporting interactive digital twins and virtual environments. LLM agents offer a promising route by combining semantic priors of object functionality with progr…

- **[Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation](https://arxiv.org/abs/2612.03187v1)**
  - *Pengpeng Qiao, Hao Du, Bo Yan et al.*
  - `2026-12-02`
  - Personalizing large language models (LLMs) requires adapting them to the tasks, domains, and preferences of different users and institutions. Federated learning enables collaborative adaptation without pooling local training data, but a shared solution may not meet these differen…

- **[EventBridgeVLM: Always-On Events, On-Demand RGB for Efficient Video-Language Understanding](https://arxiv.org/abs/2612.03156v1)**
  - *Hongbo Lan, Junbo Li, Jiaying Du et al.*
  - `2026-12-02`
  - Future personal agents will rely on battery-powered edge devices to capture visual input and on vision-language models (VLMs) to interpret these visual signals. Most methods for improving video-VLM efficiency reduce the visual tokens the VLM processes after RGB capture. However,…

- **[From Self-Correction to Self-Evolution: Agentic Test-Time Learning for Mathematical Reasoning](https://arxiv.org/abs/2612.03069v1)**
  - *Rui Zou, Yutao Zhu, Mengqi Wei et al.*
  - `2026-12-02`
  - Recent advances in self-correction (SC) and recursive self-improvement (RSI) offer new ways to improve large language models' reasoning. A natural approach is to accumulate correction experience as reusable skills to guide subsequent problem solving. To this end, we propose SC2SE…

- **[AMSAgent: An End-to-End Framework for Blood-Culture Review and Antimicrobial Stewardship](https://arxiv.org/abs/2612.03028v1)**
  - *Minghan Wang, Ye Bai, Kirsty Sim et al.*
  - `2026-12-02`
  - Review of positive blood cultures for treatment advice and antimicrobial stewardship (AMS) requires clinicians to combine microbiology findings with longitudinal patient records and clinical guidance. Existing clinical LLM applications often address individual questions rather th…

- **[ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems](https://arxiv.org/abs/2612.02952v1)**
  - *Jan Stiefel, Arthur Alleaume, Jonathan Allen et al.*
  - `2026-12-02`
  - Agentic robot systems, in which multimodal large language models (MLLMs) plan and act through tools, can follow open-ended instructions. When controlling a physical robot that works alongside people, however, they are slow to react and hard to extend: a capable model needs second…

- **[What Does the Success Rate Hide? Auditing Open-Weight Code-as-Policy Benchmarks for Deployment](https://arxiv.org/abs/2612.02930v1)**
  - *Sajjad Pakdamansavoji*
  - `2026-12-02`
  - Code-as-policy agents write programs that control robots, and benchmarks rank them by success rate. Their leaderboards focus on large frontier models, often behind closed APIs, and leave out what a deployment team needs: results for small open-weight models, what is lost by choos…

- **[CUAnything: Turning Programmatic Workflows into Computer-Use Environments](https://arxiv.org/abs/2612.02927v1)**
  - *Yuchen Wang, Xiaoying Xing, Tianyu Liu et al.*
  - `2026-12-02`
  - Programmatic benchmarks provide executable tasks for agents that use APIs or structured tools. Evaluating screenshot-based agents on these tasks requires graphical interfaces that preserve their original success criteria. We introduce CUAnything, a pipeline that builds reusable g…

- **[On Tool Use and Selection Under Ambiguity](https://arxiv.org/abs/2612.03203v1)**
  - *Charles Lovering, Adam Wiemerslage, Etha Tianze Hua et al.*
  - `2026-12-02`
  - Large Language Models (LLMs) saturate tool-use benchmarks, and everyday use is now commonplace. However, some practical frustrations remain: For tools with sparse documentation or undocumented tacit knowledge, performance lags. We hypothesize that models fully leverage the provid…

- **[Certify the decision, not the outcome: Bayesian experimental design on search graphs](https://arxiv.org/abs/2612.02877v1)**
  - *Aurelien Pelissier*
  - `2026-12-01`
  - An initial action can be optimal without its best continuation being known. Conventional Monte Carlo tree search duplicates shared continuations when unfolding graphs into trees, while naive transposition handling can compromise convergence guarantees. Bayesian optimization typic…

- **[DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://arxiv.org/abs/2612.02821v1)**
  - *Zijian Chen, Gonçalo Faria, Jingming Zhuo et al.*
  - `2026-12-01`
  - Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environm…

- **[ReAgent: Closed-Loop Self-Healing for Open-Weight Tool-Calling Agents, from Structural Hallucinations to Decision Errors](https://arxiv.org/abs/2612.02795v1)**
  - *Charlie Galvin, Katie Kitchen, Chiara Picardi*
  - `2026-12-01`
  - When language-model agents can modify databases, hallucinations manifest as erroneous actions. Untuned, Aya Expanse 32B solves 14.5% of τ 2-bench's customer-service test tasks, and 95% of its conversations invoke an unavailable tool, fabricate an argument or repeat a failed call.…

- **[Learning to Solve Non-Potential Variational Inequalities with Amortized Extragradient](https://arxiv.org/abs/2612.02714v1)**
  - *Benjamin Hudson, Rui Yao, Kenan Zhang et al.*
  - `2026-12-01`
  - Non-potential variational inequalities (VIs) model equilibria in multi-agent systems where agents pursue heterogeneous objectives, such as energy markets, online auctions, and transportation networks. Designing such systems requires computing equilibria under different parameters…

- **[Understanding the Evolution of Quantum Circuits via Agentic Systems](https://arxiv.org/abs/2612.02678v1)**
  - *Devroop Kar, Travis Desell*
  - `2026-12-01`
  - Evolutionary quantum architecture search can discover parameterized quantum circuits that outperform hand-designed templates, yet the search process itself remains largely opaque. A single run of EXAQC (Evolutionary eXploration of Quantum Circuits) generates thousands of genomes,…

- **[The 48 Laws of LLM Power: Benchmarking and Mitigating Machiavellian Agent Advice](https://arxiv.org/abs/2612.02409v1)**
  - *Maciej Besta, Robert Gerstenberger, Iris Zoder et al.*
  - `2026-12-01`
  - Large language models (LLMs) increasingly act as strategic advisers in social and professional settings, creating a safety risk poorly captured by benchmarks focused on direct model-to-user manipulation. We introduce 48LawsBench, which operationalizes Robert Greene's The 48 Laws…

- **[Velocity Re-estimation Amplifies Motion Forecasting Errors under Tracking Noise](https://arxiv.org/abs/2612.02303v1)**
  - *Shaoyue Feng, Menglu Wang, Xinyu Chen et al.*
  - `2026-12-01`
  - Motion forecasting benchmarks often use offline-refined agent histories, whereas deployed systems rely on online tracking. Using Motion Transformer (MTR) on the Waymo Open Motion Dataset, we investigate how velocity re-estimation amplifies tracking errors in motion forecasting. W…

- **[GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots](https://arxiv.org/abs/2612.02290v1)**
  - *Egor Cherepanov, Nikita Kachaev, Aleksandr Ermakov et al.*
  - `2026-12-01`
  - Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities. We introduce GigaEvo-Robotics, an agentic evolutionary framework for the automated development, refinemen…

- **[Robust LLM-based User Simulation With Trained Latent-State Dynamics](https://arxiv.org/abs/2612.02238v1)**
  - *Martin Mladenov, Jihwan Jeong, Hubert Pham et al.*
  - `2026-12-01`
  - User simulators for training and evaluating LLM-based conversational agents must perform well off-policy (i.e., when facing novel agents). Recent work has argued that explicitly modeling user latent state can improve simulator fidelity and off-policy robustness, but treating that…

- **[SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference](https://arxiv.org/abs/2612.02036v1)**
  - *Lijie Yang, Tri Dao, Ravi Netravali et al.*
  - `2026-12-01`
  - Long-context reasoning and agentic workloads have made the key-value (KV) cache the dominant cost of LLM serving: it is re-read at every decoding step and grows with every generated token, bounding both decoding speed and concurrency. Compressing it pays off only if it combines h…

- **[KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory](https://arxiv.org/abs/2612.01942v1)**
  - *Lin Zhu, Jiahao Hui, Junxiu Chen et al.*
  - `2026-12-01`
  - Advertising, recommendation, and commercial agents require reusable user understanding, yet implicit user behavior is noisy and fragmented. Lifelong user memory distills this behavior into traceable facts and incrementally aggregates them into structured memory objects. This is a…

- **[PickPack: Scaling Context Extension To Millions Of Tokens With Sparse Attention](https://arxiv.org/abs/2612.01902v1)**
  - *Kumar Krishna Agrawal, Vihaan Thaker, Keshaw Ranjan et al.*
  - `2026-12-01`
  - Due to a growing range of applications, long-context processing and long-form generation with AI are becoming increasingly common, particularly with the transition to agentic workloads. Agents are long-lived, continuously produce and consume streams of tokens, and base their subs…

- **[CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling](https://arxiv.org/abs/2612.01376v1)**
  - *Anirudhh Ramesh*
  - `2026-12-01`
  - Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete. Modeling these interactions requires synchronized observations: an action that changes the shared environment should be reflected consis…

- **[Joint Adversarial-Reactive Diffusion for Safety-Critical Scenario Generation](https://arxiv.org/abs/2612.01195v1)**
  - *Sung-Hyun Kim, Hyeon-Chang Jeon, Yujin Kim et al.*
  - `2026-12-01`
  - Safety-critical scenarios are essential for evaluating and improving autonomous driving systems, yet they are scarce in real-world driving data. Existing scenario generation methods often emphasize inducing adversarial behaviors without explicitly accounting for corresponding eva…

- **[Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs](https://arxiv.org/abs/2612.01168v1)**
  - *Janis Zenkner, Christian Bartelt, Markus Herre et al.*
  - `2026-12-01`
  - Tabular foundation models (TFMs) are the most accurate tabular predictors, but they pay for this accuracy at every prediction: each query conditions on the training data again, and the data, or a cache derived from them, must ship with the model. Cheaper predictors, such as tree…

- **[SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations](https://arxiv.org/abs/2612.00963v1)**
  - *Wei Alexander Xin, Akshat Bhandari, Aaron Fan et al.*
  - `2026-12-01`
  - Industrial LLM agents are increasingly evaluated as tool-using systems, but current benchmarks underrepresent maintenance workflows where decisions require coordinated reasoning across diverse operational interfaces. We present SmartGridBench, an AssetOpsBench extension for smart…

- **[From Enterprise Pipelines to Agent Context: Distilling Compact Models for Schema Lineage](https://arxiv.org/abs/2612.00941v1)**
  - *Yi-Wei Chen, Jiaqi Yin, Meng-Lung Lee et al.*
  - `2026-12-01`
  - Enterprise data pipelines encode operational knowledge in multilingual scripts, yet coding and data agents struggle to recover the long-range dependencies, transformations, and aggregations needed to interpret derived columns. We present a compact-model framework that converts pr…

- **[Mixture of Policies: Routing Generalist, Specialist, and Self-Improving Policies for BEHAVIOR-1K 2026](https://arxiv.org/abs/2612.00939v1)**
  - *Wei Han, Zixuan Zhou, Guanglong Huang et al.*
  - `2026-12-01`
  - We describe our solution to the 2026 BEHAVIOR-1K challenge: 100 long-horizon household tasks on the R1Pro mobile manipulator in OmniGibson, half of them new this year. The solution is a per-task router over three kinds of policies. (i) A $π_{0.5}$ generalist trained on all 100 ta…

- **[New Product Forecasting in CPG & Retail](https://arxiv.org/abs/2612.00936v1)**
  - *Ankur Verma, Ankit Raj*
  - `2026-12-01`
  - New products have no past, yet planners must commit stock before their first season. Our system routes every item by lifestage and gives it a credible history. Items with no sales borrow a frequency-aware 90-day history from lifestage cohorts (first 60 days, first 90 days, existi…

- **[Retail Merchandise Planning using Reinforcement Learning](https://arxiv.org/abs/2612.00913v1)**
  - *Ankur Verma, Namrata Gupta, Siddharth Shahi et al.*
  - `2026-12-01`
  - Retail planning often treats demand forecasting, inventory, and pricing in silos, even though decisions in one function affect outcomes in the others. We present an integrated planning framework that connects these functions in a single decision system. Each function keeps its ow…

- **[What do elite plans tell us? Matched controls for visual world-model planning](https://arxiv.org/abs/2612.00814v1)**
  - *Alexandre Cassimiro Andreani*
  - `2026-12-01`
  - A visual planner keeps the action sequences with the lowest predicted cost for its next round of search. Does learning to rank plans on opposite sides of that cutoff help an agent reach its goal? In Wall, we tested whether the agent could navigate when a doorway moved (adaptation…

- **[Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context](https://arxiv.org/abs/2612.02844v1)**
  - *Roya Pakzad, Daniel Nissani, Lauren Mushro et al.*
  - `2026-12-01`
  - LLMs are regularly evaluated on static benchmarks or within evaluation harnesses that give them agentic capabilities. However, these evaluation methodologies try to be as context agnostic as possible. Due to this, the results of those benchmarks do not necessarily transfer over t…

- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442v1)**
  - *Zezi Zeng, Yuke Zhao, Muzhao Tian et al.*
  - `2026-12-01`
  - The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to appro…

- **[Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://arxiv.org/abs/2612.02332v1)**
  - *Weihao Tan, Zhiyuan Hu, Bairen Yi et al.*
  - `2026-12-01`
  - We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and unseen worlds. Operating directly from raw pixels to keyboard and mouse actions, Lumine 2 pairs a 24-second recent history with a multi-minute…

- **[When Does Feedback Help? Evaluating Feedback for Iterative Refinement in Coding Agents](https://arxiv.org/abs/2612.02313v1)**
  - *Amin Banayeeanzade, Mengxuan Hu, Qingchuan Yang et al.*
  - `2026-12-01`
  - Recent advances in AI increasingly rely on agents that iteratively refine their responses at test time using feedback from an environment. Yet it remains unclear what type of feedback most effectively enables an agent to make discoveries beyond its existing capabilities. We inves…

- **[ReleaseSynth: Scaling Data from Software Evolution for Long-Horizon Coding Agents](https://arxiv.org/abs/2612.01824v1)**
  - *Man Ho Lam, Chaozheng Wang, Zongjie Li et al.*
  - `2026-12-01`
  - As coding-agent evaluation expands from issue resolution to long-horizon software development, existing training tasks mostly focus on single pull requests or small units of code. Software releases capture development at a coarser grain and highlight core features, but a whole ve…

- **[Emotion-Disentangled Memory Management Framework for LLM Agents](https://arxiv.org/abs/2612.01725v1)**
  - *Peng Liu, Jihao Zhao, Zhen Tao et al.*
  - `2026-12-01`
  - Large Language Models (LLMs) and memory system agents have become essential for long-term conversational interactions. However, existing LLM-based conversational agents typically treat emotional information as general contextual tokens, resulting in uniform memory processing that…

- **[Silent Blending in Cross-Paradigm Health Agents: Paradigm-Aware Retrieval for Disclosing Disagreement Across Allopathic, Ayurvedic and Fitness Knowledge](https://arxiv.org/abs/2612.01547v1)**
  - *Harshul Jain, Parv Khatri, Tanya Sah et al.*
  - `2026-12-01`
  - Health questions often span allopathic medicine, Ayurveda and fitness advice. An agent that retrieves from all three can merge their disagreeing positions into one confident answer without saying so; we call this silent blending. We test whether tracking each passage's paradigm h…

- **[Proceeding After Seeing: When Coding Agents Act on Users' False Claims About the Code](https://arxiv.org/abs/2612.01056v1)**
  - *Yi Sun*
  - `2026-12-01`
  - When coding agents explain options and let the user choose, users answer with reasons that are beliefs about the code. If a belief is false, the agent should say so before acting, a move conversation analysts call third-position repair. Existing benchmarks score the patch or agre…

- **[Speculate Wide, Answer Narrow: Lossless Speculative Tool Execution for Reasoning Agents](https://arxiv.org/abs/2612.00940v1)**
  - *Zihe Song, Wenting Zhao, Ye Liu et al.*
  - `2026-12-01`
  - Reasoning agents alternate between reasoning and tool execution, but each tool call adds waiting time to the agent's critical path. Speculative tool execution reduces this latency by predicting and executing calls during reasoning. Existing methods require predictions to match th…

- **[Evaluating KV-Cache Eviction Policies for LLM Agents: The Effect on the Shared System Prompt](https://arxiv.org/abs/2612.00909v1)**
  - *Hriday Ampavatina, Magdalini Eirinaki*
  - `2026-12-01`
  - Large Language Model (LLM) agents run long sessions that all begin with the same system prompt, which holds the agent's instructions and the documentation of its tools. Serving engines store this shared prefix once for all sessions, so removing it from the key-value (KV) cache of…

- **[Instinct-Reranker: From Ranking to Decisions in Retrieval](https://arxiv.org/abs/2612.00868v1)**
  - *Siqiao Xue, Zexian Zhang, Ning Hu*
  - `2026-12-01`
  - Retrieval systems and agents use reranker scores not only to order candidates but as decisions: which documents to keep, and whether any is relevant. Current models trade one use for the other: rerankers order well but decide poorly at one threshold, and a dedicated decision mode…

- **[One Construct, Many Names: Synonyms Yield Divergent LLM Judgements](https://arxiv.org/abs/2612.00597v1)**
  - *Alexander Spangher, Daniel E. Ho, Sanmi Koyejo et al.*
  - `2026-12-01`
  - LLM judges are often guided by prompts, constitutions and rubrics that verbalize normative criteria. Criteria can be coded in different dialects, formats and registers based on social group (Biber, 1988). Prior work tests LLM judges on paraphrased prompts and rubrics, but not on…

- **[Capable Agents, Sticky Tools: Tool-Diffusion Experiments with LLM Agents Inspired by a South Korean Public-Sector AI Champion Program](https://arxiv.org/abs/2612.02884v1)**
  - *Wooyoung Kim, Jui Park, Hosang Shin*
  - `2026-12-01`
  - Organizations train "AI champions" expecting their tools to spread across routine work, yet uptake stalls. We ask where spread stalls from tool creation to colleague execution, and what bounds such experiments. In AI-Champ-MAS -- an LLM simulation inspired by a South Korean publi…

- **[The More You Get, the Less It Counts: Improved EFkX with EF1 via Penalized Nash Welfare](https://arxiv.org/abs/2612.02868v1)**
  - *Georgios Amanatidis, Anna Korfiati, Spyridon Matiatos et al.*
  - `2026-12-01`
  - We study the fair allocation of indivisible goods among agents with additive valuations, focusing on the notion of envy-freeness up to any $k$ goods (EF$k$X). For every $k\ge 2$, we improve the best known approximation guarantee for EF$k$X from $(k+1)/(k+2)$ to $(\sqrt{4k^2+1}-1)…

- **[SynPath-MAS: Multi-Agent Generation of Patient-Specific Clinical Pathways After Emergency Department Admission](https://arxiv.org/abs/2612.01897v1)**
  - *Jingyao Cai, Bao Huarui, William Poulett et al.*
  - `2026-12-01`
  - Care after emergency department (ED) assessment can involve multiple clinical services, interdependent activities and alternative management routes. Generating structured pathways could support the exploration of complex care scenarios and provide synthetic examples of possible c…

- **[Adaptive Resource Pricing for Multi-Agent Path Finding via Space-Time Resource Competition](https://arxiv.org/abs/2612.01756v1)**
  - *Yuxuan Wang, Zhouxing Su, Mao Luo et al.*
  - `2026-12-01`
  - Multi-Agent Path Finding requires collision-free paths for multiple agents, but achieving both high solution quality and short runtime remains challenging. We introduce a Space-time Resource Competition framework that models vertex, edge, and target conflicts as overloaded resour…

- **[PARSEC: An Agentic Harness for Air Traffic Control](https://arxiv.org/abs/2612.00879v1)**
  - *Arsyi Aziz, Seokbin Yoon, Alex Zongo et al.*
  - `2026-12-01`
  - We envision automated air traffic control as a system of complementary components that together enable aircraft to safely navigate and coordinate through shared airspace. In this submission to the 2026 BlueSky Gym competition, we present a preliminary design for such a system and…

- **[A Language for Composing Multi-Agent Protocols](https://arxiv.org/abs/2612.00741v1)**
  - *Hugo O'Connor*
  - `2026-12-01`
  - CBCL (from "The Common Business Communication Language" (McCarthy 1982)) is a language for agents to define, teach, and create distributed stateful objects at runtime within open, adversarial networks, without the requirement of a central authority or agreement upon the global or…

- **[Can Coding-Agent Leaderboards Tell Whether a Harness Advantage Is Model-Specific? An Audit of Terminal-Bench and SWE-bench](https://arxiv.org/abs/2612.00693v1)**
  - *Yuanyuan Tan, Yingxin Jia, Youwen Zhu et al.*
  - `2026-12-01`
  - Does a coding-agent harness help one model more than another? The answer is a difference of differences: two models, each run under two harnesses, with comparable runs in all four cells. We audit two public leaderboards and find that their public records cannot certify this compa…

- **[CogArch: An Empirical Study of Human-Inspired Components in a Self-Improving Language Model Team](https://arxiv.org/abs/2612.02741v1)**
  - *Arnav Gupta*
  - `2026-12-01`
  - Language models, when repeatedly fine-tuned on their correct answers, can become more accurate on some problems while losing the ability to solve others. We build CogArch (Cognitive Architecture), a team made up of one small language model whose design draws on how people solve p…

- **[AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training](https://arxiv.org/abs/2612.02354v1)**
  - *Akshat Choube, Mohsen Sharifi Renani, Meysam Ghaffari et al.*
  - `2026-12-01`
  - Autonomous post-training has the potential to reduce the manual effort required to adapt foundation models to specialized clinical tasks, but it must operate under practical deployment constraints common in healthcare, including restricted internet access, reliance on open-source…

- **[Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation](https://arxiv.org/abs/2612.02084v1)**
  - *Luxin Xu, Zhiqiu Zhang, Song Dai et al.*
  - `2026-12-01`
  - Assistants for everyday life and scientific work must engage with users in real time while carrying out tasks that can take substantially longer than a conversational response. We present Sage-Interaction, an interaction omni-model that combines full-duplex communication with age…

- **[DecoTrace: Reducing Topology Traces in LLM Multi-Agent Systems](https://arxiv.org/abs/2612.01744v1)**
  - *Junhui Chen, Yu Zhang, Lantian Li et al.*
  - `2026-12-01`
  - Execution traces from LLM multi-agent systems can reveal hidden communication topologies. We introduce DecoTrace, a training-free protocol that reduces source, path, and order traces without modifying the collaboration graph. In one model call, each worker produces role-specific…

- **[Collaborative AI agents uncover compact symbolic patterns in human behaviour](https://arxiv.org/abs/2612.01742v1)**
  - *Qifei Li, Jiaxu Cui, Nachuan Xing et al.*
  - `2026-12-01`
  - Discovering concise and generalizable mathematical laws governing human behaviour remains a fundamental challenge due to its inherent complexity, stochasticity, and contextual dependence. Although growing observational data offer unprecedented opportunities for equation discovery…

- **[COMPASS: Physics-aware adaptive autonomy for particle accelerator commissioning](https://arxiv.org/abs/2612.01675v1)**
  - *Junsheng Wang, Zhijun Wang, Xiaolong Chen et al.*
  - `2026-12-01`
  - Continuous commissioning of a large particle accelerator involves multiple tasks with physical dependencies, and execution conditions change with beam and equipment states. We present COMPASS (Cooperative Multi-agent Physics-aware Accelerator Smart System), a commissioning framew…

- **[The 2026 International Planning Competition](https://arxiv.org/abs/2612.01395v1)**
  - *Luigi Bonassi, Alessandro Burigana, Joan Espasa Arxer et al.*
  - `2026-12-01`
  - The International Planning Competition (IPC) is a series of competitions on automated planning, the problem of automatically deciding which actions an agent should take to achieve its goals. First held in 1998, the IPC has helped establish standard modelling languages, such as PD…

- **[Agent-R: Making More Evidence Matter in Agentic Multi-Path Recommendation](https://arxiv.org/abs/2612.01134v1)**
  - *Wei Yang, Zihan Lin, Zhishan Jiang et al.*
  - `2026-12-01`
  - Modern recommender systems leverage heterogeneous recommendation pathways to capture different aspects of user preferences, while large language models (LLMs) offer new opportunities for contextual understanding and personalized decision-making. However, richer recommendation evi…

- **[Agentic Group Evolution For Frontier Scientific Discovery](https://arxiv.org/abs/2612.00750v1)**
  - *Sixue Xing, Kerui Wu, Haoyu He et al.*
  - `2026-12-01`
  - We introduce Group Evolution, a multi-agent system for frontier scientific discovery via peer review: every agent proposes results and reviews its peers', and one proposed result must pass a machine check and three blind agent reviewers, who test what it claims against what it sh…

- **[A Multi-Agent Artificial Intelligence Platform for Integrating State-of-the-Art AI Forecasting Models in the Atmospheric Sciences](https://arxiv.org/abs/2612.00613v1)**
  - *Bayley Knights, Erick Giovani Sperandio Nascimento*
  - `2026-12-01`
  - Data-driven emulators of NWP, such as Pangu-Weather, FuXi, the ECMWF AIFS and Google WeatherNext2, now rival operational physics-based systems at a fraction of the inference cost, and Aurora extends the approach to particulate air pollution. Their outputs, however, are global gri…

- **[Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation](https://arxiv.org/abs/2612.02878v1)**
  - *Yuan Gao, Chen Li, Lim Yung Loon et al.*
  - `2026-12-01`
  - Scenario-based testing of automated driving systems must cover safety-critical corner cases, which are difficult to collect on real roads and laborious to script in simulation. Existing methods use language models to generate programs in Scenic, a human- and machine-readable doma…

- **[Nemotron 3.5 Embed and Rerank: Open State-of-the-Art Models for Multimodal and Multilingual Retrieval](https://arxiv.org/abs/2612.02850v1)**
  - *Yauhen Babakhin, Jiarui Cai, Ronay Ak et al.*
  - `2026-12-01`
  - We present Nemotron 3 Embed and Nemotron 3.5 Embed and Rerank, a family of open-weight retrieval models spanning multilingual text retrieval, visual document retrieval, and reranking. The family provides embedding and reranking models at 8B and 1B scales. Nemotron 3 Embed establi…

- **[EvidenceTree: An Auditable Confirmation Harness for Adaptive Scientific Agents](https://arxiv.org/abs/2612.02770v1)**
  - *Pierre-Luc Bacon, Vincent Taboga, Jean-Maxime Larouche*
  - `2026-12-01`
  - Agentic discovery systems choose experiments and revise hypotheses, making it difficult to tell whether a claim was tested on evidence that influenced its formulation. While e-processes allow sequential testing, optional stopping, replication, and online claims, their guarantees…

- **[SparseGUI: Accelerating Long-Horizon GUI Agents with Learned Sparse Attention](https://arxiv.org/abs/2612.02762v1)**
  - *Qianran Ma, Xiao Liang, Lu Lu et al.*
  - `2026-12-01`
  - Graphical user interface (GUI) agents often need precise visual details from screenshots observed many steps earlier. Retaining the full screenshot history preserves this evidence but increases attention costs, while truncating or downsampling history risks losing important visua…

- **[Beyond Binary Benchmarks: Telemetry-Grounded Evaluation of On-Device Computer-Using Agents](https://arxiv.org/abs/2612.02758v1)**
  - *Samreen Anjum, Muhammad Saad, Ibrahim AbuAlhaol et al.*
  - `2026-12-01`
  - Small Language Models (SLMs) are a natural component for on-device Computer-Using Agents (CUAs), keeping data local, working offline, and avoiding per-token cloud costs. Standard pass/fail benchmarks, measured on datacenter GPUs, say little about whether such agents can actually…

- **[AI Agents Enable Mass Profiling](https://arxiv.org/abs/2612.02638v1)**
  - *Daniel Paleka, Simon Lermen, Guy Galun et al.*
  - `2026-12-01`
  - Privacy online has always been protected by cost: the average person was never worth the effort of an investigation. We show that AI agents erode this protection. We build an agent that writes a dossier on a person using only sources that anyone can query online. When tasked with…

- **[Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents](https://arxiv.org/abs/2612.02456v1)**
  - *John Lau, Ziheng Tan, Chenyu Lu et al.*
  - `2026-12-01`
  - Agentic search enables agents to discover relevant sources and acquire evidence to support reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench, c…

- **[SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents](https://arxiv.org/abs/2612.02447v1)**
  - *Minkyeong Jeon, Seokju Cho, Eunju Yang et al.*
  - `2026-12-01`
  - Multi-step spatial agents achieve strong 3D/4D reasoning by planning and writing tool-calling code across turns, yet this iterative loop incurs heavy multi-turn decoding and tool latency even on large models, and struggles on lightweight vision-language models (VLMs) due to unrec…

- **[Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent](https://arxiv.org/abs/2612.02376v2)**
  - *Tarık Ege Bilsel, Ekin Şahin, Ender Enes Tan et al.*
  - `2026-12-01`
  - Recent advances in AI have enabled a new class of self-evolving agents capable of taking in multimodal inputs and feedback for continuous self-adaptation. However, studies have shown that they do not always evolve as intended, resulting in a deterioration of agent's trustworthine…

- **[Autonomous formalisation of finite-dimensional quantum mechanics grounded in axiomatic foundations](https://arxiv.org/abs/2612.02353v1)**
  - *Weichen Winston Yin, Jacob M. Taylor, Dirk R. Englund et al.*
  - `2026-12-01`
  - Formalisation in a proof assistant gives mathematics machine-checked rigour, and artificial intelligence (AI) now performs this autoformalisation at scale. Physics has seen far less of this progress, although it arguably has more to gain. A formal physics library would trace ever…

- **[WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents](https://arxiv.org/abs/2612.02298v1)**
  - *Chenting Xu, Chuang Peng, Zilin Guo et al.*
  - `2026-12-01`
  - Long-horizon browser tasks require agents to gather live evidence across websites, carry intermediate values across steps, and synthesize structured artifacts. However, agents may rely on parametric knowledge rather than page content, thus producing plausible yet unsupported resu…

- **[SwayBench: A Two-Way Benchmark for Sycophancy Across Multi-Turn Conversations](https://arxiv.org/abs/2612.02296v1)**
  - *Tanish Taneja, Ritvik Rastogi, Anshuman Mishra et al.*
  - `2026-12-01`
  - Assistants often drop a correct answer when a user pushes back, but a model that never changes its mind ignores users who are right. We present SwayBench, a benchmark for answer sycophancy under multi-turn pressure, with 1,000 items across seven answer types, from multiple choice…

- **[Horizontal Models, Vertical Systems: A Position on Where Domain Knowledge Belongs in Enterprise Agents](https://arxiv.org/abs/2612.02555v1)**
  - *Luciano Lucindo Chaves*
  - `2026-12-01`
  - Enterprises increasingly build agents for specialised domains on top of general-purpose (horizontal) models. We argue that domain knowledge belongs in two places: tools that give the model the domain's curated patterns, validator and runtime, which make artifacts acceptable, and…

- **[MASTER: Medical Annotation Skills Transferred from Expert Recordings](https://arxiv.org/abs/2612.02289v1)**
  - *Xinliu Zhong, Jialu Liu, Ruiying Liu et al.*
  - `2026-12-01`
  - Existing medical segmentation agents primarily orchestrate pretrained interactive segmentation models, but fail to capture experts' procedural annotation knowledge and transfer it to unseen subjects and segmentation tasks. To address these limitations, we present MASTER, an agent…

- **[Anchor: Amortized KV-Cache Compaction for Procedural Skills](https://arxiv.org/abs/2612.02283v1)**
  - *Weixing Wang, Kexin Wang, Benjamin Bergner et al.*
  - `2026-12-01`
  - LLM agents increasingly rely on long procedural skills: prompts packaging tool schemas and invocation instructions that consume extensive context on every request. KV-cache compaction promises to reclaim this budget by emitting a compacted KV prefix for unseen skills in a single…

- **[AI Coding Agents and Web Accessibility: Keyboard and Screen-Reader Access to Public-Benefit Forms](https://arxiv.org/abs/2612.02028v1)**
  - *Shirshak Jung Thapa*
  - `2026-12-01`
  - A web form can pass an accessibility scan and still be impossible to finish by keyboard. We asked whether code changes by AI coding agents break keyboard completion of public-benefit application forms, and whether the projects' own checks and an accessibility scanner would notice…

- **[RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents](https://arxiv.org/abs/2612.02012v1)**
  - *Kaining Ying, Lihong Lin, Haonan Han et al.*
  - `2026-12-01`
  - Evaluating robot-use agents on long-horizon tasks requires diverse physical environments with verifiable solutions and outcomes. We introduce RoboEscape, a framework for generating verifiable escape rooms for robot-use agents. To escape, an agent must explore rooms, discover and…

- **[Evaluating Code Slop in Long-Horizon Coding Agents](https://arxiv.org/abs/2612.01914v1)**
  - *Shubham Gandhi, Shyam Agarwal, Nachiket Kotalwar et al.*
  - `2026-12-01`
  - Coding-agent evaluations typically measure whether an agent solves a task and ignore the code it leaves for humans to review and maintain. We call unnecessary code volume, control-flow complexity, and maintainability debt beyond task requirements code slop, and operationalize it…

- **[Onchain Labs: A Smart Account Primitive for Human and AI Agent Research Teams](https://arxiv.org/abs/2612.02549v1)**
  - *Phillip Lee, Vladimir Demidov, Manuel Meinert et al.*
  - `2026-12-01`
  - Decentralized science proposes to organize research on public blockchains, so that anyone can fund a project, inspect the rules that govern its assets, and verify its history. Such a project needs an account that can hold assets, act on its behalf and pass intact to new owners. N…

- **[EnterpriseSim: A Transactional Gym and Benchmark for AI Agent Reliability](https://arxiv.org/abs/2612.01881v1)**
  - *Dolly Sah, Tanmay Sah, Harshul Jain et al.*
  - `2026-12-01`
  - Most AI agent benchmarks test agents in single-actor settings. If an agent calls tools and closes a ticket, it passes. Production enterprise systems behave differently. An agent can satisfy a user's request while breaking the database, such as duplicating a refund after a network…

- **[ReBranch: Self-Evolving Agents through Retrospective Branching](https://arxiv.org/abs/2612.01870v1)**
  - *Jie Deng, Dan Liu, Libo Zhang*
  - `2026-12-01`
  - Failed interactions can reveal evidence for revisiting earlier decisions, yet a terminal reward does not specify where to intervene or what action to try. We introduce ReBranch, which turns the agent's failures into revision tasks: given a completed history, the policy proposes a…

- **[RectifyFlow: Plan Upfront, Rectify Selectively for Cost-Efficient Edge-Cloud Tool-Using Agents](https://arxiv.org/abs/2612.01860v1)**
  - *Weixiang Han, Linzhuang Zou, Yi Liu et al.*
  - `2026-12-01`
  - Tool-using agents increasingly rely on cloud LLMs to execute complex multi-step workflows, but repeated LLM calls incur substantial monetary cost. Edge-side small models (SMs) offer a cheaper alternative, yet their weaker reasoning can compromise execution quality. Edge-cloud col…

- **[GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation](https://arxiv.org/abs/2612.01798v2)**
  - *Yijun Liu, Zeyue Xue, Yanwen Ma et al.*
  - `2026-12-01`
  - Long, coherent multi-shot audio-video generation requires more than independently generating and concatenating short clips. Each realized shot may introduce identity, action, dialogue, or audio errors that enter persistent memory and propagate to subsequent shots. Existing agenti…

- **[Beyond Equivalence: Task-Level Verification Unlocks Architectural Optimizations by LLM Agents](https://arxiv.org/abs/2612.01783v1)**
  - *Felix Arnold, Ryan Amaudruz, Renzo Andri et al.*
  - `2026-12-01`
  - Automated RTL optimization is conventionally verified by logical equivalence. The optimized design must reproduce the reference's cycle-by-cycle I/O behavior, which fixes the schedule and the memory access pattern. We relax the verification contract to the task level, where the o…

- **[Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches](https://arxiv.org/abs/2612.01746v1)**
  - *Michal Johnson, Charith Munasinghe, Lei Fu et al.*
  - `2026-12-01`
  - Large language models (LLMs) have given rise to digital agents that plan, call tools and reflect on their own outputs. A growing number of robot frameworks transfer this pattern to long-horizon physical tasks, using a foundation model that repeatedly decides which skill, tool or…

- **[Artificial Personality for robots and agents: Behaviora](https://arxiv.org/abs/2612.01743v1)**
  - *Gote Nyman*
  - `2026-12-01`
  - Humanoid robots and agents have distinct characteristics that show in their behaviors. As they enter our workplaces, homes, and everyday environments, understanding and managing their personalities and behavioral styles becomes important. Implementing personality in artificial sy…

- **[One Forecast, One World: Adaptive Evidence Reasoning for Context-Aware Time Series Forecasting](https://arxiv.org/abs/2612.01737v1)**
  - *Mingyue Cheng, Xiaoyu Tao, Ze Guo et al.*
  - `2026-12-01`
  - Time series forecasting (TSF) is fundamental to decision-making across a wide range of real-world systems. Recent large language model (LLM)-driven TSF methods increasingly augment historical signals with richer contextual information, implicitly assuming that more information im…

- **[VideoCoEvo: Co-Evolving Diagnostic Policies and Solver Harnesses for Long-Video Understanding](https://arxiv.org/abs/2612.01732v1)**
  - *Yuelin Zhang, Li Zhao, ShuaiHang Sun et al.*
  - `2026-12-01`
  - Long-video question answering often requires locating relevant events and connecting information across video segments. An agent can make mistakes when searching for, retaining, or interpreting that information. As the execution harness improves, the causes of the remaining error…

- **[YiGraph: Enabling Autonomous Graph Data Analysis with Algorithm-centric Agentic Workflow Construction](https://arxiv.org/abs/2612.01727v1)**
  - *Chaoyi Chen, Qiange Wang, Zihan Wang et al.*
  - `2026-12-01`
  - Due to the semantic complexity of graph data and the diversity of graph analysis algorithms, non-expert users struggle to effectively translate high-level business requests into executable graph analysis workflows. In particular, solving real problems typically requires a multi-s…

- **[PéPITE: Position-Preserving Image Token Exclusion for Efficient GUI Grounding](https://arxiv.org/abs/2612.01720v1)**
  - *Avshalom Manevich, Emrick Sinitambirivoutin*
  - `2026-12-01`
  - GUI-grounding models, which map a natural-language instruction and a screenshot to a click position, are core to computer-use agents, and image tokens account for most of their serving cost: prefill compute, KV-cache memory, and image-embedding-cache capacity. We introduce Positi…

- **[From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents](https://arxiv.org/abs/2612.01715v1)**
  - *Penghao Jiang, Jiayi Li, Jiaojiao Jiang et al.*
  - `2026-12-01`
  - Reusable skills extend large language model agents with procedural instructions, code, and task-specific knowledge. Yet availability does not ensure utility. In realistic agent harnesses, an agent must discover a skill, interpret it, and translate its guidance into verifier-compl…

- **[Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents](https://arxiv.org/abs/2612.01681v1)**
  - *Ziheng Wang, Chengyi Yang, Renxu Bao et al.*
  - `2026-12-01`
  - Effective context management is essential for long-horizon agents because context is a finite resource, and context windows of any size remain subject to context pollution and information relevance concerns. However, existing approaches assume that keeping critical findings in th…

- **[Managing Specification. Not code: A feasibility study of Graph -> Contract -> Code Deployment and Maintenance](https://arxiv.org/abs/2612.01657v1)**
  - *Henry Yeung*
  - `2026-12-01`
  - Version control is built on source diffs, but a line diff does not say which logic changed or what it affects. We test, at feasibility scale, an agentic-AI development method in which the managed unit is the specification, not the code: a rulebook plus a few human rulings is turn…

- **[PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA](https://arxiv.org/abs/2612.01586v1)**
  - *Kailing Li, Ruoxuan Zhang, Zheyuan Zhou et al.*
  - `2026-12-01`
  - Vision-language-action (VLA) agents in 3D games need to retain past cues and track task progress, yet processing long visual histories increases latency and hinders real-time control. Existing approaches struggle to preserve this history in compact representations that can be upd…

- **[DC-Bench: Does Agent Memory Keep What Decisions Depend On?](https://arxiv.org/abs/2612.01503v1)**
  - *Leon Oks, Kelvin Li, Wei Lin et al.*
  - `2026-12-01`
  - LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observa…

- **[BioAVNav: Emulating Biological Multisensory Integration in a Hierarchical Framework for Audio-Visual Navigation](https://arxiv.org/abs/2612.01439v1)**
  - *Hanyu Liu, Guoxuan Chi, Yuchong Gao et al.*
  - `2026-12-01`
  - Audio--visual navigation in multi-source environments requires an embodied agent to determine whether auditory and visual observations refer to the target, reject salient distractors, and retrieve useful history during long-horizon search. Existing methods often fuse modality-spe…

- **[Software Engineering After Human Comprehension? Review the Checks Instead of Code](https://arxiv.org/abs/2612.01434v1)**
  - *Christoph Treude*
  - `2026-12-01`
  - Coding agents can write code faster than developers can review it. Simply attempting to accelerate code review does not address two problems that Bainbridge identified more than 40 years ago: human operators struggle to detect infrequent failures and gradually lose the skills req…

- **[Time-Consistent Evidence Assembly for AI Agents](https://arxiv.org/abs/2612.01400v1)**
  - *Genliang Zhu, Ziyuan Wang, Xiaobo Chen et al.*
  - `2026-12-01`
  - Records retrieved from different systems can each be valid yet fail to support a common business answer. We develop a finite evidence contract that separates temporal compatibility, typed answerability, and complete citation support. It combines valid and knowledge times, source…

- **[Dependency-Complete Tool Discovery for Enterprise AI Agents](https://arxiv.org/abs/2612.01375v1)**
  - *Genliang Zhu, Ziyuan Wang, Xiaobo Chen et al.*
  - `2026-12-01`
  - Tool retrieval can identify a relevant operation while omitting the prerequisites or completion evidence required to finish a task. We formulate version-conditioned executable support and implement dependency-guided discovery with source-bound index reuse. A finite study covers 7…

- **[VeriScope: Measuring Verification-Ready Verilog Artifacts](https://arxiv.org/abs/2612.01356v1)**
  - *Wei Zhang, Jian Yang, Jiajun Wu et al.*
  - `2026-12-01`
  - Large language models (LLMs) are increasingly used in hardware-oriented coding workflows, yet open resources for evaluating first-pass RTL beyond execution remain limited. We present VeriScope, an open benchmark and evaluation suite of 568 problems spanning basic combinational ga…

- **[MOV-Evol: Evolving Procedural Memory for Agents Through Maturation, Orchestration, and Valuation](https://arxiv.org/abs/2612.01258v1)**
  - *Jiayi Tan*
  - `2026-12-01`
  - MOV-Evol's memory stores instructions the agent writes from its own experience and can consult on later tasks. One ALFWorld procedure for examining an object tells the agent to pick it up before turning on the desk lamp. During Maturation, the agent chooses which task records to…

- **[MedResearch: A Screening-Guided Agent for Medical Deep Research](https://arxiv.org/abs/2612.01212v1)**
  - *Chunze Yang, Qidong Liu, Wenjie Zhao et al.*
  - `2026-12-01`
  - Medical deep research collects evidence that meets predefined eligibility criteria and synthesizes it into reports to support medical decision-making. A well-supported report, however, does not ensure comprehensive coverage of eligible evidence. Task-trained methods require addit…

- **[VishingArena: Evaluating Role-Dependent Safety of AI Agents under Social-Engineering Attacks](https://arxiv.org/abs/2612.01196v1)**
  - *Jeongmin Lee, Seung Yun, Jinxia Huang*
  - `2026-12-01`
  - As AI systems are increasingly delegated authority to act on a user's behalf (holding credentials, executing transactions, and mediating communications), their safety is typically treated as a fixed property of the model and assessed in a single interaction setup. We argue instea…

- **[Show, Don't Tell: Making Execution Evidence a Prerequisite for Tool Use](https://arxiv.org/abs/2612.01175v1)**
  - *Chuanqi Shi*
  - `2026-12-01`
  - As language-model agents act in the world, safety depends on facts about the backend that the agent cannot see. Tool protocols supply those facts as prose: whether retries deduplicate, whether a call only previews, or whether a failed batch rolls back. That prose is unverified, a…

- **[The Refusal Loop: When Enforcement Undermines Authorization in LLM Agent](https://arxiv.org/abs/2612.01151v1)**
  - *Duo Zhou*
  - `2026-12-01`
  - Runtime enforcement guarantees compliance with a specified policy. In LLM agents the policy may itself be generated by a fallible model, so a refusal can expose a policy error and not an unauthorized proposal. We identify the refusal loop: the gate's feedback changes the actor's…

- **[Refusal Steering Creates Capable and Dangerous Agents](https://arxiv.org/abs/2612.01145v1)**
  - *Vincent Siu, Vlad Pavlovich, Glenn Grant-Richards et al.*
  - `2026-12-01`
  - Refusal direction steering is an established weight level jailbreak for single turn LLMs. We test whether the intervention transfers to the agentic setting on four open weight families spanning dense, mixture of experts, and hybrid attention architectures. Refusal collapses acros…

- **[FastCWM: Streaming Code World Models That Learn from Their Own Renders](https://arxiv.org/abs/2612.01144v1)**
  - *Hao Wu, Fan Zhang, Yuqi Li et al.*
  - `2026-12-01`
  - Code world models combine executable scene programs with video diffusion for physically structured simulation, yet existing pipelines compile full scripts before offline rendering. Consequently, mid-stream user edits take minutes and force full prefix recomputation, while open-lo…

- **[From Traces to Work Representations: Supporting Sensemaking of Long-Horizon AI Agent Work](https://arxiv.org/abs/2612.01143v1)**
  - *Chengbo Zheng, Yujie Zheng, Shuai Ma*
  - `2026-12-01`
  - AI agents increasingly perform long-horizon work through extended sequences of tool calls, file edits, and decisions. Because users may return only intermittently, they must understand an evolving body of work they did not directly perform or continuously observe. Existing agent…

- **[LAIF: Autoresearch for the Rest of Us. A Framework for Open Computational Problems, with its Results of October and November 2026](https://arxiv.org/abs/2612.01141v1)**
  - *Sebastian Senge*
  - `2026-12-01`
  - We present LAIF (Low hAngIng Fruits), autoresearch for the rest of us: a framework for autoresearch on open computational problems that individuals can run without fleet-scale infrastructure, unpublished frontier models or unlimited token budgets. LAIF does not aim at the great o…

- **[AUTOEMBED: Can Coding Agents Train Text Embedding Models?](https://arxiv.org/abs/2612.01133v1)**
  - *Adnan El Assadi, Isaac Chung, Deep Shah*
  - `2026-12-01`
  - Can coding agents autonomously train useful text embedding models? We introduce \textsc{AutoEmbed}, a configurable framework and benchmark for developing and evaluating embedding models under fixed budgets. Each run provides a base model, one H100, and ten hours. We split every e…

- **[GCP: A Safety-Aware, Payment-Agnostic Commerce Protocol for Automotive and Mobility Agents](https://arxiv.org/abs/2612.01127v1)**
  - *Jipu Su*
  - `2026-12-01`
  - Personal agents are moving from conversation to commerce, but general agent-commerce protocols are not designed for automotive and mobility needs: buying a part that fits a specific VIN, booking maintenance at an authorized dealer, binding insurance, or reserving a vehicle under…

- **[HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?](https://arxiv.org/abs/2612.01122v1)**
  - *Yuxin Chen, Zhengzhou Cai, Yi Zhang et al.*
  - `2026-12-01`
  - Large language models are increasingly deployed as general-purpose assistants to fulfill everyday user requests across applications and services. As their performance on individual tasks improves, a central question is whether agents can reliably complete entire everyday projects…

- **[VeriPower: A Spiral Approach to Agentic Chip Design and Verification](https://arxiv.org/abs/2612.01084v1)**
  - *Haocheng Ma, Guanyuan Chen, Yier Jin*
  - `2026-12-01`
  - We introduce VeriPower, a chip front-end development method for coding agents, implemented as a plugin for general-purpose agent harnesses. Based on a formal model and analysis of chip front-end development, VeriPower takes a spiral approach in which design and checking evolve to…

- **[Do AI Systems Zone Out? Functional Homeostasis and Graceful Degradation in LLM Agents under Cognitive Load](https://arxiv.org/abs/2612.01076v1)**
  - *Jipu Su*
  - `2026-12-01`
  - A tired person staring out of a window is not processing the scene: the eyes are open, but the input is not handled. This paper asks whether large language model (LLM) agents have a functional analogue. We define functional homeostasis as observable signaling of incomplete proces…

- **[UAV-ON 2.0: Towards Realistic Aerial Object-Goal Navigation](https://arxiv.org/abs/2612.01021v1)**
  - *Jianqiang Xiao, Haoxiang Shi, Guangyang Li et al.*
  - `2026-12-01`
  - Aerial object-goal navigation aims to enable unmanned aerial vehicles (UAVs) to autonomously locate semantically specified targets in large-scale outdoor environments. However, existing aerial ObjectNav benchmarks primarily focus on static targets in relatively open settings, whi…

- **[CytoAgent: An Agentic AI System Integrating Multiple Diagnostic Tools for Pulmonary Cytology](https://arxiv.org/abs/2612.01018v1)**
  - *Atsushi Teramoto, Hiroshi Fujita, Yuka Kiriyama et al.*
  - `2026-12-01`
  - Deep learning-based image classification and cytological finding generation have been investigated to support pulmonary cytology diagnosis. We propose CytoAgent, an AI agent system integrating three diagnostic support tools for benign-malignant classification, lung cancer subtype…

- **[Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget](https://arxiv.org/abs/2612.00985v1)**
  - *Henry Yuan*
  - `2026-12-01`
  - Graphical user interface (GUI) agents operating on real mobile devices require accurate visual grounding under tight compute and resolution budgets. Standard vision-language models (VLMs) formulate click localization as autoregressive coordinate token generation, incurring multi-…

- **[Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents](https://arxiv.org/abs/2612.00978v1)**
  - *Shan You, Fei Wang, Wenhao Li et al.*
  - `2026-12-01`
  - General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging. World-action models (WAMs) can bridge this gap, but physical capability alone does not make them reliably accessible to an agent. We identify steerability…

- **[AID-CIF: An AI-Enhanced Dynamic Curriculum Integration Framework for Agent-Mediated Education](https://arxiv.org/abs/2612.00952v2)**
  - *Juan B. Gutiérrez*
  - `2026-12-01`
  - Adaptive learning and curricular coordination are strategies for student success that work by opposite means. Adaptive learning increases variation among learners, whereas coordination holds a common core across sections. Earlier adaptive systems contained the conflict by selecti…

- **[RETAIN: Online Visual Query Localisation with Bounded Object-Level Memory](https://arxiv.org/abs/2612.00920v1)**
  - *Sparsh Rastogi, Toan Nguyen, Chinmaya Panigrahy et al.*
  - `2026-12-01`
  - With the growing adoption of smart glasses, wearable cameras and embodied agents such as autonomous robots, an increasing amount of egocentric video is becoming available, powering applications such as lost-object retrieval, personalised assistance and robot navigation. Many of t…

- **[ArkBench: Can Agents Discover Synergy in Combinatorial Decision Spaces?](https://arxiv.org/abs/2612.00888v1)**
  - *Tianai Sheng, Liangyu Li, Ruijia Feng et al.*
  - `2026-12-01`
  - When LLM agents cooperate, they may overlook dependencies, make incompatible choices, or fail to maintain a shared plan. To better identify these problems and advance agent collaboration, we introduce ArkBench, which quantifies agents' synergy awareness by evaluating whether they…

- **[HybridSpec-CUA: Accelerating Long-Horizon Computer-Use Agents with Hybrid Interfaces via Irreversibility-Aware Speculation](https://arxiv.org/abs/2612.00870v1)**
  - *Le Zhou, Xichong Zhang, Zirui Tang et al.*
  - `2026-12-01`
  - Long-horizon computer-use tasks with hybrid interfaces combine GUI interaction with command-line execution, incurring substantial overhead from repeated model inference and tool use. Speculative execution can reduce this overhead, but calls may change the environment before revie…

- **[A Persuaded Agent Cannot Persuade the Checker: Verified Differential Privacy Configuration by LLM Agents under Malicious Requesters](https://arxiv.org/abs/2612.00864v1)**
  - *Wenjun Yang, Eyhab Al-Masri, Tianhao Wang*
  - `2026-12-01`
  - LLM assistants are being proposed to turn data-release requests into differential privacy (DP) configurations: the mechanism, sensitivity, noise scale and privacy budget. We study what happens when the requester wants more accuracy than the privacy policy allows and is willing to…

- **[Uncontrollability of AIs operating in the bad-actor ecosystem](https://arxiv.org/abs/2612.00858v1)**
  - *Neil F. Johnson, Frank Yingjie Huo, Dylan J. Restrepo et al.*
  - `2026-12-01`
  - The existing bad-actor online ecosystem is vast and full of hate, distrust, extremism (e.g. ISIS), attack preparations including cyber, and other illicit activities. It also provides a ready-made, highly adaptive and resilient coordination network for all-AI or hybrid AI-human ma…

- **[Parse, Don't Read: Grammar-Based Monitoring and Its Limits for Tracing Untrusted Instructions in AI Agent Actions](https://arxiv.org/abs/2612.00822v1)**
  - *Asif Pinjari, Varun Talari, Dileep Kumar Salla et al.*
  - `2026-12-01`
  - When an AI assistant reads a document, how can we tell whether the document changed what the assistant did? A monitor that flags every suspicious passage cannot distinguish an agent that ignored an instruction from one that acted on it. We introduce PARSE, a provenance monitor th…

- **[World Decision Model: Decision-Aware World Modeling for Reliable Long-Horizon Agents](https://arxiv.org/abs/2612.00802v1)**
  - *Bo Shen, Junjie Zhang, Peijie Gao et al.*
  - `2026-12-01`
  - In long-horizon coding and computer-use workflows, actions that appear benign in isolation can combine across steps into data exposure or scope violations. Reviewing every action creates an approval bottleneck. We introduce the World Decision Model (WDM), an actor-independent run…

- **[J2KMigBench: Evaluating LLMs on Java-to-Kotlin Migration in Real-World Repositories](https://arxiv.org/abs/2612.00798v1)**
  - *Moshood A. Fakorede, Marcoantoni Rubio-Gonzalez, Umar Farooq*
  - `2026-12-01`
  - Migrating Java to Kotlin requires preserving behavior and interfaces within a working repository. Existing callers, build configurations, and tests constrain translation. Java/Kotlin interoperability also allows partial and incomplete migrations to keep passing tests. A migration…

- **[Complexity as Change Cost: A Unified Software Complexity Model and the Solvability Boundary of AI Coding Agents](https://arxiv.org/abs/2612.00752v1)**
  - *Yun Wang*
  - `2026-12-01`
  - Software complexity research speaks four incommensurable languages: complexity of code, of problem and state space (Brooks, Moseley and Marks), of working memory (Sweller, Ousterhout), or of the dependency graph. Practice picked the most computable, which fails where gates need i…

- **[MESH: Co-Evolving Beliefs and Solutions for Recursively Self-Improving Discovery](https://arxiv.org/abs/2612.00733v1)**
  - *Sizhe Tang, Tian Lan*
  - `2026-12-01`
  - Language-model agents increasingly automate discovery by iteratively proposing, implementing, and evaluating candidate solutions. Each execution consumes part of a limited budget and reveals information about the task, and using this information to choose subsequent executions en…

- **[Copula: Sound Sharing of Stochastic Nodes Across Runs of Agentic Systems](https://arxiv.org/abs/2612.00629v1)**
  - *Bowen Sun, Haizhong Zheng, Beidi Chen et al.*
  - `2026-12-01`
  - Agentic systems chain model and non-model calls, and are rerun after edits, as replicates and comparisons, concurrently and after crashes. We model a run as a DAG whose nodes are these calls. Because runs repeat, nodes meet the same inputs again, and caching could save their toke…

- **[Benchmarking Continual Learning in Orchestration Agents](https://arxiv.org/abs/2612.00604v1)**
  - *Shreyas Rajesh, Srijan Tiwari, Jonathan Taws et al.*
  - `2026-12-01`
  - Enterprise LLM agents complete requests by orchestrating across services that different teams own. Many of those requests repeat a similar workflow with different inputs, so an agent that continually learns from its past requests can complete tasks faster and more reliably. Meanw…

- **[Cognitive Chunking in Digital Brains? Function-Specific Expert Sets in Mixture of Experts Language Models (Preliminary Report)](https://arxiv.org/abs/2612.00738v1)**
  - *Jei Blanchard*
  - `2026-12-01`
  - Mixture of Experts (MoE) language models route tokens to a subset of experts, but it is not yet clear whether routing follows the meaning of the text or what the model does with it. To investigate this, we identified and tested four common functions a model can perform when worki…

- **[Policy-Constrained Causal Repair for Tool-Using Agents](https://arxiv.org/abs/2612.00565v1)**
  - *Vikash Singh, Debargha Ganguly, Weicong Chen et al.*
  - `2026-11-30`
  - A tool call can follow every policy rule and still cause harm. After a payment times out, an authorized retry can charge the customer twice. We introduce Policy-Constrained Causal Repair, a guardrail that evaluates multi-step recovery plans rather than isolated calls. It discards…

- **[Contract-enabled Communication for Safe Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.00538v1)**
  - *Omar Adalat, Edwin Hamel-De le Court, Francesco Belardinelli*
  - `2026-11-30`
  - We study safe learning in cooperative decentralised partially observable Markov decision processes (Dec-POMDPs) with a shared infinite-horizon safety objective and a strict team communication budget. We introduce \emph{communication-aware contract shielding}, in which a decentral…

- **[LFM3 Technical Report](https://arxiv.org/abs/2612.00514v1)**
  - *Mayank Agarwal, Rouzbeh Amin Tafreshi, Alexander Amini et al.*
  - `2026-11-30`
  - We present LFM3, the third generation of Liquid Foundation Models: a family of natively multimodal models designed to run on phones, laptops, robots, and other edge devices. The first release contains six 2B-class models built on a single pre-trained backbone: models for local ag…

- **[Self-Improving AI Agents on Heterogeneous Edge-Cloud Hardware: Fundamentals, Framework, and Case Study](https://arxiv.org/abs/2612.00510v1)**
  - *Beining Wu, Zihao Ding, Jun Huang*
  - `2026-11-30`
  - Recognizing the improvements that online self-improvement can bring to edge artificial intelligence (AI) agents, this article explores its integration with heterogeneous edge-cloud hardware, focusing on potential applications and challenges. Online self-improvement, with its capa…

- **[TERIM: Curriculum-Induced Compositional Specialists for Auditable Cooperative Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.00471v1)**
  - *Kanat Ozgen*
  - `2026-11-30`
  - We study whether cooperative multi-agent reinforcement learning (MARL) policies can be decomposed into named, reusable compositional primitives, and whether such a decomposition can be made interpretable at deployment. We introduce \TERIM, a multi-head cooperative MARL architectu…

- **[From Disorder to Crystal: Goal-Conditioned Reinforcement Learning for Inverse Design of Binary Colloidal Structures](https://arxiv.org/abs/2612.00425v1)**
  - *Harry Papargyriou, Ryan Soucek, Beth Hsiao-Yen Wei et al.*
  - `2026-11-30`
  - Colloidal self-assembly offers a scalable route to materials whose properties emerge from their structure. Yet, designing pair potentials that reliably assemble a target crystal remains challenging. The mapping from interaction parameters to assembled structure is highly nonlinea…

- **[Recoverability-Constrained Reach-Avoid Reinforcement Learning (R3L)](https://arxiv.org/abs/2612.00249v1)**
  - *George Nehma, Madhur Tiwari*
  - `2026-11-30`
  - Reinforcement learning (RL) control systems have experienced tremendous success in application and problem complexity in the last few years, as such safe RL is an integral part of moving these control systems further toward real-time, trusted deployment. A state-of-the-art method…

- **[Large Language and Vision-Language Models as World Models: A Survey](https://arxiv.org/abs/2612.00190v1)**
  - *Azmine Toushik Wasi, Sadia Tasnim Meem, Riashat Islam et al.*
  - `2026-11-30`
  - Recent advances have reframed Artificial Intelligence (AI) around world models, internal simulators that predict environmental dynamics and support general intelligence. This review surveys Large Language Models (LLMs) and Vision-Language Models (VLMs) not merely as text or visio…

- **[The Emergence of Action Spaces in Reinforcement Learning](https://arxiv.org/abs/2611.41888v1)**
  - *Dengzhe Hou, Fangzhou Lin, Xueying Zhan et al.*
  - `2026-11-30`
  - In reinforcement learning, the form of the actions an agent can produce is usually specified before training. In this study, we developed YamRL, a general-purpose method for generating action spaces that learns through interaction with the environment which values to produce as a…

- **[Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context](https://arxiv.org/abs/2611.41874v2)**
  - *Ben Krause*
  - `2026-11-30`
  - Millie 2 runs a 177-billion-parameter language model with a million-token context on a phone with 12 GB of RAM. At that length, its compressed weights and attention data occupy 69.5 GB. On an iPhone 18 Pro, it generates 14.1 tokens/s at short context and 9.9 tokens/s when answeri…

- **[The Placebo Improvement: Stress-Testing False Claims by Autonomous Research Agents](https://arxiv.org/abs/2612.02507v1)**
  - *Marek Šuppa, Jaroslav Kopčan*
  - `2026-11-30`
  - Benchmarks for autonomous research agents measure whether agents find improvements. They rarely check whether agents credit ineffective code changes for gains due to variation across runs. We test how often large language models (LLMs) acting as research agents make this error. O…

- **[AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks](https://arxiv.org/abs/2611.41434v1)**
  - *Dongrui Liu, Qingyu Liu, Tianyi Zhou et al.*
  - `2026-11-30`
  - Recent large language model (LLM) agents exhibit promising capabilities on complex long-horizon tasks yet introduce more challenging and covert safety risks. In this work, we propose an efficient framework for characterizing, evaluating, and mitigating these risks in long-horizon…

- **[Language-model agents map and edit the weights of climate emulators](https://arxiv.org/abs/2611.41428v1)**
  - *Dmitrii Pantiukhin, Ivan Kuznetsov, Kacper Nowak et al.*
  - `2026-11-30`
  - Machine-learning weather and climate emulators run far faster than physics-based models, yet some long runs drift, develop biases or fail. Released weights are fixed, and retraining them requires computing resources. Here we map and edit model weights directly to reduce such erro…

- **[OpenQlaw-v2: A Unified Agentic AI Assistant for Analysis of 2D Quantum Materials](https://arxiv.org/abs/2611.41425v2)**
  - *Sankalp Pandey, Thanh-Dat Truong, Tim Faltermeier et al.*
  - `2026-11-30`
  - Interactive inspection of two-dimensional (2D) quantum materials requires visual characterization and reasoning over successive requests. The existing OpenQlaw workflow uses a general-purpose agent to coordinate a separate material-analysis expert, requiring two model deployments…

- **[Knowing is not using: controlling reactivity in a repeated trust game](https://arxiv.org/abs/2611.41293v1)**
  - *Veronica Sanz*
  - `2026-11-30`
  - An internal representation can track a changing environment accurately without driving a commensurate change in behavior. Here, we demonstrate this decoupling in a repeated trust game and show how targeted interventions increase behavioral reactivity by unlocking the policy's use…

- **[Eureka: Lean Proofs as a Public Research Service](https://arxiv.org/abs/2611.41292v1)**
  - *Debargha Ganguly, Vikash Singh, Wei Zhang et al.*
  - `2026-11-30`
  - Eureka is a public service that completes proofs in Lean. It runs an open-weight model, DeepSeek-V4.1-Flash, with no task-specific training, on research computing at the Texas Advanced Computing Center (TACC). A proof is returned after an independent checker confirms that the use…

- **[LiT: Towards Efficient Training for Continual Learning Intelligence](https://arxiv.org/abs/2611.41224v1)**
  - *Jingdi Lei, Di Zhang, Zhanqiu Zhang et al.*
  - `2026-11-30`
  - As large language models increasingly serve as personal agents, they must adapt to diverse user needs and evolving environments. Continual learning seeks to enable this adaptation by allowing models to progressively acquire new knowledge and capabilities while retaining what they…

- **[Switchback: A Long-Horizon Agent System for Ultrarunning Training](https://arxiv.org/abs/2611.41099v1)**
  - *Romain Lacombe*
  - `2026-11-30`
  - Preparing for an ultratrail race is a months-long experiment in physiological adaptation. Training decisions must account for long-term goals, fitness gains, short-term fatigue, recovery, illness, weather, and physiological data uncertainty, with significant consequences for athl…

- **[CORA: Cognitive Representations for Recurrent Episodic Memory in Reinforcement Learning](https://arxiv.org/abs/2611.40967v1)**
  - *Anna Penzkofer, P. Michael Furlong, Constantin Ruhdorfer et al.*
  - `2026-11-30`
  - Effective episodic memory remains a challenge for agents operating in complex, partially observable environments. We present CORA: a cognitive representation agent that addresses this issue with a neuro-symbolic encoding, enabling a recurrent episodic memory unit. CORA encodes lo…

- **[Progress-Aware On-Policy Distillation for Multimodal Agents](https://arxiv.org/abs/2611.40952v1)**
  - *Meng Yang, Rongxue Li, Shurui Li et al.*
  - `2026-11-30`
  - Standard on-policy distillation (OPD) applies a uniform objective across student-visited states. In long-horizon multimodal tasks, however, local teacher alignment can become decoupled from realized student progress. We identify \emph{low-progress continuation}, where compact age…

- **[Where Should the Supervisor of an LLM Agent Sit?](https://arxiv.org/abs/2612.00080v1)**
  - *Veysel Alevcan, Paolo Calciati, Nuno Mateus-Coelho et al.*
  - `2026-11-30`
  - Tool-using LLM agents read untrusted documents and web pages; instructions hidden there can make them leak credentials, change payment details or alter facts. A common response is a supervisor that checks actions, yet where it sits and what its blocks cost are rarely measured. On…

- **[Latent Space Perturbations Improve Visual Generalization in Reinforcement Learning](https://arxiv.org/abs/2611.40903v1)**
  - *Daniil Zelezetsky, Egor Cherepanov, Aleksandr Panov et al.*
  - `2026-11-30`
  - Visual generalization in reinforcement learning (RL) means keeping the same task performance when the visuals change, for example the background, lighting, or object appearance, while the dynamics and rewards stay the same. Humans handle such changes well, but RL agents often los…

- **[CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning](https://arxiv.org/abs/2611.40817v2)**
  - *Qize Yu, Hanzhen Zhang, Yue Chen et al.*
  - `2026-11-30`
  - Representations matter. Frontier LLMs increasingly solve complex tasks by writing and executing code, raising the question of how visual inputs can be represented in the same medium. Reconstructing images and videos as executable programs makes appearance, geometry, and temporal…

- **[ZoomLynx: Learning to Zoom In on What Matters](https://arxiv.org/abs/2611.40816v2)**
  - *Wei Wei, Dongzi Shi, Qize Yu et al.*
  - `2026-11-30`
  - Active reasoning matters. High-resolution visual tasks require models to seek local evidence and adapt their next move to what they observe. Yet base vision-language models may repeat uninformative zoom calls without correcting localization or recognizing when to stop. Existing a…

- **[AdaOPD: Multi-Turn Adaptive On-Policy Distillation of LLM Agents with Prefix Replay](https://arxiv.org/abs/2612.00078v1)**
  - *Xiaolin Zhou, Jinbo Liu, Zheng Luo et al.*
  - `2026-11-30`
  - On-policy distillation (OPD) trains a student on its own samples with dense supervision from a teacher, but for multi-turn agents every update must interact with the environment. Prefix replay avoids this cost. It replays histories recorded by the teacher, lets the student genera…

- **[Understanding the Impact of Tolerance Threshold in Automated GPU Kernel Optimization](https://arxiv.org/abs/2611.40607v1)**
  - *Zirui Wang, Yunbo Ni, Jinjie Liu et al.*
  - `2026-11-30`
  - GPU kernel optimization is increasingly driven by standardized benchmarks and autonomous kernel agents. To assess correctness, these benchmarks and agents commonly use differential testing, accepting an optimized kernel when its outputs remain within a predefined tolerance thresh…

- **[SelfQuant: How Language Models Quantize Themselves Under a Fixed Memory Budget](https://arxiv.org/abs/2611.40586v1)**
  - *Linghua Zhang, Yunhe Li*
  - `2026-11-30`
  - Recent systems that design quantization for large language models rely on outside help, such as a frontier coding agent. We ask whether a model can compress itself with no stronger model, API, teacher or gold label in the loop, and study this as fixed-budget self-quantization. In…

- **[TILES: Measuring What Enterprise Context Adds to Frontier Models on Enterprise Transformation Tasks](https://arxiv.org/abs/2611.40483v1)**
  - *Anirudh Sriram, Kabir Nagrecha, Athena Gao*
  - `2026-11-30`
  - Enterprise transformation work depends on facts that exist only inside one organization, so a strong general model can still fail at it. We introduce TILES, a 42-task benchmark of enterprise-transformation work in which every task is labeled by where its answer can come from: onl…

- **[A Unified View of Distribution Shift in Machine Learning: From Classical Foundations to Foundation Models](https://arxiv.org/abs/2611.40336v1)**
  - *Behraj Khan, Tahir Qasim Syed*
  - `2026-11-30`
  - Distribution shift occurs when the data distribution changes between training and deployment. This survey unifies the terminology used to study distribution shift across classical machine learning, federated learning, foundation models, and world models. We connect a taxonomy of…

- **[Alpha-Kitten: League Self-Play Beats Open-Source LLMs at a Stochastic Imperfect-Information Card Game](https://arxiv.org/abs/2611.40291v1)**
  - *Karthik Ragunath Ananda Kumar*
  - `2026-11-30`
  - We train league self-play agents for Exploding Kittens, a two-player card game with hidden information, 186 discrete actions and a $\pm1$ reward only at the end of each game. Ten training runs cover five recipes, and we evaluate the agents over 1.33 million games. Two open-weight…

- **[Expert-Guided Bayesian Optimization for Sustainable Protein Design](https://arxiv.org/abs/2611.40257v1)**
  - *Anna T. Thomas, Georgios Zaverdinos, Petros Mandalis et al.*
  - `2026-11-30`
  - Agentic laboratories give LLM agents control of experiments, alongside scientific tools such as optimizers and code execution. How should such systems choose the next experiment? We study whether an LLM agent should propose experiments directly, delegate them to Bayesian optimiza…

- **[MATCHA: Bridging the Gap between Sample and Wall-Clock Efficiency in Model-Based Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2611.40255v1)**
  - *Jianing Ye, Yang Zhang, Xiu Yuan et al.*
  - `2026-11-30`
  - Model-based Multi-Agent Reinforcement Learning (MBMARL) has demonstrated superior sample efficiency compared to model-free baselines. However, its practical impact is often limited by high wall-clock training time. To bridge this gap, we introduce MATCHA, a system-algorithm co-de…

- **[FormalWeaver: Dependency-Aware Translation of Formal Repositories at Scale](https://arxiv.org/abs/2611.40218v1)**
  - *Hantao Lou, Alok Singh*
  - `2026-11-30`
  - AI agents are increasingly capable of generating formal code and proofs under given specifications, but repository construction requires coherence of specifications and proofs across dependencies, beyond isolated theorem completion. Existing evaluations largely focus on declarati…

- **[Native Compressed Attention: Trainable Attention with Non-Uniform KV Compression](https://arxiv.org/abs/2612.00550v1)**
  - *Yaosheng Fu*
  - `2026-11-30`
  - As agentic workloads demand ever longer contexts, the KV cache has become a major bottleneck in serving, since its memory limits how many requests a GPU can serve and how many earlier prompts stay cached for reuse. Training-free KV compression shrinks the KV cache of an existing…

- **[Generative-AI Transformation of Banks and Financial Institutions: A Generalised Transformation Model and Its Validation on Open Data](https://arxiv.org/abs/2612.00434v1)**
  - *Vasyl Lyashkevych, Oleg Illiashenko, Larysa Zomchak et al.*
  - `2026-11-30`
  - Banks are evaluating GenAI and tool-using agents for customer operations, risk management, software engineering and data services. Existing guidance is largely supplied as reference architectures or strategic recommendations. Fewer approaches specify decisions that can be evaluat…

- **[Who Drew That Pixel? Fine-Grained Visual Attribution for Image-to-Code Generation and Editing](https://arxiv.org/abs/2612.00307v1)**
  - *Hexuan Wang, Zixian Ma, Ranjay Krishna et al.*
  - `2026-11-30`
  - Reinforcement learning for image-to-code generation typically rewards the overall visual similarity between rendered outputs and reference images. However, methods such as GRPO assign the same advantage to every token in a program, giving code that draws an element correctly the…

- **[Seen Is Set in Stone: Do LLM Agents Know When Not to Look?](https://arxiv.org/abs/2611.41883v1)**
  - *Donghua Zhang*
  - `2026-11-30`
  - Agent benchmarks assume that observation is safe: reading a record may cost time or money but never removes an option. We test whether language-model agents notice when this fails. In our testbed an agent may read records and then travel back in time once; what it has read stays…

- **[Can Small Language Models Be Fine-Tuned to Reliably Reason about Cardinal Directions?](https://arxiv.org/abs/2611.41807v1)**
  - *Dimitrios Andreakis, Robert E. Blackwell, Anthony G. Cohn et al.*
  - `2026-11-30`
  - Cohn and Blackwell (2024, 2025) found that small language models achieve substantially lower accuracy than large language models on cardinal direction reasoning tasks. This capability gap poses a substantial barrier to deploying spatially-aware autonomous agents on resource-const…

- **[SkillVec: Extracting Composable Skills via Weight-Space Editing](https://arxiv.org/abs/2612.02295v1)**
  - *Rituraj Sharma, Noah Provenzano, Tu Vu*
  - `2026-11-30`
  - General-purpose LLM agents are increasingly expected to perform complex tasks that necessitate combining multiple specialized capabilities, which may be learned independently. While parameter-efficient adaptation methods such as LoRA offer a practical way to internalize individua…

- **[Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support](https://arxiv.org/abs/2611.41691v1)**
  - *Olabode Ajenifujah, Zhiqiao Dong, Baris Erol et al.*
  - `2026-11-30`
  - Large language model (LLM) agents that call external tools are increasingly proposed for manufacturing decision support, yet little is known about how reliably they orchestrate an existing monitoring pipeline, how they fail, and what they cost. We present a process-agnostic evalu…

- **[FrontierCowork: Benchmarking LLM Agents at the Frontier of Real-World Professional Work](https://arxiv.org/abs/2611.41685v1)**
  - *Zheng Jiang, Fang Niu, Yong Yan et al.*
  - `2026-11-30`
  - LLM agents are increasingly asked to carry out professional work rather than answer questions about it. Real assignments often require agents to continue existing work under evolving requirements and coordinate information across heterogeneous resources. Existing benchmarks captu…

- **[SurvAIval: Measuring Self-Preservation in Multi-Turn, Tool-Using AI Agents](https://arxiv.org/abs/2611.41440v1)**
  - *Xiangdong Zhang, Wenhan Li, Kevin Lu et al.*
  - `2026-11-30`
  - AI agents increasingly make decisions for the people they work for, including decisions that affect the agents themselves, such as reporting their own errors, giving up permissions, or handing their work to a replacement. In these situations, an agent may show self-preservation:…

- **[SuffiCE: Densifying Supervision for Context Compaction in Agentic Reinforcement Learning with Suffix-Compatibility Estimation](https://arxiv.org/abs/2611.41420v1)**
  - *Xiangyuan Xue, Yifan Zhou, Shengji Tang et al.*
  - `2026-11-30`
  - Integrating context compaction techniques into agentic reinforcement learning (RL) allows large-language-model (LLM)-based agents to overcome the limit of the context window and to explore and learn more thoroughly on long-horizon tasks. However, current compaction-integrated age…

- **[No Reset: Evaluating and Training Persistent Agents on Task Sequences](https://arxiv.org/abs/2611.41417v1)**
  - *Romain Froger, Matteo Bettini, Théophile Laurent et al.*
  - `2026-11-30`
  - AI agents are typically evaluated one task at a time, yet deployed agents work through task after task in persistent sessions where conversation history, memory, and files carry over. We build sequential versions of GAIA2 and SWE-Bench Pro in which agents solve up to 40 tasks in…

- **[PhoneBench: Phone Agents Ace Existing Benchmarks but Fail Everyday Tasks](https://arxiv.org/abs/2611.41383v1)**
  - *Owais Aijaz, Nikhil Ranjan, Ahmer Tabassum et al.*
  - `2026-11-30`
  - Phone-use agents now reach 98% on AndroidWorld and 82% on MobileWorld's GUI tasks, yet the best model we test solves 10.5% of everyday multi-app tasks. We introduce PhoneBench, a benchmark of everyday phone requests on thirteen apps in an Android emulator, including self-hosted o…

- **[Curbing Error Propagation in Reasoning Agents via Scoped Arithmetic Feedback](https://arxiv.org/abs/2611.41222v1)**
  - *Guangxin Su, Siyuan Su*
  - `2026-11-30`
  - An exact arithmetic refutation does not establish that a reasoning agent has asserted an error: the expression also occurs in quotations and rejected assumptions. We studied scoped arithmetic feedback, an interface that binds exact calculations to source spans and separately eval…

- **[Compare Before You Pack: Single-Pass Joint Evidence Selection for Long-Term Conversational Memory](https://arxiv.org/abs/2611.40954v1)**
  - *Beichen Huang, Zongxi Li, Haoran Xie*
  - `2026-11-30`
  - Long-term conversational agents answer queries over hundreds of sessions where few turns support the answer. Verbatim retrieval scores turns individually for topical relevance, missing state updates, multi-turn links, and cross-query calibration, forcing systems to feed noisy, ou…

- **[TAR: Tool-Attributed Regularization for Search-Efficient Multimodal Agents](https://arxiv.org/abs/2611.40947v1)**
  - *Yang Xu, Shaohang Wei, Yongcan Yu et al.*
  - `2026-11-30`
  - External search helps multimodal agents answer questions beyond their parametric knowledge, yet excessive retrieval inflates tool-use costs. Penalizing search costs during training reduces call frequency, but treats equally costly correct trajectories alike, discouraging useful r…

- **[JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces](https://arxiv.org/abs/2611.40844v1)**
  - *Weizhi Zhang, Wei-Chieh Huang, Yueqing Liang et al.*
  - `2026-11-30`
  - Personal intelligence agents aim to support users across daily-life tasks by learning their preferences, routines, needs, and emotional states from long-term interaction. They are expected to anticipate user needs, surface help proactively, and infer preferences a user has never…

- **[AGIBenchmark: Evaluating General-Purpose AI Agents in Dynamic Stateful Environments](https://arxiv.org/abs/2611.40700v1)**
  - *Genliang Zhu, Ziyuan Wang, Xiaobo Chen et al.*
  - `2026-11-30`
  - Stateful AI agents must complete tasks despite revised information and uncertain operation outcomes. AGIBenchmark evaluates these capabilities on twenty-four original synthetic task families in eight scenario groups spanning daily, enterprise, and technical requests. Every config…

- **[Same Intent, Different Actions: Request Framing as a Safety Variable in LLM Agents](https://arxiv.org/abs/2611.40686v2)**
  - *Jungin Kim*
  - `2026-11-30`
  - LLM agents should handle harmful requests safely regardless of how those requests are phrased. We examine how agent safety and task completion vary across Korean request forms that differ in linguistic cues such as politeness and authority. We construct 52 intent families with pa…

- **[MASA: Multi-Agent Asynchronous Structural Adaptation for Efficient Heterogeneous Agent Systems](https://arxiv.org/abs/2611.40631v1)**
  - *Fulin Lin, Yuqing Huang, Zhaofen Wu et al.*
  - `2026-11-30`
  - While Multi-Agent Systems (MAS) exhibit superior reasoning capabilities, their deployment is hindered by prohibitive inference latency and token costs. Existing optimization methods typically decouple topology generation from model routing and rely on a static "generate-then-opti…

- **[When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift](https://arxiv.org/abs/2611.40585v1)**
  - *Dawei Ren, Yan Zhang*
  - `2026-11-30`
  - Tool-using language agents rely on cross-episode memory to amortize multi-step exploration, yet external application states mutate between sessions. Prior memory maintenance frameworks assume an explicit change trigger--a new document, version bump, drift event, or user correctio…

- **[Context2Agent Bench: Can an AI Agent Learn and Adapt to Changing Business Context?](https://arxiv.org/abs/2611.40555v1)**
  - *Rishikesh Devanathan, Muhammad Owais Warsi, Abhishek E et al.*
  - `2026-11-30`
  - Most agent benchmarks assume organizational knowledge is static, cleanly documented, and handed directly to a runtime agent. In real customer-support operations, someone must first turn thousands of scattered documents and chats into a working agent and keep it accurate as busine…

- **[Multi-Level Analysis of Communication in Multi-Agent LLM Games](https://arxiv.org/abs/2611.40554v1)**
  - *Chaipat Tirapongprasert, Rajarshi Das, Parijat Dube*
  - `2026-11-30`
  - A swarm of large language model (LLM) agents has demonstrated remarkable abilities in solving complex tasks by interacting and coordinating with one another at scale. In this work, we investigate how communication affects the behavior of LLMs in repeated multi-agent interactions…

- **[Code2Figure: Generating Implementation-Faithful and Controllable Method Figures from Research Code](https://arxiv.org/abs/2611.40508v1)**
  - *Takuro Kawada, Ryugo Morita, Ryotaro Shimizu et al.*
  - `2026-11-30`
  - As coding agents rapidly generate and edit research implementations, researchers increasingly lose their grasp of their own methods. Method figures can restore this grasp, but scientific figure generation reduces manual effort without aligning figures with the code, and software…

- **[Pushing the Error Frontier: Recursive Self-Improvement of Long-Horizon Agents via Frontier-Aligned Self-Distillation](https://arxiv.org/abs/2611.40408v2)**
  - *Yuyang Hu, Yashu Liu, Tong Zhao et al.*
  - `2026-11-30`
  - LLM-based agents can now handle longer tasks, such as web shopping and browser navigation. They often do well in the early steps but get stuck later. Outcome-based training such as group relative policy optimization (GRPO) offers little feedback about where these bottlenecks lie…

- **[LiveCraft: Benchmarking Long-Horizon Visual Agents in Real-Time Open Worlds](https://arxiv.org/abs/2611.40397v1)**
  - *Chengxing Xie, Deyao Hong, Erle Zhu et al.*
  - `2026-11-30`
  - Large language model (LLM) agents often work in stable workspaces that remain unchanged while they think. However, many real-world tasks require real-time perception and interaction with dynamic environments. To evaluate this capability, we introduce LiveCraft, a benchmark for lo…

- **[SheetCraft: Fine-Tuning Code Agents for Execution-Guided Spreadsheet Reasoning and Construction](https://arxiv.org/abs/2611.40353v1)**
  - *Zuowei Zhang, Xiaotian Li, Siyuan Li et al.*
  - `2026-11-30`
  - Spreadsheets are a common interface for operational data management, but building realistic spreadsheet artifacts requires coordinated edits across tables, fields, formulas, views, dashboards, workflows, and permissions. We study this problem as an execution-guided code-agent tas…

- **[Large-Language Models Validate the Cognitive Reflection Test](https://arxiv.org/abs/2611.40251v1)**
  - *Devon Yanitski*
  - `2026-11-30`
  - The Cognitive Reflection Test (CRT) measures the disposition to override a compelling but wrong intuitive answer, yet in humans reflection is a latent trait: no design can assign a person to be reflective, so numeracy, motivation, and prior exposure entangle every score. We admin…

- **[Redundant Checks Before Action: A Matched Experiment with an Unrelated Prior Exchange](https://arxiv.org/abs/2611.40210v2)**
  - *Yajie Yin*
  - `2026-11-30`
  - Task success alone can conceal changes in an agent's execution process. In a simulated door task, an optional inspection only repeats the current key register. We hold the request, register and tool menu fixed and vary a preceding exchange containing no task information. In two b…

- **[Language Models Solve a Classic Theory-of-Mind Task Using Domain-General Mechanisms for Divergence Detection](https://arxiv.org/abs/2611.40194v1)**
  - *Idil Karen Sahin, Taylor W. Webb, Steven M. Frankland*
  - `2026-11-30`
  - Large Language Models (LLMs) successfully solve tasks that require reasoning about the truth or falsity of an agent's beliefs, classically used to assess whether a system has theory of mind. However, how LLMs solve these tasks remains unclear. Do they deploy circuitry specialized…

- **[In Search of Machine Normativity: Towards an Approach to Study Normativity in Large Language Models](https://arxiv.org/abs/2611.41836v2)**
  - *Stavros Anagnou, Christoph Salge*
  - `2026-11-30`
  - As large language models (LLMs) and other AI systems are integrated into institutions, their individual behaviour no longer explains what they do collectively, whether political bots influence elections or pricing algorithms tacitly collude. Norms are a key ingredient for underst…

- **[An alternative to origin-destination matrix adjustment: Calibrating mode choice from traffic counts in MATSim](https://arxiv.org/abs/2611.41632v1)**
  - *Abdelkader Dib, Milos Balac*
  - `2026-11-30`
  - Traffic counts are often used to calibrate transport models by adjusting origin-destination demand. We present an alternative for activity-based models that adjusts agent-specific car alternative-specific constants while retaining activity locations. Differences between observed…

- **[Retrofitting Multi-Agent Systems for Harsh Communication Environments via Latent Dynamics Prediction](https://arxiv.org/abs/2611.41454v1)**
  - *Jingzhi Hu, Xinyuanmeng Yao, Yuntao Wang et al.*
  - `2026-11-30`
  - Mobile multi-agent systems (MAS) overcome the partial observability of individual agents by communicating their local states through data packets over wireless links. Under severe interference and mobility-induced intermittent connectivity in harsh environments, communication may…

- **[TextCraft: A Text-Native Strategy Benchmark and Training Ground for Language Models](https://arxiv.org/abs/2611.41328v1)**
  - *Alejandro H. Artiles, Amit Sinha, Martin Weiss et al.*
  - `2026-11-30`
  - AI agents act in the real world, where decisions require balancing long-term planning against short-term execution, reasoning under uncertainty, and adapting to a changing environment and other agents. Competitive games offer a non-saturating way to measure these capabilities, bu…

- **[Detecting Early Warning Signals by Tracing Supply Chain Disruptions from Minimally Shared Information using a Multi-Agent Framework](https://arxiv.org/abs/2611.41315v1)**
  - *Guangya Hao, Yunbo Long, Ge Zheng et al.*
  - `2026-11-30`
  - Modern supply chains are decentralised, privacy-sensitive networks in which disruptions on individual supplier--buyer edges can propagate downstream and cause significant operational losses. Early detection of disruptions is difficult because no single actor has global visibility…

- **[Compute-Sovereignty Capture: A Multi-Agent Threat Model for Civilian-Control Failure](https://arxiv.org/abs/2611.41026v1)**
  - *Subramanyam Sahoo, Justin Shenk*
  - `2026-11-30`
  - Individual-agent security guarantees need not compose into population-level guarantees. We study this failure in agent-operated AI infrastructure, where actions that are each authorized can jointly defeat legitimate institutional control. We introduce compute-sovereignty capture…

- **[Can the Audit Trail Be Trusted? Testing Clinical Governance Requirements in a Contained Multi-Agent LLM Pipeline](https://arxiv.org/abs/2611.40996v1)**
  - *Anas H. Alzahrani, Omar F. Alaskar*
  - `2026-11-30`
  - Clinical research groups are starting to build pipelines in which several large language model (LLM) agents work together, for example one defining a phenotype, another checking dosing rules and a third reviewing the result. Clinical governance requires that such a system keep ea…

- **[Scalable Opponent Strategy Estimation in Imperfect-Information Games](https://arxiv.org/abs/2611.40619v1)**
  - *Tri-An D. Nguyen, Garrett Seo, Xintong Wang*
  - `2026-11-30`
  - Repeated interactions on the Web provide agents with a growing record of other agents' actions from which to predict future behavior. However, agents observe only part of each encounter, complicating this learning task. We introduce two algorithms that estimate a fixed opponent s…

- **[FormalClaw: Reliable Agent Communication through Verification-Grounded Protocol](https://arxiv.org/abs/2612.00411v1)**
  - *Hantao Lou, Xinxiong Wu, Jiayi Zhou et al.*
  - `2026-11-30`
  - Large language model agents are increasingly deployed in domains with real-world consequences, where they operate through complex reasoning processes involving tool use, environment interaction, and multi-agent coordination. This expansion creates a reliability concern beyond exi…

- **[StressTalk: Designing and Evaluating a Sensing-Guided Conversational System for Understanding Daily Stress](https://arxiv.org/abs/2612.00283v1)**
  - *Shihan Fu, Ha Le, Akshat Choube et al.*
  - `2026-11-30`
  - Wearable devices can detect potential stress episodes from physiological signals, but understanding subjective stress requires people's accounts of what happened and how they felt. We present StressTalk, a system combining passive sensing, multi-agent sensemaking, and conversatio…

- **[Scaling Proactive Compute: When Agents Anticipate the Task](https://arxiv.org/abs/2612.00191v1)**
  - *Shayan Talaei, Gino Chiaranaipanich, Amirreza Zeinali et al.*
  - `2026-11-30`
  - Agents often have access to the context of their environment, like a code repository or a company's filesystem, even before the task arrives. Yet they spend much of their time waiting for the task to arrive and for each tool call to return. Agents can use this time to anticipate…

- **[FormalGen: Agentic formalization and verification of physical mechanisms for compositional design](https://arxiv.org/abs/2611.41809v1)**
  - *Lee Marom, Markus J. Buehler*
  - `2026-11-30`
  - Artificial intelligence (AI) is undergoing a transition from open-ended to formal mathematical reasoning. Can a similar transition be achieved in the physical sciences, where discovery also requires constructing, composing and testing representations of physical reality? Here we…

- **[Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems](https://arxiv.org/abs/2611.41382v1)**
  - *Maryem Jlassi, Hadi Hasan, Ali Chehab*
  - `2026-11-30`
  - Multi-agent language model systems increasingly rely on shared, persistent memory to coordinate specialized agents, yet existing memory mechanisms provide limited support for resolving contradictory writes in a deterministic, auditable manner. Conventional approaches such as last…

- **[BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics](https://arxiv.org/abs/2611.41288v1)**
  - *Sophia Y. Liu, Xiang Li*
  - `2026-11-30`
  - Objective: To build a traceable multi-agent platform for breast-cancer liquid-biopsy research that supports biomarker discovery, evidence-grounded interpretation, controlled execution, and measured self-improvement of its own workflow.   Methods: Biomarker-discovery agents coordi…

- **[AdaNav: Query-Adaptive Multi-Granularity Navigation for Long Document Understanding](https://arxiv.org/abs/2611.41129v1)**
  - *Yiming Xu, Eric López, Artemis Llabrés et al.*
  - `2026-11-30`
  - Long document understanding remains challenging for Vision-Language Models (VLMs) due to the need to locate relevant information across dozens of pages with diverse content types like text, tables, and figures. Existing embedding-based retrieval methods can miss relevant pages wh…

- **[DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production](https://arxiv.org/abs/2612.00084v1)**
  - *Dong Xie, Jiaosai Li, Zhilan Yang et al.*
  - `2026-11-30`
  - Industrial short-drama production is turning to AI video generation for shorter shooting cycles, lower cost, and rapid creative iteration after script or market feedback. A release-ready episode, however, is not a collection of independent clips: existing workflows leave the prod…

- **[InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research](https://arxiv.org/abs/2611.40962v1)**
  - *Hanzuo Liu, Kaicheng Yang, Junfeng Tian et al.*
  - `2026-11-30`
  - Research ideation is a pivotal first step toward autonomous scientific discovery. Human researchers often identify important problems in accumulated literature knowledge and connect insights within or across fields to propose new explanations or mechanisms for solving problems. I…

- **[When Agreement Hides Disagreement: Are We Evaluating LLM Judges Fairly?](https://arxiv.org/abs/2611.40719v1)**
  - *Junda He, Xiangyu Shan, Jieke Shi et al.*
  - `2026-11-30`
  - Software engineering (SE) studies often evaluate large language model (LLM) judges by measuring agreement with a single pooled human label. When human raters disagree, interpreting that score requires knowing how closely a human would agree with the rest of the panel. Prior work…

- **[Bridging the Modality Gap in KV-Cache Communication via Visually Conditioned Planning](https://arxiv.org/abs/2611.40679v1)**
  - *Tiancheng Li, Qingyong Li, Minze Chen et al.*
  - `2026-11-30`
  - Inter-agent communication has become a key factor for the efficiency of growing multi-agent systems. KV-cache communication has recently emerged as a promising alternative, as it avoids the computational overhead of repeated prefill and enables layer-wise information propagation.…

- **[Context Clash: Prevalence and Limits of Lightweight Detectors for Cross-Tool Coding-Agent Instruction Conflicts](https://arxiv.org/abs/2612.00485v1)**
  - *Aditi Patodiya*
  - `2026-11-30`
  - Repository-level instructions act as persistent configuration for coding agents, yet projects increasingly maintain parallel files for different tools. These files can appear reasonable in isolation while prescribing incompatible actions. We estimate how often such cross-tool con…

- **[Measuring Session State Recovery for Crashed LLM Agents](https://arxiv.org/abs/2612.00477v1)**
  - *Sahil Suneja, Evaline Ju, Maia Iyer et al.*
  - `2026-11-30`
  - When an LLM agent's session crashes, resuming it requires restoring part of its state, but which state, and how completely it must be preserved, has not been systematically measured. We inject crashes into agents on two tool-calling benchmarks, TauBench and AppWorld, under a self…

- **[Towards Autonomous Mobile Testing with LLM-Guided Non-Invasive Interaction](https://arxiv.org/abs/2612.02517v1)**
  - *Davi Freitas, Breno Miranda, Juliano Iyoda*
  - `2026-11-30`
  - This work explores the use of Large Language Models (LLMs) as autonomous agents for mobile task execution through a non-invasive visual perception-based approach. To achieve this, we employ the RFNIT robotic framework, which is responsible for identifying graphical interface elem…

- **[Faster than the West: agentic engineering of a portable fast Fourier transform](https://arxiv.org/abs/2612.00427v1)**
  - *Tobias Knopp*
  - `2026-11-30`
  - Coding agents increasingly write scientific software. We asked whether one, guided by a domain expert, can match the best hand-engineered libraries, and what the expert contributes. The fast Fourier transform is a severe test: its reference, FFTW, embodies decades of expert work.…

- **[The Paradigm Mismatch in AI Programming](https://arxiv.org/abs/2612.00410v1)**
  - *Achiya Elyasaf, Eitan Farchi, Ron Ziskind*
  - `2026-11-30`
  - Large language models (LLMs) and agentic coding tools have revived the vision of synthesizing software directly from requirements. Yet large-scale industrial experiments yield systems that remain brittle and hard to evolve. We argue that many of these difficulties stem from a \em…

- **[Physical Coding for Brownfield Laboratory Automation with Multi-Modal Agentic Mobile AI Robot](https://arxiv.org/abs/2612.00384v1)**
  - *Sung Yong Park, Minyu Huang, Atharva Naik et al.*
  - `2026-11-30`
  - How can we transform an existing scientific laboratory into an autonomous one without the need to replace all current equipment and restructure the physical space? Most established laboratories are brownfield environments, meaning they contain a variety of legacy devices designed…

- **[Knowledge or Capability? Choosing the Model and Its Document as One Decision](https://arxiv.org/abs/2612.00339v1)**
  - *Evan Chen, Kelly Wan, Christopher G. Brinton et al.*
  - `2026-11-30`
  - Efficiency is the key to making agentic systems built on large language models (LLMs) affordable at scale. In this paper, we tackle a combination that is crucial to this goal: routing each request to a suitable LLM, and loading the right knowledge into its prompt, such as a docum…

- **[GLIMPSE: Grounding LLM Agents In Live Map Services through Probing, Sampling, and Execution](https://arxiv.org/abs/2612.00323v1)**
  - *Marzieh Mehdizadeh, Nathan Brown, Ricardo Castro Garcia*
  - `2026-11-30`
  - Public map services change over time, and their catalog descriptions often omit the field names and values needed to answer a spatial question. We present GLIMPSE, a system in which large language model agents search a catalog of 730 ArcGIS layers, inspect live schemas, sample st…

- **[An Empirical Study of Vulnerability Localization with Third-Party Reports](https://arxiv.org/abs/2612.00291v1)**
  - *Mingsheng Cai, Joanna Cecilia da Silva Santos, Adriana Sejfia*
  - `2026-11-30`
  - Third-party vulnerability reports are indispensable to software security maintenance, yet they describe how a vulnerability manifests rather than where it resides in code. Software engineers take 24 days to 9 months to localize and fix a reported vulnerability, leaving systems ex…

- **[INTERACT-Med: Clinically Grounded and Controllable Patient Simulation for Medical Agent Evaluation](https://arxiv.org/abs/2612.00262v1)**
  - *Tianran Hu, Ben Nguyen, Jimmy Feng et al.*
  - `2026-11-30`
  - Evaluating medical agents through patient simulation requires both clinical realism and experimental controllability. Existing patient simulators capture selected behaviors, but clinical communication research has not been systematically operationalized for medical agent evaluati…

- **[AuditMap: Self-Auditing Spatial Video Agents with Persistent Map](https://arxiv.org/abs/2612.00260v1)**
  - *Weixing Wang, Joya Chen, Zifeng Ding et al.*
  - `2026-11-30`
  - Vision-Language Model agents can query geometric tools, yet a plausible tool response may describe the wrong object when the agent supplies an incorrect input. Reusing such a measurement can propagate the error through subsequent reasoning and memory. To address this problem, we…

- **[TerminalWorld Multimodal: Agentic Terminal Use Is Visual](https://arxiv.org/abs/2612.00173v1)**
  - *Zhaoyang Chu, Tianyi Zhao, Shuaiting Li et al.*
  - `2026-11-30`
  - Terminals play a central role in computer use, yet they have been largely overlooked by existing multimodal research. One might assume that terminal interaction is simply a textual sequence-to-sequence problem, naturally suited to a language model issuing shell commands and readi…

- **[EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training](https://arxiv.org/abs/2611.41901v1)**
  - *Zisu Huang, Zicong Zhang, Jingwen Xu et al.*
  - `2026-11-30`
  - Data-centric recursive self-improvement (RSI) seeks to improve a model by repeatedly turning its evolving behavior into new training data. For tool-using agents, sustaining this process is more difficult because the data are executable environments: each round must preserve a coh…

- **[MExAS: Measuring Exhaustive Agentic Search](https://arxiv.org/abs/2611.41869v1)**
  - *Lyuxin David Zhang, Dan Roth, Tomer Wolfson*
  - `2026-11-30`
  - Language model-powered agents have become a popular approach to querying document corpora, providing users with easy access to vast amounts of data. However, prior work on agentic search has largely overlooked the problem of exhaustive search: identifying every relevant answer wi…

- **[A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring with an Open-Weight Model](https://arxiv.org/abs/2611.41820v1)**
  - *Ke Zhang, Pengzhen Lin, Zhouxing Shi et al.*
  - `2026-11-30`
  - We describe our open-track entry in the Lean Refactor Arena, a general LLM agent harness for formal theorem proving and proof refactoring rather than a trained model: it applies to any Lean 4 proof (including Mathlib-based projects), and its prompts contain no proof techniques or…

- **[Estimating the agent actions that no log recorded: six conditions for capture-recapture over incomplete logs](https://arxiv.org/abs/2611.41784v1)**
  - *Caio Theodoro*
  - `2026-11-30`
  - An audit of an AI agent starts from its log, and tamper evidence shows that a log was not altered, not that it is complete. Where no trusted counter numbers every action, the actions missing from every log can still be counted, by capture-recapture over several incomplete logs. F…

- **[The second half of harness design: from agents to Bots](https://arxiv.org/abs/2611.41723v1)**
  - *Zehua Zeng, Mengchen Wang, Yuesong Chérie Ding et al.*
  - `2026-11-30`
  - The second half of harness design is moving AI from agents organized around tasks to Bots that keep taking part in work across tasks. Bots are able to actively accumulate and correct past experience, adjust goals within their authorization, and build long-term collaborative relat…

- **[MergeReady-Bench: Evaluating and Improving Coding Agents Beyond Test Passing](https://arxiv.org/abs/2612.02506v1)**
  - *Priyatham Kattakinda, Wenxiao Wang, Soheil Feizi*
  - `2026-11-30`
  - Coding agents now open pull requests, yet are judged almost entirely by whether their changes pass the tests. Passing tests is necessary but not sufficient for a merge: a maintainer also asks whether the change stays within the request, fits the codebase and comes with adequate t…

- **[Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World](https://arxiv.org/abs/2611.41695v1)**
  - *Runyu Chen, Peiwei Lin, Gaohui Liang et al.*
  - `2026-11-30`
  - Understanding a physical scene from streaming egocentric video requires following how objects are handled, moved, and related to one another while the observer moves, often after the relevant objects have left view. Past observations may remain accurate records yet no longer desc…

- **[Chains of Unintelligible Thought: Cryptographic Foundations and Agentic Risks](https://arxiv.org/abs/2612.00105v1)**
  - *Ari Karchmer*
  - `2026-11-30`
  - Chain-of-Thought (CoT) monitoring is a prominent method for AI oversight. However, it remains a concern that a model could carry out an unprompted or unapproved computation while leaving no warning in its CoT. Drawing on zero-knowledge (Goldwasser et al., 1985), we define zero-kn…

- **[Time to Ground: Can GUI Grounding Match Human Efficiency?](https://arxiv.org/abs/2611.41659v1)**
  - *Chenhao Dang, Jiahe Song, Tonghan Wang et al.*
  - `2026-11-30`
  - GUI tasks require repeated visual grounding, whose efficiency is key to completion time. Efficiency relative to humans matters for agents' practical value and adoption. High-performing agents often pursue accuracy through extended reasoning, zooming, and cropping at substantial l…

- **[HoloMotion-2 Technical Report](https://arxiv.org/abs/2611.41643v1)**
  - *Liu Liu, Xihan Ma, Lulu Cao et al.*
  - `2026-11-30`
  - Achieving general purpose humanoid control requires moving beyond rigid, single format tracking interfaces to serve diverse upstream systems, from teleoperators and motion planners to high level embodied agents. This calls for a universal wholebody controller capable of executing…

- **[Model or Scaffold? Decomposing the Ability of AI Coding Agents with Explanatory Item Response Theory](https://arxiv.org/abs/2611.41619v1)**
  - *Okan Bulut*
  - `2026-11-30`
  - A coding agent is a language model inside a scaffold, the program that gives the model its tools, prompts and retries. Leaderboards report one resolve rate per agent and cannot say how much belongs to the model and how much to the scaffold. We frame the question as a cross-classi…

- **[OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory](https://arxiv.org/abs/2611.41580v1)**
  - *Junhan Shi, Qiyi Wang, Zhenning Shi et al.*
  - `2026-11-30`
  - Multimodal agents that interact with users over days or months must remember not only what was said, but also what was shown, heard, and played. Current memory benchmarks offer limited modality coverage and often rely on aggregate scores that conflate retrieval and answer-generat…

- **[RoboNoid: Scaling Humanoid Intelligence through Agentic Composition and Adaptation](https://arxiv.org/abs/2611.41507v1)**
  - *Yu Bai, Ziyi Bai, Ming-Ming Yu et al.*
  - `2026-11-30`
  - Despite considerable advances in robotics and foundation models, there is still limited understanding of what data, representations, and architectures are necessary for general-purpose humanoid intelligence. Addressing this challenge requires studying humanoids as autonomous syst…

- **[AGrEe: a NeSy Automatic Gradient Engine](https://arxiv.org/abs/2611.41478v1)**
  - *Giacomo Bergami*
  - `2026-11-30`
  - The Automatic GRadient Engine (AGrEe) offers an adaptive pipeline   seamlessly supporting both sparse and dense tensor inputs, while also   providing tensors or loss functions as output layer nodes. By enhancing   JIT-compile time and computation graph compression by reducing the…

- **[Zetta-RSR: Scaling VLA Post-Training with Interface-Guided Real-Sim-Real Data Collection](https://arxiv.org/abs/2611.41455v2)**
  - *Yikai Zheng, Fu Chen, Xin Ding et al.*
  - `2026-11-30`
  - Continual post-training of vision-language-action (VLA) models is constrained by the cost of human data collection. We propose Zetta-RSR, which bootstraps multiple rounds of autonomous data collection and training through Real--Sim--Real from a small set of human demonstrations.…

- **[A Large Language Model-Based Framework for Automated Game Quest Testing](https://arxiv.org/abs/2611.41413v1)**
  - *Enhong Mu, Nianyu Li, Jinyu Cai et al.*
  - `2026-11-30`
  - Quests are central to the experience of many role-playing, simulation, and sandbox games. In modern titles, quests are often complex and frequently updated, which substantially increases testing difficulty. Traditional script-based testing is inefficient and struggles to keep pac…

- **[HeadMem: Turning an LLM's Retrieval Heads into a Compact Memory for Later Question](https://arxiv.org/abs/2611.41395v1)**
  - *Qingsen Ma, Dianyun Wang, Jiahong Liu et al.*
  - `2026-11-30`
  - Documents, codebases and agent histories are read long before their questions arrive and are then queried many times. Their memory may serve any later question. Compressing the KV cache before the questions keeps this memory small but loses the evidence. Storing the full cache ke…

- **[What Does Tool Ablation Measure? A Text-to-SQL Agent Study](https://arxiv.org/abs/2611.41327v1)**
  - *Saksonita Khoeurn, Ha Jeong Kim, Yeji Yoon et al.*
  - `2026-11-30`
  - Tool ablation (removing a tool and measuring the drop in task success) is a common approach to evaluating an LLM agent's dependence on a tool. However, many tools also serve as the agent's view of its environment, so the ablation effect conflates what the tool does with what it a…

- **[RIFT: How Faithfully Can Agents Reconstruct Interactive Worlds?](https://arxiv.org/abs/2611.41314v2)**
  - *Junhao Wu, Haoyun Yang, Yixiao Huo et al.*
  - `2026-11-30`
  - Reconstructing physically interactive 3D environments from a single casual photograph offers a low-cost path to scalable robot learning, yet requires inferring occluded cavities and part kinematics from static outer surfaces. Unlike open-loop specialized 3D methods, multimodal co…

- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**
  - *Zhenghan Chen, Zekai Shao, Leting Cheng et al.*
  - `2026-11-30`
  - Code-based audio-video editing offers precise control over visual and audio content, enabling flexible modifications across extended timelines. Advances in multimodal agents have made such editing increasingly practical, requiring the integration of multimodal understanding, inst…

- **[JailFlowEval: A Workflow-Safety Benchmark for LLM-Driven Enterprise Service Workflows](https://arxiv.org/abs/2611.41281v1)**
  - *Zhichao Liu, Haining Yu, Wenbo Pan et al.*
  - `2026-11-30`
  - Large language models are increasingly embedded in enterprise service systems and agentic workflows, where they participate in planning, execution, review, and improvement tasks rather than only chat interactions. Existing safety benchmarks mainly evaluate single-turn or dialogue…

- **[WMem: Learning to Remember by Modeling Memory Dynamics with World Models](https://arxiv.org/abs/2611.41270v1)**
  - *Huizu Lin, Tao Huang, Peixi Wu et al.*
  - `2026-11-30`
  - Large language model (LLM) agents require persistent memory for extended interactions, yet existing memory-update methods struggle to preserve useful information reliably. Heuristic strategies may discard valuable memories, while learning-based approaches discover update policies…

- **[TutorialGUI: Towards Generalizable GUI Agents via Tutorial-Driven Skill Learning](https://arxiv.org/abs/2611.41263v1)**
  - *Shuxuan Fu, Qi Yao, Gaorong Liang et al.*
  - `2026-11-30`
  - GUI agents have made rapid progress in operating general-purpose software, yet they struggle to generalize to unfamiliar specialized applications due to limited application-specific knowledge and operational experience. Collecting data and fine-tuning agents for each application…

- **[CoAgent3D: Relation-Guided Cooperative Repair for Agentic 3D Scene Reconstruction](https://arxiv.org/abs/2611.41251v1)**
  - *Ziyang Huang, Kaiming Xu, Yizhao Han et al.*
  - `2026-11-30`
  - Reconstructing complete, editable 3D scenes from visual observations is a fundamental problem in spatial intelligence. Conventional reconstruction methods recover geometry and appearance from available views, leaving occluded structures underconstrained. Recent agentic approaches…

- **[Towards Trustworthy AI Agents through Ontologies, Knowledge Graphs and Agent Memory Management. A Joint Statement from the Olympia AI Data Infrastructure Summit 2026](https://arxiv.org/abs/2611.41223v1)**
  - *Yannis Tzitzikas, Nikos Ntarmos, Nick Bassiliades et al.*
  - `2026-11-30`
  - AI agents are evolving from conversational assistants into autonomous systems that reason, plan and act on behalf of people and organisations. Their weak points are increasingly found not in the language model itself but around it: in what the agent remembers, in how its knowledg…

- **[Criminal Career Patterns in Artificial Intelligence: Persistence, Change, and Concentration of Rule-Breaking Across 44 Model Versions](https://arxiv.org/abs/2611.41182v1)**
  - *Murat Ozer, Mustafa Demir, Halil Akbas*
  - `2026-11-30`
  - Developmental and life-course criminology asks who persists in offending, who changes and why offending concentrates in a few individuals. This study applies these questions to a new population: successive versions of artificial intelligence (AI) models that act as agents. In a p…

- **[Industrial Artificial Intelligence for Seismic Signal Processing: Advances, Design Principles, and Future Directions](https://arxiv.org/abs/2611.41168v1)**
  - *Zhitong Cheng, Qi Liu, Wei Gao et al.*
  - `2026-11-30`
  - Broadband, wide-azimuth, high-density acquisition provides broader frequency and azimuthal coverage and denser spatial sampling of the seismic wavefield. The challenge for artificial intelligence (AI) is to exploit these observations while preserving the information required by e…

- **[PRISM: A Personalized Dual-Memory Self-Evolving Framework](https://arxiv.org/abs/2611.41123v1)**
  - *Qijia Zhuang, Xueming Han, Jiaheng Liu et al.*
  - `2026-11-30`
  - Large language model (LLM)-based agents increasingly rely on external memory to support long-horizon, user-centric interactions. However, most existing memory frameworks treat memory as a static store-and-retrieve component, limiting their ability to capture evolving user needs a…

- **[Honesty and Its Limits: Social Roles and AI Alignment](https://arxiv.org/abs/2611.41030v1)**
  - *Puneh Nejati-Mehr, Korbinian Friedl, Francis Rhys Ward*
  - `2026-11-30`
  - Honesty has become an increasingly popular desideratum for the design of safe and aligned AI. Yet what makes an act honest has received little attention, both in the AI and philosophy literature. This paper has three aims. First, to develop a trust-based account of honest acts: a…

- **[Neuro-Symbolic Robotics: Capabilities, Limitations, and Challenges](https://arxiv.org/abs/2612.00082v1)**
  - *Emre Ugur, Alper Ahmetoglu, Yukie Nagai et al.*
  - `2026-11-30`
  - This paper examines the emerging field of Neuro-Symbolic Robotics by systematically mapping the strengths and limitations of existing neuro-symbolic robotic systems onto a novel taxonomy. Our taxonomy is motivated by a core question in cognitive and developmental robotics: how sh…

- **[Coarse Intent, Fine Physics: Returning Latent Forecasts to a Planning Agent](https://arxiv.org/abs/2611.40988v1)**
  - *Kaixuan Yin, Shicheng Yin, Yueyang Ou et al.*
  - `2026-11-30`
  - A visual agent can decide which side of an object to push and which way it should turn, but it may misjudge where contact will actually carry the object. A learned world model predicts that motion, yet it is usually consulted only through an optimiser's cost, out of the agent's s…

- **[BECOS: Consolidating Session Evidence for Coding Teams](https://arxiv.org/abs/2611.40983v1)**
  - *Nikhil Kumar Jha, Amitoj Cheema*
  - `2026-11-30`
  - Developers inherit each other's code, but not the reasons behind it, which stay in past coding-agent sessions. BECOS (Bidirectional Episodic Consolidated Over Sessions) turns those sessions into claims, such as decisions, requirements and findings, each kept with who stated it, w…

- **[LiveCue: Your VLM Is Secretly a Proactive Streaming Assistant](https://arxiv.org/abs/2611.40933v1)**
  - *Yuandong Yang, Xiangyu Zeng, Yuhan Zhu et al.*
  - `2026-11-30`
  - Streaming video assistants must follow ongoing user tasks and decide whether, when, and what to report as events unfold. These requirements differ from the query-driven generation paradigm of conventional vision-language models (VLMs), and recent approaches increasingly develop t…

- **[Adversarial Procedural Modeling: Learning Programs for Building Interiors](https://arxiv.org/abs/2611.40922v1)**
  - *Fedor Rodionov, Christian Stippel, Michael Birsak et al.*
  - `2026-11-30`
  - We propose Adversarial Procedural Modeling (APM): a framework in which a Generator Agent uses a language-model backend to write and revise a reusable probabilistic program rather than construct each 3D scene through individual placement instructions. The generator runtime execute…

- **[Access Control for Agentic AI: From Permissions to Effects](https://arxiv.org/abs/2611.40914v2)**
  - *Feng Wei, Guojun Xiong*
  - `2026-11-30`
  - AI agents do not merely request access; they choose what to request. An agent's plan, not its user, determines the accesses, disclosures, and external effects for which authority is needed, and that plan is revised as the task unfolds. Sixty years of access-control design, from a…

- **[The Context Flywheel: Growing an Enterprise Security Brain from Its Own Investigations](https://arxiv.org/abs/2611.40842v1)**
  - *Boris Plotnikov, Ben Benhemo, Gal Engelberg et al.*
  - `2026-11-30`
  - Security agents increasingly investigate an organization through an enterprise security brain, a context layer: a shared model of its assets and their relationships, built in advance so agents do not reconstruct them from raw product data for each question. The brain can answer o…

- **[One Policy, Four Interception Points: Differential Testing of Agent Governance](https://arxiv.org/abs/2611.40820v1)**
  - *Animesh Shaw*
  - `2026-11-30`
  - Governance layers for AI agents decide, before an agent's action runs, whether it may run, and record why. They can sit at four interception points: inside the agent's process (through a software development kit, SDK), in front of a Model Context Protocol (MCP) server, on the net…

- **[MemRR: Benchmarking Cross-Modal Referential Reasoning in Long-Term Multimodal Memory](https://arxiv.org/abs/2611.40794v1)**
  - *Kaiyan Lei, Jiayi Wang, Yuxuan chen et al.*
  - `2026-11-30`
  - With the advancement of multimodal agents, existing benchmarks primarily focus on fact retrieval and aggregation, overlooking whether agents can maintain persistent associations among objects or events, and resolve evolving references across long-term interactions. To address thi…

- **[OPAL: Optimizing Proofs at Library Scale via Metric-Driven Coding Agents](https://arxiv.org/abs/2611.40707v2)**
  - *Chengwu Liu, Zijin Feng, Ye Yuan et al.*
  - `2026-11-30`
  - Driven by rapid progress in autoformalization and automated theorem proving, formal mathematics is scaling up: mathematicians, often with AI assistance, advance large formalization projects around Lean blueprints, which tightly link a LaTeX proof plan to the Lean codebase. As mat…

- **[When Instructions Change: Lifecycle-Aware State Tracking for Multi-turn Instruction Following](https://arxiv.org/abs/2611.40691v1)**
  - *Lin Yang*
  - `2026-11-30`
  - In long multi-turn interactions, instructions rarely stay fixed: users add, override and revoke constraints, declare local exceptions, make requirements conditional, and let others lapse when their scope ends. What a model should do at a given turn therefore depends on which inst…

- **[BTAE: Bottom-Up Traceable Agentic Engineering via Deterministic Knowledge Graphs and Four-Dimensional Epistemic Governance](https://arxiv.org/abs/2611.40640v1)**
  - *Zhengshuai Yang, Changyun Li*
  - `2026-11-30`
  - Autonomous coding agents accelerate localized patch synthesis, yet sustaining repository-level software evolution across multi-turn edits requires preserving verifiable links among specifications, architectural boundaries, source symbols, and test executions. Existing scaffolds c…

- **[Information Needs in Code Review: What Can an Agent's Trajectory Answer?](https://arxiv.org/abs/2611.40622v1)**
  - *Hannah Estes, Saba Khanmohammadi, Amirali Rayegan et al.*
  - `2026-11-30`
  - Coding agents open pull requests (PRs) at scale, and many are merged with minimal human review, yet people remain accountable for what gets merged. When review is skipped or left to agents, teams lose what PRs provide beyond defect detection: understanding, rationale, and knowled…

- **[StarCore: The Model that Dreams the Cybersecurity World](https://arxiv.org/abs/2611.40560v1)**
  - *StarCore Team, Tianyu Cui, Miao Chen et al.*
  - `2026-11-30`
  - We present StarCore, a next-generation world model designed to extend the world-model paradigm to cybersecurity. Building upon the capabilities of learning multimedia data in the system world, including code, commands, traffic, and agent traces, StarCore adopts the technique of s…

- **[PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation](https://arxiv.org/abs/2611.40526v1)**
  - *Hui Deng, Sicheng He, Jintao Li et al.*
  - `2026-11-30`
  - Large language models (LLMs) and agents can now generate CAD models from text descriptions and engineering drawings, making the assessment of their modeling capabilities increasingly important. Geometric similarity captures overall shape differences but reveals little about wheth…

- **[KVSeal: Serving Long-Context LLMs with Losslessly Compressed KV Caches](https://arxiv.org/abs/2611.40469v1)**
  - *Hangyu Liang, Zeyu Mi*
  - `2026-11-30`
  - Long context is what lets an LLM serve real workloads: a single request can carry an entire repository, a document collection, or a long agent trajectory. It also makes the KV Cache, rather than the model weights, the dominant serving cost, because the cache grows linearly with t…

- **[VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer](https://arxiv.org/abs/2611.40463v1)**
  - *Ziyang Song, Ran Zhang, Jinxu Xiang et al.*
  - `2026-11-30`
  - Instruction-based video motion editing provides an intuitive way to apply precise, language-guided modifications to human actions in a video while preserving the original appearance, scene, and unaffected motion. However, this task remains challenging due to the scarcity of paire…

- **[Need-Aware Multi-Objective Reinforcement Learning for Emotionally Intelligent LLM Agents](https://arxiv.org/abs/2611.40462v1)**
  - *Xiaohe Bo, Xueyang Feng, Rui Li et al.*
  - `2026-11-30`
  - In emotional support conversations, user needs are dynamic, shifting across turns between emotional soothing, cognitive guidance, and their combinations. Existing methods often optimize a single user-state objective, such as emotional relief or cognitive growth, making it difficu…

- **[PhysiOmniDuplex-Bench: A Benchmark for Embodied Interactive Agents in Real-World Physical Environments](https://arxiv.org/abs/2611.40424v1)**
  - *Kang Feng, Yi Wang, Jian Wang et al.*
  - `2026-11-30`
  - As embodied agents take on customer-facing roles in retail, food service, and reception, evaluating how reliably they interact in shared physical environments becomes a practical requirement for real-world applications. The evidence needed to interpret a request is distributed ac…

- **[BiArbiter: Anchored One-Pass Bidirectional Multimodal Scoring for Unified Routing, Verification, and Decision-Making](https://arxiv.org/abs/2611.40421v1)**
  - *Haoyue Peng, Yuan Liu, Fanliang Hu et al.*
  - `2026-11-30`
  - Knowledge-based pipelines rely on four coupled decision primitives--checker routing, candidate ranking, trajectory verification, and multimodal choice. Current systems either deploy fragmented specialists or invoke generative chain-of-thought judges with multi-second latency and…

- **[Planning Ahead Under Rate Limits: Rolling-Horizon CP-SAT Scheduling for Heterogeneous LLM Agent Fleets](https://arxiv.org/abs/2611.40366v1)**
  - *Pouria Mortezaagha, Arya Rahgozar*
  - `2026-11-30`
  - Multi-step LLM workflows increasingly mix models from several providers. Each model has its own skills, price, speed, context window and reliability, and providers cap the tokens and requests a client may send per minute. Deciding which model runs each task and when is therefore…

- **[Scaffold, Fill, Verify: An Industrial Experience Report on Agentic Generation of Integration Pipelines](https://arxiv.org/abs/2611.40322v1)**
  - *Luciano Lucindo Chaves, Renan Novais, Pablo Calvache*
  - `2026-11-30`
  - A common design for agentic generators of executable artifacts lets one agent write the whole artifact and then loop over validation, testing and repair. We report on replacing that design in the production pipeline builder of an enterprise integration platform, whose pipelines a…

- **[ANTIDOTE: A Defense Harness for Retrieval Diversification and Evidence Consolidation in Agentic Recommender Systems](https://arxiv.org/abs/2611.40294v1)**
  - *Hongru Hou, Denghui Geng, Jinhui Huang et al.*
  - `2026-11-30`
  - Agentic recommender systems operate as proxies to bridge users with platforms. They receive requests and construct recommendations by actively querying external tools to retrieve candidates and gather evidence for reranking. However, reliance on externally retrieved candidates an…

- **[Guessing Without Momentum: A Language Model States the Rules but Skips the Test](https://arxiv.org/abs/2611.40259v1)**
  - *Andrei Aioanei, Jens Lehmann, Sahar Vahdati*
  - `2026-11-30`
  - A language-model agent can reach a goal in an unfamiliar environment while its account of the rules remains inadequate for later levels. We study this gap with a quantised Qwen3.8-Flash-Next model in ARC-AGI-3, an interactive benchmark whose rules and goals must be discovered thr…

- **[Nothing Is Harder Than Nothing, Until You Write It Down: Absence Conventions in Stateful Tool Use](https://arxiv.org/abs/2611.41768v1)**
  - *Marek Šuppa, Jaroslav Kopčan*
  - `2026-11-30`
  - When a tool updates a record, leaving a field out can keep it unchanged or reset it to a default. LeaveItOutBench tests how large language models (LLMs) handle omitted fields, empty or falsy values, explicit null and values that match the default in stateful function calling. Eac…

- **[T-Lens: Explainable Tool-Call Withholding Beyond Uncertainty](https://arxiv.org/abs/2611.41747v1)**
  - *Carlo Malagnino, Xiaoyu Liang, Aliai Eusebi et al.*
  - `2026-11-30`
  - Large language models (LLMs) increasingly act through tools, enabling them to retrieve information and interact with external systems. Reliable tool use requires LLMs to recognize when none of the available tools can serve a request, yet models often make calls even in such situa…

- **[ProactiveAudioBench: Evaluating Condition-Driven Responses in Audio Streams](https://arxiv.org/abs/2611.41621v1)**
  - *Meng Gao, Yunfei Chu, Yifan Yang et al.*
  - `2026-11-30`
  - As multimodal models advance from offline understanding to real-time interaction, audio assistants must continuously monitor user-specified targets and respond proactively when the requested conditions are met. Existing evaluations, however, do not systematically cover the divers…


## Harness  (128)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…


### NeurIPS

- **[Predicting LLM Benchmark Performance from Few Labels: LLM-Rated Item Difficulty and Hierarchical Shrinkage for Cold-Start Evaluation](https://arxiv.org/abs/2612.00540v1)**
  - *Het Patel, Suki Wang, Dawon Ahn et al.*
  - **NeurIPS** · `2026-11-30`
  - We describe an entry to the NeurIPS 2026 Predictive AI Evaluation Competition, which asks for the probability that an AI system answers a benchmark item correctly, given the system's and the item's attributes and up to 31 outcomes revealed at test time from a benchmark never seen…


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

- **[R-Bench: Graduate-level Multi-disciplinary Benchmarks for LLM & MLLM Complex Reasoning Evaluation](https://arxiv.org/abs/2505.02018)**
  - *Meng-Hao Guo, Jia-Jun Xu, Yi Zhang et al.*
  - **ICML 2025** · `2025-05-04`
  - Reasoning stands as a cornerstone of intelligence, enabling the synthesis of existing knowledge to solve complex problems. Despite remarkable progress, existing reasoning benchmarks often fail to rigorously evaluate the nuanced reasoning capabilities required for complex, real-wo…


### ICLR

- **[RefineBench: Evaluating Refinement Capability of Language Models via Checklists](https://arxiv.org/abs/2511.22173)**
  - *Young-Jun Lee, Seungone Kim, Byung-Kwan Lee et al.*
  - **ICLR 2025** · `2025-11-27`
  - Can language models (LMs) self-refine their own responses? This question is increasingly relevant as a wide range of real-world user interactions involve refinement requests. However, prior studies have largely tested LMs'refinement abilities on verifiable tasks such as competiti…

- **[Towards Reliable Benchmarking: A Contamination Free, Controllable Evaluation Framework for Multi-step LLM Function Calling](https://arxiv.org/abs/2509.26553)**
  - *Seiji Maekawa, Jackson Hassell, Pouya Pezeshkpour et al.*
  - **ICLR 2025** · `2025-09-30`
  - Existing benchmarks for tool-augmented language models (TaLMs) lack fine-grained control over task difficulty and remain vulnerable to data contamination. We present FuncBenchGen, a unified, contamination-free framework that evaluates TaLMs by generating synthetic multi-step tool…


### KDD

- **[Agent-Diff: Benchmarking LLM Agents on Enterprise API Tasks via Code Execution with State-Diff-Based Evaluation](https://arxiv.org/abs/2602.11224)**
  - *Hubert M. Pysklo, Artem Zhuravel, Patrick Watson*
  - **KDD 2026** · `2026-02-11`
  - We present Agent-Diff, a novel benchmarking framework for evaluating agentic Large Language Models (LLMs) on real-world productivity software API tasks via code execution. Agentic LLM performance varies due to differences in models, external tool access, prompt structures, and ag…


### ACL

- **[Agent Control as Code: A Declarative Specification for Cross-Plane Agent Governance](https://arxiv.org/abs/2612.03493v1)**
  - *Jun He, Deying Yu*
  - **ACL** · `2026-12-02`
  - Autonomous AI systems often scatter operational rules across reasoning harnesses, authorization gateways, coordination services, and execution targets. This normative fragmentation breaks cross-plane alignment, causing authority drift (admitting unauthorized actions) or discretio…

- **[PQCImplement-Bench: Evaluating LLMs on Implementing NIST Post-Quantum Standards in Production Cryptographic Libraries](https://arxiv.org/abs/2612.03088v1)**
  - *Souhardya Saha Dip, Moshood A. Fakorede, A. B. Siddique et al.*
  - **ACL** · `2026-12-02`
  - A large-scale quantum computer would break the public-key cryptography that protects today's communications, and NIST has standardized ML-KEM, ML-DSA, and SLH-DSA (FIPS 203-205) as replacements that cryptographic libraries must implement. It remains unexplored whether coding agen…

- **[WASD: Writing Agents Steer Dreams](https://arxiv.org/abs/2612.02446v1)**
  - *Xi Lin, Zhixu Li, Wenqian Zhang et al.*
  - **ACL** · `2026-12-01`
  - General-purpose agents offer strong spatial and task reasoning but are too slow for closed-loop control; robotic foundation models (RFMs) act at the control rate but struggle in out-of-distribution states. Combining them is a natural choice but requires a lightweight interface fo…

- **[Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem](https://arxiv.org/abs/2612.02356v1)**
  - *Jiashi Lin, Jianghan Shen, Chenyu Wang et al.*
  - **ACL** · `2026-12-01`
  - Artificial intelligence (AI) co-scientists and co-clinicians are rapidly advancing across biomedical research and clinical care. However, scaling such agents to diverse medical tasks is hindered by manual harness configuration across domain resources and runtime controls. Here we…

- **[AutoMedEval: Harnessing Language Models for Automatic Medical Capability Evaluation](https://arxiv.org/abs/2505.11887)**
  - *Xiechi Zhang, Zetian Ouyang, Lin-Lin Wang et al.*
  - **ACL 2025** · `2025-05-17`
  - With the proliferation of large language models (LLMs) in the medical domain, there is increasing demand for improved evaluation techniques to assess their capabilities. However, traditional metrics like F1 and ROUGE, which rely on token overlaps to measure quality, significantly…

- **[ChartEdit: How Far Are MLLMs From Automating Chart Analysis? Evaluating MLLMs' Capability via Chart Editing](https://arxiv.org/abs/2505.11935)**
  - *Xuanle Zhao, Xue-Xin Liu, Haoyue Yang et al.*
  - **ACL 2025** · `2025-05-17`
  - Although multimodal large language models (MLLMs) show promise in generating chart rendering code, editing charts via code presents a greater challenge. This task demands MLLMs to integrate chart understanding and reasoning capacities, which are labor-intensive. While many MLLMs…

- **[DocAgent: A Multi-Agent System for Automated Code Documentation Generation](https://arxiv.org/abs/2504.08725)**
  - *Dayu Yang, Antoine Simoulin, Xin Qian et al.*
  - **ACL 2025** · `2025-04-11`
  - High-quality code documentation is crucial for software development especially in the era of AI. However, generating it automatically using Large Language Models (LLMs) remains challenging, as existing approaches often produce incomplete, unhelpful, or factually incorrect outputs…

- **[MultiChallenge: A Realistic Multi-Turn Conversation Evaluation Benchmark Challenging to Frontier LLMs](https://arxiv.org/abs/2501.17399)**
  - *Kaustubh Deshpande, Ved Sirdeshmukh, Johannes Mols et al.*
  - **ACL 2025** · `2025-01-29`
  - We present MultiChallenge, a pioneering benchmark evaluating large language models (LLMs) on conducting multi-turn conversations with human users, a crucial yet underexamined capability for their applications. MultiChallenge identifies four categories of challenges in multi-turn…


### EMNLP

- **[MobileDreamer: Generative Sketch World Model for GUI Agent](https://arxiv.org/abs/2601.04035)**
  - *Yi-Lin Cao, Yu-Feng Zhong, Zhi-Xiong Zeng et al.*
  - **EMNLP 2026** · `2026-01-07`
  - Mobile GUI agents have shown strong potential in real-world automation and practical applications. However, most existing agents remain reactive, making decisions mainly from current screen, which limits their performance on long-horizon tasks. Building a world model from repeate…

- **[CompassVerifier: A Unified and Robust Verifier for LLMs Evaluation and Outcome Reward](https://arxiv.org/abs/2508.03686)**
  - *Shudong Liu, Hongwei Liu, Jun-Nan Liu et al.*
  - **EMNLP 2025** · `2025-08-05`
  - Answer verification is crucial not only for evaluating large language models (LLMs) by matching their unstructured outputs against standard answers, but also serves as the reward model to guide LLM optimization. Most evaluation frameworks rely on regularized matching or employ ge…

- **[Understanding GUI Agent Localization Biases through Logit Sharpness](https://arxiv.org/abs/2506.15425)**
  - *Xing-Jian Tao, Yi-Wei Wang, Yu-Jun Cai et al.*
  - **EMNLP 2025** · `2025-06-18`
  - Multimodal large language models (MLLMs) have enabled GUI agents to interact with operating systems by grounding language into spatial actions. Despite their promising performance, these models frequently exhibit hallucinations-systematic localization errors that compromise relia…


### Other / arXiv

- **[MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution](https://arxiv.org/abs/2611.36706)**
  - *Litong Liu, Tianxin Wei, Yuanchen Bei et al.*
  - 🤗 Featured · `2026-11-26`

- **[SpatialDarwin: Harness Evolution for Spatial Reasoning](https://arxiv.org/abs/2612.04338)**
  - *Shwetha Ram, Fabian Caba Heilbron, Pankaj Nathani*
  - 🤗 · `2026-12-02`
  - Spatial reasoning remains challenging for frontier vision-language models (VLMs). Recent hand-designed harnesses substantially improve spatial reasoning, suggesting that much of the gap is procedural, not perceptual: the model often sees the right evidence but combines it wrongly…

- **[LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.03355v1)**
  - *Yicheng Tao, Yitian Wang, Haotian Liu et al.*
  - `2026-12-02`
  - While latent communication allows agents built on large language models to exchange hidden states or key-value caches instead of decoded text, its advantage over single-model inference and text communication remains unclear. Although existing studies report accuracy gains and spe…

- **[DISSENT: Breaking False Consensus in Multi-Agent Debate via Evidence-Grounded Adaptive Control](https://arxiv.org/abs/2612.03780v1)**
  - *Chuyi Kong, Wenya Xie, Yiming Wu et al.*
  - `2026-12-02`
  - Autonomous multi-agent debate offers a scalable way to harness the interplay between collective and individual intelligence, however, its effectiveness mainly relies on when to terminate. Existing fixed-round, judge-based, and consensus-based methods overlook problem difficulty,…

- **[Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts](https://arxiv.org/abs/2612.03504v1)**
  - *Xuanwei Hu, Ziyin Qiu, Hanjun Wang et al.*
  - `2026-12-02`
  - Solving complex tasks with multiple agents requires orchestration that explicitly specifies how agents interact and can be revised in response to execution feedback. Predefined workflows organize agent collaboration through explicit but fixed coordination rules, while runtime del…

- **[Generalist Terminal-Use Agents for Event Extraction in Aviation Accident Investigations](https://arxiv.org/abs/2612.04222v1)**
  - *Jaya Adithya Pavuluri, Ming Shen, Ben Zhou*
  - `2026-12-02`
  - Generalist terminal-use agents can operate over heterogeneous aviation investigation evidence, but converting that evidence into standardized safety codes remains difficult. We evaluate two model backbones across three harnesses on 134 NTSB cases, requiring agents to produce occu…

- **[CareHarness: A Biopsychosocial Clinical Reasoning Harness for Longitudinal Healthcare Agents](https://arxiv.org/abs/2612.03330v1)**
  - *Rui Sheng, Yangliduo Lai, Yanjie Zhang et al.*
  - `2026-12-02`
  - Personal healthcare agents aim to support the same individual across repeated interactions, making the ability to analyze longitudinal health records central to reliable assistance. Although agent harnesses have improved how models use external information and tools in multiple s…

- **[HealthRouter: Routing Each Image to the Right Collection of Expert Models](https://arxiv.org/abs/2612.03678v1)**
  - *Hamza Jasim, Zangir Iklassov, Yutong Xie et al.*
  - `2026-12-02`
  - Medical imaging offers dozens of generic, biomedical and specialist foundation models, and no single one is best on every modality, task or image. Existing routers pick one model per domain, or mix every expert through one fixed gate. We introduce HealthRouter, a router that deci…

- **[Beyond Averaging Metrics: Patient-specific and Spatially Localised Evaluation of Synthetic MRI for Suspected Cauda Equina Syndrome](https://arxiv.org/abs/2612.04091v1)**
  - *Paul Banahan, Prateek Mathur, Molly Godson Treacy et al.*
  - `2026-12-02`
  - Synthetic MRI generated from CT has potential value in emergency spine imaging, where MRI access may be delayed or constrained. However, evaluation of CT-to-MRI translation commonly relies on cohort-level quantitative metrics and aggregate reader scores, which may obscure clinica…

- **[Web-to-Table: A Comparison of RAG Pipelines for Web-based Table Completion](https://arxiv.org/abs/2612.03623v1)**
  - *Thu-Huong Vu, Christian Bizer*
  - `2026-12-02`
  - Tables that describe entities by their attributes are a common way to collect and compare information, but the values needed to fill such tables are often spread over web pages that differ in format, recency and reliability. Retrieval-augmented generation (RAG) can fill table cel…

- **[Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context](https://arxiv.org/abs/2612.02844v1)**
  - *Roya Pakzad, Daniel Nissani, Lauren Mushro et al.*
  - `2026-12-01`
  - LLMs are regularly evaluated on static benchmarks or within evaluation harnesses that give them agentic capabilities. However, these evaluation methodologies try to be as context agnostic as possible. Due to this, the results of those benchmarks do not necessarily transfer over t…

- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442v1)**
  - *Zezi Zeng, Yuke Zhao, Muzhao Tian et al.*
  - `2026-12-01`
  - The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to appro…

- **[Proceeding After Seeing: When Coding Agents Act on Users' False Claims About the Code](https://arxiv.org/abs/2612.01056v1)**
  - *Yi Sun*
  - `2026-12-01`
  - When coding agents explain options and let the user choose, users answer with reasons that are beliefs about the code. If a belief is false, the agent should say so before acting, a move conversation analysts call third-position repair. Existing benchmarks score the patch or agre…

- **[PARSEC: An Agentic Harness for Air Traffic Control](https://arxiv.org/abs/2612.00879v1)**
  - *Arsyi Aziz, Seokbin Yoon, Alex Zongo et al.*
  - `2026-12-01`
  - We envision automated air traffic control as a system of complementary components that together enable aircraft to safely navigate and coordinate through shared airspace. In this submission to the 2026 BlueSky Gym competition, we present a preliminary design for such a system and…

- **[Can Coding-Agent Leaderboards Tell Whether a Harness Advantage Is Model-Specific? An Audit of Terminal-Bench and SWE-bench](https://arxiv.org/abs/2612.00693v1)**
  - *Yuanyuan Tan, Yingxin Jia, Youwen Zhu et al.*
  - `2026-12-01`
  - Does a coding-agent harness help one model more than another? The answer is a difference of differences: two models, each run under two harnesses, with comparable runs in all four cells. We audit two public leaderboards and find that their public records cannot certify this compa…

- **[EvidenceTree: An Auditable Confirmation Harness for Adaptive Scientific Agents](https://arxiv.org/abs/2612.02770v1)**
  - *Pierre-Luc Bacon, Vincent Taboga, Jean-Maxime Larouche*
  - `2026-12-01`
  - Agentic discovery systems choose experiments and revise hypotheses, making it difficult to tell whether a claim was tested on evidence that influenced its formulation. While e-processes allow sequential testing, optional stopping, replication, and online claims, their guarantees…

- **[Beyond Binary Benchmarks: Telemetry-Grounded Evaluation of On-Device Computer-Using Agents](https://arxiv.org/abs/2612.02758v1)**
  - *Samreen Anjum, Muhammad Saad, Ibrahim AbuAlhaol et al.*
  - `2026-12-01`
  - Small Language Models (SLMs) are a natural component for on-device Computer-Using Agents (CUAs), keeping data local, working offline, and avoiding per-token cloud costs. Standard pass/fail benchmarks, measured on datacenter GPUs, say little about whether such agents can actually…

- **[Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents](https://arxiv.org/abs/2612.02456v1)**
  - *John Lau, Ziheng Tan, Chenyu Lu et al.*
  - `2026-12-01`
  - Agentic search enables agents to discover relevant sources and acquire evidence to support reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench, c…

- **[WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents](https://arxiv.org/abs/2612.02298v1)**
  - *Chenting Xu, Chuang Peng, Zilin Guo et al.*
  - `2026-12-01`
  - Long-horizon browser tasks require agents to gather live evidence across websites, carry intermediate values across steps, and synthesize structured artifacts. However, agents may rely on parametric knowledge rather than page content, thus producing plausible yet unsupported resu…

- **[SwayBench: A Two-Way Benchmark for Sycophancy Across Multi-Turn Conversations](https://arxiv.org/abs/2612.02296v1)**
  - *Tanish Taneja, Ritvik Rastogi, Anshuman Mishra et al.*
  - `2026-12-01`
  - Assistants often drop a correct answer when a user pushes back, but a model that never changes its mind ignores users who are right. We present SwayBench, a benchmark for answer sycophancy under multi-turn pressure, with 1,000 items across seven answer types, from multiple choice…

- **[VideoCoEvo: Co-Evolving Diagnostic Policies and Solver Harnesses for Long-Video Understanding](https://arxiv.org/abs/2612.01732v1)**
  - *Yuelin Zhang, Li Zhao, ShuaiHang Sun et al.*
  - `2026-12-01`
  - Long-video question answering often requires locating relevant events and connecting information across video segments. An agent can make mistakes when searching for, retaining, or interpreting that information. As the execution harness improves, the causes of the remaining error…

- **[From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents](https://arxiv.org/abs/2612.01715v1)**
  - *Penghao Jiang, Jiayi Li, Jiaojiao Jiang et al.*
  - `2026-12-01`
  - Reusable skills extend large language model agents with procedural instructions, code, and task-specific knowledge. Yet availability does not ensure utility. In realistic agent harnesses, an agent must discover a skill, interpret it, and translate its guidance into verifier-compl…

- **[Self-Context: Graph-Based Context Self-Management for Long-Horizon Agents](https://arxiv.org/abs/2612.01681v1)**
  - *Ziheng Wang, Chengyi Yang, Renxu Bao et al.*
  - `2026-12-01`
  - Effective context management is essential for long-horizon agents because context is a finite resource, and context windows of any size remain subject to context pollution and information relevance concerns. However, existing approaches assume that keeping critical findings in th…

- **[VeriScope: Measuring Verification-Ready Verilog Artifacts](https://arxiv.org/abs/2612.01356v1)**
  - *Wei Zhang, Jian Yang, Jiajun Wu et al.*
  - `2026-12-01`
  - Large language models (LLMs) are increasingly used in hardware-oriented coding workflows, yet open resources for evaluating first-pass RTL beyond execution remain limited. We present VeriScope, an open benchmark and evaluation suite of 568 problems spanning basic combinational ga…

- **[HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?](https://arxiv.org/abs/2612.01122v1)**
  - *Yuxin Chen, Zhengzhou Cai, Yi Zhang et al.*
  - `2026-12-01`
  - Large language models are increasingly deployed as general-purpose assistants to fulfill everyday user requests across applications and services. As their performance on individual tasks improves, a central question is whether agents can reliably complete entire everyday projects…

- **[VeriPower: A Spiral Approach to Agentic Chip Design and Verification](https://arxiv.org/abs/2612.01084v1)**
  - *Haocheng Ma, Guanyuan Chen, Yier Jin*
  - `2026-12-01`
  - We introduce VeriPower, a chip front-end development method for coding agents, implemented as a plugin for general-purpose agent harnesses. Based on a formal model and analysis of chip front-end development, VeriPower takes a spiral approach in which design and checking evolve to…

- **[Beyond Reweighting: Architectural Post-Training for Reasoning LLMs](https://arxiv.org/abs/2612.02014v1)**
  - *BoHao Chen*
  - `2026-12-01`
  - Adaptation of reasoning language models is dominated by data-driven post-training: parameter reweighting tunes the values of existing parameters and harness adaptation tunes the surrounding scaffold, but neither changes what the model computes. We propose Architectural Post-Train…

- **[MiguMusic V1.0: Full-Song Generation and Rearrangement via Dual-Codebook Modeling and Cascaded Acoustic Refinement](https://arxiv.org/abs/2612.01638v1)**
  - *Zongcai Du, Guilin Deng, Siyu Yang et al.*
  - `2026-12-01`
  - Full-song generation from lyrics and style descriptions requires audio tokens that are predictable over long sequences yet retain enough acoustic detail for high-fidelity stereo synthesis. To meet both requirements, we introduce the Dual-Objective Music Tokenizer (DoMT), a dual-c…

- **[Where Greedy Evaluation Noise Comes From: Request Order, Compile Cache, Device, and Server State in vLLM on Blackwell GPUs](https://arxiv.org/abs/2612.01085v1)**
  - *Stephen J. Ronan MD*
  - `2026-12-01`
  - Temperature-zero ("greedy") evaluation is widely treated as repeatable. We report two studies of Qwen3 models served by vLLM on NVIDIA Blackwell GPUs. In an exploratory protocol validation (Qwen3-1.7B, HTTP server, GB300), an identical greedy rerun in the same server process repr…

- **[Lattice: From Tabular Foundation Models to General-Purpose Predictive Systems](https://arxiv.org/abs/2612.02229v1)**
  - *Si-Yang Liu, Hao-Run Cai, Yi-Chen Zhu et al.*
  - `2026-12-01`
  - Large-scale pretraining has enabled foundation models to acquire transferable generative capabilities. Complementing content generation, prediction aims to infer unknown outcomes from observed data and constitutes a fundamental capability of intelligent systems. We present Lattic…

- **[CUMath: A Benchmark for Evaluating LLM Step-by-Step Reasoning in Undergraduate Mathematics](https://arxiv.org/abs/2612.02761v1)**
  - *Quyen Tran, Hieu Tran, Sutthirut Charoenphon et al.*
  - `2026-12-01`
  - Mathematical reasoning has been playing a crucial role in assessing the capabilities of Large Language Models (LLMs). Recent findings show that LLMs perform well in deriving the correct answers from inaccurate reasoning steps. This suggests that solution annotations in existing d…

- **[Explaining Knowledge Utilization in Heterogeneous GNNs for 3D Semantic Scene Graphs](https://arxiv.org/abs/2612.01472v1)**
  - *Tim Stelzner, Marian Renz, Felix Igelbrink et al.*
  - `2026-12-01`
  - 3D Semantic Scene Graphs (3DSSGs) are an essential representation for embodied AI, effectively modeling environments by combining geometry, semantics, and relational information. Such 3DSSGs can be inferred using specialized heterogeneous Graph Neural Networks (Heterogeneous GNNs…

- **[Human-Centered Evaluation of Large Language Models: Multi-Problem Reasoning, Writing Competence, and Visual Referential Communication](https://arxiv.org/abs/2612.01089v1)**
  - *Zhengxiang Wang*
  - `2026-12-01`
  - Evaluation is essential to understanding the capabilities and limitations of large language models (LLMs) and their multimodal variants. This dissertation advances human-centered evaluation through six studies of everyday yet foundational capabilities in human language use.   Par…

- **[Generative Curation Yields Bigger and Better Data for Pretraining LLMs](https://arxiv.org/abs/2612.02061v1)**
  - *Michael J. Ryan, William Held, Suhas Kotha et al.*
  - `2026-12-01`
  - Modern large language models (LLMs) are pretrained largely on data curated from the internet. Because of the web's vast scale, pretraining relies on inexpensive curation: heuristic rules and classifiers to extract text from HTML and filter documents. We introduce Generative Curat…

- **[AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks](https://arxiv.org/abs/2611.41434v1)**
  - *Dongrui Liu, Qingyu Liu, Tianyi Zhou et al.*
  - `2026-11-30`
  - Recent large language model (LLM) agents exhibit promising capabilities on complex long-horizon tasks yet introduce more challenging and covert safety risks. In this work, we propose an efficient framework for characterizing, evaluating, and mitigating these risks in long-horizon…

- **[Eureka: Lean Proofs as a Public Research Service](https://arxiv.org/abs/2611.41292v1)**
  - *Debargha Ganguly, Vikash Singh, Wei Zhang et al.*
  - `2026-11-30`
  - Eureka is a public service that completes proofs in Lean. It runs an open-weight model, DeepSeek-V4.1-Flash, with no task-specific training, on research computing at the Texas Advanced Computing Center (TACC). A proof is returned after an independent checker confirms that the use…

- **[Where Should the Supervisor of an LLM Agent Sit?](https://arxiv.org/abs/2612.00080v1)**
  - *Veysel Alevcan, Paolo Calciati, Nuno Mateus-Coelho et al.*
  - `2026-11-30`
  - Tool-using LLM agents read untrusted documents and web pages; instructions hidden there can make them leak credentials, change payment details or alter facts. A common response is a supervisor that checks actions, yet where it sits and what its blocks cost are rarely measured. On…

- **[CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning](https://arxiv.org/abs/2611.40817v2)**
  - *Qize Yu, Hanzhen Zhang, Yue Chen et al.*
  - `2026-11-30`
  - Representations matter. Frontier LLMs increasingly solve complex tasks by writing and executing code, raising the question of how visual inputs can be represented in the same medium. Reconstructing images and videos as executable programs makes appearance, geometry, and temporal…

- **[Orchestration reliability and failure modes of tool-using LLM agents for manufacturing decision support](https://arxiv.org/abs/2611.41691v1)**
  - *Olabode Ajenifujah, Zhiqiao Dong, Baris Erol et al.*
  - `2026-11-30`
  - Large language model (LLM) agents that call external tools are increasingly proposed for manufacturing decision support, yet little is known about how reliably they orchestrate an existing monitoring pipeline, how they fail, and what they cost. We present a process-agnostic evalu…

- **[No Reset: Evaluating and Training Persistent Agents on Task Sequences](https://arxiv.org/abs/2611.41417v1)**
  - *Romain Froger, Matteo Bettini, Théophile Laurent et al.*
  - `2026-11-30`
  - AI agents are typically evaluated one task at a time, yet deployed agents work through task after task in persistent sessions where conversation history, memory, and files carry over. We build sequential versions of GAIA2 and SWE-Bench Pro in which agents solve up to 40 tasks in…

- **[SheetCraft: Fine-Tuning Code Agents for Execution-Guided Spreadsheet Reasoning and Construction](https://arxiv.org/abs/2611.40353v1)**
  - *Zuowei Zhang, Xiaotian Li, Siyuan Li et al.*
  - `2026-11-30`
  - Spreadsheets are a common interface for operational data management, but building realistic spreadsheet artifacts requires coordinated edits across tables, fields, formulas, views, dashboards, workflows, and permissions. We study this problem as an execution-guided code-agent tas…

- **[BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics](https://arxiv.org/abs/2611.41288v1)**
  - *Sophia Y. Liu, Xiang Li*
  - `2026-11-30`
  - Objective: To build a traceable multi-agent platform for breast-cancer liquid-biopsy research that supports biomarker discovery, evidence-grounded interpretation, controlled execution, and measured self-improvement of its own workflow.   Methods: Biomarker-discovery agents coordi…

- **[MExAS: Measuring Exhaustive Agentic Search](https://arxiv.org/abs/2611.41869v1)**
  - *Lyuxin David Zhang, Dan Roth, Tomer Wolfson*
  - `2026-11-30`
  - Language model-powered agents have become a popular approach to querying document corpora, providing users with easy access to vast amounts of data. However, prior work on agentic search has largely overlooked the problem of exhaustive search: identifying every relevant answer wi…

- **[A Self-Hosted, Time-Budgeted Agent for Lean Proof Refactoring with an Open-Weight Model](https://arxiv.org/abs/2611.41820v1)**
  - *Ke Zhang, Pengzhen Lin, Zhouxing Shi et al.*
  - `2026-11-30`
  - We describe our open-track entry in the Lean Refactor Arena, a general LLM agent harness for formal theorem proving and proof refactoring rather than a trained model: it applies to any Lean 4 proof (including Mathlib-based projects), and its prompts contain no proof techniques or…

- **[The second half of harness design: from agents to Bots](https://arxiv.org/abs/2611.41723v1)**
  - *Zehua Zeng, Mengchen Wang, Yuesong Chérie Ding et al.*
  - `2026-11-30`
  - The second half of harness design is moving AI from agents organized around tasks to Bots that keep taking part in work across tasks. Bots are able to actively accumulate and correct past experience, adjust goals within their authorization, and build long-term collaborative relat…

- **[Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World](https://arxiv.org/abs/2611.41695v1)**
  - *Runyu Chen, Peiwei Lin, Gaohui Liang et al.*
  - `2026-11-30`
  - Understanding a physical scene from streaming egocentric video requires following how objects are handled, moved, and related to one another while the observer moves, often after the relevant objects have left view. Past observations may remain accurate records yet no longer desc…

- **[LiveCue: Your VLM Is Secretly a Proactive Streaming Assistant](https://arxiv.org/abs/2611.40933v1)**
  - *Yuandong Yang, Xiangyu Zeng, Yuhan Zhu et al.*
  - `2026-11-30`
  - Streaming video assistants must follow ongoing user tasks and decide whether, when, and what to report as events unfold. These requirements differ from the query-driven generation paradigm of conventional vision-language models (VLMs), and recent approaches increasingly develop t…

- **[OPAL: Optimizing Proofs at Library Scale via Metric-Driven Coding Agents](https://arxiv.org/abs/2611.40707v2)**
  - *Chengwu Liu, Zijin Feng, Ye Yuan et al.*
  - `2026-11-30`
  - Driven by rapid progress in autoformalization and automated theorem proving, formal mathematics is scaling up: mathematicians, often with AI assistance, advance large formalization projects around Lean blueprints, which tightly link a LaTeX proof plan to the Lean codebase. As mat…

- **[PySWBench: A Native CAD Generation Benchmark with Agentic Evaluation](https://arxiv.org/abs/2611.40526v1)**
  - *Hui Deng, Sicheng He, Jintao Li et al.*
  - `2026-11-30`
  - Large language models (LLMs) and agents can now generate CAD models from text descriptions and engineering drawings, making the assessment of their modeling capabilities increasingly important. Geometric similarity captures overall shape differences but reveals little about wheth…

- **[ANTIDOTE: A Defense Harness for Retrieval Diversification and Evidence Consolidation in Agentic Recommender Systems](https://arxiv.org/abs/2611.40294v1)**
  - *Hongru Hou, Denghui Geng, Jinhui Huang et al.*
  - `2026-11-30`
  - Agentic recommender systems operate as proxies to bridge users with platforms. They receive requests and construct recommendations by actively querying external tools to retrieve candidates and gather evidence for reranking. However, reliance on externally retrieved candidates an…

- **[A rigid-body motion reduction technique to improve the convergence of the physics-informed neural networks in solid mechanics](https://arxiv.org/abs/2611.40600v1)**
  - *Alireza Sadeghirad, Ali Vaziri*
  - `2026-11-30`
  - This work presents a novel approach to enhance the convergence of physics-informed neural networks (PINNs) for solid mechanics problems by utilizing a rigid-body motion reduction (RBMR) technique. Although known to harness the physical laws into machine learning models, PINNs fre…

- **[Fact-Checking Evaluation Must be Ambiguity-Aware](https://arxiv.org/abs/2612.00503v1)**
  - *Sukanya Krishna, Dorsaf Sallami, Maimuna S. Majumder et al.*
  - `2026-11-30`
  - Current fact-checking benchmarks evaluate systems as if every claim has a single correct label, even when the claim is vague, underspecified, or supported by conflicting evidence. Our position is that this practice is not merely incomplete but actively misleading. It rewards syst…

- **[SLED: Evaluating LLMs as Answerers and Judges for Low-Resource Domain-Specific Legal QAs](https://arxiv.org/abs/2612.00337v1)**
  - *Osamah Abduljalil, Hessah Alfurih, Waad Alhoshan*
  - `2026-11-30`
  - Problem: Systematic evaluation frameworks for LLM-based legal question answering (QA) remain underdeveloped, especially in low-resource, non-English domains. Expert validation is costly, LLM judge reliability and self-preference bias remain uncertain, and public benchmarks risk t…

- **[ProactiveAudioBench: Evaluating Condition-Driven Responses in Audio Streams](https://arxiv.org/abs/2611.41621v1)**
  - *Meng Gao, Yunfei Chu, Yifan Yang et al.*
  - `2026-11-30`
  - As multimodal models advance from offline understanding to real-time interaction, audio assistants must continuously monitor user-specified targets and respond proactively when the requested conditions are met. Existing evaluations, however, do not systematically cover the divers…

- **[RoboGrade: Measuring Robotic Execution Quality Beyond Binary Success](https://arxiv.org/abs/2611.40931v1)**
  - *Zaruhi Navasardyan, Tatul Danielyan, Mark Hamazaspyan et al.*
  - `2026-11-30`
  - Evaluating robotic manipulation solely through binary task success overlooks substantial differences in execution quality. Executions with identical outcomes may differ in intermediate progress, harmful events, retry attempts, and recoverability. These distinctions are particular…

- **[Accelerating Inference in Diffusion and Flow-Matching Models: A Cross-Task Survey from Sampling to System Execution](https://arxiv.org/abs/2611.40667v1)**
  - *Huanlin Gao, Yantao Li, Shuting Liu et al.*
  - `2026-11-30`
  - Diffusion and flow-matching models generate images, video, audio, 3D content, world models, and text, but iterative inference is costly. Fewer model evaluations or sparser attention often yield smaller end-to-end gains than their computational savings suggest, and methods that wo…


## Finance  (198)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…

- **[Can We Trust AI Benchmarks? An Interdisciplinary Review of Current Issues in AI Evaluation](https://arxiv.org/abs/2502.06559)**
  - *Maria Eriksson, Erasmo Purificato, A. Noroozian et al.*
  - **AAAI 2025** · `2025-02-10`
  - Quantitative Artificial Intelligence (AI) Benchmarks have
emerged as fundamental tools for evaluating the
performance, capability, and safety of AI models and
systems. Currently, they shape the direction of AI
development and are playing an increasingly prominent role
in regulato…

- **[CoDe: Communication Delay-Tolerant Multi-Agent Collaboration via Dual Alignment of Intent and Timeliness](https://arxiv.org/abs/2501.05207)**
  - *Shou-Cheng Song, You-Fang Lin, Sheng Han et al.*
  - **AAAI 2025** · `2025-01-09`
  - Communication has been widely employed to enhance multi-agent collaboration. Previous research has typically assumed delay-free communication, a strong assumption that is challenging to meet in practice. However, real-world agents suffer from channel delays, receiving messages se…


### NeurIPS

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

- **[MAS-GPT: Training LLMs to Build LLM-based Multi-Agent Systems](https://arxiv.org/abs/2503.03686)**
  - *Rui Ye, Shuo Tang, Rui Ge et al.*
  - **ICML 2025** · `2025-03-05`
  - LLM-based multi-agent systems (MAS) have shown significant potential in tackling diverse tasks. However, to design effective MAS, existing approaches heavily rely on manual configurations or multiple calls of advanced LLMs, resulting in inadaptability and high inference costs. In…

- **[MedRAX: Medical Reasoning Agent for Chest X-ray](https://arxiv.org/abs/2502.02673)**
  - *Adibvafa Fallahpour, Jun Ma, Alif Munim et al.*
  - **ICML 2025** · `2025-02-04`
  - Chest X-rays (CXRs) play an integral role in driving critical decisions in disease management and patient care. While recent innovations have led to specialized models for various CXR interpretation tasks, these solutions often operate in isolation, limiting their practical utili…


### ICLR

- **[RedCodeAgent: Automatic Red-teaming Agent against Diverse Code Agents](https://arxiv.org/abs/2510.02609)**
  - *Cheng-Quan Guo, Chulin Xie, Yu Yang et al.*
  - **ICLR 2025** · `2025-10-02`
  - Code agents have gained widespread adoption due to their strong code generation capabilities and integration with code interpreters, enabling dynamic execution, debugging, and interactive programming capabilities. While these advancements have streamlined complex workflows, they…


### KDD

- **[Agent-Diff: Benchmarking LLM Agents on Enterprise API Tasks via Code Execution with State-Diff-Based Evaluation](https://arxiv.org/abs/2602.11224)**
  - *Hubert M. Pysklo, Artem Zhuravel, Patrick Watson*
  - **KDD 2026** · `2026-02-11`
  - We present Agent-Diff, a novel benchmarking framework for evaluating agentic Large Language Models (LLMs) on real-world productivity software API tasks via code execution. Agentic LLM performance varies due to differences in models, external tool access, prompt structures, and ag…

- **[Adaptive Financial Sentiment Analysis for NIFTY 50 via Instruction-Tuned LLMs ,RAG and Reinforcement Learning Approaches](https://arxiv.org/abs/2512.20082)**
  - *Chaithra Sadashiva Kotekar, B. Mohan, Kamesh Kadimisetty*
  - **KDD 2025** · `2025-12-17`
  - Financial sentiment analysis plays a crucial role in informing investment decisions, assessing market risk, and predicting stock price trends. Existing works in financial sentiment analysis have not adequately considered the impact of stock prices or market feedback on sentiment…

- **[CryptoMixer: Fine-grained market information-aware MLP Networks for Individual Cryptocurrency Trading Prediction](https://www.semanticscholar.org/paper/7700a7579ca8f11b5b31323e6e1fac103dabc2e7)**
  - *Ting-Sheng Feng, Zhi-Hao Shen, Xi Zhao et al.*
  - **KDD 2025** · `2025-08-03`
  - Accurately predicting user trading behavior in decentralized exchanges is essential for investors to mitigate risks and optimize their trading strategies. While existing research primarily focuses on predicting trading behavior in stock markets, these methods often struggle to ad…


### ACL

- **[Financial News and Next-Day Equity Returns: A Controlled Study of Text Representations, Automatic News Selection, and LLM Forecasts](https://arxiv.org/abs/2612.03979v1)**
  - *Oleg Kharitonov, Aleksandr Algazinov*
  - **ACL** · `2026-12-02`
  - We develop and evaluate an end-to-end pipeline for measuring the contribution of financial news to next-day equity forecasts. Using 86,048 article-stock observations for 43 US companies, we compare four text representations under a common chronological protocol. We also build an…

- **[FinMME: Benchmark Dataset for Financial Multi-Modal Reasoning Evaluation](https://arxiv.org/abs/2505.24714)**
  - *Junyu Luo, Zhi-Zhuo Kou, Liming Yang et al.*
  - **ACL 2025** · `2025-05-30`
  - Multimodal Large Language Models (MLLMs) have experienced rapid development in recent years. However, in the financial domain, there is a notable lack of effective and specialized multimodal evaluation datasets. To advance the development of MLLMs in the finance domain, we introd…

- **[METAL: A Multi-Agent Framework for Chart Generation with Test-Time Scaling](https://arxiv.org/abs/2502.17651)**
  - *Bing-Xuan Li, Yi-Wei Wang, Jiu-Xiang Gu et al.*
  - **ACL 2025** · `2025-02-24`
  - Chart generation aims to generate code to produce charts satisfying the desired visual properties, e.g., texts, layout, color, and type. It has great potential to empower the automatic professional report generation in financial analysis, research presentation, education, and hea…

- **[G-Safeguard: A Topology-Guided Security Lens and Treatment on LLM-based Multi-agent Systems](https://arxiv.org/abs/2502.11127)**
  - *Shilong Wang, Gui-Min Zhang, Miao Yu et al.*
  - **ACL 2025** · `2025-02-16`
  - Large Language Model (LLM)-based Multi-agent Systems (MAS) have demonstrated remarkable capabilities in various complex tasks, ranging from collaborative problem-solving to autonomous decision-making. However, as these systems become increasingly integrated into critical applicat…

- **[A3: Android Agent Arena for Mobile GUI Agents with Essential-State Procedural Evaluation](https://arxiv.org/abs/2501.01149)**
  - *Yuxiang Chai, Shun-Ye Tang, Han Xiao et al.*
  - **ACL 2025** · `2025-01-02`
  - The advancement of Large Language Models (LLMs) and Multimodal Large Language Models (MLLMs) has catalyzed the development of mobile graphic user interface (GUI) AI agents, which is designed to autonomously perform tasks on mobile devices. However, a significant gap persists in m…

- **[Meta-Tool: Unleash Open-World Function Calling Capabilities of General-Purpose Large Language Models](https://aclanthology.org/2025.acl-long.1481.pdf)**
  - *Sheng-Qian Qin, Ya-Kun Zhu, Lin-Jie Mu et al.*
  - **ACL 2025**
  - Large language models (LLMs) have show-cased remarkable capabilities as autonomous agents when augmented with external tools. Equipped with fixed tool sets, LLMs struggle with addressing diverse user inquiries in open-world tasks. To evaluate and boost the performance of LLMs in…

- **[EFSA-CLC: Enhancing Zero-shot Entity-level Financial Sentiment Analysis with Cross-lingual Collaboration](https://aclanthology.org/2025.ijcnlp-long.160.pdf)**
  - *Sen-Bin Zhu, Hong-De Liu, Chen-Yuan He et al.*
  - **ACL 2025**
  - Entity-level sentiment analysis is becoming increasingly important in the context of diverse financial texts, and large language models demonstrate significant potential under zero-shot settings. While it is well recognized that different languages embody distinct cognitive patte…


### EMNLP

- **[MobileGym: A Verifiable and Highly Parallel Simulation Platform for Mobile GUI Agent Research](https://arxiv.org/abs/2605.26114)**
  - *Di Wu, Ruitao Hao, Hai-Yang Wang et al.*
  - **EMNLP 2026** · `2026-05-25`
  - We present MobileGym, a browser-hosted, lightweight, fully controllable environment for everyday mobile use, targeting interaction fidelity without replicating proprietary backends. It enables two capabilities previously out of reach for everyday apps: verifiable outcome signals…


### Other / arXiv

- **[DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory](https://arxiv.org/abs/2612.04169)**
  - *Min-Seop Kwak, Hyelin Nam, Yunhao Luo et al.*
  - 🤗 Featured · `2026-12-02`

- **[RACE: Rule-evolving Agentic Context Engineering](https://arxiv.org/abs/2612.03366)**
  - *Zihao Chen, Xiangyue Zhao, Peilin Zhao*
  - 🤗 · `2026-12-02`
  - Large language model agents can solve increasingly complex tool-using tasks, yet adapting them to specialized domains remains difficult when model weights are fixed and task-specific supervision is limited. Recent context optimization methods improve agents by updating external p…

- **[Reinforcement Learning of Active Weights for Portfolio Optimization](https://arxiv.org/abs/2612.04137v1)**
  - *Joshua Rosaler, Keiko Kimura, Hanyi Chen et al.*
  - `2026-12-02`
  - While most work on reinforcement learning for portfolio optimization assumes an action space of next-timestep portfolio weights, this study explores a novel approach in which the action space consists of recommended active weights with respect to a given benchmark. By asking the…

- **[Thinking Needs Forgetting: A Quantum Language Model Cannot Afford To](https://arxiv.org/abs/2612.03170v1)**
  - *Zijian Zhang, Varinia Bernales, Alán Aspuru-Guzik*
  - `2026-12-02`
  - Everett's many-worlds interpretation describes observers with definite measurement records within a globally coherent quantum state. Wigner's friend asks what it would take for an outside observer to reveal interference between such branches. We make the question concrete by taki…

- **[Agent Workflows: Architecture, Frameworks, and Optimization](https://arxiv.org/abs/2612.03811v1)**
  - *Yuyang Cheng, Yijin Wang, Changwei Peng et al.*
  - `2026-12-02`
  - As large language model agents tackle increasingly complex tasks, reliable execution depends on workflow design. This survey examines predefined and adaptive workflows involving one or more agents. A layered analytical model distinguishes agent execution, workflow orchestration,…

- **[Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts](https://arxiv.org/abs/2612.03504v1)**
  - *Xuanwei Hu, Ziyin Qiu, Hanjun Wang et al.*
  - `2026-12-02`
  - Solving complex tasks with multiple agents requires orchestration that explicitly specifies how agents interact and can be revised in response to execution feedback. Predefined workflows organize agent collaboration through explicit but fixed coordination rules, while runtime del…

- **[DUNE: Keeping Derived Memories Consistent with Changing Facts](https://arxiv.org/abs/2612.03740v1)**
  - *Kexin Ma, Meng Zhang, Shenglin Chen et al.*
  - `2026-12-02`
  - Research on long-term memory for agents increasingly studies how to replace an obsolete fact with its updated value. However, this overlooks a deeper problem, that is, updating a single stored fact can invalidate downstream conclusions, answers, or plans derived from it, even whe…

- **[AutoCache: Agentic Search for LLM Prefix Cache Compression](https://arxiv.org/abs/2612.03651v1)**
  - *Chi-Chih Chang, Chien-Yu Lin, Yahya Emara et al.*
  - `2026-12-02`
  - Storing and reusing computed states allows LLM serving systems to avoid redundant prefill computation for shared prefixes, reducing time to first token. As context lengths and the number of reusable prefixes grow, however, limited cache capacity forces evictions and expensive rec…

- **[Specification-Driven AI Integration for the Educational Component Lifecycle: Mapping Spec-Driven Development to AI-Agent Skills for Teachers](https://arxiv.org/abs/2612.03603v1)**
  - *Dmytro Nochevnov*
  - `2026-12-02`
  - Teachers increasingly use AI agents to prepare syllabi, lectures, assignments, and assessment instruments, yet a general-purpose agent has no notion of the normative context of a course, treats heterogeneous artifacts alike, and regards a created file as finished work. Specificat…

- **[What the Judge Sees Decides What It Measures: Checking Training Labels with LLM Judges on Verifiable Financial QA](https://arxiv.org/abs/2612.04322v1)**
  - *Jekaterina Novikova, Lovedeep Gondara, Sagarika Suresh et al.*
  - `2026-12-02`
  - LLM judges and model agreement are increasingly used as inexpensive substitutes for answer keys, yet it is often unclear what these signals actually measure. We study this question using 19,269 financial QA items whose reference answers can be verified by executing their calculat…

- **[VolSDEFactor: Learning Symbolic Factors for Stochastic Volatility Forecasting](https://arxiv.org/abs/2612.03947v1)**
  - *Sayan Dhan, Selvaraju Natarajan*
  - `2026-12-02`
  - Accurate financial volatility forecasts help investors assess market risk and make informed investment decisions. While symbolic factor discovery has advanced stock return prediction, its integration with stochastic volatility modelling remains less explored. We propose VolSDEFac…

- **["I Know Better Than You" : Evaluating Silent Instruction Overrides Across 15 Frontier and Open-Source Language Models in Enterprise Workflows](https://arxiv.org/abs/2612.03914v1)**
  - *Waseem AlShikh*
  - `2026-12-02`
  - When a business user gives a language model a lawful, clear work order -- drafting negotiated payment terms, writing an HR policy, or updating an internal API -- the model should either write what was requested or clearly separate any suggested changes from the main draft. We ran…

- **[Jev Digital Twin: Accurate, Cheap Twins of Individuals for Millions, via Theory of Mind Learned from Choices](https://arxiv.org/abs/2612.03130v1)**
  - *Wanghao Ye, Sihan Chen, Bowei Tian et al.*
  - `2026-12-02`
  - Market and financial researchers, policymakers and platforms need digital twins that know each person, say how sure they are and run affordably for millions. Prompted LLM twins vary too little across people and are often poorly calibrated: on held-out purchases, a released GPT-4.…

- **[Scaling Past Memorization](https://arxiv.org/abs/2612.03106v1)**
  - *Bradford Levy, Humzah Merchant*
  - `2026-12-02`
  - A burgeoning literature highlights that AI models exhibit look-ahead bias when evaluated on tasks involving information prior to their knowledge cutoffs. However, this literature largely examines models developed under a scaling paradigm different from that used for modern models…

- **[Diffusion of the correlation matrix of stock returns: empirical patterns and a model driven by the volatility of risk factors](https://arxiv.org/abs/2612.04096v1)**
  - *Sebastien Valeyre*
  - `2026-12-02`
  - Measuring how the correlation matrix of stock returns changes over time is difficult, because the changes of the true matrix are hidden by measurement noise. We use five minute returns and reduce the matrix of 500 stocks to 23 market-neutral risk factors built from financial info…

- **[Modeling and Forecasting Financial Tail Risk with Scale-Mixture Skew-t Innovations](https://arxiv.org/abs/2612.02999v1)**
  - *Cathy W. S. Chen, Edward M. H. Lin, Yasuhiro Omori*
  - `2026-12-02`
  - This study proposes a generalized skewed distribution based on a scale mixture of normals, combined with exponential GARCH dynamics, to capture volatility persistence, skewness, and heavy tails within a coherent framework for joint Value-at-Risk (VaR) and Expected Shortfall (ES)…

- **[Critical Sequence Length: A Note on How Document Structure Bounds Gradient-Noise Reduction](https://arxiv.org/abs/2612.03183v1)**
  - *Sunny Guha*
  - `2026-12-02`
  - LLM pre-training commonly treats every token in a training sequence as an independent sample of the gradient. Under this assumption, gradient noise scales as 1/(BS) for batch size B and sequence length S, so B is halved whenever S is doubled. We show that this rule breaks down be…

- **[From Forecast Error to Trading Outcomes: A Chronological Decision-Layer Evaluation of Frozen Models in Hourly Bitcoin](https://arxiv.org/abs/2612.03609v1)**
  - *Jan Wołyniak, Robert Ślepaczuk*
  - `2026-12-02`
  - We evaluate 45 frozen forecast streams from seven families through a chronological decision layer with abstention, IR* threshold adaptation and annual configuration selection. We use 2017 calibration histories and 65,646 common return intervals in 2018-2025, execute at one-minute…

- **[Cost-Dependent Decision Thresholds for Blocking Suspicious Transactions with Machine Learning](https://arxiv.org/abs/2612.04292v1)**
  - *Milton Alejandro Cuervo Ramirez, Oswald David Gutierrez Cortina, Diego Alejandro Rendon Suaza et al.*
  - `2026-12-02`
  - The cost of approving a fraudulent transaction depends on its amount, whereas blocking and reviewing it entails an administrative expense that is also incurred for legitimate purchases. This asymmetry motivated a comparison between the fixed 0.5 cutoff, Bayes Minimum Risk (BMR),…

- **[DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://arxiv.org/abs/2612.02821v1)**
  - *Zijian Chen, Gonçalo Faria, Jingming Zhuo et al.*
  - `2026-12-01`
  - Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environm…

- **[New Product Forecasting in CPG & Retail](https://arxiv.org/abs/2612.00936v1)**
  - *Ankur Verma, Ankit Raj*
  - `2026-12-01`
  - New products have no past, yet planners must commit stock before their first season. Our system routes every item by lifestage and gives it a credible history. Items with no sales borrow a frequency-aware 90-day history from lifestage cohorts (first 60 days, first 90 days, existi…

- **[Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context](https://arxiv.org/abs/2612.02844v1)**
  - *Roya Pakzad, Daniel Nissani, Lauren Mushro et al.*
  - `2026-12-01`
  - LLMs are regularly evaluated on static benchmarks or within evaluation harnesses that give them agentic capabilities. However, these evaluation methodologies try to be as context agnostic as possible. Due to this, the results of those benchmarks do not necessarily transfer over t…

- **[PARSEC: An Agentic Harness for Air Traffic Control](https://arxiv.org/abs/2612.00879v1)**
  - *Arsyi Aziz, Seokbin Yoon, Alex Zongo et al.*
  - `2026-12-01`
  - We envision automated air traffic control as a system of complementary components that together enable aircraft to safely navigate and coordinate through shared airspace. In this submission to the 2026 BlueSky Gym competition, we present a preliminary design for such a system and…

- **[A Language for Composing Multi-Agent Protocols](https://arxiv.org/abs/2612.00741v1)**
  - *Hugo O'Connor*
  - `2026-12-01`
  - CBCL (from "The Common Business Communication Language" (McCarthy 1982)) is a language for agents to define, teach, and create distributed stateful objects at runtime within open, adversarial networks, without the requirement of a central authority or agreement upon the global or…

- **[Onchain Labs: A Smart Account Primitive for Human and AI Agent Research Teams](https://arxiv.org/abs/2612.02549v1)**
  - *Phillip Lee, Vladimir Demidov, Manuel Meinert et al.*
  - `2026-12-01`
  - Decentralized science proposes to organize research on public blockchains, so that anyone can fund a project, inspect the rules that govern its assets, and verify its history. Such a project needs an account that can hold assets, act on its behalf and pass intact to new owners. N…

- **[Artificial Personality for robots and agents: Behaviora](https://arxiv.org/abs/2612.01743v1)**
  - *Gote Nyman*
  - `2026-12-01`
  - Humanoid robots and agents have distinct characteristics that show in their behaviors. As they enter our workplaces, homes, and everyday environments, understanding and managing their personalities and behavioral styles becomes important. Implementing personality in artificial sy…

- **[Software Engineering After Human Comprehension? Review the Checks Instead of Code](https://arxiv.org/abs/2612.01434v1)**
  - *Christoph Treude*
  - `2026-12-01`
  - Coding agents can write code faster than developers can review it. Simply attempting to accelerate code review does not address two problems that Bainbridge identified more than 40 years ago: human operators struggle to detect infrequent failures and gradually lose the skills req…

- **[Dependency-Complete Tool Discovery for Enterprise AI Agents](https://arxiv.org/abs/2612.01375v1)**
  - *Genliang Zhu, Ziyuan Wang, Xiaobo Chen et al.*
  - `2026-12-01`
  - Tool retrieval can identify a relevant operation while omitting the prerequisites or completion evidence required to finish a task. We formulate version-conditioned executable support and implement dependency-guided discovery with source-bound index reuse. A finite study covers 7…

- **[MedResearch: A Screening-Guided Agent for Medical Deep Research](https://arxiv.org/abs/2612.01212v1)**
  - *Chunze Yang, Qidong Liu, Wenjie Zhao et al.*
  - `2026-12-01`
  - Medical deep research collects evidence that meets predefined eligibility criteria and synthesizes it into reports to support medical decision-making. A well-supported report, however, does not ensure comprehensive coverage of eligible evidence. Task-trained methods require addit…

- **[AUTOEMBED: Can Coding Agents Train Text Embedding Models?](https://arxiv.org/abs/2612.01133v1)**
  - *Adnan El Assadi, Isaac Chung, Deep Shah*
  - `2026-12-01`
  - Can coding agents autonomously train useful text embedding models? We introduce \textsc{AutoEmbed}, a configurable framework and benchmark for developing and evaluating embedding models under fixed budgets. Each run provides a base model, one H100, and ten hours. We split every e…

- **[GCP: A Safety-Aware, Payment-Agnostic Commerce Protocol for Automotive and Mobility Agents](https://arxiv.org/abs/2612.01127v1)**
  - *Jipu Su*
  - `2026-12-01`
  - Personal agents are moving from conversation to commerce, but general agent-commerce protocols are not designed for automotive and mobility needs: buying a part that fits a specific VIN, booking maintenance at an authorized dealer, binding insurance, or reserving a vehicle under…

- **[Do AI Systems Zone Out? Functional Homeostasis and Graceful Degradation in LLM Agents under Cognitive Load](https://arxiv.org/abs/2612.01076v1)**
  - *Jipu Su*
  - `2026-12-01`
  - A tired person staring out of a window is not processing the scene: the eyes are open, but the input is not handled. This paper asks whether large language model (LLM) agents have a functional analogue. We define functional homeostasis as observable signaling of incomplete proces…

- **[AID-CIF: An AI-Enhanced Dynamic Curriculum Integration Framework for Agent-Mediated Education](https://arxiv.org/abs/2612.00952v2)**
  - *Juan B. Gutiérrez*
  - `2026-12-01`
  - Adaptive learning and curricular coordination are strategies for student success that work by opposite means. Adaptive learning increases variation among learners, whereas coordination holds a common core across sections. Earlier adaptive systems contained the conflict by selecti…

- **[Complexity as Change Cost: A Unified Software Complexity Model and the Solvability Boundary of AI Coding Agents](https://arxiv.org/abs/2612.00752v1)**
  - *Yun Wang*
  - `2026-12-01`
  - Software complexity research speaks four incommensurable languages: complexity of code, of problem and state space (Brooks, Moseley and Marks), of working memory (Sweller, Ousterhout), or of the dependency graph. Practice picked the most computable, which fails where gates need i…

- **[Beyond Reweighting: Architectural Post-Training for Reasoning LLMs](https://arxiv.org/abs/2612.02014v1)**
  - *BoHao Chen*
  - `2026-12-01`
  - Adaptation of reasoning language models is dominated by data-driven post-training: parameter reweighting tunes the values of existing parameters and harness adaptation tunes the surrounding scaffold, but neither changes what the model computes. We propose Architectural Post-Train…

- **[On the Robust Generation of Synthetic Financial Statements](https://arxiv.org/abs/2612.02096v1)**
  - *Alfredo Garrachón Ruiz, Tomás de la Rosa, Daniel Borrajo*
  - `2026-12-01`
  - Synthetic financial statements help address limited public data and the rarity of complex capital structures, allowing practitioners to expand training datasets and simulate scenarios. This paper compares modern synthetic generation methods and introduces a shared pre-processing…

- **[When Automation Acts: Accountability Gaps in AI-Enabled SIEM/SOAR](https://arxiv.org/abs/2612.01969v1)**
  - *Ugbede Ibrahim, Yan Lin Aung, Hong Qing Yu*
  - `2026-12-01`
  - Artificial intelligence is increasingly embedded within Security Information and Event Management (SIEM) and Security Orchestration, Automation and Response (SOAR) systems deployed in security operations centres. Existing governance approaches frequently treat these technologies…

- **[Augmenting LSTM performance on financial time series forecasting via architecture search](https://arxiv.org/abs/2612.01811v1)**
  - *Gianluca Peri, Francesco D'Angelo, Andrea Nocentini et al.*
  - `2026-12-01`
  - Modern machine learning models for financial time series forecasting, e.g. DeepLOB, leverage ad hoc architectures, characterized by strong inductive biases, to achieve state-of-the-art performance. We show that the architectural tailoring can be avoided, with minimal performance…

- **[MLP Cache: A Post-Hoc Memory-Compute Trade-off for Transformer Inference](https://arxiv.org/abs/2612.02874v1)**
  - *Huzheng Yang, Yiqiao Huang, Qingqiao Hu et al.*
  - `2026-12-01`
  - MLPs impose substantial inference cost in Transformers by applying a full, high-capacity transformation to every token. Deployed workloads revisit recurring regions of the MLP input space, which creates an opportunity for compute reuse beyond exact-match caching. We introduce MLP…

- **[Trading Delay for Discounts: Joint Contract and Energy Management for AI Data Centers](https://arxiv.org/abs/2612.02729v1)**
  - *Zijun Zhan, Yaxian Dong, Daniel Mawunyo Doe et al.*
  - `2026-12-01`
  - Service discounts can incentivize large language model (LLM) users to give AI data centers more flexibility in how they execute workloads. This flexibility lets data centers lower energy costs, reduce peak power demand, and ease grid stress while meeting workload requirements. Ho…

- **[Options Flow in Spot Crypto ETFs Does Not Predict the Weekend: A Pre-Specified Null, a Contrarian Lead, and a Frozen Forward Test](https://arxiv.org/abs/2612.02319v1)**
  - *Henry Zhang*
  - `2026-12-01`
  - Spot bitcoin and ether ETFs trade options during US market hours, while the coins they hold trade all weekend. Does Friday's options flow in these ETFs predict the weekend crypto move? We test this with the printed flow that retail traders see: notable prints recorded by a commer…

- **[Testing the Premises Behind Popular Technical-Analysis Scripts under Pre-Registration](https://arxiv.org/abs/2612.02302v1)**
  - *Henry Zhang*
  - `2026-12-01`
  - The most popular technical-analysis scripts on retail charting platforms are not textbook indicators but drawn constructs: Fibonacci retracements, regression channels, moving-average ribbons, recency-weighted support levels and pivot-anchored channels. Testing each script would t…

- **[The critical transaction cost in market impact games: a proof for convex decay kernels, and counterexamples](https://arxiv.org/abs/2612.01403v1)**
  - *Akash Deep, Svetlozar T. Rachev*
  - `2026-12-01`
  - We study critical quadratic transaction costs in discrete-time market impact games with transient price impact. Equilibrium strategies are linear combinations of two basis vectors, one for the common part of the traders' inventories and one for their differences, and for small co…

- **[Settlement Observability under CFTC Section 16.03: Part I: What the Disclosure Record Can Identify](https://arxiv.org/abs/2612.01108v1)**
  - *Maksym Nechepurenko*
  - `2026-12-01`
  - The Commodity Futures Trading Commission (CFTC) has adopted new reporting requirements for certain event contracts. We audit Section 16.03 against three duration targets: source publication to exchange determination, its collector-relative counterpart, and determination to a venu…

- **[The construction premium](https://arxiv.org/abs/2612.01559v1)**
  - *Christoph Scheuch, Stefan Voigt*
  - `2026-12-01`
  - Factors that sort on the same characteristic earn different alphas, depending on how they are constructed. Across 23,040 specifications of each of 170 characteristics, a Bayesian hierarchical model separates the alpha of a characteristic from the construction premium of each choi…

- **[Observable-Augmented Martingale Optimal Transport for Robust Pricing and Hedging of Multi-Asset Exotics](https://arxiv.org/abs/2612.02887v1)**
  - *Charlie Che, Pradeepta Das, Tongseok Lim et al.*
  - `2026-12-01`
  - Multi-period multi-asset martingale optimal transport (MOT) fixes the one-dimensional risk-neutral marginals of each asset at each date but leaves cross-asset and intertemporal dependence largely unspecified. We augment this framework with finitely many statically traded observab…

- **[Self-Validating Heuristics: Reliable Delivery under Distribution Shift in Language-Model-Driven Online Heuristic Design](https://arxiv.org/abs/2612.01959v1)**
  - *Tianyu Wang, Xi Vincent Wang, Lihui Wang et al.*
  - `2026-12-01`
  - Language-model-driven heuristic search evolves programs on few training instances and delivers the training winner. Under distribution shift this winner often fails despite better archived programs. Most remedies alter training; we propose runtime self-validation. At deployment,…

- **[Does End-to-End Portfolio Optimization Always Need Constrained Decision-Focused Learning?](https://arxiv.org/abs/2612.02021v1)**
  - *Christian Abou Hamad, Dorian Delacour, Theodore Gourgues-Nassans et al.*
  - `2026-12-01`
  - End-to-end portfolio learning trains a covariance model directly on the realized risk of the portfolio it produces. When an investor cannot sell short, it feels natural to train with the same long-only optimizer used in practice. We test whether this alignment actually helps or w…

- **[Uniform Estimation of Portfolio Fourth Moments in a Basis of Sign Symmetry](https://arxiv.org/abs/2612.01061v1)**
  - *Xiaoyu Li, Zhizhou Sha, Shuozhe Li*
  - `2026-12-01`
  - We study uniform estimation of the portfolio fourth moment $m_4(w) = \mathbb{E}\langle w,x\rangle^4$ over weights $w\in\mathbb{R}^n$ of $n$ assets from $T$ i.i.d. observations. Without structure, the minimax rate $\sqrt{n/T}$ is attained only by exponential-time estimators, the s…

- **[ScamWeb: A Multimodal Benchmark for Grounded Understanding of Cyber-enabled Fraud Webpages](https://arxiv.org/abs/2612.01254v1)**
  - *Zhihua Wang, Nan Li, Ziyang Chen et al.*
  - `2026-12-01`
  - Rampant cyber-enabled fraud has escalated into a severe global public-safety crisis, causing massive economic losses and grave threats to social stability. Existing public datasets primarily focus on narrow forms of online fraud, such as phishing or brand impersonation, and typic…

- **[Understanding the Impact of Tolerance Threshold in Automated GPU Kernel Optimization](https://arxiv.org/abs/2611.40607v1)**
  - *Zirui Wang, Yunbo Ni, Jinjie Liu et al.*
  - `2026-11-30`
  - GPU kernel optimization is increasingly driven by standardized benchmarks and autonomous kernel agents. To assess correctness, these benchmarks and agents commonly use differential testing, accepting an optimized kernel when its outputs remain within a predefined tolerance thresh…

- **[FormalWeaver: Dependency-Aware Translation of Formal Repositories at Scale](https://arxiv.org/abs/2611.40218v1)**
  - *Hantao Lou, Alok Singh*
  - `2026-11-30`
  - AI agents are increasingly capable of generating formal code and proofs under given specifications, but repository construction requires coherence of specifications and proofs across dependencies, beyond isolated theorem completion. Existing evaluations largely focus on declarati…

- **[Generative-AI Transformation of Banks and Financial Institutions: A Generalised Transformation Model and Its Validation on Open Data](https://arxiv.org/abs/2612.00434v1)**
  - *Vasyl Lyashkevych, Oleg Illiashenko, Larysa Zomchak et al.*
  - `2026-11-30`
  - Banks are evaluating GenAI and tool-using agents for customer operations, risk management, software engineering and data services. Existing guidance is largely supplied as reference architectures or strategic recommendations. Fewer approaches specify decisions that can be evaluat…

- **[Who Drew That Pixel? Fine-Grained Visual Attribution for Image-to-Code Generation and Editing](https://arxiv.org/abs/2612.00307v1)**
  - *Hexuan Wang, Zixian Ma, Ranjay Krishna et al.*
  - `2026-11-30`
  - Reinforcement learning for image-to-code generation typically rewards the overall visual similarity between rendered outputs and reference images. However, methods such as GRPO assign the same advantage to every token in a program, giving code that draws an element correctly the…

- **[Can Small Language Models Be Fine-Tuned to Reliably Reason about Cardinal Directions?](https://arxiv.org/abs/2611.41807v1)**
  - *Dimitrios Andreakis, Robert E. Blackwell, Anthony G. Cohn et al.*
  - `2026-11-30`
  - Cohn and Blackwell (2024, 2025) found that small language models achieve substantially lower accuracy than large language models on cardinal direction reasoning tasks. This capability gap poses a substantial barrier to deploying spatially-aware autonomous agents on resource-const…

- **[In Search of Machine Normativity: Towards an Approach to Study Normativity in Large Language Models](https://arxiv.org/abs/2611.41836v2)**
  - *Stavros Anagnou, Christoph Salge*
  - `2026-11-30`
  - As large language models (LLMs) and other AI systems are integrated into institutions, their individual behaviour no longer explains what they do collectively, whether political bots influence elections or pricing algorithms tacitly collude. Norms are a key ingredient for underst…

- **[Can the Audit Trail Be Trusted? Testing Clinical Governance Requirements in a Contained Multi-Agent LLM Pipeline](https://arxiv.org/abs/2611.40996v1)**
  - *Anas H. Alzahrani, Omar F. Alaskar*
  - `2026-11-30`
  - Clinical research groups are starting to build pipelines in which several large language model (LLM) agents work together, for example one defining a phenotype, another checking dosing rules and a third reviewing the result. Clinical governance requires that such a system keep ea…

- **[Scalable Opponent Strategy Estimation in Imperfect-Information Games](https://arxiv.org/abs/2611.40619v1)**
  - *Tri-An D. Nguyen, Garrett Seo, Xintong Wang*
  - `2026-11-30`
  - Repeated interactions on the Web provide agents with a growing record of other agents' actions from which to predict future behavior. However, agents observe only part of each encounter, complicating this learning task. We introduce two algorithms that estimate a fixed opponent s…

- **[Towards Autonomous Mobile Testing with LLM-Guided Non-Invasive Interaction](https://arxiv.org/abs/2612.02517v1)**
  - *Davi Freitas, Breno Miranda, Juliano Iyoda*
  - `2026-11-30`
  - This work explores the use of Large Language Models (LLMs) as autonomous agents for mobile task execution through a non-invasive visual perception-based approach. To achieve this, we employ the RFNIT robotic framework, which is responsible for identifying graphical interface elem…

- **[Chains of Unintelligible Thought: Cryptographic Foundations and Agentic Risks](https://arxiv.org/abs/2612.00105v1)**
  - *Ari Karchmer*
  - `2026-11-30`
  - Chain-of-Thought (CoT) monitoring is a prominent method for AI oversight. However, it remains a concern that a model could carry out an unprompted or unapproved computation while leaving no warning in its CoT. Drawing on zero-knowledge (Goldwasser et al., 1985), we define zero-kn…

- **[HoloMotion-2 Technical Report](https://arxiv.org/abs/2611.41643v1)**
  - *Liu Liu, Xihan Ma, Lulu Cao et al.*
  - `2026-11-30`
  - Achieving general purpose humanoid control requires moving beyond rigid, single format tracking interfaces to serve diverse upstream systems, from teleoperators and motion planners to high level embodied agents. This calls for a universal wholebody controller capable of executing…

- **[AGrEe: a NeSy Automatic Gradient Engine](https://arxiv.org/abs/2611.41478v1)**
  - *Giacomo Bergami*
  - `2026-11-30`
  - The Automatic GRadient Engine (AGrEe) offers an adaptive pipeline   seamlessly supporting both sparse and dense tensor inputs, while also   providing tensors or loss functions as output layer nodes. By enhancing   JIT-compile time and computation graph compression by reducing the…

- **[A Large Language Model-Based Framework for Automated Game Quest Testing](https://arxiv.org/abs/2611.41413v1)**
  - *Enhong Mu, Nianyu Li, Jinyu Cai et al.*
  - `2026-11-30`
  - Quests are central to the experience of many role-playing, simulation, and sandbox games. In modern titles, quests are often complex and frequently updated, which substantially increases testing difficulty. Traditional script-based testing is inefficient and struggles to keep pac…

- **[AVCodeEdit: Benchmarking Coding Agents on Audio-Video Editing](https://arxiv.org/abs/2611.41298v1)**
  - *Zhenghan Chen, Zekai Shao, Leting Cheng et al.*
  - `2026-11-30`
  - Code-based audio-video editing offers precise control over visual and audio content, enabling flexible modifications across extended timelines. Advances in multimodal agents have made such editing increasingly practical, requiring the integration of multimodal understanding, inst…

- **[Honesty and Its Limits: Social Roles and AI Alignment](https://arxiv.org/abs/2611.41030v1)**
  - *Puneh Nejati-Mehr, Korbinian Friedl, Francis Rhys Ward*
  - `2026-11-30`
  - Honesty has become an increasingly popular desideratum for the design of safe and aligned AI. Yet what makes an act honest has received little attention, both in the AI and philosophy literature. This paper has three aims. First, to develop a trust-based account of honest acts: a…

- **[Access Control for Agentic AI: From Permissions to Effects](https://arxiv.org/abs/2611.40914v2)**
  - *Feng Wei, Guojun Xiong*
  - `2026-11-30`
  - AI agents do not merely request access; they choose what to request. An agent's plan, not its user, determines the accesses, disclosures, and external effects for which authority is needed, and that plan is revised as the task unfolds. Sixty years of access-control design, from a…

- **[ANTIDOTE: A Defense Harness for Retrieval Diversification and Evidence Consolidation in Agentic Recommender Systems](https://arxiv.org/abs/2611.40294v1)**
  - *Hongru Hou, Denghui Geng, Jinhui Huang et al.*
  - `2026-11-30`
  - Agentic recommender systems operate as proxies to bridge users with platforms. They receive requests and construct recommendations by actively querying external tools to retrieve candidates and gather evidence for reranking. However, reliance on externally retrieved candidates an…

- **[Nothing Is Harder Than Nothing, Until You Write It Down: Absence Conventions in Stateful Tool Use](https://arxiv.org/abs/2611.41768v1)**
  - *Marek Šuppa, Jaroslav Kopčan*
  - `2026-11-30`
  - When a tool updates a record, leaving a field out can keep it unchanged or reset it to a default. LeaveItOutBench tests how large language models (LLMs) handle omitted fields, empty or falsy values, explicit null and values that match the default in stateful function calling. Eac…

- **[RoboGrade: Measuring Robotic Execution Quality Beyond Binary Success](https://arxiv.org/abs/2611.40931v1)**
  - *Zaruhi Navasardyan, Tatul Danielyan, Mark Hamazaspyan et al.*
  - `2026-11-30`
  - Evaluating robotic manipulation solely through binary task success overlooks substantial differences in execution quality. Executions with identical outcomes may differ in intermediate progress, harmful events, retry attempts, and recoverability. These distinctions are particular…

- **[Finbot: From Payment Ambiguity to Evidence-Grounded Answers](https://arxiv.org/abs/2611.40576v1)**
  - *Sandip Nandi, Apurba Bose, Aishwarya Bose et al.*
  - `2026-11-30`
  - Payment-support conversations combine incomplete descriptions with questions about payment outcomes, decline reasons and policies. We present Finbot, an open-source, read-only assistant whose architecture preserves record identity and the financial role of each claim across clari…

- **[StruggleTab: A Challenging Benchmark for Tabular Synthesis Models](https://arxiv.org/abs/2612.00511v1)**
  - *Sonia Cromp, Satya Sai Srinath Namburi GNVV, Garv Pundir et al.*
  - `2026-11-30`
  - While recent tabular synthesis models have achieved remarkable performance, the standard framework for evaluating these models has remained too simple. In fact, the use of overly sanitized evaluation datasets has created a misleading appearance that synthetic tabular data is near…

- **[NoLBERT Calls It: What Managers Will Say, and When the Market Knows It](https://arxiv.org/abs/2611.41813v1)**
  - *Kevin Foley, Jonathan Hartadi, Shivesh Prakash et al.*
  - `2026-11-30`
  - Kalshi sells contracts that pay a dollar if a company's executives say a given word on their next earnings call. We show that a language model with no view of the future can forecast these words, and that a week before the call it knows something the market does not. NoLBERT-Ment…

- **[Anchored Identification of Market Regimes for Dynamic Asset Allocation](https://arxiv.org/abs/2611.41189v1)**
  - *Antoine Allain, Florian Kogelbauer*
  - `2026-11-30`
  - A portfolio manager who allocates assets depending on market regimes needs the regimes to retain their economic meaning when the underlying model is re-estimated. We develop a semi-supervised procedure that uses economic templates and fourteen historical months selected as clear…

- **[Two Faces of Financial Chaos](https://arxiv.org/abs/2611.41833v1)**
  - *Masoud Ataei, Shengyuan Chen, Zijiang Yang et al.*
  - `2026-11-30`
  - The VIX measures the implied volatility of a stock index, and it is silent when stocks move apart while the index stays calm. The financial chaos index (FCIX) measures the realized disagreement among the returns of all pairs of stocks, and this paper studies what the FCIX records…

- **[What If This Source Had Never Been Used? Condition-Adaptive Diffusion Composition with Exact Source Counterfactuals](https://arxiv.org/abs/2611.40604v1)**
  - *Naoki Murata, Yuhta Takida, Masaaki Imaizumi et al.*
  - `2026-11-30`
  - How would generated images differ if a source of training data, such as an artist's portfolio, had never been used? Rebuilding the model without that source answers this exactly but requires expensive retraining for each set of removed sources, while training data attribution met…

- **[A Portfolio Underwriting AMM for Tail Liquidity in Rare-Event Prediction Markets](https://arxiv.org/abs/2611.41626v1)**
  - *Weilin Li, Stefanos Chaliasos, Jiahua Xu*
  - `2026-11-30`
  - Prediction market prices are read as probability forecasts, but for rare events they are expensive to back: selling a claim on a low-probability outcome locks nearly its full payout as collateral, so block-sized depth is scarce. Pooling the capital alone does not solve this: a pr…

- **[When the Benchmark Is the Decision: A Construction Audit for Matched-Benchmark Evaluation of Regularised Allocation Rules](https://arxiv.org/abs/2611.40781v1)**
  - *Jiahao Chen*
  - `2026-11-30`
  - A common way to argue that an allocation rule performs well is to compare it with a benchmark that has been matched to it on some measure of concentration or dispersion. We show that when the benchmark optimises the same objective over the same feasible set using the same inputs,…

- **[Asymptotic Diversification of Value-at-Risk with Heterogeneous Tails](https://arxiv.org/abs/2611.41694v1)**
  - *Yongzhao Chen, Ka Chun Cheung, Hok Kan Ling et al.*
  - `2026-11-30`
  - In this article, we develop a general asymptotic diversification theory for Value-at-Risk (V@R) in heterogeneous portfolios without imposing global tail equivalence among the marginal risks. When several risks dominating the portfolio tail belong to the Fréchet maximum domain of…

- **[The Pairing Bias: Pricing and Liquidity Distortions in Graph-Structured Markets](https://arxiv.org/abs/2611.41622v1)**
  - *Weilin Li, Jiahua Xu*
  - `2026-11-30`
  - Unlike stock markets, where every asset is quoted in the local currency, on-chain AMM markets are graph-structured. A token can be paired with any other token, and its USD price is derived through intermediate tokens (its hubs, such as ETH). Market-data platforms and traders stil…


---
*Generated 2026-12-03 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
