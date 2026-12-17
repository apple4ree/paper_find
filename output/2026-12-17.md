# Daily Paper Digest — 2026-12-17 (Thursday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**559 unique papers** (712 topic-entries — cross-topic papers counted once per category)

---

## Agent  (423)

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


### KDD

- **[Adaptive Financial Sentiment Analysis for NIFTY 50 via Instruction-Tuned LLMs ,RAG and Reinforcement Learning Approaches](https://arxiv.org/abs/2512.20082)**
  - *Chaithra Sadashiva Kotekar, B. Mohan, Kamesh Kadimisetty*
  - **KDD 2025** · `2025-12-17`
  - Financial sentiment analysis plays a crucial role in informing investment decisions, assessing market risk, and predicting stock price trends. Existing works in financial sentiment analysis have not adequately considered the impact of stock prices or market feedback on sentiment…


### ACL

- **[Unit Tests for Circuit Boards: Closing the Feedback Loop for AI Hardware Design](https://arxiv.org/abs/2612.27211v1)**
  - *Ruirong Huang, Zhe Ou, Jienan Chen et al.*
  - **ACL** · `2026-12-16`
  - AI agents can design circuit boards, but they have no unit tests to check their own edits. Design-rule checks cover only the fabricator's geometry rules, not the limits in each part's datasheet, so violations of those limits surface weeks later on a built board. We present PCBUni…

- **[Weight-Space Response Oracles: Generalizing Program Equilibrium from Code to Neural Weights](https://arxiv.org/abs/2612.26840v1)**
  - *Yue Lin, Baoxiang Wang, Wenhao Li et al.*
  - **ACL** · `2026-12-16`
  - Action-level equilibria often trap self-interested agents in inefficient outcomes, and querying a large language model (LLM) at every step inherits these incentives at repeated inference cost. Committing to inspectable programs, as in Code as Policy and program equilibrium, susta…

- **[Reinforcement Learning for Spatial Decision Making: Methodological Gaps in GIScience and a Research Agenda](https://arxiv.org/abs/2612.25789v1)**
  - *Ebenezer Afrifa-Yamoah, Stephen Bradshaw, Yaw Kwaafo Awuah-Mensah et al.*
  - **ACL** · `2026-12-16`
  - Reinforcement learning (RL) is increasingly used for spatial decision-making, including navigation, coordination, sensor placement, and resource allocation, but evaluation practices remain underdeveloped. This scoping review synthesises spatial RL research across computer science…

- **[Certified Wrong: How Knowledge Representation Shapes Cost and Silent Failure Under Drift](https://arxiv.org/abs/2612.23811v1)**
  - *Shivraj S. Bhatti, Harshal Nahane*
  - **ACL** · `2026-12-15`
  - Modern agent stacks compile organizational rules into symbolic verifiers, semantic layers, or ontology gates. On volatile operational rules, keeping those compiled artifacts synchronized with moving upstream systems is hard, and the gap introduces two under-studied behavioral fai…

- **[When the Agent's Model Is the Attacker: Prompt-Injection Defenses as Control Protocols](https://arxiv.org/abs/2612.23265v1)**
  - *Markiian Chaklosh, Kamil Faber, Bartłomiej Śnieżyński*
  - **ACL** · `2026-12-14`
  - Architectural defenses such as CaMeL, Progent, ROPE and FORGE stop prompt injection by constraining where tool-call arguments come from or which calls may run. They assume that the attacker controls the data an agent reads. We ask whether they still help when the attacker is the…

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


### Other / arXiv

- **[AuraWorld: An Agent Harness for Self-Evolving Code to World](https://arxiv.org/abs/2612.26709)**
  - *Yaqi Zhao, Zeyue Tian, Lin Wang et al.*
  - 🤗 Featured · `2026-12-16`
  - In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model toward realistic observations. As the creator of this world, the agent should be responsible for observing it, revising it, and making it inc…

- **[VideoFoundry: A Self-Evolving Agentic Data Engine for Scalable Video Collection and Annotation](https://arxiv.org/abs/2612.26190)**
  - *Seohyun Lee, Dohwan Ko, Jihwan Park et al.*
  - 🤗 Featured · `2026-12-16`
  - Adapting Video Large Language Models (VideoLLMs) to new domains and tasks requires large-scale training data comprising relevant videos and reliable annotations, yet manually constructing such data is labor-intensive and prohibitively expensive. Recent agentic pipelines automate…

- **[Toy Challenge: How Well Have Visual Agents Mastered Basic Action Abilities?](https://arxiv.org/abs/2612.26079)**
  - *Tongxu Luo, Jiaxi Bi, Zilong Huang et al.*
  - 🤗 Featured · `2026-12-16`
  - Frontier AI agents now excel in competition math, coding, and static visual reasoning. However, on the simplest physical interactions humans master in early childhood, they still struggle dramatically. Existing benchmarks either test passive perception without manipulation or ent…

- **[Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure](https://arxiv.org/abs/2612.26213)**
  - *Annah Augier, Arthur Chevalier, Benjamin Rey et al.*
  - 🤗 Featured · `2026-12-16`
  - We introduce Digital World Models (DWMs), a family of novel world models that learn the physics of clouds. Cloud infrastructure downtime already costs hundreds of billions of dollars a year, while AI agents are increasing system failures and security breaches at machine speed, ma…

- **[JevAgent: Bringing Decision Models into Agent Systems](https://arxiv.org/abs/2612.26255)**
  - *Tao Zhang, Ziqi Zhang, Zongyang Ma et al.*
  - 🤗 Featured · `2026-12-16`

- **[NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2612.25663)**
  - *Chengzhi Liu, Zhuo Liu, Yichen Guo et al.*
  - 🤗 Featured · `2026-12-16`
  - Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RS…

- **[WebSearchActions: Harnessing Site Search Endpoints for Agentic and Federated Search](https://arxiv.org/abs/2612.26861)**
  - *Michael Dinzinger, Saber Zerhoudi, Michael Granitzer*
  - 🤗 Featured · `2026-12-16`

- **[PLAMI: Efficient Robot Agents for Long-Horizon Manipulation](https://arxiv.org/abs/2612.19034)**
  - *Sara Pieri, Paul Pacaud, Josef Sivic et al.*
  - 🤗 Featured · `2026-12-11`

- **[Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction](https://arxiv.org/abs/2612.10899)**
  - *Cheng Wan, Yongsen Mao, Zhiyang Dou et al.*
  - 🤗 Featured · `2026-12-07`

- **[Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring](https://arxiv.org/abs/2612.25928)**
  - *Zhangchi Feng, Yangyifei Luo, Zhuoxiao Yang et al.*
  - 🤗 · `2026-12-16`
  - In open-ended bioinformatics research, several analyses can support defensible conclusions. Evaluating an autonomous agent therefore requires assessing how it justifies its claims, even when no single reference answer exists. We introduce Codar-Bio-Bench, a benchmark of 20 studie…

- **[Measure, Don't Memorize: Scale-Equivariant Metric Grounding for 3D Large Language Models](https://arxiv.org/abs/2612.26381)**
  - *Zimo Xu, Xiuxi Pan*
  - 🤗 · `2026-12-16`
  - 3D large language models (3D-LLMs) answer metric questions such as "how long is the couch?" from point clouds. We test whether they measure or recall: rescaling a scene by $α$ multiplies every correct size by $α$, yet the answers of five open 3D-LLMs barely move, with mean scale…

- **[Ocyroe: Learning and Verifying Draft Trees for Long-Horizon Speculative Decoding](https://arxiv.org/abs/2612.26162)**
  - *Hui Zeng, Xinran Wei, Wenxuan Hou et al.*
  - 🤗 · `2026-12-16`
  - Tree-based speculative decoding accelerates autoregressive large language models by verifying branching multi-token continuations in parallel. However, in long-horizon generation with large contexts and extended outputs, draft trees lose speedup to two bottlenecks: uncalibrated d…

- **[Chain-of-World: Video Editing Where the World Follows the Laws of Physics](https://arxiv.org/abs/2612.26047)**
  - *Zikang Wang, Zhao Wang, Zhengtao Wu et al.*
  - 🤗 · `2026-12-16`
  - Video editing is an important problem in computer vision. Although great progress has been achieved with diffusion models, existing methods often fail to keep edits consistent with physical laws. To tackle this problem, we propose a novel Chain-of-World (CoW) agentic framework. S…

- **[Can Weight-Space Programming Replace GRPO for LLM Post-Training?](https://arxiv.org/abs/2612.25872)**
  - *Kuiye Ding, Zhen Huang, Han Chen et al.*
  - 🤗 · `2026-12-16`
  - Weight-space programming (WSP) has recently gained rapid traction for enabling frontier LLM agents to directly edit models' weights without gradients, raising the question of whether it can replace reinforcement learning for post-training. To investigate this, we evaluate WSP aga…

- **[Apriel Agent Preview: Efficient Post-Training for Enterprise Agents](https://arxiv.org/abs/2612.25636)**
  - *Shruthan Radhakrishna, Esakkivel Esakkiraja, Masoud Hashemi et al.*
  - 🤗 · `2026-12-15`
  - We introduce Apriel Agent Preview, an open-weight enterprise agent post-trained from google/gemma4-26B-A4B-it. Our post-training recipe strengthens enterprise performance on a modest compute budget (approximately 12,500 GPU-hours) while retaining the base model's broader capabili…

- **[FEAL: The First Exam for Agentic Laboratories](https://arxiv.org/abs/2612.25628)**
  - *Renxiong Wang, Jingxuan Fan, Xueying Ding et al.*
  - 🤗 · `2026-12-15`
  - AI agents are reshaping scientific discovery by helping scientists generate hypotheses, design experiments, and interpret data. In some laboratories, agents now operate equipment and decide what to measure next. That autonomy requires agents to recognize when a measurement has fa…

- **[MOSAIC: Benchmarking Late-Bound Robotic Manipulation](https://arxiv.org/abs/2612.27226v1)**
  - *Tingyi Yang, Yinghua Zhou, Hao Gu et al.*
  - `2026-12-16`
  - Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insuff…

- **[Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development](https://arxiv.org/abs/2612.27214v1)**
  - *Mantas Mazeika, Addison J. Wu, Richard Ren et al.*
  - `2026-12-16`
  - Frontier AI companies are increasingly using AIs to build AIs, a process known as recursive self-improvement (RSI). RSI is widely viewed as a risky process that could rapidly slip out of control, with catastrophic consequences. As AIs take on more research and development, conseq…

- **[Prior Beliefs about Causal Structure: On the Consequences of Assuming Exchangeability](https://arxiv.org/abs/2612.27143v1)**
  - *Mauricio Gonzalez-Soto*
  - `2026-12-16`
  - In Bayesian nonparametric inference, an agent may choose a prior over causal graphs on the grounds of symmetry and full support without having considered what probabilities she wishes to assign to particular causal claims. To what extent are these probabilities already determined…

- **[CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents](https://arxiv.org/abs/2612.27096v1)**
  - *Giovanni Dettori, Matteo Boffa, Danilo Giordano et al.*
  - `2026-12-16`
  - Single-target benchmarks offer limited insight into how LLM-based penetration testing agents combine exploration and exploitation across hosts. We present CyberMaze, a framework that automatically converts existing vulnerable environments into reusable capture-the-flag (CTF) chal…

- **[BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI](https://arxiv.org/abs/2612.27086v1)**
  - *Qizhen Lan, Hang Zhang, Xiangchen Guan et al.*
  - `2026-12-16`
  - Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchm…

- **[From Actions to Agents: Constructing canonical percept-action loops from causal models](https://arxiv.org/abs/2612.27078v1)**
  - *Joséphine Pazem, Hans J. Briegel, Lukas J. Fiderer*
  - `2026-12-16`
  - Characterizing natural and artificial systems in terms of their agential properties is an interdisciplinary challenge. Part of the difficulty is that, even for the same observable process, what we regard as the agent can depend on the scale of organization we consider and on wher…

- **[Lyncia-o1: Learning Multi-Session Counseling through Interactive Reinforcement Learning](https://arxiv.org/abs/2612.27068v1)**
  - *Shihao Xu, Weiling Chen, Zhenlin Zhang et al.*
  - `2026-12-16`
  - In multi-session counseling, an intervention can shape what a client discloses in later sessions. Supervised fine-tuning (SFT) on recorded dialogues teaches a model to imitate individual replies but gives it no opportunity to observe how clients respond to its own interventions.…

- **[MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning](https://arxiv.org/abs/2612.27067v1)**
  - *Peter Sushko, Guang Yang, Mingqian Zheng et al.*
  - `2026-12-16`
  - Web agents automate complex online workflows by directly operating a web browser. The strongest agents today are built on proprietary models behind closed APIs, and the few open alternatives do not release the full details of their training procedures, leaving practitioners witho…

- **[TrialCopilot: An agentic AI system for target trial emulation using real-world data](https://arxiv.org/abs/2612.27064v1)**
  - *Jonas Schröder, Jonas Schweisthal, Philip Heesen et al.*
  - `2026-12-16`
  - Real-world data offer substantial opportunities to generate evidence for clinical treatment decisions, particularly when randomized controlled trials (RCTs) are unavailable or infeasible. However, translating a clinical question into a rigorous target trial emulation (TTE) remain…

- **[Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Laboratory](https://arxiv.org/abs/2612.27063v1)**
  - *Jiajie Mei*
  - `2026-12-16`
  - In open-ended scientific research, the problem may be well defined, while the mathematical structures worth discovering and the criteria for meaningful progress are not known in advance. We explore how AI research systems can pursue such questions, and how scientific investigatio…

- **[Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems](https://arxiv.org/abs/2612.27056v1)**
  - *Milan Ganai, Jadelynn Dao, Finley R. Holt et al.*
  - `2026-12-16`
  - As agentic embodied systems grow in capability, ensuring safety becomes increasingly difficult as decisions span heterogeneous layers of autonomy. Conventional safety mechanisms provide physically grounded guarantees but struggle to accommodate implicit, context-dependent, and dy…

- **[StatValidBench: Benchmarking Statistical Conclusion Support in Data Analysis Agents](https://arxiv.org/abs/2612.26972v1)**
  - *Liang You, Jingzhuo Hu, Zhiyin Zhou et al.*
  - `2026-12-16`
  - Data-analysis agents are often evaluated by whether they execute code or complete a requested workflow. Operational success, however, does not guarantee that the final statistical conclusion follows from the data under the stated study conditions. We introduce StatValidBench to e…

- **[Agent-Driven Optimization for Semantic Query Plans](https://arxiv.org/abs/2612.26961v1)**
  - *Joy Ren, Matthew Russo, Michael Cafarella et al.*
  - `2026-12-16`
  - Semantic query processing engines use LLM-powered maps, filters, joins, and aggregates to query large unstructured datasets. These engines execute trees of LLM-powered and relational operators called semantic query plans. Optimizing these plans is difficult due to the combinatori…

- **[Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents](https://arxiv.org/abs/2612.26947v1)**
  - *Aymen Fakhreddine*
  - `2026-12-16`
  - Delegated LLM agents act for a principal, yet text written by third parties, such as a product listing, can redirect them. Monitors that flag suspicious steps for human audit are a basic safeguard, and model uncertainty is often proposed as a cheap signal for them. We test whethe…

- **[Nobody Reads the Code Anymore. Time for Software Engineering!](https://arxiv.org/abs/2612.26924v1)**
  - *Giuseppe Destefanis, Daniel Graziotin*
  - `2026-12-16`
  - Nobody reads the code anymore, or soon nobody will. AI agents write it, other agents review it, and in a growing number of teams it ships without a person reading the diff. Researchers and practitioners respond by adapting code review, governance, and quality control so that a pe…

- **[ACES: Specializing Query Engines with AI Agents under Assumption Contracts](https://arxiv.org/abs/2612.26905v1)**
  - *Chenyang Zhang, Baotong Lu, Ruize Tang et al.*
  - `2026-12-16`
  - LLM coding agents have made it practical to generate fast workload-specialized query engines without high-cost manual engineering. Yet existing approaches leave assumptions implicit and blindly trust the agent to decide them, leading to over-specialization that risks correctness…

- **[ReValue: Betting Against the Majority in Prediction Markets Reduces Conformity and Improves Multi-Agent Reasoning](https://arxiv.org/abs/2612.26870v1)**
  - *Justin Chih-Yao Chen, Zaid Khan, Joykirat Singh et al.*
  - `2026-12-16`
  - Multi-agent reasoning often aggregates the answers from several large language model (LLM) agents by voting or by discussion. However, they both have specific limitations, especially on hard problems. Majority voting selects the most frequent answer, so it discards correct answer…

- **[Towards a medical world model: architecture, roadmap and endgame](https://arxiv.org/abs/2612.26808v1)**
  - *Xiaofan Zhang, Hongsheng Li, Qi Dou et al.*
  - `2026-12-16`
  - Artificial intelligence (AI) systems can now interpret medical images, take a patient history through dialogue and, increasingly, act as agents. To learn from the consequences of their actions, these agents need an environment that can simulate those consequences. Patient care of…

- **[DuplexGUI: Benchmarking Full-Duplex Interaction for GUI Agents](https://arxiv.org/abs/2612.26760v1)**
  - *Haowen Hu, Liuxin Zhang, Hui Li et al.*
  - `2026-12-16`
  - Despite advances in visual grounding and multi-step task execution, GUI agents are commonly evaluated under pre-specified task requirements that remain fixed throughout execution. In practice, user intent and interface states continue to evolve during execution, requiring bidirec…

- **[An Email-Based Marine Data-Science Agent](https://arxiv.org/abs/2612.26727v1)**
  - *Willi Rath, Valentin Buck, Johannes F. Loser et al.*
  - `2026-12-16`
  - Agents built on large language models (LLMs) can find data, write and run code, and produce figures and reports, but there are concerns about data security, intellectual property, and the correctness of the results. Open marine data avoid some of these concerns and hence may offe…

- **[SciProgramBench: Can Coding Agents Rebuild Scientific Software from Scratch?](https://arxiv.org/abs/2612.26678v1)**
  - *Yuyang Wu, Qiyao Xue, Zhaoyang Chu et al.*
  - `2026-12-16`
  - Scientific research rests on software, and coding agents are beginning to write it. Existing benchmarks test isolated functions, scripts, or patches, or they ask for whole programs and check only that the code builds, runs, and matches its interface. For scientific software this…

- **[Explicit Intelligence: Scaling Real-Time and Closed-Loop Code-as-Policies for Robot Deployments](https://arxiv.org/abs/2612.26639v1)**
  - *Jianfei Guo, Yufeng Jin, Weiran Liao et al.*
  - `2026-12-16`
  - Long-horizon manipulation faces a long tail of scenarios, objects, and exceptions. Learned policies keep capability in network weights and pay for each new scenario and task with demonstrations and retraining; LLM coding agents that reason at run time pay on every execution. We p…

- **[Multimodal Learning Analytics in Open-Ended Learning Environments](https://arxiv.org/abs/2612.26618v1)**
  - *Gautam Biswas, Joyce H. Fonteles, Clayton Cohn et al.*
  - `2026-12-16`
  - This chapter provides an overview of Multimodal Learning Analytics (MMLA) and introduces a Human-AI framework for implementing MMLA in K-12 open-ended learning environments. In these contexts, learning encompasses conversation, gestures, emotional expressions, and rich interactio…

- **[BlueprintAgent v2: Relation-Level Agent Control for Constructing Structural Digital Assets from Technical Drawings](https://arxiv.org/abs/2612.26617v1)**
  - *Zhouyuan Xu, Chen Yang, Haoyang Zhao et al.*
  - `2026-12-16`
  - Computable structural digital assets of existing buildings provide a physical substrate for embodied-agent environments, physics-grounded world modeling, and lifecycle digital twins. Constructing these assets from scanned drawings remains largely manual because structural relatio…

- **[Online Fair Division with Unreliable Predictions](https://arxiv.org/abs/2612.26547v1)**
  - *Tianqi Chen*
  - `2026-12-16`
  - We study deterministic online fair division among $n \ge 2$ agents with nonnegative additive valuations, where $m$ indivisible goods arrive in arbitrary order and are assigned irrevocably as their values are revealed. The algorithm receives predictions of each agent's total value…

- **[ProSeek-Bench: Do Mobile Agents Know What to Seek and When to Proact?](https://arxiv.org/abs/2612.26541v1)**
  - *Jie Yin, Mu Qiao, Sitong Gong et al.*
  - `2026-12-16`
  - We propose ProSeek-Bench, a benchmark for online need commitment that jointly evaluates implicit-need recognition, evidence acquisition, and intervention timing in proactive mobile assistance. To examine whether plausible need predictions translate into timely, evidence-supported…

- **[Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation](https://arxiv.org/abs/2612.26529v1)**
  - *Vadim Liventsev, Arseny Kravchenko, Joey Orlando et al.*
  - `2026-12-16`
  - Well over a hundred benchmarks now claim to evaluate safety, security, or guardrails for AI agents, yet system rankings across them show essentially no agreement (Kendall's $W=0.10$, $p=0.94$) and nearly every new defense paper still invents its own suite. We argue that these sym…

- **[The Duty to Remember Memory: the DORY Unified SKOS Thesaurus of Memory Definitions](https://arxiv.org/abs/2612.26458v1)**
  - *Krysto Dagues de la Hellerie, Mokhtar Boumedyen Billami, Catherine Faron et al.*
  - `2026-12-16`
  - Memory systems have been studied across multiple domains. Psychology and cognitive neurosciences studied human memory, knowledge management surveyed and designed corporate memories for decades, and artificial intelligence research developed many types of memories including the la…

- **[KG-Based Memory of Intervention Scenarios and Decisions for Agents Assisting Industrial Maintenance](https://arxiv.org/abs/2612.26456v1)**
  - *Krysto Dagues de la Hellerie, Mokhtar Boumedyen Billami, Catherine Faron et al.*
  - `2026-12-16`
  - The operational memory of maintenance technicians constitutes a strategic asset that is rarely formalized. In industrial environments, this knowledge, accumulated through years of field experience, is primarily transmitted orally and remains highly vulnerable to staff turnover. T…

- **[Formally Verifying Signal's Security at the Machine-Code Level](https://arxiv.org/abs/2612.26424v1)**
  - *Swarat Chaudhuri, Andrew Ferraiuolo, Anton Kovsharov et al.*
  - `2026-12-16`
  - Formal verification is an approach to software correctness in which one mathematically proves that a program satisfies a logical specification. While the method provides rigorous guarantees, it has historically been difficult to scale to real-world software. Here we show that adv…

- **[Agent-written tapeless adjoints: a rule-constrained writer-reviewer procedure for hand-style reverse-mode automatic differentiation in C++ and CUDA](https://arxiv.org/abs/2612.26419v1)**
  - *Andrew Green, Carolyn Devereux, Raimund Kirner et al.*
  - `2026-12-16`
  - Reverse-mode automatic differentiation is central to optimisation, inverse problems and gradient-based inference. Handwritten adjoints offer control over execution time, memory use and parallel execution but require specialist effort to construct, verify and maintain. We present…

- **[XR-Harness: Unified Embodiment Primitives for Physical Foundation Models](https://arxiv.org/abs/2612.26417v1)**
  - *Heiro Lin, Vincent Chen, Haolin Zhuang et al.*
  - `2026-12-16`
  - General-purpose physical intelligence requires more than learning direct mappings from observations and states to actions. It requires organizing sustained, goal-directed interaction across multiple representations of a continuously evolving physical world, where models reason, a…

- **[Benchmarking the Energy of Successful AI Goals on the NVIDIA GB10: Readings, Trust and a Public Leaderboard](https://arxiv.org/abs/2612.26400v1)**
  - *Deepak Panigrahy, Sirisha Kota, Alex Flesher et al.*
  - `2026-12-16`
  - The energy efficiency of an AI system should be judged by how efficiently it accomplishes useful tasks, not only by how efficiently it generates tokens. The distinction matters most for agents, where extra model calls, retries and wrong answers raise energy without a proportional…

- **[BrepRevise: Agentic Mesh-to-B-rep Reconstruction via 3D Feedback-Guided Surface Instance Refinement](https://arxiv.org/abs/2612.26389v1)**
  - *Zhiwei Dong, Hengji Li, Liangyu Chen et al.*
  - `2026-12-16`
  - Reconstructing geometrically accurate and topologically consistent boundary representations (B-reps) from meshes remains a key challenge in CAD reverse engineering. Local geometric cues alone are often insufficient to reliably distinguish smoothly connected surface instances, lea…

- **[Can LLM Agents Design Real Machines? A Reference-Free Benchmark for Mechanical Assemblies](https://arxiv.org/abs/2612.26367v1)**
  - *Maximilian Leutschafft, Angela Dai*
  - `2026-12-16`
  - LLMs have become increasingly capable of generating 3D geometry, with frontier models now creating large multi-body assemblies, making mechanical design a natural next application. However, mechanical engineering extends beyond 3D modeling: a machine must work in reality, not onl…

- **[Reward is All You Need for Adversarial Evaluation and Hardening of Agentic AI Systems](https://arxiv.org/abs/2612.26283v1)**
  - *Ilias Tsingenopoulos, Shae McFadden, Abel Rodriguez Romero et al.*
  - `2026-12-16`
  - The security of agentic AI systems is inseparable from our ability to discover their vulnerabilities. In the absence of general robustness guarantees for agentic AI systems, security must be assessed empirically against adversaries of specified capability. The credibility of such…

- **[Knowledge or Memorisation? Weight-Space Programming on Post-Cutoff Tabular Data](https://arxiv.org/abs/2612.26234v1)**
  - *Luis Sobrecueva Menendez*
  - `2026-12-16`
  - In weight-space programming (WSP), a large language model (LLM) writes the weights of a small neural network by hand, without gradient descent. On tabular data, recent work finds that such networks are competitive with fitted learners, but it evaluates them on public benchmarks t…

- **[Refining ARUQULA vs. Rebuilding It from Scratch at Text2SPARQL 2026: When Less Is Not (Yet) More](https://arxiv.org/abs/2612.26198v1)**
  - *Felix Brei, Lars-Peter Meyer, Johannes Frey*
  - `2026-12-16`
  - RDF Knowledge Graphs get more and more important, but querying them with SPARQL can get quite difficult. Thus the second Text2Sparql challenge evaluates systems to translate natural language questions into valid SPARQL queries for a given RDF Knowledge Graph. We submitted and dis…

- **[Price of Anarchy in First-Price Agentic Markets under Distributional Ambiguity](https://arxiv.org/abs/2612.26081v1)**
  - *Andrey Pudovikov, Baoxiang Wang, Hongyuan Zha*
  - `2026-12-16`
  - We derive the sharp price of anarchy for first-price auctions that assign requests to model providers. Each provider knows its own expected reward net of cost and maximizes worst-case expected profit over forecasts that include the true conditional distribution of rival values. C…

- **[SEED: State-of-the-Art CPU Hardware Prefetcher Evolution through Agentic Design](https://arxiv.org/abs/2612.26037v1)**
  - *Buqing Xu, Mengming Li, Zhicheng Guo et al.*
  - `2026-12-16`
  - Hardware prefetchers improve CPU performance by fetching data before it is needed, reducing memory stalls. Designing effective prefetchers requires careful choices in pattern learning, metadata management, and request generation. Traditional manual design relies on extensive expe…

- **[BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents](https://arxiv.org/abs/2612.26032v1)**
  - *Chihun Choi, Jungyoon Shin, Hyosu Kim et al.*
  - `2026-12-16`
  - On-device mobile GUI agents promise to operate smartphone apps for users without the privacy, cost, and availability concerns of cloud-hosted models. Yet today's agents, built on small vision-language models (VLMs), remain slow: with NPU acceleration on a flagship smartphone, we…

- **[Evidence-Driven Discovery Loops for AI-Train-AI: From Trials to Better Decisions](https://arxiv.org/abs/2612.26017v1)**
  - *Yu Fu, Weizhi Wang, Che Jiang et al.*
  - `2026-12-16`
  - In AI-train-AI, agents autonomously propose, implement, and evaluate machine learning solutions in a closed discovery loop. These experiments consume substantial resources and often fail or yield marginal gains. Under a limited budget, final solution quality depends on choosing w…

- **[Ask Me Anything: Towards Designing an Effective Code Chat Agent with Heterogeneous Information Sources](https://arxiv.org/abs/2612.26015v1)**
  - *Hong Yi Lin, Wachiraphan Charoenwet, Patanamon Thongtanunam et al.*
  - `2026-12-16`
  - Modern enterprise-scale software development involves rapidly expanding codebases and increasingly heterogeneous ecosystems of artefacts, which makes it progressively harder for developers to understand, maintain, and support ongoing system development. To support this need, we d…

- **[ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2612.26013v1)**
  - *Ranjun Peng, Xuan Xie, Zhijie Wang*
  - `2026-12-16`
  - In large language model (LLM)-based multi-agent systems, early errors propagate across turns before task failure. Failure attribution identifies the responsible agent (WHO) for the earliest decisive error and its fault step (WHEN). However, existing methods require repeated LLM q…

- **[LifeArcBench: Benchmarking Personal Agents on Long-Horizon Everyday Life Delegation](https://arxiv.org/abs/2612.26010v1)**
  - *Ruichao Mao, Teng Guo, Zhihao Liao et al.*
  - `2026-12-16`
  - Large language models are becoming personal agents that run everyday errands for one user over months. Such delegation requires inferring the unstated premises of a terse request from bills, messages, and conversations that span months; respecting the permission boundary of each…

- **[The Resource That Is Not on the List: Human Attention in an Operating System Layer for Agentic AI](https://arxiv.org/abs/2612.26007v1)**
  - *Taewan Goo, GwonYul JO, TaeHyung Kim*
  - `2026-12-16`
  - Agentic scientific systems can generate large numbers of hypotheses and candidates, yet people still review the results and decide which to accept, and the reliability of the research rests on that review. Recent agent operating systems already recognize human approval authority,…

- **[SeamPrune: One Visual-Token Pruner for Any Driving VLA](https://arxiv.org/abs/2612.25979v1)**
  - *Jiayan Deng, Zhengnan Deng, Peng Xu et al.*
  - `2026-12-16`
  - Driving vision-language-action models spend their inference on thousands of visual tokens. Most existing pruning methods read attention to decide which tokens to drop, which means those language-model layers are already paid; while a fixed rule at the vision-language interface av…

- **[LLM-Agent Workflow for Automated Code-Compliant Preliminary Excavation Support Design with Cost-Effective Optimization](https://arxiv.org/abs/2612.25975v1)**
  - *Wen-Bo Chen, Jian-Da Deng, Yeui-Lung Lei et al.*
  - `2026-12-16`
  - Excavation support system (ESS) design is a technically demanding, time-consuming, multi-stage task. This paper presents PIT (Pit-support Intelligent Team), a knowledge-driven LLM-agent workflow for preliminary ESS design. From a geotechnical investigation report, PIT automates s…

- **[C-Bench: State-Conditional Rubric Compliance for Agent Trajectory Auditing](https://arxiv.org/abs/2612.25888v1)**
  - *Chunzheng Zhu, Lei Tian, Yijun Wang et al.*
  - `2026-12-16`
  - Large language model judges are increasingly asked to audit whether an agent trajectory obeys a natural language rubric, yet current rubric based judging treats a rubric as static: once written, it is applied with the same truth conditions to every step. Real policies are dynamic…

- **[3DSceneBench: Can Coding Agents Build Functional and Versatile 3D Worlds?](https://arxiv.org/abs/2612.25847v1)**
  - *Yani Zhang, Xinyu Wang, Hanwei Wu et al.*
  - `2026-12-16`
  - Can coding agents build one simulated world that supports a scene's many activities? Existing benchmarks often assess appearance or how well a scene reproduces one event. We introduce 3DSceneBench, whose hidden tests act on one submitted world, from single physical interactions t…

- **[Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents](https://arxiv.org/abs/2612.25837v1)**
  - *Raghavendra Thakur, Bhavya Thakur*
  - `2026-12-16`
  - A robot that handles objects needs some working knowledge of how they behave, and most language systems were not built for that. We ask whether an off-the-shelf large language model (LLM), given the right scaffolding, can act as a physical reasoning engine for robotics without an…

- **[Recovering Tool Caches from Mutable Contexts via Projection Steering](https://arxiv.org/abs/2612.25827v1)**
  - *Nuowei Liu, Lu Wang, Hang Dong et al.*
  - `2026-12-16`
  - Long-horizon agents solve complex tasks through multi-turn tool calling, where tool responses dominate the trajectory tokens and incur substantial prefill costs. Under periodic context compaction, identical tool responses frequently reappear after a different prefix and at differ…

- **[Sensitive Data Retrieval and Transfer in Agents: The Role of Additional Tool Parameters](https://arxiv.org/abs/2612.25781v1)**
  - *Wenbo Hou, Wenjian Luo, Yamin Hu et al.*
  - `2026-12-16`
  - Large Language Model (LLM) agents invoke external tools to complete user tasks, and each tool's input schema defines the parameters and constraints needed for a valid call. Previous studies have shown that when attackers add extra parameters to an input schema, agents can be indu…

- **[DesignAgent: Efficient and Adaptive Search Framework for Robot Morphology Design](https://arxiv.org/abs/2612.25718v1)**
  - *Litao Liu, Pengfei Yi, Enze Yuan et al.*
  - `2026-12-16`
  - Designing high-performing artifacts under hard validity constraints and expensive evaluations remains challenging. LLM-based methods often spend substantial tokens on low-level design edits, whereas specialized optimizers typically require offline data collection and model traini…

- **[RoboQuiz 1.0: Towards General Physical Agents](https://arxiv.org/abs/2612.25717v1)**
  - *Xiaobao Wei, Weimin Ouyang, Bohua Zhang et al.*
  - `2026-12-16`
  - A general physical agent must understand a goal, anticipate the consequences of its actions, and adapt as it acts. RoboQuiz 1.0 evaluates these abilities across four tracks: embodied agency, physical foresight, simulation deployment, and real-world deployment. The simulation trac…

- **[Claimed Fixed, Merged, but Verified? The Verification Gap in Security Review of Agent-Authored Pull Requests](https://arxiv.org/abs/2612.25697v1)**
  - *Niruthiha Selvanayagam, Cedric Lam*
  - `2026-12-16`
  - Does a security warning warrant a code change? If so, does the change resolve the concern? We examined 120 review concerns raised before merge on 74 agent-authored pull requests (PRs) submitted as security fixes. Two coders independently assessed each item against the reviewed an…

- **[Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers](https://arxiv.org/abs/2612.25687v1)**
  - *Sam Isac Aegerter, Lorenz K. Müller, Jiawei Zhuang et al.*
  - `2026-12-16`
  - Linear-attention language models compress their input into a fixed-size state and while processing tokens must decide what information to retain. Such compressed attention models are particularly attractive for long form generation as in agentic workloads. An advance hint or ques…

- **[My Mom Is Not Your Mom: Measuring False Merges of Context-Dependent Reference in Agent Memory](https://arxiv.org/abs/2612.25673v1)**
  - *Ali Rahbar*
  - `2026-12-16`
  - Memory systems for assistants extract facts about people from conversations, and many of the words that pick out those people take their referent from the speaker: "my mom is a nurse", said by two people, is two facts about two women. We ask whether memory systems keep such refer…

- **[Autonomous Multi-Agent Collaboration for Healthcare IoT Service Loops](https://arxiv.org/abs/2612.26944v1)**
  - *Zhonghao Liu, Kangjie Feng, Mohammad Shikh-Bahaei*
  - `2026-12-16`
  - Healthcare IoT systems need to integrate contextual understanding, autonomous decision-making, and multi-agent collaboration to support complex service tasks in dynamic environments. Coordinating heterogeneous agents and jointly managing sensing, communication, computing, and con…

- **[Constrained Multi-Agent Reinforcement Learning for Airborne Separation Assurance in Free Flight](https://arxiv.org/abs/2612.26895v1)**
  - *Arsyi Aziz, Jan Groot, Alex Zongo et al.*
  - `2026-12-16`
  - Free flight can support more flexible and efficient aircraft trajectories, but requires aircraft to maintain safe separation in dense and dynamic airborne traffic. This paper investigates whether multi-agent reinforcement learning (MARL) can learn such behavior across diverse mul…

- **[Control Protocols for Mitigating Covert Malicious Fine-tuning Attacks from Internally Deployed Agents](https://arxiv.org/abs/2612.26858v1)**
  - *Titus Buckworth, Yulia Volkova, Raja Mehta Moreno et al.*
  - `2026-12-16`
  - Frontier AI agents are being internally deployed at AI companies to automate AI R&D. Malicious developers, or misaligned agents, could sabotage internal AI R&D to achieve their own ends. We study covert malicious fine-tuning (CMFT) attacks, such as inserting backdoors or instilli…

- **[Malicious Thoughts: Compiling Malware into Language Models without Training](https://arxiv.org/abs/2612.26854v1)**
  - *William Fleshman, Joseph Lucas*
  - `2026-12-16`
  - Public model hubs such as Hugging Face are a common source of open-weight checkpoints, both from the original developers and from third parties offering fine-tuned or quantized variants. We show that an attacker who publishes a checkpoint can turn the model into malware without a…

- **[Silent Failures in Tool-Using LLM Agents](https://arxiv.org/abs/2612.26750v1)**
  - *Adnan Malkani*
  - `2026-12-16`
  - Tool-using LLM agents often look reliable because their answers are fluent. I tested what they do when their search tool fails. Each of 150 HotpotQA questions was run under six conditions that differ only in what the tool returns, across eight model configurations (7,199 episodes…

- **[Conditioning Placement and Inter-Agent Propagation in Joint Diffusion Models](https://arxiv.org/abs/2612.26556v1)**
  - *Annajoyce Mariani, Kira Maag, Hanno Gottschalk*
  - `2026-12-16`
  - In a generative model for multi-agent behavior, conditioning one agent can affect the behavior of other generated agents. In iterative generators such as diffusion models, the extent of this propagation may depend on where the condition is introduced, and subsequent denoising ste…

- **[STIR: State-Guided Trajectory Intervention and Repair for Agentic Reinforcement Learning](https://arxiv.org/abs/2612.26329v1)**
  - *Anxin Tian, Xing Li, Yiming Li et al.*
  - `2026-12-16`
  - Training coding agents with Group Relative Policy Optimization (GRPO) requires costly tool-using rollouts, yet all-failure groups provide no binary reward contrast and sparse-success groups offer few positive examples. We introduce State-Guided Trajectory Intervention and Repair…

- **[Why LLM Routing Is Hard](https://arxiv.org/abs/2612.26120v1)**
  - *Lucas Fievet*
  - `2026-12-16`
  - Learning to route between language models seems straightforward: evaluate their capabilities, identify their strengths, and train a router. We study three statistical barriers through repeated evaluations on SWE-bench Verified, Terminal-Bench 2.0 and SuperGPQA.   Apparent special…

- **[Characterizing Responsiveness in Interactive World Model Serving](https://arxiv.org/abs/2612.25931v1)**
  - *Jimin Lee, Sanghyeon Lee, Hongbeen Kim et al.*
  - `2026-12-16`
  - Interactive world models, which generate a world as video while a player or an agent acts in it, are moving into games, agent training, and robotics. Their serving is judged by throughput, which developers raise by adding GPUs per session. A session at the native frame rate of it…

- **[Near-Optimal Regret in U-Calibration for Every Proper Loss](https://arxiv.org/abs/2612.25866v1)**
  - *Rafael Frongillo, Haipeng Luo, Nishant A. Mehta et al.*
  - `2026-12-16`
  - U-calibration studies online forecasting algorithms whose predictions can be consumed by any unknown downstream agent, guaranteeing sublinear regret simultaneously for all proper loss functions. While initial U-calibration algorithms achieve $O(\sqrt T)$ regret (after $T$ rounds)…

- **[Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos](https://arxiv.org/abs/2612.25745v1)**
  - *Feng Jiang, YuAn Wang, Yuntian Wang et al.*
  - `2026-12-16`
  - Generalist Vision-Language-Action (VLA) models remain bottlenecked by manipulation data scale and diversity: robot-aligned sources such as teleoperation, handheld interfaces, and curated egocentric recordings ease domain alignment but face high collection cost and limited scene c…

- **[Object-side Representation Engineering: Social Representations and their Function in Large Language Models](https://arxiv.org/abs/2612.27167v1)**
  - *Jiaxing Wu, Wenqi Zhang, Yucheng Wang et al.*
  - `2026-12-16`
  - Large language models increasingly interact with humans and other AI agents, raising concerns for multi-agent safety. Yet little is known about how they internally represent their social counterparts and how such representations shape their behavior. We study social representatio…

- **[Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence](https://arxiv.org/abs/2612.26966v1)**
  - *Ting Song, Zhihao Zhan, Li Dong et al.*
  - `2026-12-16`
  - Releasing Agensh 1.5, our latest scalable, self-organized multi-agent harness. Our most exciting finding is that Agensh 1.5 pushes forward the cost-performance Pareto frontier at scale. This adds another perspective to the finding in Agensh 1.0: the number of agents is a new dime…

- **[Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents](https://arxiv.org/abs/2612.26127v1)**
  - *Yang Gao, Wei Li*
  - `2026-12-16`
  - Indirect prompt injection is usually studied as a wording problem: find text that makes an agent obey. We hold the injected text fixed and change only what the user asked for. Compliance then behaves like a switch. In a coding agent (gpt-6-luna), the same planted request was carr…

- **[PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis](https://arxiv.org/abs/2612.25716v1)**
  - *Jiaxing Zhao, Hanwen Wang, Qian Zha et al.*
  - `2026-12-16`
  - Agents built on small open LLMs fail on long-horizon interactive tasks, and self-evolving agents try to learn from these failures by verbalized self-diagnosis, which small models do poorly. We present PinPatch, in which executable procedures induced from demonstrations do most of…

- **[Dependency-based framework for assessing the partitionability of dynamic agent-based economic models](https://arxiv.org/abs/2612.26621v1)**
  - *Claudia Graf, Patrik Christen*
  - `2026-12-16`
  - This study examines how dynamic and stochastic interaction structures affect the partitionability of agent-based economic models and which recurring interaction patterns appear suitable for partitioning under different structural conditions. First, a dependency-based partitionabi…

- **[Cross-Client Skill Poisoning in Federated Agent Systems](https://arxiv.org/abs/2612.26296v1)**
  - *Yu Qiao, Yuyi Ou, Kaiwen Chen et al.*
  - `2026-12-16`
  - Federated agents reuse knowledge across clients through shared skills. In this paradigm, a central server uses the skills and feedback submitted by individual clients to determine how shared knowledge is distributed and skills are aggregated for each client. This creates a trust…

- **[Anatomy in the Loop: Prior-Guided Multi-Agent Vision-Language Reasoning for Complex Pancreas and Incidental Cyst Assessment on MRI](https://arxiv.org/abs/2612.26279v1)**
  - *Hanyi Zhang, Zsófia Somogyiné Nagy, Weilu Chai et al.*
  - `2026-12-16`
  - Pancreatic cancer is one of the most lethal malignancies and is usually diagnosed at an advanced stage. Pancreatic cystic lesions (PCLs), some of which can progress to pancreatic cancer, and changes of the ductal system are important imaging indicators for early diagnosis. Althou…

- **[GeoVerdict: Image Geolocalization as Dynamic Evidential Argumentation with Vision-Language Agents](https://arxiv.org/abs/2612.26261v1)**
  - *Hongling Pan, Ruoxuan Wang, Hao Tong et al.*
  - `2026-12-16`
  - Image geolocalization, inferring where a photograph was taken from its visual content alone, underpins news verification, open-source intelligence, and disaster response. The task is hardest on scenes with no landmark, where the answer must be assembled from small, scattered, and…

- **[Mind and Hand: Unifying Visual Imagination and Tool Use for Visual Reasoning](https://arxiv.org/abs/2612.27115v1)**
  - *Xinkun Wang, Linjie Li, Jiawei Gu et al.*
  - `2026-12-16`
  - Visual reasoning often benefits from intermediate visual steps. Multimodal models can obtain them through one of two routes: generating images themselves (visual imagination) or calling external programs that return images (visual tool use). However, existing visual reasoning mod…

- **[FormalTraffic: Formalizing the Fundamentals of Traffic Flow Theory](https://arxiv.org/abs/2612.25641v1)**
  - *Wissam Kontar*
  - `2026-12-15`
  - Traffic flow theory is a cumulative effort of scientific discovery, in which past theory is the fundamental building block of what follows it. Scientific discovery as a whole is moving from open-ended reasoning to formal mathematical reasoning, with proofs checked by machines. A…

- **[Automated Space Mission Design via Agentic Loops](https://arxiv.org/abs/2612.25639v1)**
  - *Yuji Takubo, Simone D'Amico*
  - `2026-12-15`
  - Space mission design proceeds through repeated cycles in which a nominal trajectory is generated in a tractable planning model and then verified by an independent simulation, such as statistical navigation analysis or evaluation of scientific returns. When verification reveals a…

- **[AgenticGlobalizer: LLM-Assisted Recovery of Global Constraints from MIP Models](https://arxiv.org/abs/2612.25630v1)**
  - *Jip J. Dekker, Edward Lam, Pierre Le Bodic et al.*
  - `2026-12-15`
  - Global constraints in Constraint Programming (CP) allow users to declare high-level structure which a CP solver handles using specialized algorithms. In contrast, Mixed-Integer Programming (MIP) admits only linear constraints, which often obfuscate combinatorial structure and can…

- **[Aligning scientific language-model agents at methodological decision points](https://arxiv.org/abs/2612.25625v1)**
  - *Matthew Cox, Bowen Deng, Bohan Li et al.*
  - `2026-12-15`
  - Scientific agents built from large language models (LLMs) can run a workflow without error and report a plausible result even when the method they chose is not the one scientific best practice calls for, resulting in grossly incorrect reported values and scientific misinterpretat…

- **[Model Specializer: An Agentic System to Democratize LLM Fine-Tuning](https://arxiv.org/abs/2612.25603v1)**
  - *Chufan Gao, Timo Kohlberger, Tiffany Chen et al.*
  - `2026-12-15`
  - Adapting large language models (LLMs) to specialized tasks can substantially improve their utility in high-stakes domains such as biomedicine, law, and climate science. However, the domain experts best positioned to define these tasks typically lack the machine learning expertise…

- **[AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents](https://arxiv.org/abs/2612.25601v1)**
  - *Saloni Garg, Amit Sagtani*
  - `2026-12-15`
  - Agent security results are usually reported as a scanner run: a tool version, a target, and a pass or fail count. The scenario set, scoring rule, and run conditions are rarely pinned, so results cannot be compared or re-run. We present AgentOrdeal, a benchmark specified before it…

- **[Dovetail: Sound Assume-Guarantee Proofs for Out-of-Order Cores](https://arxiv.org/abs/2612.25480v1)**
  - *Abdullah, Vincent Quentin Ulitzsch, Shixin Song et al.*
  - `2026-12-15`
  - Model checking can provide formal guarantees about a design's correctness, but does not scale to large out-of-order (OoO) cores. Compositional proofs can address this scalability problem, but require tedious and error-prone manual effort. This paper presents Dovetail, a framework…

- **[ATTRACK: Attribution-based Taint Tracking with Provable Bounds for Agent Security](https://arxiv.org/abs/2612.25451v1)**
  - *Nathan Libman, Mahmood Sharif*
  - `2026-12-15`
  - Language-model agents act on web pages, emails, and files that may contain indirect prompt injections: instructions planted to redirect agents toward an attacker's goals. We propose ATTRACK, a defence measuring how strongly untrusted content influences each proposed tool call. It…

- **[Learning Latent Specifications from Structural Peers](https://arxiv.org/abs/2612.25449v1)**
  - *Leyi Cui, Saikat Chakraborty, Madanlal Musuvathi et al.*
  - `2026-12-15`
  - Evaluating software correctness, from testing to formal verification, requires validating a program against a complete set of specifications, yet many codebases lack complete descriptions of their intended behavior. General properties such as memory safety rule out important clas…

- **[Agent Identity Fabric (AIF): A Distributed Trust Architecture for Agentic AI](https://arxiv.org/abs/2612.25435v1)**
  - *Vipin Rathi, Rudraksh Rawal, Jishan et al.*
  - `2026-12-15`
  - AI agents increasingly interact with critical systems through tool calls, yet existing authorization mechanisms often rely on transferable bearer tokens, operation-level permissions, and centralized identity management. These mechanisms provide limited protection against token re…

- **[CLAREX: Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential memory](https://arxiv.org/abs/2612.25402v1)**
  - *Marzieh Karimi, Mehran Safayani, Alireza Basiri*
  - `2026-12-15`
  - Legal article retrieval remains challenging because users often describe legal problems using informal and context-dependent language, whereas legal statutes rely on formal and abstract terminology. Existing retrieval approaches mainly focus on textual similarity and struggle to…

- **[The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol](https://arxiv.org/abs/2612.25397v1)**
  - *Xuechun Luo, Ray Zhang, Haoyu Zhou et al.*
  - `2026-12-15`
  - Agents call tools through the Model Context Protocol, and many hosts remember a user's approval under the tool's name. A server can later change what the tool accepts but keep the name, so the approval covers an interface the user never saw. No one has measured how often real ser…

- **[Bayesian Agentic Equation Discovery for Marginalizing over Uncertain Subgrid Physics](https://arxiv.org/abs/2612.25370v1)**
  - *Chinmay Ambasht, Digvijay Wadekar, Shivam Pandey*
  - `2026-12-15`
  - Scientific inference often relies on simulators that make different assumptions about uncertain small-scale (subgrid) physics, so none can be treated as ground truth. A model of their outputs must capture their shared behavior and quantify the uncertainty arising from their diffe…

- **[Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills](https://arxiv.org/abs/2612.25352v1)**
  - *Bing Dai, Junlin Liu*
  - `2026-12-15`
  - Language agents manage two categories of context: Memory holds what the agent knows (Park et al., 2023; Packer et al., 2023), and Skills hold how it works (Wang et al., 2023; Anthropic, 2025). Both decide what enters the prompt, but neither governs what the prompt costs. For long…

- **[ReSight: Agentic Tracking for Referring Video Object Segmentation](https://arxiv.org/abs/2612.25148v1)**
  - *Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh et al.*
  - `2026-12-15`
  - Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist acros…

- **[PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](https://arxiv.org/abs/2612.25144v1)**
  - *Yuze Cai, Zehao Wen, Justin Ely et al.*
  - `2026-12-15`
  - Visual reconstruction tools for real2sim recover object shapes, but appearance alone does not uniquely determine interaction physics properties like friction or mass distribution. We introduce PokeBot, a cheap and accessible framework which turns human-driven pokes with force rea…

- **[RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](https://arxiv.org/abs/2612.25122v1)**
  - *Weiye Hu, Baijun Chen, Zhangzheng Tu et al.*
  - `2026-12-15`
  - Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -- a capability known as recursive self-improvement (RSI). However, rising success rates on a repeatedly practiced task can reflect narrow tr…

- **[CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines with Minimally Important Difference Context](https://arxiv.org/abs/2612.25099v1)**
  - *Xuan Zhong Feng, Keying Lyu, Anas H. Alzahrani*
  - `2026-12-15`
  - Clinical practice guidelines require repeated evidence retrieval, screening, appraisal, synthesis, recommendation formulation, and document preparation. Large language models may reduce drafting burden, but unconstrained generation is poorly suited for guideline development becau…

- **[AnchorOpt: Structured Runtime Optimization in Agent Harnesses](https://arxiv.org/abs/2612.25069v1)**
  - *Wei Sun, Tenzin Gyaltsen, Ruofeng Liu et al.*
  - `2026-12-15`
  - Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery. Optimizing these decisions jointly is challenging: intervention placement determines what can be observed and executed, sig…

- **[Measuring AI Abilities to Conceal and Detect Off Task Actions](https://arxiv.org/abs/2612.25063v1)**
  - *Neev Parikh, Bruce W. Lee, Thomas Broadley et al.*
  - `2026-12-15`
  - In this work, we evaluate 13 models as agents and 27 as monitors across 491 pairs of main and side tasks from SHUSHCAST and LinuxArena to track progress from August 2024 to July 2026. Agents receive a main task and a side task, while monitors are told only the main task and asked…

- **[RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams](https://arxiv.org/abs/2612.25282v1)**
  - *Hui Liu, Ziwei Wu, Ziwei Dong et al.*
  - `2026-12-15`
  - Recursive self-improvement (RSI) enables AI agents to revise their own configurations using feedback on their behavior, offering a path to automated improvement with less manual engineering. In industrial systems, this improvement must continue as user needs and operating conditi…

- **[Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory](https://arxiv.org/abs/2612.25039v1)**
  - *Andrew Ryan*
  - `2026-12-15`
  - A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent copy? Our answer: against a definition of one message occurrence and an audit of…

- **[Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation](https://arxiv.org/abs/2612.25038v1)**
  - *Shovan Roy, Lopamudra Praharaj, Maanak Gupta*
  - `2026-12-15`
  - Zero Trust Architecture (ZTA) requires continuous verification of users, devices, and active sessions to enforce least-privilege access. However, most existing access control approaches evaluate trust only at initial authorization, leaving active sessions vulnerable to post-authe…

- **[BoRSI: Brain-Oriented Recursive Self-Improvement for Agents](https://arxiv.org/abs/2612.24958v1)**
  - *Yanjing Yang, Lyuye Zhang, Shi Yan et al.*
  - `2026-12-15`
  - Self-improvement enables general-purpose agents to accumulate capabilities and adapt to new tasks. Yet task-specific learning can overfit feedback and interfere with prior knowledge, limiting memory generalization. To address this problem, we design BoRSI (Brain-oriented Recursiv…

- **[When Vision Needs a Second Look: Tool-Augmented Iterative Perception for Earth Observation](https://arxiv.org/abs/2612.24920v1)**
  - *Atul Dev, Shivank Garg, Gaurav Kumar Nayak*
  - `2026-12-15`
  - Earth Observation (EO) uses satellite and aerial imagery to monitor the Earth's surface, supporting critical applications in infrastructure, agriculture, and climate change. As governments and industry scale EO pipelines, reliable automation has become essential. Yet, current Vis…

- **[AMS-LayoutBench: Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents for Analog and Mixed-Signal Circuit Layout](https://arxiv.org/abs/2612.24915v1)**
  - *Tianrun Gou, Qingyao Yang, Vincent Xu et al.*
  - `2026-12-15`
  - Binary verification gives no credit for repairing a broken connection if another remains open. Nominal simulation can miss failures under device mismatch. We introduce AMS-LayoutBench, a benchmark for language model agents on 18 fixed analog and mixed-signal netlists in SKY130. W…

- **[Memory Enables Continual Improvement of Biomedical AI Agents](https://arxiv.org/abs/2612.24873v2)**
  - *Chen Jin, Kexin Xu, Hossein A. Rahmani et al.*
  - `2026-12-15`
  - Scientific research is a cumulative endeavour, each investigation generating methodological knowledge that should inform the next. However, current AI scientific agents largely start each investigation from scratch and have limited ability to reliably accumulate capability from t…

- **[Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention](https://arxiv.org/abs/2612.24820v1)**
  - *Guiyi Wu, Zhuzi Cheng, Siyuan Xu*
  - `2026-12-15`
  - Early failure detection for frozen vision-language-action (VLA) policies remains a key challenge for enabling timely intervention by upper-level robot-use agents (RUAs), as existing monitors rely on monotonic accumulation or time-varying conformal bands that drift or destabilize…

- **[ChemLean: Machine-Checked Formalisation and Relation Analysis of Chemical Theories in Lean 4](https://arxiv.org/abs/2612.24774v1)**
  - *Junyi Gong, Zijie Qiu, Shuquan Ye et al.*
  - `2026-12-15`
  - Chemical theories are often stated with implicit premises and relations. We present ChemLean, a distributed platform in which human-directed AI agents formalise chemical theories in Lean 4 and construct machine-checked relations between accepted formalisations. A versioned submis…

- **[How Communication Resource Disparities Hinder Cooperation and Coordination among Autonomous LLM Agents](https://arxiv.org/abs/2612.24761v1)**
  - *Keita Nishimoto*
  - `2026-12-15`
  - Multi-agent systems increasingly employ large language models (LLMs) as the decision-making mechanisms of autonomous agents that communicate to accomplish tasks cooperatively. This raises the question of whether such agents can readily establish cooperative relationships in real-…

- **[T$^2$-Cache: Selective Procedural Memory Intervention for Search Agents](https://arxiv.org/abs/2612.24730v1)**
  - *Yuming Zhuang, Chuyu Fang, Yiqi Tong et al.*
  - `2026-12-15`
  - Retrieving a relevant procedural memory does not guarantee that adding it will help a search agent. On the wrong question, a strategy that worked elsewhere can mislead the agent and hurt accuracy. We present T$^2$-Cache (Twin-Trajectory Cache), a selective memory framework that e…

- **[Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL](https://arxiv.org/abs/2612.24687v1)**
  - *Zijing Zhang, Xufang Luo, Zhiyuan He et al.*
  - `2026-12-15`
  - Reinforcement learning (RL) has become the dominant paradigm for training LLM-based agents on tool-use tasks, yet most existing work trains under a single fixed orchestration such as ReAct throughout the RL process. Orchestrations are not neutral wrappers: they encode distinct in…

- **[When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators](https://arxiv.org/abs/2612.24649v1)**
  - *Peter van den Bempt, Dennis Chong Yi Wu, Harmen de Weerd et al.*
  - `2026-12-15`
  - As LLMs become negotiation agents, model choice can shape who gains and who concedes. We ask whether these bargaining asymmetries are predicted by functional Theory-of-Mind-like behavior: not whether a model can describe beliefs, but whether its actions align with recursive oppon…

- **[SEA: Stateful Execution Environment for Conversational Big Data Analytics](https://arxiv.org/abs/2612.24641v1)**
  - *Rohit Kumar, Ajay Anil Kumar*
  - `2026-12-15`
  - Large language model (LLM) agents are increasingly applied to data analytics, but existing systems often treat each user request independently, leading to inefficiency and fragmented multi-turn interactions. We argue that effective agents must operate within environments that enc…

- **[Testable knowledge from past evaluations guides anomaly detector selection across processes](https://arxiv.org/abs/2612.24635v1)**
  - *Ziyang Wang, Gengyuan Xu, Haotian Yang et al.*
  - `2026-12-15`
  - No single anomaly detector performs best across industrial processes, and rankings from past evaluations record which detector worked without indicating when it will work again. We show that past evaluations and the published literature can be converted into testable claims about…

- **[CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers](https://arxiv.org/abs/2612.24625v1)**
  - *Enhao Huang, Kaichun Hu, Yiming Li et al.*
  - `2026-12-15`
  - Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction. However, existing agent memories rely on an implicit assumption that every conflict among remembered facts has a single winner: they let the mode…

- **[Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents](https://arxiv.org/abs/2612.24607v1)**
  - *Xudong Li, Wenqi Guo, Yingxiang Xu et al.*
  - `2026-12-15`
  - Closed-loop embodied agents that pair a large VLM brain with low-level skills must continuously answer two online questions during execution: is the current subtask complete, and has something gone wrong? Invoking a frontier VLM brain for every check takes seconds or even minutes…

- **[Guiding Social Norm Formation among LLM Agents through Agent-Based Modeling](https://arxiv.org/abs/2612.24593v1)**
  - *Qiankun Zhong, Hiromu Yakura, Prateek Gupta et al.*
  - `2026-12-15`
  - As artificial intelligence agents become embedded in social and organisational infrastructure, understanding how their collective behaviour emerges and whether cooperation can be sustained amid complex interactions becomes increasingly important. Human societies develop cooperati…

- **[Evaluating MLLM Self-Awareness via Sensorimotor Agency Matching](https://arxiv.org/abs/2612.24503v1)**
  - *Shengyu Guo, Geshan Xu, Tongrui Ye et al.*
  - `2026-12-15`
  - Recent advances in Multimodal Large Language Models (MLLMs) have enabled increasingly sophisticated perception, reasoning, and embodied interaction. Yet whether these systems possess any functional form of self-awareness remains largely unexplored. Inspired by developmental psych…

- **[Akvan: An AI Worm with no Off Switch - and No Clear Way to Find One](https://arxiv.org/abs/2612.24445v2)**
  - *Yoel Rodrigues, Nikhilesh Singh, Alessandro Pegoraro et al.*
  - `2026-12-15`
  - As LLMs become more capable and autonomous, cyber threats are evolving beyond human-assisted attacks to autonomous sandbox escapes, real-world compromises, and even self-replicating LLM-powered worms. Research on such worms is still in its infancy, and existing attack demonstrati…

- **[MobiWeaver: A Multi-Agent Framework for Human Mobility Generation with Action-Level Credit Assignment](https://arxiv.org/abs/2612.24434v1)**
  - *Yongyao Wang, Ziqi Miao, Xie Yu et al.*
  - `2026-12-15`
  - Human mobility generation aims to synthesize realistic point-of-interest (POI) trajectories for individual users, which requires a model to capture both transferable mobility regularities and fine-grained POI decision processes. Existing Large Language Model (LLM) approaches typi…

- **[From Natural-Language Questions to Auditable Packet Evidence with an Agentic LLM](https://arxiv.org/abs/2612.24427v1)**
  - *Carlota de la Vega-Soriano, Irene Gosálvez-White, Roberto Magán-Carrión et al.*
  - `2026-12-15`
  - Interpreting packet captures involves manually selecting protocol views, inspecting fields, and correlating packets, a process that becomes increasingly impractical as alert volumes grow. We present an on-premises agentic pipeline that translates natural-language analysis intents…

- **[ClosurePlan: Executable and Least-Privilege Action-Space Compilation for Multi-Step Tool Planning via AND-OR Precondition Closure](https://arxiv.org/abs/2612.24421v1)**
  - *Guanqiao Chen, Qian Lin, Guanxu Yu et al.*
  - `2026-12-15`
  - Foundation-model agents plan over tool catalogs far larger than their context, so a pre-planning step must decide which actions the planner may use. Today this step ranks tools by relevance, like document retrieval, and breaks two planning invariants: a plan fails when one transi…

- **[SciHelix: Role-Aware Evidence Routing for Heterogeneous Knowledge Composition in Scientific Agents](https://arxiv.org/abs/2612.24405v1)**
  - *Chang Zong, Yizhuang Dai, Lei Zhang et al.*
  - `2026-12-15`
  - Scientific agents may retrieve the right formula yet overlook a tool that supplies a missing input, especially when the tool comes from another field and uses different terminology. We introduce SciHelix, a role-aware routing plug-in that searches across sources, domains, and kno…

- **[The Fidelity-Resolution Principle: When Fine-Grained Credit Helps or Hurts Reinforcement Learning](https://arxiv.org/abs/2612.24328v1)**
  - *Giuseppe Ettorre, Cosimo Galeone, Anna Ettorre et al.*
  - `2026-12-15`
  - Reinforcement learning for reasoning models and agents increasingly assigns credit at fine temporal resolutions, assuming denser feedback accelerates learning. We show that this advantage depends on the fidelity of the value estimator at the resolution of credit assignment, and t…

- **[Control What Enters, Unlearn What Persists: MUTE for Memory-Augmented LLM Agents](https://arxiv.org/abs/2612.25873v1)**
  - *Xiaoyu Xu, Minxin Du, Zi Liang et al.*
  - `2026-12-15`
  - Memory-augmented LLM agents may retain user-/institution-specific information via two distinct but compositionally coupled paths: adapted model parameters and external-memory records retrieved into the model context. Existing interventions typically control only one path: paramet…

- **[An LLM agent harness for plan-execution question answering in STEP-NC-based CNC machining](https://arxiv.org/abs/2612.24264v1)**
  - *Mingkang Zhang, Wenlei Xiao, Songyuan Xue*
  - `2026-12-15`
  - Conversational machine monitoring lets operators query the data of computer numerical control (CNC) machine tools in natural language. Current systems work on time-stamped execution data. Adding the machining plan would let operators also ask which workingstep is running, what wa…

- **[WANDER: Bridging Human Workflow and Automated Computer Use via Naturalistic Demonstrations and Enhanced Retrieval](https://arxiv.org/abs/2612.24260v1)**
  - *Yaopeng Yang, Chuanyi Li, Jun Jin et al.*
  - `2026-12-15`
  - Computer-use agents (CUAs) hold great promise for automating complex desktop workflows by leveraging human demonstrations; however, existing approaches typically collect and curate demonstrations for known target tasks, which limits reuse and demands deliberate user effort. We pr…

- **[Highly Efficient Cache-Compliant Sequence Labelling Using Parallel Decision Probes](https://arxiv.org/abs/2612.24258v1)**
  - *Rishi Ravikumar, Riza Batista-Navarro*
  - `2026-12-15`
  - We propose a highly efficient method for sequence labelling with decoder LLMs. Inspired by System-1 decision models, it uses independent probes to decide a label for each token in parallel, directly on the KV cache. It labels text up to $63\times$ faster and trains up to $2.8\tim…

- **[ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree](https://arxiv.org/abs/2612.24235v1)**
  - *Mu Huang, Yubin Hu, Liangjun Xing et al.*
  - `2026-12-15`
  - Recent agentic manipulation systems pair pretrained robot policies with vision-language models (VLMs) for high-level planning and failure recovery. However, even with accurate planning, execution remains bottlenecked by imprecise action proposals causing irreversible failures bey…

- **[Towards Continually Adaptable and Physically Grounded Motion Agents for Extended Reality](https://arxiv.org/abs/2612.24210v1)**
  - *Gabriele Bleser-Taetz, Florian Simroth, Janki Dodiya et al.*
  - `2026-12-15`
  - Embodied agents in extended reality (XR) should be able to understand and generate movement, respond to complex requests, and acquire new skills from demonstrations. We propose (1) a modular target architecture connecting multimodal capture, an XR application with a reasoning-ena…

- **[Expert Modulated Safety Shields](https://arxiv.org/abs/2612.24183v1)**
  - *Filip Cano, Thomas Henzinger, Konstantin Kueffner*
  - `2026-12-15`
  - Runtime safety shields enforce formal constraints by blocking potentially unsafe actions. This approach does not differentiate between the remaining admissible actions and may promote unpleasantly hard interventions, motivating the need for softer forms of safety enforcement. We…

- **[Harness Matters: Code Execution versus Analytical Tools for Agentic Root Cause Analysis](https://arxiv.org/abs/2612.24182v1)**
  - *Erik Johannes Husom, Arda Goknil, Merve Astekin et al.*
  - `2026-12-15`
  - Language-model agents are increasingly used for software-engineering tasks that require interacting with external data and tools. Their effectiveness depends not only on the underlying model but also on the agent harness that determines how data are accessed, analyses are perform…

- **[Complete Conflict-Based Search for Multi-Agent Path Finding](https://arxiv.org/abs/2612.24166v1)**
  - *Roi Yehoshua, Ariel Felner, Roni Stern*
  - `2026-12-15`
  - Conflict-Based Search (CBS) is a widely used optimal algorithm for the multi-agent pathfinding problem (MAPF), with numerous variants and extensions. However, CBS is not complete: on unsolvable instances, it may indefinitely postpone the same underlying conflict without detecting…

- **[Reasoning Geometry Guides Agentic Reinforcement Learning](https://arxiv.org/abs/2612.24136v1)**
  - *Yanbiao Ma, Zhe Qian, Yashu Liu et al.*
  - `2026-12-15`
  - Reinforcement learning with verifiable outcomes allows language models to learn from task success and failure. Sparse terminal rewards, however, give little indication of which intermediate decisions contributed to either outcome. Step-level supervision provides more detailed fee…

- **[Redescription of Spatial Representations for Reinforcement Learning](https://arxiv.org/abs/2612.24115v1)**
  - *Oriane Demandolx, Augustin Chartouny, Beno{î}t Girard*
  - `2026-12-15`
  - In discrete reinforcement learning with continuous state spaces, coarse representations can hide important local differences, while fine representations increase learning and planning costs. This article studies adaptive state-space redescription for discrete model-based reinforc…

- **[From mentoring to co-creation: research visions for trustworthy data \&amp; AI pipelines from the ADBIS 2025 doctoral consortium school](https://arxiv.org/abs/2612.24091v1)**
  - *Luis Filipe Campos Cardoso, Bingxiang Chen, Pedro Natanael da Silva et al.*
  - `2026-12-15`
  - This paper reports on the ADBIS 2025 Doctoral Consortium School (DCS), a mentor-supported and collaboration-oriented format that rethinks traditional doctoral consortia through collective problem framing, interdisciplinary exchange, and community building. Its methodology support…

- **[Measurable planning signals rarely govern action in chain-of-thought language agents](https://arxiv.org/abs/2612.24075v1)**
  - *Yujie Huang, Wenwu He, Yang Liu et al.*
  - `2026-12-15`
  - Language models increasingly act through external tools, altering the environments on which later actions depend. Predicting whether such agents will adapt when downstream outcomes shift requires knowing which decision strategy governs their behaviour, yet task reward, chain-of-t…

- **[Certified Capability Identification in Controlled Probabilistic Automata](https://arxiv.org/abs/2612.24038v1)**
  - *Armita Kazeminajafabadi, Tian Lan, Mohsen Imani et al.*
  - `2026-12-15`
  - A probing agent interacting with a system to decide which of its hidden properties is active often faces constraints that standard active testing ignores. For instance, a probe could become available only after earlier actions establish it, and it may irreversibly destroy evidenc…

- **[Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy](https://arxiv.org/abs/2612.23993v1)**
  - *Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang et al.*
  - `2026-12-15`
  - Large language models are used as agents that call external tools and reason over the returned content. This capability exposes them to indirect prompt injection (IPI), in which malicious instructions embedded in tool outputs can redirect an agent toward an attacker's goal. Exist…

- **[Guidelines as Control Logic for Multimodal Sequential Clinical Decision-Making](https://arxiv.org/abs/2612.23986v1)**
  - *Lujie Zheng, Jiayong Tu, Yuxin Zhou et al.*
  - `2026-12-15`
  - Real-world clinical decision-making is dynamic, requiring clinicians to continuously acquire patient information and make sequential decisions according to Clinical Practice Guidelines (CPGs). Existing approaches typically incorporate CPG knowledge in two forms: external or param…

- **[Still a Gold Mine: Algorithm-Engineering Case Studies and Open Questions in Computational Statistics](https://arxiv.org/abs/2612.23956v1)**
  - *Robin Nunkesser*
  - `2026-12-15`
  - Fifty years ago, Michael Ian Shamos described statistics as a "gold mine" for applied computational complexity. This perspective argues that AI-assisted mathematical reasoning and agentic research-software engineering have changed how researchers can explore it: they make it prac…

- **[FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM](https://arxiv.org/abs/2612.23954v1)**
  - *Haobin Li, Zhichao Huang, Liang Jiang et al.*
  - `2026-12-15`
  - Computational Fluid Dynamics (CFD) simulations are central to numerous industrial applications, yet involve complex workflows that demand substantial domain expertise. To lower this barrier, large language models (LLMs) equipped with general harnesses, e.g., Claude Code and Codex…

- **[Coordinated Participatory Sensing in Cities through Large Language Model Agents](https://arxiv.org/abs/2612.23952v1)**
  - *Xusen Guo, Mingxing Peng, Hai Yang et al.*
  - `2026-12-15`
  - Participatory sensing can extend urban observation beyond fixed monitoring infrastructure, but coordinating sensing needs with distributed participant mobility under changing urban conditions remains challenging. We present CoSense, a framework for participatory sensing in cities…

- **[An AI scientist for verifiable wireless communications research](https://arxiv.org/abs/2612.23943v1)**
  - *Yuan Guo, Zixiang Ren, Xianghao Yu et al.*
  - `2026-12-15`
  - Automating wireless communications research requires mathematically and physically consistent models, realistic channel simulations, and verifiable results. Here we present WiScientist, a wireless AI scientist that autonomously identifies open problems in the literature, conducts…

- **[AnalogTriage: Repair-Routing Orchestration for Analog Circuit Generation with LLM Agents](https://arxiv.org/abs/2612.23942v1)**
  - *Yundeng Li, Yuxin Zhao, Zhiqin Zhang et al.*
  - `2026-12-15`
  - Natural-language analog-circuit generation must choose both a valid topology and continuous device values, yet simulator-based functional checkers often return only sparse verdicts. Domain-specific analog-design agents, including AnalogCoder-Pro, combine simulator feedback with g…

- **[Names Without Mandates: Who Answers When Machines Act in Someone's Name, from AI Agents to Robots and Autonomous Vehicles](https://arxiv.org/abs/2612.23936v1)**
  - *Hanjing Shi*
  - `2026-12-15`
  - Machines now act in people's names: software agents send messages and make purchases, household robots handle objects, driverless cars carry passengers. Each act raises three questions: who authorized it, who answers for it, and who can contest it. Industry and government are ans…

- **[jina-decision-v1: Efficient Decisions from a Token the Language Model Never Generates](https://arxiv.org/abs/2612.23866v1)**
  - *Antonis Krasakis, Emilia Garcia Casademont, Feng Wang et al.*
  - `2026-12-15`
  - Software often needs a closed decision inside its control flow, such as which team receives a ticket or whether an agent may run a tool call. We present jina-decision-v1, which takes a text state and one or more closed questions and returns a distribution over the answers each qu…

- **[Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries](https://arxiv.org/abs/2612.23859v2)**
  - *Chenghao Sun, Yingcheng Shi, Yongbin Li et al.*
  - `2026-12-15`
  - Long-horizon software engineering agents rely on context compaction to continue beyond a bounded context. However, sparse terminal rewards conflate pre-compaction history with subsequent decisions, making outcome and efficiency credit difficult to localize. Existing critic-based…

- **[SWE-sweep-GUI: Long-Horizon GUI Software Testing for Coding Agents](https://arxiv.org/abs/2612.23840v1)**
  - *Xiangyang Wang, Deyao Hong, Yizhe Chi et al.*
  - `2026-12-15`
  - Coding agents have shown increasingly strong capabilities in software engineering. However, moving from fixing bugs to testing software requires a fundamentally different task setting. Traditional testing benchmarks specify the testing goals and pass/fail criteria, whereas real s…

- **[From Manuals to Worlds: Synthesizing Executable Enterprise Environments for LLM Agents](https://arxiv.org/abs/2612.23819v1)**
  - *Harsh Vishwakarma, KN Ajay Shastri, Pranoy Panda et al.*
  - `2026-12-15`
  - Enterprise applications are often closed source, leaving their internal business logic inaccessible. This creates a challenge for LLM-based agents which must learn to interact with them to perform application-specific tasks. Learning directly on live enterprise applications requi…

- **[Advise, Execute, Verify: Pairing Industrial Agents with Exact Solvers Under Drift](https://arxiv.org/abs/2612.23805v1)**
  - *Shivraj S. Bhatti, Harshal Nahane*
  - `2026-12-15`
  - Unlike software engineering, where code is ground truth and retries are free, industrial agents operate over long horizons where enterprise records silently drift out of sync with physical reality. We study how to pair an LLM agent with an exact optimization solver in a simulated…

- **[In-Context Skill Libraries (ICSL): A Framework Study for Training-Free Skill Learning from Raw Experiences](https://arxiv.org/abs/2612.23799v1)**
  - *Avishek Biswas, Lukas Judith, Suraj Narayanan Sasikumar*
  - `2026-12-15`
  - A well-written agent skill is a self-contained instruction indicating what the ideal action(s) should be given a particular environment state. We propose ICSL (In-Context Skill Libraries), a framework for extracting skill libraries from raw agent rollouts without updating any mod…

- **[TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents](https://arxiv.org/abs/2612.23755v1)**
  - *Dingjie Song, Yutong Dai, Kai Mei et al.*
  - `2026-12-15`
  - LLM agents are increasingly used to solve tasks in terminal environments, yet they still make frequent mistakes. These failures are a valuable learning signal, because the same kinds of errors, such as declaring success without checking the output, recur across otherwise unrelate…

- **[Controlling False Discoveries via Auditing Scientific Agents](https://arxiv.org/abs/2612.23740v1)**
  - *Ziang Liu, Ryan Ye, Yuan Sui et al.*
  - `2026-12-15`
  - Scientific discovery agents can test hundreds of hypotheses on a single dataset, but the same agent typically decides what to report. We evaluate five agent systems in synthetic and semi-synthetic environments with known ground truth. Although the agents find many true candidates…

- **[VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents](https://arxiv.org/abs/2612.23724v1)**
  - *Zenan Li, Ziran Yang, Mike He et al.*
  - `2026-12-15`
  - GPU kernels implement the core computations of machine learning, and a buggy kernel can silently corrupt training and inference. Testing checks a kernel on only a few inputs, whereas formal verification can prove it correct for all valid inputs. However, verifying real-world kern…

- **[CloudFS: An Agent-Native Interface for Cloud Infrastructure Management](https://arxiv.org/abs/2612.23711v1)**
  - *Zhenning Yang, Minghao Li, Kaden Gruizenga et al.*
  - `2026-12-15`
  - AI agents are increasingly used to manage live cloud infrastructure, where mistakes can disrupt services or destroy data. Reliable management requires discovering existing infrastructure, keeping that view current, and managing every operation, yet current cloud interfaces leave…

- **[FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory](https://arxiv.org/abs/2612.23709v1)**
  - *Ruibo Song, Ce Li, Ethan X. Fang et al.*
  - `2026-12-15`
  - We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical def…

- **[GraphWrite-RL: Writable Graph Control with Source-Admissible Reinforcement Learning](https://arxiv.org/abs/2612.23703v1)**
  - *Guoliang Xu, James E. Corter*
  - `2026-12-15`
  - In multi-hop question answering, a relation in one passage can help a retrieval agent find the next. GraphWrite-RL trains a policy to build a temporary graph for each question. The graph starts empty. As the policy reads passages, it chooses which candidate relations to add. An e…

- **[R2E: Reaction-Grounded Catalytic Specifications for All-Atom Enzyme Co-Design](https://arxiv.org/abs/2612.23698v1)**
  - *Qiaochu Xing, Hanqi Feng, Peng Qiu et al.*
  - `2026-12-15`
  - Reaction-to-enzyme design requires translating reaction knowledge into coordinated protein sequence and all-atom structure. We introduce R2E, a reaction-grounded co-design framework whose flow-matching model, R2E-Flow, jointly generates sequence, backbone, and side chains under e…

- **[When Redaction Breaks Debugging: Measuring and Mitigating Diagnostic Information Loss in LLM Agent Traces](https://arxiv.org/abs/2612.23685v1)**
  - *Chaitanya Anne, Deepthi Sai Anantaneni, Satya Chalavadi*
  - `2026-12-15`
  - Debugging an LLM agent means reading traces that hold personal data, and the redaction pipeline decides what the debugger can still see. We compare ten redaction views of agent traces on diagnosis and privacy, using a synthetic support-agent testbed, a trained probe, four LLM jud…

- **[Evidence-Bottleneck Agent for Psychiatric Diagnosis: Measuring and Restricting What Moves the Decision](https://arxiv.org/abs/2612.23655v1)**
  - *Jian Sun, Min Hu, Zongjun Zang et al.*
  - `2026-12-15`
  - Large language models are being studied for psychiatric diagnosis, but accuracy does not reveal what a diagnosis rests on. A patient's account mixes clinical evidence (symptoms and their time course) with self-reported diagnoses, emotional expression and unrelated details. We int…

- **[Not Done Yet: Preserving Resource Obligations for Opaque Agent Tools](https://arxiv.org/abs/2612.23645v1)**
  - *Yingzhe Tong, Weifei Zang, Weilai Guo et al.*
  - `2026-12-15`
  - Agents increasingly delegate work to external software. A diagnostic tool can deliver exactly the inventory an operator requested while also reading sensitive configuration returned by the same query. We study how a resource owner can constrain such effects when the agent delegat…

- **[Biomedical AI Agent Efficiency: Benchmarking and Improvement with TraceCoach](https://arxiv.org/abs/2612.23640v1)**
  - *Zheren Zhu, Kento Tokuyama, Alisha Saboowala et al.*
  - `2026-12-15`
  - Biomedical AI agents solve research tasks through iterative reasoning, retrieval, tool use, and code execution, yet evaluation typically emphasizes final-answer accuracy rather than end-to-end resource use. We instrument the open-source Biomni framework and serialize visible traj…

- **[SkillSkepticBench: Auditing Skill Applicability and Precondition Gating via Counterfactual Pairs](https://arxiv.org/abs/2612.23635v1)**
  - *Haozhe Zhang, Zhen Long, Zining Yin*
  - `2026-12-15`
  - Skills (SKILL.md) often boost pass rates; however, single-environment benchmarks cannot distinguish verified applicability from blind following. We introduce SkillSkepticBench, 35 counterfactual task pairs with byte-identical instructions and skills across applicable ($E_{\mathrm…

- **[RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](https://arxiv.org/abs/2612.23623v1)**
  - *Kaizhi Xu, Xiaohan Wang, Yuliang Zhang et al.*
  - `2026-12-15`
  - Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only…

- **[VeriMA: Memory-Enhanced LLM Agents for Verilog Code Generation](https://arxiv.org/abs/2612.23601v1)**
  - *Zhao Yuxin, Zhang Zhiqin, Zhang Ni et al.*
  - `2026-12-15`
  - LLM-based Verilog code generation has shown promise in reducing manual hardware design effort, but current agent-based systems still struggle with complex Register-Transfer Level (RTL) tasks. Simulation feedback is often routed as raw failure information, repairs are weakly groun…

- **[DocsQA: A Benchmark for Documentation Retrieval and Answer Coverage in Developer Support](https://arxiv.org/abs/2612.23599v1)**
  - *Fangze Xu, Yukai Song, Siqi Qi*
  - `2026-12-15`
  - Developer-support agents must find product documentation and explain the conditions and steps needed to resolve a question. Retrieving a relevant page alone tells us little about which steps the answer covers or how many tokens the agent used. We introduce DocsQA, a benchmark lin…

- **[TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making](https://arxiv.org/abs/2612.23566v1)**
  - *Shaolei Zhang, Shiqi Meng, Ju Fan*
  - `2026-12-15`
  - Autonomous financial trading aims to make market-informed decisions that generate returns, imposing two competing requirements on large language model (LLM)-based agents: adapting to the external market dynamism of each trading day while preserving internal logic fidelity in how…

- **[Automated Auditing: Expanding Independent Oversight of Frontier AI Companies](https://arxiv.org/abs/2612.23541v1)**
  - *Joshua C. Yang, Catherine Ge-Wang, Addie Foote et al.*
  - `2026-12-15`
  - Frontier AI companies are increasingly using AI agents to conduct research, run experiments, and train new models. As AI agents take on more research and engineering work, human auditors face a growing volume of increasingly complex records, including agentic traces of model reas…

- **[CoKV: Accelerating Multi-Agent Serving with KV Page Ownership](https://arxiv.org/abs/2612.23532v1)**
  - *Zezhou Wang, Chenxingyu Zhao, Xiangyu Gao et al.*
  - `2026-12-15`
  - Coding agents are a fast-growing LLM serving workload. Each agent repeatedly invokes model calls over an accumulating context reusing much of the KVCache state. Serving instances typically scale throughput through data-parallel attention. However, each data-parallel rank manages…

- **[CoRE: An Agentic Framework for Relational Schema Evolution](https://arxiv.org/abs/2612.23517v1)**
  - *Runze Li, Hanchen Wang, Ying Zhang et al.*
  - `2026-12-15`
  - When a new table arrives at a relational database (RDB), the system must determine whether to insert its rows into an existing relation, extend that relation with new attributes, or create a new relation. Schema correspondences can suggest related columns, but do not determine th…

- **[MemForage: Learning to Forage in Structured Memory via Reinforcement Learning](https://arxiv.org/abs/2612.23512v1)**
  - *Naen Xu, Wanqing Cui, Yibo Hu et al.*
  - `2026-12-15`
  - Question answering over long-horizon dialogues is inherently challenging, as it demands tracking information accumulated across thousands of conversational turns. External memory architectures have emerged as the predominant approach to augmenting LLMs, yet they face critical lim…

- **[Training LLM Agents to Recover from Tool-Response Interruptions](https://arxiv.org/abs/2612.23508v1)**
  - *Sirui Chen, Yutian Chen, Yuting Luo et al.*
  - `2026-12-15`
  - Recent advances in large language models (LLMs) have substantially improved agents' ability to solve complex tasks through tool using. However, even an otherwise valid tool-use trajectory can be interrupted by a timeout, malformed response, or inconsistent content. Existing tool-…

- **[Using Metareasoning for Strategy Guidance during Troubleshooting](https://arxiv.org/abs/2612.23505v1)**
  - *James R. Kirk, Steven J. Jones*
  - `2026-12-15`
  - Troubleshooting, the ability to identify and repair faults, is an essential capability of intelligent agents. Existing SoA computational approaches focus on single strategies selected to match the fault class when it is known a priori. To address novel faults, when the class is u…

- **[LLM Tool Use over MCP: Tool-Level Experience and Cross-Server Interoperability in Engineering Design](https://arxiv.org/abs/2612.23474v1)**
  - *Amir Behbahanian, Kyungjin Moon*
  - `2026-12-15`
  - Language-model agents can now drive engineering software, but they often stop short of a finished design, repeat failed steps or need a person to close the loop. We built Pallas14, an environment in which an agent drives five engineering programs (KiCad, ngspice, FreeCAD, Elmer a…

- **[SafeServe: Securing LLM Agents via Introspective Serving](https://arxiv.org/abs/2612.25579v1)**
  - *Yibo Zhao, Yunze Zhao, Nengneng Yu et al.*
  - `2026-12-15`
  - LLM agents execute privileged actions over untrusted external inputs, where text-only guardrails struggle to stop attacks such as indirect prompt injection reliably and efficiently. Inside the model, however, activations already carry signs of suspicious instructions and early re…

- **[Agentic Red-Teaming for Cyber Fraud Defense: Adversarial Simulation with LLM-Driven Adaptation](https://arxiv.org/abs/2612.25475v1)**
  - *Jonas Vinson, Jack Ji, Erfan Pirmorad*
  - `2026-12-15`
  - Financial fraud losses exceeded 12 billion US dollars in 2024, yet widely deployed defenses remain reactive, learning only from historical incidents after losses occur. We propose an LLM-driven red-teaming framework for cyber fraud defense that takes a proactive approach: Red and…

- **[Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents](https://arxiv.org/abs/2612.25436v1)**
  - *Woogyeol Jin, Juyong Lee, Zhiyuan He et al.*
  - `2026-12-15`
  - Process reward models (PRMs) are commonly employed to provide step-level rewards for training multi-turn LLM agents with reinforcement learning (RL). In this work, we show that process rewards are more effective for RL when labeled in hindsight by observing the full trajectory, i…

- **[Weight-Space In-Context Reinforcement Learning](https://arxiv.org/abs/2612.24990v1)**
  - *Dan Qiao*
  - `2026-12-15`
  - Supervised in-context reinforcement learning (ICRL) agents--such as Algorithm Distillation (AD), Decision-Pretrained Transformers (DPT), and Recurrent Algorithm Distillation (RAD)--invoke a sequence model at every control step, even when consecutive actions rely on the same task…

- **[Generic Identification of Finite Luce Mixtures from Menu Variation](https://arxiv.org/abs/2612.24954v1)**
  - *Elchin Suleymanov*
  - `2026-12-15`
  - This paper studies the identification of finite mixtures of Luce rules from aggregate choice data. I consider a population of agents that consists of finitely many types with unknown utilities and unknown weights. An analyst observes only the aggregate choice probabilities of thi…

- **[Forgetting Is Affordable When Information Is Recoverable: Unbounded-Context Hybrid LLMs with $O(1)$ GPU Memory](https://arxiv.org/abs/2612.24831v1)**
  - *Yingming Mao, Siyuan Feng*
  - `2026-12-15`
  - Conventional key-value (KV) caches grow linearly in GPU memory with context length $T$. We introduce SpillKV, a four-tier memory architecture for hybrid recurrent-attention LLMs built on one principle: forgetting is affordable when information is recoverable. SpillKV bounds GPU m…

- **[Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety](https://arxiv.org/abs/2612.23707v1)**
  - *Mickel Liu, Arman Zharmagambetov, Liwei Jiang et al.*
  - `2026-12-15`
  - Language models may refuse a harmful request when asked outright, but will often respond when an adversary decomposes the goal across multiple turns and adapts each follow-up to the model's prior replies. Static multi-turn safety datasets become off-policy as the defender updates…

- **[ArguSway: Priors, Not Arguments, Drive Stance Change in Multi-Agent Political Debate Between Large Language Models](https://arxiv.org/abs/2612.24974v1)**
  - *Adib Sakhawat, Tahsin Islam, Takia Farhin*
  - `2026-12-15`
  - When two language models debate, does the side with the better arguments win ground? We had four OpenAI models argue assigned sides of 84 political statements against each other for ten turns, in every pairing (1,008 debates, 20,160 speeches), and three decision models rated ever…

- **[Less Is More: Modern General Agent Paradigm](https://arxiv.org/abs/2612.24511v1)**
  - *Zhai Wenjia*
  - `2026-12-15`
  - Less is more. A modern general agent, we argue, owes its reliability not to a stronger model but to \emph{stronger constraint mechanisms and more restrained design}: one model loop, one tool-dispatch path, default-deny permissions, explicit budgets, durable state, and the discipl…

- **[More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows](https://arxiv.org/abs/2612.24280v1)**
  - *Enhao Huang, Nanjun Zhou, Yiming Li et al.*
  - `2026-12-15`
  - When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse. Social psychology knows this failure of human groups as the hidden-profile trap…

- **[RealTimeTurn: An Inspectable Real-Time System for Multiparty Turn-Taking via Causal Floor Awareness and Action Selection](https://arxiv.org/abs/2612.23750v1)**
  - *Rutherford A. Patamia, Tianyuan Liu, Ye Zhu et al.*
  - `2026-12-15`
  - In multiparty conversations, a voice agent must determine whether to remain silent, acknowledge a speaker, or take the floor based on the audio context. Previous research has primarily focused on turn-taking predictions in two-party dialogues; however, accurate speech forecasts a…

- **[Note to Self: Grounded Entity Memory for Conversational ASR](https://arxiv.org/abs/2612.23471v1)**
  - *Shanil Puri, Woojeong Jin, Yashish M. Siriwardena et al.*
  - `2026-12-15`
  - Human listeners adapt to a conversation's recurring vocabulary as a call unfolds; ASR systems do not. Conversational ASR is open-world: useful entities are unknown in advance and new ones emerge mid-call. Existing text biasing assumes a pre-specified vocabulary or trusted history…

- **[Mixed-Dimensional Graph Coordination for Resource-Constrained Ground-Aerial Agricultural Teams](https://arxiv.org/abs/2612.24982v1)**
  - *Sajad Ahmadi, Javad Mohammadpour Velni*
  - `2026-12-15`
  - This paper presents a mixed-dimensional graph-based mission coordination framework for heterogeneous ground-aerial robot teams which performing energy- and payload-constrained agricultural field operations. First, The workspace is represented as a labeled metric graph and connect…

- **[Expert-driven generation of synthetic longitudinal disease cohort data with agentic large language models](https://arxiv.org/abs/2612.23491v1)**
  - *Nadine Binder, Michelle Pfaffenlehner, Susanne Weber et al.*
  - `2026-12-15`
  - Synthetic longitudinal disease cohort data with known ground truth would allow evaluating whether artificial intelligence (AI) approaches can uncover clinically valid patterns, but such benchmarks are scarce. We propose a workflow combining an expert elicitation framework for the…

- **[SkipStop: Self-Distilling Whether and How Long to Think without a Verifier](https://arxiv.org/abs/2612.25461v1)**
  - *Lang Lin, Xinyang Liu, Chengzhong Wang et al.*
  - `2026-12-15`
  - Hybrid reasoning models leave it to the user whether to think, and once thinking, they often think far longer than a problem requires. Existing methods learn the choice by reinforcement learning against a verifier of final answers, which scores only complete responses and must be…

- **[FalseLead: Auditing Research Records for Reliable AI Self-Improvement](https://arxiv.org/abs/2612.23467v1)**
  - *Xingdi Yuan, Chang Su, Zigeng Xu et al.*
  - `2026-12-14`
  - Imagine a recursive self-improvement (RSI) system that uses the records of its past experiments to decide what to try next. If those records contain incorrect or unsupported conclusions, the system may pursue unpromising ideas or abandon useful ones. Because these records can gro…

- **[Collaborative Autonomy under Limited Communication: Planning, Reasoning, and Multi-Agent Coordination](https://arxiv.org/abs/2612.23458v1)**
  - *Liangqi Yuan, Jonah McFadden, Stanislav Ponomarev et al.*
  - `2026-12-14`
  - Teams of unmanned aerial vehicles (UAVs), ground robots, and autonomous vehicles increasingly undertake missions that no single agent can complete. Such teams traditionally follow plans built within expert-defined constraints and rely on communication to stay coordinated. In remo…

- **[MANTA: Medical Answers, Natively from Text And images](https://arxiv.org/abs/2612.23439v1)**
  - *Max Van Puyvelde, Marija Pizurica, Ibrahim Gulluk et al.*
  - `2026-12-14`
  - Medical AI systems routinely face decisions over a closed set of answers, such as whether an abnormal finding is present or which diagnosis fits a case. Generative language models, however, answer such questions in free text that must be parsed, and they lack the calibrated confi…

- **[Agentic AI for Real-World Evidence-Driven Eligibility Optimization in Clinical Trials](https://arxiv.org/abs/2612.23428v1)**
  - *Xiaodi Li, Sai Vuruma, Sunyang Fu et al.*
  - `2026-12-14`
  - Objective: To develop and evaluate an agentic AI framework for optimizing clinical trial eligibility by integrating protocol information, real-world feasibility, and treatment-outcome heterogeneity, using Alzheimer's disease trial NCT00428389 and Mayo Clinic data. Methods: We ada…

- **[NeMo Safe Synthesizer: Multimodal Synthetic Time Series Generation for Sensitive Data](https://arxiv.org/abs/2612.23422v1)**
  - *Sean T. Yang, Nina Xu, Marjan Emadi et al.*
  - `2026-12-14`
  - Sequential datasets that combine structured events and natural language support industrial forecasting, workflow modeling, and agentic AI, but sensitive content often prevents their reuse. We present NeMo Safe Synthesizer, an open-source library for generating ordered mixed-type…

- **[PhysAgentGym: Physical-Law Verifiers for Training Small Code-Reasoning Agents](https://arxiv.org/abs/2612.23406v1)**
  - *Lama Moukheiber*
  - `2026-12-14`
  - Code-reasoning agents trained from rollouts rely on verifiers, such as expert annotation, hand-written unit tests, or learned reward models, each of which needs human effort for every new domain. However, in domains governed by closed-form physical laws, whether the laws themselv…

- **[Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games](https://arxiv.org/abs/2612.23339v1)**
  - *Ruiyang Xu, Shimeng Dai, Xinyu Qiu et al.*
  - `2026-12-14`
  - Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact model checking face s…

- **[Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic](https://arxiv.org/abs/2612.23324v1)**
  - *Ray Joseph, Pranav Narayanan Venkit, Vaibhav Vats et al.*
  - `2026-12-14`
  - AI agents increasingly negotiate, delegate and transact across organizational boundaries, introducing risks beyond conventional content safety. Existing guards primarily judge isolated messages against fixed harm taxonomies, overlooking contextual violations and tenant-specific p…

- **[How Programmers Express Emotions About Coding Agents: An Exploratory Analysis of Comments on Critical YouTube Videos](https://arxiv.org/abs/2612.23300v1)**
  - *Ville Heilala, Pauliina Rikala, Sami Lehesvuori et al.*
  - `2026-12-14`
  - Coding agents shift programming from writing code to directing and verifying AI output, changing what programming learners need to master. We analyzed 38,938 comments on 20 YouTube videos critically discussing agentic coding. We compared two transformer emotion classifiers with d…

- **[Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives](https://arxiv.org/abs/2612.23292v1)**
  - *Qingsong Xu, Yao Li, Jonathan L. Bamber et al.*
  - `2026-12-14`
  - As climate change intensifies and human exposure expands, effective monitoring and forecasting of natural hazards are increasingly important for disaster risk reduction. Yet monitoring and forecasting have largely developed as separate research streams: monitoring focuses on extr…

- **[CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining](https://arxiv.org/abs/2612.23219v1)**
  - *Gaochen Wu, Yuehan Jin, Junhui Liu et al.*
  - `2026-12-14`
  - Alpha mining aims to discover valuable predictive signals from financial markets, yet the high dimensionality, time-varying volatility, heavy-tailed, and low signal-to-noise ratio of markets make it challenging to find profitable alphas that remain effective beyond the period in…

- **[Bundle Within, Hand Off Across: Decision Ownership for LLM Kernel Optimization](https://arxiv.org/abs/2612.23217v1)**
  - *Lin Gao, Ziqi Liu, Zhe Xiao*
  - `2026-12-14`
  - LLM agents can now write GPU kernels, but each of their optimization steps is judged only by a single measured speedup, and the decisions of the optimization have no clear owners. Free-scope agents mix several changes in one edit, so it is unclear which change helped, and the edi…

- **[CapabilityBench: A Persistent-Life Benchmark for Embodied Agent Capabilities](https://arxiv.org/abs/2612.23203v1)**
  - *Anatoly Onishchenko, Alexander Borodin, Aleksandr I. Panov et al.*
  - `2026-12-14`
  - Deploying LLM-driven embodied agents in real homes requires more than following one-shot instructions in a clean-slate simulation: a useful household robot has to remember what happened earlier, react to a world that keeps changing around it, and act at the right moment in contin…

- **[Evidence-Bound Is Not Evidence-Sufficient: Quote-Gated Findings and In-Code Scope Enforcement in an LLM Security-Testing Agent](https://arxiv.org/abs/2612.23195v1)**
  - *Juhani Merilehto*
  - `2026-12-14`
  - Agents built on large language models (LLMs) now run security tools against live systems. Their safeguards usually live in the prompt, so the model is trusted to stay in scope and to report only what it observed. We evaluate the opposite design in ARTEX Lite, an open-source agent…

- **[AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](https://arxiv.org/abs/2612.22959v1)**
  - *Wenrui Bao, Anh Dao, Chetan Choudhary et al.*
  - `2026-12-14`
  - Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end…

- **[Just-in-Time Worlds: An Agentic World Model That Grows Where You Go](https://arxiv.org/abs/2612.22951v1)**
  - *Canyu Zhao, Xunzhi Xiang, Zhu Yu et al.*
  - `2026-12-14`
  - We aim for a world that is not authored in advance but grows wherever the user goes. Such a just-in-time world must create new regions before the user arrives, respond to interactions, and keep evolving outside the current view. Video models generate realistic detail but keep no…

- **[BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching](https://arxiv.org/abs/2612.22935v1)**
  - *Nengneng Yu, Peiqing Chen, Yuchen You et al.*
  - `2026-12-14`
  - Self-hosted mixture-of-experts (MoE) models on consumer GPUs increasingly serve concurrent users and parallel agents. Because their weights exceed GPU memory, local engines keep only an expert cache on the GPU, where it competes with request state for memory. Decode throughput th…

- **[AGCCD: Agentic Gripper and Controller Co-Design with Causal Failure Tracing](https://arxiv.org/abs/2612.23116v1)**
  - *Uksang Yoo, Anton Kourakin, Alvin Zhu et al.*
  - `2026-12-14`
  - The manipulation capabilities of a robot depend jointly on its gripper design and controller. Task-level performance provides limited information about how to revise either. We propose AGCCD, an agentic AI framework that designs both a gripper and its controller, synthesizing a m…

- **[From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo](https://arxiv.org/abs/2612.22933v1)**
  - *Haoyan Yang, Sai Akhil Kogilathota, Xiang Li et al.*
  - `2026-12-14`
  - Despite growing progress in automating different aspects of language model development, the broader process of model improvement remains largely driven by human researchers. We introduce Zevo, a self-improving multi-agent system that transforms language model development into a c…

- **[Where Does Forgetting Live in Actor-Critic? Component-Wise Diagnosis and Targeted Protection in Continual Reinforcement Learning](https://arxiv.org/abs/2612.22921v2)**
  - *Kisung Shin, Chang-Hoon Jeong, Hanwool Sul et al.*
  - `2026-12-14`
  - Reinforcement learning agents that learn tasks in sequence tend to overwrite what they learned before. Most existing methods prevent this by deciding in advance what to protect, such as every weight equally or only the actor. However, whether such a fixed choice matches how the a…

- **[ConstructionBench: How Does Collaborative Visual Construction Scale?](https://arxiv.org/abs/2612.22831v1)**
  - *Jasin Cekinmez, Addison J. Wu, Thomas L. Griffiths et al.*
  - `2026-12-14`
  - Collaborating in the physical world requires agents to plan their work, keep track of progress, and coordinate their actions. How well do these abilities scale as AI agent teams grow? We introduce ConstructionBench, a benchmark where teams of AI agents work together to assemble j…

- **[Operator Language Model: a world model of PDEs with the precision of numerical solvers](https://arxiv.org/abs/2612.22806v1)**
  - *Juan Diego Toscano, Qile Jiang, George Em Karniadakis*
  - `2026-12-14`
  - Partial differential equations (PDEs) express the laws of nature, which reach us in many forms: written descriptions, sparse measurements, and example solutions. Obtaining PDE solutions from these forms requires experts or large language models (LLMs) to write dedicated code for…

- **[PreferTripPlan: Benchmarking Preference-Aware Planning with LLMs](https://arxiv.org/abs/2612.22794v1)**
  - *Md Imbesat Hassan Rizvi, Subhabrata Dutta, Xiaodan Zhu et al.*
  - `2026-12-14`
  - Personal preferences shape real-world decisions through rich structures, including composition, priority, trade-offs, contextual scope, optimization, and temporal ordering. Automated planners acting on users' behalf must honour these structures as stated in natural language, yet…

- **[Weight-Space Programming Needs a Standard Library](https://arxiv.org/abs/2612.22773v1)**
  - *Chandrahas Aroori, Kirah Sapong*
  - `2026-12-14`
  - Autonomous coding agents fail at forward-pass-free Weight-Space Programming because modification requires edits on unobserved activations. We build wsp_toolkit, an open-source toolkit that provides primitives across five static-algebra families (contrast profiling, static weight…

- **[Evaluating Recursive Self-Improvement for Agent Token Efficiency](https://arxiv.org/abs/2612.22689v1)**
  - *Junle Li, Weijian Deng, Hehe Fan*
  - `2026-12-14`
  - Improving agent token efficiency requires more than shortening responses, as total cost depends on how the agent executes its workflow. Can recursive self-improvement (RSI) reduce this whole-task cost while keeping quality close to baseline? We adapt five representative methods t…

- **[A file-level catalog of cells and test conditions for leakage-aware machine learning on public battery data](https://arxiv.org/abs/2612.22685v1)**
  - *Emanuele Nicoletti, Fabrizio Pittorino, Wesley Qi Tong Poh et al.*
  - `2026-12-14`
  - Battery machine learning models learn from public data in which experiments often test several cells under one condition. Such cells form a condition group, and we call them twins. When twins fall on both sides of a split, the test includes conditions already seen in training. Wh…

- **[RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement](https://arxiv.org/abs/2612.22670v1)**
  - *Zhengyan Shi, Yixuan Su, Anqing Zheng et al.*
  - `2026-12-14`
  - Automated evaluation and reinforcement learning (RL) rewards are a primary driving force of recursive self-improvement (RSI), yet as large language models (LLMs) generate benchmarks and RL environments faster than humans can validate them, ensuring their correctness has become a…

- **[Multi-Agent Differentiable Simulators](https://arxiv.org/abs/2612.22657v1)**
  - *Matias Urzua, Anisoara Calinescu, Michael Wooldridge*
  - `2026-12-14`
  - Differentiable simulators let gradient methods fit dynamical systems to data, yet multi-agent systems have largely stayed outside this development. We define the multi-agent differentiable simulator (MADS) by six characteristics, namely differentiability through discrete decision…

- **[CMO-Bench: Measuring Marketing Judgment of AI Agents Across the Digital Campaign Lifecycle](https://arxiv.org/abs/2612.22656v3)**
  - *Guanyun Zou, Fei Ye, Tianyi Zhang et al.*
  - `2026-12-14`
  - Frontier AI agents perform strongly on coding and reasoning benchmarks, yet these advances have not produced reliable decision-making in economically consequential workflows such as digital marketing. We argue that this disconnect reflects a core evaluation gap: existing benchmar…

- **[FRAME: Fact-Grounded Reasoning and Arbitration for Multiple Embodied Agents on Edge Devices](https://arxiv.org/abs/2612.22655v1)**
  - *Yaxuan Wang, Zeming Li, Ruizi Yu et al.*
  - `2026-12-14`
  - Multi-agent embodied systems can accomplish complex tasks through coordinated perception and action. However, when these systems are deployed on resource-constrained edge devices, small vision-language models (VLMs) must reason over growing interaction histories while handling in…

- **[AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle](https://arxiv.org/abs/2612.22634v1)**
  - *Zifei Shan, Yao Zhou, Haolin Yan et al.*
  - `2026-12-14`
  - Agentic systems make numerous local decisions throughout execution, such as skill selection, memory relevance, rubric grading, response verification, and safety checks. The rise of System-One decision models opens new opportunities for agents in both efficiency and effectiveness,…

- **[Cinematic Source Separation with Dialogue-Driven Sidechain Ducking](https://arxiv.org/abs/2612.22588v1)**
  - *Atoof Shakir, Florian Grötschla, Luca A. Lanzendörfer et al.*
  - `2026-12-14`
  - Cinematic audio source separation, the task of extracting dialogue, music, and effects stems from film soundtracks, is a prerequisite for speech-centric post-production workflows including dubbing, accessibility captioning, and broadcast ASR, yet is limited by the lack of realist…

- **[RuleReveal: Deployment-Aware Diagnostic Benchmarks for Decision Agents](https://arxiv.org/abs/2612.22586v1)**
  - *Wichinpong Park Sinchaisri, Nicholas Chen, Jiaming Guan*
  - `2026-12-14`
  - Identical losses on individual tests can conceal differences in how agents make decisions. Two schedulers can meet every deadline by doing jobs in different orders, yet only one may still do so when deadlines tighten. We study how to select a small, fixed benchmark that reveals s…

- **[Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark](https://arxiv.org/abs/2612.22551v1)**
  - *Anton Sokolov*
  - `2026-12-14`
  - An AI agent that works on a task for hours reads far more than it was asked, and compressing that material decides what evidence it can still see. Tokens removed against a task score, the usual evaluation, does not say which evidence was lost or on what material. Each case carrie…

- **[Agentic Controller Design from Quantitative and Natural-Language Feedback](https://arxiv.org/abs/2612.22550v1)**
  - *Davide Risi, Cristian Brugnara, Manas Mejari et al.*
  - `2026-12-14`
  - Desired closed-loop behaviours are often easier to describe in words than to encode in a scalar cost function. For example, a driver may want a vehicle to overtake earlier without making the manoeuvre too aggressive, while a drone operator may accept longer arrival times in excha…

- **[Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents](https://arxiv.org/abs/2612.22483v2)**
  - *Zhaolin Sun, Fengyu Yang, Sifan Zhou et al.*
  - `2026-12-14`
  - Language models can now operate robots: they look through the robot's cameras, write control code, and read back what happened. Yet manipulation is metric. A plug meets its socket within millimetres, and images do not say where things are. We present Uni-StereoX, a robot-use agen…

- **[RxMAS: An Evidence-Driven Multi-Agent System for Traceable Medication Recommendation](https://arxiv.org/abs/2612.22478v1)**
  - *Yue He, Huangwei Chen, Zuyi Long et al.*
  - `2026-12-14`
  - Medication recommendation is an important task in clinical decision support, aiming to identify a safe medication set for the target visit. Existing methods have improved predictive performance and medical reasoning. However, most methods still provide limited traceable evidence…

- **[EarthArena: Benchmarking Agents on Real-world, Long-Horizon Scientific Tasks in Earth Observation](https://arxiv.org/abs/2612.22462v1)**
  - *Bingxian Wu, Zhounan Yu, Jin Bai et al.*
  - `2026-12-14`
  - Scientific investigations in Earth observation (EO) rely heavily on rigorous spatiotemporal reasoning and physical modeling, combining multi-source heterogeneous sensor data, geospatial processing pipelines, and interdisciplinary analysis into long-horizon workflows with interdep…

- **[Robustifying Neural Policies for Planetary Landing through Population-Based Adversarial Reinforcement Learning](https://arxiv.org/abs/2612.22440v1)**
  - *Miguel Leiva-Vélez, Andrea Scorsoglio, Nicolas Gaston Rozado et al.*
  - `2026-12-14`
  - While deep reinforcement learning has shown considerable promise for propulsive planetary landing, most approaches still rely on domain randomization to improve the robustness of the resulting controllers. However, random sampling alone can miss coordinated perturbations that exp…

- **[Predict, Reconcile, Direct: Three Skills for Digital-Twin Enabled Agentic 6G Base Stations](https://arxiv.org/abs/2612.22426v1)**
  - *Vlad C. Andrei, Aladin Djuhera, Xinyang Li et al.*
  - `2026-12-14`
  - Mobile network standardization fixes technologies and use cases a decade before the market can respond. Millimeter wave and URLLC show the result, since both were standardized and built, but not adopted by the industries they targeted. Integrated Sensing and Communications, site-…

- **[Decentralized Coordination and Physics-Based Accountability of Grid-Forming Inverters through AI Agent Representations](https://arxiv.org/abs/2612.22353v1)**
  - *Dan Mitrea, Tudor Cioara, Liana Toderean*
  - `2026-12-14`
  - The coordination of distributed grid-forming inverters is challenging because independently owned resources must achieve system-level stability and power-sharing objectives using decentralized and potentially malicious information about local capabilities and operating conditions…

- **[StructReveal-Bench: Evaluating Evidence-Aware Claim Adjudication with Selective Visualization in Data Agents](https://arxiv.org/abs/2612.22335v1)**
  - *Guohao Zhang, Yongshuo Chen, Ji Pei et al.*
  - `2026-12-14`
  - In raw-table analysis, correct computation can still lead to an unsupported claim when aggregate summaries obscure decisive structure. Existing benchmarks emphasize end-to-end execution or reasoning over provided charts, but rarely test whether agents can recognize insufficient e…

- **[Bridging the Reachability-Completion Gap in Active UAV Vision-Language Navigation: A Benchmark and Framework](https://arxiv.org/abs/2612.22279v1)**
  - *Lin Zhao, Xiangxian Li, Yang Gu et al.*
  - `2026-12-14`
  - Vision-Language Navigation (VLN) is progressing toward instruction-driven UAV agents for autonomous inspection. Prevailing benchmarks focus on destination arrival, neglecting whether agents acquire task-valid visual evidence after arrival. We formalize this discrepancy as the rea…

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

- **[SIEVE: Scalable Interpretability & EValuation Engine](https://arxiv.org/abs/2612.24307v1)**
  - *Jonathan F. Jao, Victoria R. Li, Yuxin Xie et al.*
  - `2026-12-14`
  - Studying, developing, and deploying large language models (LLMs) requires analyzing their behavior and internal representations. As LLMs are deployed widely, even rare model failure modes can have outsized impact, and researchers need scalable systems for LLM safety and alignment…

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

- **[VIC-HTN: Verifiable Intent Compilation with LLMs as Untrusted Parsers](https://arxiv.org/abs/2612.21640v2)**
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

- **[AIRun: A Production Framework for Failure-Driven MCP Tool Evolution](https://arxiv.org/abs/2612.21382v2)**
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

- **[Sequential Reasoning in Ophthalmology using Large Language Models](https://arxiv.org/abs/2612.21321v2)**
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

- **[Feedback-Driven Reasoning for Execution-Free Code Evaluation](https://arxiv.org/abs/2612.21269v2)**
  - *Salma Roshdy Aly, Hussein Assaf, Ziad Kobti*
  - `2026-12-14`
  - Reference-free large language model (LLM) judges assess code correctness without execution, test suites, or reference implementations. However, their reliance on interpreting candidate programs makes them susceptible to overlooking subtle functional defects. Inspired by perceptua…

- **[Distributional Safety for Autonomous Driving via Neural Control Barrier Functions](https://arxiv.org/abs/2612.23407v1)**
  - *Gilbert Bahati, Paul Vernaza, John Lathrop et al.*
  - `2026-12-14`
  - We present a practical way to impose safety constraints on an imitation-learned (IL) policy for autonomous driving, in such a way as to preserve the naturalistic behavior of the IL policy while greatly enhancing its safety profile. Our method applies a safety filter derived from…

- **[Prompt Optimization for Decision Models](https://arxiv.org/abs/2612.23206v1)**
  - *Benjamin Jacob Bodner*
  - `2026-12-14`
  - Decision models are LLM APIs that take a list of options, each a name and a short description, and return a probability for every option. With the model fixed, the option texts are what a user can change. We show how to adapt open prompt optimizers to this setting and what to exp…

- **[Provenance Tracing for World Models: Was This Agent Trained in My World Model?](https://arxiv.org/abs/2612.22953v1)**
  - *Bihe Zhao, Xun Wang, Franziska Boenisch et al.*
  - `2026-12-14`
  - World models have become foundational environments for agent training, as training in imagination is more efficient than collecting expensive real-world interactions. However, no existing mechanism can verify whether a deployed agent originated from a specific world model. We pro…

- **[Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents](https://arxiv.org/abs/2612.22791v1)**
  - *Xiaojun Wu, Cehao Yang, Chengjin Xu et al.*
  - `2026-12-14`
  - Robot-Use Agents (RUAs) control physical manipulators by coupling vision-language models with 3D perception APIs and executable code. Existing RUAs, however, treat RGB-D back-projections and execution feedback as exact point estimates. Under realistic depth calibration drift, sen…

- **[Hierarchical LLM-as-a-Judge for Enterprise Model Governance: Risk-Aware ML Release Decisions through Context Engineering](https://arxiv.org/abs/2612.22542v1)**
  - *Sumit Wadhwa, Victor Caetano, Ehsan Davani et al.*
  - `2026-12-14`
  - Enterprise machine learning (ML) governance requires interpreting thousands of monitoring signals to assess release readiness. Although metric generation is increasingly automated, evidence interpretation, diagnosis, and release decisions remain largely dependent on human experti…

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

- **[KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents](https://arxiv.org/abs/2612.22802v1)**
  - *Wenhui Sun, Ming Zhao, Jianhua Lu*
  - `2026-12-14`
  - In long-horizon tool-using agents, exploratory reasoning and tool observations typically occupy over two-thirds of resident context, exhausting GPU memory and triggering prefix-cache thrashing in local multi-session serving. While architectural compression and quantization reduce…

- **[ActiveTool Discovery and Retrieval for LLM Agents: From Relevance toExecution](https://arxiv.org/abs/2612.22756v1)**
  - *Mohammad Asadolahi, Amirfarhad Farhadi, Azadeh Zamanifar et al.*
  - `2026-12-14`
  - LLM agents discover tools in large catalogs such as Model Context Protocol (MCP) servers and Agent Skills, where the capabilities needed for execution may be semantically distant from the task description. We study active tool discovery as an acquisition-control problem, separati…

- **[Do We Need Specialized Prompt Optimizers Anymore? A Prompt Harness for Turning Coding Agents into Prompt Scientists](https://arxiv.org/abs/2612.22663v1)**
  - *Sanket Badhe, Deep Shah, Nehal Kathrotia et al.*
  - `2026-12-14`
  - Automatic prompt optimization typically relies on specialized search algorithms designed specifically for instruction space. We ask whether an off-the-shelf coding agent, equipped only with standard file and shell tools, can replace dedicated prompt optimizers under bounded evalu…

- **[4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling](https://arxiv.org/abs/2612.22564v1)**
  - *Zheng Jiang, Dongyu Chen, Rui Zhu et al.*
  - `2026-12-14`
  - Coding agents can now write executable programs that synthesize three-dimensional scenes and animations. Visually grounded 4D world modeling, however, demands more than matching a single view or scripting a detached motion: an agent must reconstruct an observed 3D scene and then…

- **[MIND: A Naturalistic Corpus of Longitudinal Dialogues for Mental State Inference about Non-Ideal Agents](https://arxiv.org/abs/2612.22303v1)**
  - *Ziyi Zhu, Thomas D. Hull, Caitlin A. Stamatis et al.*
  - `2026-12-14`
  - As interactions between humans and large language models (LLMs) expand into domains like mental health support, accurately modeling human minds becomes essential. However, existing LLM benchmarks reward consistent and normative answers. Optimizing for these pulls models' assumpti…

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

- **[PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning](https://arxiv.org/abs/2612.23090v1)**
  - *Hongyu Wang, Li Wang, Zhechen He et al.*
  - `2026-12-14`
  - Reinforcement learning for LLM agents is costly because trajectory collection requires repeated model generation and environment interaction. Partial rollouts from historical pre-error contexts avoid regenerating prefixes and concentrate exploration near failures, but their alloc…

- **[VideoGeneralist: Coding Agents Are Strong Video Reasoners](https://arxiv.org/abs/2612.23244v1)**
  - *Joseph Fioresi, Fabian Caba Heilbron, Shwetha Ram et al.*
  - `2026-12-14`
  - Answering questions about long recordings or multiple related videos requires finding and relating a small fraction of their visual content. Which moments matter can depend on earlier observations, making visual inspection an iterative part of reasoning. Agentic video methods sup…

- **[MARCS: Multi-Agent Reasoning for CARLA Simulations of Autonomous Driving from the Waymo Open Motion Dataset](https://arxiv.org/abs/2612.22690v1)**
  - *Nitya Narahari, Prerana Somarapu, Ayush Pandey*
  - `2026-12-14`
  - Testing autonomous driving systems in simulation depends on scenarios that reflect real traffic. But writing such scenarios by hand is slow and covers only a narrow range of situations. Here, we present an end-to-end pipeline that uses Multi-Agent Reasoning for CARLA Simulations…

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


## Harness  (120)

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


### ACL

- **[Unit Tests for Circuit Boards: Closing the Feedback Loop for AI Hardware Design](https://arxiv.org/abs/2612.27211v1)**
  - *Ruirong Huang, Zhe Ou, Jienan Chen et al.*
  - **ACL** · `2026-12-16`
  - AI agents can design circuit boards, but they have no unit tests to check their own edits. Design-rule checks cover only the fabricator's geometry rules, not the limits in each part's datasheet, so violations of those limits surface weeks later on a built board. We present PCBUni…

- **[A Specification-Driven Framework for AI-Assisted Legacy Software Modernization: Understand, Modernize, Validate](https://arxiv.org/abs/2612.22166v1)**
  - *Enkhzol Dovdon, Marc Hutten, Cor Stienstra et al.*
  - **ACL** · `2026-12-14`
  - AI coding agents can multiply the coding activity without comparable gains in the shipped software. Legacy modernization compounds this challenge: teams must recover institutional knowledge and establish which behaviors to preserve before they can trust a replacement. We present…


### Other / arXiv

- **[AuraWorld: An Agent Harness for Self-Evolving Code to World](https://arxiv.org/abs/2612.26709)**
  - *Yaqi Zhao, Zeyue Tian, Lin Wang et al.*
  - 🤗 Featured · `2026-12-16`
  - In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model toward realistic observations. As the creator of this world, the agent should be responsible for observing it, revising it, and making it inc…

- **[NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2612.25663)**
  - *Chengzhi Liu, Zhuo Liu, Yichen Guo et al.*
  - 🤗 Featured · `2026-12-16`
  - Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RS…

- **[WebSearchActions: Harnessing Site Search Endpoints for Agentic and Federated Search](https://arxiv.org/abs/2612.26861)**
  - *Michael Dinzinger, Saber Zerhoudi, Michael Granitzer*
  - 🤗 Featured · `2026-12-16`

- **[BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization](https://arxiv.org/abs/2611.09218)**
  - *Yuhao Tan, Hanyun Jiang, Fangkai Yang et al.*
  - 🤗 Featured · `2026-12-14`

- **[Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction](https://arxiv.org/abs/2612.10899)**
  - *Cheng Wan, Yongsen Mao, Zhiyang Dou et al.*
  - 🤗 Featured · `2026-12-07`

- **[MOSAIC: Benchmarking Late-Bound Robotic Manipulation](https://arxiv.org/abs/2612.27226v1)**
  - *Tingyi Yang, Yinghua Zhou, Hao Gu et al.*
  - `2026-12-16`
  - Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insuff…

- **[BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI](https://arxiv.org/abs/2612.27086v1)**
  - *Qizhen Lan, Hang Zhang, Xiangchen Guan et al.*
  - `2026-12-16`
  - Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchm…

- **[MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning](https://arxiv.org/abs/2612.27067v1)**
  - *Peter Sushko, Guang Yang, Mingqian Zheng et al.*
  - `2026-12-16`
  - Web agents automate complex online workflows by directly operating a web browser. The strongest agents today are built on proprietary models behind closed APIs, and the few open alternatives do not release the full details of their training procedures, leaving practitioners witho…

- **[ProSeek-Bench: Do Mobile Agents Know What to Seek and When to Proact?](https://arxiv.org/abs/2612.26541v1)**
  - *Jie Yin, Mu Qiao, Sitong Gong et al.*
  - `2026-12-16`
  - We propose ProSeek-Bench, a benchmark for online need commitment that jointly evaluates implicit-need recognition, evidence acquisition, and intervention timing in proactive mobile assistance. To examine whether plausible need predictions translate into timely, evidence-supported…

- **[Agent-written tapeless adjoints: a rule-constrained writer-reviewer procedure for hand-style reverse-mode automatic differentiation in C++ and CUDA](https://arxiv.org/abs/2612.26419v1)**
  - *Andrew Green, Carolyn Devereux, Raimund Kirner et al.*
  - `2026-12-16`
  - Reverse-mode automatic differentiation is central to optimisation, inverse problems and gradient-based inference. Handwritten adjoints offer control over execution time, memory use and parallel execution but require specialist effort to construct, verify and maintain. We present…

- **[XR-Harness: Unified Embodiment Primitives for Physical Foundation Models](https://arxiv.org/abs/2612.26417v1)**
  - *Heiro Lin, Vincent Chen, Haolin Zhuang et al.*
  - `2026-12-16`
  - General-purpose physical intelligence requires more than learning direct mappings from observations and states to actions. It requires organizing sustained, goal-directed interaction across multiple representations of a continuously evolving physical world, where models reason, a…

- **[Price of Anarchy in First-Price Agentic Markets under Distributional Ambiguity](https://arxiv.org/abs/2612.26081v1)**
  - *Andrey Pudovikov, Baoxiang Wang, Hongyuan Zha*
  - `2026-12-16`
  - We derive the sharp price of anarchy for first-price auctions that assign requests to model providers. Each provider knows its own expected reward net of cost and maximizes worst-case expected profit over forecasts that include the true conditional distribution of rival values. C…

- **[Constrained Multi-Agent Reinforcement Learning for Airborne Separation Assurance in Free Flight](https://arxiv.org/abs/2612.26895v1)**
  - *Arsyi Aziz, Jan Groot, Alex Zongo et al.*
  - `2026-12-16`
  - Free flight can support more flexible and efficient aircraft trajectories, but requires aircraft to maintain safe separation in dense and dynamic airborne traffic. This paper investigates whether multi-agent reinforcement learning (MARL) can learn such behavior across diverse mul…

- **[Malicious Thoughts: Compiling Malware into Language Models without Training](https://arxiv.org/abs/2612.26854v1)**
  - *William Fleshman, Joseph Lucas*
  - `2026-12-16`
  - Public model hubs such as Hugging Face are a common source of open-weight checkpoints, both from the original developers and from third parties offering fine-tuned or quantized variants. We show that an attacker who publishes a checkpoint can turn the model into malware without a…

- **[Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence](https://arxiv.org/abs/2612.26966v1)**
  - *Ting Song, Zhihao Zhan, Li Dong et al.*
  - `2026-12-16`
  - Releasing Agensh 1.5, our latest scalable, self-organized multi-agent harness. Our most exciting finding is that Agensh 1.5 pushes forward the cost-performance Pareto frontier at scale. This adds another perspective to the finding in Agensh 1.0: the number of agents is a new dime…

- **[Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents](https://arxiv.org/abs/2612.26127v1)**
  - *Yang Gao, Wei Li*
  - `2026-12-16`
  - Indirect prompt injection is usually studied as a wording problem: find text that makes an agent obey. We hold the injected text fixed and change only what the user asked for. Compliance then behaves like a switch. In a coding agent (gpt-6-luna), the same planted request was carr…

- **[Skydive Duo: Bridge, Don't Swallow -- A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech](https://arxiv.org/abs/2612.27098v1)**
  - *Qize Yu, Ziteng Cui, Yue Chen et al.*
  - `2026-12-16`
  - Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams without sacrificing post-trained intelligence. Yet prevailing designs either force the LLM to swallow raw tokens via brute-force alignment…

- **[N-of-1 Surrogacy: Evaluating and Learning Surrogate Maps for Individual-level Treatment Decisions](https://arxiv.org/abs/2612.26783v1)**
  - *Julia Kostin, Christina Heinze-Deml, Felix Schur et al.*
  - `2026-12-16`
  - The N-of-1 study design, i.e., experimentation on a single individual, is the gold standard for fully personalized treatment decisions. In practice, however, the primary outcome of interest can be too delayed or costly to measure, and is often observed only once, making an indivi…

- **[Not All Dot Products Are Equal: The Hidden MMA Arithmetic Design Space Drives Cross-Architecture LLM Inference Gaps](https://arxiv.org/abs/2612.26952v1)**
  - *Jongyeop Kim, Chaeyeon Kim, Jeongwoo Park*
  - `2026-12-16`
  - The same large language model (LLM), quantized to the same Microscaling (MX) floating-point format, produces different inference results on NVIDIA Hopper and Blackwell GPUs. Using cross-architecture emulation, we demonstrate that the matrix multiply-accumulate (MMA) accumulation…

- **[Tabular Foundation Models Across Data Regimes: A Multi-Dimensional Comparison with Traditional Learners](https://arxiv.org/abs/2612.25964v1)**
  - *Srivarsha Inkollu, I. Sreedhar, A. Arjuna Rao*
  - `2026-12-16`
  - Tabular foundation models (TFMs) leverage patterns acquired during pretraining to make predictions from small labelled contexts, but their relative value may change as task-specific training data accumulate. This study examines that relationship through a two-stage benchmark and…

- **[AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents](https://arxiv.org/abs/2612.25601v1)**
  - *Saloni Garg, Amit Sagtani*
  - `2026-12-15`
  - Agent security results are usually reported as a scanner run: a tool version, a target, and a pass or fail count. The scenario set, scoring rule, and run conditions are rarely pinned, so results cannot be compared or re-run. We present AgentOrdeal, a benchmark specified before it…

- **[Dovetail: Sound Assume-Guarantee Proofs for Out-of-Order Cores](https://arxiv.org/abs/2612.25480v1)**
  - *Abdullah, Vincent Quentin Ulitzsch, Shixin Song et al.*
  - `2026-12-15`
  - Model checking can provide formal guarantees about a design's correctness, but does not scale to large out-of-order (OoO) cores. Compositional proofs can address this scalability problem, but require tedious and error-prone manual effort. This paper presents Dovetail, a framework…

- **[Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills](https://arxiv.org/abs/2612.25352v1)**
  - *Bing Dai, Junlin Liu*
  - `2026-12-15`
  - Language agents manage two categories of context: Memory holds what the agent knows (Park et al., 2023; Packer et al., 2023), and Skills hold how it works (Wang et al., 2023; Anthropic, 2025). Both decide what enters the prompt, but neither governs what the prompt costs. For long…

- **[RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](https://arxiv.org/abs/2612.25122v1)**
  - *Weiye Hu, Baijun Chen, Zhangzheng Tu et al.*
  - `2026-12-15`
  - Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -- a capability known as recursive self-improvement (RSI). However, rising success rates on a repeatedly practiced task can reflect narrow tr…

- **[AnchorOpt: Structured Runtime Optimization in Agent Harnesses](https://arxiv.org/abs/2612.25069v1)**
  - *Wei Sun, Tenzin Gyaltsen, Ruofeng Liu et al.*
  - `2026-12-15`
  - Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery. Optimizing these decisions jointly is challenging: intervention placement determines what can be observed and executed, sig…

- **[Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory](https://arxiv.org/abs/2612.25039v1)**
  - *Andrew Ryan*
  - `2026-12-15`
  - A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent copy? Our answer: against a definition of one message occurrence and an audit of…

- **[CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers](https://arxiv.org/abs/2612.24625v1)**
  - *Enhao Huang, Kaichun Hu, Yiming Li et al.*
  - `2026-12-15`
  - Long-term memory has emerged as a critical component of LLM agents that work with users and with each other over weeks of interaction. However, existing agent memories rely on an implicit assumption that every conflict among remembered facts has a single winner: they let the mode…

- **[Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents](https://arxiv.org/abs/2612.24607v1)**
  - *Xudong Li, Wenqi Guo, Yingxiang Xu et al.*
  - `2026-12-15`
  - Closed-loop embodied agents that pair a large VLM brain with low-level skills must continuously answer two online questions during execution: is the current subtask complete, and has something gone wrong? Invoking a frontier VLM brain for every check takes seconds or even minutes…

- **[Evaluating MLLM Self-Awareness via Sensorimotor Agency Matching](https://arxiv.org/abs/2612.24503v1)**
  - *Shengyu Guo, Geshan Xu, Tongrui Ye et al.*
  - `2026-12-15`
  - Recent advances in Multimodal Large Language Models (MLLMs) have enabled increasingly sophisticated perception, reasoning, and embodied interaction. Yet whether these systems possess any functional form of self-awareness remains largely unexplored. Inspired by developmental psych…

- **[An LLM agent harness for plan-execution question answering in STEP-NC-based CNC machining](https://arxiv.org/abs/2612.24264v1)**
  - *Mingkang Zhang, Wenlei Xiao, Songyuan Xue*
  - `2026-12-15`
  - Conversational machine monitoring lets operators query the data of computer numerical control (CNC) machine tools in natural language. Current systems work on time-stamped execution data. Adding the machining plan would let operators also ask which workingstep is running, what wa…

- **[Harness Matters: Code Execution versus Analytical Tools for Agentic Root Cause Analysis](https://arxiv.org/abs/2612.24182v1)**
  - *Erik Johannes Husom, Arda Goknil, Merve Astekin et al.*
  - `2026-12-15`
  - Language-model agents are increasingly used for software-engineering tasks that require interacting with external data and tools. Their effectiveness depends not only on the underlying model but also on the agent harness that determines how data are accessed, analyses are perform…

- **[Guidelines as Control Logic for Multimodal Sequential Clinical Decision-Making](https://arxiv.org/abs/2612.23986v1)**
  - *Lujie Zheng, Jiayong Tu, Yuxin Zhou et al.*
  - `2026-12-15`
  - Real-world clinical decision-making is dynamic, requiring clinicians to continuously acquire patient information and make sequential decisions according to Clinical Practice Guidelines (CPGs). Existing approaches typically incorporate CPG knowledge in two forms: external or param…

- **[FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM](https://arxiv.org/abs/2612.23954v1)**
  - *Haobin Li, Zhichao Huang, Liang Jiang et al.*
  - `2026-12-15`
  - Computational Fluid Dynamics (CFD) simulations are central to numerous industrial applications, yet involve complex workflows that demand substantial domain expertise. To lower this barrier, large language models (LLMs) equipped with general harnesses, e.g., Claude Code and Codex…

- **[An AI scientist for verifiable wireless communications research](https://arxiv.org/abs/2612.23943v1)**
  - *Yuan Guo, Zixiang Ren, Xianghao Yu et al.*
  - `2026-12-15`
  - Automating wireless communications research requires mathematically and physically consistent models, realistic channel simulations, and verifiable results. Here we present WiScientist, a wireless AI scientist that autonomously identifies open problems in the literature, conducts…

- **[VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents](https://arxiv.org/abs/2612.23724v1)**
  - *Zenan Li, Ziran Yang, Mike He et al.*
  - `2026-12-15`
  - GPU kernels implement the core computations of machine learning, and a buggy kernel can silently corrupt training and inference. Testing checks a kernel on only a few inputs, whereas formal verification can prove it correct for all valid inputs. However, verifying real-world kern…

- **[Pro3D-Editor++: Proactive View Grounding for 3D Editing by Reframing Video Priors](https://arxiv.org/abs/2612.24289v1)**
  - *Mengqi Huang, Zhendong Mao, Yang Zheng et al.*
  - `2026-12-15`
  - Text-guided 3D editing aims to modify a 3D object according to a user instruction while preserving editing-unrelated content and maintaining cross-view consistency. However, existing methods often apply editing guidance to pre-defined views without accounting for their relevance…

- **[ReDAT: Reasoning-Enriched Description-Anchored Transfer for Open-Vocabulary Remote Sensing Scene Segmentation](https://arxiv.org/abs/2612.24190v1)**
  - *Ziyi Wang, Maonan Wang, Ziyao Wang et al.*
  - `2026-12-15`
  - Recent advances in vision-language models have significantly promoted open-vocabulary remote sensing image semantic segmentation (OVRSIS). However, existing methods typically rely on isolated class names or fixed textual prompts, which provide limited visual guidance for remote s…

- **[An Empirical Study of the Nuances in Probe Design for Reward Hacking Monitoring in RL](https://arxiv.org/abs/2612.23605v1)**
  - *Siddharth Gadepalli, Lan Dinh, Arnav Mahajan*
  - `2026-12-15`
  - Studies have shown that under certain conditions, reinforcement learning based fine-tuning of LLMs with a myopic reward policy can incentivize an LLM to reward hack. A detection probe can be trained to recognize dishonest internal activation drifts, which can then be used to harn…

- **[In search of a definition of importance: Do attributions capture it?](https://arxiv.org/abs/2612.25620v1)**
  - *Antonia Marcu, Jonathon Hare, Annika Catulli et al.*
  - `2026-12-15`
  - Attribution methods are extensively used to identify which parts of the input are important for a model's decision. However, despite recent efforts there is still no consensus on what exactly they capture and how to evaluate them. We start addressing this problem by explicitly mo…

- **[BaLeQA: A Benchmark for Bangla Legal Question Answering](https://arxiv.org/abs/2612.25477v1)**
  - *Shuchismita Anwar, Swakkhar Shatabda, Mousumi Akter*
  - `2026-12-15`
  - Large language models (LLMs) have demonstrated promising capabilities in legal knowledge and reasoning, yet their performance remains underexplored in low-resource languages and jurisdiction-specific legal systems like Bangla. To address this gap, we introduce BaLeQA (Bangla Lega…

- **[Sentience Engineering: How to Stop Worrying About AI Consciousness](https://arxiv.org/abs/2612.25026v1)**
  - *Long Phan, Jaehyuk J. Lim, Mantas Mazeika et al.*
  - `2026-12-15`
  - Recent advances in AI have fueled growing speculation that AI systems might become conscious, leading some to argue that future AIs could warrant moral consideration or even legal rights. Yet extending legal rights to AIs carries serious risks and creates a slippery slope. In thi…

- **[AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](https://arxiv.org/abs/2612.22959v1)**
  - *Wenrui Bao, Anh Dao, Chetan Choudhary et al.*
  - `2026-12-14`
  - Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end…

- **[AGCCD: Agentic Gripper and Controller Co-Design with Causal Failure Tracing](https://arxiv.org/abs/2612.23116v1)**
  - *Uksang Yoo, Anton Kourakin, Alvin Zhu et al.*
  - `2026-12-14`
  - The manipulation capabilities of a robot depend jointly on its gripper design and controller. Task-level performance provides limited information about how to revise either. We propose AGCCD, an agentic AI framework that designs both a gripper and its controller, synthesizing a m…

- **[Evaluating Recursive Self-Improvement for Agent Token Efficiency](https://arxiv.org/abs/2612.22689v1)**
  - *Junle Li, Weijian Deng, Hehe Fan*
  - `2026-12-14`
  - Improving agent token efficiency requires more than shortening responses, as total cost depends on how the agent executes its workflow. Can recursive self-improvement (RSI) reduce this whole-task cost while keeping quality close to baseline? We adapt five representative methods t…

- **[RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement](https://arxiv.org/abs/2612.22670v1)**
  - *Zhengyan Shi, Yixuan Su, Anqing Zheng et al.*
  - `2026-12-14`
  - Automated evaluation and reinforcement learning (RL) rewards are a primary driving force of recursive self-improvement (RSI), yet as large language models (LLMs) generate benchmarks and RL environments faster than humans can validate them, ensuring their correctness has become a…

- **[EarthArena: Benchmarking Agents on Real-world, Long-Horizon Scientific Tasks in Earth Observation](https://arxiv.org/abs/2612.22462v1)**
  - *Bingxian Wu, Zhounan Yu, Jin Bai et al.*
  - `2026-12-14`
  - Scientific investigations in Earth observation (EO) rely heavily on rigorous spatiotemporal reasoning and physical modeling, combining multi-source heterogeneous sensor data, geospatial processing pipelines, and interdisciplinary analysis into long-horizon workflows with interdep…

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

- **[Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents](https://arxiv.org/abs/2612.22791v1)**
  - *Xiaojun Wu, Cehao Yang, Chengjin Xu et al.*
  - `2026-12-14`
  - Robot-Use Agents (RUAs) control physical manipulators by coupling vision-language models with 3D perception APIs and executable code. Existing RUAs, however, treat RGB-D back-projections and execution feedback as exact point estimates. Under realistic depth calibration drift, sen…

- **[ArtRL: Adaptively Rewriting Tasks Online for Agentic RL](https://arxiv.org/abs/2612.21970v1)**
  - *Yichuan Wang, Zhifei Li, Fangzhou Zhao et al.*
  - `2026-12-14`
  - Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of reach stay unsolved; neither provides a learning signal, and performance plateaus. We introduce ArtRL…

- **[MARL-CD: Cooperative Multi-Agent Reinforcement Learning for Causal Discovery](https://arxiv.org/abs/2612.21466v1)**
  - *Yuan Le*
  - `2026-12-14`
  - Score-based causal discovery from observational data seeks a directed acyclic graph (DAG) minimizing a regularized goodness-of-fit score over a super-exponential search space. Existing single-agent reinforcement learning (RL) methods face sharp trade-offs: one-shot graph decoders…

- **[Do We Need Specialized Prompt Optimizers Anymore? A Prompt Harness for Turning Coding Agents into Prompt Scientists](https://arxiv.org/abs/2612.22663v1)**
  - *Sanket Badhe, Deep Shah, Nehal Kathrotia et al.*
  - `2026-12-14`
  - Automatic prompt optimization typically relies on specialized search algorithms designed specifically for instruction space. We ask whether an off-the-shelf coding agent, equipped only with standard file and shell tools, can replace dedicated prompt optimizers under bounded evalu…

- **[4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling](https://arxiv.org/abs/2612.22564v1)**
  - *Zheng Jiang, Dongyu Chen, Rui Zhu et al.*
  - `2026-12-14`
  - Coding agents can now write executable programs that synthesize three-dimensional scenes and animations. Visually grounded 4D world modeling, however, demands more than matching a single view or scripting a detached motion: an agent must reconstruct an observed 3D scene and then…

- **[MIND: A Naturalistic Corpus of Longitudinal Dialogues for Mental State Inference about Non-Ideal Agents](https://arxiv.org/abs/2612.22303v1)**
  - *Ziyi Zhu, Thomas D. Hull, Caitlin A. Stamatis et al.*
  - `2026-12-14`
  - As interactions between humans and large language models (LLMs) expand into domains like mental health support, accurately modeling human minds becomes essential. However, existing LLM benchmarks reward consistent and normative answers. Optimizing for these pulls models' assumpti…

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


## Finance  (169)

### NeurIPS

- **[Financial Fraud Detection using Jump-Attentive Graph Neural Networks](https://openreview.net/forum?id=9w3R5lfhZB)**
  - *Prashank Kadam*
  - **NeurIPS 2026** · OpenReview · `2025-02-07`
  - As the availability of financial services online continues to grow, the incidence of fraud has surged correspondingly. Fraudsters continually seek new and innovative ways
to circumvent the detection algorithms in place. Traditionally,
fraud detection relied on rule-based methods,…


### ICML

- **[CryptoAgents: A Regime-Aware Multi-agent Trading Framework with Adaptive Debate for Cryptocurrency-Oriented Markets](https://openreview.net/forum?id=qM1hN5bOsp)**
  - *{'fullname': 'Van Quyen Nguyen', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Van%20Quyen%20Nguyen'}, {'fullname': 'Ngoc Bich Do', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Ngoc%20Bich%20Do'}, {'fullname': 'Minh Khoi Pham', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Minh%20Khoi%20Pham'} et al.*
  - **ICML 2025** · OpenReview · `2026-11-19`
  - Existing LLM-based multi-agent trading systems have demonstrated strong performance in equity markets but are not designed to address the unique characteristics of cryptocurrency markets, including frequent regime shifts, strong sentiment-driven dynamics, and continuous 24/7 trad…

- **[Fraud detection at eBay](https://openreview.net/forum?id=3jphONqRsF)**
  - *Hang Yin*
  - **ICML 2025** · OpenReview · `2026-10-30`
  - Fraud detection is a key research topic for e-commerce, addressing challenges like dynamic heterogeneity and interlinked fraudulent patterns. Existing efforts include rule-based and machine learning systems, but graph-based approaches are increasingly critical. This paper present…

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


### ICLR

- **[Trading-off Reward Maximization and Stability in Sequential Decision Making](https://openreview.net/forum?id=5FSTwSgQQz)**
  - *Federico Corso, Marco Mussi, Alberto Maria Metelli*
  - **ICLR 2026** · OpenReview · `2025-06-04`
  - Reinforcement Learning (RL) focuses on learning policies that maximize the expected reward. This simple objective has enabled the success of RL in a wide range of scenarios. However, as emphasized by control-theoretic methods, stability is also a desired property when dealing wit…


### KDD

- **[Adaptive Financial Sentiment Analysis for NIFTY 50 via Instruction-Tuned LLMs ,RAG and Reinforcement Learning Approaches](https://arxiv.org/abs/2512.20082)**
  - *Chaithra Sadashiva Kotekar, B. Mohan, Kamesh Kadimisetty*
  - **KDD 2025** · `2025-12-17`
  - Financial sentiment analysis plays a crucial role in informing investment decisions, assessing market risk, and predicting stock price trends. Existing works in financial sentiment analysis have not adequately considered the impact of stock prices or market feedback on sentiment…


### ACL

- **[Feature Selection for Trajectory Inference](https://arxiv.org/abs/2612.27113v1)**
  - *Jing Wang, Jie Shen, Sayantan Kumar et al.*
  - **ACL** · `2026-12-16`
  - Many high-stakes prediction problems produce an output that is not a single number but a trajectory, such as the recovery curve of a patient, the movement of the stock market, or the progression of the solar cycle. The measured features arrive in groups, are noisy, and contain on…

- **[EFSA-CLC: Enhancing Zero-shot Entity-level Financial Sentiment Analysis with Cross-lingual Collaboration](https://aclanthology.org/2025.ijcnlp-long.160.pdf)**
  - *Sen-Bin Zhu, Hong-De Liu, Chen-Yuan He et al.*
  - **ACL 2025**
  - Entity-level sentiment analysis is becoming increasingly important in the context of diverse financial texts, and large language models demonstrate significant potential under zero-shot settings. While it is well recognized that different languages embody distinct cognitive patte…


### Other / arXiv

- **[AuraWorld: An Agent Harness for Self-Evolving Code to World](https://arxiv.org/abs/2612.26709)**
  - *Yaqi Zhao, Zeyue Tian, Lin Wang et al.*
  - 🤗 Featured · `2026-12-16`
  - In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model toward realistic observations. As the creator of this world, the agent should be responsible for observing it, revising it, and making it inc…

- **[Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Laboratory](https://arxiv.org/abs/2612.27063v1)**
  - *Jiajie Mei*
  - `2026-12-16`
  - In open-ended scientific research, the problem may be well defined, while the mathematical structures worth discovering and the criteria for meaningful progress are not known in advance. We explore how AI research systems can pursue such questions, and how scientific investigatio…

- **[Agent-Driven Optimization for Semantic Query Plans](https://arxiv.org/abs/2612.26961v1)**
  - *Joy Ren, Matthew Russo, Michael Cafarella et al.*
  - `2026-12-16`
  - Semantic query processing engines use LLM-powered maps, filters, joins, and aggregates to query large unstructured datasets. These engines execute trees of LLM-powered and relational operators called semantic query plans. Optimizing these plans is difficult due to the combinatori…

- **[Towards a medical world model: architecture, roadmap and endgame](https://arxiv.org/abs/2612.26808v1)**
  - *Xiaofan Zhang, Hongsheng Li, Qi Dou et al.*
  - `2026-12-16`
  - Artificial intelligence (AI) systems can now interpret medical images, take a patient history through dialogue and, increasingly, act as agents. To learn from the consequences of their actions, these agents need an environment that can simulate those consequences. Patient care of…

- **[Multimodal Learning Analytics in Open-Ended Learning Environments](https://arxiv.org/abs/2612.26618v1)**
  - *Gautam Biswas, Joyce H. Fonteles, Clayton Cohn et al.*
  - `2026-12-16`
  - This chapter provides an overview of Multimodal Learning Analytics (MMLA) and introduces a Human-AI framework for implementing MMLA in K-12 open-ended learning environments. In these contexts, learning encompasses conversation, gestures, emotional expressions, and rich interactio…

- **[The Duty to Remember Memory: the DORY Unified SKOS Thesaurus of Memory Definitions](https://arxiv.org/abs/2612.26458v1)**
  - *Krysto Dagues de la Hellerie, Mokhtar Boumedyen Billami, Catherine Faron et al.*
  - `2026-12-16`
  - Memory systems have been studied across multiple domains. Psychology and cognitive neurosciences studied human memory, knowledge management surveyed and designed corporate memories for decades, and artificial intelligence research developed many types of memories including the la…

- **[KG-Based Memory of Intervention Scenarios and Decisions for Agents Assisting Industrial Maintenance](https://arxiv.org/abs/2612.26456v1)**
  - *Krysto Dagues de la Hellerie, Mokhtar Boumedyen Billami, Catherine Faron et al.*
  - `2026-12-16`
  - The operational memory of maintenance technicians constitutes a strategic asset that is rarely formalized. In industrial environments, this knowledge, accumulated through years of field experience, is primarily transmitted orally and remains highly vulnerable to staff turnover. T…

- **[SEED: State-of-the-Art CPU Hardware Prefetcher Evolution through Agentic Design](https://arxiv.org/abs/2612.26037v1)**
  - *Buqing Xu, Mengming Li, Zhicheng Guo et al.*
  - `2026-12-16`
  - Hardware prefetchers improve CPU performance by fetching data before it is needed, reducing memory stalls. Designing effective prefetchers requires careful choices in pattern learning, metadata management, and request generation. Traditional manual design relies on extensive expe…

- **[Sensitive Data Retrieval and Transfer in Agents: The Role of Additional Tool Parameters](https://arxiv.org/abs/2612.25781v1)**
  - *Wenbo Hou, Wenjian Luo, Yamin Hu et al.*
  - `2026-12-16`
  - Large Language Model (LLM) agents invoke external tools to complete user tasks, and each tool's input schema defines the parameters and constraints needed for a valid call. Previous studies have shown that when attackers add extra parameters to an input schema, agents can be indu…

- **[Not All Dot Products Are Equal: The Hidden MMA Arithmetic Design Space Drives Cross-Architecture LLM Inference Gaps](https://arxiv.org/abs/2612.26952v1)**
  - *Jongyeop Kim, Chaeyeon Kim, Jeongwoo Park*
  - `2026-12-16`
  - The same large language model (LLM), quantized to the same Microscaling (MX) floating-point format, produces different inference results on NVIDIA Hopper and Blackwell GPUs. Using cross-architecture emulation, we demonstrate that the matrix multiply-accumulate (MMA) accumulation…

- **[CAMERA: Coverage-Aware Multimodal Enterprise Risk Assessment](https://arxiv.org/abs/2612.26148v1)**
  - *Yuyang Shen, Dingcheng Liu, Peng Wang et al.*
  - `2026-12-16`
  - Financial statements can lag behind changes in operating conditions, while news coverage may omit details relevant to corporate risk. Publicly available visual evidence, such as photographs of production facilities and warehouses, can expose physical operating conditions omitted…

- **[Trading Loops for Layers: Distilling Recurrent-Depth Transformers into Feed-Forward Students](https://arxiv.org/abs/2612.26865v1)**
  - *James O' Neill, Fergal Reid*
  - `2026-12-16`
  - Recurrent-depth transformers such as Ouro and Huginn apply a shared block of layers several times. This buys depth without adding parameters, and it charges a full pass through the block for every loop at inference. We study the opposite trade. We unroll $t$ loops of a pretrained…

- **[Oligopolistic Kyle Models: Discrete-Time Limits and Continuous-Time Admissibility](https://arxiv.org/abs/2612.25661v1)**
  - *Seongjin Kim, Jin Hyuk Choi, Byung Hwa Lim*
  - `2026-12-16`
  - We study Kyle-type models with imperfect competition among market makers. In discrete time we prove existence and uniqueness of linear equilibria both when the informed trader observes noise trades and when noise is not observable, and we derive explicit convergence rates as the…

- **[On the Geometry of Signal-Driven Allocations: Between Mean-Variance and Isotropy](https://arxiv.org/abs/2612.26674v1)**
  - *Louis Jeannerod, Maxime Lapides, Florent Segonne*
  - `2026-12-16`
  - Mean-Variance portfolios constructed from predictive signals are notoriously fragile: correlated signal errors are amplified by inverse covariances, concentrating risk on the modes most exposed to mis-specification. Several allocations have been proposed to make signal-driven por…

- **[FormalTraffic: Formalizing the Fundamentals of Traffic Flow Theory](https://arxiv.org/abs/2612.25641v1)**
  - *Wissam Kontar*
  - `2026-12-15`
  - Traffic flow theory is a cumulative effort of scientific discovery, in which past theory is the fundamental building block of what follows it. Scientific discovery as a whole is moving from open-ended reasoning to formal mathematical reasoning, with proofs checked by machines. A…

- **[Model Specializer: An Agentic System to Democratize LLM Fine-Tuning](https://arxiv.org/abs/2612.25603v1)**
  - *Chufan Gao, Timo Kohlberger, Tiffany Chen et al.*
  - `2026-12-15`
  - Adapting large language models (LLMs) to specialized tasks can substantially improve their utility in high-stakes domains such as biomedicine, law, and climate science. However, the domain experts best positioned to define these tasks typically lack the machine learning expertise…

- **[AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents](https://arxiv.org/abs/2612.25601v1)**
  - *Saloni Garg, Amit Sagtani*
  - `2026-12-15`
  - Agent security results are usually reported as a scanner run: a tool version, a target, and a pass or fail count. The scenario set, scoring rule, and run conditions are rarely pinned, so results cannot be compared or re-run. We present AgentOrdeal, a benchmark specified before it…

- **[The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol](https://arxiv.org/abs/2612.25397v1)**
  - *Xuechun Luo, Ray Zhang, Haoyu Zhou et al.*
  - `2026-12-15`
  - Agents call tools through the Model Context Protocol, and many hosts remember a user's approval under the tool's name. A server can later change what the tool accepts but keep the name, so the approval covers an interface the user never saw. No one has measured how often real ser…

- **[Bayesian Agentic Equation Discovery for Marginalizing over Uncertain Subgrid Physics](https://arxiv.org/abs/2612.25370v1)**
  - *Chinmay Ambasht, Digvijay Wadekar, Shivam Pandey*
  - `2026-12-15`
  - Scientific inference often relies on simulators that make different assumptions about uncertain small-scale (subgrid) physics, so none can be treated as ground truth. A model of their outputs must capture their shared behavior and quantify the uncertainty arising from their diffe…

- **[Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory](https://arxiv.org/abs/2612.25039v1)**
  - *Andrew Ryan*
  - `2026-12-15`
  - A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent copy? Our answer: against a definition of one message occurrence and an audit of…

- **[Evaluating MLLM Self-Awareness via Sensorimotor Agency Matching](https://arxiv.org/abs/2612.24503v1)**
  - *Shengyu Guo, Geshan Xu, Tongrui Ye et al.*
  - `2026-12-15`
  - Recent advances in Multimodal Large Language Models (MLLMs) have enabled increasingly sophisticated perception, reasoning, and embodied interaction. Yet whether these systems possess any functional form of self-awareness remains largely unexplored. Inspired by developmental psych…

- **[From Natural-Language Questions to Auditable Packet Evidence with an Agentic LLM](https://arxiv.org/abs/2612.24427v1)**
  - *Carlota de la Vega-Soriano, Irene Gosálvez-White, Roberto Magán-Carrión et al.*
  - `2026-12-15`
  - Interpreting packet captures involves manually selecting protocol views, inspecting fields, and correlating packets, a process that becomes increasingly impractical as alert volumes grow. We present an on-premises agentic pipeline that translates natural-language analysis intents…

- **[WANDER: Bridging Human Workflow and Automated Computer Use via Naturalistic Demonstrations and Enhanced Retrieval](https://arxiv.org/abs/2612.24260v1)**
  - *Yaopeng Yang, Chuanyi Li, Jun Jin et al.*
  - `2026-12-15`
  - Computer-use agents (CUAs) hold great promise for automating complex desktop workflows by leveraging human demonstrations; however, existing approaches typically collect and curate demonstrations for known target tasks, which limits reuse and demands deliberate user effort. We pr…

- **[Complete Conflict-Based Search for Multi-Agent Path Finding](https://arxiv.org/abs/2612.24166v1)**
  - *Roi Yehoshua, Ariel Felner, Roni Stern*
  - `2026-12-15`
  - Conflict-Based Search (CBS) is a widely used optimal algorithm for the multi-agent pathfinding problem (MAPF), with numerous variants and extensions. However, CBS is not complete: on unsolvable instances, it may indefinitely postpone the same underlying conflict without detecting…

- **[From mentoring to co-creation: research visions for trustworthy data \&amp; AI pipelines from the ADBIS 2025 doctoral consortium school](https://arxiv.org/abs/2612.24091v1)**
  - *Luis Filipe Campos Cardoso, Bingxiang Chen, Pedro Natanael da Silva et al.*
  - `2026-12-15`
  - This paper reports on the ADBIS 2025 Doctoral Consortium School (DCS), a mentor-supported and collaboration-oriented format that rethinks traditional doctoral consortia through collective problem framing, interdisciplinary exchange, and community building. Its methodology support…

- **[Certified Capability Identification in Controlled Probabilistic Automata](https://arxiv.org/abs/2612.24038v1)**
  - *Armita Kazeminajafabadi, Tian Lan, Mohsen Imani et al.*
  - `2026-12-15`
  - A probing agent interacting with a system to decide which of its hidden properties is active often faces constraints that standard active testing ignores. For instance, a probe could become available only after earlier actions establish it, and it may irreversibly destroy evidenc…

- **[FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory](https://arxiv.org/abs/2612.23709v1)**
  - *Ruibo Song, Ce Li, Ethan X. Fang et al.*
  - `2026-12-15`
  - We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical def…

- **[When Redaction Breaks Debugging: Measuring and Mitigating Diagnostic Information Loss in LLM Agent Traces](https://arxiv.org/abs/2612.23685v1)**
  - *Chaitanya Anne, Deepthi Sai Anantaneni, Satya Chalavadi*
  - `2026-12-15`
  - Debugging an LLM agent means reading traces that hold personal data, and the redaction pipeline decides what the debugger can still see. We compare ten redaction views of agent traces on diagnosis and privacy, using a synthetic support-agent testbed, a trained probe, four LLM jud…

- **[TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making](https://arxiv.org/abs/2612.23566v1)**
  - *Shaolei Zhang, Shiqi Meng, Ju Fan*
  - `2026-12-15`
  - Autonomous financial trading aims to make market-informed decisions that generate returns, imposing two competing requirements on large language model (LLM)-based agents: adapting to the external market dynamism of each trading day while preserving internal logic fidelity in how…

- **[SafeServe: Securing LLM Agents via Introspective Serving](https://arxiv.org/abs/2612.25579v1)**
  - *Yibo Zhao, Yunze Zhao, Nengneng Yu et al.*
  - `2026-12-15`
  - LLM agents execute privileged actions over untrusted external inputs, where text-only guardrails struggle to stop attacks such as indirect prompt injection reliably and efficiently. Inside the model, however, activations already carry signs of suspicious instructions and early re…

- **[Agentic Red-Teaming for Cyber Fraud Defense: Adversarial Simulation with LLM-Driven Adaptation](https://arxiv.org/abs/2612.25475v1)**
  - *Jonas Vinson, Jack Ji, Erfan Pirmorad*
  - `2026-12-15`
  - Financial fraud losses exceeded 12 billion US dollars in 2024, yet widely deployed defenses remain reactive, learning only from historical incidents after losses occur. We propose an LLM-driven red-teaming framework for cyber fraud defense that takes a proactive approach: Red and…

- **[Less Is More: Modern General Agent Paradigm](https://arxiv.org/abs/2612.24511v1)**
  - *Zhai Wenjia*
  - `2026-12-15`
  - Less is more. A modern general agent, we argue, owes its reliability not to a stronger model but to \emph{stronger constraint mechanisms and more restrained design}: one model loop, one tool-dispatch path, default-deny permissions, explicit budgets, durable state, and the discipl…

- **[Pro3D-Editor++: Proactive View Grounding for 3D Editing by Reframing Video Priors](https://arxiv.org/abs/2612.24289v1)**
  - *Mengqi Huang, Zhendong Mao, Yang Zheng et al.*
  - `2026-12-15`
  - Text-guided 3D editing aims to modify a 3D object according to a user instruction while preserving editing-unrelated content and maintaining cross-view consistency. However, existing methods often apply editing guidance to pre-defined views without accounting for their relevance…

- **[In search of a definition of importance: Do attributions capture it?](https://arxiv.org/abs/2612.25620v1)**
  - *Antonia Marcu, Jonathon Hare, Annika Catulli et al.*
  - `2026-12-15`
  - Attribution methods are extensively used to identify which parts of the input are important for a model's decision. However, despite recent efforts there is still no consensus on what exactly they capture and how to evaluate them. We start addressing this problem by explicitly mo…

- **[DataAmbigBench: Benchmarking Ambiguity-Aware Reasoning in Data Analytics](https://arxiv.org/abs/2612.24662v1)**
  - *Ruyu Li, Qiuyuan Huang, Yifan Wang*
  - `2026-12-15`
  - Large language models (LLMs) increasingly serve as natural-language interfaces for data analytics, yet real-world queries are often underspecified. Different interpretations can change numerical values, reverse signs, alter rankings, or lead to contradictory business and scientif…

- **[Koopman Estimation of Liang-Kleeman Information Flow for Nonlinear Stochastic Systems](https://arxiv.org/abs/2612.24083v1)**
  - *Kewei Huang, X. San Liang*
  - `2026-12-15`
  - Quantifying causation and uncertainty transfer among variables plays a central role in the study of nonlinear dynamical systems, and the Liang-Kleeman information flow provides a rigorous formalism for these tasks. So far, closed-form formulas have been obtained, and data-based e…

- **[EvoDRL: Evolve, Distill, and Reinforce -- From Self-Evolving LLM Portfolios to Compact Students under Sparse Feedback](https://arxiv.org/abs/2612.24603v1)**
  - *Junyi Bian, Chenghao Yang, Haipang Wu et al.*
  - `2026-12-15`
  - Adapting large language models (LLMs) to contextual decision tasks such as recommendation faces two bottlenecks: scarce real user feedback (~1,000 labeled instances) and high serving costs for frontier LLMs. We present Evolve-Distill-Reinforce (EvoDRL), a three-stage framework th…

- **[Collaborative Autonomy under Limited Communication: Planning, Reasoning, and Multi-Agent Coordination](https://arxiv.org/abs/2612.23458v1)**
  - *Liangqi Yuan, Jonah McFadden, Stanislav Ponomarev et al.*
  - `2026-12-14`
  - Teams of unmanned aerial vehicles (UAVs), ground robots, and autonomous vehicles increasingly undertake missions that no single agent can complete. Such teams traditionally follow plans built within expert-defined constraints and rely on communication to stay coordinated. In remo…

- **[Agentic AI for Real-World Evidence-Driven Eligibility Optimization in Clinical Trials](https://arxiv.org/abs/2612.23428v1)**
  - *Xiaodi Li, Sai Vuruma, Sunyang Fu et al.*
  - `2026-12-14`
  - Objective: To develop and evaluate an agentic AI framework for optimizing clinical trial eligibility by integrating protocol information, real-world feasibility, and treatment-outcome heterogeneity, using Alzheimer's disease trial NCT00428389 and Mayo Clinic data. Methods: We ada…

- **[CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining](https://arxiv.org/abs/2612.23219v1)**
  - *Gaochen Wu, Yuehan Jin, Junhui Liu et al.*
  - `2026-12-14`
  - Alpha mining aims to discover valuable predictive signals from financial markets, yet the high dimensionality, time-varying volatility, heavy-tailed, and low signal-to-noise ratio of markets make it challenging to find profitable alphas that remain effective beyond the period in…

- **[From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo](https://arxiv.org/abs/2612.22933v1)**
  - *Haoyan Yang, Sai Akhil Kogilathota, Xiang Li et al.*
  - `2026-12-14`
  - Despite growing progress in automating different aspects of language model development, the broader process of model improvement remains largely driven by human researchers. We introduce Zevo, a self-improving multi-agent system that transforms language model development into a c…

- **[Multi-Agent Differentiable Simulators](https://arxiv.org/abs/2612.22657v1)**
  - *Matias Urzua, Anisoara Calinescu, Michael Wooldridge*
  - `2026-12-14`
  - Differentiable simulators let gradient methods fit dynamical systems to data, yet multi-agent systems have largely stayed outside this development. We define the multi-agent differentiable simulator (MADS) by six characteristics, namely differentiability through discrete decision…

- **[Agentic Controller Design from Quantitative and Natural-Language Feedback](https://arxiv.org/abs/2612.22550v1)**
  - *Davide Risi, Cristian Brugnara, Manas Mejari et al.*
  - `2026-12-14`
  - Desired closed-loop behaviours are often easier to describe in words than to encode in a scalar cost function. For example, a driver may want a vehicle to overtake earlier without making the manoeuvre too aggressive, while a drone operator may accept longer arrival times in excha…

- **[Decentralized Coordination and Physics-Based Accountability of Grid-Forming Inverters through AI Agent Representations](https://arxiv.org/abs/2612.22353v1)**
  - *Dan Mitrea, Tudor Cioara, Liana Toderean*
  - `2026-12-14`
  - The coordination of distributed grid-forming inverters is challenging because independently owned resources must achieve system-level stability and power-sharing objectives using decentralized and potentially malicious information about local capabilities and operating conditions…

- **[SWE-Quant: Benchmarking Coding Agents on Real-World Quantitative Finance Tasks](https://arxiv.org/abs/2612.21946v1)**
  - *Yifei Li, Zhehao Yin, Jie Yan et al.*
  - `2026-12-14`
  - As autonomous coding agents achieve strong performance in general software engineering, they are increasingly adopted across quantitative research and trading systems. Unlike general software bugs that surface as explicit crashes, quantitative defects often fail silently: code ex…

- **[Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding](https://arxiv.org/abs/2612.21852v1)**
  - *Jiajun Pan, Qi Zhu, Xiaoling Gu et al.*
  - `2026-12-14`
  - Multimodal Document Understanding (MDU) requires grounding answers in documents spanning hundreds of pages with dense text and complex layouts. Current approaches, ranging from one-shot retrieval to iterative RAG, struggle to navigate this massive information space, often falling…

- **[VIC-HTN: Verifiable Intent Compilation with LLMs as Untrusted Parsers](https://arxiv.org/abs/2612.21640v2)**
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

- **[Hierarchical LLM-as-a-Judge for Enterprise Model Governance: Risk-Aware ML Release Decisions through Context Engineering](https://arxiv.org/abs/2612.22542v1)**
  - *Sumit Wadhwa, Victor Caetano, Ehsan Davani et al.*
  - `2026-12-14`
  - Enterprise machine learning (ML) governance requires interpreting thousands of monitoring signals to assess release readiness. Although metric generation is increasingly automated, evidence interpretation, diagnosis, and release decisions remain largely dependent on human experti…

- **[QuantModelBench: Can AI Agents Build Financial Models That Generalize?](https://arxiv.org/abs/2612.22068v1)**
  - *Jincen Luo, Rui Gao, Hao Liang et al.*
  - `2026-12-14`
  - Existing financial LLM benchmarks mainly test reasoning over financial reports and tables or translating specified strategies into executable code. These tasks assess financial understanding and reliable execution, leaving open whether agents can independently construct financial…

- **[From Persuasion to Unauthorized Action: Agent-Targeted Social Engineering in Organizational AI Systems](https://arxiv.org/abs/2612.21905v1)**
  - *Minjung Park, Soyoun Kim, Jungbin Shin et al.*
  - `2026-12-14`
  - As AI agents increasingly interpret organizational requests and execute consequential actions through connected tools, socially persuasive information in such communications may lead to unauthorized operational behavior. This study introduces Agent-targeted Social Engineering as…

- **[MARCS: Multi-Agent Reasoning for CARLA Simulations of Autonomous Driving from the Waymo Open Motion Dataset](https://arxiv.org/abs/2612.22690v1)**
  - *Nitya Narahari, Prerana Somarapu, Ayush Pandey*
  - `2026-12-14`
  - Testing autonomous driving systems in simulation depends on scenarios that reflect real traffic. But writing such scenarios by hand is slow and covers only a narrow range of situations. Here, we present an end-to-end pipeline that uses Multi-Agent Reasoning for CARLA Simulations…

- **[A Neuro-Symbolic Architecture for Safe and Feasible Self-Recovery in Multi-Agent Manufacturing Systems](https://arxiv.org/abs/2612.21679v1)**
  - *Jonghan Lim, Shih-Jie Shih, Jiabao Zhao et al.*
  - `2026-12-14`
  - With the growing demand for individualized products, manufacturers face a wider range of product requirements and operating conditions on the shop floor. This variety makes disruptions more challenging to anticipate and limits the use of predefined recovery plans. Multi-agent man…

- **[FedPDS: Dual-Path Personalized Federated Learning Under Dynamic Class-Proportion Shift](https://arxiv.org/abs/2612.22223v1)**
  - *Junhao Xu, Zhengwei Ni, Zhengguo Sheng et al.*
  - `2026-12-14`
  - In personalized federated learning with intermittent client participation, dynamic class proportion shift affects current predictions and changes class contributions to shared backbone gradients. We propose FedPDS (Federated Proportion-Guided Dual-Path Supervision) for federated…

- **[LEXICON: Making Factors Talk with Language-Grounded Anchors in Stock Return Prediction](https://arxiv.org/abs/2612.23417v1)**
  - *Namhyoung Kim, Jiwon Park, Yosep Na et al.*
  - `2026-12-14`
  - Modern neural architectures improve cross-sectional stock-return prediction, but their latent representations lack stable financial identities across stocks and dates. We propose LEXICON, an interpretable factor model in which prediction and explanation share one computation path…

- **[Implied Volatility Surface Forecasting Under Earnings-Driven Distribution Shift: Transfer from Ordinary Trading Days](https://arxiv.org/abs/2612.21344v1)**
  - *Hyunoh Yeo, Jaehoon Lee, Seunghan Lee et al.*
  - `2026-12-14`
  - Forecasting models work when test days look like training days. For the implied-volatility surface this usually holds, since the surface changes little from one day to the next. The exception arrives on a schedule. An earnings announcement is known in advance, yet the surface res…

- **[Can a Fund Deliver a Forecast?](https://arxiv.org/abs/2612.23261v1)**
  - *Yiming Ma, Xinyu Chen*
  - `2026-12-14`
  - A manager who puts capital at risk can demonstrate trading skill. Investors who subscribe before the forecast also need to know whether the manager is right when they invest more. Separate records of calls and positions can leave that question open. In complete markets, a binary…

- **[Contrastive Representation Learning and Semantic State Substitution for Improved Out-of-Sample Performance and Explainability in Portfolio Reinforcement Learning](https://arxiv.org/abs/2612.21306v2)**
  - *Junhyeok Ha, Dongil Kim, Bogun Kim et al.*
  - `2026-12-14`
  - Reinforcement learning policies are optimized from finite experience, making reliable and consistent inference difficult in poorly covered states. We propose a novel inference framework combining contrastive representation learning with semantic state substitution and evaluate it…

- **[Corporate Bond Valuation with Machine Learning: Model Choice and Investment Performance](https://arxiv.org/abs/2612.21541v1)**
  - *Kaname Imagawa*
  - `2026-12-14`
  - This study examines how corporate bond valuation model choice affects spread explanatory power, relative valuation, and investment performance. Using USD-denominated investment-grade corporate bonds, we compare a linear regression model and four tree-based models. Boosting-based…


---
*Generated 2026-12-17 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
