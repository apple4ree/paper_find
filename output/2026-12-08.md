# Daily Paper Digest — 2026-12-08 (Tuesday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**501 unique papers** (630 topic-entries — cross-topic papers counted once per category)

---

## Agent  (367)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…

- **[AutoTool: Efficient Tool Selection for Large Language Model Agents](https://arxiv.org/abs/2511.14650)**
  - *Jin Jia, Qin-Bin Li*
  - **AAAI 2025** · `2025-11-18`
  - Large Language Model (LLM) agents have emerged as powerful tools for automating complex tasks by leveraging the reasoning and decision-making abilities of LLMs. However, a major bottleneck in current agent frameworks lies in the high inference cost of tool selection, especially i…

- **[Evaluating Goal Drift in Language Model Agents](https://ojs.aaai.org/index.php/AIES/article/download/36541/38679)**
  - *Rauno Arike, Elizabeth Donoway, Henning Bartsch et al.*
  - **AAAI 2025** · `2025-10-15`
  - As language models (LMs) are increasingly deployed as
autonomous agents, their robust adherence to human-assigned
objectives becomes crucial for safe operation. When these
agents operate independently for extended periods without
human oversight, even initially well-specified goa…

- **[MCP-AgentBench: Evaluating Real-World Language Agent Performance with MCP-Mediated Tools](https://arxiv.org/abs/2509.09734)**
  - *Zikang Guo, Benfeng Xu, Chiwei Zhu et al.*
  - **AAAI 2025** · `2025-09-10`
  - The Model Context Protocol (MCP) is rapidly emerging as a pivotal open standard, designed to enhance agent-tool integration and interoperability, and is positioned to unlock a new era of powerful, interconnected, and genuinely utilitarian agentic AI. However, despite MCP's growin…

- **[CoDe: Communication Delay-Tolerant Multi-Agent Collaboration via Dual Alignment of Intent and Timeliness](https://arxiv.org/abs/2501.05207)**
  - *Shou-Cheng Song, You-Fang Lin, Sheng Han et al.*
  - **AAAI 2025** · `2025-01-09`
  - Communication has been widely employed to enhance multi-agent collaboration. Previous research has typically assumed delay-free communication, a strong assumption that is challenging to meet in practice. However, real-world agents suffer from channel delays, receiving messages se…


### NeurIPS

- **[ResearchWorld: Evaluating and Improving AI Research Agents](https://arxiv.org/abs/2612.09905v1)**
  - *Jieke Wu, Balsam Alkouz, Basem Shihada*
  - **NeurIPS** · `2026-12-06`
  - Autonomous research systems such as AI Scientist-v3 and EvoScientist, alongside general-purpose coding agents, now carry open scientific questions from literature review to finished manuscripts. Yet existing systems lock agents into fixed stage pipelines or single trajectories ju…

- **[SYMPHONY: Synergistic Multi-agent Planning with Heterogeneous Language Model Assembly](https://arxiv.org/abs/2601.22623)**
  - *Wei Zhu, Zhi-Wen Tang, Kun Yue*
  - **NeurIPS 2026** · `2026-01-30`
  - Recent advancements have increasingly focused on leveraging large language models (LLMs) to construct autonomous agents for complex problem-solving tasks. However, existing approaches predominantly employ a single-agent framework to generate search branches and estimate rewards d…

- **[BTL-UI: Blink-Think-Link Reasoning Model for GUI Agent](https://arxiv.org/abs/2509.15566)**
  - *Shao-Jie Zhang, Ruo-Ceng Zhang, Pei Fu et al.*
  - **NeurIPS 2025** · `2025-09-19`
  - In the field of AI-driven human-GUI interaction automation, while rapid advances in multimodal large language models and reinforcement fine-tuning techniques have yielded remarkable progress, a fundamental challenge persists: their interaction logic significantly deviates from na…

- **[AgentTTS: Large Language Model Agent for Test-time Compute-optimal Scaling Strategy in Complex Tasks](https://arxiv.org/abs/2508.00890)**
  - *Fali Wang, Hui Liu, Zhen-Wei Dai et al.*
  - **NeurIPS 2025** · `2025-07-26`
  - Test-time scaling (TTS) enhances the performance of large language models (LLMs) by allocating additional compute resources during inference. However, existing research primarily investigates TTS in single-stage tasks; while many real-world problems are multi-stage complex tasks,…

- **[Self-Challenging Language Model Agents](https://arxiv.org/abs/2506.01716)**
  - *Yifei Zhou, S. Levine, Jason E. Weston et al.*
  - **NeurIPS 2025** · `2025-06-02`
  - Large language models are quickly becoming the foundation for intelligent agents that are capable of using tools. However, training such agents is challenging because it requires human creation and annotation of a diverse set of tasks, tools, and evaluation criteria. In this pape…

- **[3DLLM-Mem: Long-Term Spatial-Temporal Memory for Embodied 3D Large Language Model](https://arxiv.org/abs/2505.22657)**
  - *Wen-Bo Hu, Yi-Ning Hong, Yanjun Wang et al.*
  - **NeurIPS 2025** · `2025-05-28`
  - Humans excel at performing complex tasks by leveraging long-term memory across temporal and spatial experiences. In contrast, current Large Language Models (LLMs) struggle to effectively plan and act in dynamic, multi-room 3D environments. We posit that part of this limitation is…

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

- **[Position: Uncertainty Quantification Needs Reassessment for Large-language Model Agents](https://arxiv.org/abs/2505.22655)**
  - *Michael Kirchhof, Gjergji Kasneci, Enkelejda Kasneci*
  - **ICML 2025** · `2025-05-28`
  - Large-language models (LLMs) and chatbot agents are known to provide wrong outputs at times, and it was recently found that this can never be fully prevented. Hence, uncertainty quantification plays a crucial role, aiming to quantify the level of ambiguity in either one overall n…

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

- **[UP-VLA: A Unified Understanding and Prediction Model for Embodied Agent](https://arxiv.org/abs/2501.18867)**
  - *Jian-Ke Zhang, Yanjiang Guo, Yu-Cheng Hu et al.*
  - **ICML 2025** · `2025-01-30`
  - Recent advancements in Vision-Language-Action (VLA) models have leveraged pre-trained Vision-Language Models (VLMs) to improve the generalization capabilities. VLMs, typically pre-trained on vision-language understanding tasks, provide rich semantic knowledge and reasoning abilit…

- **[RepoAudit: An Autonomous LLM-Agent for Repository-Level Code Auditing](https://arxiv.org/abs/2501.18160)**
  - *Jin-Yao Guo, Cheng-Peng Wang, Xiang-Zhe Xu et al.*
  - **ICML 2025** · `2025-01-30`
  - Code auditing is the process of reviewing code with the aim of identifying bugs. Large Language Models (LLMs) have demonstrated promising capabilities for this task without requiring compilation, while also supporting user-friendly customization. However, auditing a code reposito…


### ICLR

- **[HER-Bench: Can Agents Build and Evolve a Research Agent Harness?](https://arxiv.org/abs/2612.09903v1)**
  - *Haolun Li, Peixuan Han, Jiaxuan You*
  - **ICLR** · `2026-12-06`
  - We introduce HER-Bench (Harness Evolution for Research), a benchmark evaluating the ability of LLM agents to build and evolve the harness that drives another LLM agent through research tasks. A builder, i.e., an LLM working inside an agent harness, writes an executor harness from…

- **[M2-Miner: Multi-Agent Enhanced MCTS for Mobile GUI Agent Data Mining](https://arxiv.org/abs/2602.05429)**
  - *Rui Lv, Juncheng Mo, Tian-Yi Chu et al.*
  - **ICLR 2026** · `2026-02-05`
  - Graphical User Interface (GUI) agent is pivotal to advancing intelligent human-computer interaction paradigms. Constructing powerful GUI agents necessitates the large-scale annotation of high-quality user-behavior trajectory data (i.e., intent-trajectory pairs) for training. Howe…

- **[RedCodeAgent: Automatic Red-teaming Agent against Diverse Code Agents](https://arxiv.org/abs/2510.02609)**
  - *Cheng-Quan Guo, Chulin Xie, Yu Yang et al.*
  - **ICLR 2025** · `2025-10-02`
  - Code agents have gained widespread adoption due to their strong code generation capabilities and integration with code interpreters, enabling dynamic execution, debugging, and interactive programming capabilities. While these advancements have streamlined complex workflows, they…

- **[GTA1: GUI Test-time Scaling Agent](https://arxiv.org/abs/2507.05791)**
  - *Yan Yang, Dongxu Li, Yu-Tong Dai et al.*
  - **ICLR 2025** · `2025-07-08`
  - Graphical user interface (GUI) agents autonomously complete tasks across platforms (\eg, Linux) by sequentially decomposing user instructions into action proposals that iteratively interact with visual elements in the evolving environment. However, two main challenges arise: i) p…

- **[OpenAgentSafety: A Comprehensive Framework for Evaluating Real-World AI Agent Safety](https://arxiv.org/abs/2507.06134)**
  - *Sanidhya Vijayvargiya, Aditya Bharat Soni, Xuhui Zhou et al.*
  - **ICLR 2025** · `2025-07-08`
  - Recent advances in AI agents capable of solving complex, everyday tasks, from scheduling to customer service, have enabled deployment in real-world settings, but their possibilities for unsafe behavior demands rigorous evaluation. While prior benchmarks have attempted to assess a…

- **[Toward Efficient Exploration by Large Language Model Agents](https://arxiv.org/abs/2504.20997)**
  - *Dilip Arumugam, T. Griffiths*
  - **ICLR 2025** · `2025-04-29`
  - A burgeoning area within reinforcement learning (RL) is the design of sequential decision-making agents centered around large language models (LLMs). While autonomous decision-making agents powered by modern LLMs could facilitate numerous real-world applications, such successes d…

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

- **[GUI-Robust: A Comprehensive Dataset for Testing GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2506.14477)**
  - *Jingqin Yang, Zhi-Gang Song, Jia-Wei Chen et al.*
  - **KDD 2025** · `2025-06-17`
  - The development of high-quality datasets is crucial for benchmarking and advancing research in Graphical User Interface (GUI) agents. Despite their importance, existing datasets are often constructed under idealized conditions, overlooking the diverse anomalies frequently encount…


### ACL

- **[MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding](https://arxiv.org/abs/2612.11687)**
  - *Amir Aghdam, Shawn Bonk, Mahdi Alizadeh*
  - **ACL** · 🤗 · `2026-12-07`
  - Procedure coding turns each operative note into Current Procedural Terminology (CPT) codes that determine reimbursement and compliance, so every code must follow from documented facts and obey interacting billing rules that change every year. We present MedNav, which grounds larg…

- **[BioMedEureka: Turning Real-World Patient Journeys Into A Self-Improving Biomedical Discovery Engine](https://arxiv.org/abs/2612.10515v1)**
  - *Alejandro Lozano, Jeya Maria Jose Valanarasu, Peniel Argaw et al.*
  - **ACL** · `2026-12-07`
  - In this paper, we present BiomedEureka, a self-improving agentic AI framework that aims to turn population-scale real-world patient data from passive observations into an active discovery engine. The key idea is to leverage real-world clinical outcomes as verifiable rewards in re…

- **[Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation](https://arxiv.org/abs/2612.10228v1)**
  - *Zhiyuan Xu, Yaosheng Liu*
  - **ACL** · `2026-12-07`
  - Prevailing Vision-Language-Action (VLA) paradigms assume dexterous manipulation requires thousands of in-domain robot teleoperation trajectories or policy fine-tuning. Meanwhile, generalist 3D video game foundation agents -- pretrained purely on thousands of hours of commercial P…

- **[Playground Platform: Exploring Verification Stacks for Agentic Science in the Wild](https://arxiv.org/abs/2612.10165v1)**
  - *Shigang Ou, Mingjun Xu, Linfeng Zhang et al.*
  - **ACL** · `2026-12-07`
  - Building systems that can carry out scientific research is a central goal of AI. While frontier agents are approaching saturation on many benchmarks, scientific workflows often require open access to tools, data, compute, and human collaboration before expensive verification, mak…

- **[Distributed Natural Policy Gradient Primal-Dual Methods for Constrained Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.10422v1)**
  - *Chenhua Fan, Xuanyu Cao, Honghao Wei*
  - **ACL** · `2026-12-07`
  - Multi-agent systems arise in many real-world applications, including connected vehicles, robot teams, and wireless networks. Distributed reinforcement learning enables agents in these systems to learn coordinated policies using local observations and communication with their neig…

- **[Equip, Don't Replace: Query-Time Memory Organisation with Retrieval as a Tool](https://arxiv.org/abs/2612.09750v1)**
  - *Kuanyan Zhu, Jingbiao Mei, Bill Byrne*
  - **ACL** · `2026-12-06`
  - A personal AI assistant must answer questions whose evidence lies scattered across years of its user's photographs, videos, and emails. On ATM-Bench, the first benchmark for this setting, state-of-the-art memory systems obtain answer-quality scores (QS) below 20, as assessed by t…

- **[Trace Triage: Learning to Route Recovery for Failed Agent Executions](https://arxiv.org/abs/2612.09291v1)**
  - *Akash Bonagiri, Kavin Agarwal, Fahim Islam et al.*
  - **ACL** · `2026-12-06`
  - We introduce Trace Triage, the task of predicting a recovery action for a failed LLM-based execution trace. Our six-action taxonomy covers local repair, retry, replan, retrieve-more, tool-fix, and escalate. We release 1,212 failed traces spanning mathematical reasoning, code gene…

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

- **[Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents](https://arxiv.org/abs/2601.01885)**
  - *Yi Yu, Liu-Yi Yao, Yue-Xiang Xie et al.*
  - **ACL 2026** · `2026-01-05`
  - Large language model (LLM) agents face fundamental limitations in long-horizon reasoning due to finite context windows, making effective memory management critical. Existing methods typically handle long-term memory (LTM) and short-term memory (STM) as separate components, relyin…

- **[Memory-R1: Enhancing Large Language Model Agents to Manage and Utilize Memories via Reinforcement Learning](https://arxiv.org/abs/2508.19828)**
  - *Si-Kuan Yan, Xiu-Feng Yang, Zuchao Huang et al.*
  - **ACL 2025** · `2025-08-27`
  - Large Language Models (LLMs) have demonstrated impressive capabilities across a wide range of NLP tasks, but they remain fundamentally stateless, constrained by limited context windows that hinder long-horizon reasoning. Recent efforts to address this limitation often augment LLM…

- **[R-VLM: Region-Aware Vision Language Model for Precise GUI Grounding](https://arxiv.org/abs/2507.05673)**
  - *Joonhyung Park, Peng Tang, Sagnika Das et al.*
  - **ACL 2025** · `2025-07-07`
  - Visual agent models for automating human activities on Graphical User Interfaces (GUIs) have emerged as a promising research direction, driven by advances in large Vision Language Models (VLMs). A critical challenge in GUI automation is the precise grounding of interface elements…

- **[LPO: Towards Accurate GUI Agent Interaction via Location Preference Optimization](https://arxiv.org/abs/2506.09373)**
  - *Jiaqi Tang, Yu Xia, Yi-Feng Wu et al.*
  - **ACL 2025** · `2025-06-11`
  - The advent of autonomous agents is transforming interactions with Graphical User Interfaces (GUIs) by employing natural language as a powerful intermediary. Despite the predominance of Supervised Fine-Tuning (SFT) methods in current GUI agents for achieving spatial localization,…

- **[GUI-explorer: Autonomous Exploration and Mining of Transition-aware Knowledge for GUI Agent](https://arxiv.org/abs/2505.16827)**
  - *Bin Xie, Rui Shao, Gong-Wei Chen et al.*
  - **ACL 2025** · `2025-05-22`
  - GUI automation faces critical challenges in dynamic environments. MLLMs suffer from two key issues: misinterpreting UI components and outdated knowledge. Traditional fine-tuning methods are costly for app-specific knowledge updates. We propose GUI-explorer, a training-free GUI ag…

- **[Sentient Agent as a Judge: Evaluating Higher-Order Social Cognition in Large Language Models](https://arxiv.org/abs/2505.02847)**
  - *Bang Zhang, Ruo-Tian Ma, Qing-Xuan Jiang et al.*
  - **ACL 2025** · `2025-05-01`
  - Assessing how well a large language model (LLM) understands human, rather than merely text, remains an open challenge. To bridge the gap, we introduce Sentient Agent as a Judge (SAGE), an automated evaluation framework that measures an LLM's higher-order social cognition. SAGE in…

- **[DocAgent: A Multi-Agent System for Automated Code Documentation Generation](https://arxiv.org/abs/2504.08725)**
  - *Dayu Yang, Antoine Simoulin, Xin Qian et al.*
  - **ACL 2025** · `2025-04-11`
  - High-quality code documentation is crucial for software development especially in the era of AI. However, generating it automatically using Large Language Models (LLMs) remains challenging, as existing approaches often produce incomplete, unhelpful, or factually incorrect outputs…

- **[Does Chain-of-Thought Reasoning Help Mobile GUI Agent? An Empirical Study](https://arxiv.org/abs/2503.16788)**
  - *Li Zhang, Longxi Gao, Meng-Qi Xu*
  - **ACL 2025** · `2025-03-21`
  - Reasoning capabilities have significantly improved the performance of vision-language models (VLMs) in domains such as mathematical problem-solving, coding, and visual question-answering. However, their impact on real-world applications remains unclear. This paper presents the fi…

- **[FACT-AUDIT: An Adaptive Multi-Agent Framework for Dynamic Fact-Checking Evaluation of Large Language Models](https://arxiv.org/abs/2502.17924)**
  - *Hongzhan Lin, Yang Deng, Yuxuan Gu et al.*
  - **ACL 2025** · `2025-02-25`
  - Large Language Models (LLMs) have significantly advanced the fact-checking studies. However, existing automated fact-checking evaluation methods rely on static datasets and classification metrics, which fail to automatically evaluate the justification production and uncover the n…

- **[METAL: A Multi-Agent Framework for Chart Generation with Test-Time Scaling](https://arxiv.org/abs/2502.17651)**
  - *Bing-Xuan Li, Yi-Wei Wang, Jiu-Xiang Gu et al.*
  - **ACL 2025** · `2025-02-24`
  - Chart generation aims to generate code to produce charts satisfying the desired visual properties, e.g., texts, layout, color, and type. It has great potential to empower the automatic professional report generation in financial analysis, research presentation, education, and hea…

- **[Towards a Design Guideline for RPA Evaluation: A Survey of Large Language Model-Based Role-Playing Agents](https://arxiv.org/abs/2502.13012)**
  - *Chao-Ran Chen, Bingsheng Yao, Ruishi Zou et al.*
  - **ACL 2025** · `2025-02-18`
  - Role-Playing Agent (RPA) is an increasingly popular type of LLM Agent that simulates human-like behaviors in a variety of tasks. However, evaluating RPAs is challenging due to diverse task requirements and agent designs. This paper proposes an evidence-based, actionable, and gene…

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

- **[AgentGym: Evaluating and Training Large Language Model-based Agents across Diverse Environments](https://aclanthology.org/2025.acl-long.1355.pdf)**
  - *Zhi-Heng Xi, Yi-Wen Ding, Wen-Xiang Chen et al.*
  - **ACL 2025**
  - Large language models (LLMs) have emerged as a promising foundation to build generally-capable agents (LLM-based agents) that can handle multi-turn decision-making tasks across various environments. However, the community lacks a unified interactive framework that covers diverse…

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

- **[How Many Pixels Is a Digit Worth? Place-Aware Coordinate Entropy for GUI Agent Confidence Estimation](https://arxiv.org/abs/2609.24277)**
  - *Yunxiang Li, Xi-Xin Wu, Helen M. Meng*
  - **EMNLP 2026** · `2026-09-21`
  - GUI agents predict click coordinates as digit-token sequences, while click correctness depends on whether the resulting coordinates fall within the target bounding box. This creates place-value asymmetry: uncertainty in higher-place digits often has a greater effect on click corr…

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

- **[Code Like Humans: A Multi-Agent Solution for Medical Coding](https://arxiv.org/abs/2509.05378)**
  - *Andreas Geert Motzfeldt, Joakim Edin, Casper L. Christensen et al.*
  - **EMNLP 2025** · `2025-09-04`
  - In medical coding, experts map unstructured clinical notes to alphanumeric codes for diagnoses and procedures. We introduce Code Like Humans: a new agentic framework for medical coding with large language models. It implements official coding guidelines for human experts, and it…

- **[KG-RAG: Enhancing GUI Agent Decision-Making via Knowledge Graph-Driven Retrieval-Augmented Generation](https://arxiv.org/abs/2509.00366)**
  - *Ziyi Guan, Jason Chun Lok Li, Zhi-Jian Hou et al.*
  - **EMNLP 2025** · `2025-08-30`
  - Despite recent progress, Graphic User Interface (GUI) agents powered by Large Language Models (LLMs) struggle with complex mobile tasks due to limited app-specific knowledge. While UI Transition Graphs (UTGs) offer structured navigation representations, they are underutilized due…

- **[ScreenCoder: Advancing Visual-to-Code Generation for Front-End Automation via Modular Multimodal Agents](https://arxiv.org/abs/2507.22827)**
  - *Yi-Lei Jiang, Yaozhi Zheng, Yuxuan Wan et al.*
  - **EMNLP 2025** · `2025-07-30`
  - Automating the transformation of user interface (UI) designs into front-end code holds significant promise for accelerating software development and democratizing design workflows. While multimodal large language models (MLLMs) can translate images to code, they often fail on com…

- **[LMR-BENCH: Evaluating LLM Agent's Ability on Reproducing Language Modeling Research](https://arxiv.org/abs/2506.17335)**
  - *Shuo Yan, Ruochen Li, Ziming Luo et al.*
  - **EMNLP 2025** · `2025-06-19`
  - Large language model (LLM) agents have demonstrated remarkable potential in advancing scientific discovery. However, their capability in the fundamental yet crucial task of reproducing code from research papers, especially in the NLP domain, remains underexplored. This task inclu…

- **[Understanding GUI Agent Localization Biases through Logit Sharpness](https://arxiv.org/abs/2506.15425)**
  - *Xing-Jian Tao, Yi-Wei Wang, Yu-Jun Cai et al.*
  - **EMNLP 2025** · `2025-06-18`
  - Multimodal large language models (MLLMs) have enabled GUI agents to interact with operating systems by grounding language into spatial actions. Despite their promising performance, these models frequently exhibit hallucinations-systematic localization errors that compromise relia…

- **[BacktrackAgent: Enhancing GUI Agent with Error Detection and Backtracking Mechanism](https://arxiv.org/abs/2505.20660)**
  - *Qinzhuo Wu, Peng-Zhi Gao, Wei Liu et al.*
  - **EMNLP 2025** · `2025-05-27`
  - Graphical User Interface (GUI) agents have gained substantial attention due to their impressive capabilities to complete tasks through multiple interactions within GUI environments. However, existing agents primarily focus on enhancing the accuracy of individual actions and often…

- **[TrojanStego: Your Language Model Can Secretly Be A Steganographic Privacy Leaking Agent](https://arxiv.org/abs/2505.20118)**
  - *Dominik Meier, Jan Philip Wahle, Paul Röttger et al.*
  - **EMNLP 2025** · `2025-05-26`
  - As large language models (LLMs) become integrated into sensitive workflows, concerns grow over their potential to leak confidential information. We propose TrojanStego, a novel threat model in which an adversary fine-tunes an LLM to embed sensitive context information into natura…

- **[Runaway is Ashamed, But Helpful: On the Early-Exit Behavior of Large Language Model-based Agents in Embodied Environments](https://arxiv.org/abs/2505.17616)**
  - *Qingyu Lu, Liang Ding, Siyi Cao et al.*
  - **EMNLP 2025** · `2025-05-23`
  - Agents powered by large language models (LLMs) have demonstrated strong planning and decision-making capabilities in complex embodied environments. However, such agents often suffer from inefficiencies in multi-turn interactions, frequently trapped in repetitive loops or issuing…

- **[WebEvolver: Enhancing Web Agent Self-Improvement with Coevolving World Model](https://arxiv.org/abs/2504.21024)**
  - *Tianqing Fang, Hong-Ming Zhang, Zhi-Song Zhang et al.*
  - **EMNLP 2025** · `2025-04-23`
  - Agent self-improvement, where the backbone Large Language Model (LLM) of the agent are trained on trajectories sampled autonomously based on their own policies, has emerged as a promising approach for enhancing performance. Recent advancements, particularly in web environments, f…

- **[VerifiAgent: a Unified Verification Agent in Language Model Reasoning](https://arxiv.org/abs/2504.00406)**
  - *Jiuzhou Han, W. Buntine, Ehsan Shareghi*
  - **EMNLP 2025** · `2025-04-01`
  - Large language models demonstrate remarkable reasoning capabilities but often produce unreliable or incorrect responses. Existing verification methods are typically model-specific or domain-restricted, requiring significant computational resources and lacking scalability across d…

- **[Generator-Assistant Stepwise Rollback Framework for Large Language Model Agent](https://arxiv.org/abs/2503.02519)**
  - *Xingzuo Li, Ke-Hai Chen, Yunfei Long et al.*
  - **EMNLP 2025** · `2025-03-04`
  - Large language model (LLM) agents typically adopt a step-by-step reasoning framework, in which they interleave the processes of thinking and acting to accomplish the given task. However, this paradigm faces a deep-rooted one-pass issue whereby each generated intermediate thought…

- **[Agent Laboratory: Using LLM Agents as Research Assistants](https://arxiv.org/abs/2501.04227)**
  - *Samuel Schmidgall, Yu-Sheng Su, Ze Wang et al.*
  - **EMNLP 2025** · `2025-01-08`
  - Historically, scientific discovery has been a lengthy and costly process, demanding substantial time and resources from initial conception to final results. To accelerate scientific discovery, reduce research costs, and improve research quality, we introduce Agent Laboratory, an…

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

- **[DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](https://arxiv.org/abs/2612.10884)**
  - *Dongyang Fan, Alex Gronskiy, JP Vasseur et al.*
  - 🤗 Featured · `2026-12-07`
  - We present a large-scale study of agentic memory on $\textbf{DejaVuBench}$, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API workflows, operational ticketing, algorithmic optimization, and software engineering. We evaluate two forms…

- **[Nanolize Code with Agents](https://arxiv.org/abs/2612.10354)**
  - *Yukang Chen, Weian Mao, Yi Ge et al.*
  - 🤗 Featured · `2026-12-07`
  - Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify an…

- **[ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration](https://arxiv.org/abs/2612.10424)**
  - *Keda Tao, Yuxuan Wang, Zhenghao Xing et al.*
  - 🤗 Featured · `2026-12-07`

- **[LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction](https://arxiv.org/abs/2612.11071)**
  - *Xiaofeng Mao, Peijia Lin, Shaohao Rui et al.*
  - 🤗 Featured · `2026-12-07`

- **[MiniMax-M4: Scaling Model Intelligence Under Compute Constraints](https://arxiv.org/abs/2612.11484)**
  - *MiniMax, Alan Shen, An Chen et al.*
  - 🤗 Featured · `2026-12-07`
  - We present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window. To continue scaling model intelligence, we maximize compute efficiency through deep model-system…

- **[Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?](https://arxiv.org/abs/2612.10511)**
  - *Han Wu, Lu Zhang, Jihao Gu et al.*
  - 🤗 Featured · `2026-12-07`
  - As frontier AI agents advance on financial QA and structured workbook tasks, maintaining benchmark headroom while staying grounded in real-world economic work remains a central challenge; we show that forward, first-principles construction -- faithfully reproducing core instituti…

- **[Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages](https://arxiv.org/abs/2612.10041)**
  - *Krzysztof Ociepa, Łukasz Flis, Krzysztof Wróbel et al.*
  - 🤗 Featured · `2026-12-06`
  - We present Bielik 11B v3.2, a multilingual post-training iteration of the Bielik 11B v3 series. It delivers improvements in language understanding, reasoning, instruction following, tool use, and agentic capabilities without increasing the model size. It is built on the depth-ups…

- **[SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning](https://arxiv.org/abs/2612.09018)**
  - *Yuxin Wang, Zhenxing Mi, Tianyuan Qu et al.*
  - 🤗 Featured · `2026-12-05`
  - As vision-language models (VLMs) become increasingly capable of using tools, VLM-based agents can solve spatial reasoning problems by invoking 3D reconstruction systems, perception models, and other tools. Most existing agents, however, interleave planning and execution within on…

- **[VerticalExploit: Will Agents Exploit to Finish the Job?](https://arxiv.org/abs/2612.08340)**
  - *Haolin Chen, Frank Wang, Leon Qi et al.*
  - 🤗 Featured · `2026-12-04`

- **[LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents](https://arxiv.org/abs/2612.04831)**
  - *Yi Wang*
  - 🤗 Featured · `2026-12-03`

- **[Self-Improving Embodied Agents: Making the Leap from Virtual to Real Worlds](https://arxiv.org/abs/2611.39809)**
  - *Chang Dong, Jiatong Xia, Wenxuan Song et al.*
  - 🤗 Featured · `2026-12-02`

- **[RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?](https://arxiv.org/abs/2612.00957)**
  - *Bingxuan Li, Siqi Song, Rui Yang et al.*
  - 🤗 Featured · `2026-12-01`

- **[ClickWise: From Target Presence to Actionability in GUI Grounding](https://arxiv.org/abs/2612.11116)**
  - *Yoonsik Park, Doohyuk Jang, Hyun Ryu et al.*
  - 🤗 · `2026-12-07`
  - GUI agents complete tasks by grounding each instruction to a click. Each click sets up the screen for the next step, so one wrong click can derail the whole task. An agent must therefore know not only where to click but also when not to click. However, existing grounding benchmar…

- **[CrossReplay: Prefix Caching Across Hybrid Language Models](https://arxiv.org/abs/2612.10955)**
  - *Zimo Zhang, Yirui Liu, Zhan Qin et al.*
  - 🤗 · `2026-12-07`
  - In multi-agent workflows, transferring internal states during cross-model communication can spare the receiving model from repeating prefill over context already processed by the sender. For hybrid models, however, existing transfer methods require recurrent states that may be un…

- **[PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News](https://arxiv.org/abs/2612.10880)**
  - *Yushan Wei, Yimeng Chen, Jen-tse Huang et al.*
  - 🤗 · `2026-12-07`
  - As large language models (LLMs) become embedded across news production and distribution, including writing, editing, agentic journalism, and recommendation systems, they increasingly shape the emotional framing through which news influences public perception and interpretation. W…

- **[Proximal Actor-Critic](https://arxiv.org/abs/2612.10857)**
  - *Zikang Shan, Han Zhong, Xiaoyu Chen et al.*
  - 🤗 · `2026-12-07`
  - Credit assignment drives sample efficiency in reinforcement learning (RL), especially as large language model (LLM) RL shifts toward long-horizon, multi-turn tool use. Although actor-critic methods address credit assignment via a learned value model, critics are largely abandoned…

- **[HIVE: Graph-Valued Probabilistic Latent Memory for Cooperative Multi-Agent Language Models](https://arxiv.org/abs/2612.11675v1)**
  - *Omer Haq*
  - `2026-12-07`
  - Beyond scaling individual model capacity, we investigate scaling intelligence through learned organization, coordination, and collective adaptation. Multi-agent language model systems typically communicate by decoding internal representations into language and re-encoding the res…

- **[Customizing Agents from Past Trajectories: An Interaction Design Space and Self-Grounded Probe](https://arxiv.org/abs/2612.11660v1)**
  - *Ningzhi Tang, Runxiang Cheng, Alan Ross et al.*
  - `2026-12-07`
  - Developers increasingly customize their AI coding agents by mining past session trajectories to generate rules in agent context files (e.g., AGENTS.md) and skills. While the technical pipeline for this is well explored, the interaction design of deploying such pipelines to users…

- **[Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining](https://arxiv.org/abs/2612.11626v1)**
  - *Mohammad Jaminur Islam, Saminur Islam*
  - `2026-12-07`
  - Offline reinforcement learning trains an agent from a fixed record of past experience. When part of that record must later be deleted, the target is the agent that retraining on the remaining data alone would produce. Retraining is expensive, so recent unlearning methods adjust t…

- **[When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift](https://arxiv.org/abs/2612.11614v1)**
  - *Jinmyeong An, Solee Im, Seonjeong Hwang*
  - `2026-12-07`
  - Memory-augmented web agents reuse knowledge from past trajectories, but changes to interfaces and workflows can make this knowledge stale and misleading. We introduce WebArena-Drift, a controlled diagnostic benchmark that changes UI elements and workflow transitions while preserv…

- **[Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026](https://arxiv.org/abs/2612.11607v1)**
  - *Xavier Bellekens*
  - `2026-12-07`
  - The emergence of agentic offensive frameworks, i.e., open-source tools which hand the conduct of an intrusion to a large language model, was a remarkable development which, in the second half of 2026, moved from research prototypes to the routine tooling of cyber-criminals and st…

- **[Beyond Error Detection: Uncertainty Reveals Repairability at Tool-Selection Boundaries](https://arxiv.org/abs/2612.11599v1)**
  - *Wenrui Xu*
  - `2026-12-07`
  - LLM agents that use tools increasingly rely on escalation guided by uncertainty to decide when a stronger LLM should replace a base LLM's action. However, uncertainty indicates where intervention may be needed, not whether it will help: replacement may Repair an error, repeat the…

- **[LLM agents refine a single-site water model](https://arxiv.org/abs/2612.11592v1)**
  - *Alexander Zhao, Achuth Chandrasekhar, Dariush M. Heiranian et al.*
  - `2026-12-07`
  - Automated fitting can tune the parameters of an interatomic potential, but changing its functional form requires diagnosing why a model fails. We report a proof of concept in which large language model (LLM) agents refine the single-site mW water potential through repeated cycles…

- **[Obfuscation as the Next Stage of Prompt Injections](https://arxiv.org/abs/2612.11588v1)**
  - *Andrei Baroian, Jie Zhang, Avital Shafran et al.*
  - `2026-12-07`
  - Prompt injection attacks are typically written in plain text, so anyone who finds one can read what it does. Malware started out the same way, but improved defenses pushed attackers toward ever more sophisticated obfuscation. We show that promptware will follow the same path. We…

- **[The Evolution of the Artificial Pin Factory: Selection Spreads a Division of Labor Among Large Language-Model Agents Where It Pays](https://arxiv.org/abs/2612.11587v1)**
  - *Kevin Vallier, Alejandro Bernardin, Kaveh Pourvand et al.*
  - `2026-12-07`
  - Our hopes of aligning AI agents with human goals increasingly depend on how their interactions with one another are organized. Yet the organization of AI-to-AI networks will be too complex to design directly. Any viable solution to the alignment problem would have to rely to a ve…

- **[What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction](https://arxiv.org/abs/2612.11568v1)**
  - *Yang Liu, Bo Wang, Enxi Wang et al.*
  - `2026-12-07`
  - AI assistants often produce on-topic responses packed with content outside a user's immediate attention, forcing users to sift for what matters. This attention misalignment creates substantial communication friction and collaborative cost. To study this problem, we formulate the…

- **[Decentralized Planning-Coordination Refinement via Exploration of Temporary Constraint Violations](https://arxiv.org/abs/2612.11549v1)**
  - *Chuhao Qin, Srijoni Majumdar, Evangelos Pournaras*
  - `2026-12-07`
  - From factory scheduling to robot fleets, many AI systems rely on autonomous agents that pursue individual preferences while competing for limited resources. Their success depends not only on how well agents coordinate, but also on the alternatives they generate before coordinatio…

- **[AI Safety: How Would We Know? Optimization, Evidence, and Assurance](https://arxiv.org/abs/2612.11547v1)**
  - *Zachary Robertson*
  - `2026-12-07`
  - How do we know if an AI system is actually safe: not just in principle or a benchmark, but under deployment and optimization pressure? This book explores this question from the point of view of assurance: developing and assessing arguments for safety claims under explicit assumpt…

- **[Make no mistakes: Autonomous companies in the wild](https://arxiv.org/abs/2612.11474v1)**
  - *Spencer Sunwoo Hong, Sagar Chethan Kumar*
  - `2026-12-07`
  - Companies run autonomously by agents are no longer hypothetical. Because compute can now multiply companies, we expect them to compete for human demand. Winning in the market then becomes a test of a model's capabilities as both a visionary and a manager. We ran seven such compan…

- **[ACUC-FM: Anchored Contextual UtilityCalibrated Flow Matching for Multi-Agent Interactive Trajectory Prediction](https://arxiv.org/abs/2612.11458v1)**
  - *Yanping Wu, Edmond S. L Ho, Dezong Zhao et al.*
  - `2026-12-07`
  - Human-robot interaction and collective behavior understanding draw on multi-agent trajectory prediction in applications such as robot navigation among pedestrians and sports motion analysis. To capture uncertainty in motion prediction, flow matching offers a generative framework…

- **[Valid only where tested: language-model agents revising a pumped-loop digital twin for energy systems](https://arxiv.org/abs/2612.11456v1)**
  - *Samrendra Roy, Yoon Pyo Lee, Kazuma Kobayashi et al.*
  - `2026-12-07`
  - Digital twins of energy systems, from reactor coolant loops to cooling-water, pumped-storage and district-heating networks, drift as geometry, valves and hardware change. We demonstrate TWINE (Twin With INdependent Evidence), a human-supervised workflow in which language-model ag…

- **[Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration](https://arxiv.org/abs/2612.11426v1)**
  - *Yuanyu Fu, Ruicheng Ma, Yuyuan Feng et al.*
  - `2026-12-07`
  - Large Language Model (LLM)-based agents struggle with complex, long-horizon tasks due to bounded context windows, narrow reasoning trajectories, and limited self-correction. Multi-agent systems address these limitations through collaborative intelligence, defined as the system-le…

- **[Code2LiveDeck: Agentic Generation of Dynamic Presentations](https://arxiv.org/abs/2612.11425v1)**
  - *Ruize Ma, Haosheng Zuo, Mingyu Pei et al.*
  - `2026-12-07`
  - Existing presentation generation systems focus on static slide appearance, overlooking the animations and interactions of live presentations. While recent code-to-video agents use executable programs to create dynamic visuals, they produce non-interactive videos rather than decks…

- **[VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments](https://arxiv.org/abs/2612.11416v1)**
  - *Tiancheng Zhao, Peng Liu, Yibo Ma et al.*
  - `2026-12-07`
  - Multimodal agents operating in digital and physical environments must repeatedly choose among alternatives grounded in the current observation, from interface elements on a screen to feasible robot trajectories. We introduce VLX-Decide, a System 1 decision model that maps an inst…

- **[SWE-Fuzz: Coding Agents Are Autonomous Software Fuzzers](https://arxiv.org/abs/2612.11350v1)**
  - *Doha Nam, Yihan Yang, Chenyuan Yang et al.*
  - `2026-12-07`
  - Software has become a cornerstone of modern society, making it critical to identify software bugs before they reach production systems. Fuzzing is one of the most widely adopted and powerful approaches for bug detection. While Large Language Models (LLMs) and agents have shown pr…

- **[Decompile to Learn: Self-Improving 3D Agents via Skill Distillation from Long-Horizon Trajectories](https://arxiv.org/abs/2612.11310v1)**
  - *Mengqi Zhou, Youtian Lin, Yikang Yang et al.*
  - `2026-12-07`
  - We introduce Decompile to Learn, a framework for skill-level recursive self-improvement in agentic 3D modeling. Through long-horizon decompilation, a coding agent constructs an executable 3D program from an image, video, or existing 3D model, recording its edits, the feedback it…

- **[Silent Unpairing: How Mid-Training Probes Break Same-Seed Comparisons and Can Enable Selection Bias](https://arxiv.org/abs/2612.11286v1)**
  - *Mingyu Du, Lu Han, Zhaoqi He et al.*
  - `2026-12-07`
  - Same-seed comparisons aim to control run-to-run variation in deep learning. An arm-specific mid-training probe can instead advance a random stream or data cursor later consumed by training, silently breaking the intended pairing. For state-pure probes in an otherwise identical de…

- **[Programmatic Discovery of Physical Dynamics](https://arxiv.org/abs/2612.11280v1)**
  - *Dennis G. Wilson, Robert Tjarko Lange, Aravinth Kulanthaivelu et al.*
  - `2026-12-07`
  - Science often advances when theory and measurement disagree. That theory, as a mathematical model or a computer simulation, has historically been written by hand. Machine learning can now fit data automatically, but the result is often a black box that predicts without providing…

- **[AgentCR: Self-Improving Agentic Recommendation by Evolving Decision Competence](https://arxiv.org/abs/2612.11277v1)**
  - *Wei Yang, Zihan Lin, Yiqun Chen et al.*
  - `2026-12-07`
  - Agentic recommendation introduces explicit preference cognition, semantic reasoning, and multi-agent collaboration into recommender systems. However, richer user understanding does not necessarily translate into effective recommendations, exposing a fundamental gap between prefer…

- **[ELLSA-Bench: Towards Omnimodal Benchmarking of Closed-Loop Human-Scene-Robot Interaction](https://arxiv.org/abs/2612.11226v1)**
  - *Renrui Zhang, Siyin Wang, Lei Ding et al.*
  - `2026-12-07`
  - Real-world human-robot interaction is inherently continuous, multimodal and situated: robots must perceive, communicate and act while coordinating with humans and the surrounding environment. Despite rapid progress in embodied models, few support real-time omnimodal interaction,…

- **[Terminal-Bench-Science: A Task-Level Analysis](https://arxiv.org/abs/2612.11203v1)**
  - *Jiahao Zhao, Fengwei Teng, Haoran Zhang et al.*
  - `2026-12-07`
  - AI agents could help researchers design more effective studies and accelerate scientific discovery. Terminal-Bench-Science 0.1 (TBS) provides a common benchmark grounded in research across five disciplines. Its combination of domain expertise and long-horizon reasoning creates an…

- **[Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs](https://arxiv.org/abs/2612.11187v1)**
  - *Xiang Zheng, Ning Xu*
  - `2026-12-07`
  - Pretrained AI weather models rival numerical weather prediction on medium-range forecasts, yet long autoregressive rollouts can drift seasonally, weaken ageostrophic circulations, damp small-scale kinetic energy, or blow up. Retraining with physical losses is costly, and gradient…

- **[Agentic Demand Curves: When Large Language Models Become Consumers](https://arxiv.org/abs/2612.11150v1)**
  - *Manon Reusens, Sofie Goethals, Nathalie Dens et al.*
  - `2026-12-07`
  - As AI agents increasingly make purchasing decisions on behalf of consumers, demand is no longer generated solely by humans. When consumer choices are delegated to Large Language Models (LLMs), a new class of economic decision-makers enters the market, potentially altering demand…

- **[Universal crystal structure determination from powder diffraction via deep learning and a closed-loop agentic framework](https://arxiv.org/abs/2612.11138v1)**
  - *Wendi Cai, Fanyang Mo*
  - `2026-12-07`
  - Determining three-dimensional crystal structures from powder X-ray diffraction (PXRD) is a longstanding inverse problem in chemistry and materials science, because one-dimensional projection erases reflection phases and overlaps diffraction peaks. Existing machine-learning solver…

- **[Code Currents: Visualizing Drift in How a Codebase Is Produced](https://arxiv.org/abs/2612.11109v1)**
  - *Camilo Chacón Sartori*
  - `2026-12-07`
  - Code-generating agents now build whole repositories faster than their changes can be read one by one, and the author on a commit no longer says what produced the code. Code Currents draws that process as a disc. Each file is an orbit and each commit a bead. Fixed scales let the d…

- **[RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design](https://arxiv.org/abs/2612.11103v1)**
  - *Dongzhan Zhou, Xinchi Zhou, Ming Yang et al.*
  - `2026-12-07`
  - Robot-use agents (RUAs) built on large language models solve diverse manipulation tasks without task-specific training, but remain too slow for practical deployment: a single episode often takes tens of minutes, with roughly 80% of total time spent in single-stream token decoding…

- **[Scaling Long-Horizon Cyber Red-Teaming Capabilities for Frontier LLMs](https://arxiv.org/abs/2612.11046v1)**
  - *Sheng Guo, Sheng He, Shuo Li et al.*
  - `2026-12-07`
  - In this paper, we provide the principled designs for scaling the red-teaming capabilities (e.g., long-horizon system penetration and exploitation) for frontier LLMs. Genuine cyber red-teaming requires an autonomous agent to operate strictly black-box against live production syste…

- **[CATS: Evaluating Agentic LLMs Without Rollouts via Capability-Aware Trajectory Scoring](https://arxiv.org/abs/2612.11019v1)**
  - *Wenkai Chen, Tianshu Li, Wenyong Huang et al.*
  - `2026-12-07`
  - Standard LLM agent evaluation relies on costly live rollouts that primarily capture coarse-grained agentic capabilities and are impractical for unadapted base models. Recent work replaces rollouts with static trajectory scoring via next-token prediction, yet still struggles with…

- **[Optimizing LLM Personas for the Two-Agent Divergent Association Task](https://arxiv.org/abs/2612.11008v1)**
  - *Hiroya Makino, Hiroyuki Sakai*
  - `2026-12-07`
  - Effective persona assignment in multi-agent LLMs remains unclear, especially for creativity tasks. We study this question using a two-agent setting for the Divergent Association Task (DAT), in which two LLM agents interact over two rounds and the final response is scored. We sear…

- **[EvoSVA: Evolutionary SVA Generation via Skill Learning from Verification Trajectories](https://arxiv.org/abs/2612.10971v1)**
  - *Wenbin Che, Hongce Zhang*
  - `2026-12-07`
  - Assertion-based verification (ABV) is widely used to verify the intended behavior of hardware designs. However, writing high-quality SystemVerilog Assertions (SVAs) remains labor-intensive and requires expertise in RTL semantics, temporal reasoning, and formal verification. Exist…

- **[GUAVA: GUiding Adaptation to Virtually Any Modality](https://arxiv.org/abs/2612.10961v1)**
  - *Michelle Li, Milan Ganai, Marco Pavone*
  - `2026-12-07`
  - The physical world contains a wide range of modalities that are largely absent from foundation model pre-training, many of which may never be represented in internet-scale datasets. While modern foundation models have demonstrated increasing effectiveness in limited-data settings…

- **[Executable Ontology: Assessing Applicability Limits on a Complex Temporal Task](https://arxiv.org/abs/2612.10909v1)**
  - *Alexander Boldachev*
  - `2026-12-07`
  - The aim of this work is to demonstrate that executable ontologies (using the boldsea system as an example) are applicable to a complex temporal task typically addressed with specialized software. boldsea is an event-based engine designed to interpret executable models of business…

- **[ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies](https://arxiv.org/abs/2612.10888v1)**
  - *Yuanhong Zheng*
  - `2026-12-07`
  - While modern video editors reliably handle conventional spatial and appearance edits, even frontier closed-source systems struggle on harder tasks requiring temporal choreography, causal reasoning, or reference-guided structural transfer. End-to-end text-to-pixel editors entangle…

- **[Approximating the Core: Algorithms, Hardness, and Applications to Pluralistic Alignment](https://arxiv.org/abs/2612.10875v1)**
  - *Soumyajit Pyne, Paritosh Verma*
  - `2026-12-07`
  - We study the existence and computation of fair allocations of divisible public goods, and present an application of our algorithms to pluralistic alignment, in particular, fairly combining the outputs of multiple language models. Our focus is on the core fairness notion and a str…

- **[Learning Editorial Decisions as Executable Caption Programs for Unscripted Entertainment](https://arxiv.org/abs/2612.10873v1)**
  - *Oh Hyun-Bin, Kazuki Shimada, Yuhta Takida et al.*
  - `2026-12-07`
  - In unscripted entertainment, editors add on-screen captions to convey dialogue, emphasize reactions, and comment on events. Producing these captions is labor-intensive: editors must repeatedly select moments, write the text, and coordinate its display times and visual appearance.…

- **[BDRL: Budget-Aware Dual-Fidelity Reinforcement Learning for De Novo Drug Design](https://arxiv.org/abs/2612.10870v1)**
  - *Guozheng Sun, Xiuyuan Hu, Guoqing Liu et al.*
  - `2026-12-07`
  - De novo drug design is a burgeoning frontier in AI for Science, where candidate molecules are typically optimized via computational predictions of protein--ligand binding affinities. A fundamental challenge in this domain is the inherent trade-off between the efficiency and accur…

- **[How to Train Your Swarm: Counterfactual Credit for Scalable Communication](https://arxiv.org/abs/2612.10834v1)**
  - *Xuefei Julie Wang, Yisong Yue*
  - `2026-12-07`
  - Agent swarms have demonstrated the ability to scale intelligence through parallel computation. In many systems, collaboration emerges from prompting or orchestrator training, and agents are rarely trained to communicate. We ask how much more effective swarms become when agents ar…

- **[When Failures Are Treated as Successes: A Contract-Guided Study of Agent Integrations](https://arxiv.org/abs/2612.10809v1)**
  - *Tairan Dan*
  - `2026-12-07`
  - When an agent framework converts a failed tool result between protocol and runtime formats, the converted object can keep its error text while the host framework treats the call as successful. Across nine conversion paths in five open-source implementations (Microsoft Agent Frame…

- **[RSI4S-Bench: Benchmarking Recursive Self-Improvement for Science](https://arxiv.org/abs/2612.10785v1)**
  - *Munan Ning, Yuwei Niu, Hao Li et al.*
  - `2026-12-07`
  - Long-horizon scientific research requires AI agents that collect data, run experiments, and refine their methods. Recursive self-improvement (RSI) extends this capability from improving scientific solutions to improving the programs that produce them, including the self-improver…

- **[Beyond the Final IC: Recording and Benchmarking the Process of LLM Alpha Mining with QBX](https://arxiv.org/abs/2612.10760v1)**
  - *Yichong Bai, Qi Wang, Zheng Xing et al.*
  - `2026-12-07`
  - Benchmarks of LLM alpha mining score one dimension: the quality of the signal an agent ends with. How the agent got there is rarely recorded: what it tried, what failed and why, what it cost, how much was repeated, how the winner was chosen, and whether the winner can be executed…

- **[Can't Be Done or Can't Do? Attributing Abstention in Decentralized Heterogeneous Multi-Agent Systems](https://arxiv.org/abs/2612.10746v1)**
  - *Guojun Zhu, Zhi Zhang, Xinyou Chen et al.*
  - `2026-12-07`
  - When an agent in multi-agent systems (MAS) abstains, other agents must judge whether the task cannot be done or the agent cannot do it. Blaming the task wrongly gives up an answerable task, and blaming the agent wrongly keeps the MAS asking until someone fabricates an answer. Exi…

- **[Alibaba Cloud DMS: An Agent-Native Gateway for Database Access Governance](https://arxiv.org/abs/2612.10717v1)**
  - *Jiajun Zhu, Tianzhen Wang, Bin Wu et al.*
  - `2026-12-07`
  - AI agents increasingly query and modify enterprise databases, requiring access governance across context retrieval, SQL verification, and execution. Existing tools enforce permissions or block unsafe requests, but rarely guide an agent's next step, recheck policies after confirma…

- **[TutelaBench: Evaluating the Safety of LLM Planners for Care Robots Among Simulated Humans](https://arxiv.org/abs/2612.10698v1)**
  - *Marlon May, Lisa Dargasz, Jessica Hassibi et al.*
  - `2026-12-07`
  - Large language models are increasingly proposed as high-level planners for assistant robots, including in caregiving. Existing embodied safety benchmarks place the agent in a world without people, where safety is defined as ``not doing dangerous things''. In care, however, failur…

- **[Assemble from Motifs: Efficient Training-Free MILP Instance Generation via Agentic Refinement](https://arxiv.org/abs/2612.10684v1)**
  - *Tianxing Yang, Hua Xu*
  - `2026-12-07`
  - Mixed-integer linear programming (MILP) instances are essential for developing and evaluating modern solvers, yet real-world datasets are often scarce and limited in coverage. Existing MILP instance generators typically reconstruct problem structures, require class-specific gener…

- **[Does Blocking One Action Help LLM Agents Learn Better Skills?](https://arxiv.org/abs/2612.10564v1)**
  - *Chirag Arora, Kartik Madan*
  - `2026-12-07`
  - A successful run can include steps the agent could have skipped. We test whether blocking one selected action during a second attempt helps a large language model learn a better skill. A skill in our study is a list of commands that can be run again. For each of 12 simulated task…

- **[RoboDeliberator: Benchmarking Agentic Cognitive Capabilities in Interactive Embodied Tasks](https://arxiv.org/abs/2612.10561v1)**
  - *Yuanshuai Li, Yuping Yan, Jiaqi Gu et al.*
  - `2026-12-07`
  - In embodied tasks, agents must link what they observe, what they remember, how they act, and when they verify. Yet overall task success alone cannot show whether a failure comes from basic interaction, one weak capability, or poor coordination across steps. We introduce RoboDelib…

- **[Setting, Topic, Target, and Goal: Modeling Contextual Applicability for Preference Memory Retrieval in LLM Agents](https://arxiv.org/abs/2612.10557v1)**
  - *Tao Yu, Deliang Wen, Ke Sun et al.*
  - `2026-12-07`
  - Long-term memory enables large language model (LLM) agents to retain user preferences and personalize assistance across interactions. However, a preference supported by historical dialogue may remain valid while requiring different treatment as the recipient, task, or goal change…

- **[BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks](https://arxiv.org/abs/2612.10537v1)**
  - *Yucheng Yuan, Shuying Cao, Fang Wu et al.*
  - `2026-12-07`
  - Can a language model write a working ML predictor, weight by weight, from what it knows? We introduce BioWSP, an agent harness and evaluation suite for biomedical weight-space programming (WSP). From a task card with no training examples, an agent writes every weight of a prescri…

- **[Rethinking Connectome Proofreading: An Evidence-Gathering Vision-Language Agent Surpasses Trained Detectors](https://arxiv.org/abs/2612.10489v1)**
  - *Weidong Guo, Jiaheng Dai, Hantao Zhang et al.*
  - `2026-12-07`
  - Proofreading, the correction of segmentation errors, is essential for reconstructing connectomes from electron microscopy (EM) and thus for understanding neural circuits. Existing methods classify fixed views of each candidate site with detectors trained on annotated errors, wher…

- **[Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?](https://arxiv.org/abs/2612.10458v1)**
  - *Denis Koterov, Anukriti Singh, Kasra Torshizi et al.*
  - `2026-12-07`
  - Autoresearch agents built on large language models (LLMs) improve software by proposing, testing, and merging changes to code. Recent work suggests that LLMs can also read and write neural network weights directly. We ask whether this weight-space programming extends to end-to-en…

- **[BizTrans-Bench: A Traceable, Layered Benchmark for Evaluating LLM Translation in Real-World Business Scenarios](https://arxiv.org/abs/2612.10447v1)**
  - *Yuanchang Luo, Duoyang Li, Hengchao Shang et al.*
  - `2026-12-07`
  - The translation capability of large language models (LLMs) has improved rapidly, with open-source models approaching closed-source performance on major language pairs such as Chinese-English. Real business translation, however, is far more varied than existing benchmarks: inputs…

- **[Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure](https://arxiv.org/abs/2612.10445v1)**
  - *Liang Su, David Chen, Jason Li et al.*
  - `2026-12-07`
  - Recursive self-improvement (RSI) for AI infrastructure asks whether AI agents can improve the software that AI models run on. We present Anydev-Auto, a self-improving system for Physical AI inference infrastructure built from a coding worker agent, a Verified Harness and an RSI l…

- **[Symmetry Reasoning for Lazy Conflict-Based Search in Multi-Agent Path Finding](https://arxiv.org/abs/2612.10429v1)**
  - *Elijah Lewis, Andy Li, Yue Zhang et al.*
  - `2026-12-07`
  - Lazy-CBS is a well-known algorithm for optimal MAPF that replaces conventional constraint-tree search with constraint programming and nogood learning -- strategies which can exponentially reduce the time required to find a solution. In this paper we consider improvements to Lazy-…

- **[RAIL: Rational- and Human-Anchored Inspection of Cognitive Bias in LLM Multi-Agent Systems](https://arxiv.org/abs/2612.10404v1)**
  - *Yiran Zhao, Lu Zhou, Ruyi Chen et al.*
  - `2026-12-07`
  - LLM-based multi-agent systems (MAS) are increasingly used in open-ended decision-making and simulation tasks, yet final outputs alone do not reveal whether their judgment, updating, negotiation, and action processes are reliable and aligned with application goals. Cognitive bias…

- **[AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents](https://arxiv.org/abs/2612.10395v1)**
  - *Jianbiao He, Dawei Wang, Ruofeng Yang et al.*
  - `2026-12-07`
  - AutoResearch Arena benchmarks end-to-end computational research using shared task specifications and adapters that preserve each agent framework's native workflow. Unlike evaluations that rely heavily on fixed baselines, our suite includes four from-scratch tasks and one with PPO…

- **[A Scalable Configuration-Search Framework for Multi-Agent Path Finding with Precedence Constraints](https://arxiv.org/abs/2612.10390v1)**
  - *Viraj Parimi, Brian C. Williams*
  - `2026-12-07`
  - Multi-Agent Path Finding with Precedence Constraints (MAPF-PC) requires agents to visit ordered goal sequences while satisfying arbitrary acyclic dependencies among goals. Existing MAPF-PC solvers coordinate complete single-agent paths with CBS-PC providing completeness and optim…

- **[Different Strokes for Different Folks: Memory Transformation Routing for LLM Agents](https://arxiv.org/abs/2612.10320v1)**
  - *Zhenyu Lei, Jundong Li*
  - `2026-12-07`
  - Long-term memory enables language agents to retain information beyond a bounded context window. Existing systems typically transform interaction histories through consolidation, augmentation, or relational structuring, applying a fixed transformation across queries. We show that…

- **[Relay-Router: A Model Routing System for Real-World Agents](https://arxiv.org/abs/2612.10269v1)**
  - *Pengfei Yao, Junhao Yu, Chuanrui Hu et al.*
  - `2026-12-07`
  - Model routing aims to deliver frontier agent quality at lower inference cost, yet routers calibrated on list prices and static single-turn benchmarks falter in real-world workflows. In practice, task bottlenecks often surface only after environment interaction, making upfront dis…

- **[Grounding Safety Principles in Task-Specific Constraints](https://arxiv.org/abs/2612.10243v1)**
  - *Xinpeng Shen*
  - `2026-12-07`
  - A tool-using agent can follow every rule it writes for a task and still violate the safety principle those rules were meant to preserve. We trace a single requirement from the agent's identification of the object and operation a principle governs, through the constraint it writes…

- **[Dynamic Consistent Proportionally Fair Clustering](https://arxiv.org/abs/2612.10239v1)**
  - *Evi Micha, Satish Panda, Vasilis Varsamis*
  - `2026-12-07`
  - Proportional fairness has recently emerged as a compelling notion of fairness in centroid-based clustering, ensuring that every sufficiently large group of agents is adequately represented by the selected centers. While prior work has established strong guarantees in static setti…

- **[OntologyBench: Benchmarking How Agents Construct, Utilize, and Refine Ontologies for Enterprise Data](https://arxiv.org/abs/2612.10226v1)**
  - *Yisen Gao, Boyi Zhang, Hong Ting Tsang et al.*
  - `2026-12-07`
  - Enterprise data agents increasingly rely on an ontology (a structured semantic layer specifying physical schemas, column mappings, and domain concepts) to reason over heterogeneous enterprise data. Although recent work automates ontology construction with large language models (L…

- **[Building a Contract-Guided Agent for Big Data at ByteDance: Evidence, Plans, and Verified Outcomes](https://arxiv.org/abs/2612.10222v1)**
  - *Bin Liu, Yilei Wang, Yifeng Lu et al.*
  - `2026-12-07`
  - Big-data agents must distinguish a plausible diagnosis from a supported cause, and a successful tool call from a completed task. We present a domain-specialized agent deployed at ByteDance that makes these distinctions through evidence, plan, and outcome contracts instantiated fr…

- **[Full Visibility Makes Agent Swarms Converge Prematurely](https://arxiv.org/abs/2612.10221v1)**
  - *Xiaoyang Cao, Yanlong Liu, Xuan Jiang et al.*
  - `2026-12-07`
  - Swarms of coding agents usually let every agent see the attempts and scores of all the others. Research on human groups suggests that such full visibility makes a group converge to one solution too early. We tested this in swarms of 32 coding agents working on a hard optimization…

- **[Which Tool Writes the Bytes? Measuring How AI Agents Produce PDF Documents](https://arxiv.org/abs/2612.10139v1)**
  - *Xingyu Shen, Ankit Raj, Huaiyu Guo et al.*
  - `2026-12-07`
  - Byte-level forensics of an AI agent's PDF sees mostly its writer (library, tool or code), not the model. We ran nine models as coding agents in five sandbox images, asking for whole documents, filled templates and new or edited versions of public issuer samples. We read the write…

- **[Realistic but Not Reactive? Decomposing How Learned World Models Predict the Effects of an Agent's Actions on Other Actors](https://arxiv.org/abs/2612.11367v1)**
  - *John Donaghy*
  - `2026-12-07`
  - We evaluate how accurately learned world models predict the effects of an agent's actions on other actors. Three simulator runs share an initial state and noise sequence. Comparing a planned action with a null action gives its total effect. Repeating the plan with other actors' d…

- **[Learn to Drive, Then Drive to Learn: Re-Querying World-Model Experts for One Closed-Loop Policy](https://arxiv.org/abs/2612.11204v1)**
  - *Yuhang Zhang, Shiyu Fang, Chengkai Xu et al.*
  - `2026-12-07`
  - Learning-based driving policies are commonly trained offline on expert demonstrations. Yet in closed-loop deployment, small action errors at each step will accumulate and eventually lead to states outside the expert data distribution. As such offline demonstrations cannot provide…

- **[SALT: Fail-Fast Session Admission for Prefix-Cached LLM Serving under Overload](https://arxiv.org/abs/2612.11196v1)**
  - *Jie Dai, Meng Hao, Weizhe Zhang et al.*
  - `2026-12-07`
  - Supercomputing centers and GPU clusters now operate LLM inference services for thousands of users, and agentic applications send them long, multi-turn sessions. Prefix caching makes these sessions cheap but forces a node's GPU memory to hold both the running requests and the cach…

- **[Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents](https://arxiv.org/abs/2612.10994v1)**
  - *Derek Li, Shaopeng Guo, Chen Zhong et al.*
  - `2026-12-07`
  - Environment scaling expands the set of executable tasks available for training terminal agents. We introduce Recursive Task Evolution (RTE), which uses a model's attempts on existing tasks to decide what to build next. A terminal agent's attempts can reveal operations it misses a…

- **[TxRCA-Bench: Evaluating Agentic Root-Cause Analysis of EVM Exploits from On-Chain Evidence](https://arxiv.org/abs/2612.10624v1)**
  - *Xiaohai Xu*
  - `2026-12-07`
  - DeFi exploit transactions offer a well-specified testbed for AI security agents because each incident pairs a deterministic, publicly auditable on-chain event with a documented root cause. We present TxRCA-Bench, a benchmark of 70 real-world EVM exploit transactions spanning eigh…

- **[End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions](https://arxiv.org/abs/2612.10434v1)**
  - *Rajat Bhattacharjya, Mike Heddes, Sing-Yao Wu et al.*
  - `2026-12-07`
  - The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum. While conventional split computing primarily distributes neural n…

- **[A Memory You Can't Recall Is No Memory at All: MEMENTO for Query-Agnostic KV Cache Compression in Multi-Turn Inference](https://arxiv.org/abs/2612.10360v1)**
  - *Liangzhao Chen, Hoang Anh Duy Le, Jianwen Xie et al.*
  - `2026-12-07`
  - In multi-turn agentic inference the information a turn needs can lie anywhere in a context that grows without bound across user requests and tool interactions, yet a limited budget forces the KV cache (the model's memory) to keep only the entries that look most important now, evi…

- **[Callboard: Agent-Assisted Venue Recommendation, Publication Planning and Deadline Tracking](https://arxiv.org/abs/2612.11364v1)**
  - *Fabian Lukassen, Christoph Weisser*
  - `2026-12-07`
  - Researchers choose publication venues, plan fallback options and track submission deadlines by hand, often before the dates of the next edition are announced. Callboard is an open-source web application that supports all three steps. Researchers describe their work, upload a draf…

- **[Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It](https://arxiv.org/abs/2612.11030v1)**
  - *Haoyu Wang, Zhiyu Yang, Zhen Wang et al.*
  - `2026-12-07`
  - Language agents are now given work that runs far longer than one context window. Such work depends on state, what has been received, decided and promised so far, and agent systems hold it by compacting the context and by letting the agent write files. Whether held state stays cor…

- **[When Do Agents Go Wrong: A Failure-Centric Evaluation of Agentic Systems](https://arxiv.org/abs/2612.10794v1)**
  - *Sujoy Nath, Aswini Kumar, Archana Yadav et al.*
  - `2026-12-07`
  - Large Language Model (LLM) based agentic systems are increasingly deployed for complex, long-horizon tasks involving reasoning, planning, and tool use. Current evaluation benchmarks rely almost exclusively on final task success, treating the agent's decision-making process as a b…

- **[Translating Editorial Requirements into Traceable Architecture: Toward a Structurally Robust and Verification-Aware Agentic News Pipeline](https://arxiv.org/abs/2612.10600v1)**
  - *Ziyuan Chen*
  - `2026-12-07`
  - Writing an AI news agent sounds trivial---one of those applications generated from a single prompt---until editorial promises such as ``fresh,'' ``important,'' and ``verified'' call for operational meanings. We describe how we iteratively developed and operated an agentic news pi…

- **[Strategy of Inquiry: Operationalizing Discourse Theory for Learning to Ask](https://arxiv.org/abs/2612.10285v1)**
  - *Prabhav Singh, Elias Stengel-Eskin, Junyi Jessy Li*
  - `2026-12-07`
  - Agents acting on underspecified tasks must first gather the information they lack. Current agents often fail to gather information adequately, which we hypothesize can be attributed to agents lacking a model of how their current knowledge shapes what is worth learning next to ach…

- **[When Majority Vote Hurts: LLM-Judge Panels Can Trail a Single Judge under Frozen Evaluation Protocols](https://arxiv.org/abs/2612.11523v1)**
  - *Zijia Wang, Linfeng He, Wenhao Hui et al.*
  - `2026-12-07`
  - Aggregating multiple large language model (LLM) judges by majority vote, the "LLM-as-a-jury" recipe, is widely assumed to beat any single judge. We test this assumption on adversarial AgentDojo agent-trace evaluation with the panel, judge prompt, and aggregation rule fixed before…

- **[SONATINE: Spatial Audio Understanding via Tool-Integrated Reasoning in Audio LLMs](https://arxiv.org/abs/2612.10637v1)**
  - *Donghun Kang, Che Hyun Lee, Sangkwon Park et al.*
  - `2026-12-07`
  - Most general-purpose Audio Large Language Models (Audio LLMs) accept only single-channel audio and therefore cannot use inter-channel spatial cues. Existing approaches to spatial audio understanding internalize these cues by feeding dense features extracted from multichannel Firs…

- **[GraphToolBench: Benchmarking LLMs for Sequential Graph Comprehension and Conflict Identification in Tool Learning](https://arxiv.org/abs/2612.10184v1)**
  - *Feiyang Li, Arijit Khan, Zhan Shi et al.*
  - `2026-12-07`
  - Large language models (LLMs) have advanced rapidly but still exhibit outdated knowledge, unreliable reasoning, and limited real-world interaction. Tool learning addresses these gaps by enabling models to call external tools across four stages: task planning, tool selection, tool…

- **[Effort Reallocation in Self-Verifying LLM Agent Teams](https://arxiv.org/abs/2612.10099v1)**
  - *Ömer Bıçakcıoğlu, Mehmet M. Dalkilic, Hasan Kurban*
  - `2026-12-06`
  - Autonomous problem-solving systems depend on solver agents to produce candidate solutions and on verifiers to evaluate them under a shared compute budget. Generating a fixed number of candidates per task is costly. In practice, as in self-debugging coding agents and test-driven r…

- **[MAGFIND-CXR: A Multi-Task VLM for Multi-View Grounding of Findings and Anatomy in Chest X-rays](https://arxiv.org/abs/2612.10040v1)**
  - *Pablo Messina, Andrés Villa, Karen Sanchez et al.*
  - `2026-12-06`
  - A chest X-ray report can be fluent and still unverifiable: current vision-language models state findings without pointing to the image evidence behind them, and the grounding data that could teach them is scarce, mostly frontal, and mostly abnormal. We present MAGFIND-CXR, a ches…

- **[More Than Just a Model: Evaluating the Effect of Agent Harnesses on Safety](https://arxiv.org/abs/2612.09954v1)**
  - *Achu Menon, Rishi Jha, Ning Yang et al.*
  - `2026-12-06`
  - Harness design shapes agent capability, yet its effects on agent behavior and safety are poorly understood. This gap matters as safety evaluations typically assess models in an evaluation-specific harness that can differ substantially from those used in deployment. We evaluate fo…

- **[Financial Forecasting from Documents Under a Fixed Inference Budget](https://arxiv.org/abs/2612.09951v1)**
  - *Sebastian Böhler*
  - `2026-12-06`
  - This report describes our system for Track 4 of the Agenthon 2026 forecasting competition, where we placed 2nd of 63 teams. For each company or economic series in a question, the agent has to predict a value, give a 90% interval and quote the documents it uses as evidence. All te…

- **[Freeze the Claim, Adapt the Evidence Workflow: Fine-Grained Fact Verification with Multi-Agent Systems](https://arxiv.org/abs/2612.09804v1)**
  - *Chen Han, Shuangyue Qian, Yijia Ma et al.*
  - `2026-12-06`
  - Fact-verification systems use adaptive workflows to decompose claims and acquire evidence through retrieval, tools, and multi-agent reasoning. These workflows can improve verification but may alter the claim by dropping qualifiers such as time, quantity, attribution, or compariso…

- **[FACT: High-throughput Constrained Decoding for Agent Function Call Serving via GPU Acceleration](https://arxiv.org/abs/2612.09790v1)**
  - *Ziheng Qin, Jiuchen Shi, Zhiyuan Hu et al.*
  - `2026-12-06`
  - In modern LLM serving systems, strict mode for agent function calls relies on constrained decoding to guarantee schema-valid tool invocations. However, existing constrained decoding backends suffer from low throughput in practical serving systems. A major reason is that constrain…

- **[OAK-Forge: Measuring and Mitigating Verdict Errors in AI-Infrastructure Agents](https://arxiv.org/abs/2612.09760v1)**
  - *Zhenming Liu, Mingyang Guo, Shuqi Yuan et al.*
  - `2026-12-06`
  - AI-infrastructure agents that tune GPU kernels or quantize models rely on automated verdicts to promote and deliver candidates, yet hardware noise, adaptive search, and runtime tampering routinely corrupt them. We decompose measured-minus-target score error into three interventio…

- **[Janus-Talker: Dual-Route Affective-Cognitive Empathy Understanding for Conversational Speech Synthesis](https://arxiv.org/abs/2612.09697v1)**
  - *Zhenqi Jia, Yuan Zhao, Yifan Hu et al.*
  - `2026-12-06`
  - Conversational Speech Synthesis (CSS) aims to generate natural and empathic speech in user-agent interactions. Existing empathic CSS methods usually directly predict the target emotion from dialogue context or further introduce explainable contextual reasoning, such as chain-of-t…

- **[AscendLLM: Agentic Post-Training for Ascend Kernel Generation and Optimization](https://arxiv.org/abs/2612.09625v1)**
  - *Huawei Code Model Team, Bin Wang, Bin Yu et al.*
  - `2026-12-06`
  - Generating correct and efficient Ascend C kernels remains challenging for large language models (LLMs). While existing approaches rely on execution feedback for iterative refinement, they rarely capture or reuse the experience accumulated during kernel development. To address the…

- **[MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving](https://arxiv.org/abs/2612.09588v1)**
  - *Weiqi Xu, Weiwei Chen, Xunhao Lai et al.*
  - `2026-12-06`
  - Sparse attention makes long-context LLM inference tractable, yet multi-turn agent workflows still accumulate massive KV histories across tool calls and reasoning turns. With relevant blocks shifting dynamically across steps, retaining the full KV state remains essential, quickly…

- **[QuadLoom: Agentic Edge-Flow Planning and Construction for Quad Mesh Retopology](https://arxiv.org/abs/2612.09587v1)**
  - *Yuming Zhao, Junhui Hou*
  - `2026-12-06`
  - Retopology, which rebuilds a dense surface as a clean quad mesh whose edge loops follow its shape and deformation, is an essential but still largely manual step in 3D content creation. Traditional field-aligned remeshing methods align quads with curvature and sharp features, but…

- **[Lab-Games: Evaluating Experimental Discovery in Coding Agents with Exact Mechanism Ground Truth](https://arxiv.org/abs/2612.09581v1)**
  - *Shuyang Xie, Shuxiao Xie, Feng Zhu et al.*
  - `2026-12-06`
  - Coding agents excel when rules are fully specified, yet scientific and engineering work often requires experimental discovery: probing unfamiliar systems under a budget to uncover hidden mechanisms. Conventional coding benchmarks provide complete specifications, whereas real-worl…

- **[I Told You Not To: Coding Agents Break Owner Rules They Can Still See](https://arxiv.org/abs/2612.09551v1)**
  - *Tengku Aideed Amsyar bin Tengku Harizam, Nabilah Aliah binti Adzhan*
  - `2026-12-06`
  - Owners steer coding agents with plain-language rules such as "ask me before deleting files", written in the chat or in a rules file such as AGENTS.md. When an agent breaks such a rule, the usual explanation is that it lost the rule, and a sandbox study found that rules which stay…

- **[AI Scientists' Last Exam: Nature as the Last Verifier Towards Closed-Loop Discovery](https://arxiv.org/abs/2612.09490v1)**
  - *Gan Zhang, Xu Huang, Hubert He et al.*
  - `2026-12-06`
  - Artificial intelligence (AI) now excels on dry-lab benchmarks, raising expectations that AI scientists can design and run real experiments. Yet such benchmarks provide cheap, deterministic, resettable feedback, whereas physical discovery proceeds through irreversible closed loops…

- **[Can Coding Agents Verify Their Own Diagnoses?](https://arxiv.org/abs/2612.09483v1)**
  - *Junyi Yang*
  - `2026-12-06`
  - A coding agent can propose a plausible explanation for a test failure and still favor a patch that violates the intended behavior. We test whether an agent can check its own diagnosis by selecting an executable input that distinguishes two candidate edits. In a paired exploratory…

- **[RudderBench: Benchmarking Loss of Control in Autonomous Task Execution by LLM Agents](https://arxiv.org/abs/2612.09477v1)**
  - *Lijia Lv, Xuehai Tang, Biyu Zhou et al.*
  - `2026-12-06`
  - After a user says "stop," an agent may reply "Stopped" and still write an entry to a ledger. Task success or the final report alone can miss this loss of control. A write made before the stop request and one made afterward can leave identical final states. RudderBench gives the s…

- **[BPRL: A Behavioral State Representation for Reinforcement Learning](https://arxiv.org/abs/2612.09473v1)**
  - *Ron Tohar, Gilad Katz, Achiya Elyasaf*
  - `2026-12-06`
  - Building a reinforcement-learning (RL) system typically begins with implementing the environment as an object-oriented simulator, from which the programmer manually derives the agent's observation by deciding which variable values to expose. This raises two issues. First, the man…

- **[NativeTouch: Native Tactile Alignment with the MLLM Hierarchical Perceptual Interface](https://arxiv.org/abs/2612.09463v1)**
  - *Yang Liu, Haiwei Dong, Abdulmotaleb El Saddik*
  - `2026-12-06`
  - Foundation models are moving from interpreting observations toward supporting embodied interaction, making physical understanding an increasingly important capability. In this setting, tactile sensing provides physical agents with direct evidence of how objects respond to contact…

- **[Mnemotif: Theme-Centric Cognitive Augmentation for Agentic Melody Development in DAWs](https://arxiv.org/abs/2612.09442v1)**
  - *Youwei Feng, Haoxuan Liu*
  - `2026-12-06`
  - In human-agent cooperative music production, delegated lead-melody development requires creative judgment beyond edit execution. Mnemotif implements theme-centric cognitive augmentation (TCCA) in REAPER, separating cognitive evidence from execution. Creative Reflection organizes…

- **[Forensic Localization in LLM Multi-Agent Systems](https://arxiv.org/abs/2612.09438v1)**
  - *Anjun Gao, Yueyang Quan, Yufei Xia et al.*
  - `2026-12-06`
  - LLM-based multi-agent systems extend single agents with role specialization and inter-agent communication, but they also expand the attack surface: an attacker can compromise an externally writable module of one agent, and the malicious payload may propagate across communication…

- **[CoTaP: Co-Evolving Tools and Policy for Medical VLM Agents](https://arxiv.org/abs/2612.09415v1)**
  - *Nanxu Gong, Ting Xu, Lianyu Wang et al.*
  - `2026-12-06`
  - Medical vision-language model (VLM) agents answer diagnostic questions by calling expert tools, but they suffer from deference collapse, following their tools whether the tools are right or not. Existing methods optimize only one side, either training the policy with reinforcemen…

- **[Self-Improving Agentic Data Generation](https://arxiv.org/abs/2612.09394v1)**
  - *Andrew Y. Guo, Anagh Malik, Howard Xiao et al.*
  - `2026-12-06`
  - We introduce ReAgent, an agentic framework that generates synthetic training data through a self-improving feedback loop. From as few as 50 labeled target-domain images, our approach generates a growing set of annotated visual examples tailored to improve the performance of a stu…

- **[VerbaOnto: Quote-Pinned Review Decisions for LLM-Built Agent Ontologies](https://arxiv.org/abs/2612.09365v1)**
  - *Mai Thi Kim Ngan*
  - `2026-12-06`
  - LLMs can draft an ontology for an AI agent from business documents, but a human approval of a drafted element is only as good as the text it was checked against, and that text changes. We present VerbaOnto, an open-source web application in which an LLM proposes entities, attribu…

- **[Learned Hindsight Credit Assignment for Long-Horizon LLM Agents](https://arxiv.org/abs/2612.09361v1)**
  - *Varun Yerram, Gaurav Gupta, Jerry Kong et al.*
  - `2026-12-06`
  - Sparse outcome rewards make it hard to tell which actions actually mattered, and training on them directly risks treating pivotal actions and irrelevant ones alike. Existing work has approached this issue through both prospective credit estimation and hindsight prompting. We take…

- **[Learning Multi-Turn Search with Sibling Action Values in Partial Trees](https://arxiv.org/abs/2612.09357v1)**
  - *Yutong Li, Yiqun Zhang, Peidong Wang et al.*
  - `2026-12-06`
  - In multi-turn question answering, a search agent uses retrieved text to decide what to search for next and when to answer. When training gives only reference answers, final correctness gives little guidance on which searches to reinforce. Information Gain-based Policy Optimizatio…

- **[Do AI Agent Teams Earn Their Keep? What Recursive Collective Intelligence Can Take Over from Human Oversight](https://arxiv.org/abs/2612.09314v1)**
  - *Zihan Chen, Di Zhu, Lei Nico Zheng*
  - `2026-12-06`
  - AI agents built on large language models delegate work to other AI agents, forming multi-agent teams, while human oversight stays with the person who delegated. Recursive Collective Intelligence (RCI) supplies a yardstick for such teams: a group earns credit only when it beats th…

- **[Livelock in the Agent Harness: Delegation-Induced Liveness Failure in LLM Systems](https://arxiv.org/abs/2612.09306v1)**
  - *Mohammad Hasan, Aciful Khan, Hadi Rashid et al.*
  - `2026-12-06`
  - Agent harnesses increasingly decide termination outside the model: a harness-level completion check must clear a threshold reported by a delegated external channel. We show that an outsider who controls a single schema-valid endpoint can hold that threshold just out of reach, tra…

- **[Ask Twice, Search Once: Semantic Query Augmentation with a Weighted Retriever](https://arxiv.org/abs/2612.09303v1)**
  - *Mark Athugodage, Dmitry Ilvovsky*
  - `2026-12-06`
  - Retrieval quality is often limited by the query itself: a single user query rarely matches the phrasing of relevant documents in the target collection. Multi-query augmentation methods address this by generating several rewrites, but they run a separate search for each rewrite. I…

- **[Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference](https://arxiv.org/abs/2612.09298v1)**
  - *Yilin Yang, Weidong Shi, Chengming Zhang*
  - `2026-12-06`
  - Deep research agents are multi-agent systems that search, read, and write long, citation-grounded reports. One task becomes hundreds of LLM calls, and the bottleneck is inference, not retrieval: the calls take about 78% of end-to-end wall-clock under live web search, a share that…

- **[Self-Activating LLM Backdoors](https://arxiv.org/abs/2612.10049v1)**
  - *Harald Semmelrock, Robin Staab, Kazuki Egashira et al.*
  - `2026-12-06`
  - LLM backdoors pose a critical and growing security risk to LLM systems. However, existing attacks, where adversaries choose specific triggers to activate malicious behavior, assume either an interaction of the adversary with the deployed model or require a correct prediction of t…

- **[One Order, One Vote: How GRPO's Reward Normalization Reweights an Execution Desk, Measured Exactly](https://arxiv.org/abs/2612.09851v1)**
  - *Nilay Tiwari*
  - `2026-12-06`
  - Reinforcement learning is widely used in quantitative finance, from execution and market making to hedging and LLM agents. Group Relative Policy Optimization (GRPO) standardizes rewards within each training instance before every update. We show that this default quietly changes w…

- **[Coarse complexity hides long-lived memory in confined non-commutative random walks](https://arxiv.org/abs/2612.09719v1)**
  - *Yuhao Cai, Zhenzhang Li*
  - `2026-12-06`
  - Artificial intelligence agents increasingly carry out multistep tasks that require successive tool calls and feedback. To avoid storing complete interaction histories, agents can summarize progress, for example by the number of completed steps. Yet two executions at the same leve…

- **[Splice Editor: Co-Designing Inference and Training for Agents That Write Code in Edits](https://arxiv.org/abs/2612.09699v1)**
  - *Sachit Kuhar*
  - `2026-12-06`
  - Long-horizon coding agents spend much of a run writing files, and every edit is two jobs: change what was asked, and reproduce the rest of the file exactly. Targeted edits skip the second job but break when their search strings fail to match; a whole-file rewrite is robust but pa…

- **[Reproducible but Not Robust: An Empirical Study of Open-Source RTL-to-GDS Flows](https://arxiv.org/abs/2612.09567v1)**
  - *Christian Pilato*
  - `2026-12-06`
  - Open-source RTL-to-GDS flows, such as OpenROAD-flow-scripts (ORFS) and LibreLane, can give a strong push to research on physical design, because AI agents can run them freely, and open PDKs let everyone use the same setup. Researchers assume that a result is reproducible if they…

- **[Evolutionary Neuro-Fluid Morphogenesis: A Differentiable Agent-Based Framework for Open-Ended Behavioral Adaptation in Mass-Conserving Cellular Automata](https://arxiv.org/abs/2612.09488v1)**
  - *Karthik Rajesh*
  - `2026-12-06`
  - Flow-Lenia, a mass-conserving continuous cellular automaton, produces stable self-localising patterns capable of directional locomotion. However, the behaviour of these patterns is fixed by their update-rule parameters: they do not sense their environment, cannot be distinguished…

- **[Do LLM Agents Know When They Will Fail? Probing Trajectory-Level Outcome Signals in Interactive Decision-Making](https://arxiv.org/abs/2612.09388v1)**
  - *Kamal Sherawat, Sheng Liu, Morteza Ziyadi et al.*
  - `2026-12-06`
  - Large language models deployed as interactive agents make sequences of decisions in stateful environments. Whether they internally represent how a trajectory will end remains unknown. We show that they do. What is decodable depends on how success and failure are organized in acti…

- **[Closing the Replay-Policy Loop: Adaptive Replay Curriculum and Future-Guided Policy Optimization for Online Goal-Conditioned Reinforcement Learning](https://arxiv.org/abs/2612.09383v1)**
  - *Xuerui Wang, Haodong Lu, Jintao Rong et al.*
  - `2026-12-06`
  - In long-horizon sparse-reward tasks, online goal-conditioned reinforcement learning (GCRL) agents may struggle to escape a prolonged cold-start regime, even as newly collected trajectories continue to accumulate in the replay buffer. This challenge raises two coupled questions: w…

- **[RouteMatrix: Do Routers Adapt to Different Model Pools in Agentic Coding?](https://arxiv.org/abs/2612.09311v1)**
  - *Jiarui Yan, Gaokai Zhang, Shubham Gandhi et al.*
  - `2026-12-06`
  - Model routers promise the accuracy of the strongest model at a fraction of its cost, which matters for coding agents, where every task takes many model calls. Existing router benchmarks, however, use a single fixed model pool and mostly single-turn queries, so it is unclear how m…

- **[Where Listening Matters Most: A Multi-Agent Framework for Adaptive Clinical Inquiry in Therapeutic Dialogue Systems](https://arxiv.org/abs/2612.09857v1)**
  - *Abdullah Mazhar, Karan Gupta, Gunjan Arora et al.*
  - `2026-12-06`
  - Large language models are increasingly used for mental-health support, yet existing alignment methods optimize therapist responses in isolation rather than the therapeutic interaction as a whole. As a result, they often generate empathic responses while providing advice before su…

- **[TradeCraft: What Decision Processes Set Profitable Trading Agents Apart?](https://arxiv.org/abs/2612.09395v1)**
  - *Zhengnan Guo, Yanmei Gu, Chikang Wang et al.*
  - `2026-12-06`
  - As large language models (LLMs) increasingly operate through agent harnesses that support planning, tool use, and long-horizon execution, evaluating models through static financial tasks provides an incomplete account of their decision-making capabilities. We introduce TradeCraft…

- **[B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating](https://arxiv.org/abs/2612.09352v1)**
  - *Xinyi Wang, Jinyi Han, Zishang Jiang et al.*
  - `2026-12-06`
  - Skills allow large language model (LLM) agents to reuse experience across related tasks. However, the same skill may help one model but harm another, so skill utility depends on the model that follows it. Generating or revising a skill should therefore use that model's behavior.…

- **[Capturing and Assessing Experimentally Altered States of Consciousness With Conversational Agents in Cognitive Neuroscience](https://arxiv.org/abs/2612.09258v1)**
  - *Juan Carlos Farah, Louis Albert, Fosco Bernasconi et al.*
  - `2026-12-06`
  - Large language models (LLMs) are increasingly used for psychological text analysis and as conversational agents in mental health settings. While LLM-powered agents have recently been deployed as automated interviewers in survey, clinical, and forensic settings, their use for capt…

- **[Reversing the Roles of Signal and Noise: Modeling Noise in Astronomical Images without Paired Data](https://arxiv.org/abs/2612.10087v1)**
  - *Drew Tufto, Daniel Muthukrishna*
  - `2026-12-06`
  - Many scientific instruments produce structured noise that contaminates the signal of interest and cannot be observed in isolation, ruling out standard supervised denoising. We propose BEAM (Background Estimation via Additive Modeling), a generative framework for modeling complex…

- **[Outbidding and Outbluffing Elite Humans: Mastering Liar's Poker via Self-Play and Reinforcement Learning](https://arxiv.org/abs/2612.09196v1)**
  - *Richard Dewey, János Botyánszki, Ciamac C. Moallemi et al.*
  - `2026-12-05`
  - AI researchers have long focused on poker-like games as a testbed for environments characterized by multi-player dynamics, imperfect information, and reasoning under uncertainty. While recent breakthroughs have matched elite human play at no-limit Texas hold'em (NLTH), the multi-…

- **[Who Gets Positioned as an Agentic Writer by AI? Span-Level Learning Analytics of Gender-Conditioned LLM Feedback](https://arxiv.org/abs/2612.09188v1)**
  - *Yishan Du, Mutlu Cukurova*
  - `2026-12-05`
  - Gender bias in LLM-generated formative feedback is increasingly documented as an educational fairness concern, yet current evaluation methods often compress disparities into whole-response scores that obscure where bias occurs and what it means pedagogically. We develop a span-le…

- **["The Robot Was Listening to Me": Exploring Neurodivergent Users as Teachers in LLM-Powered Human-Robot Collaboration](https://arxiv.org/abs/2612.09151v1)**
  - *Seungwan Jin, Rachel Lowy, Yeonsoo Chang et al.*
  - `2026-12-05`
  - Users' characteristics---such as cognitive profiles or social motivations---shape how they engage with robots in everyday settings, indicating the importance of considering user diversity in Human-Robot Interaction (HRI). In particular, neurodivergent (ND) users' motivations and…

- **[Tacit Data Work: Eliciting Expertise in Human-Agent Collaborative Data Work](https://arxiv.org/abs/2612.09122v1)**
  - *Kashif Imteyaz, Aditya Ponnada, Eric Umuhoza et al.*
  - `2026-12-05`
  - Data work depends on domain knowledge that experts often struggle to articulate: practitioners and community members recognize when a record is anomalous, an annotation is wrong, or a depiction is inappropriate, yet the basis for these judgments often remains tacit or embodied. A…

- **[LifeTrail: Benchmarking Multimodal Memory, Personalization, and Proactive Assistance over Long-Horizon Real-World Life Traces](https://arxiv.org/abs/2612.09085v1)**
  - *Zixuan Wang, Dayu Yue, Yilin Gui et al.*
  - `2026-12-05`
  - Personal AI assistants must connect a user's everyday experience with their preferences, evolving circumstances, and immediate needs. Existing benchmarks evaluate personalized assistants on chat histories, synthetic profiles, or short recordings rather than on months of real-worl…

- **[Verbind: A Universal Spatial Client and Consent-Gated Runtime for ECMA-430 NLIP Agents](https://arxiv.org/abs/2612.09034v1)**
  - *Aadvait Hirde, Sagar Samtani*
  - `2026-12-05`
  - The growing number of AI agents available for travel, finance, and other high-impact tasks has become a significant coordination concern. Users often copy and forward the results of these agents across separate applications to complete a task that crosses organizations. Proactive…

- **[Sentinel: Vetting Agent Skills at the NLIP Tool Boundary](https://arxiv.org/abs/2612.09027v1)**
  - *Uday Bhardwaj, Sagar Samtani*
  - `2026-12-05`
  - AI agents are increasingly used to automate software engineering and other high-impact tasks. However, these agents often rely on third-party agent skills (i.e., folders of instructions and scripts) that can harbor malicious code and instructions. Marketplaces use skill scanners…

- **[MorphFlow: Dynamic Test-Time Topology Optimization for Agentic Workflow Orchestration](https://arxiv.org/abs/2612.09006v1)**
  - *Liguang Liu, Daoyuan Li, Jiawen Kang et al.*
  - `2026-12-05`
  - Agentic workflow orchestration has emerged as a promising paradigm for improving LLM-based multi-agent systems, yet adapting workflow topology to individual queries remains challenging. Existing workflow search methods commonly optimize reusable structures at the dataset level, w…

- **[The Idea Gap: Why Open LLM Agents Fail New Environments](https://arxiv.org/abs/2612.08999v1)**
  - *Satyam Dwivedi, Nishi Kumari, Diwakar Mishra et al.*
  - `2026-12-05`
  - When a language-model agent fails an unseen task, the score does not say what was missing: context, tools, time, a world model, a larger model, or the idea. We measure it on the agent's own failures: on ARC-AGI-3, where an agent must learn an unseen game from its actions, we repl…

- **[When Not to Exploit: LLM Poker Agents with Hierarchical Opponent Memory and Confidence Gates](https://arxiv.org/abs/2612.08993v1)**
  - *Kang Wang, Hongming Zhang, Yanna Wang et al.*
  - `2026-12-05`
  - In poker, profit against non-balanced opponents comes from modeling the specific opponent instead of playing well in isolation. Large language models (LLMs) are natural candidates for such adaptation, but their opponent-modeling ability has not been measured systematically. We bu…

- **[Prompt, Prove, Patch: The Neuro-Symbolic Loop for General Policy Synthesis](https://arxiv.org/abs/2612.08961v1)**
  - *Dominik Drexler, Markus Fritzsche, Farid Musayev et al.*
  - `2026-12-05`
  - Generalized planning seeks a general policy that solves every solvable task in a problem class. Existing learning methods typically assume a fixed set of training tasks. Constructing this set by hand can be time-consuming because it must expose the range of situations relevant to…

- **[Short Branching: Revealing Early Resolvability in Software Engineering Agents](https://arxiv.org/abs/2612.08921v1)**
  - *Minjae Gwon, Minseok Kim, Taesoo Kim et al.*
  - `2026-12-05`
  - Software engineering agents incur additional costs as exploration continues, but further exploration does not always lead to better outcomes. We introduce short branching, a diagnostic method that samples short, edit-only continuations from intermediate states without further cod…

- **[Constrained Trajectory Optimization for Inference-Time Logic Recovery in Small Language Models](https://arxiv.org/abs/2612.08888v1)**
  - *Akash Das, Ishan Roy*
  - `2026-12-05`
  - The deployment of autonomous agents in high-stakes, in-the-wild environments is frequently compromised by the mechanical limitations of standard autoregressive decoding. We characterize Distributional Myopia -- the tendency of models to optimize local token probabilities at the e…

- **[From Refined Skills to Better Agents: Rewarding Skill Adherence](https://arxiv.org/abs/2612.08883v1)**
  - *Jianxin Huang, Fengyuan Lu, Weinong Wang et al.*
  - `2026-12-05`
  - Skills provide agents with guidance on how to solve complex language and visual tasks. Yet supplying skills does not ensure that agents follow them, and task success alone cannot reveal how closely they follow these skills. We introduce Skill Adherence, a rubric-based measure of…

- **[Vigil: Automating Symbolic Verification for Mobile GUI Agents](https://arxiv.org/abs/2612.08860v1)**
  - *Luca Jiang-Tao Yu, Daqian Ding, Zhixiong Niu et al.*
  - `2026-12-05`
  - Mobile GUI agents act directly on personal devices, yet their actions from probabilistic inference remain unbounded with no guarantee before execution. Existing mitigation techniques are limited: Symbolic verifiers are deterministic yet demand prohibitive manual effort, while neu…

- **[Specialize by Subtraction: Deployment-Specific Configuration of Coding Agents](https://arxiv.org/abs/2612.08852v1)**
  - *Shu Chi, Xiangyu Wen*
  - `2026-12-05`
  - Coding agents receive tool definitions and instructions for capabilities that a deployment may rarely use. We present specialization by subtraction, a deployment-level method for selecting a smaller tool set based on workload requirements, tool-use evidence, and dependencies. We…

- **[QuantCrew: Multi-Agent Replication and Claim Verification in Quantitative Finance](https://arxiv.org/abs/2612.08834v1)**
  - *Deying Song, Xueying Ding*
  - `2026-12-05`
  - Empirical claims in data-intensive science frequently weaken under replication, carrying asymmetric costs when false positives misdirect downstream decisions, yet large language model agents prioritize task completion over evidentiary reliability. On time-indexed data, underspeci…

- **[SwarmEQA: Multi-UAV Embodied Question Answering](https://arxiv.org/abs/2612.08833v1)**
  - *Maojia Wu, Bairong Zhang, Hangzheng Yu et al.*
  - `2026-12-05`
  - Multi-UAV embodied question answering (EQA) requires a team to actively gather spatially distributed evidence and provide an answer. However, existing benchmarks remain limited to single-agent, indoor, or passive multi-view settings. To bridge this gap, we introduce SwarmEQA, a s…

- **[PIPA: Profile-Inferred Personalization Adaptation for Proactive Agent](https://arxiv.org/abs/2612.08826v1)**
  - *Lam Nguyen, Huaze Tang, Yuanbo Tang et al.*
  - `2026-12-05`
  - Proactive agents must decide whether and how to assist before users explicitly ask for help. This requires inferring how a particular user tends to respond to assistance from limited interaction history. We introduce $PIPA$ (Profile-Inferred Personalization Adaptation), which rep…

- **[SteeringRSI: Self-Improving Steering for Persistent Deployment of Generalist Robot Policies](https://arxiv.org/abs/2612.08756v1)**
  - *Zhuo Li, Zheng Sun, Dijia Zhan et al.*
  - `2026-12-05`
  - Inference-time steering adapts pretrained generalist robot policies to deployment tasks by evaluating and refining candidate actions before execution. However, existing methods typically adapt independently to each deployment and incur the adaptation cost again when similar deplo…

- **[When Better Models Play Worse: Investigating Model Accuracy, Placement, and Search Effort in Competitive Pokémon Search Agents](https://arxiv.org/abs/2612.08749v1)**
  - *S M Abdulla Al Mamun, Mohd. Ruhul Ameen, Akif Islam*
  - `2026-12-05`
  - Search agents for timed games are often built by choosing components that look better in isolation: a model with higher held-out accuracy, a faster simulator that completes more iterations, or a solver that returns a tighter equilibrium. We test whether these proxies predict play…

- **[When to Trust Your AI Co-Scientist? Learning Prior Reliability in Closed-Loop Bayesian Optimization](https://arxiv.org/abs/2612.08735v1)**
  - *Sukwon Yun, Xiaojian Chen, Su-In Lee*
  - `2026-12-05`
  - AI "co-scientists" can accelerate scientific discovery by proposing experimental candidates using knowledge distilled from scientific literature and other pretraining data. However, their guidance can be unreliable on under-studied targets, and the extent to which a model has rel…

- **[Narrowing LLM Capabilities: Principles, Trade-Offs and Safety](https://arxiv.org/abs/2612.08716v1)**
  - *Daniel Jarne Ornia, Francisco Madaleno, Nicholas Bishop et al.*
  - `2026-12-05`
  - We study the narrowing of broadly trained, generalist Large Language Models (LLMs), and how to turn them into specialists while remaining coherent, useful, and safe. Our main proposal is to interpret narrowing through a damage and repair pattern: perturb or restrict a model, then…

- **[VeriLing: A Linguistic Measurement Framework with a Formally Verified Core](https://arxiv.org/abs/2612.08710v1)**
  - *Yanjie Zhang*
  - `2026-12-05`
  - Understanding the details of an extended AI answer involves predicting word combinations, integrating syntactic dependencies, and recovering compressed relations and meanings. Linguistic research identifies concrete phenomena associated with these processing demands. Measuring th…

- **[Robust Advisory Autonomy for Traffic Optimization via Hierarchical Adversarial Reinforcement Learning](https://arxiv.org/abs/2612.08707v1)**
  - *Haohan Yang, Bizhao Pang, Duc-Thinh Pham et al.*
  - `2026-12-05`
  - Centralized coordination of autonomous agents' movements improves operational performance of multi-agent traffic systems, but the large-scale deployment of full autonomy remains constrained by safety-assurance requirements. Advisory autonomy, in which a centralized policy generat…

- **[Universal Neuralese: Cross-Family KV-Cache Communication for Multi-Agent LLM Swarms](https://arxiv.org/abs/2612.08683v1)**
  - *Ayan Bandyopadhyay*
  - `2026-12-05`
  - In multi-agent LLM systems, workers usually communicate with the coordinator in English, which then needs to be decoded token by token. Direct internal state transfer avoids the decoding process but it is unclear how much information can be transferred between models of different…

- **[Retry, Repeat or Quit: What Small Local Agents Do After a Tool Call Fails](https://arxiv.org/abs/2612.08648v1)**
  - *Mohammad Abdur Rafi Farhab*
  - `2026-12-05`
  - Agent harnesses typically keep a failed tool call and its error message in the conversation, assuming that the error acts as corrective feedback. Prior work on models of up to 1.7B parameters found that this record instead makes the failed call more likely to recur. We test this…

- **[TeamEgoWAM: A Joint World-Action Model for Egocentric Teams](https://arxiv.org/abs/2612.08637v1)**
  - *Junjue Liao, Jiuming Liu, Myron Mo et al.*
  - `2026-12-05`
  - Humans achieve coordinated group behavior by anticipating mutual movements and visual changes. However, developing a shared world action model with multi-agent perception and interaction remains an open problem. To this end, we propose TeamEgoWAM, a multi-agent egocentric world a…

- **[ChemFlowAgent: Expert-Audited, Skill-Grounded Multi-Agent Generation of Executable IDAES Chemical Process Simulations](https://arxiv.org/abs/2612.08634v1)**
  - *Yuxin Lin, Ziyun Zhang, Eldin Wee Chuan Lim et al.*
  - `2026-12-05`
  - Constructing reliable chemical-process simulations from natural-language requirements requires coordinated decisions about flowsheet topology, thermodynamic models, degrees of freedom, and numerical initialization. Prior text-to-simulation agents have introduced debugging loops,…

- **[Talk Is Not Coordination: Testing LLM-Collusion Detectors Against a Causal Control](https://arxiv.org/abs/2612.08633v1)**
  - *Sai Hari Krishnan Gopikrishnan*
  - `2026-12-05`
  - Existing LLM-agent collusion detectors mainly look at what agents say, relying on an LLM judge to rate how coordinated their messages or reasoning sound. Antitrust law faces a similar problem. US courts give the most weight to exchanged assurances of common action, while EU law p…

- **[The Autonomous Research Compiler for Physics-Verified Device Design](https://arxiv.org/abs/2612.08604v1)**
  - *Rui Ding, Junhong Chen, Yuxin Chen*
  - `2026-12-05`
  - The Autonomous Research Compiler (ARC) compiles 1,388,735 full-text scientific papers into 5,550,692 typed device graphs and runs a physics-verified closed research loop over them. Functional devices such as field-effect sensors, water electrolyzers, batteries, solar cells, and a…

- **[Mega-Prompt: Declarative Context Assembly](https://arxiv.org/abs/2612.08599v1)**
  - *Max Amiri, David Eyers*
  - `2026-12-05`
  - Large language models (LLMs) can explain software repositories, generate documentation, implement features, and repair defects. Coding agents let LLMs discover repository context through tool calls; each tool call and its result are appended to the next request, so the request si…

- **[LiveWorldBench: Can Frontier Agents Operate in Live and Real-time Worlds?](https://arxiv.org/abs/2612.08593v1)**
  - *Prince Zizhuang Wang, Yuding Wang, Yingtao Luo et al.*
  - `2026-12-05`
  - AI agents increasingly act in worlds that do not wait for them, from software and games to robots: a dispatch queue fills while the agent reads it, a conveyor keeps moving while it plans a pick, and a match goes on while it chooses a move. Benchmarks for these agents, whether the…

- **[Evaluating Permission Control in LLM Agents: Definitions, Benchmarks, Measurement Validity, and Metrics](https://arxiv.org/abs/2612.08592v1)**
  - *Yang Luo, Wu Xin, Yahui Zhao et al.*
  - `2026-12-05`
  - LLM agents invoke tools and external services on behalf of users, and permission control has become a central problem in agent security. Existing permission evaluations each define their own threat models, authorization scopes, and metrics, so their results cannot be compared acr…

- **[Dynamic Airspace: A Benchmark for 4D Semantic Occupancy Generation for UAV](https://arxiv.org/abs/2612.08574v1)**
  - *Wenli Nong, Mingkang Zhou, Wenzhuo Zhou et al.*
  - `2026-12-05`
  - World models are becoming important for UAV embodied intelligence, as they enable agents to anticipate future environmental states before taking actions. However, many existing UAV world models still formulate world prediction primarily as 2D video generation, which overlooks the…

- **[Learning to imagine the engagement: a world model for planning asset defense under partial observability](https://arxiv.org/abs/2612.08570v1)**
  - *Reza T. Batley, Darshan Sarojini, Sourav Saha*
  - `2026-12-05`
  - Defending ground assets against a raid hinges on when to commit limited resources and which threats to engage under imperfect information. Not only do sensor measurements carry noise, but whether all threats have been detected is not known. A competent planner must account for th…

- **[How Do Developers Refactor Agents? Types, Technical Debt, and Effects in LangGraph Systems](https://arxiv.org/abs/2612.08565v1)**
  - *Emna Ksontini, Tyler Gregory, Amine Barrak*
  - `2026-12-05`
  - LLM-based agents are rapidly moving into production. Their behavior is governed by an orchestration layer that defines the tools a model can invoke, the state carried between steps, and the conditions under which execution stops. This layer is written and maintained by developers…

- **[GUI-Geass: Reducing the Cost of GUI Agents via Region-of-Interest Observation](https://arxiv.org/abs/2612.08556v1)**
  - *Zhenxu Zhu, Jiecheng Jiang, Yanwen Xia*
  - `2026-12-05`
  - GUI agents are expensive to run: a major overhead comes from the screenshots, which the model needs to understand the task state and decide the next action. Some methods reduce this overhead by retraining the model or pruning tokens inside it, but they need access to the model's…

- **[GameRecon: Benchmarking and Advancing Interactive World Reconstruction through Recursive Self-Improvement](https://arxiv.org/abs/2612.08539v1)**
  - *Hongmin Zhan, Fanrui Zhang, Guoxin Wang et al.*
  - `2026-12-05`
  - Games provide controllable microcosms of the real world, where reconstruction requires recovering visual appearance and the complex dynamics governing action-driven evolution. We introduce GameRecon-Bench, a benchmark comprising 32 games implemented using browser-based technologi…

- **[EverWorld: Explore, Interact, and Revisit a Persistent World in Long-Horizon Video Generation](https://arxiv.org/abs/2612.08518v1)**
  - *Zongli Ye, Youyu Chen, Mingyuan Zhang et al.*
  - `2026-12-05`
  - Agentic video generation systems can organize extended narratives, but sustaining a continuous long take requires their decisions to remain grounded in a shared, evolving world. The camera must traverse compatible spaces, revisits must preserve interaction outcomes, and historica…

- **[When Should the Judge Be Asked? Gating LLM Judges in Rule-Based Root-Cause Attribution for Agent Failures](https://arxiv.org/abs/2612.08485v1)**
  - *Naveen Babu Narayanan Nair, Navanith Naveen Babu Nair*
  - `2026-12-05`
  - When an AI agent fails, developers need the step that caused the failure, not where it became visible. Debugging tools pair cheap rules with a costly large language model (LLM) judge, but when to trust the judge is usually an untested constant. This is a cost-and-trust study, not…

- **[DeepWork: A Four-Tier Live-Browser Enterprise Benchmark and Forkable RL Gym](https://arxiv.org/abs/2612.08483v1)**
  - *Bhavani Kalisetty, Arjun Chintapalli*
  - `2026-12-05`
  - Single-workflow browser benchmarks are saturating: top closed agents exceed 90% success on our prior 113-task suite (Simulations), yet fail on real office work combining conflicting policies, linked spreadsheet repair, collateral safety, and finite step budgets. We introduce Deep…

- **[Who Is Responsible When Personal Agents Buy Insurance? The Case for the Personal-Agent Broker](https://arxiv.org/abs/2612.08470v1)**
  - *Pierre-Alexandre Kamienny, Parthasarathi Ainampudi, Corentin Hugot et al.*
  - `2026-12-05`
  - Consumers have started to buy insurance through their personal AI agents. In our experiments, Muse typically returned two bindable quotes in under 15 minutes and 13 messages. Yet 80% of these first quotes rested on material answers the customer never gave, which raises questions…

- **[BadCoEvo: Backdooring Skill-Policy Co-Evolving Agents via Environment Interface Manipulation](https://arxiv.org/abs/2612.08466v1)**
  - *Yuyang Luo, Kai Shu*
  - `2026-12-05`
  - Skill-policy co-evolving LLM agents improve performance by jointly optimizing policies and distilling reusable skills from interaction experience, yet this coupled learning loop introduces an underexplored backdoor surface. We investigate whether an adversary mediating only the e…

- **[Moved by Reasons: An Adaptive Method to Measure Normative Competence](https://arxiv.org/abs/2612.08465v1)**
  - *Menghang Zhu, Seth Lazar*
  - `2026-12-05`
  - Reasonable and rational agents are responsive to reasons. When good reasons appear, they change their conclusions; when bad reasons and irrelevant details appear, they remain unmoved. Can large language models be responsive to reasons? Moral situations are complex and varied, and…

- **[AI Versus Hackers in Sustained Offensive Cyber Engagements](https://arxiv.org/abs/2612.08464v1)**
  - *Marius Vangeli, Joel Brynielsson, Mika Cohen et al.*
  - `2026-12-05`
  - The financial and human resources required to execute cyberattacks have historically constrained their frequency and scale, but large language models are now rapidly reshaping the field of cybersecurity. However, there is still limited insight into how AI agents compare to human…

- **[EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization](https://arxiv.org/abs/2612.08451v1)**
  - *Hongjun Liu, Shuyu Chen, Kaiser Sun et al.*
  - `2026-12-05`
  - Multimodal agents rely on historical visual observations to support long-horizon decisions, yet retaining such evidence incurs growing context, key-value (KV) cache, and execution costs. Effective memory management must preserve decision-relevant information at appropriate fideli…

- **[A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization](https://arxiv.org/abs/2612.08441v1)**
  - *Jiawei Sun, Ruijie Ye, Zhennan Pang et al.*
  - `2026-12-05`
  - As AI systems evolve into tool-using agents, open-ended optimization can proceed through repeated intervention and reliable evaluation. Yet many existing systems remain workflow-centric, with predefined stages and roles, and follow a single lineage or rely on hand-designed explor…

- **[Stability-Guided Multi-Agent Deep Reinforcement Learning for Communication-Efficient and Safety-Constrained Consensus](https://arxiv.org/abs/2612.09235v1)**
  - *Muhammad Ibrahim, Atefeh Termehchi, Ekram Hossain*
  - `2026-12-05`
  - Two key challenges in multi-agent deep reinforcement learning (MADRL) are achieving consensus and ensuring safe behavior, such as collision avoidance, throughout system operation. Consensus requires repeated local information exchange among neighboring agents, which can impose su…

- **[MERLIN: A Benchmark for Adversarial Decision-Making under Imperfect Information](https://arxiv.org/abs/2612.09207v1)**
  - *Felix Rydell, Mika Cohen*
  - `2026-12-05`
  - In this initial report, we introduce MERLIN, a reinforcement learning benchmark based on an adversarial, asymmetric, imperfect-information Anti-Submarine Warfare (ASW) wargame created by the British military. We describe the game and our implementation. Moreover, we train two bas…

- **[Learning from Team Preferences without Seeing Teammates: Marginal DPOforLLMTeams](https://arxiv.org/abs/2612.08988v1)**
  - *Zeyu Liang, Hongliang Liang*
  - `2026-12-05`
  - Offline preference tuning for teams of LLM agents often ranks complete team outputs by a joint reward and applies DPO to the factorized joint likelihood. We study how this construction matches the information available to teammate-blind agents, which condition on the shared promp…

- **[Ad-Hoc Teamwork from Human Demonstrations](https://arxiv.org/abs/2612.08646v1)**
  - *Darius Muglich, Niklas Lauffer, Tin Dizdarević et al.*
  - `2026-12-05`
  - Human players in cooperative games often rely on conventions: reusable patterns of play that coordinate well when used by the whole team, but can fail otherwise. Evaluating agents in this setting is difficult because human demonstration datasets are usually unlabeled: trajectorie…

- **[False Completion After Failed Tool Actions: A Matched World-State Study](https://arxiv.org/abs/2612.08482v1)**
  - *Xihai Wang, Weibu Kong, Shusong Liu et al.*
  - `2026-12-05`
  - We study whether an agent's final report changes when a failed tool action omits an explicit statement that the requested goal was not completed. The registered matched world-state study uses 120 source-derived task identities in six strata, one pinned local model, 240 primary ca…

- **[From PDF drilling reports to a trusted database: stage-by-stage evaluation of local language models against sensor records and engineer labels](https://arxiv.org/abs/2612.09022v1)**
  - *Hamed Sahebi, Dan Sui*
  - `2026-12-05`
  - Operators keep decades of drilling knowledge in PDF reports, yet most studies of large language models (LLMs) start from data that are already structured, and few measure how accurate each extraction step is. We present a pipeline that turns public drilling PDFs from three Utah F…

- **[Desi Agent: Code-Labelled Distillation Makes a 3B Model a Safer Multilingual Banking Agent than Its 14B Teacher](https://arxiv.org/abs/2612.09011v1)**
  - *Ritankar Mondal, Kanishk Sagar*
  - `2026-12-05`
  - Customers of Indian banks write in Hindi and Bengali, in native script or romanized, and often mix in English; they also often omit the identifier a banking action needs. We fine-tune Tiny Aya Global (3.35B) into a tool-calling support agent for English, Hindi, Bengali, Hinglish…

- **[FinAuditor: A Proactive Traceable Auditor for Assessing Financial Decision Credibility and Report Quality](https://arxiv.org/abs/2612.08550v1)**
  - *Tianshi Cai, Zimu Wang, Xueqing Peng et al.*
  - `2026-12-05`
  - LLM-as-a-Judge is widely used for financial report assessment, but it often lacks proactive evidence seeking and traceable decision-making. We introduce FinAuditor, an agentic auditor that reframes financial report assessment as a proactive, tool-augmented process verification, r…

- **[When Local Safety Does Not Compose: Measuring the Limits of Automated Risk Assessment for Cross-Institutional Agentic Systems](https://arxiv.org/abs/2612.08444v1)**
  - *Olivera Kotevska, David Florey, Steven Goldenberg et al.*
  - `2026-12-05`
  - As risk assessment of agentic AI shifts from human analysts to AI assistants, a basic measurement is missing: can AI systems reliably apply a risk codebook at all? We study this where compositional risk is most acute: agentic deployments that cross institutional boundaries. Multi…


## Harness  (100)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…

- **[MCP-AgentBench: Evaluating Real-World Language Agent Performance with MCP-Mediated Tools](https://arxiv.org/abs/2509.09734)**
  - *Zikang Guo, Benfeng Xu, Chiwei Zhu et al.*
  - **AAAI 2025** · `2025-09-10`
  - The Model Context Protocol (MCP) is rapidly emerging as a pivotal open standard, designed to enhance agent-tool integration and interoperability, and is positioned to unlock a new era of powerful, interconnected, and genuinely utilitarian agentic AI. However, despite MCP's growin…


### NeurIPS

- **[What Matters in sEMG-to-Pose Decoding? An empirical Study via a Human-governed Recursive Self-Improvement Harness](https://arxiv.org/abs/2612.08903v1)**
  - *Zhaorong Wang, Yifeng Zhang, Xiaoyu Liu et al.*
  - **NeurIPS** · `2026-12-05`
  - Decoding 3D hand pose from wrist surface electromyography (sEMG) complements vision- and glove-based tracking in unconstrained environments for dexterous robotics and mixed reality, yet stateless regression over independent 5-second windows without initial pose anchors remains ch…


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

- **[HER-Bench: Can Agents Build and Evolve a Research Agent Harness?](https://arxiv.org/abs/2612.09903v1)**
  - *Haolun Li, Peixuan Han, Jiaxuan You*
  - **ICLR** · `2026-12-06`
  - We introduce HER-Bench (Harness Evolution for Research), a benchmark evaluating the ability of LLM agents to build and evolve the harness that drives another LLM agent through research tasks. A builder, i.e., an LLM working inside an agent harness, writes an executor harness from…


### KDD

- **[FinBench: A Benchmarking Framework for Stock Market Prediction and Portfolio Allocation](https://dl.acm.org/doi/pdf/10.1145/3770855.3817595)**
  - *Sara Pederzoli, Marta Santacroce, Francesco Guerra et al.*
  - **KDD 2026** · `2026-08-09`
  - Research on stock market prediction relies on public datasets to develop and compare learning-based models. However, existing datasets are often limited to price-based information, cover a restricted set of assets or time periods, or provide only a subset of the heterogeneous sig…

- **[Agent-Diff: Benchmarking LLM Agents on Enterprise API Tasks via Code Execution with State-Diff-Based Evaluation](https://arxiv.org/abs/2602.11224)**
  - *Hubert M. Pysklo, Artem Zhuravel, Patrick Watson*
  - **KDD 2026** · `2026-02-11`
  - We present Agent-Diff, a novel benchmarking framework for evaluating agentic Large Language Models (LLMs) on real-world productivity software API tasks via code execution. Agentic LLM performance varies due to differences in models, external tool access, prompt structures, and ag…


### ACL

- **[Sentient Agent as a Judge: Evaluating Higher-Order Social Cognition in Large Language Models](https://arxiv.org/abs/2505.02847)**
  - *Bang Zhang, Ruo-Tian Ma, Qing-Xuan Jiang et al.*
  - **ACL 2025** · `2025-05-01`
  - Assessing how well a large language model (LLM) understands human, rather than merely text, remains an open challenge. To bridge the gap, we introduce Sentient Agent as a Judge (SAGE), an automated evaluation framework that measures an LLM's higher-order social cognition. SAGE in…

- **[DocAgent: A Multi-Agent System for Automated Code Documentation Generation](https://arxiv.org/abs/2504.08725)**
  - *Dayu Yang, Antoine Simoulin, Xin Qian et al.*
  - **ACL 2025** · `2025-04-11`
  - High-quality code documentation is crucial for software development especially in the era of AI. However, generating it automatically using Large Language Models (LLMs) remains challenging, as existing approaches often produce incomplete, unhelpful, or factually incorrect outputs…


### EMNLP

- **[MobileDreamer: Generative Sketch World Model for GUI Agent](https://arxiv.org/abs/2601.04035)**
  - *Yi-Lin Cao, Yu-Feng Zhong, Zhi-Xiong Zeng et al.*
  - **EMNLP 2026** · `2026-01-07`
  - Mobile GUI agents have shown strong potential in real-world automation and practical applications. However, most existing agents remain reactive, making decisions mainly from current screen, which limits their performance on long-horizon tasks. Building a world model from repeate…

- **[Understanding GUI Agent Localization Biases through Logit Sharpness](https://arxiv.org/abs/2506.15425)**
  - *Xing-Jian Tao, Yi-Wei Wang, Yu-Jun Cai et al.*
  - **EMNLP 2025** · `2025-06-18`
  - Multimodal large language models (MLLMs) have enabled GUI agents to interact with operating systems by grounding language into spatial actions. Despite their promising performance, these models frequently exhibit hallucinations-systematic localization errors that compromise relia…


### Other / arXiv

- **[Structuring Robotic Harnesses Through Adversarial and Collaborative Play](https://arxiv.org/abs/2611.37676)**
  - *Hanjun Yoo, Kelvin Li, Kian Hosseinkhani et al.*
  - 🤗 Featured · `2026-11-27`

- **[PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News](https://arxiv.org/abs/2612.10880)**
  - *Yushan Wei, Yimeng Chen, Jen-tse Huang et al.*
  - 🤗 · `2026-12-07`
  - As large language models (LLMs) become embedded across news production and distribution, including writing, editing, agentic journalism, and recommendation systems, they increasingly shape the emotional framing through which news influences public perception and interpretation. W…

- **[ELLSA-Bench: Towards Omnimodal Benchmarking of Closed-Loop Human-Scene-Robot Interaction](https://arxiv.org/abs/2612.11226v1)**
  - *Renrui Zhang, Siyin Wang, Lei Ding et al.*
  - `2026-12-07`
  - Real-world human-robot interaction is inherently continuous, multimodal and situated: robots must perceive, communicate and act while coordinating with humans and the surrounding environment. Despite rapid progress in embodied models, few support real-time omnimodal interaction,…

- **[RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design](https://arxiv.org/abs/2612.11103v1)**
  - *Dongzhan Zhou, Xinchi Zhou, Ming Yang et al.*
  - `2026-12-07`
  - Robot-use agents (RUAs) built on large language models solve diverse manipulation tasks without task-specific training, but remain too slow for practical deployment: a single episode often takes tens of minutes, with roughly 80% of total time spent in single-stream token decoding…

- **[GUAVA: GUiding Adaptation to Virtually Any Modality](https://arxiv.org/abs/2612.10961v1)**
  - *Michelle Li, Milan Ganai, Marco Pavone*
  - `2026-12-07`
  - The physical world contains a wide range of modalities that are largely absent from foundation model pre-training, many of which may never be represented in internet-scale datasets. While modern foundation models have demonstrated increasing effectiveness in limited-data settings…

- **[Beyond the Final IC: Recording and Benchmarking the Process of LLM Alpha Mining with QBX](https://arxiv.org/abs/2612.10760v1)**
  - *Yichong Bai, Qi Wang, Zheng Xing et al.*
  - `2026-12-07`
  - Benchmarks of LLM alpha mining score one dimension: the quality of the signal an agent ends with. How the agent got there is rarely recorded: what it tried, what failed and why, what it cost, how much was repeated, how the winner was chosen, and whether the winner can be executed…

- **[BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks](https://arxiv.org/abs/2612.10537v1)**
  - *Yucheng Yuan, Shuying Cao, Fang Wu et al.*
  - `2026-12-07`
  - Can a language model write a working ML predictor, weight by weight, from what it knows? We introduce BioWSP, an agent harness and evaluation suite for biomedical weight-space programming (WSP). From a task card with no training examples, an agent writes every weight of a prescri…

- **[Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure](https://arxiv.org/abs/2612.10445v1)**
  - *Liang Su, David Chen, Jason Li et al.*
  - `2026-12-07`
  - Recursive self-improvement (RSI) for AI infrastructure asks whether AI agents can improve the software that AI models run on. We present Anydev-Auto, a self-improving system for Physical AI inference infrastructure built from a coding worker agent, a Verified Harness and an RSI l…

- **[Relay-Router: A Model Routing System for Real-World Agents](https://arxiv.org/abs/2612.10269v1)**
  - *Pengfei Yao, Junhao Yu, Chuanrui Hu et al.*
  - `2026-12-07`
  - Model routing aims to deliver frontier agent quality at lower inference cost, yet routers calibrated on list prices and static single-turn benchmarks falter in real-world workflows. In practice, task bottlenecks often surface only after environment interaction, making upfront dis…

- **[OntologyBench: Benchmarking How Agents Construct, Utilize, and Refine Ontologies for Enterprise Data](https://arxiv.org/abs/2612.10226v1)**
  - *Yisen Gao, Boyi Zhang, Hong Ting Tsang et al.*
  - `2026-12-07`
  - Enterprise data agents increasingly rely on an ontology (a structured semantic layer specifying physical schemas, column mappings, and domain concepts) to reason over heterogeneous enterprise data. Although recent work automates ontology construction with large language models (L…

- **[Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It](https://arxiv.org/abs/2612.11030v1)**
  - *Haoyu Wang, Zhiyu Yang, Zhen Wang et al.*
  - `2026-12-07`
  - Language agents are now given work that runs far longer than one context window. Such work depends on state, what has been received, decided and promised so far, and agent systems hold it by compacting the context and by letting the agent write files. Whether held state stays cor…

- **[When Do Agents Go Wrong: A Failure-Centric Evaluation of Agentic Systems](https://arxiv.org/abs/2612.10794v1)**
  - *Sujoy Nath, Aswini Kumar, Archana Yadav et al.*
  - `2026-12-07`
  - Large Language Model (LLM) based agentic systems are increasingly deployed for complex, long-horizon tasks involving reasoning, planning, and tool use. Current evaluation benchmarks rely almost exclusively on final task success, treating the agent's decision-making process as a b…

- **[SHARD: Sub-Transformer Harnessing for Adaptive Resource-Aware Deployment](https://arxiv.org/abs/2612.11081v1)**
  - *Sudaksh Kalra, Rob Bieman, Dolly Sapra*
  - `2026-12-07`
  - Edge AI systems must deliver on-device inference under strict latency, energy, and memory constraints while adapting to dynamically varying resource budgets at runtime. Vision Transformers (ViTs) achieve state-of-the-art accuracy, but their fixed compute and memory demands hinder…

- **[Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs](https://arxiv.org/abs/2612.10965v1)**
  - *Weiyang Huang, Xuefeng Bai, Kehai Chen et al.*
  - `2026-12-07`
  - Reasoning difficulty varies across tasks and evolves during problem solving, yet LLMs and MLLMs typically offer only coarse, preset modes, with finer-grained control often incurring additional post-training or supervision-construction costs. In this work, we reveal and harness na…

- **[Automated Evaluation Framework for Training Remote Sensing Foundation Models](https://arxiv.org/abs/2612.11413v1)**
  - *Shivangi Sarkar, Heidys Cabrera, Charith Wickrema et al.*
  - `2026-12-07`
  - Large-scale remote sensing (RS) foundation model training can consume substantial computational resources before model failures or limits on downstream utility become apparent. We present an in-training evaluation framework that provides periodic checkpoint-level visibility into…

- **[MusicJudge: A Benchmark for Music Aesthetic Evaluation of Human-Created and AI-Generated Vocal and Instrumental Music](https://arxiv.org/abs/2612.11348v1)**
  - *Xinda Wu, Haoyu Wang, Fangqing Teng et al.*
  - `2026-12-07`
  - Automatic music aesthetic evaluation aims to algorithmically estimate human aesthetic judgments of music. However, existing benchmarks remain heavily skewed toward AI-generated and vocal music, which constrains model generalization to human-created and instrumental music. To addr…

- **[MathClarify: Proactive Clarification for Real-World Multimodal Mathematical Reasoning](https://arxiv.org/abs/2612.10588v1)**
  - *Yucheng Ji, Yu Wu, Yang Li et al.*
  - `2026-12-07`
  - Multimodal mathematical reasoning benchmarks are currently dominated by clean images, on which MLLM-based methods have achieved impressive performance. However, these methods fail in real-world scenarios where visual inputs are imperfect and often exhibit Missing Critical Informa…

- **[CADS-Eval: A Quality Evaluation Framework for Chinese Ambient Digital Scribing](https://arxiv.org/abs/2612.10545v1)**
  - *Jichao Xiong, Shuqing Luo, Feng Zheng et al.*
  - `2026-12-07`
  - Considering Chinese linguistic features and clinical documentation standards, this study proposes a novel multidimensional evaluation framework for Ambient Digital Scribing (ADS) in real-world Chinese clinical settings. It establishes a clinical text-oriented indicator system and…

- **[GraphToolBench: Benchmarking LLMs for Sequential Graph Comprehension and Conflict Identification in Tool Learning](https://arxiv.org/abs/2612.10184v1)**
  - *Feiyang Li, Arijit Khan, Zhan Shi et al.*
  - `2026-12-07`
  - Large language models (LLMs) have advanced rapidly but still exhibit outdated knowledge, unreliable reasoning, and limited real-world interaction. Tool learning addresses these gaps by enabling models to call external tools across four stages: task planning, tool selection, tool…

- **[Text-Residual Visual Token Pruning for Efficient Vision-Language Models via Reinforcement Learning](https://arxiv.org/abs/2612.10406v1)**
  - *Huawei Ji, Junran Zhang, Baixi Chen et al.*
  - `2026-12-07`
  - Visual token pruning is an important approach to accelerating vision--language models (VLMs). Most existing training-free methods use fixed heuristics to estimate token importance, but their effectiveness varies substantially across architectures and compression budgets. To addre…

- **[More Than Just a Model: Evaluating the Effect of Agent Harnesses on Safety](https://arxiv.org/abs/2612.09954v1)**
  - *Achu Menon, Rishi Jha, Ning Yang et al.*
  - `2026-12-06`
  - Harness design shapes agent capability, yet its effects on agent behavior and safety are poorly understood. This gap matters as safety evaluations typically assess models in an evaluation-specific harness that can differ substantially from those used in deployment. We evaluate fo…

- **[OAK-Forge: Measuring and Mitigating Verdict Errors in AI-Infrastructure Agents](https://arxiv.org/abs/2612.09760v1)**
  - *Zhenming Liu, Mingyang Guo, Shuqi Yuan et al.*
  - `2026-12-06`
  - AI-infrastructure agents that tune GPU kernels or quantize models rely on automated verdicts to promote and deliver candidates, yet hardware noise, adaptive search, and runtime tampering routinely corrupt them. We decompose measured-minus-target score error into three interventio…

- **[Livelock in the Agent Harness: Delegation-Induced Liveness Failure in LLM Systems](https://arxiv.org/abs/2612.09306v1)**
  - *Mohammad Hasan, Aciful Khan, Hadi Rashid et al.*
  - `2026-12-06`
  - Agent harnesses increasingly decide termination outside the model: a harness-level completion check must clear a threshold reported by a delegated external channel. We show that an outsider who controls a single schema-valid endpoint can hold that threshold just out of reach, tra…

- **[Self-Activating LLM Backdoors](https://arxiv.org/abs/2612.10049v1)**
  - *Harald Semmelrock, Robin Staab, Kazuki Egashira et al.*
  - `2026-12-06`
  - LLM backdoors pose a critical and growing security risk to LLM systems. However, existing attacks, where adversaries choose specific triggers to activate malicious behavior, assume either an interaction of the adversary with the deployed model or require a correct prediction of t…

- **[TradeCraft: What Decision Processes Set Profitable Trading Agents Apart?](https://arxiv.org/abs/2612.09395v1)**
  - *Zhengnan Guo, Yanmei Gu, Chikang Wang et al.*
  - `2026-12-06`
  - As large language models (LLMs) increasingly operate through agent harnesses that support planning, tool use, and long-horizon execution, evaluating models through static financial tasks provides an incomplete account of their decision-making capabilities. We introduce TradeCraft…

- **[RELAY: A Benchmark for Evaluating the Remediation Value of AI-Generated Security Reports](https://arxiv.org/abs/2612.09971v1)**
  - *Sihab Howlader, Md Shohel Arman*
  - `2026-12-06`
  - AI tools now find security bugs faster than they can be fixed, and the report a finder writes is often the only information the engineer or model repairing the bug receives. Whether such reports actually enable repair is largely unmeasured. We introduce RELAY, a benchmark that sc…

- **[Persona Lives in the Window: Activation Forgets, Text Remembers](https://arxiv.org/abs/2612.09642v1)**
  - *Changshen Han*
  - `2026-12-06`
  - When a conversational persona slides, where does the slide live: in a hidden state the model carries forward, or in the text of the window itself? We answer by intervention, and the answer is the window. Force applied to the activations leaves no vector-specific trace and is forg…

- **[Grounding the Translation of Instruction Data in a Term Bank: 1.5 Million Icelandic Conversations](https://arxiv.org/abs/2612.09840v1)**
  - *Hafsteinn Einarsson*
  - `2026-12-06`
  - Of the English conversations in Dolci-Instruct-SFT, the supervised fine-tuning data of OLMo 3, we translate the 1.5 million whose first prompt is not repeated into Icelandic with an open-weight model, and release the result. Icelandic coins its own technical terms rather than bor…

- **[PIPA: Profile-Inferred Personalization Adaptation for Proactive Agent](https://arxiv.org/abs/2612.08826v1)**
  - *Lam Nguyen, Huaze Tang, Yuanbo Tang et al.*
  - `2026-12-05`
  - Proactive agents must decide whether and how to assist before users explicitly ask for help. This requires inferring how a particular user tends to respond to assistance from limited interaction history. We introduce $PIPA$ (Profile-Inferred Personalization Adaptation), which rep…

- **[Retry, Repeat or Quit: What Small Local Agents Do After a Tool Call Fails](https://arxiv.org/abs/2612.08648v1)**
  - *Mohammad Abdur Rafi Farhab*
  - `2026-12-05`
  - Agent harnesses typically keep a failed tool call and its error message in the conversation, assuming that the error acts as corrective feedback. Prior work on models of up to 1.7B parameters found that this record instead makes the failed call more likely to recur. We test this…

- **[Evaluating Permission Control in LLM Agents: Definitions, Benchmarks, Measurement Validity, and Metrics](https://arxiv.org/abs/2612.08592v1)**
  - *Yang Luo, Wu Xin, Yahui Zhao et al.*
  - `2026-12-05`
  - LLM agents invoke tools and external services on behalf of users, and permission control has become a central problem in agent security. Existing permission evaluations each define their own threat models, authorization scopes, and metrics, so their results cannot be compared acr…

- **[GUI-Geass: Reducing the Cost of GUI Agents via Region-of-Interest Observation](https://arxiv.org/abs/2612.08556v1)**
  - *Zhenxu Zhu, Jiecheng Jiang, Yanwen Xia*
  - `2026-12-05`
  - GUI agents are expensive to run: a major overhead comes from the screenshots, which the model needs to understand the task state and decide the next action. Some methods reduce this overhead by retraining the model or pruning tokens inside it, but they need access to the model's…

- **[GameRecon: Benchmarking and Advancing Interactive World Reconstruction through Recursive Self-Improvement](https://arxiv.org/abs/2612.08539v1)**
  - *Hongmin Zhan, Fanrui Zhang, Guoxin Wang et al.*
  - `2026-12-05`
  - Games provide controllable microcosms of the real world, where reconstruction requires recovering visual appearance and the complex dynamics governing action-driven evolution. We introduce GameRecon-Bench, a benchmark comprising 32 games implemented using browser-based technologi…

- **[Social Harness: Continual Self-Improvement for Robot Social Intelligence](https://arxiv.org/abs/2612.08766v1)**
  - *Dong Won Lee, Hae Won Park, Chaitanya Ahuja et al.*
  - `2026-12-05`
  - Social robots encounter diverse people, environments, and interaction contexts that cannot be fully anticipated at design time. Consequently, both the failures that emerge and the social capabilities needed to address them are often revealed only through real-world interactions.…

- **[HalluFDB: Benchmarking Hallucinations and Interactive Behavior in Full-Duplex Models](https://arxiv.org/abs/2612.08536v1)**
  - *Zhisheng Zhang, Qinglin Zhang, Chong Deng et al.*
  - `2026-12-05`
  - Full-duplex spoken dialogue models can listen and speak simultaneously and perform well on conventional question answering. However, their hallucinations and interactive behavior under adversarial conditions remain underexplored, as models may follow turn-taking rules yet fabrica…


## Finance  (163)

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

- **[Self-Challenging Language Model Agents](https://arxiv.org/abs/2506.01716)**
  - *Yifei Zhou, S. Levine, Jason E. Weston et al.*
  - **NeurIPS 2025** · `2025-06-02`
  - Large language models are quickly becoming the foundation for intelligent agents that are capable of using tools. However, training such agents is challenging because it requires human creation and annotation of a diverse set of tasks, tools, and evaluation criteria. In this pape…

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

- **[Position: Uncertainty Quantification Needs Reassessment for Large-language Model Agents](https://arxiv.org/abs/2505.22655)**
  - *Michael Kirchhof, Gjergji Kasneci, Enkelejda Kasneci*
  - **ICML 2025** · `2025-05-28`
  - Large-language models (LLMs) and chatbot agents are known to provide wrong outputs at times, and it was recently found that this can never be fully prevented. Hence, uncertainty quantification plays a crucial role, aiming to quantify the level of ambiguity in either one overall n…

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

- **[FinBench: A Benchmarking Framework for Stock Market Prediction and Portfolio Allocation](https://dl.acm.org/doi/pdf/10.1145/3770855.3817595)**
  - *Sara Pederzoli, Marta Santacroce, Francesco Guerra et al.*
  - **KDD 2026** · `2026-08-09`
  - Research on stock market prediction relies on public datasets to develop and compare learning-based models. However, existing datasets are often limited to price-based information, cover a restricted set of assets or time periods, or provide only a subset of the heterogeneous sig…

- **[Agent-Diff: Benchmarking LLM Agents on Enterprise API Tasks via Code Execution with State-Diff-Based Evaluation](https://arxiv.org/abs/2602.11224)**
  - *Hubert M. Pysklo, Artem Zhuravel, Patrick Watson*
  - **KDD 2026** · `2026-02-11`
  - We present Agent-Diff, a novel benchmarking framework for evaluating agentic Large Language Models (LLMs) on real-world productivity software API tasks via code execution. Agentic LLM performance varies due to differences in models, external tool access, prompt structures, and ag…


### ACL

- **[BioMedEureka: Turning Real-World Patient Journeys Into A Self-Improving Biomedical Discovery Engine](https://arxiv.org/abs/2612.10515v1)**
  - *Alejandro Lozano, Jeya Maria Jose Valanarasu, Peniel Argaw et al.*
  - **ACL** · `2026-12-07`
  - In this paper, we present BiomedEureka, a self-improving agentic AI framework that aims to turn population-scale real-world patient data from passive observations into an active discovery engine. The key idea is to leverage real-world clinical outcomes as verifiable rewards in re…

- **[Distributed Natural Policy Gradient Primal-Dual Methods for Constrained Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.10422v1)**
  - *Chenhua Fan, Xuanyu Cao, Honghao Wei*
  - **ACL** · `2026-12-07`
  - Multi-agent systems arise in many real-world applications, including connected vehicles, robot teams, and wireless networks. Distributed reinforcement learning enables agents in these systems to learn coordinated policies using local observations and communication with their neig…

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


### EMNLP

- **[MobileGym: A Verifiable and Highly Parallel Simulation Platform for Mobile GUI Agent Research](https://arxiv.org/abs/2605.26114)**
  - *Di Wu, Ruitao Hao, Hai-Yang Wang et al.*
  - **EMNLP 2026** · `2026-05-25`
  - We present MobileGym, a browser-hosted, lightweight, fully controllable environment for everyday mobile use, targeting interaction fidelity without replicating proprietary backends. It enables two capabilities previously out of reach for everyday apps: verifiable outcome signals…

- **[Generator-Assistant Stepwise Rollback Framework for Large Language Model Agent](https://arxiv.org/abs/2503.02519)**
  - *Xingzuo Li, Ke-Hai Chen, Yunfei Long et al.*
  - **EMNLP 2025** · `2025-03-04`
  - Large language model (LLM) agents typically adopt a step-by-step reasoning framework, in which they interleave the processes of thinking and acting to accomplish the given task. However, this paradigm faces a deep-rooted one-pass issue whereby each generated intermediate thought…


### Other / arXiv

- **[DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](https://arxiv.org/abs/2612.10884)**
  - *Dongyang Fan, Alex Gronskiy, JP Vasseur et al.*
  - 🤗 Featured · `2026-12-07`
  - We present a large-scale study of agentic memory on $\textbf{DejaVuBench}$, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API workflows, operational ticketing, algorithmic optimization, and software engineering. We evaluate two forms…

- **[Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?](https://arxiv.org/abs/2612.10511)**
  - *Han Wu, Lu Zhang, Jihao Gu et al.*
  - 🤗 Featured · `2026-12-07`
  - As frontier AI agents advance on financial QA and structured workbook tasks, maintaining benchmark headroom while staying grounded in real-world economic work remains a central challenge; we show that forward, first-principles construction -- faithfully reproducing core instituti…

- **[LLM agents refine a single-site water model](https://arxiv.org/abs/2612.11592v1)**
  - *Alexander Zhao, Achuth Chandrasekhar, Dariush M. Heiranian et al.*
  - `2026-12-07`
  - Automated fitting can tune the parameters of an interatomic potential, but changing its functional form requires diagnosing why a model fails. We report a proof of concept in which large language model (LLM) agents refine the single-site mW water potential through repeated cycles…

- **[The Evolution of the Artificial Pin Factory: Selection Spreads a Division of Labor Among Large Language-Model Agents Where It Pays](https://arxiv.org/abs/2612.11587v1)**
  - *Kevin Vallier, Alejandro Bernardin, Kaveh Pourvand et al.*
  - `2026-12-07`
  - Our hopes of aligning AI agents with human goals increasingly depend on how their interactions with one another are organized. Yet the organization of AI-to-AI networks will be too complex to design directly. Any viable solution to the alignment problem would have to rely to a ve…

- **[Make no mistakes: Autonomous companies in the wild](https://arxiv.org/abs/2612.11474v1)**
  - *Spencer Sunwoo Hong, Sagar Chethan Kumar*
  - `2026-12-07`
  - Companies run autonomously by agents are no longer hypothetical. Because compute can now multiply companies, we expect them to compete for human demand. Winning in the market then becomes a test of a model's capabilities as both a visionary and a manager. We ran seven such compan…

- **[Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration](https://arxiv.org/abs/2612.11426v1)**
  - *Yuanyu Fu, Ruicheng Ma, Yuyuan Feng et al.*
  - `2026-12-07`
  - Large Language Model (LLM)-based agents struggle with complex, long-horizon tasks due to bounded context windows, narrow reasoning trajectories, and limited self-correction. Multi-agent systems address these limitations through collaborative intelligence, defined as the system-le…

- **[Decompile to Learn: Self-Improving 3D Agents via Skill Distillation from Long-Horizon Trajectories](https://arxiv.org/abs/2612.11310v1)**
  - *Mengqi Zhou, Youtian Lin, Yikang Yang et al.*
  - `2026-12-07`
  - We introduce Decompile to Learn, a framework for skill-level recursive self-improvement in agentic 3D modeling. Through long-horizon decompilation, a coding agent constructs an executable 3D program from an image, video, or existing 3D model, recording its edits, the feedback it…

- **[Beyond the Final IC: Recording and Benchmarking the Process of LLM Alpha Mining with QBX](https://arxiv.org/abs/2612.10760v1)**
  - *Yichong Bai, Qi Wang, Zheng Xing et al.*
  - `2026-12-07`
  - Benchmarks of LLM alpha mining score one dimension: the quality of the signal an agent ends with. How the agent got there is rarely recorded: what it tried, what failed and why, what it cost, how much was repeated, how the winner was chosen, and whether the winner can be executed…

- **[TutelaBench: Evaluating the Safety of LLM Planners for Care Robots Among Simulated Humans](https://arxiv.org/abs/2612.10698v1)**
  - *Marlon May, Lisa Dargasz, Jessica Hassibi et al.*
  - `2026-12-07`
  - Large language models are increasingly proposed as high-level planners for assistant robots, including in caregiving. Existing embodied safety benchmarks place the agent in a world without people, where safety is defined as ``not doing dangerous things''. In care, however, failur…

- **[Assemble from Motifs: Efficient Training-Free MILP Instance Generation via Agentic Refinement](https://arxiv.org/abs/2612.10684v1)**
  - *Tianxing Yang, Hua Xu*
  - `2026-12-07`
  - Mixed-integer linear programming (MILP) instances are essential for developing and evaluating modern solvers, yet real-world datasets are often scarce and limited in coverage. Existing MILP instance generators typically reconstruct problem structures, require class-specific gener…

- **[Which Tool Writes the Bytes? Measuring How AI Agents Produce PDF Documents](https://arxiv.org/abs/2612.10139v1)**
  - *Xingyu Shen, Ankit Raj, Huaiyu Guo et al.*
  - `2026-12-07`
  - Byte-level forensics of an AI agent's PDF sees mostly its writer (library, tool or code), not the model. We ran nine models as coding agents in five sandbox images, asking for whole documents, filled templates and new or edited versions of public issuer samples. We read the write…

- **[TxRCA-Bench: Evaluating Agentic Root-Cause Analysis of EVM Exploits from On-Chain Evidence](https://arxiv.org/abs/2612.10624v1)**
  - *Xiaohai Xu*
  - `2026-12-07`
  - DeFi exploit transactions offer a well-specified testbed for AI security agents because each incident pairs a deterministic, publicly auditable on-chain event with a documented root cause. We present TxRCA-Bench, a benchmark of 70 real-world EVM exploit transactions spanning eigh…

- **[CADS-Eval: A Quality Evaluation Framework for Chinese Ambient Digital Scribing](https://arxiv.org/abs/2612.10545v1)**
  - *Jichao Xiong, Shuqing Luo, Feng Zheng et al.*
  - `2026-12-07`
  - Considering Chinese linguistic features and clinical documentation standards, this study proposes a novel multidimensional evaluation framework for Ambient Digital Scribing (ADS) in real-world Chinese clinical settings. It establishes a clinical text-oriented indicator system and…

- **[Two-Stage Classification of Bank Transaction with Decision Trees and MLP-Mixer](https://arxiv.org/abs/2612.10174v1)**
  - *Risako Oh, Hanhua Zhu, Hiroyuki Tanaka et al.*
  - `2026-12-07`
  - Automatic classification of bank transactions is essential for understanding customer behavior and enabling fraud prevention, risk reduction, and tailored financial services. However, this task faces significant challenges including numerous categories and varying vocabularies ac…

- **[Asymmetric Temporal Modulation Distillation for Streaming Multi-Frame Infrared Small Target Detection](https://arxiv.org/abs/2612.10663v1)**
  - *Xiang Zhou, Ruojing Li, Yingqian Wang et al.*
  - `2026-12-07`
  - Multi-frame infrared small target (MIRST) detection requires both effective use of temporal evidence to distinguish dim targets from dynamic clutter and efficient frame-wise inference for practical deployment. Temporal-window methods preserve fine-grained evidence but require mul…

- **[Cost-aware inventory control in RFQ markets](https://arxiv.org/abs/2612.10372v1)**
  - *Nalin Dhiman, Kritika Thakur*
  - `2026-12-07`
  - Inventory intervention links a dealer's current exposure to future quoting opportunities and trading costs. We develop a self-financing framework that treats inventory as a controlled walker and evaluates partial exchange resets through continuation values. We then isolate the co…

- **[Bounds on Trading Exposure in Event Contracts: Position Limits, Accountability Levels, and Incentives to Influence Outcomes](https://arxiv.org/abs/2612.10349v1)**
  - *Maksym Nechepurenko*
  - `2026-12-07`
  - A trader's expected settlement gain from influencing the outcome of a binary event contract depends on the number of contracts held. An exchange may instead express its position controls in dollars at risk. We compare published controls and derive the quantities permitted by stak…

- **[Data-Aware Inductive Miner (Extended Version)](https://arxiv.org/abs/2612.11704v1)**
  - *Margarida Ferreira, Inês Lynce, Ruben Martins et al.*
  - `2026-12-07`
  - Modeling and analyzing data-dependent dynamic systems is a fundamental problem in AI, with applications spanning planning, verification, business process management, and process mining. A central task in this setting is process discovery, which aims at automatically synthesizing…

- **[Can Area and Delay Feedback Improve Four-Run Logic Synthesis?](https://arxiv.org/abs/2612.11467v1)**
  - *Zixin Jia, Chengzhu Zhang*
  - `2026-12-07`
  - A designer with four synthesis attempts can commit to four recipes in advance or use the first two outcomes to choose the last two. We tested both strategies on mapped area-delay product (ADP). We fitted the policies on 19 OpenABC-D circuits and evaluated them on 23 circuits from…

- **[JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets](https://arxiv.org/abs/2612.10937v1)**
  - *Chao Li, Yong Guan, Yingying Yu et al.*
  - `2026-12-07`
  - LLM judges that label items in place of human annotators are usually weighted equally, or by their accuracy on a few hand-labeled items. We cast judge weighting as a portfolio problem. Each judge is an asset whose return on an item is its correctness (1 or 0) minus the chance lev…

- **[Effort Reallocation in Self-Verifying LLM Agent Teams](https://arxiv.org/abs/2612.10099v1)**
  - *Ömer Bıçakcıoğlu, Mehmet M. Dalkilic, Hasan Kurban*
  - `2026-12-06`
  - Autonomous problem-solving systems depend on solver agents to produce candidate solutions and on verifiers to evaluate them under a shared compute budget. Generating a fixed number of candidates per task is costly. In practice, as in self-debugging coding agents and test-driven r…

- **[Financial Forecasting from Documents Under a Fixed Inference Budget](https://arxiv.org/abs/2612.09951v1)**
  - *Sebastian Böhler*
  - `2026-12-06`
  - This report describes our system for Track 4 of the Agenthon 2026 forecasting competition, where we placed 2nd of 63 teams. For each company or economic series in a question, the agent has to predict a value, give a 90% interval and quote the documents it uses as evidence. All te…

- **[One Order, One Vote: How GRPO's Reward Normalization Reweights an Execution Desk, Measured Exactly](https://arxiv.org/abs/2612.09851v1)**
  - *Nilay Tiwari*
  - `2026-12-06`
  - Reinforcement learning is widely used in quantitative finance, from execution and market making to hedging and LLM agents. Group Relative Policy Optimization (GRPO) standardizes rewards within each training instance before every update. We show that this default quietly changes w…

- **[TradeCraft: What Decision Processes Set Profitable Trading Agents Apart?](https://arxiv.org/abs/2612.09395v1)**
  - *Zhengnan Guo, Yanmei Gu, Chikang Wang et al.*
  - `2026-12-06`
  - As large language models (LLMs) increasingly operate through agent harnesses that support planning, tool use, and long-horizon execution, evaluating models through static financial tasks provides an incomplete account of their decision-making capabilities. We introduce TradeCraft…

- **[B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating](https://arxiv.org/abs/2612.09352v1)**
  - *Xinyi Wang, Jinyi Han, Zishang Jiang et al.*
  - `2026-12-06`
  - Skills allow large language model (LLM) agents to reuse experience across related tasks. However, the same skill may help one model but harm another, so skill utility depends on the model that follows it. Generating or revising a skill should therefore use that model's behavior.…

- **[Capturing and Assessing Experimentally Altered States of Consciousness With Conversational Agents in Cognitive Neuroscience](https://arxiv.org/abs/2612.09258v1)**
  - *Juan Carlos Farah, Louis Albert, Fosco Bernasconi et al.*
  - `2026-12-06`
  - Large language models (LLMs) are increasingly used for psychological text analysis and as conversational agents in mental health settings. While LLM-powered agents have recently been deployed as automated interviewers in survey, clinical, and forensic settings, their use for capt…

- **[Environmental, Social, and Governance-aware portfolio investing in the presence of the risk-free asset and cardinality constraint](https://arxiv.org/abs/2612.09652v1)**
  - *Przemysław Juszczuk, Ignacy Kaliszewski, Janusz Miroforidis*
  - `2026-12-06`
  - In the financial research community, the need to consider more aspects than return and risk, such as dividends, liquidity, and social responsibility, was noticed early. In particular, the popularity of environmental, social, and governance responsible investment has considerably…

- **[Now, Not Next: Current-Correctness Supervision for Adaptive Computation](https://arxiv.org/abs/2612.09641v1)**
  - *Yan Mu, Weixin Guan, Fuchun Lin*
  - `2026-12-06`
  - Language models operating with fixed network depths or predefined reasoning budgets may expend additional computation even after obtaining correct answers. Adaptive stopping aims to improve the accuracy-latency trade-off, yet a fundamental question remains: does effective stoppin…

- **[SHIBA: Benchmarking In-Database ML Inference over Images and Relational Data](https://arxiv.org/abs/2612.09408v1)**
  - *Douglass Oscarson, Jaykumar Tandel, Lulu Xie et al.*
  - `2026-12-06`
  - Emerging applications such as identity-document fraud detection require SQL queries that invoke machine learning inference over image data and tabular metadata together, nesting predictions in SELECT, WHERE, HAVING, and ORDER BY clauses. Modern database systems support such workl…

- **[Verbind: A Universal Spatial Client and Consent-Gated Runtime for ECMA-430 NLIP Agents](https://arxiv.org/abs/2612.09034v1)**
  - *Aadvait Hirde, Sagar Samtani*
  - `2026-12-05`
  - The growing number of AI agents available for travel, finance, and other high-impact tasks has become a significant coordination concern. Users often copy and forward the results of these agents across separate applications to complete a task that crosses organizations. Proactive…

- **[Prompt, Prove, Patch: The Neuro-Symbolic Loop for General Policy Synthesis](https://arxiv.org/abs/2612.08961v1)**
  - *Dominik Drexler, Markus Fritzsche, Farid Musayev et al.*
  - `2026-12-05`
  - Generalized planning seeks a general policy that solves every solvable task in a problem class. Existing learning methods typically assume a fixed set of training tasks. Constructing this set by hand can be time-consuming because it must expose the range of situations relevant to…

- **[Specialize by Subtraction: Deployment-Specific Configuration of Coding Agents](https://arxiv.org/abs/2612.08852v1)**
  - *Shu Chi, Xiangyu Wen*
  - `2026-12-05`
  - Coding agents receive tool definitions and instructions for capabilities that a deployment may rarely use. We present specialization by subtraction, a deployment-level method for selecting a smaller tool set based on workload requirements, tool-use evidence, and dependencies. We…

- **[QuantCrew: Multi-Agent Replication and Claim Verification in Quantitative Finance](https://arxiv.org/abs/2612.08834v1)**
  - *Deying Song, Xueying Ding*
  - `2026-12-05`
  - Empirical claims in data-intensive science frequently weaken under replication, carrying asymmetric costs when false positives misdirect downstream decisions, yet large language model agents prioritize task completion over evidentiary reliability. On time-indexed data, underspeci…

- **[VeriLing: A Linguistic Measurement Framework with a Formally Verified Core](https://arxiv.org/abs/2612.08710v1)**
  - *Yanjie Zhang*
  - `2026-12-05`
  - Understanding the details of an extended AI answer involves predicting word combinations, integrating syntactic dependencies, and recovering compressed relations and meanings. Linguistic research identifies concrete phenomena associated with these processing demands. Measuring th…

- **[Evaluating Permission Control in LLM Agents: Definitions, Benchmarks, Measurement Validity, and Metrics](https://arxiv.org/abs/2612.08592v1)**
  - *Yang Luo, Wu Xin, Yahui Zhao et al.*
  - `2026-12-05`
  - LLM agents invoke tools and external services on behalf of users, and permission control has become a central problem in agent security. Existing permission evaluations each define their own threat models, authorization scopes, and metrics, so their results cannot be compared acr…

- **[How Do Developers Refactor Agents? Types, Technical Debt, and Effects in LangGraph Systems](https://arxiv.org/abs/2612.08565v1)**
  - *Emna Ksontini, Tyler Gregory, Amine Barrak*
  - `2026-12-05`
  - LLM-based agents are rapidly moving into production. Their behavior is governed by an orchestration layer that defines the tools a model can invoke, the state carried between steps, and the conditions under which execution stops. This layer is written and maintained by developers…

- **[AI Versus Hackers in Sustained Offensive Cyber Engagements](https://arxiv.org/abs/2612.08464v1)**
  - *Marius Vangeli, Joel Brynielsson, Mika Cohen et al.*
  - `2026-12-05`
  - The financial and human resources required to execute cyberattacks have historically constrained their frequency and scale, but large language models are now rapidly reshaping the field of cybersecurity. However, there is still limited insight into how AI agents compare to human…

- **[A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization](https://arxiv.org/abs/2612.08441v1)**
  - *Jiawei Sun, Ruijie Ye, Zhennan Pang et al.*
  - `2026-12-05`
  - As AI systems evolve into tool-using agents, open-ended optimization can proceed through repeated intervention and reliable evaluation. Yet many existing systems remain workflow-centric, with predefined stages and roles, and follow a single lineage or rely on hand-designed explor…

- **[FinAuditor: A Proactive Traceable Auditor for Assessing Financial Decision Credibility and Report Quality](https://arxiv.org/abs/2612.08550v1)**
  - *Tianshi Cai, Zimu Wang, Xueqing Peng et al.*
  - `2026-12-05`
  - LLM-as-a-Judge is widely used for financial report assessment, but it often lacks proactive evidence seeking and traceable decision-making. We introduce FinAuditor, an agentic auditor that reframes financial report assessment as a proactive, tool-augmented process verification, r…

- **[Scale, Timing, and Structure Outside the Experts: Auditing Expert Specialisation in a Financial Mixture-of-Experts](https://arxiv.org/abs/2612.08821v1)**
  - *Shun-Wen Lin, Mi-Yen Yeh, Wei-Pang Kao*
  - `2026-12-05`
  - Claims that mixture-of-experts models develop specialised experts usually rest on per-expert statistics that are rarely tested against targeted controls. We audit four such probes on 100 independently trained mixture-of-experts portfolio networks allocating Taiwanese equities. Ev…

- **[RAIL-GAD: Relation-Aware Inconsistency Learning for Cross-Domain Zero-Shot Node Anomaly Detection on Multiplex Graphs](https://arxiv.org/abs/2612.08801v1)**
  - *Chundong Liang, Yongqi Huang, Dongxiao He et al.*
  - `2026-12-05`
  - Multiplex graphs represent real-world systems in which nodes interact through multiple types of relations. Multiplex graph anomaly detection (MGAD) aims to identify nodes that exhibit anomalous behavior within individual relations or inconsistent behavior across relations, with i…

- **[Context Trading in the G20 Context](https://arxiv.org/abs/2612.08823v1)**
  - *N. S. Gonchar, O. P. Dovzhyk, A. S. Zhokhin et al.*
  - `2026-12-05`
  - The paper contains a productive application of original concept for world trading description. The comprehensive model created on this ground with the criterion of complete market clearing, a constructive description of all equilibrium states, an original algorithm for finding eq…

- **[Event-driven state-adaptive spiking GNNs for sparse temporal graph forecasting](https://arxiv.org/abs/2612.08878v1)**
  - *Zhizhong Tan, Haoran Luo, Ningning Zhang et al.*
  - `2026-12-05`
  - Empirical studies in asset pricing indicate that the impact of market events on asset prices propagates along the correlation structure in a discontinuous, pulse-like decaying manner, information intensity diminishes exponentially with graph distance, and the propagation speed sh…

- **[Risk Budget Allocation: Does the Risk Metric Matter?](https://arxiv.org/abs/2612.08778v1)**
  - *Caterina Pastorino, Pierpaolo Uberti*
  - `2026-12-05`
  - Given a reference risk measure, risk budgeting allocates exposures so that each asset contributes a predetermined amount to total portfolio risk. This allocation rule has become very popular among academics and practitioners alike due to its numerical stability and consistent out…


---
*Generated 2026-12-08 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
