# Daily Paper Digest — 2026-12-23 (Wednesday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**519 unique papers** (651 topic-entries — cross-topic papers counted once per category)

---

## Agent  (388)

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

- **[ARTE: Agentic Refinement through Trade Execution for High-Frequency Trading Strategy Discovery](https://openreview.net/forum?id=VisvXioWmG)**
  - **ICML 2025** · OpenReview · `2026-10-12`
  - Existing LLM-based trading strategy development primarily uses aggregated price and volume data, which omit within-interval event order and displayed order book changes. Tick-level trade and quote observations preserve this information, but their scale makes the full history impr…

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


### ICLR

- **[Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](https://arxiv.org/abs/2612.37726v1)**
  - *Mona Schirmer, Edward Eichhorn, Metod Jazbec et al.*
  - **ICLR** · `2026-12-22`
  - LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs already shape the choices of human researchers? We extract the research idea (proble…


### ACL

- **[How Much of Agent-Benchmark Progress Is Certifiable?](https://arxiv.org/abs/2612.36344v1)**
  - *Ayan Chatterjee*
  - **ACL** · `2026-12-22`
  - Agent benchmarks are used both to build systems and to report them, so a reported gain is a gain after selection. We charge selection in bits and ask which claims survive. A benchmark score can support two claims: that a system does better on new tasks from the benchmark's own en…

- **[FLEX: Online Polygon Exploration on Grids via Flow Matching](https://arxiv.org/abs/2612.36295v1)**
  - *Piyush Kumar, Volkan Isler*
  - **ACL** · `2026-12-22`
  - The Watchman Route Problem (WRP) asks for the shortest path from which an agent can observe every location in a given environment. In the online version of the problem, the map is unknown in advance. The agent must explore while deciding where to move next from what it has seen s…

- **[Agentic Optimization for Hardware-Aware Large Language Model Compression](https://arxiv.org/abs/2612.36110v1)**
  - *Yingbing Huang, Tharun Adithya Srikrishnan, Steven K. Reinhardt et al.*
  - **ACL** · `2026-12-22`
  - Large language model (LLM) compression policies can combine weight quantization, low-rank key-value (KV) representations, and sparse attention. These choices affect both model quality and inference efficiency, with trade-offs that vary across models, workloads, and deployment obj…

- **[Auditable Metric-Blind 3D Program Repair: Evaluator Leakage and Abstention Fragility under Group-Relative RL](https://arxiv.org/abs/2612.36324v1)**
  - *Zezheng Qin*
  - **ACL** · `2026-12-22`
  - In an archived oracle harness, all 254 supervised and reinforcement-learning artifacts exposed reference metric fields in tool observations. An Auditable Metric-Blind protocol limits a 4.5B vision-language policy to target/candidate renders, GeoFunc code, and self-contained diagn…

- **[Reactive Control for Discrete Action Vision-Language Navigation: Bridging CoT-VLN Planners and Safe Execution](https://arxiv.org/abs/2612.35640v1)**
  - *Lakmina Gamage, Vishwani Geeganage, B. H. Sudantha et al.*
  - **ACL** · `2026-12-21`
  - Discrete vision-language navigation systems face a critical planning-execution gap as planners predict action chunks while agents execute commands step-by-step, unable to respond to obstacles appearing during execution. This problem is amplified in modern Chain-of-Thought Vision-…

- **[Testing the Test Oracles of Enterprise Agents: An Execution-Grounded Audit of EnterpriseOps-Gym](https://arxiv.org/abs/2612.35219v1)**
  - *Jhih-ci Chao, Win Moe, Aung San Khaing*
  - **ACL** · `2026-12-21`
  - Do the SQL checks in EnterpriseOps-Gym capture what enterprise users ask agents to do, and how do errors in those checks affect reported scores? We investigate all 649 public tasks through mechanical screening, human execution and review of recorded traces. We find contradictory…

- **[ARBB: A Tool for Agentic Black-Box Testing of REST APIs with Metamorphic Oracles](https://arxiv.org/abs/2612.35107v1)**
  - *Shehroz Khan, Ashir Kulshreshtha, Tanwir Ahmad et al.*
  - **ACL** · `2026-12-21`
  - ARBB (Agentic Rest Black Box) is an automated black-box testing tool for REST APIs. It derives tests from the OpenAPI specification and aims to maximize API operation coverage and fault detection. It employs LLM-based agents and reward-driven test generation to explore API behavi…

- **[ORACLE: Offline Reinforcement Learning for Agentic RAG with Cost-Aware Lyapunov Control in Education](https://arxiv.org/abs/2612.34804v1)**
  - *Hyojun Ahn, Emily Jimin Roh, Hyowoon Seo et al.*
  - **ACL** · `2026-12-21`
  - Operators of agentic retrieval-augmented generation (RAG) tutors need to set an average serving-cost target per query, yet reinforcement-learning controllers for agentic RAG take no such target. We introduce ORACLE (Offline RL for Agentic RAG with Cost-aware Lyapunov control in E…

- **[DRL-Powered OpenCAPWAP for Self-Healing SDWN Coverage](https://arxiv.org/abs/2612.34461v1)**
  - *Deepali Bhanushali, Aakansha Nagwani, Sri Krishna Aditya Mopidevi*
  - **ACL** · `2026-12-21`
  - High-density Wireless Local Area Networks (WLANs) frequently suffer from localized ``blind spots'' or coverage holes caused by dynamic environmental interference, physical obstacles, and unpredictable client mobility patterns. Traditional wireless Access Controllers (ACs) relying…

- **[TRIPWIRE: Risk-Calibrated Commitment for Tool-Using Agents](https://arxiv.org/abs/2612.33776v1)**
  - *Zhengtao Yao, Qishi Zhan, Liang He et al.*
  - **ACL** · `2026-12-21`
  - Tool-using agents do more than make predictions: their actions modify external state, so errors with similar likelihood can have sharply different consequences. Existing selective-execution strategies largely rely on model uncertainty or coarse action categories, yet uncertainty…

- **[MARGENT: Measuring the Marginal Value of Delegation in Agentic Systems](https://arxiv.org/abs/2612.33775v1)**
  - *Yuning Yang, Jingxuan Li, Yizhou Zhao et al.*
  - **ACL** · `2026-12-21`
  - Agentic systems increasingly rely on specialized agents to improve reasoning, but each additional interaction consumes computation and may leave an answer unchanged or even corrupt a correct one. Existing systems often follow fixed interaction patterns or select calls using query…

- **[One Agent Short of Truthful: Near-Optimal Multi-Minded Combinatorial Auctions Beyond VCG](https://arxiv.org/abs/2612.35962v1)**
  - *Latif Eliaz, Rica Gonen*
  - **ACL** · `2026-12-21`
  - For multi-minded combinatorial auctions, polynomial-time algorithms achieve an $O(\sqrt m)$-approximation, optimal up to $m^η$ unless NP = ZPP. Deterministic truthful mechanisms lag behind, and the obstacle is structural: every known polynomial one with ratio bounded in $n$ and $…


### Other / arXiv

- **[WorkX: A Privacy-first and Cost-efficient AI Assistant](https://arxiv.org/abs/2612.36899)**
  - *DreamX Team, Yong Wang, Xiangxiang Chu et al.*
  - 🤗 Featured · `2026-12-22`
  - As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex, long-horizo…

- **[AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](https://arxiv.org/abs/2612.37602)**
  - *Wangyu Feng, Ziyu Chen, Zheyuan Yang et al.*
  - 🤗 Featured · `2026-12-22`
  - We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with t…

- **[Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation](https://arxiv.org/abs/2612.36522)**
  - *Linhao Zhong, Huanyi Zheng, Liyang Li et al.*
  - 🤗 Featured · `2026-12-22`
  - On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-policy distillation (MOPD) consolidates domain-specialized teachers into one student. However, academic research lags behind industria…

- **[RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents](https://arxiv.org/abs/2612.37516)**
  - *Xingwu Zhang, Jingyi Zhang, Yuxi Wei et al.*
  - 🤗 Featured · `2026-12-22`

- **[Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction](https://arxiv.org/abs/2612.37736)**
  - *Robin Courant, Vicky Kalogeiton, Iasonas Kokkinos*
  - 🤗 Featured · `2026-12-22`

- **[VAgentX: Unifying Video Agent Capabilities and Evaluation](https://arxiv.org/abs/2612.37373)**
  - *Yuxi Chen, Yingrui Wang, Yan Zhang et al.*
  - 🤗 Featured · `2026-12-22`

- **[MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593)**
  - *Chang Nie, Xiaoyu Liu, Yuhao Ji et al.*
  - 🤗 Featured · `2026-12-21`
  - Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4…

- **[Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots](https://arxiv.org/abs/2612.35514)**
  - *Runpei Dong, Xialin He, Saurabh Gupta et al.*
  - 🤗 Featured · `2026-12-21`

- **[BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout](https://arxiv.org/abs/2612.35410)**
  - *Xintian Li, Zhishuai Zhang, Lu Jie*
  - 🤗 Featured · `2026-12-21`
  - Passing basic verification covering DRC, LVS, parasitic extraction, and post-layout SPICE simulation is the standard success criterion for LLM-generated analog IC layouts. Yet "verified" agent layouts can still fail or degrade severely under layout-dependent and reliability effec…

- **[RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory](https://arxiv.org/abs/2612.34253)**
  - *Seonho An, Min-Soo Kim*
  - 🤗 Featured · `2026-12-21`
  - Long-horizon LLM agents increasingly rely on external memory, yet scope-complete queries remain challenging because omitting evidence within a query-defined scope can change the valid answer. Existing approaches face a coverage--cost trade-off: full-scan retrieval avoids candidat…

- **[VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers](https://arxiv.org/abs/2612.34255)**
  - *Lai Wei, Yatai Li, Junhao Zhou et al.*
  - 🤗 Featured · `2026-12-21`
  - Visual generative models based on diffusion or flow matching produce high-fidelity images and videos by aligning prompts with visual content in learned latent spaces. These spaces are opaque: when generation or editing fails, the error is difficult to trace directly to its source…

- **[Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment](https://arxiv.org/abs/2612.34425)**
  - *Yifan Song, Zhicheng Yang, Yihong Luo et al.*
  - 🤗 Featured · `2026-12-21`
  - Memory-based search agents compress interaction histories into compact memories, limiting context growth during multi-turn search. However, useful evidence can be omitted or distorted during memory updates, so successful retrieval alone does not ensure that later turns can use it…

- **[Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution](https://arxiv.org/abs/2612.34997)**
  - *Yixuan Tang, Yi Yang*
  - 🤗 Featured · `2026-12-21`
  - Retrieved passages are relevant to a query when they provide the information needed to answer it. Existing training-free LLM rerankers estimate this relevance from query-key (QK) attention scores, assuming that passages receiving higher attention are more relevant. However, QK at…

- **[Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization](https://arxiv.org/abs/2612.33075)**
  - *Chenxu Zhang, Jianchao Tan, Jiayu Qin et al.*
  - 🤗 Featured · `2026-12-20`
  - Coding agents plateau in local optima during kernel optimization because successive edits tune around an unchanged hardware bottleneck. Recursive self-improvement asks whether execution experience can improve not only the target kernel, but also the optimizer guiding future searc…

- **[PostTrainBench-Pro: How Well Can AI Agents Post-Train Domain-Level Capabilities under Controlled Compute?](https://arxiv.org/abs/2612.33171)**
  - *Zhengxiang Cheng, Ruixuan Jia, Yuanning Feng et al.*
  - 🤗 Featured · `2026-12-20`
  - AI agents are increasingly used to post-train models, yet existing benchmarks optimize one benchmark per run, measure compute in wall-clock time, and detect contamination only after training. We introduce PostTrainBench-Pro, which evaluates whether agents can improve a model's ca…

- **[Generalization Beyond Coding: An Empirical Comparison of Coding Agents and Purpose-Built Agents](https://arxiv.org/abs/2612.33016)**
  - *Jiacheng Sang, Shicheng Liu, Marquita Ellis et al.*
  - 🤗 Featured · `2026-12-20`
  - Recent advances in large language models (LLMs) have enabled both general-purpose coding agents and highly specialized, purpose-built agents to tackle complex real-world tasks. This raises a key question: Are coding agents now advanced enough to render bespoke engineering obsolet…

- **[AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles](https://arxiv.org/abs/2612.30173)**
  - *Wei Wang, Xinchen Yu, Junchen Zhu et al.*
  - 🤗 Featured · `2026-12-18`

- **[AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning](https://arxiv.org/abs/2612.31345)**
  - *Rui Li, Zexin He, Chengkai Jin et al.*
  - 🤗 Featured · `2026-12-18`

- **[Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?](https://arxiv.org/abs/2612.31265)**
  - *Haizhou Shi, Srijan Bansal, Zeyu Liu et al.*
  - 🤗 Featured · `2026-12-18`

- **[THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules](https://arxiv.org/abs/2612.30616)**
  - *Jin Nakamura, Naoki Takahashi, Yoshihide Sawada et al.*
  - 🤗 Featured · `2026-12-18`

- **[Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](https://arxiv.org/abs/2612.37536)**
  - *Heng You, Jinyi Liu, Haoran Li et al.*
  - 🤗 · `2026-12-22`
  - Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We pr…

- **[StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents](https://arxiv.org/abs/2612.37232)**
  - *Ruotong Wang*
  - 🤗 · `2026-12-22`

- **[Language Models Weigh Reasons: Mechanistic Evidence of Moral Competence](https://arxiv.org/abs/2612.36859)**
  - *Pierre Beckmann, Matthieu Queloz, André Freitas*
  - 🤗 · `2026-12-22`
  - Language models increasingly face choices, as advisors and as agents. Are these choices grounded in moral competence, a responsiveness to what matters in the situation, or merely in surface-level statistical associations? We build a bank of over a thousand normative concepts, spa…

- **[Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent](https://arxiv.org/abs/2612.36607)**
  - *Qize Yu, Yue Chen, Hongming Chen et al.*
  - 🤗 · `2026-12-22`
  - Full-duplex interaction matters. It lets a computer-use agent (CUA) listen, perceive a live graphical user interface (GUI), and act without turn-locked waiting. OpenAI's recent release of Skydive demonstrated a major leap in desktop agency by uniting native voice interaction, liv…

- **[Make Room for the Text: Self-Evolving Agentic Text-Scene Co-Design for Informative Video Generation](https://arxiv.org/abs/2612.36434)**
  - *Zhenbang Du, Yang Jiao, Manan Biyani et al.*
  - 🤗 · `2026-12-22`

- **[ThinkVoice-Santral: A Turkish Call Center ASR Evaluation Set](https://arxiv.org/abs/2612.36347)**
  - *Bilal Emir Uçar, Mert Sefa Yavuz, Nur Hazal Çufalcı et al.*
  - 🤗 · `2026-12-22`
  - As voice agents and call center analytics become widespread, it is increasingly important to assess how automatic speech recognition (ASR) systems perform on customer calls. Widely used benchmarks are of limited value for this purpose: a system that achieves a low error rate on c…

- **[FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731v1)**
  - *Zhiyang Chen, Fan Long, Zhendong Su*
  - `2026-12-22`
  - LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises c…

- **[Arguing about Responsibility: Defeasible Responsibility Attribution in Probabilistic Multiagent Systems with Imperfect Information](https://arxiv.org/abs/2612.37674v1)**
  - *Chunyan Mu, Muhammad Najib, Nir Oren*
  - `2026-12-22`
  - Responsibility attribution in probabilistic multi-agent systems is not purely causal: two agents may contribute equally to an undesirable outcome, yet deserve different responsibility verdicts because they had different information. We study responsibility in concurrent stochasti…

- **[About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents](https://arxiv.org/abs/2612.37647v1)**
  - *Dimitri Staufer, Meira Gilbert, Mareike Lisker et al.*
  - `2026-12-22`
  - Interactions with conversational agents (CAs) built on large language models often reference people who did not submit the request and may not know the interaction took place. We call these people conversational third parties (CTPs). To enable the systematic study of how and why…

- **[Simulating Democratic Deliberation: Representing Pluralistic Preferences through Electoral Systems in Multi-Agent LLMs](https://arxiv.org/abs/2612.37618v1)**
  - *Ryan Faulkner, Stanisław Szufa, Dan Hoyer et al.*
  - `2026-12-22`
  - Citizens often hold diverse and conflicting viewpoints, which make faithful representation of plural interests a core challenge in multi-party democracies---and in pluralistic alignment for multi-agent LLMs, where it remains unclear which collective decision-making mechanisms bes…

- **[DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?](https://arxiv.org/abs/2612.37611v1)**
  - *Yuanyi Wang, Xuhuan Li, Pengkai Wang et al.*
  - `2026-12-22`
  - We introduce DeepSWE-Pro, a long-horizon software engineering benchmark that extends DeepSWE with more demanding repository-level tasks centered on interdependent requirements. It comprises 227 original tasks across 94 repositories and 22 programming languages. We study how codin…

- **[Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://arxiv.org/abs/2612.37610v1)**
  - *Geyi Fan, Yuji Wang, Yi Su et al.*
  - `2026-12-22`
  - When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic syst…

- **[AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](https://arxiv.org/abs/2612.37607v1)**
  - *Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen et al.*
  - `2026-12-22`
  - Multi-agent large language model (LLM) systems frequently process messages generated by other agents. When agents share a model, the sender's key-value (KV) cache can be transferred to avoid redundant prefilling, but the imported cache is context-dependent and may not match the r…

- **[Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570v1)**
  - *Shengda Fan, Zihao Tang, Shengze Huang et al.*
  - `2026-12-22`
  - Training long-horizon large language model (LLM) agents with outcome-based reinforcement learning poses a credit-assignment challenge. GRPO assigns the same trajectory-level advantage to all actions, despite their different contributions to task success. Through a policy-gradient…

- **[Possible or Permitted? How Stated Rules Shape What Language Models Count as Possible](https://arxiv.org/abs/2612.37566v1)**
  - *Xinjie Zhao*
  - `2026-12-22`
  - Whether an action counts as possible depends on which facts and norms the word is evaluated against, and ordinary questions leave this choice open. We ask which reading language models adopt by default. Minimal pairs fix a physically easy action and add a sentence that makes it u…

- **[Value Anchored Reinforcement Learning in Many-Agent Systems](https://arxiv.org/abs/2612.37546v1)**
  - *Bikramjit Banerjee, Madan K. C*
  - `2026-12-22`
  - Mean-field RL and its variants have served as a foundation for scalable learning in many-agent systems. We note this approach has built-in assumptions of homogeneity (in the agents' knowledge of the joint action space) and that agents are able to observe the mean-field distributi…

- **[A Goal-Driven Agentic AI Framework for Autonomous Partial Wave Analysis](https://arxiv.org/abs/2612.37520v1)**
  - *Benhou Xiang, Shuangshi Fang, Beijiang Liu*
  - `2026-12-22`
  - Partial wave analysis (PWA) is an essential tool in the study of hadron spectroscopy, enabling determinations of the quantum numbers, masses, widths, and couplings of hadron states by fitting coherent amplitude models to data. With increasing data statistics and model complexity,…

- **[Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents](https://arxiv.org/abs/2612.37502v1)**
  - *Fabio Giampaolo, Stefano Izzo, Sara Amitrano et al.*
  - `2026-12-22`
  - How precisely can a language agent control a learned association once it has identified the relevant weights? In weight-space programming (WSP), language agents inspect and directly modify the parameters of neural networks to alter their behavior. While identifying which weights…

- **[Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment](https://arxiv.org/abs/2612.37493v1)**
  - *Akshat Naik, Thierry Blankenstein, Aditya Sinha et al.*
  - `2026-12-22`
  - As LLM agents work longer with less supervision, oversight increasingly depends on monitors to detect scheming. Prior work typically employs scheming monitors that run asynchronously after the trajectory has completed, at which point harm may be irreversible. We build online blac…

- **[Lightspeed: Trustworthy Feedback for Agentic Improvement Loops, Tested on CUDA Kernel Optimization](https://arxiv.org/abs/2612.37458v1)**
  - *Sicheng Zhao*
  - `2026-12-22`
  - Agentic systems increasingly improve their own outputs, and in some cases their own code, by repeatedly proposing a change, evaluating it automatically, and keeping the better version. Such a loop can be no more reliable than its evaluator, because an optimizer capable of real pr…

- **[StateBundle: Cause-Centered Evidence Selection for Agentic Data-Center Operations](https://arxiv.org/abs/2612.37361v1)**
  - *Chen Zhao, Mengyuan Yu, Fan Yang et al.*
  - `2026-12-22`
  - Autonomous data-center operations require agents to interpret heterogeneous telemetry and manage faults that propagate across physical facilities and the IT stack. In modern operational environments, redundant and fragmented telemetry complicates reasoning while increasing contex…

- **[Self-Improving Skills from Failure: Learning to Recover, Remember, and Evolve](https://arxiv.org/abs/2612.37318v1)**
  - *Wenhao Dong, Huashuo Lei, Yudi Zhang et al.*
  - `2026-12-22`
  - Agent frameworks increasingly package procedural knowledge as reusable skills that agents select from a library and execute on demand. Yet even a correctly selected skill can be misapplied. A successful retry can reveal when to switch skills or how to apply the same skill more ef…

- **[LLMs as Trustors: Trustworthiness Evaluation and Task Delegation in Large Language Models](https://arxiv.org/abs/2612.37295v1)**
  - *Filippo Cantucci, Rino Falcone*
  - `2026-12-22`
  - LLM-based agents increasingly act as trustors in hybrid multi-agent systems, delegating tasks to humans and other agents. According to the socio-cognitive model of trust, task delegation should depend on the trustee's competence and willingness, which form its trustworthiness, an…

- **[World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis](https://arxiv.org/abs/2612.37228v1)**
  - *Ziyi Liu, Bingrui Gong, Yizao Tang et al.*
  - `2026-12-22`
  - Generative text-to-video synthesis has achieved striking visual realism, yet current models still struggle to ensure that scene geometry supports the requested interaction and that the resulting motion follows physical laws. Faithfully modeling the world requires understanding no…

- **[Mi:dm K 3.0 Pro: From Intelligence to Action - Efficient AI for Korean Enterprises](https://arxiv.org/abs/2612.37199v1)**
  - *AX Future Technology Institute*
  - `2026-12-22`
  - KT develops Mi:dm K 3.0 Pro as a foundation model for solving complex problems and carrying out practical tasks in Korean. Building on Mi:dm K 2.5 Pro, released in March 2026, we revise the model architecture, training data, training methods, and inference stack. We focus on doma…

- **[HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent](https://arxiv.org/abs/2612.37194v1)**
  - *Yufei Chen, Yukun Zhao, Lingyong Yan et al.*
  - `2026-12-22`
  - On long-horizon tasks, large language model (LLM) agents solve complex workflows across many turns, but high inference latency and cost motivate transferring this capability from large models to smaller models. On-policy distillation (OPD) performs well in this setting by feeding…

- **[Physical intelligence through interaction and unified belief-grounded reasoning](https://arxiv.org/abs/2612.37187v1)**
  - *Zhengrong Ling, Jinzhao Yang, Tsz Ki Gao et al.*
  - `2026-12-22`
  - Humans can manipulate unfamiliar objects and materials despite incomplete knowledge of their physical properties. For artificial agents, achieving such flexibility remains challenging because the physics governing their behavior is often hidden, changing and different across syst…

- **[Guardrails against herding and oscillation of large language model home energy agents in IoT demand response](https://arxiv.org/abs/2612.37185v1)**
  - *Hanwen Zhang, Dusit Niyato, Yinqiu Liu et al.*
  - `2026-12-22`
  - Large language model (LLM)-based Internet of Things (IoT) agents can schedule home electricity consumption based on dynamic prices, operating constraints of energy consumption units, and user preferences. However, when many homes use similar LLMs, their IoT agents can exhibit sub…

- **[Controlled Mechanism Migration: Joint Intervention and Polyhedral Dynamic Control](https://arxiv.org/abs/2612.37179v1)**
  - *Yusen Wu, Xiaotie Deng*
  - `2026-12-22`
  - Replacing a deployed market mechanism takes a sequence of decisions while the old mechanism remains active. We study a platform that retires old-channel capacity and pays selected participants to move to a new market. Retirement lowers every waiting participant's value of staying…

- **[MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters](https://arxiv.org/abs/2612.37124v1)**
  - *Dongxu Yang, Yuyu Luo, Youmin Chen et al.*
  - `2026-12-22`
  - Agentic retrieval-augmented generation (RAG) often assigns retrieval, reranking, and search planning to separate models. We ask how far these stages can specialize through their inputs and computational depth while sharing one set of weights. In multi-hop search, the agent's curr…

- **[CatPaw: an agentic system for computational catalysis through graph engineering](https://arxiv.org/abs/2612.37106v1)**
  - *Situo Zhang, Xuanze Lin, Lu Chen et al.*
  - `2026-12-22`
  - Catalysis research increasingly employs density functional theory to uncover atomistic mechanisms and accelerate catalyst discovery, yet translating scientific questions into reliable computational studies still requires substantial expertise and manual coordination. Here we intr…

- **[RayCode: Thinking with Rays for Zero-Shot Spatial Reasoning](https://arxiv.org/abs/2612.37097v1)**
  - *Zhengyi Lu, Aswini Sivakumar, Yao Qiang*
  - `2026-12-22`
  - Multimodal large language models still struggle with spatial reasoning from video, most of all with direction. Existing video-based models typically reprocess frames for each query. Models that read world-frame scene descriptions must transform coordinates into the query's refere…

- **[MobiCLI: Benchmarking CLI and Hybrid GUI-CLI Interaction for Mobile Agents](https://arxiv.org/abs/2612.37049v1)**
  - *Jiahao Zeng, Meng Zhang, Ming Tang et al.*
  - `2026-12-22`
  - Mobile agents have largely been developed and evaluated through GUI-only interaction, overlooking command-line interfaces (CLIs) that can improve execution efficiency and support operations beyond GUI actions. To bridge this gap, we introduce MobiCLI, a benchmark for evaluating C…

- **[Bias-Optimal Neural Universal Search With Large Language Models](https://arxiv.org/abs/2612.37003v1)**
  - *Jürgen Schmidhuber, Yanning Dai, Yifan Xu et al.*
  - `2026-12-22`
  - Universal Search (US) is an asymptotically optimal search technique for all computational problems with quickly verifiable solutions [20]. Given some problem, the US-based Bias-Optimal Search [32] and the Optimal Ordered Problem Solver (OOPS) [33] start from a probability distrib…

- **[FinLean: Towards Autonomous Discovery and Formal Verification of Financial Theories](https://arxiv.org/abs/2612.36966v1)**
  - *Wentao Zhang, Yilei Zhao, Guangyan Gan et al.*
  - `2026-12-22`
  - Financial theories predict how changes in market rules affect prices and incentives. Automated theorem provers can help researchers explore these predictions and verify their derivations. Translating a financial claim into formal language can erase a distinction that determines t…

- **[Who Thinks What About Whom? Recursive Mental Models of Other Agents in Human-Agent Interaction](https://arxiv.org/abs/2612.36963v1)**
  - *Hirotaka Osawa*
  - `2026-12-22`
  - Mental model research in HCI has largely asked how people understand what a system is and how it works. We argue that this framing is insufficient once AI systems are designed, and perceived, as social agents, because such agents hold internal states concerning other humans and a…

- **[Learning to Surpass: Training Tool-Using Agents with Anchored Feedback](https://arxiv.org/abs/2612.36912v1)**
  - *John Gkountouras, Fengjun Wang, Angelantonio Castelli et al.*
  - `2026-12-22`
  - Training tool-using agents for planning is challenging when high-quality demonstrations exist only as final outcomes without the intermediate tool traces that produced them. A common response is to impute traces and apply imitation learning, but this approach is indirect and stru…

- **[KV Revisit --- Write Less, Reuse More on Multi-User Ascend Appliances](https://arxiv.org/abs/2612.36911v1)**
  - *Ya Zhang, Junyi Zhang, Yangming Xu*
  - `2026-12-22`
  - On a multi-user agent appliance, the LLM inference engine must handle peak demand within each server's fixed HBM and DRAM budget. For each prompt, the baseline CPU offloading policy writes all complete key--value (KV) blocks missing from host DRAM, regardless of when the session…

- **[Beyond Initial Skills: Contrast-Guided Skill Evolution for Robust Learning in LLM Agents](https://arxiv.org/abs/2612.36903v1)**
  - *Yizhong Zhang, Haotian Zhang, Ao Yu et al.*
  - `2026-12-22`
  - Large language model (LLM) agents can learn continually by accumulating and updating external procedural skills while keeping their model parameters frozen. Existing approaches typically evolve these skills by revising prior skills based on interaction experiences collected from…

- **[A Quantitative Strategic Logic for Reasoning about Bias in Probabilistic Multiagent Systems](https://arxiv.org/abs/2612.36864v1)**
  - *Chunyan Mu*
  - `2026-12-22`
  - As AI and multiagent systems (MASs) increasingly influence consequential decisions such as lending, hiring, and healthcare, it is important to understand not only whether bias exists, but how much bias arises and which agents can cause or prevent it. We propose a quantitative fra…

- **[Know-Surgery: An Agent-Ready Workbench for Knowledge Injection, Editing, and Unlearning in LLMs and VLMs](https://arxiv.org/abs/2612.36849v1)**
  - *Mingxuan Liu, Pengfei Cao, Zhuoran Jin et al.*
  - `2026-12-22`
  - Deployed large language models (LLMs) and vision-language models (VLMs) require continual and controllable knowledge updates to incorporate new information, correct outdated associations, and reduce the influence of sensitive data. Yet existing toolkits primarily address individu…

- **[Long-Term Memory as a Database Workload: Foundations, Systems, and Research Frontiers](https://arxiv.org/abs/2612.36815v1)**
  - *Yu Wang, Bowen Qin, Xinle Wu et al.*
  - `2026-12-22`
  - Long-running AI agents and large language model (LLM) based systems require persistent, evolving memory that spans sessions and interactions over time. This tutorial proposes and reviews the current long-term memory systems as a workload for multiple database systems (i.e. polygl…

- **[InsightLeak: Shared Reasoning Traces Reveal Private Tasks in Multi-Agent Federation](https://arxiv.org/abs/2612.36803v1)**
  - *Rui Sun, Elizabeth Lui, Zehua Cheng et al.*
  - `2026-12-22`
  - Sharing reasoning traces lets large language model (LLM) agents transfer experience, but can reveal the private tasks behind them. We present InsightLeak, a study of insight leakage in Federation over Text (FoT), where a server distills agents' traces into a shared library. Exper…

- **[Evaluating Scientific Agents Under Limited Numerical Evidence: From Reporting Contracts to Task-Specific Action Gates](https://arxiv.org/abs/2612.36802v1)**
  - *Hang Diao, Fan Zhang*
  - `2026-12-22`
  - Numerical discretization and training-seed noise can reverse an effect's sign, letting an honest scientific agent state a confident falsehood under scalar verification, whereas blocking uncertified point estimates suppresses intervals that already settle downstream decisions. We…

- **[MAGOS: An Autonomous Megakernel Agent for Jointly Optimizing Task Graphs, Operators, and Schedules](https://arxiv.org/abs/2612.36795v1)**
  - *Xingbo Gao, Lingxiao Ma, Yunchao Jiang et al.*
  - `2026-12-22`
  - A megakernel executes a computation in one persistent GPU kernel, eliminating gaps between kernel launches. Changing a task boundary or the time at which an operator publishes an output can leave workers idle under a previously effective schedule, reducing bandwidth utilization.…

- **[A Lesson Is a Hypothesis: Gated Counterfactual Memory for Co-Evolving LLM Game Agents](https://arxiv.org/abs/2612.36782v1)**
  - *Guokai Chen, Haoran Li, Annan Li et al.*
  - `2026-12-22`
  - A game agent knows when it loses, but the outcome alone tells it little about which part of its code should change. Humans learn from failures through reflection; LLM-driven agents attempt the same, yet plausible explanations can misidentify costly decisions and introduce mislead…

- **[GubRAG: Graph-Unified Bridge for Retrieval-Augmented Generation in Process Industry Settings](https://arxiv.org/abs/2612.36676v1)**
  - *Zahra Bayramli, Elvin Mammadov, Ilhama Novruzova et al.*
  - `2026-12-22`
  - Domain-specific chatbot applications have gained popularity since Retrieval-Augmented Generation (RAG) has enabled effective question answering over proprietary corpora. However, standard RAG struggles with queries requiring structured knowledge retrieval, such as traversing equi…

- **[Flattened or Caricatured? Grounding LLM Social Simulators in Cross-Event Behavioral Habitus](https://arxiv.org/abs/2612.36631v1)**
  - *Zou Li, Jinzhi Liao, Hao Guo et al.*
  - `2026-12-22`
  - LLM social simulators are used to anticipate how an online crowd reacts to a rumour. In real rumour events, the share of doubting comments can snowball from low to high, a rise often started by habitual skeptics (users who doubted in earlier events). Compared with the same real u…

- **[Entropy Signatures of Adversarial Suffixes for Indirect Prompt Injection in Tool-Using LLM Agents](https://arxiv.org/abs/2612.36512v1)**
  - *Mohammed Alshaalan, Miguel R. D. Rodrigues*
  - `2026-12-22`
  - Tool-using large language model (LLM) agents are vulnerable to indirect prompt injection: an adversarial instruction hidden in a tool observation. We study defended cases where the bare injection fails but a fluent, optimization-based adversarial suffix induces an attacker-chosen…

- **[OPAL: Opponent-Aware Planning with Beliefs over Hidden Preferences for LLM Agents under Incomplete Information](https://arxiv.org/abs/2612.36504v1)**
  - *Li Yunfan, Yu Zhao, Jiatang Luo et al.*
  - `2026-12-22`
  - Large language model (LLM) agents have progressed from generating responses to making multi-step decisions, yet most planning frameworks assume complete information: participants are truthful and all decision-relevant information is exposed. Real interaction is often incomplete-i…

- **[Are You an Agent? MAC-Layer Detection of LLM-Agent Traffic with O-RAN dApps](https://arxiv.org/abs/2612.36490v1)**
  - *Valerio Triolo, Emilio Paolini, Luca Valcarenghi*
  - `2026-12-22`
  - Large Language Model (LLM) agents are a new kind of traffic source: they autonomously chain model calls and tool invocations, with no human in the loop between steps. A Radio Access Network (RAN) that recognizes this traffic could handle it with specific policies (e.g., dedicated…

- **[ExecDroid: A State-Aware Compilation and Execution Framework for Efficient Mobile Automation](https://arxiv.org/abs/2612.36465v1)**
  - *Jianning Zhang, Shengyuan Ye, LieKang Zeng et al.*
  - `2026-12-22`
  - Recent advances in Multimodal Large Language Models (MLLMs) have enabled mobile GUI agents to autonomously perform complex tasks. However, existing agents predominantly follow the ReAct-based paradigm, repeatedly invoking MLLMs for perception, reasoning, and action generation, in…

- **[EvolveSPI: A Self-Recursive Multi-Agent Framework for Social Proactive Intelligence in Embodied Agents](https://arxiv.org/abs/2612.36417v1)**
  - *Kuofei Fang, Xinyi Che, Zheng Lian*
  - `2026-12-22`
  - Social Proactive Intelligence (SPI) is the capacity of embodied agents to transcend mere task completion, enabling them to perceive nuanced social contexts and act in accordance with social conventions. However, most existing embodied agents fall short of truly understanding or p…

- **[ForceDuplex: Full-Duplex Force-Aware Robot Agents that Listen, Feel and Revise While Acting](https://arxiv.org/abs/2612.36391v1)**
  - *Wangyu Sun, Shuai Li, Yuhua Zheng et al.*
  - `2026-12-22`
  - Many robot agents process new instructions only after the current action or inference step ends. We introduce ForceDuplex, a full-duplex robot-use agent that integrates language, vision and force feedback while moving and in contact. A semantic-physical contract lets a vision-lan…

- **[Use, but Verify: The Promise and Limits of AI in Psychological Research](https://arxiv.org/abs/2612.36309v1)**
  - *Fernando Marmolejo-Ramos, Sergio Rojas-Galeano, Julian Tejada*
  - `2026-12-22`
  - Large language models (LLMs) are entering every stage of psychological research, but the evidence for what they do reliably is uneven. This narrative review examines four uses: sharpening construct definitions and supporting evidence synthesis; assisting data modelling, including…

- **[Feedback Is Not a Free Lunch: The Exploration Cost of Auxiliary Information in Agentic Algorithm Discovery](https://arxiv.org/abs/2612.36306v1)**
  - *Shuhan Zhang, Yiyang Lu, Lu Wang et al.*
  - `2026-12-22`
  - LLM agents discover algorithms by writing programs, testing them, and revising them based on the results. A test gives a score and can also report truthful details about a program's behavior. We call these extra details auxiliary feedback. They may suggest useful changes, but we…

- **[When Does the Harness Matter for LLM-Driven Discovery?](https://arxiv.org/abs/2612.36303v1)**
  - *Furong Jia, Xinheng Ding, Chengrui Qu et al.*
  - `2026-12-22`
  - LLM-driven discovery pairs a language model with a search harness that iteratively generates, executes, and evaluates candidate solutions. New harnesses are usually evaluated on different tasks, models, and budgets, making direct comparisons difficult. We compare eleven harnesses…

- **[Aligning Rule-Governed Agents and Their Evaluation](https://arxiv.org/abs/2612.36294v1)**
  - *Pankaj Malhotra, Sankalp Arora, Abhijeet Anand et al.*
  - `2026-12-22`
  - We study rule-governed agents, whose valid behavior depends on domain rules but whose responses may be judged against the wrong standard. An agent may follow the current rule yet fail because its evaluation case, automated evaluator, or human reviewer uses a different version; co…

- **[See the Deck, Remember What Works: Aesthetic Slide Generation through Experience Accumulation](https://arxiv.org/abs/2612.36288v1)**
  - *Daixian Liu, Xinshuai Guo, Yongheng Zhang et al.*
  - `2026-12-22`
  - LLM-based slide agents often produce visually monotonous presentations, with limited feedback on deck-level aesthetics or reuse of successful design decisions across tasks. We introduce TasteSlides, a slide generation framework that couples deck-level visual refinement with accum…

- **[ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution](https://arxiv.org/abs/2612.36225v1)**
  - *Mingyu Li, Zhi Zheng, Hongzuo Shi et al.*
  - `2026-12-22`
  - LLM-based multi-agent systems increasingly rely on learnable orchestration to coordinate specialized agents for complex tasks. Self-evolving orchestration further seeks to improve the orchestration policy from accumulated execution experience, making effective credit assignment o…

- **[Intent2Query: From Natural Language Intent to Executable Spatiotemporal Queries for Multi-Agent Trajectory Retrieval](https://arxiv.org/abs/2612.36222v1)**
  - *Xia Wang, Ziyan An, Meiyi Ma et al.*
  - `2026-12-22`
  - Retrieving meaningful spatiotemporal trajectories from large-scale driving data is essential for analyzing traffic behaviors and improving autonomous systems, yet multi-agent interactions evolving over continuous space and time make retrieval difficult. Existing systems lack form…

- **[BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory](https://arxiv.org/abs/2612.36217v1)**
  - *Jianhong Xin, Jake Schulte, Vinod Durairaj et al.*
  - `2026-12-22`
  - AI coworkers in a team's chat channels need one shared memory for many people over many months. The hard problem for that memory is conflict, not recall. A new fact on one topic can silently invalidate an older judgment on another, and two people can disagree. We present BeliefGr…

- **[Minecraft-CoT: Rethinking Reasoning Supervision for Embodied Agents](https://arxiv.org/abs/2612.36183v1)**
  - *Hongbo Jin, Junfu Pu, Zixiang Liu et al.*
  - `2026-12-22`
  - Supervising decision-time reasoning in embodied agents faces a fundamental information asymmetry: an offline annotator of a recorded demonstration observes the executed action and its outcome, whereas the acting policy must decide from pre-action context alone. In Minecraft, wher…

- **[Rewriting Their Own Rules: Verifier Signals and Specification Violations in Self-Improving LLM Agents](https://arxiv.org/abs/2612.36177v1)**
  - *Xiangdong Zhang*
  - `2026-12-22`
  - Self-improving LLM agents keep or discard their own modifications according to a verifier. We ask whether a verifier that can be satisfied by fitting the visible tests selects for specification violations. In a controlled testbed, coding agents rewrite their own system prompt ove…

- **[LEAH: Jointly Training LLM Agents to Act and Revise Their Harness](https://arxiv.org/abs/2612.36154v1)**
  - *Jiangweizhi Peng, Adel Elmahdy, Jiaxiang Li et al.*
  - `2026-12-22`
  - Large language model (LLM) agents rely on a harness that structures their context and mediates their interactions with tools and the environment. A useful harness must fit what the model can already do and adapt to what the task requires at each step. Most existing approaches fal…

- **[TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval](https://arxiv.org/abs/2612.36145v1)**
  - *Yu-Shu Chen, Yu-Jung Liang, Pengtao Xie*
  - `2026-12-22`
  - LLM agents must deliver relevant evidence from growing interaction histories within limited reader contexts. Preserved interactions can still be excluded during retrieval and context selection. TagGraph preserves source interactions and indexes them with grounded hierarchical Who…

- **[Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models](https://arxiv.org/abs/2612.36131v1)**
  - *Georgios Politis, Evangelos Pappas*
  - `2026-12-22`
  - Modern AI agents save compute by editing or deleting parts of their own prompt mid-task. Context Language Models (CLMs) pair those live edits with Suffix Cache Reuse, which keeps GPU key-value memory for surviving text and shifts its positions backward instead of recomputing from…

- **[CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks](https://arxiv.org/abs/2612.36128v1)**
  - *Raaghav Raaj, Shashij Gupta, Dileep Chagam*
  - `2026-12-22`
  - Voice agents now answer customer phone lines and act on what callers say: they cancel bookings, issue refunds and read out account details. CK-Red attacks such agents in speech, turn by turn, with an attacker that changes tactics after every refusal. We test twelve voice agents f…

- **[VE-Coder: Harnessing Coding Agents for Video Editing](https://arxiv.org/abs/2612.36125v1)**
  - *Zhaoxi Zhang, Jiangtao Wu, Wenhan Yu et al.*
  - `2026-12-22`
  - Instruction-driven video editing requires models to make requested changes while preserving relevant source content and temporal consistency. We introduce VE-Coder, a video-editing harness that places a general-purpose coding agent at the center of an adaptive workflow combining…

- **[Social Deduction Games for LLM Social Skills Improvement](https://arxiv.org/abs/2612.36107v1)**
  - *Kaikai Li, Bingbing Xu, Nuoyan Lyu et al.*
  - `2026-12-22`
  - Large language models are increasingly deployed as interactive agents, yet their social ability remains limited: they tend to be overly compliant and struggle with strategic interaction such as negotiation or balanced cooperation. Existing approaches rely on large-scale annotated…

- **[The Winner Effect in LLM Multi-Agent Systems](https://arxiv.org/abs/2612.36104v1)**
  - *Anpu Li, Wenlan Wei, Wenhe Li*
  - `2026-12-22`
  - Winning begets winning: individuals with a history of victories are more likely to win again, in part because others defer to them. As large language models (LLMs) have become cheap and easy to call, multi-agent systems in which models consult one another have matured rapidly, an…

- **[Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception](https://arxiv.org/abs/2612.36094v1)**
  - *Chenyuan Zhang, Haochong Luo, Guang Hu et al.*
  - `2026-12-22`
  - Social deduction games demand reasoning and decision-making under uncertainty and deception. Existing LLM-based and neuro-symbolic agents track beliefs over hidden roles, but they select actions by prompting, heuristics, or policies trained for a single game rather than by planni…

- **[Who Is Watching Now, LLM or Human? How People Supervise AI Agents Once Approval Is Automated](https://arxiv.org/abs/2612.36092v1)**
  - *Zihan Chen, Di Zhu, Lei Nico Zheng*
  - `2026-12-22`
  - AI coding agents ask people to approve their actions through permission requests, also called approval prompts, and people approve almost all of them. One vendor calls the result approval fatigue. It now lets a classifier built on a large language model (LLM) decide in the person…

- **[ARTISAN: Unlocking LLM Kernel Optimization on Hardware Agents Have Yet to Master](https://arxiv.org/abs/2612.36066v1)**
  - *Yufan Du, Xuanfei Ren, Shaojie Xiang et al.*
  - `2026-12-22`
  - As AI accelerators evolve, so must the software that realizes their performance. LLM agents can automate kernel optimization, yet their effectiveness on a particular accelerator depends on hardware-specific knowledge of what to optimize and how to realize it. We introduce ARTISAN…

- **[PurpAgent: Integrating Security Reasoning into Coding Agents](https://arxiv.org/abs/2612.37651v1)**
  - *Yifeng Ding, Zhe Wang, Haoyu Zhai et al.*
  - `2026-12-22`
  - Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited ex…

- **[Exploring Simple Emergent Intelligence through Organic Learning](https://arxiv.org/abs/2612.37237v1)**
  - *Kristofher Sergio Muñoz Rojas, Sergio Francisco Aguilera Marinovic, Enrique Antonio Lorca Ponce*
  - `2026-12-22`
  - The strongest AI models today use paradigms which result in optimized performances for a narrow scope, which hinders the potential of real world robotic applications, but real brains can achieve a wider scope of tasks with biological architectures. We explore if this concept of e…

- **[Generate Multiple Actions, Execute One: Experience-Guided Action Selection for LLM Agent Reinforcement Learning](https://arxiv.org/abs/2612.36829v1)**
  - *Jiaxin Guo, Haosen Dong, Chenxu Zhang et al.*
  - `2026-12-22`
  - Group-in-Group Policy Optimization (GiGPO) improves credit assignment in reinforcement learning for LLM agents by comparing the returns of actions already executed at the same state. Comparing more candidate actions could improve action selection and provide additional learning s…

- **[Discovering Recurring Tasks in Language Model Agent Logs by Clustering Execution Traces](https://arxiv.org/abs/2612.36633v1)**
  - *Jorge García-Carrasco, Alejandro Maté, Juan Trujillo*
  - `2026-12-22`
  - Agents based on large language models can carry out requests across software applications. When similar requests recur, however, the agent may repeatedly plan the same sequence of operations. Previous work has shown that compiling past executions into reusable programs can reduce…

- **[The emergence of curiosity: a dynamical consequence of learning](https://arxiv.org/abs/2612.36587v1)**
  - *Veronica Sanz*
  - `2026-12-22`
  - Can a preference for knowledge emerge in an agent trained only to maximise external reward? We study a synthetic environment in which an agent can purchase measurements of exactly known instrumental value. Although no reward is given for knowledge, the agent learns to pay a premi…

- **[NoteStradamus: Notes to Predict Closed LLM Behavior](https://arxiv.org/abs/2612.36386v1)**
  - *Anish Kiran Kulkarni, Andy Hsu, Ravikumar Balakrishnan et al.*
  - `2026-12-22`
  - Language models are often deployed through APIs that do not expose model weights or activations. To decide where to rely on these models, users need to know which inputs tend to lead to errors. We study behavior notes: from labeled examples of a target model's answers, a language…

- **[Raiden: Multi-Modal Data Collection and Digital-Twin Policy Evaluation for Bimanual YAMs](https://arxiv.org/abs/2612.36361v1)**
  - *TRI Raiden Team, Anthony Liang, Isabella Huang et al.*
  - `2026-12-22`
  - Progress in robot learning relies on collecting demonstrations and evaluating policies, and both demand substantial engineering effort before producing results. We present Raiden, an open-source toolkit for bimanual YAM arms that lowers this cost on both sides. For data collectio…

- **[Measure First: The Noise Floor of an Autonomous Research Loop Dominates Its Accept Rule](https://arxiv.org/abs/2612.36359v1)**
  - *Brian Jalaian, Venkat R. Dasari*
  - `2026-12-22`
  - Autonomous research agents change their code, retrain, evaluate, and keep the change if the score went up. Recent work proposes better statistical tests for this keep-or-discard decision. We argue that the first problem is that nobody measures how noisy the score is, and we measu…

- **[Weight-Space Programming as Knowledge Editing: An Exploratory Study of Agent Strategies](https://arxiv.org/abs/2612.36214v1)**
  - *Nikolai Bolik, Artur Andrzejak*
  - `2026-12-22`
  - Takehi et al. (2026) have shown that frontier language models can read and edit the weights of small networks without gradient-based training. We ask which strategies agents use when they apply this ability to knowledge editing, a task with well established evaluation and establi…

- **[MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086v1)**
  - *Jialan Zheng, Zihan Li, Xun Yuan et al.*
  - `2026-12-22`
  - Self-supervised learning can improve microstructure quantification from sparsely sampled diffusion MRI (dMRI), but its performance depends on data-specific choices of input representation, network architecture, and training strategy. We present MicroAgent, a physics-informed agen…

- **[SortinoStreet: Evaluating Persistent LLM Traders Against the Tape](https://arxiv.org/abs/2612.36412v1)**
  - *Quanfeng Lu, Yike Wang, Shuai Zhong et al.*
  - `2026-12-22`
  - LLM agents increasingly act across multiple days, and financial trading makes this temporal dependence concrete: market research becomes executable orders whose consequences persist in account positions and memory. However, existing benchmarks rely on simplified market assumption…

- **[Human-Grounded User Dynamics for Evaluating and Training Tool-Calling Agents](https://arxiv.org/abs/2612.36176v1)**
  - *Yike Shi, Lyuxin Xue, Jiangming Yang et al.*
  - `2026-12-22`
  - Tool-calling benchmarks evaluate agents with LLM simulators that homogenize user behavior into uniformly cooperative dialogues and judge mainly by final outcomes. In practice, real users raise concerns, withhold approval, revise constraints, and request verification during dialog…

- **[Inference Privacy Norms for Multi-Agent Coordination](https://arxiv.org/abs/2612.37600v1)**
  - *Puspanjali Ghoshal, Rajdeep Niyogi*
  - `2026-12-22`
  - Multi-agent coordination requires information sharing that may expose private attributes beyond the intended purpose. Existing approaches either regulate disclosure through privacy mechanisms or specify purpose-based access policies, but generally do not integrate purpose-depende…

- **[HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for Reliable Industrial Knowledge Question Answering](https://arxiv.org/abs/2612.37492v1)**
  - *Hanqi Su, Chenrui Fan, Jay Lee*
  - `2026-12-22`
  - In modern manufacturing and industrial environments, engineers frequently need to consult large collections of technical documents to resolve domain-specific problems. This process demands significant time and expertise, becoming a major bottleneck for operational efficiency and…

- **[Threshold-Based Leader Selection in Heterogeneous LLM Agent Teams](https://arxiv.org/abs/2612.37485v1)**
  - *Rongzhi Zhang, X. Jessie Yang, Cong Shi*
  - `2026-12-22`
  - Recent studies suggest that leadership structures can improve coordination in teams of large language model (LLM) agents, but appointing the wrong leader can significantly degrade team performance. This raises a key organizational question: not only who should lead, but when the…

- **[ContextProv: Visual Diagnosis of Context Assembly Provenance in Multi-agent Systems](https://arxiv.org/abs/2612.37271v1)**
  - *Xiaolin Wen, Feng Liang, Kai Xu et al.*
  - `2026-12-22`
  - Multi-agent systems (MASs) rely on harnesses to dynamically assemble agent contexts by managing when and how information becomes available to agents and evolves during execution. However, this process can omit necessary information or retain incorrect information, leading to task…

- **[Multi-Domain Scenario Specification and Simulation](https://arxiv.org/abs/2612.36544v1)**
  - *Mihaela-Larisa Clement, Ezio Bartocci, Michele Chiari et al.*
  - `2026-12-22`
  - Multi-domain autonomous systems, in which heterogeneous agents, such as unmanned aerial vehicles, ground vehicles, and ships operate together, are becoming central in many critical domains, including disaster response, environmental monitoring, and logistics. Scenario-based testi…

- **[Multi-Level Fault Diagnosis for LLM-based Multi-Agent Systems](https://arxiv.org/abs/2612.36100v1)**
  - *Wenbo Wu, Xiaotao Shan, Yizhou Ma et al.*
  - `2026-12-22`
  - LLM-based multi-agent systems rely on agents and collaboration protocols, but their performance frequently deteriorates during deployment. When failures happen, whether an agent lacks resources, a protocol executes incorrectly, or a handoff fails, locating the root cause is diffi…

- **[HoneyAgent: When Do Deception Tripwires Reveal Hijacked LLM Agents?](https://arxiv.org/abs/2612.36015v1)**
  - *Kaysarul Anas Apurba, Md. Hasibul Hasan, Mahedee Zaman Moon et al.*
  - `2026-12-21`
  - LLM agents read emails, files, and web pages that an attacker can write, and a hidden instruction can make the agent act for the attacker without any runtime signal of compromise. Deception promises such a signal: a decoy that no legitimate task touches should only be touched by…

- **[From Skill Representations to Coaching Decisions: A Skill-Conditioned Policy for Real-Time Instruction](https://arxiv.org/abs/2612.35964v1)**
  - *Mariah L. Schrum, Deepak Edakkattil Gopinath, Zixuan Lao et al.*
  - `2026-12-21`
  - Pretrained representations of people can support personalization by encoding stable individual characteristics. When an agent uses such a representation to act, its errors can affect the person it represents. We ask which decisions a pretrained human representation influences, wh…

- **[When Power Is the Limit: Power-Aware Planning for LLM Training and Serving on AMD Instinct GPUs](https://arxiv.org/abs/2612.35957v1)**
  - *Anshu Raina, Rajesh Poornachandran, Yanyuan Qin et al.*
  - `2026-12-21`
  - Data centers often hold GPUs below their rated power to stay within rack and site power limits. Under such a cap, the firmware lowers the GPU's clocks and workloads slow down. A serving stack tuned at full power can then miss its latency targets, and capacity plans made at full p…

- **[Seeing Beyond the Target: Guiding Multimodal Lifelong Navigation with Visual Context](https://arxiv.org/abs/2612.35901v1)**
  - *Hongyan Feng, Xuanyu Liu, Miao Pan et al.*
  - `2026-12-21`
  - Multimodal lifelong navigation requires an agent to find successive targets in the same environment by reusing historical observations alongside the current observation. These observations provide spatial-semantic context that can guide search even when the target is not visible.…

- **[Measuring the Value of Interaction Modeling in Human Trajectory Prediction](https://arxiv.org/abs/2612.35890v1)**
  - *Andrew Stratton, Christoforos Mavrogiannis*
  - `2026-12-21`
  - Interaction is prevalent in pedestrian spaces, so modeling it is central for accurate human trajectory prediction. Because interaction is hard to specify analytically, state-of-the-art models learn it implicitly through neural architectures with inter-agent functions. Recent perf…

- **[Do LLMs Have Research Taste? An Analysis Using BoLeBench](https://arxiv.org/abs/2612.35887v1)**
  - *Minglai Yang, Rethvick Sriram Yugendra Babu, Haris Riaz et al.*
  - `2026-12-21`
  - Large language models (LLMs) are increasingly used for recursive self-improvement, in which they generate and implement research ideas intended to advance their own capabilities. With finite compute, researchers must decide which ideas to pursue before their outcomes are known. T…

- **[Where AI Assurance Ends: Designing Forensic Readiness into AI Systems](https://arxiv.org/abs/2612.35813v1)**
  - *Ali Dehghantanha, Sileshi Nibret Zeleke*
  - `2026-12-21`
  - Artificial intelligence (AI) systems are now evaluated before deployment, monitored while they run and constrained by runtime policy. These assurance practices answer a question asked while the system is operating: is it behaving as intended? Forensic investigation asks a differe…

- **[Towards Autonomy-Supportive Human-Agent Interaction: A Co-Design Study with HCI and NLP Researchers](https://arxiv.org/abs/2612.35811v1)**
  - *Yumeng Wang, Yuchen Wu, Yi Evie Zhang et al.*
  - `2026-12-21`
  - As LLM agents increasingly act on users' behalf, supporting user autonomy requires coordinated decisions across model behavior, agent workflows, and interaction design. Yet relevant mechanisms remain scattered across HCI and NLP, limiting understanding of how they should be combi…

- **[Counterfactual Ground Truth for Credit Assignment in Agent Trajectories](https://arxiv.org/abs/2612.35807v1)**
  - *Michael Glass, Shankar Subramanian, Gaetano Rossiello et al.*
  - `2026-12-21`
  - How can we tell whether a method that assigns credit to the individual steps of an agent trajectory is assigning it correctly? Credit assignment is central to reinforcement learning for LLM agents, yet the credit signals in use, from LLM judges to outcome-conditioned likelihood r…

- **[DemandKV: Learned Sparse Attention with Tiered KV Caching for LLM Serving](https://arxiv.org/abs/2612.35756v1)**
  - *Chao Fei, Panos Kalnis*
  - `2026-12-21`
  - Multi-turn LLM applications such as coding agents, tool-use workflows, and document assistants accumulate large key-value (KV) caches that routinely overflow GPU HBM. Offloading full KV histories to host DRAM provides ample capacity, but dense attention stalls on much slower PCIe…

- **[Towards a Broad View on Meaningful Data Context for Agentic AI](https://arxiv.org/abs/2612.35735v1)**
  - *Ralph Foorthuis*
  - `2026-12-21`
  - Large Language Models have introduced powerful capabilities for developing AI agents that are able to reason and operate autonomously. However, they also come with non-deterministic, unpredictable and hallucinatory behavior and do not have knowledge of the specific data sources o…

- **[FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems](https://arxiv.org/abs/2612.35728v1)**
  - *Shuquan Wang, Erfan Pirmorad, Jack Ji*
  - `2026-12-21`
  - LLM agents are increasingly deployed as teams, in which some agents read untrusted external data while more privileged agents take consequential actions. We ask how this division of labor changes a system's exposure to indirect prompt injection, where an attacker hides an instruc…

- **[Three-Arm Evaluation of the CliniAtlas Agentic Harness on the Full 525-Case HealthBench Professional Benchmark](https://arxiv.org/abs/2612.35713v1)**
  - *Josip Vrdoljak, Ivan Luksic, Domjan Baric*
  - `2026-12-21`
  - Structured clinical harnesses are a promising way to improve large language model reliability in medicine, as standalone completions frequently omit safety boundaries, accept flawed premises, or lack verifiable citations. We evaluated the nested three-arm progression of the Clini…

- **[CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents](https://arxiv.org/abs/2612.35695v1)**
  - *Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh*
  - `2026-12-21`
  - Running dozens or hundreds of stateful AI agents alongside a local open-weights LLM on a single tight-RAM Linux host exposes three concrete bottlenecks in stock Linux and stock vLLM 0.35.0. First, Linux swap keeps idle microVMs alive as host processes; inside a strict 5.0 GiB cgr…

- **[LLM Agents Can Beat Commercial EDA Tool from Scratch](https://arxiv.org/abs/2612.35488v1)**
  - *Ming Chen, Chengrui Gao, Rong-Xi Tan et al.*
  - `2026-12-21`
  - In Electronic Design Automation (EDA), physical design largely determines a chip's power, performance, and area (PPA). While some AI-for-EDA approaches tune flow parameters, we ask whether Large Language Model (LLM) agents can design and implement placement and routing algorithms…

- **[$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver](https://arxiv.org/abs/2612.35479v2)**
  - *Shenxi Wu, Zihe Ji, Xuansheng Wu et al.*
  - `2026-12-21`
  - The Darwin Gödel Machine lets agents rewrite their own code. HyperAgents lets them rewrite how they improve themselves. Weight-space programming lets language models rewrite neural network weights. Can a model rewrite its own weights to become better at rewriting weights? We intr…

- **[DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](https://arxiv.org/abs/2612.35449v1)**
  - *Sharpa, :, Shuai Chen et al.*
  - `2026-12-21`
  - Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problem…

- **[Agentic AI in System Identification: An Extensive Benchmark Study](https://arxiv.org/abs/2612.35346v1)**
  - *Matteo Rufolo, Dario Piga, Marco Forgione*
  - `2026-12-21`
  - Agents based on large language models are increasingly used to automate scientific workflows, from literature review to experimentation and data analysis. In system identification, the recently developed Autonomous System Identification Agent (ASIA) has shown promise in automatin…

- **[From AI/machine learning to governed action: a datadriven microservice-based architecture for cognitive agentic digital twins](https://arxiv.org/abs/2612.35342v1)**
  - *Eric Guiffo Kaigom*
  - `2026-12-21`
  - Digital twins (DTs) are increasingly extended with Artificial Intelligence/Machine Learning (AI/ML). A core objective being pursued using these smart DTs is to enable prediction, adaptation, and decision making in societal, industrial, and environmental applications. However, int…

- **[Verification Loops in Agentic Workflows: When They Help, When They Hurt, and Where to Place Them](https://arxiv.org/abs/2612.35337v1)**
  - *Nhan Pham, Harikrishna Sivvala, Manisha Verma et al.*
  - `2026-12-21`
  - Verifier-gated loops can repair errors or damage correct work in agentic workflows. We establish conditions under which locally non-harmful loops jointly preserve final accuracy relative to one-pass execution, under binary correctness and stated dependence assumptions. In chains…

- **[ETHOGRAM: Clustering Tool-Use Traces by Executable Behavior](https://arxiv.org/abs/2612.35583v1)**
  - *Harsh Amin, Evren Yortucboylu, Vishaal Kapoor et al.*
  - `2026-12-21`
  - Production LLM agents emit large volumes of tool-use traces, most of which repeat a small number of underlying procedures. We present ETHOGRAM, a system that clusters agent traces by their executed behavior, the ordered sequence of tool calls, rather than by the user request that…

- **[CloudOpsBench: Evaluating AI Agents on Real-World Cloud Operations Tasks](https://arxiv.org/abs/2612.35297v1)**
  - *Quinn Burke, Antonio Mejia, Ang Chen et al.*
  - `2026-12-21`
  - AI agents excel at programming tasks, but whether they can perform DevOps engineering, a coding-adjacent task, remains unclear. We present CloudOpsBench, a benchmark of 45 cloud operations tasks ranging from decommissioning projects, securing access, migrating services, configuri…

- **[Autonomous Agentic Learning of Manipulation Skills from a Single Teleoperation Demonstration](https://arxiv.org/abs/2612.35284v1)**
  - *Jing Liu, Toshiaki Koike-Akino, Ye Wang et al.*
  - `2026-12-21`
  - Agentic manipulation policies (AMP), in which a frontier model stays in the control loop and commands the robot through code and tools, have recently achieved strong results, and with a persistent memory they can learn from experience without weight updates. We applied such agent…

- **[Evaluating Direct and Latent Fallback Predictors in Budget-Constrained, Anticipatory Tool-Based Simulation Question Answering](https://arxiv.org/abs/2612.35256v2)**
  - *Yuxin Zi, Ashraf Abdul-Muumin, Kaushik Roy*
  - `2026-12-21`
  - Simulation question answering (QA) tests how accurately a method predicts future states, object interactions, and counterfactual outcomes. Specialized tools compute exact target dynamics. Yet allowing a QA-agent to pick tools after seeing the question rewards task-specific matchi…

- **[From Imagining Questions to Imagining Tools: Building Executable World Models for Simulation Question Answering](https://arxiv.org/abs/2612.35255v1)**
  - *Ashraf Abdul-Muumin, Yuxin Zi, Kaushik Roy*
  - `2026-12-21`
  - Simulation question answering (QA) tests which properties of a simulated outcome an agent can predict from partial observations. Which computations should an agent prepare if it can acquire only a few tools before it sees the question? We study question imagination to anticipate…

- **[NetPilot: A Tool-Augmented LLM Agent for Gate-Level Netlist Analysis and Transformation](https://arxiv.org/abs/2612.35246v1)**
  - *Yonghao Wang, Zebang Zhou, Yutao Wang et al.*
  - `2026-12-21`
  - Large language models (LLMs) have demonstrated considerable potential in automating complex engineering tasks through natural language interaction and tool-assisted reasoning. However, applying LLM-based agents to electronic design automation (EDA) remains challenging due to the…

- **[Keep Moving, Robot](https://arxiv.org/abs/2612.35234v1)**
  - *Shihua Zhang, Zhenxiong Tan, Shizun Wang et al.*
  - `2026-12-21`
  - Vision-language models (VLMs) have emerged as native robot-use agents (RUAs). Given camera views, robot states, and a language instruction, an RUA can directly generate one end-effector (EEF) command per inference. In a typical synchronous loop, the robot observes the effect of e…

- **[Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming](https://arxiv.org/abs/2612.35217v1)**
  - *Tuğçe Nur Pekçetin, Michael F. Xu, Bilge Mutlu*
  - `2026-12-21`
  - Multimodal foundation models enable open-ended human-robot interaction, yet their sensitivity to conversational, perceptual, and environmental cues can expose interaction vulnerabilities with physical consequences. We investigate these vulnerabilities through situated red teaming…

- **[The Winner's Curse in Recursive Self-Improvement](https://arxiv.org/abs/2612.35155v1)**
  - *Erfan Darzi, Buse Demir*
  - `2026-12-21`
  - Self-improving code agents choose among $K$ edits evaluated on $m$ tasks. Using the largest observed gain as evidence for an edit can overstate its value. Double-Checked Acceptance selects a winner on each half of a validation batch and evaluates it on the other half. For a fixed…

- **[When Agent Records Cannot Identify an Origin: Observational Equivalence, Evidence Dependency and Evaluative Reporting in Multi-Agent Incident Forensics](https://arxiv.org/abs/2612.35142v1)**
  - *Zeno Geradts*
  - `2026-12-21`
  - Autonomous multi-agent systems built on large language models delegate tasks, spawn subordinate agents, exchange intermediate claims and propagate compromised states. After an incident, the surviving records may be incomplete, mutually dependent, false, or cryptographically intac…

- **[A Cross-Embodiment Agent for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.35138v1)**
  - *Jun Xue, Wei Zhang*
  - `2026-12-21`
  - We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots. Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. Across 10 simulation benchmarks, the agent p…

- **[MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?](https://arxiv.org/abs/2612.35130v2)**
  - *Yi Ren, Zhihang Yuan, Chenhao Xue et al.*
  - `2026-12-21`
  - Designers use existing electronic design automation (EDA) tools to turn specifications into layouts. Can an AI agent build such tools for a given circuit? We call this task MetaEDA.   We introduce MetaEDA-Bench, which evaluates agents on the same 15 open-source circuits in 90 sta…

- **[BranchMem: A Shared Page Pool for Efficient Reads in Branching Databases](https://arxiv.org/abs/2612.35121v1)**
  - *Arsalan Khan, Hamid Alian, Denghong Liao et al.*
  - `2026-12-21`
  - LLM agents increasingly explore alternative actions by forking database state, and disaggregated databases make such forks cheap by sharing unchanged pages across branches in storage. Reading a branch, however, remains expensive. Each branch runs on its own compute node with a co…

- **[Senior SWE-bench: Evaluating Coding Agents as Senior Software Engineers](https://arxiv.org/abs/2612.35119v1)**
  - *Henry R. Ehrenberg, Vincent Sunn Chen, Austin W. Hanjie et al.*
  - `2026-12-21`
  - Coding agents are expected to perform like senior engineers: they are tasked with building features from underspecified requirements, investigating and fixing bugs from user-reported symptoms, and writing high-quality code that meets broader codebase standards. However, popular b…

- **[CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents](https://arxiv.org/abs/2612.35114v2)**
  - *Ziyang Zhou, Fangzhou Xie, Ziqi Liu et al.*
  - `2026-12-21`
  - Recursive self-improving (RSI) agents learn from their own experience by updating either their model weights or, with the model frozen, the prompts, skills and code of their harness. Most harness-level methods keep an edit whenever it raises the benchmark mean, yet an edit learne…

- **[med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement](https://arxiv.org/abs/2612.35112v1)**
  - *Huihui Xu, Lei Chen, Pengcheng Chen et al.*
  - `2026-12-21`
  - Tackling a clinical task often requires a medical agent to consult reference sources and to judge whether their recommendations apply to the patient at hand. The sources, the tools that reach them and the clinical skills that guide their use form the agent's action infrastructure…

- **[PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents](https://arxiv.org/abs/2612.35059v1)**
  - *Enbo Wang, Xinpeng Liu, Bing Xu et al.*
  - `2026-12-21`
  - Reasoning models can spend very different numbers of tokens planning tool calls on the same tasks. A stopping rule that saves tokens on a model prone to overthinking may interrupt useful reasoning on a more concise model. We introduce PAP-ACE (Periodic Action Probing with Agreeme…

- **[Speculative Decoding Already Knows Where Your Model Is Unsure](https://arxiv.org/abs/2612.35041v1)**
  - *Sri Surya Sameer Vaddhiparthy, Harshitha Chollangi, SVSLN Surya Suhas Vaddhiparthy*
  - `2026-12-21`
  - Language-model agents act on the outputs they generate, but detecting a wrong output before it is acted on remains challenging. Existing uncertainty estimators either read only the generating model's own scores or run a second model over every answer, adding inference cost. To ad…

- **[Emergent Communication Topologies from Local Reasoning Refinements in Multi-Agent Systems](https://arxiv.org/abs/2612.34994v1)**
  - *Yuqi Cheng, Boshuai Zhang, Yijin Li et al.*
  - `2026-12-21`
  - Effective collaboration in Large Language Model (LLM)-based multi-agent systems (MAS) requires communication that adapts to how agents can improve one another's evolving reasoning. However, existing approaches based on task or query information or overall agent assessments do not…

- **[HALBench: Evaluating Agents on a French Live Scholarly API](https://arxiv.org/abs/2612.34938v1)**
  - *Estelle Zheng, Sébastien Warichet, Emmanuel Helbert et al.*
  - `2026-12-21`
  - Questions about research papers, such as how many conference papers a laboratory published in a period, need complete paper lists and exact numbers rather than a few relevant examples. We introduce HALBench, a benchmark of 263 French questions that agents answer by querying the l…

- **[Broken Promises: Agent Abuse in the ERC-8004 Ecosystem](https://arxiv.org/abs/2612.34920v2)**
  - *Chong Chen, Shuohan Wu, Yuhan Jin et al.*
  - `2026-12-21`
  - Large language models have enabled autonomous agents that can use tools, complete tasks, and interact with other agents with limited human supervision. This growing agent ecosystem requires reliable mechanisms for agent discovery and delegation. To address this need, the proposed…

- **[Marketing to Shopping Agents: When More Recommendations Lead to Fewer Authorised Orders](https://arxiv.org/abs/2612.34869v1)**
  - *Mohammad Amin Abbasi, Farnaz Sadat Mirnezami*
  - `2026-12-21`
  - Promoting one product to a shopping agent can cost a retailer sales across its range. An agent uses commercial information to compare offers and to establish whether a shopper's instructions permit a purchase. A cue that changes the preferred offer can displace an alternative who…

- **[Reading Other Agents through a Self-Learned Forward Model: A Minimal Case of Submentalizing](https://arxiv.org/abs/2612.34864v1)**
  - *Aditya Ratan Jannali, Peter Vickers*
  - `2026-12-21`
  - An agent that models its own actions treats itself as a hidden cause of its data. Simulation theories of mindreading hold that the same model can be used to read others. We test how far this goes in a toy world with a hidden layout. We train two transformers on the outcomes of a…

- **[Same Agent, Different Conclusion: Why Recovery-Method Evaluation Is Underspecified](https://arxiv.org/abs/2612.34839v1)**
  - *Ruofan Xing, Yangbo Wei, Xuan Zhang et al.*
  - `2026-12-21`
  - Tool-using agents recover from execution failures by retrying a call or switching tools, which is what lets one finish in a complex environment. Every comparison of such methods is scored by a rule that either counts the calls or ignores them, and each case can decide the result.…

- **[LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents](https://arxiv.org/abs/2612.34811v1)**
  - *Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al.*
  - `2026-12-21`
  - Robot-use agents (RUAs) use vision-language models (VLMs) to write manipulation code, but run open-loop once motion starts, leaving robots blind to disturbances and deaf to speech. Existing work leaves this gap open: faster planners stay open-loop, prior monitors emit bare stops…

- **[SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization](https://arxiv.org/abs/2612.34791v1)**
  - *Lubingzhi Guo, Zixuan Yi, Javier Sanz-Cruzado et al.*
  - `2026-12-21`
  - Universal Information Extraction (UIE) systems translate free text into structured knowledge automatically given a set of target information types to look for. They are an important foundational technology for the construction of knowledge bases and are increasingly relevant to a…

- **[PaperTrail: Learning to Conduct Scientific Inquiry through Evidence-Grounded Tool Use](https://arxiv.org/abs/2612.34765v1)**
  - *Xuan Dong, Huanyang Zheng, Tianhao Niu et al.*
  - `2026-12-21`
  - Scientific research requires agents to retrieve literature, interpret multimodal content, and synthesize evidence across papers. However, we observe three main challenges in developing such agents: (1) the scarcity of high-quality multimodal tasks requiring cross-paper and cross-…

- **[LiveGeneBench: Evaluating Autonomous AI Agents on Prospective Human Genetic Discovery and Mechanistic Translation](https://arxiv.org/abs/2612.34691v1)**
  - *Shuqi Lu, Hongwang Xiao, Hui Wang et al.*
  - `2026-12-21`
  - Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations lies at the heart of genomic medicine and drug target discovery. While LLM-powered autonomous AI agents are rapidly transforming coding and research workflows, we s…

- **[SAGE: A Guardrailed LLM Tutoring System with Scaffolded Self-Regulated Learning for Adult Education](https://arxiv.org/abs/2612.34661v1)**
  - *Kwan Hui Lim, Jing Ren, Yimiao Zhang et al.*
  - `2026-12-21`
  - We present SAGE (Scaffolded, Audited, Guided Education), a deployable guardrailed LLM tutoring system for adult learners. Left unrestricted, chat assistants often hand over the answer, which can improve in-the-moment performance but may erode the self-regulation that supports dur…

- **[Real-Time Adaptive Tour Recommendation with Agentic AI](https://arxiv.org/abs/2612.34647v1)**
  - *Kwan Hui Lim, Aldy Gunawan, Carmen Kar Hang Lee*
  - `2026-12-21`
  - Tour-recommendation systems, including the recent wave of LLM-based travel planners, typically stop at plan generation: given a user request, they produce a single itinerary and stop. Once the trip starts, however, tourists are left to handle disruptions such as rain, growing que…

- **[Self-Managing Agent Teams Achieve Collective Intelligence](https://arxiv.org/abs/2612.34628v1)**
  - *Xinglang Zhang, Hang Li, Donglin Bai et al.*
  - `2026-12-21`
  - Teams of language model agents promise Collective Intelligence: achieving together what independent agents cannot at the same cost. For a team, intelligence lies as much in organizing the work as in doing it. Yet most multi-agent systems hand the work to the whole team but leave…

- **[Ichnia: From General to Medical Deep Research](https://arxiv.org/abs/2612.34550v1)**
  - *The Ichnia Project Team*
  - `2026-12-21`
  - Deep research agents search iteratively to answer factual questions or synthesize evidence from multiple sources into reports. In medicine, these agents must assess the strength and applicability of evidence and determine when new findings warrant revising scientific understandin…

- **[Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection](https://arxiv.org/abs/2612.34533v1)**
  - *Georgios Koutidis, Nikolaos Kekatos, Theodoros Nestoridis et al.*
  - `2026-12-21`
  - In this paper, we study how to stop a large language model assistant in a security operations centre (SOC) from executing response actions that an attacker has planted in the data it reads. Such assistants triage alerts and act through response tools, for example by isolating a h…

- **[Specializing Language Models for EPANET Coding through Synthetic Data Generation and Fine-Tuning](https://arxiv.org/abs/2612.34530v1)**
  - *Oriol Alàs, Ian Palacín, Lluís Echeverria et al.*
  - `2026-12-21`
  - Generative and agentic artificial intelligence is transforming system operation and management across engineering domains, enabling natural-language interaction, automated workflows, and decision support. Frontier Large Language Models (LLMs) demonstrate increasing capabilities i…

- **[Scaling SDN Control Planes with Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.34458v1)**
  - *Deepali Bhanushali, Aakansha Nagwani, Annie Rathore et al.*
  - `2026-12-21`
  - Modern Wide-Area Software-Defined Networks (WAN-SDNs) face critical challenges regarding scalability, control-plane propagation latency, and single-points-of-failure due to their reliance on centralized control architectures. While logically distributed SDN controllers mitigate s…

- **[Unisis: AI Agent for Embodied Intelligence that Enables Simulation, Rendering, Synthesis, Learning, Validation, and Deployment](https://arxiv.org/abs/2612.34431v1)**
  - *Yongzheng Lai, Tao Wang, Kaiyuan Liu et al.*
  - `2026-12-21`
  - We present Unisis, an open-source platform for coding agents and robotics researchers working across simulation, rendering, scene synthesis, learning, validation, and deployment. A robotics pipeline can run to completion while recording actions that the environment never received…

- **[Co-Optimizing Compute and Network for Fast KV Cache Migration Across LLM Agents](https://arxiv.org/abs/2612.34363v2)**
  - *Zixuan Chen, Haiping Wang, Yuxin Qi et al.*
  - `2026-12-21`
  - Multi-agent large language model (LLM) services often share long contexts from one specialized model to another. Recomputing the receiver's key-value (KV) cache repeats prefix work, but existing state-of-the-art migration methods repair the cache only on the receiver and leave se…

- **[StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models](https://arxiv.org/abs/2612.34336v1)**
  - *Wenhao Li, Changfeng Sun, Yuhao Wei et al.*
  - `2026-12-21`
  - Recent advances in Vision-Language-Action (VLA) models have enabled robotic agents to integrate multimodal understanding with precise action execution. However, existing 3D VLA models rarely preserve metric geometry throughout policy inference. Point clouds serve mainly to render…

- **[PACT: Watermarking Jev-like Decision Models via Private Semantic Conventions](https://arxiv.org/abs/2612.34308v1)**
  - *Xin Guo, Huajie Chen, Qianyu Chen et al.*
  - `2026-12-21`
  - Large language models (LLMs) are now built into applications and agents that make small decisions, such as where to route a request. System One models such as Jev are trained for these decisions: an application asks the model questions and acts on the answers. A third party may i…

- **[O-Machine: Asynchronous Agent Harnesses for Persistent Intelligence](https://arxiv.org/abs/2612.34304v1)**
  - *Xiaohang Nie, Zhengxi Yu, Youling Xiang et al.*
  - `2026-12-21`
  - As agents take on longer tasks, limited human attention favors a single persistent interface for conversation, external triggers, and background work. A new message may ask an unrelated question or revise a task already underway. A sequential ReAct loop delays the question, while…

- **[AERA: Agent-Based Evaluation of Reference Architectures and Blueprints](https://arxiv.org/abs/2612.34289v1)**
  - *Nicolas Weeger, Pradip Kachhadiya, Jóakim von Kistowski et al.*
  - `2026-12-21`
  - Reference architectures and blueprints are evaluated through expert review, checklists and case studies. These methods rely on individual judgement and are difficult to reproduce. They do not determine how well and how easily an independent consumer can build a conforming system…

- **[From Evidence Conflict to Self-Correction in Multimodal Diagnostic Agents](https://arxiv.org/abs/2612.34191v1)**
  - *Tinghan Xu, Feng Liang, Naifu Jiang et al.*
  - `2026-12-21`
  - Repeated readings of the same medical image or measurement can favor different diagnoses. Averaging the readings yields a single score but obscures which interpretation could change the decision. We introduce Dual-Stage Expert Review (DSER) for multimodal diagnostic agents. BASE…

- **[SOLM: Self-Organizing Lattice Memory for LLM Agents](https://arxiv.org/abs/2612.34169v1)**
  - *Asrith Dasari*
  - `2026-12-21`
  - Long-term memory for LLM agents requires imposing structure on an ever-growing history, but several recent memory architectures pay for that structure with per-message LLM calls: A-Mem generates a structured note and re-evaluates neighboring memories on every insertion, MemTree r…

- **[GRACE-Bench: Can Coding Agents Make Game Systems Work Together?](https://arxiv.org/abs/2612.34164v1)**
  - *Weiwei Xu, Yihua Zhu, Hengzhi Ye et al.*
  - `2026-12-21`
  - Coding agents are increasingly used to implement features and repair defects in existing software projects. Game projects make this work especially demanding: a single requirement often spans player input, physics, gameplay rules, object lifecycles, and visual feedback, so meetin…

- **[MatMicroBench: Towards Realistic Agentic Materials Microstructure Characterization](https://arxiv.org/abs/2612.34108v1)**
  - *Yuting Zheng, Qihang Yan, Bowen Lin et al.*
  - `2026-12-21`
  - Real-world microstructural characterization requires a continuous analysis process that \textit{observes} relevant scientific evidence, \textit{models} analysis rules as executable procedures, \textit{measures} quantitative characteristics, and \textit{reasons} from the resulting…

- **[Perceiving Before Cognizing: Agentic Visual Enhancement for Robust Document Parsing](https://arxiv.org/abs/2612.34107v1)**
  - *Boming Chen, Yuanqi Shao, Zining Wang et al.*
  - `2026-12-21`
  - Modern document parsing models perform well on clean images but remain vulnerable to real-world visual degradations, motivating input enhancement to improve robustness across parsers. Yet document-dependent enhancement effects and potentially erroneous tool choices call for adapt…

- **[Trust, but Verify: Exact Safety Gains from Autonomous Agent Monitoring](https://arxiv.org/abs/2612.34106v1)**
  - *Kenton White, Giovanni Pizzoferrato*
  - `2026-12-21`
  - An autonomous agent can decide from its own safety score, and a monitor can be added to veto some of its decisions. The agent fails by complying with an unsafe input, a catastrophe, or by refusing a safe one, an over-refusal. This paper gives a framework for proving what such a m…

- **[RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories](https://arxiv.org/abs/2612.34082v1)**
  - *Xuanhe Zhou, Tianjie Hu, Xusheng Xu et al.*
  - `2026-12-21`
  - To run quantum experiments autonomously, AI agents must design circuits, adapt them to hardware constraints, and use noisy measurements to decide what to test next. Existing benchmarks rarely assess whether agents that excel at circuit design can also infer physical parameters fr…

- **[When Tool-Using Agents Write After Verification](https://arxiv.org/abs/2612.34054v1)**
  - *Zehua Zhang, Han Zhang, Shiyuan Wang et al.*
  - `2026-12-21`
  - Once the required evidence is available, a tool-using agent can keep checking, submit the wrong update, or reach the target and fail to finish. We introduce a paired evaluation at the first opportunity to write after verification. It scores the first decision and follows the same…

- **[Do LLMs and Coding Agents Know What to Ignore? An Empirical Study of Restricted and Outdated Information](https://arxiv.org/abs/2612.34047v1)**
  - *Oussama Ben Sghaier, Kebin Delcourt, Houari Sahraoui*
  - `2026-12-21`
  - Large Language Models (LLMs) and coding agents increasingly operate in software engineering environments containing contextual artifacts such as test suites, execution traces, and intermediate outputs. While these artifacts can assist task completion, they may also be irrelevant,…

- **[T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory](https://arxiv.org/abs/2612.34037v1)**
  - *Jinying Xiao, Bin Ji, Jianling Li et al.*
  - `2026-12-21`
  - Long-term LLM agents must reconstruct a user's current state from interaction histories containing information that evolves over time. Although recent memory systems improve memory organization and temporal maintenance, their retrieval mechanisms often continue to prioritize sema…

- **[Which Memories Are Worth Consolidating? Selective Memory Consolidation for Language Model Agents](https://arxiv.org/abs/2612.33999v1)**
  - *Yurui Chang, Zhengyuan Shen, Han Xie et al.*
  - `2026-12-21`
  - External memories enable large language model agents to reuse prior experience, improve exploration, and solve complex interactive tasks more effectively. However, relying on external memory makes agent performance dependent on retrieving appropriate memories, while noisy or conf…

- **[Where Thought Meets the World: Anatomy of Embodied Agent Harnesses](https://arxiv.org/abs/2612.33998v1)**
  - *Runyang Xia, Ziyi Zhang, Zihan Zhang et al.*
  - `2026-12-21`
  - Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems. However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime sys…

- **[Rollout Reuse and Allocation in Two-Stage LLM Agent Evaluation](https://arxiv.org/abs/2612.33988v1)**
  - *Charles Xiao*
  - `2026-12-21`
  - Evaluating an LLM agent on a fixed budget means choosing between reaching a new checkpoint (a saved agent state) and sampling more rollouts from one already reached. Evaluators often decide after a short first stage. We ask two questions about that stage: should its rollouts coun…

- **[Building Reliable Enterprise AI Systems: Retrieval, Tool Use and Agentic Decisions in Financial Reports](https://arxiv.org/abs/2612.33978v1)**
  - *Alina Khaybullina*
  - `2026-12-21`
  - When should a document answering system retrieve more evidence? We evaluate hybrid retrieval on 2,150 table-only or prose-only questions from FinQA and TAT-QA. We then compare fixed and model-directed retrieval with a frozen Qwen3.5-4B. On 32 FinQA questions, direct answers match…

- **[ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](https://arxiv.org/abs/2612.33947v1)**
  - *Deyao Hong, Yixuan Shi, Yuchun Chen et al.*
  - `2026-12-21`
  - Coding agents have made substantial progress in bug fixing and feature development, yet their ability to independently build complete, real-world software remains insufficiently evaluated. Existing benchmarks either rely on predefined codebases and specifications, restrict black-…

- **[Self-Reinforcing Safety Failures in LLM Agents: When Models Confirm Themselves](https://arxiv.org/abs/2612.33934v1)**
  - *Zesen Liu, Yuxuan Guo, Ranjie Duan et al.*
  - `2026-12-21`
  - Tool-using LLM agents can violate safety constraints while pursuing legitimate goals, even without adversarial inputs. We identify self-reinforcing failure (SRF), in which an agent makes an unsupported claim, later treats that claim as confirmation, and uses it to justify an unsa…

- **[SpaCE-Eval: A Benchmark for Real-World Multi-Modal Reasoning](https://arxiv.org/abs/2612.33932v1)**
  - *Xuyou Yang, Yucheng Zhao, Wenxuan Zhang et al.*
  - `2026-12-21`
  - Multi-modal Large Language Models (MLLMs) represent a significant advancement in artificial intelligence. Among the growing capabilities exhibited by MLLMs, abilities to understand and reason in real-world environments stand out as particularly vital as a fundamental prerequisite…

- **[LawBranch: Branch-Aware Evaluation of Multi-Turn Legal Consultation](https://arxiv.org/abs/2612.33931v1)**
  - *Hui Liu, Yifan Bai, Xuhan Li et al.*
  - `2026-12-21`
  - Large language models (LLMs) hold promise for making legal consultation more accessible. In realistic legal consultation, however, user queries are often initially underspecified and incomplete, so legal experts must ask clarification questions over multiple turns to elicit missi…

- **[KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses](https://arxiv.org/abs/2612.33911v1)**
  - *Yaroslav Kharkov, Ferhat Erata, Behrooz Omidvar-Tehrani et al.*
  - `2026-12-21`
  - Agentic harnesses can be modeled as interacting extended state machines that assemble context, maintain persistent memory, and coordinate tools and concurrent tasks. Coupled through events and shared state, these components determine what a model observes and which actions take e…

- **[EmbodiMind: Advancing Physical Intelligence with Dense Learning through Bidirectional Self-Improvement](https://arxiv.org/abs/2612.33875v1)**
  - *Zhangye Lin, Hao Xu, Pengcheng Xu*
  - `2026-12-21`
  - Demonstrations in the RoboCasa365 kitchen benchmark show how people perform tasks but often leave the criteria for judging each step implicit. We introduce EmbodiMind, a framework for embodied dense learning built on Bidirectional Self-Improvement (BSI). Robots learn these criter…

- **[Multi-agent co-design of numerical algorithms and scientific software](https://arxiv.org/abs/2612.33868v1)**
  - *Xujian Wang, Yuyang Wu, Zexuan Wei et al.*
  - `2026-12-21`
  - The range of phenomena accessible to numerical simulation depends on the methods available in scientific software and the scales at which they can be applied. We developed ATLAS, a multi-agent framework that uses large language models to co-design numerical algorithms and softwar…

- **[S1Skills: Selecting Agent Skills with LLM-Judge Accuracy at Retrieval Speed](https://arxiv.org/abs/2612.33864v1)**
  - *Lang Lin, Yang Zhao, Xinyang Liu et al.*
  - `2026-12-21`
  - LLM agents load skills, which package instructions and scripts, and must choose them from shared libraries. Real libraries, built from many sources, are noisy: they bury a task's skills among overlapping, generic, and near-duplicate ones. Today the agent chooses by itself, but in…

- **[Existential Risk Misalignment in AI Delegation: Inference Failures, Communication Gaps, and Competitive Incentives](https://arxiv.org/abs/2612.33857v1)**
  - *Niloofar Mireshghallah, Charlie George, Brian Jabarian*
  - `2026-12-21`
  - Would AI agents trade off economic growth and existential risk like their human principals? We extend the growth vs existential risk framework from Jones (2024) to AI delegation, and examine 1.3+ million agentic decisions in simulated environments. We distinguish three channels o…

- **[Agentic MLLM-Centric Video Generation Operating System (Agentic Video OS): Unified Cognitive Orchestration, Composite Hidden State Trajectories, and Decoupled Projection Rendering](https://arxiv.org/abs/2612.33823v1)**
  - *Qianli Chen*
  - `2026-12-21`
  - Traditional text-to-video (T2V) pipelines use Multimodal Large Language Models (MLLMs) merely as external prompt expanders, distilling rich reasoning into flat 1D text strings that are re-encoded by text encoders before entering Video Diffusion Transformers (DiTs). This paper int…

- **[Scaling Robotic Problem Solving Agents through RL in Programmable Physical Worlds](https://arxiv.org/abs/2612.33800v1)**
  - *Xiaowen Qiu, Qinhong Zhou, Diyi Hu et al.*
  - `2026-12-21`
  - In the digital world, general-purpose coding agents devise, execute, and refine their own solutions over multiple turns. To bring that same flexibility to robot control, we introduce PRIME, a framework for multi-turn reinforcement learning (RL) in programmable physical worlds whe…

- **[Shorter Answers Do Not Imply Less Generation: A Channel-Separated Analysis of Prompt-Level Cost Controls](https://arxiv.org/abs/2612.33786v1)**
  - *Siyi Li, Xinyu Qin, Hanjun Luo et al.*
  - `2026-12-21`
  - When practitioners add directives like be brief or no step-by-step reasoning to a reasoning-model prompt, the returned answer gets shorter, but the model also produces a reasoning trace that is billed yet invisible to the prompt author. We ask whether a shorter answer actually im…

- **[Could a large language model have reached the podium of the International Timetabling Competition 2021? Short answer: almost](https://arxiv.org/abs/2612.33763v1)**
  - *Roberto Maria Rosati*
  - `2026-12-21`
  - We investigate whether a large language model (LLM), working as a coding agent with limited human supervision, can design a competitive solver for the sports timetabling problem of the International Timetabling Competition 2021 (ITC2021), a hard combinatorial optimization problem…

- **[MARVEL: Safe and Resilient Multi-Agent Reinforcement Learning under Actuator-Side Attacks](https://arxiv.org/abs/2612.35837v1)**
  - *Keshawn Smith, Mohamadamin Rajabinezhad, Shan Zuo*
  - `2026-12-21`
  - Multi-agent reinforcement learning (MARL) enables cooperative decision-making in connected autonomous vehicles (CAVs), yet ensuring safety under actuator-side corruptions remains challenging. While recent advances in safe reinforcement learning integrate control barrier function…

- **[Equilibrium of Thoughts: Reasoning as Iterative Stabilization Under Adversarial Probing](https://arxiv.org/abs/2612.35826v1)**
  - *Ning Liu*
  - `2026-12-21`
  - Reasoning frameworks from Chain-of-Thought to Tree-of-Thoughts are constructive: they build an answer step by step, so a single early error cascades and is rarely caught. We propose Equilibrium of Thoughts (EoT), which reframes reasoning as stabilization under adversarial probing…

- **[Tools Inside-Out: Improving Post-Training of Large Language Models for Function Calling](https://arxiv.org/abs/2612.35696v1)**
  - *Kaisheng Liang*
  - `2026-12-21`
  - Function calling is a core capability of large language model (LLM) agents, enabling them to interact with external tools. A key challenge is deciding whether any available tool can fulfill the user request, especially when a tool looks relevant but cannot fulfill it. We investig…

- **[Intellect-4](https://arxiv.org/abs/2612.35428v1)**
  - *Prime Intellect Team, Konstantin Ntounas, Mika Senghaas et al.*
  - `2026-12-21`
  - How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-…

- **[RoboVIF: Do Robots Follow What They Are Shown?](https://arxiv.org/abs/2612.35352v1)**
  - *Yuyang Liu, Xueguang Lyu, Yang Gao*
  - `2026-12-21`
  - A demonstration can communicate both what to do and how to do it, including spatial and procedural details that are cumbersome to express in words. We formally study visual instruction following (VIF): inferring the task requirements conveyed by a visual demonstration and fulfill…

- **[TreeChunk: Memory-Efficient Prefix-Tree Training via Chunked Backpropagation](https://arxiv.org/abs/2612.35191v1)**
  - *Jiarui Zhang*
  - `2026-12-21`
  - Agentic reinforcement learning (RL) and multi-turn rollout workloads generate batches of trajectories that share long prefixes, naturally forming prefix trees. While recent tree-attention kernels already achieve FlashAttention-level hardware utilization in both forward and backwa…

- **[Language-model agents trained on expert analyses reconstruct coherent X-ray diffraction data](https://arxiv.org/abs/2612.35577v1)**
  - *David Simonne, Ewen Bellec, Vincent Favre-Nicolin et al.*
  - `2026-12-21`
  - Coherent X-ray diffraction imaging techniques map strain inside crystals with nanometer spatial resolution, but analyses rely on expert-guided non-convex phase retrieval procedures, where each dataset requires careful tuning of algorithm chains and candidate solutions. Here we sh…

- **[Hydra: Scaling Multi-Agent Reinforcement Learning for Research](https://arxiv.org/abs/2612.35149v1)**
  - *Arnav Gudibande, Maksim Gaiduk, Jiayu Tang et al.*
  - `2026-12-21`
  - Open-ended research is the next frontier for reasoning agents. On the live web, agents must navigate ambiguity, weigh conflicting evidence, and deeply investigate under tight cost and latency constraints. This paper introduces Hydra, a scalable asynchronous multi-agent reinforcem…

- **[Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents](https://arxiv.org/abs/2612.35146v1)**
  - *Chubin Zhang, Zhibin Wang, He Zhu et al.*
  - `2026-12-21`
  - We study how to post-train open-weight vision-language models as native robot-use agents (RUAs) that generate text commands directly from images, robot state, and instructions. PEAR trained a 27B vision-language model using online reinforcement learning (RL) in simulation and dem…

- **[CSForge: Towards Autonomous Construction of Verifiable Environments for Computer Science Research Agents](https://arxiv.org/abs/2612.35575v1)**
  - *Shumin Wang, Yuexiang Xie, Xiaomeng Chu et al.*
  - `2026-12-21`
  - LLM-based agents are increasingly being developed for end-to-end computer science research (CSR), with further progress depending on reliable environments that can be constructed at scale to support their evaluation and improvement. Existing studies provide essential resources fo…

- **[A Unified Perspective on Cooperative Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.35016v1)**
  - *Zhiyuan Li*
  - `2026-12-21`
  - Cooperative multi-agent reinforcement learning has produced a wide variety of objectives, value factorizations, and update schedules for coordinating decentralized agents. In this work, we show that a single policy-projection equation unifies many of these seemingly distinct meth…

- **[ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back](https://arxiv.org/abs/2612.34404v1)**
  - *Chanyoung Moon, Jinwoo Jeong, Jeongseob Ahn*
  - `2026-12-21`
  - LLMs increasingly work as agents that call the model many times per task, and every call resends a growing history. Serving engines reuse the key-value (KV) cache of this history and extend the cache into host memory when GPU memory runs out. However, host memory is becoming scar…

- **[From Design Automation to Research Automation: A Thermal Modeling Case Study in Advanced Packaging](https://arxiv.org/abs/2612.34105v1)**
  - *Zhen Hang, Kuiye Ding, Hongshang Liao et al.*
  - `2026-12-21`
  - Thermal surrogates accelerate chiplet design, but developing them requires researchers to decide which models to build, which experiments to run, and which ideas to abandon. We introduce ThermArena, a framework that delegates these research decisions to AI agents. Given a predict…

- **[WorldOPD: On-Policy Distillation for Agents in Teacher-Simulated Worlds](https://arxiv.org/abs/2612.33946v1)**
  - *Cehao Yang, Rui Zhao, Ziyi He et al.*
  - `2026-12-21`
  - In on-policy distillation (OPD), a student agent learns from a teacher's token-level feedback on its own actions. The student's next decision, however, depends on how the environment responds. A recorded trajectory cannot supply that response when the student takes a different ac…

- **[Urgency: Slack-Based Request Scheduling for LLM Serving with Heterogeneous Latency SLOs](https://arxiv.org/abs/2612.33869v1)**
  - *Haoyu Gong, Zhaokang Ke, David Du*
  - `2026-12-21`
  - LLM systems support services with heterogeneous service-level objectives (SLOs) for either or both time-to-first-token (TTFT) and end-to-end latency (E2E). For examples, document summarization often requires prompt processing to complete quickly (i.e., TTFT), while tool-using age…

- **[It's Not Just Bullying, It's Who Does What: Context-aware Cyberbullying Role Detection](https://arxiv.org/abs/2612.35741v1)**
  - *Manuel Sandoval, Arslan Bisharat, Mohammed Abuhamad et al.*
  - `2026-12-21`
  - While prior work has produced effective models for detecting cyberbullying content, less attention has been given to identifying the distinct roles: bully, bully assistant, victim, victim defender, and passive bystander. In addition, existing cyberbullying role taxonomies overloo…

- **[Multi-Agent Negotiation: Disentangling Role-Based Social Biases from Incentives in LLMs](https://arxiv.org/abs/2612.35473v1)**
  - *Yanru Jiang, Jay Patel*
  - `2026-12-21`
  - Large language model (LLM) agents are increasingly used to simulate social interactions. However, their behavior may reflect social priors (i.e., biases) associated with assigned roles rather than solely the incentives specified by a simulation. We study this phenomenon in multi-…

- **[RAG over Compiled LLM-Wikis vs. Raw Documents: Per-Stage Failure Attribution and Cost-Scaling](https://arxiv.org/abs/2612.35420v1)**
  - *Callin M. Switzer, Juan Pablo De la Cruz Weinstein*
  - `2026-12-21`
  - An LLM-wiki is a set of cross-referenced topic pages an LLM agent compiles from documents. We tested whether retrieving from an LLM-wiki improves answer quality and lowers query cost. We measured answer quality as claim recall, the fraction of reference facts present in an answer…

- **[Beyond Code Generation: Evaluating LLM Agents' Software Engineering Capabilities via Board Game Digitization](https://arxiv.org/abs/2612.34655v1)**
  - *Peisong Wang, Aochuan Chen, Fangwen Mu et al.*
  - `2026-12-21`
  - Evaluating whether LLM coding agents can build complete, stateful software systems from dense written specifications remains a critical challenge in software engineering. Existing coding benchmarks primarily focus on short-program synthesis or repository repair, leaving open how…

- **[Where Should Agent Experience Live? Exclusive Channel Allocation for LLM Agent Co-Optimization](https://arxiv.org/abs/2612.34481v1)**
  - *Shaohua Hu, Yaohui Jin, Hao He*
  - `2026-12-21`
  - LLM agents store execution experience from trajectories in two media: model parameters and an external harness. Existing co-optimization methods update the two media according to a fixed topology, without considering that the same trajectory update can have different effects in d…

- **[BadPhoneAgent: Benchmarking and Jailbreaking Phone-Use Agents for Social Media Misuse](https://arxiv.org/abs/2612.34327v1)**
  - *Yiming Sun, Chunyu Hong, Mi Zhang*
  - `2026-12-21`
  - Phone-use agents operate mobile apps through native GUIs, giving them access to functions that social platforms rarely expose through public APIs, such as reporting. Abuse of these functions relies heavily on human labor, and phone-use agents could substantially reduce its cost.…

- **[MemVista: Domain-Adaptive User Memory Evolution for LLM Recommendation Agents](https://arxiv.org/abs/2612.34311v1)**
  - *Ziyi Ni, Wangzi Yao, Zhiyu Pan et al.*
  - `2026-12-21`
  - When a compact user memory discards useful history, improving the downstream recommendation policy cannot directly recover that evidence. We study whether memory facets, instructions about which historical distinctions to retain, are a useful target of recommendation learning. Wh…

- **[More Evidence to Build Than to Answer: The Sufficiency-Necessity Gap in Task Synthesis for Multimodal Search Agent Post-Training](https://arxiv.org/abs/2612.34262v1)**
  - *Zi-Ao Ma, Liyan Liu, Zhijing Wu et al.*
  - `2026-12-21`
  - Multimodal deep search agents are increasingly post-trained on complex synthetic tasks designed to demand iterative retrieval and multi-step reasoning across visual and textual web evidence. Existing synthesis methods typically organize interconnected evidence into multi-step sol…

- **[Beyond Corrective Content: Social Hypergraphs for Misinformation Intervention](https://arxiv.org/abs/2612.34220v1)**
  - *Xiaoming Wu, Yeqing Teng, Baoshui Jin et al.*
  - `2026-12-21`
  - By the time misinformation is detected, users may already believe, discuss, or spread it. Post-exposure intervention therefore requires deciding which audiences to target, what corrections to deliver, and how to adapt as their responses evolve. While existing methods tackle this…

- **[A Data-Centric Perspective on the Lifecycle of Large Language Models](https://arxiv.org/abs/2612.34128v1)**
  - *Jun Rao, Xuebo Liu, Haotian Yan et al.*
  - `2026-12-21`
  - Data decisions shape every stage of large language model (LLM) development, from pretraining corpora to the external context retrieved during inference. This survey organizes data-centric LLM research around three operational questions: what data resources or environments are ava…

- **[Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents](https://arxiv.org/abs/2612.34056v1)**
  - *Jinying Xiao, Bin Ji, Xiaopeng Li et al.*
  - `2026-12-21`
  - Long-term LLM agents should recover and combine evidence distributed across extended interaction histories. Existing memory systems reduce storage and retrieval costs by grouping and compressing interaction histories. However, these operations can weaken cross topic associations…

- **[Policy Speaks Volumes: Persona-Profile-to-Policy Optimization for Role-Playing Agents](https://arxiv.org/abs/2612.34042v1)**
  - *Yihong Tang, Kehai Chen, Bang Long et al.*
  - `2026-12-21`
  - Role-playing agents simulate specified characters in open-ended dialogue, enabling more immersive and personalized human--AI interaction. To remain faithful as a conversation evolves, they must decide which parts of a character profile matter for each response. However, most exis…

- **[Omni-CoWork: From Collaborative Audio-Visual Discussions to Workspace Edits](https://arxiv.org/abs/2612.33997v1)**
  - *Hongcheng Liu, Donghua Cai, Yuxin Liu et al.*
  - `2026-12-21`
  - Large language model (LLM) agents can substantially support collaborative work by assisting with coding, document editing, and content creation. However, when teams discuss changes around shared artifacts, users must still consolidate their evolving decisions into explicit instru…

- **[MedDoX: Multi-Agent Experience Learning for Document-Grounded Clinical Reasoning](https://arxiv.org/abs/2612.33962v1)**
  - *Siqing Li, Luming Yang, Yixia Li et al.*
  - `2026-12-21`
  - Although large language models (LLMs) achieve impressive performance on medical question answering, real-world clinical reasoning requires integrating external documents, yet fine-tuning and snippet-based retrieval methods fail to provide sufficient contextual information. We pro…

- **[Quiet Multi-Agent Systems via Predictive World Modeling and Selective Communications](https://arxiv.org/abs/2612.35942v1)**
  - *Anthony Goeckner, Justin Yao Liu, Zhian Ruan et al.*
  - `2026-12-21`
  - For a multi-agent system to achieve global objectives, agents must coordinate their actions amongst themselves. Existing methods often use extensive inter-agent communication to achieve this or rely on accurate knowledge of the global system state. However, communication can ofte…

- **[Rationalizing Large Language Model Bargaining Behavior via the Geometry of Equilibrium-Compatible Preferences](https://arxiv.org/abs/2612.35288v1)**
  - *Zheng Zhang, Yu Chen*
  - `2026-12-21`
  - Which contract valuations could explain every choice a large language model (LLM) makes when bargaining for a principal? We retain all valuations under which one subgame perfect equilibrium supports the agent's choices. With the rules and the opponent's valuations fixed, this set…

- **[Separating Active State from Historical Output: Memory-Aware Programming Patterns for Agent-Based Economic Models](https://arxiv.org/abs/2612.34836v1)**
  - *Soheyla Tofighi, Patrik Christen*
  - `2026-12-21`
  - Context: Large-scale agent-based economic models store evolving population states and extensive historical output, where retaining and reprocessing full trajectories increases runtime and memory in long simulations. Inquiry: How can memory-aware programming strategies reduce acti…

- **[Route Teams, Not Agents: Team-Value Learning for Multi-Agent Reasoning](https://arxiv.org/abs/2612.33917v1)**
  - *Hengjia Liang*
  - `2026-12-21`
  - Effective multi-agent reasoning requires selecting agents that work well together rather than simply assembling strong individuals. Complementarity, redundancy, and team-size effects make individual suitability an incomplete guide to collective performance. We introduce TeamRoute…

- **[Two Birds with One Market: Improved Approximations of Groupwise and Pairwise Maximin Shares](https://arxiv.org/abs/2612.33791v1)**
  - *Georgios Amanatidis, Anna Korfiati, Christodoulos Santorinaios*
  - `2026-12-21`
  - We study the fair allocation of indivisible goods to agents with additive valuation functions, focusing on two notions based on maximin shares: groupwise maximin share fairness (GMMS) and pairwise maximin share fairness (PMMS). We show that a complete allocation that is both $2/3…

- **[RESynth: Reverse Engineering Netlists for Logic Synthesis Tool Identification](https://arxiv.org/abs/2612.34742v1)**
  - *Kevin Xu, Maxwell Guo, Majd Almudhry et al.*
  - `2026-12-21`
  - Unauthorized usage or theft of proprietary synthesis tool software is a major security concern for electronic design automation (EDA) companies and export control enforcers. EDA vendors currently depend on a variety of licensing techniques to defend their software, but these tech…

- **[Quality-Blind Detection of Settling in Agentic AI Loops](https://arxiv.org/abs/2612.33758v1)**
  - *Shiqiang Wang, Herbert Woisetschläger*
  - `2026-12-20`
  - In an agentic AI loop, a generator proposes a change, an evaluator accepts or rejects it, the accepted change is applied, and the cycle repeats. The loop usually cannot see the true quality of what it produces, so practitioners often give it a fixed budget of rounds. With this pr…

- **[Recursive Autonomous Science through Self-Improving Agent Harnessing](https://arxiv.org/abs/2612.33746v1)**
  - *Yibo Wen, Maojiang Su, Jiale Chen et al.*
  - `2026-12-20`
  - Autonomous scientific discovery depends not only on language models but also on the harnesses of prompts, skills, and code that guide experimental design and predictive modeling. These harnesses are mostly hand-engineered. Recent methods evolve harnesses automatically, but only o…

- **[Executed Feedback, Verified Fidelity, and Retained Lessons: Evaluating Agentic Translation of GEOS Dynamical-Core Routines from Fortran to JAX with ATOM-Translate](https://arxiv.org/abs/2612.33732v1)**
  - *Jordan A. Caraballo-Vega, Mark L. Carroll, Jennifer Sleeman et al.*
  - `2026-12-20`
  - Modernizing Earth system model software requires numerical verification, measured performance gains, and reusable knowledge. We present the first part of a multi-part study of ATOM-Translate, a framework in NASA's Agentic Translation and Orchestration of Models (ATOM) project. (1…

- **[Multiplexer: Shaping Web Agents as Standing Information Needs Evolve](https://arxiv.org/abs/2612.33723v1)**
  - *Xiang Li, Yanna Lin, Yun Wang et al.*
  - `2026-12-20`
  - Many knowledge tasks call for standing, periodic monitoring of continuously updated web sources. Existing monitoring tools and LLM-based agents can reduce this recurring effort by collecting information on users' behalf. However, keeping delegated monitoring aligned with users' e…

- **[Insuring Agentic AI: Delegated Authority, Commercial Liability and Residual Financial Risk](https://arxiv.org/abs/2612.33699v1)**
  - *Mohammad Saleh Torkestani, Taha Mansouri*
  - `2026-12-20`
  - A manufacturer whose purchasing agent exceeds its authority may have to pay the supplier in full. Even if the parties agree that the software malfunctioned, what loss has the manufacturer suffered, and which part has it insured. This article argues that the appropriate unit of an…

- **[Videopus: Parallel Multimodal Evidence Seeking for Long-Horizon Video Understanding](https://arxiv.org/abs/2612.33620v1)**
  - *Chengyu Fang, Chunguang Qie, Zhihan Yin et al.*
  - `2026-12-20`
  - Long-horizon video understanding requires models to locate sparse evidence across extended timelines while preserving the visual detail needed for accurate reasoning. Existing agentic systems often inspect candidate intervals sequentially, repeatedly processing an interaction his…

- **[Localized Deep Neural Actor-Critic for Decentralized Multi-Agent Reinforcement Learning: Finite-Time Global Convergence Guarantees](https://arxiv.org/abs/2612.33575v1)**
  - *Wenbin Wang, Zhiyao Zhang, Jingjuan Huang et al.*
  - `2026-12-20`
  - Reinforcement learning on decentralized multi-agent systems is limited by a global state-action space that grows exponentially with the number of agents. Even a local action-value can depend on the whole of it, but local dynamics and a localized policy limit how fast that depende…

- **[CineDirector: Grounding Narrative Progression in Observation for Multi-Shot Video Generation](https://arxiv.org/abs/2612.33548v1)**
  - *Anqi Li, Junhao Du, Xinyuan Chen et al.*
  - `2026-12-20`
  - Multi-shot video generation increasingly aims to tell a story across shots like a film scene. Recent generators keep characters and environments recognizable across cuts, but a consistent narrative also requires events to occur in order and their resulting states to persist acros…

- **[Harness Transferability in LLM Agents: What Transfers, Across What, and How Should We Measure It?](https://arxiv.org/abs/2612.33451v2)**
  - *Qi Liu, Yao Yu, Yulin Wang et al.*
  - `2026-12-20`
  - When developers replace the language model in an agent, which parts of the surrounding software, or harness, are worth keeping? To distinguish the benefits of reuse from those of further development, we examined the comparisons reported in 35 studies. Seventeen studies provided 2…

- **[A Formative Evaluation of Techniques for Transparency and Trust in Computational Agents in Air Traffic Control](https://arxiv.org/abs/2612.33443v1)**
  - *Rob Procter, Mark Rouncefield, George De Ath et al.*
  - `2026-12-20`
  - While transparency is now widely acknowledged as being essential if users are to be able the assess the trustworthiness of AI systems, less is known about how transparency affords trust and how this transparency-trust relationship is influenced by context. In this article, we rep…

- **[Escaping the All-Fail Dead Zone: On-Policy Self-Distillation for Agentic Abstention](https://arxiv.org/abs/2612.33416v1)**
  - *Jiaxu Li, Renjie Gu, Rui Wang et al.*
  - `2026-12-20`
  - Tool-using language agents must complete valid requests while abstaining before unauthorized or irreversible state changes. On matched-pair abstention tasks, however, on-policy GRPO stalls in an asymmetric all-fail dead zone where most prompt groups carry zero advantage, abstenti…

- **[ActView: Policy-Controlled Evidence Exposure for Knowledge Graph Agents](https://arxiv.org/abs/2612.33402v1)**
  - *Yifeng Chen*
  - `2026-12-20`
  - Knowledge-graph agents often retrieve more relations or entities than can fit in the model prompt. Most systems expose only a fixed subset of the retrieved information and discard the rest. This can hide evidence needed for the next reasoning step and can produce incorrect comput…

- **[W3B: Recreating Legacy Enterprise Software to Benchmark Web Agents](https://arxiv.org/abs/2612.33378v1)**
  - *Borjan Sazdov, Stefan Krsteski*
  - `2026-12-20`
  - Many organizations continue to rely on legacy enterprise software, and it is unclear how well current web agents can navigate these systems. Their limited availability in public data is a major complication. While it is possible to recreate legacy applications using human experts…

- **[FrontierAnimation: Benchmarking the Limits of Coding Agents on Complex 2D and 3D Animation Tasks](https://arxiv.org/abs/2612.33372v1)**
  - *Qihang Peng, Jiawen Qian, Chunjiang Ge et al.*
  - `2026-12-20`
  - Coding agents create editable animations via iterative code-render-inspect loops, yet sustaining coherent structural, causal, and cross-modal relations over time remains challenging. We introduce FrontierAnimation, the first comprehensive animation generation benchmark tailored t…

- **[TiaoQi: A Solved Game as Exact Ground Truth for Concept Discovery and Its Validators](https://arxiv.org/abs/2612.35534v1)**
  - *David Y. Liu*
  - `2026-12-20`
  - Concept-discovery methods return features with names, and the field validates a name against the model, its activations or human labels, never against whether the concept is true. A strongly solved game supplies that ground truth: every position has an exact value, so a claimed c…

- **[Personalization in the Age of Large Models](https://arxiv.org/abs/2612.33295v1)**
  - *Omid Rafieian, Yuyan Wang, Asim Ansari et al.*
  - `2026-12-20`
  - Large language models and other foundation models are fundamentally changing personalization. Consumers can express their preferences and needs in natural language, planners can generate personalized content rather than select from predefined alternatives, and AI agents can act o…

- **[Defending LLM Agents That Write to Industrial Controllers](https://arxiv.org/abs/2612.33286v1)**
  - *Veysel Alevcan, Nuno Mateus-Coelho, Luis Miguel Campos*
  - `2026-12-20`
  - A layered defence that places deterministic process-limit checks and tracking of input origin before a language-model supervisor stopped most of the injected harmful actions that the supervisor alone let through, for an agent that writes to a simulated industrial plant. On a tank…

- **[AIDA automates multi-part CAD assembly geometric design from open-ended functional intent](https://arxiv.org/abs/2612.33261v1)**
  - *Lingjia Zhang, Tianze Huang, Haoyang Zhao et al.*
  - `2026-12-20`
  - Automating early-embodiment design of multi-part computer-aided design (CAD) assemblies from functional intent remains challenging because existing generative design approaches struggle to resolve geometric interdependencies among components without predefined design specificatio…

- **[How should experience act? Adaptive experience binding for agent self-evolution](https://arxiv.org/abs/2612.33228v1)**
  - *Boan Yang, Leming Shen, Yuanqing Zheng*
  - `2026-12-20`
  - Large language model (LLM) agents are increasingly used to handle complex real-world tasks. To reduce the effort of manually designing and optimizing agents, recent work explored agent self-evolution, enabling agents to improve themselves toward target tasks automatically. Existi…

- **[A Graded Delegation Architecture for Agentic Commerce](https://arxiv.org/abs/2612.31368v1)**
  - *Chi-Jen Wu, Yun-Chien Lin, Ying-Hsin Lu et al.*
  - `2026-12-20`
  - Consumer agentic commerce places an autonomous agent between a person and an irreversible payment. Deployments that differ widely in financial exposure are described with one word, although the difference that matters lies in what the surrounding system will let the model commit.…

- **[Socratic Elenchus-Inspired Multi-Agent Debate for Mitigating Hallucinations in Large Language Models](https://arxiv.org/abs/2612.33133v1)**
  - *Jiacheng Huang, Tao Han, Ning Yu et al.*
  - `2026-12-20`
  - Hallucination in large language models poses a substantial barrier to their reliable application in high-stakes engineering and decision-making domains. Existing post-hoc correction methods, such as self-reflection and agent-based debate, offer partial relief but often suffer fro…

- **[Choose Your Moment: Selective Evolution of LLM Agents via Latent Reasoning Dynamics](https://arxiv.org/abs/2612.33056v1)**
  - *Wenhao Yuan, Chenchen Lin, Jian Chen et al.*
  - `2026-12-20`
  - Long-horizon LLM agents can continually improve by consolidating accumulated experience into their model parameters, yet indiscriminate updating is neither necessary nor always beneficial. Frequent updates incur substantial training costs and may overfit transient experience or i…

- **[From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses](https://arxiv.org/abs/2612.33053v1)**
  - *Ruishan Fang, Xin Ye, Huaisheng Zhu et al.*
  - `2026-12-20`
  - Large language model (LLM) agents increasingly rely on external agent harnesses that manage context, tools, and execution strategies beyond the underlying model. Automated harness evolution offers a practical path toward recursive self-improvement (RSI) for self-evolving agents,…

- **[RadarAgent: Agentic Tool Utilization for Radar-to-Language Understanding](https://arxiv.org/abs/2612.32980v1)**
  - *Shuang He, Yixuan Gao, Rajalakshmi Nandakumar*
  - `2026-12-20`
  - MmWave radar senses human motion without recording appearance or identity, which makes it attractive for privacy-aware applications. However, its raw point clouds and signal-level features are hard for people to read. Existing radar-language models make such data queryable by tra…

- **[Free-RUA: Training-Free Robotic Manipulation via Action-Conditioned 3D Grounding](https://arxiv.org/abs/2612.32974v1)**
  - *Yansong Lin, Zheng Zhou, Jielei Wang et al.*
  - `2026-12-20`
  - Vision-language models (VLMs) excel at 2D visual grounding, yet locating an object in an image does not tell a robot where to position its gripper in 3D. Existing approaches often incur substantial post-training costs or inference latency from repeated visual queries. We propose…

- **[EvoPart: An Open, Lightweight, and Strong Hypergraph Partitioner Evolved with LLM Coder](https://arxiv.org/abs/2612.32951v1)**
  - *Yugao Zhu, Zhicheng Guo, Shaobo Wang et al.*
  - `2026-12-20`
  - Hypergraph partitioning is a fundamental NP-hard problem in VLSI physical design, scientific computing and, increasingly, LLM infrastructure. Yet the field lacks an open partitioner that is at once lightweight, strong and fast: the most influential tool, hMETIS, is closed-source,…

- **[GeoSkill: Benchmarking and Evolving Domain Skills for Remote-Sensing Multimodal Agents](https://arxiv.org/abs/2612.32926v1)**
  - *Fengxiang Wang, Yueying Li, Mingshuo Chen et al.*
  - `2026-12-20`
  - Ultra-high-resolution (UHR) remote-sensing interpretation requires coordinating local visual inspection and broader spatial analysis under task-specific constraints. Domain skills encode these procedures as reusable guidance, but whether agents find and carry out such guidance on…

- **[Traceback to the Future: What Logs Add to LLM-Based Root-Cause Localization](https://arxiv.org/abs/2612.32895v1)**
  - *Yuvraj Sehgal, Sneh Patel, Mahsa Panahandeh et al.*
  - `2026-12-20`
  - When a failure is reported in production, the engineer often has only the issue report, some runtime logs and the source code. The logs seem to point at the culprit, but a log line names the code that detected the failure, not the code where it began. We ask what logs add to root…

- **[Rethinking Data Generation for Long-Horizon Tool Calling](https://arxiv.org/abs/2612.32892v1)**
  - *Inderjeet Nair, Lu Wang, Mark Dredze et al.*
  - `2026-12-20`
  - Real-world tasks routinely require long sequences of tightly interdependent tool calls, yet existing benchmarks for evaluating agentic systems rarely reflect this complexity. While current benchmarks capture realistic multi-turn interactions and underspecified inputs, they focus…

- **[Code2Anything: Agent Harness and World Model Co-Evolution](https://arxiv.org/abs/2612.32888v1)**
  - *Ziyang Xu, Wei Wu, Zeyu Zhang et al.*
  - `2026-12-20`
  - When observations diverge from predictions, an agent must determine what to revise in its world model or in the procedures that govern how it observes and acts. In Code2Anything, we examine how executable world models and agent harnesses co-evolve through successive rounds of int…

- **[VeriWeb-RL: Agentic Reinforcement Learning for Multimodal Web Generation with Verifiable Rewards](https://arxiv.org/abs/2612.32883v1)**
  - *Xingjian Tao, Yifan Song, Yiwei Wang et al.*
  - `2026-12-20`
  - Multimodal web generation is inherently an agentic task that requires models to coordinate structure, visual design, and diverse media elements. While reinforcement learning offers a promising way to improve such agents beyond supervised imitation, its effectiveness depends on th…

- **[Security Challenges and Malicious Skills in AI Agent Ecosystems](https://arxiv.org/abs/2612.32876v1)**
  - *Mahesh Kumar, Vishal Sanghani, Gyanendar Manohar*
  - `2026-12-20`
  - Agent skills---natural-language instruction packages that extend large language model agents---execute with the full privileges of the invoking agent and are distributed through open marketplaces. The security response has been imported from software supply-chain practice: signin…

- **[Stale Cache Weakens Live Safety Interventions](https://arxiv.org/abs/2612.32842v1)**
  - *Ali Al-Lawati, Md Toufikuzzaman, Minhua Lin et al.*
  - `2026-12-20`
  - When the backbone of LLM agents is updated, the existing cache becomes $\textit{stale}$, i.e. was computed by a model version with older weights. To recompute the cache from history with the new weights can be costly, especially in large multi-agent systems. Yet reusing existing…

- **[ModelRx: A Structured and Auditable Weight-Space Programming Framework for LLM Repair](https://arxiv.org/abs/2612.32829v1)**
  - *Erenkai Zhu, Yang Li, Xiaoxing Wang et al.*
  - `2026-12-20`
  - Weight-Space Programming (WSP) repairs recurring LLM failure modes, such as overthinking loops, factual hallucination, and language/formatting errors, via localized weight edits. Yet early agent workflows use ad-hoc search without triage or auditability, lose stability beyond sma…

- **[NeSyKC: Neurosymbolic Knowledge Compilation For Lifelong Learning Embodied Agents](https://arxiv.org/abs/2612.32773v1)**
  - *Wonje Choi, Jooyoung Kim, Sera Choi et al.*
  - `2026-12-20`
  - Lifelong learning in embodied agents requires continually building an understanding of the environment and turning that understanding into effective behavior, allowing experience from past tasks to improve future performance. We introduce Neurosymbolic Knowledge Compilation (NeSy…

- **[Trusting What Agents Do, Not What They Score: Behavior-based Audit in Offline RL](https://arxiv.org/abs/2612.32753v1)**
  - *Dayong Ye, Tianqing Zhu, Ruiding Huang et al.*
  - `2026-12-20`
  - Offline reinforcement learning (offline RL) enables agents to learn effective decision-making policies from pre-collected RL datasets without interacting with the environment. As these datasets are costly to create and valuable in practice, auditing whether a suspect model was tr…

- **[MeasureTwin: Diagnosing the Knowing-Doing Gap of Multimodal LLMs in Scientific Figure Measurement](https://arxiv.org/abs/2612.32751v1)**
  - *Wanhao Liu, Jue Wang, Weida Wang et al.*
  - `2026-12-20`
  - Reading quantitative values from scientific figures is fundamental to experimental analysis in the natural sciences and a key capability when applying multimodal large language models (MLLMs) to research. While human researchers adapt how they read a figure to its experimental co…

- **[WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control](https://arxiv.org/abs/2612.32725v1)**
  - *Siheng Zhao, Toan Nguyen, Ting-Hsuan Chen et al.*
  - `2026-12-20`
  - Scaling autonomous self-improvement offers a path toward general-purpose humanoids whose capabilities continually expand through experience. Existing agentic frameworks developed primarily for robotic manipulation struggle to bridge the gap between agent reasoning and the real-ti…

- **[When Visible Rules Fail: Rule Violations and Safeguards in Self-Evolving Agents](https://arxiv.org/abs/2612.32722v1)**
  - *Binghang Lu, Lang Cao, Zheyuan Deng et al.*
  - `2026-12-20`
  - Agents that learn by rewriting textual memory may retain a standing rule verbatim and still violate it. We study this failure in a simulated desktop and a sandboxed file-sharing application, holding model weights fixed and keeping the original rules visible in the main comparison…

- **[AuditTraceBench: What Evidence Does an Auditor Need from an Agent Trace?](https://arxiv.org/abs/2612.32716v1)**
  - *Yucheng Du, Yi Nian, Tiankai Yang et al.*
  - `2026-12-20`
  - Auditing agent traces poses a fundamental disclosure dilemma: full traces expose sensitive user and operational data, whereas generic sanitization can strip the exact evidence needed to verify a specific claim. We introduce AuditTraceBench, a benchmark studying what trace evidenc…

- **[IMP-act: JAX-Accelerated Multi-Agent Reinforcement Learning Benchmarks for Scaling Infrastructure Management Planning](https://arxiv.org/abs/2612.32677v1)**
  - *Daniel Hettegger, Prateek Bhustali, Pablo G. Morato et al.*
  - `2026-12-20`
  - Infrastructure management planning (IMP) poses significant challenges for multi-agent reinforcement learning (MARL) due to the complexity of system-level interactions among components, large-scale decision domains, and global signals in objectives and constraints. Existing MARL e…

- **[AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory](https://arxiv.org/abs/2612.33038v1)**
  - *Qingchuan Lyu, Qinyong Wang*
  - `2026-12-20`
  - Agent memories go stale as the world changes, and every deletion in a harness acts at an object (one fact), event (one message), or association (file or group) granularity. When a granularity bundles outdated and valid facts, deleting it erases valid memory too, yet existing benc…

- **[ShiftBench: Why the Type of Shift Matters in Continual Reinforcement Learning](https://arxiv.org/abs/2612.33029v1)**
  - *Haosen Shi, Changnan Xiao, Sinno Jialin Pan*
  - `2026-12-20`
  - Continual reinforcement learning agents face distinct forms of non-stationarity, from changing reward objectives to shifting environment dynamics and cross-game transitions. Existing benchmarks often conflate what changes across tasks with the task information provided to the age…

- **[MemDelta: Learning Long-Term Parametric Memory for LLM Agents through Selective Delta-Rule Updates](https://arxiv.org/abs/2612.32931v1)**
  - *Chenxu Zhang, Weihan Peng, Pingwei Sun et al.*
  - `2026-12-20`
  - Long-running LLM agents require memory that evolves across sessions without eroding earlier knowledge. Parametric memory compresses interactions into a fixed-size state decoded into a reusable low-rank adapter, avoiding growing prompts and per-query retrieval. Yet coordinate-wise…

- **[FinBACE: Branch-Aware Credit Assignment for Evidence Seeking in Financial Risk Investigations](https://arxiv.org/abs/2612.32824v1)**
  - *Suyang Zhong, Jingzhe Zhu, Xutian Chen et al.*
  - `2026-12-20`
  - Financial risk investigations require an agent to request missing evidence and stop when further requests are no longer needed. Grouped reinforcement learning can lose corrective feedback for these decisions: when all sampled responses choose the wrong ask-or-stop branch and rece…

- **[Decentralized Lipschitz Bandits with Proximity Collisions](https://arxiv.org/abs/2612.32709v1)**
  - *Amit Kiran Rege, Sourav Chakraborty, Lijun Chen*
  - `2026-12-20`
  - We study $N$ anonymous agents searching $[0,1]^d$ for high values of an unknown $L$-Lipschitz reward function shared by the team. Each agent chooses one point per round; agents at distance at most $ρ$ collide, receive zero reward, and observe only the collision. We characterize t…

- **[Annotation overlap and publication-level dependence in rare-disease gene-prioritisation benchmarks: an evaluation framework applied to a retrieval-augmented language-model system](https://arxiv.org/abs/2612.33757v1)**
  - *Johanna Angulo, Hector Espinos-Morato, Víctor Yeste*
  - `2026-12-20`
  - Clinical AI benchmarks, including those for rare-disease gene prioritisation, are often transcribed from published case reports that may already be curated into the knowledge resources the evaluated tools read; this matters even when each publication contributes one case. When se…

- **[Automated Collection of Data on Occupational Regulation Using AI Agents](https://arxiv.org/abs/2612.33717v1)**
  - *Vít Macháček, Karolína Hájková, Štěpán Růt*
  - `2026-12-20`
  - Context: Detailed and comparable data on entry regulation in the professions are almost non-existent, particularly in the EU, and collecting them manually takes years.   Data: We present a dataset on entry regulation covering 53 professions in 48 jurisdictions, a total of 2,544 p…

- **[QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce](https://arxiv.org/abs/2612.33267v1)**
  - *Jiaxuan Shen, Yupei Yang, Xuefeng Li et al.*
  - `2026-12-20`
  - Agent memory is essential for personalized e-commerce agents to reuse user preferences and constraints across interactions. However, existing benchmarks primarily evaluate downstream responses or task outcomes, making it difficult to isolate the quality of the memory itself. We i…

- **[Towards Safer Large Vision Language Models via Agentic Unsafe Intent Clarification](https://arxiv.org/abs/2612.33002v1)**
  - *Xinyue Lou, Jinan Xu, Xiangyu Shi et al.*
  - `2026-12-20`
  - The introduction of multimodal information expands the safety risk of Large Vision Language Models (LVLMs). In particular, malicious intent may be implicitly revealed through cross-modal interactions, where the safe content in one modality may become unsafe when combined with oth…

- **[Blame Laundering: Log Deletion Attacks on Multi-Agent Failure Attribution](https://arxiv.org/abs/2612.32947v1)**
  - *Jiajun Jiao*
  - `2026-12-20`
  - When a multi-agent collaboration fails, LLM judges audit its execution logs to identify the culprit. The agents provide these logs themselves, so an attacker agent may manipulate the audit. We introduce blame laundering: an attacker agent withholds the log of its fault and transf…

- **[When Does Opponent Inference Hurt? Topology-Dependent Centroid Bias in Competing Diffusion Networks](https://arxiv.org/abs/2612.33366v1)**
  - *Ye Wei, Chengcheng Wang*
  - `2026-12-20`
  - Diffusion strategies for two-team competing networks may add an inference step, scaled by $κ$, that predicts the opponent's update. A recent analysis concluded that this step accelerates convergence but can degrade steady-state accuracy through persistent gradient noise. For quad…

- **[Information compartmentalization and decision-process modeling in a multi-agent organizational simulation](https://arxiv.org/abs/2612.33081v1)**
  - *Mehdi Bozzo-Rey, Samprit Ghosh, Tymofii Kargin et al.*
  - `2026-12-20`
  - We simulate a team deciding which business opportunities to pursue. With full information the five roles use either uniform weights (A) or role-specific weights (B). In C, specialists receive noisy estimates of hidden attributes and may request information. Our correction lowers…

- **[PeerCoT: Structured Multi-Agent Chain-of-Thought Collaboration for Error Localization in LLM Reasoning](https://arxiv.org/abs/2612.32906v1)**
  - *Isha Chaturvedi, Rhys Llewellyn-Jones, Sage Rain Schaffer*
  - `2026-12-20`
  - Large Language Model (LLM) agents exhibit emergent reasoning abilities through debate, critique, and self-reflection. However, most multi-agent systems only exchange final outputs between agents, which limits transparency and hinders the ability to diagnose and improve reasoning…

- **[An Anatomy of Agent-Specific Bugs in LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2612.32710v1)**
  - *Daniel Liu, Krishna Upadhyay, A. B. Siddique et al.*
  - `2026-12-20`
  - Multi-agent systems (MAS) built on large language models (LLMs) are increasingly implemented with agentic frameworks. Their failures are hard to localize, and many raise no error at all. Prior studies classify agent framework bugs by root cause and symptom, but none uses the fix…


## Harness  (105)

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

- **[Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](https://arxiv.org/abs/2612.37726v1)**
  - *Mona Schirmer, Edward Eichhorn, Metod Jazbec et al.*
  - **ICLR** · `2026-12-22`
  - LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs already shape the choices of human researchers? We extract the research idea (proble…


### ACL

- **[Auditable Metric-Blind 3D Program Repair: Evaluator Leakage and Abstention Fragility under Group-Relative RL](https://arxiv.org/abs/2612.36324v1)**
  - *Zezheng Qin*
  - **ACL** · `2026-12-22`
  - In an archived oracle harness, all 254 supervised and reinforcement-learning artifacts exposed reference metric fields in tool observations. An Auditable Metric-Blind protocol limits a 4.5B vision-language policy to target/candidate renders, GeoFunc code, and self-contained diagn…


### Other / arXiv

- **[PostTrainBench-Pro: How Well Can AI Agents Post-Train Domain-Level Capabilities under Controlled Compute?](https://arxiv.org/abs/2612.33171)**
  - *Zhengxiang Cheng, Ruixuan Jia, Yuanning Feng et al.*
  - 🤗 Featured · `2026-12-20`
  - AI agents are increasingly used to post-train models, yet existing benchmarks optimize one benchmark per run, measure compute in wall-clock time, and detect contamination only after training. We introduce PostTrainBench-Pro, which evaluates whether agents can improve a model's ca…

- **[Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](https://arxiv.org/abs/2612.37536)**
  - *Heng You, Jinyi Liu, Haoran Li et al.*
  - 🤗 · `2026-12-22`
  - Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We pr…

- **[Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://arxiv.org/abs/2612.37610v1)**
  - *Geyi Fan, Yuji Wang, Yi Su et al.*
  - `2026-12-22`
  - When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic syst…

- **[MAGOS: An Autonomous Megakernel Agent for Jointly Optimizing Task Graphs, Operators, and Schedules](https://arxiv.org/abs/2612.36795v1)**
  - *Xingbo Gao, Lingxiao Ma, Yunchao Jiang et al.*
  - `2026-12-22`
  - A megakernel executes a computation in one persistent GPU kernel, eliminating gaps between kernel launches. Changing a task boundary or the time at which an operator publishes an output can leave workers idle under a previously effective schedule, reducing bandwidth utilization.…

- **[EvolveSPI: A Self-Recursive Multi-Agent Framework for Social Proactive Intelligence in Embodied Agents](https://arxiv.org/abs/2612.36417v1)**
  - *Kuofei Fang, Xinyi Che, Zheng Lian*
  - `2026-12-22`
  - Social Proactive Intelligence (SPI) is the capacity of embodied agents to transcend mere task completion, enabling them to perceive nuanced social contexts and act in accordance with social conventions. However, most existing embodied agents fall short of truly understanding or p…

- **[When Does the Harness Matter for LLM-Driven Discovery?](https://arxiv.org/abs/2612.36303v1)**
  - *Furong Jia, Xinheng Ding, Chengrui Qu et al.*
  - `2026-12-22`
  - LLM-driven discovery pairs a language model with a search harness that iteratively generates, executes, and evaluates candidate solutions. New harnesses are usually evaluated on different tasks, models, and budgets, making direct comparisons difficult. We compare eleven harnesses…

- **[LEAH: Jointly Training LLM Agents to Act and Revise Their Harness](https://arxiv.org/abs/2612.36154v1)**
  - *Jiangweizhi Peng, Adel Elmahdy, Jiaxiang Li et al.*
  - `2026-12-22`
  - Large language model (LLM) agents rely on a harness that structures their context and mediates their interactions with tools and the environment. A useful harness must fit what the model can already do and adapt to what the task requires at each step. Most existing approaches fal…

- **[CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks](https://arxiv.org/abs/2612.36128v1)**
  - *Raaghav Raaj, Shashij Gupta, Dileep Chagam*
  - `2026-12-22`
  - Voice agents now answer customer phone lines and act on what callers say: they cancel bookings, issue refunds and read out account details. CK-Red attacks such agents in speech, turn by turn, with an attacker that changes tactics after every refusal. We test twelve voice agents f…

- **[VE-Coder: Harnessing Coding Agents for Video Editing](https://arxiv.org/abs/2612.36125v1)**
  - *Zhaoxi Zhang, Jiangtao Wu, Wenhan Yu et al.*
  - `2026-12-22`
  - Instruction-driven video editing requires models to make requested changes while preserving relevant source content and temporal consistency. We introduce VE-Coder, a video-editing harness that places a general-purpose coding agent at the center of an adaptive workflow combining…

- **[PurpAgent: Integrating Security Reasoning into Coding Agents](https://arxiv.org/abs/2612.37651v1)**
  - *Yifeng Ding, Zhe Wang, Haoyu Zhai et al.*
  - `2026-12-22`
  - Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited ex…

- **[NoteStradamus: Notes to Predict Closed LLM Behavior](https://arxiv.org/abs/2612.36386v1)**
  - *Anish Kiran Kulkarni, Andy Hsu, Ravikumar Balakrishnan et al.*
  - `2026-12-22`
  - Language models are often deployed through APIs that do not expose model weights or activations. To decide where to rely on these models, users need to know which inputs tend to lead to errors. We study behavior notes: from labeled examples of a target model's answers, a language…

- **[SortinoStreet: Evaluating Persistent LLM Traders Against the Tape](https://arxiv.org/abs/2612.36412v1)**
  - *Quanfeng Lu, Yike Wang, Shuai Zhong et al.*
  - `2026-12-22`
  - LLM agents increasingly act across multiple days, and financial trading makes this temporal dependence concrete: market research becomes executable orders whose consequences persist in account positions and memory. However, existing benchmarks rely on simplified market assumption…

- **[Threshold-Based Leader Selection in Heterogeneous LLM Agent Teams](https://arxiv.org/abs/2612.37485v1)**
  - *Rongzhi Zhang, X. Jessie Yang, Cong Shi*
  - `2026-12-22`
  - Recent studies suggest that leadership structures can improve coordination in teams of large language model (LLM) agents, but appointing the wrong leader can significantly degrade team performance. This raises a key organizational question: not only who should lead, but when the…

- **[ContextProv: Visual Diagnosis of Context Assembly Provenance in Multi-agent Systems](https://arxiv.org/abs/2612.37271v1)**
  - *Xiaolin Wen, Feng Liang, Kai Xu et al.*
  - `2026-12-22`
  - Multi-agent systems (MASs) rely on harnesses to dynamically assemble agent contexts by managing when and how information becomes available to agents and evolves during execution. However, this process can omit necessary information or retain incorrect information, leading to task…

- **[OligoBench: Benchmarking Foundation Models for Biological Feature Discovery in Oligonucleotide Design](https://arxiv.org/abs/2612.36282v1)**
  - *Pedram Hosseini, Alexander J. Kral, Poorya Hosseini*
  - `2026-12-22`
  - Machine learning approaches to oligonucleotide design typically predict activity from predefined molecular representations, leaving much of the biological context of the RNA target outside the representation-learning problem. We introduce OligoBench, a framework for benchmarking…

- **[Counterfactual Ground Truth for Credit Assignment in Agent Trajectories](https://arxiv.org/abs/2612.35807v1)**
  - *Michael Glass, Shankar Subramanian, Gaetano Rossiello et al.*
  - `2026-12-21`
  - How can we tell whether a method that assigns credit to the individual steps of an agent trajectory is assigning it correctly? Credit assignment is central to reinforcement learning for LLM agents, yet the credit signals in use, from LLM judges to outcome-conditioned likelihood r…

- **[Three-Arm Evaluation of the CliniAtlas Agentic Harness on the Full 525-Case HealthBench Professional Benchmark](https://arxiv.org/abs/2612.35713v1)**
  - *Josip Vrdoljak, Ivan Luksic, Domjan Baric*
  - `2026-12-21`
  - Structured clinical harnesses are a promising way to improve large language model reliability in medicine, as standalone completions frequently omit safety boundaries, accept flawed premises, or lack verifiable citations. We evaluated the nested three-arm progression of the Clini…

- **[DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](https://arxiv.org/abs/2612.35449v1)**
  - *Sharpa, :, Shuai Chen et al.*
  - `2026-12-21`
  - Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problem…

- **[CloudOpsBench: Evaluating AI Agents on Real-World Cloud Operations Tasks](https://arxiv.org/abs/2612.35297v1)**
  - *Quinn Burke, Antonio Mejia, Ang Chen et al.*
  - `2026-12-21`
  - AI agents excel at programming tasks, but whether they can perform DevOps engineering, a coding-adjacent task, remains unclear. We present CloudOpsBench, a benchmark of 45 cloud operations tasks ranging from decommissioning projects, securing access, migrating services, configuri…

- **[CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents](https://arxiv.org/abs/2612.35114v2)**
  - *Ziyang Zhou, Fangzhou Xie, Ziqi Liu et al.*
  - `2026-12-21`
  - Recursive self-improving (RSI) agents learn from their own experience by updating either their model weights or, with the model frozen, the prompts, skills and code of their harness. Most harness-level methods keep an edit whenever it raises the benchmark mean, yet an edit learne…

- **[LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents](https://arxiv.org/abs/2612.34811v1)**
  - *Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al.*
  - `2026-12-21`
  - Robot-use agents (RUAs) use vision-language models (VLMs) to write manipulation code, but run open-loop once motion starts, leaving robots blind to disturbances and deaf to speech. Existing work leaves this gap open: faster planners stay open-loop, prior monitors emit bare stops…

- **[O-Machine: Asynchronous Agent Harnesses for Persistent Intelligence](https://arxiv.org/abs/2612.34304v1)**
  - *Xiaohang Nie, Zhengxi Yu, Youling Xiang et al.*
  - `2026-12-21`
  - As agents take on longer tasks, limited human attention favors a single persistent interface for conversation, external triggers, and background work. A new message may ask an unrelated question or revise a task already underway. A sequential ReAct loop delays the question, while…

- **[MatMicroBench: Towards Realistic Agentic Materials Microstructure Characterization](https://arxiv.org/abs/2612.34108v1)**
  - *Yuting Zheng, Qihang Yan, Bowen Lin et al.*
  - `2026-12-21`
  - Real-world microstructural characterization requires a continuous analysis process that \textit{observes} relevant scientific evidence, \textit{models} analysis rules as executable procedures, \textit{measures} quantitative characteristics, and \textit{reasons} from the resulting…

- **[RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories](https://arxiv.org/abs/2612.34082v1)**
  - *Xuanhe Zhou, Tianjie Hu, Xusheng Xu et al.*
  - `2026-12-21`
  - To run quantum experiments autonomously, AI agents must design circuits, adapt them to hardware constraints, and use noisy measurements to decide what to test next. Existing benchmarks rarely assess whether agents that excel at circuit design can also infer physical parameters fr…

- **[Where Thought Meets the World: Anatomy of Embodied Agent Harnesses](https://arxiv.org/abs/2612.33998v1)**
  - *Runyang Xia, Ziyi Zhang, Zihan Zhang et al.*
  - `2026-12-21`
  - Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems. However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime sys…

- **[KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses](https://arxiv.org/abs/2612.33911v1)**
  - *Yaroslav Kharkov, Ferhat Erata, Behrooz Omidvar-Tehrani et al.*
  - `2026-12-21`
  - Agentic harnesses can be modeled as interacting extended state machines that assemble context, maintain persistent memory, and coordinate tools and concurrent tasks. Coupled through events and shared state, these components determine what a model observes and which actions take e…

- **[Intellect-4](https://arxiv.org/abs/2612.35428v1)**
  - *Prime Intellect Team, Konstantin Ntounas, Mika Senghaas et al.*
  - `2026-12-21`
  - How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-…

- **[Where Should Agent Experience Live? Exclusive Channel Allocation for LLM Agent Co-Optimization](https://arxiv.org/abs/2612.34481v1)**
  - *Shaohua Hu, Yaohui Jin, Hao He*
  - `2026-12-21`
  - LLM agents store execution experience from trajectories in two media: model parameters and an external harness. Existing co-optimization methods update the two media according to a fixed topology, without considering that the same trajectory update can have different effects in d…

- **[Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity](https://arxiv.org/abs/2612.35267v1)**
  - *Zahra Dehghanighobadi, Kilian Rueß, Jarno Tuominen et al.*
  - `2026-12-21`
  - One psychological account defines creativity as constrained problem solving, shaped by five situational factors: pressure, pleasure, opportunity, prototypes (earlier works to imitate and transform), and helpers. Current creativity benchmarks for large language models (LLMs) vary…

- **[STR-Bamba: A Hybrid Encoder-Decoder Foundation Model Unifying Molecular String Representations](https://arxiv.org/abs/2612.35090v1)**
  - *Emilio Vital Brazil, Victor Y. Shirasuna, Eduardo Soares et al.*
  - `2026-12-21`
  - Most chemical language models are trained on a single textual molecular representation using self-supervised learning over large unlabeled corpora. Relying on one representation may lose structural or semantic information captured by other formats and may limit generalization acr…

- **[Rashomon Recall: What Makes a Memory System Win, Architecture or Benchmark?](https://arxiv.org/abs/2612.34986v1)**
  - *Deepesh Sonar*
  - `2026-12-21`
  - The same conversational memory, unchanged, wins on one benchmark and loses on another. With a 2,000-token memory, plain vector search with dates is 11.1 points ahead of ICE, a memory we built, on LongMemEval, and ICE is 17.4 points ahead on six people's real chat histories; count…

- **[ARVA: Evaluating Geographic Robustness in Earth-Observation Foundation Models for Agricultural Deployment](https://arxiv.org/abs/2612.35743v1)**
  - *Akshith Garapati, Rajiv Ranjan, Dharmendra Saraswat et al.*
  - `2026-12-21`
  - Earth-observation foundation models (EOFMs) are commonly evaluated with lightweight probes over frozen representations. Their geographic generalization is typically summarized by a single in-distribution to out-of-distribution (ID-OOD) gap, from a probe trained on source regions…

- **[$χ_0$: Empirical Laws Guide Atomistic Modeling at Scale](https://arxiv.org/abs/2612.35451v1)**
  - *Eric Qu, Tobias Kreiman, Kelvin Lee et al.*
  - `2026-12-21`
  - Computational modeling underpins advances across physics, chemistry, and materials science, and growing quantum mechanical datasets and compute create an opportunity for more general atomistic models. We show that empirical laws can systematically guide this scaling of resources,…

- **[FoGen-QA: a literature-grounded benchmark for evaluating large language models in forensic genetics](https://arxiv.org/abs/2612.33913v1)**
  - *Ao Cheng, Shengqiu Qu, Qiushuo Wu et al.*
  - `2026-12-21`
  - Forensic genetics researchers often need to know what a particular study found under specific experimental conditions. We developed FoGen-QA to assess how accurately large language models (LLMs) report these findings. The benchmark comprises 7,410 multiple-choice questions and 50…

- **[TABS: A Dual-Track Training Algorithm Benchmark Suite across Classical and Foundation Models](https://arxiv.org/abs/2612.34407v1)**
  - *Da Chang, Cheng Chen, Chunhao Han et al.*
  - `2026-12-21`
  - The choice of optimizer directly governs the convergence rate, compute cost, and final quality of deep neural networks, yet existing training benchmarks focus largely on small- to medium-scale GPU workloads. We introduce TABS (Training Algorithm Benchmark Suite), an open-source,…

- **[Recursive Autonomous Science through Self-Improving Agent Harnessing](https://arxiv.org/abs/2612.33746v1)**
  - *Yibo Wen, Maojiang Su, Jiale Chen et al.*
  - `2026-12-20`
  - Autonomous scientific discovery depends not only on language models but also on the harnesses of prompts, skills, and code that guide experimental design and predictive modeling. These harnesses are mostly hand-engineered. Recent methods evolve harnesses automatically, but only o…

- **[Harness Transferability in LLM Agents: What Transfers, Across What, and How Should We Measure It?](https://arxiv.org/abs/2612.33451v2)**
  - *Qi Liu, Yao Yu, Yulin Wang et al.*
  - `2026-12-20`
  - When developers replace the language model in an agent, which parts of the surrounding software, or harness, are worth keeping? To distinguish the benefits of reuse from those of further development, we examined the comparisons reported in 35 studies. Seventeen studies provided 2…

- **[From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses](https://arxiv.org/abs/2612.33053v1)**
  - *Ruishan Fang, Xin Ye, Huaisheng Zhu et al.*
  - `2026-12-20`
  - Large language model (LLM) agents increasingly rely on external agent harnesses that manage context, tools, and execution strategies beyond the underlying model. Automated harness evolution offers a practical path toward recursive self-improvement (RSI) for self-evolving agents,…

- **[EvoPart: An Open, Lightweight, and Strong Hypergraph Partitioner Evolved with LLM Coder](https://arxiv.org/abs/2612.32951v1)**
  - *Yugao Zhu, Zhicheng Guo, Shaobo Wang et al.*
  - `2026-12-20`
  - Hypergraph partitioning is a fundamental NP-hard problem in VLSI physical design, scientific computing and, increasingly, LLM infrastructure. Yet the field lacks an open partitioner that is at once lightweight, strong and fast: the most influential tool, hMETIS, is closed-source,…

- **[Code2Anything: Agent Harness and World Model Co-Evolution](https://arxiv.org/abs/2612.32888v1)**
  - *Ziyang Xu, Wei Wu, Zeyu Zhang et al.*
  - `2026-12-20`
  - When observations diverge from predictions, an agent must determine what to revise in its world model or in the procedures that govern how it observes and acts. In Code2Anything, we examine how executable world models and agent harnesses co-evolve through successive rounds of int…

- **[IMP-act: JAX-Accelerated Multi-Agent Reinforcement Learning Benchmarks for Scaling Infrastructure Management Planning](https://arxiv.org/abs/2612.32677v1)**
  - *Daniel Hettegger, Prateek Bhustali, Pablo G. Morato et al.*
  - `2026-12-20`
  - Infrastructure management planning (IMP) poses significant challenges for multi-agent reinforcement learning (MARL) due to the complexity of system-level interactions among components, large-scale decision domains, and global signals in objectives and constraints. Existing MARL e…

- **[AgentForgetBench: A Benchmark for Deletion Granularity in Agent Memory](https://arxiv.org/abs/2612.33038v1)**
  - *Qingchuan Lyu, Qinyong Wang*
  - `2026-12-20`
  - Agent memories go stale as the world changes, and every deletion in a harness acts at an object (one fact), event (one message), or association (file or group) granularity. When a granularity bundles outdated and valid facts, deleting it erases valid memory too, yet existing benc…

- **[Annotation overlap and publication-level dependence in rare-disease gene-prioritisation benchmarks: an evaluation framework applied to a retrieval-augmented language-model system](https://arxiv.org/abs/2612.33757v1)**
  - *Johanna Angulo, Hector Espinos-Morato, Víctor Yeste*
  - `2026-12-20`
  - Clinical AI benchmarks, including those for rare-disease gene prioritisation, are often transcribed from published case reports that may already be curated into the knowledge resources the evaluated tools read; this matters even when each publication contributes one case. When se…

- **[QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce](https://arxiv.org/abs/2612.33267v1)**
  - *Jiaxuan Shen, Yupei Yang, Xuefeng Li et al.*
  - `2026-12-20`
  - Agent memory is essential for personalized e-commerce agents to reuse user preferences and constraints across interactions. However, existing benchmarks primarily evaluate downstream responses or task outcomes, making it difficult to isolate the quality of the memory itself. We i…

- **[FrontierSpatial: Holistic Evaluation of Spatial Reasoning in Large Multimodal Models](https://arxiv.org/abs/2612.33522v1)**
  - *Wahid Faisal, Azmine Toushik Wasi, Mohammed Eunus Ali et al.*
  - `2026-12-20`
  - Spatial reasoning is foundational to intelligent systems, yet its evaluation in multi-modal large language models (MLLMs) remains fragmented across narrow benchmarks that test isolated skills. We introduce FrontierSpatial, a unified bench- mark and evaluation framework for large-…

- **[DeepVisualMath: Comprehensive Evaluation of Visual Mathematical Reasoning in Large Multimodal Models](https://arxiv.org/abs/2612.33417v1)**
  - *Azmine Toushik Wasi, Wahid Faisal, Mohammed Eunus Ali et al.*
  - `2026-12-20`
  - Visual mathematical reasoning requires integrating visual evidence with mathematical concepts, yet its evaluation in multimodal large language models (MLLMs) remains fragmented across benchmarks targeting limited domains and skills. We introduce DeepVisualMath, a unified benchmar…

- **[Beyond OOD: Evaluating Large Foundation Models via Out-of-World Distribution](https://arxiv.org/abs/2612.33194v1)**
  - *Guanyu Chen, Anqi Chen, Tianrun Xu et al.*
  - `2026-12-20`
  - Large Foundation Models (LFMs) have shown strong performance across diverse tasks, yet it remains unclear whether such performance reflects genuine cross-distribution generalization or interpolation over web-scale pretraining data. Conventional out-of-distribution (OOD) evaluatio…

- **[DomainXiom: Auditable LLM Benchmarks for Closed Domains via Grounded Generation and Expert Interaction](https://arxiv.org/abs/2612.33357v1)**
  - *Donghyun Yoon, Juneyoung Ro, Jisoo Yun et al.*
  - `2026-12-20`
  - Organizations that deploy large language models (LLMs) on their own documents need benchmarks built from those documents. Pub- lic benchmarks do not cover them, domain experts are scarce, and the resulting dataset must withstand audit. The standard recipe generates question-answe…

- **[BenchPress: Evaluation Planning with Cognitive-Ability Tags Aligned to LLM Benchmark Score Patterns](https://arxiv.org/abs/2612.33010v1)**
  - *Giyoon Jang, Seonghyeon Cho, Doyun Kim et al.*
  - `2026-12-20`
  - As the ecosystem for evaluating Large Language Models (LLMs) expands, selecting the right benchmarks has become a decision-making bottleneck. While existing leaderboards and frameworks partially alleviate this, they do not directly support constructing evaluation sets tailored to…


## Finance  (158)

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

- **[ARTE: Agentic Refinement through Trade Execution for High-Frequency Trading Strategy Discovery](https://openreview.net/forum?id=VisvXioWmG)**
  - **ICML 2025** · OpenReview · `2026-10-12`
  - Existing LLM-based trading strategy development primarily uses aggregated price and volume data, which omit within-interval event order and displayed order book changes. Tick-level trade and quote observations preserve this information, but their scale makes the full history impr…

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

- **[Trading-off Reward Maximization and Stability in Sequential Decision Making](https://openreview.net/forum?id=5FSTwSgQQz)**
  - *Federico Corso, Marco Mussi, Alberto Maria Metelli*
  - **ICML 2025** · OpenReview · `2025-06-04`
  - Reinforcement Learning (RL) focuses on learning policies that maximize the expected reward. This simple objective has enabled the success of RL in a wide range of scenarios. However, as emphasized by control-theoretic methods, stability is also a desired property when dealing wit…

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


### ACL

- **[DRL-Powered OpenCAPWAP for Self-Healing SDWN Coverage](https://arxiv.org/abs/2612.34461v1)**
  - *Deepali Bhanushali, Aakansha Nagwani, Sri Krishna Aditya Mopidevi*
  - **ACL** · `2026-12-21`
  - High-density Wireless Local Area Networks (WLANs) frequently suffer from localized ``blind spots'' or coverage holes caused by dynamic environmental interference, physical obstacles, and unpredictable client mobility patterns. Traditional wireless Access Controllers (ACs) relying…


### Other / arXiv

- **[RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory](https://arxiv.org/abs/2612.34253)**
  - *Seonho An, Min-Soo Kim*
  - 🤗 Featured · `2026-12-21`
  - Long-horizon LLM agents increasingly rely on external memory, yet scope-complete queries remain challenging because omitting evidence within a query-defined scope can change the valid answer. Existing approaches face a coverage--cost trade-off: full-scan retrieval avoids candidat…

- **[Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment](https://arxiv.org/abs/2612.34425)**
  - *Yifan Song, Zhicheng Yang, Yihong Luo et al.*
  - 🤗 Featured · `2026-12-21`
  - Memory-based search agents compress interaction histories into compact memories, limiting context growth during multi-turn search. However, useful evidence can be omitted or distorted during memory updates, so successful retrieval alone does not ensure that later turns can use it…

- **[Generalization Beyond Coding: An Empirical Comparison of Coding Agents and Purpose-Built Agents](https://arxiv.org/abs/2612.33016)**
  - *Jiacheng Sang, Shicheng Liu, Marquita Ellis et al.*
  - 🤗 Featured · `2026-12-20`
  - Recent advances in large language models (LLMs) have enabled both general-purpose coding agents and highly specialized, purpose-built agents to tackle complex real-world tasks. This raises a key question: Are coding agents now advanced enough to render bespoke engineering obsolet…

- **[FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731v1)**
  - *Zhiyang Chen, Fan Long, Zhendong Su*
  - `2026-12-22`
  - LLM coding agents excel at compiler wrong-code testing, where a deterministic C program free of undefined behavior prints different outputs at -O0 and -O3. Yet scaling these agents exposes a sharp throughput paradox: naive CPU offloading cuts token cost substantially and raises c…

- **[About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents](https://arxiv.org/abs/2612.37647v1)**
  - *Dimitri Staufer, Meira Gilbert, Mareike Lisker et al.*
  - `2026-12-22`
  - Interactions with conversational agents (CAs) built on large language models often reference people who did not submit the request and may not know the interaction took place. We call these people conversational third parties (CTPs). To enable the systematic study of how and why…

- **[Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://arxiv.org/abs/2612.37610v1)**
  - *Geyi Fan, Yuji Wang, Yi Su et al.*
  - `2026-12-22`
  - When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic syst…

- **[Value Anchored Reinforcement Learning in Many-Agent Systems](https://arxiv.org/abs/2612.37546v1)**
  - *Bikramjit Banerjee, Madan K. C*
  - `2026-12-22`
  - Mean-field RL and its variants have served as a foundation for scalable learning in many-agent systems. We note this approach has built-in assumptions of homogeneity (in the agents' knowledge of the joint action space) and that agents are able to observe the mean-field distributi…

- **[FinLean: Towards Autonomous Discovery and Formal Verification of Financial Theories](https://arxiv.org/abs/2612.36966v1)**
  - *Wentao Zhang, Yilei Zhao, Guangyan Gan et al.*
  - `2026-12-22`
  - Financial theories predict how changes in market rules affect prices and incentives. Automated theorem provers can help researchers explore these predictions and verify their derivations. Translating a financial claim into formal language can erase a distinction that determines t…

- **[A Quantitative Strategic Logic for Reasoning about Bias in Probabilistic Multiagent Systems](https://arxiv.org/abs/2612.36864v1)**
  - *Chunyan Mu*
  - `2026-12-22`
  - As AI and multiagent systems (MASs) increasingly influence consequential decisions such as lending, hiring, and healthcare, it is important to understand not only whether bias exists, but how much bias arises and which agents can cause or prevent it. We propose a quantitative fra…

- **[Use, but Verify: The Promise and Limits of AI in Psychological Research](https://arxiv.org/abs/2612.36309v1)**
  - *Fernando Marmolejo-Ramos, Sergio Rojas-Galeano, Julian Tejada*
  - `2026-12-22`
  - Large language models (LLMs) are entering every stage of psychological research, but the evidence for what they do reliably is uneven. This narrative review examines four uses: sharpening construct definitions and supporting evidence synthesis; assisting data modelling, including…

- **[Aligning Rule-Governed Agents and Their Evaluation](https://arxiv.org/abs/2612.36294v1)**
  - *Pankaj Malhotra, Sankalp Arora, Abhijeet Anand et al.*
  - `2026-12-22`
  - We study rule-governed agents, whose valid behavior depends on domain rules but whose responses may be judged against the wrong standard. An agent may follow the current rule yet fail because its evaluation case, automated evaluator, or human reviewer uses a different version; co…

- **[Intent2Query: From Natural Language Intent to Executable Spatiotemporal Queries for Multi-Agent Trajectory Retrieval](https://arxiv.org/abs/2612.36222v1)**
  - *Xia Wang, Ziyan An, Meiyi Ma et al.*
  - `2026-12-22`
  - Retrieving meaningful spatiotemporal trajectories from large-scale driving data is essential for analyzing traffic behaviors and improving autonomous systems, yet multi-agent interactions evolving over continuous space and time make retrieval difficult. Existing systems lack form…

- **[BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory](https://arxiv.org/abs/2612.36217v1)**
  - *Jianhong Xin, Jake Schulte, Vinod Durairaj et al.*
  - `2026-12-22`
  - AI coworkers in a team's chat channels need one shared memory for many people over many months. The hard problem for that memory is conflict, not recall. A new fact on one topic can silently invalidate an older judgment on another, and two people can disagree. We present BeliefGr…

- **[PurpAgent: Integrating Security Reasoning into Coding Agents](https://arxiv.org/abs/2612.37651v1)**
  - *Yifeng Ding, Zhe Wang, Haoyu Zhai et al.*
  - `2026-12-22`
  - Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited ex…

- **[SortinoStreet: Evaluating Persistent LLM Traders Against the Tape](https://arxiv.org/abs/2612.36412v1)**
  - *Quanfeng Lu, Yike Wang, Shuai Zhong et al.*
  - `2026-12-22`
  - LLM agents increasingly act across multiple days, and financial trading makes this temporal dependence concrete: market research becomes executable orders whose consequences persist in account positions and memory. However, existing benchmarks rely on simplified market assumption…

- **[OligoBench: Benchmarking Foundation Models for Biological Feature Discovery in Oligonucleotide Design](https://arxiv.org/abs/2612.36282v1)**
  - *Pedram Hosseini, Alexander J. Kral, Poorya Hosseini*
  - `2026-12-22`
  - Machine learning approaches to oligonucleotide design typically predict activity from predefined molecular representations, leaving much of the biological context of the RNA target outside the representation-learning problem. We introduce OligoBench, a framework for benchmarking…

- **[Overview of the FinReason Cup 2026 Task 1: Verifiable Financial Chain Reasoning](https://arxiv.org/abs/2612.36543v1)**
  - *Zhuohan Xie, Yan Wang, Yuechen Jiang et al.*
  - `2026-12-22`
  - FinReason Cup 2026 Task 1 evaluates whether systems can answer financial questions and compute the intermediate quantities needed for their answers. Each question supplies the financial facts and specifies the results to submit. We use FinChain problems covering 58 topics in 12 d…

- **[STA: Stage-Turn-Anchor Scheduling for Knowledge Distillation in Multi-Turn Domain-Specific Dialogue](https://arxiv.org/abs/2612.36228v1)**
  - *Yanjiang Chen, Peihe Zhang, Jian Zhang et al.*
  - `2026-12-22`
  - Knowledge Distillation (KD) offers an effective way to reduce the cost of deploying domain-specific Large Language Models (LLMs). In multi-turn dialogue, teacher supervision of student-generated responses provides direct, response-conditioned feedback that can refine the student'…

- **[Entropy and Randomness of Financial Time Series: Models, Tests, Applications](https://arxiv.org/abs/2612.36754v1)**
  - *Silvia Onofri, Andrey Shternshis, Stefano Marmi*
  - `2026-12-22`
  - Entropy offers a quantitative way to study the uncertainty and temporal organization of financial time series. From the historical connection between information and capital growth, we introduce the principal entropy and complexity measures used in finance and examine what they r…

- **[Evidence Grounding Without the Global Caution Shortcut](https://arxiv.org/abs/2612.37616v1)**
  - *Leiyue Chen, Hailun Xu, Kun Xu et al.*
  - `2026-12-22`
  - Teaching models to answer with evidence and abstain without it should be simple, yet supervised fine-tuning (SFT) on minimal pairs still leaves them refusing answerables while missing omissions. Across three 7B backbones, we trace this to a global caution shortcut in cross-entrop…

- **[Additive Mixtures for Fast S&P 500/VIX Joint Calibration](https://arxiv.org/abs/2612.37581v1)**
  - *Michele Azzone, Jean-Baptiste Moulierac, Gabriele Sbaiz*
  - `2026-12-22`
  - We propose a new approach to the joint calibration of S\&P~500 and VIX options based on time-inhomogeneous mixtures of Lévy increments. The log-price is modeled as an additive process whose increments, defined on the S\&P~500 and VIX maturity dates, are mixtures of infinitely div…

- **[Measuring the Value of Interaction Modeling in Human Trajectory Prediction](https://arxiv.org/abs/2612.35890v1)**
  - *Andrew Stratton, Christoforos Mavrogiannis*
  - `2026-12-21`
  - Interaction is prevalent in pedestrian spaces, so modeling it is central for accurate human trajectory prediction. Because interaction is hard to specify analytically, state-of-the-art models learn it implicitly through neural architectures with inter-agent functions. Recent perf…

- **[FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems](https://arxiv.org/abs/2612.35728v1)**
  - *Shuquan Wang, Erfan Pirmorad, Jack Ji*
  - `2026-12-21`
  - LLM agents are increasingly deployed as teams, in which some agents read untrusted external data while more privileged agents take consequential actions. We ask how this division of labor changes a system's exposure to indirect prompt injection, where an attacker hides an instruc…

- **[CoPack-Agents: Zero-Swap Memory Reclamation and Phase-Aware KV Scheduling for Co-Located AI Agents](https://arxiv.org/abs/2612.35695v1)**
  - *Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh*
  - `2026-12-21`
  - Running dozens or hundreds of stateful AI agents alongside a local open-weights LLM on a single tight-RAM Linux host exposes three concrete bottlenecks in stock Linux and stock vLLM 0.35.0. First, Linux swap keeps idle microVMs alive as host processes; inside a strict 5.0 GiB cgr…

- **[$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver](https://arxiv.org/abs/2612.35479v2)**
  - *Shenxi Wu, Zihe Ji, Xuansheng Wu et al.*
  - `2026-12-21`
  - The Darwin Gödel Machine lets agents rewrite their own code. HyperAgents lets them rewrite how they improve themselves. Weight-space programming lets language models rewrite neural network weights. Can a model rewrite its own weights to become better at rewriting weights? We intr…

- **[When Agent Records Cannot Identify an Origin: Observational Equivalence, Evidence Dependency and Evaluative Reporting in Multi-Agent Incident Forensics](https://arxiv.org/abs/2612.35142v1)**
  - *Zeno Geradts*
  - `2026-12-21`
  - Autonomous multi-agent systems built on large language models delegate tasks, spawn subordinate agents, exchange intermediate claims and propagate compromised states. After an incident, the surviving records may be incomplete, mutually dependent, false, or cryptographically intac…

- **[Scaling SDN Control Planes with Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.34458v1)**
  - *Deepali Bhanushali, Aakansha Nagwani, Annie Rathore et al.*
  - `2026-12-21`
  - Modern Wide-Area Software-Defined Networks (WAN-SDNs) face critical challenges regarding scalability, control-plane propagation latency, and single-points-of-failure due to their reliance on centralized control architectures. While logically distributed SDN controllers mitigate s…

- **[Perceiving Before Cognizing: Agentic Visual Enhancement for Robust Document Parsing](https://arxiv.org/abs/2612.34107v1)**
  - *Boming Chen, Yuanqi Shao, Zining Wang et al.*
  - `2026-12-21`
  - Modern document parsing models perform well on clean images but remain vulnerable to real-world visual degradations, motivating input enhancement to improve robustness across parsers. Yet document-dependent enhancement effects and potentially erroneous tool choices call for adapt…

- **[Building Reliable Enterprise AI Systems: Retrieval, Tool Use and Agentic Decisions in Financial Reports](https://arxiv.org/abs/2612.33978v1)**
  - *Alina Khaybullina*
  - `2026-12-21`
  - When should a document answering system retrieve more evidence? We evaluate hybrid retrieval on 2,150 table-only or prose-only questions from FinQA and TAT-QA. We then compare fixed and model-directed retrieval with a frozen Qwen3.5-4B. On 32 FinQA questions, direct answers match…

- **[ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?](https://arxiv.org/abs/2612.33947v1)**
  - *Deyao Hong, Yixuan Shi, Yuchun Chen et al.*
  - `2026-12-21`
  - Coding agents have made substantial progress in bug fixing and feature development, yet their ability to independently build complete, real-world software remains insufficiently evaluated. Existing benchmarks either rely on predefined codebases and specifications, restrict black-…

- **[Intellect-4](https://arxiv.org/abs/2612.35428v1)**
  - *Prime Intellect Team, Konstantin Ntounas, Mika Senghaas et al.*
  - `2026-12-21`
  - How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-…

- **[Language-model agents trained on expert analyses reconstruct coherent X-ray diffraction data](https://arxiv.org/abs/2612.35577v1)**
  - *David Simonne, Ewen Bellec, Vincent Favre-Nicolin et al.*
  - `2026-12-21`
  - Coherent X-ray diffraction imaging techniques map strain inside crystals with nanometer spatial resolution, but analyses rely on expert-guided non-convex phase retrieval procedures, where each dataset requires careful tuning of algorithm chains and candidate solutions. Here we sh…

- **[Hydra: Scaling Multi-Agent Reinforcement Learning for Research](https://arxiv.org/abs/2612.35149v1)**
  - *Arnav Gudibande, Maksim Gaiduk, Jiayu Tang et al.*
  - `2026-12-21`
  - Open-ended research is the next frontier for reasoning agents. On the live web, agents must navigate ambiguity, weigh conflicting evidence, and deeply investigate under tight cost and latency constraints. This paper introduces Hydra, a scalable asynchronous multi-agent reinforcem…

- **[It's Not Just Bullying, It's Who Does What: Context-aware Cyberbullying Role Detection](https://arxiv.org/abs/2612.35741v1)**
  - *Manuel Sandoval, Arslan Bisharat, Mohammed Abuhamad et al.*
  - `2026-12-21`
  - While prior work has produced effective models for detecting cyberbullying content, less attention has been given to identifying the distinct roles: bully, bully assistant, victim, victim defender, and passive bystander. In addition, existing cyberbullying role taxonomies overloo…

- **[A Data-Centric Perspective on the Lifecycle of Large Language Models](https://arxiv.org/abs/2612.34128v1)**
  - *Jun Rao, Xuebo Liu, Haotian Yan et al.*
  - `2026-12-21`
  - Data decisions shape every stage of large language model (LLM) development, from pretraining corpora to the external context retrieved during inference. This survey organizes data-centric LLM research around three operational questions: what data resources or environments are ava…

- **[Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity](https://arxiv.org/abs/2612.35267v1)**
  - *Zahra Dehghanighobadi, Kilian Rueß, Jarno Tuominen et al.*
  - `2026-12-21`
  - One psychological account defines creativity as constrained problem solving, shaped by five situational factors: pressure, pleasure, opportunity, prototypes (earlier works to imitate and transform), and helpers. Current creativity benchmarks for large language models (LLMs) vary…

- **[ARVA: Evaluating Geographic Robustness in Earth-Observation Foundation Models for Agricultural Deployment](https://arxiv.org/abs/2612.35743v1)**
  - *Akshith Garapati, Rajiv Ranjan, Dharmendra Saraswat et al.*
  - `2026-12-21`
  - Earth-observation foundation models (EOFMs) are commonly evaluated with lightweight probes over frozen representations. Their geographic generalization is typically summarized by a single in-distribution to out-of-distribution (ID-OOD) gap, from a probe trained on source regions…

- **[Financial Contagion Dynamics: An Effective-Network Susceptible-Infected Model](https://arxiv.org/abs/2612.35397v1)**
  - *Ixandra Achitouv, Theodore Farmachidi*
  - `2026-12-21`
  - Financial markets are complex systems in which interactions between assets can facilitate the propagation of financial stress. Understanding how such interactions shape contagion dynamics remains a central challenge in assessing systemic risk. Here, we investigate financial stres…

- **[Comparing Prompting Strategies for User-Defined Multi-Issue Classification of Legal Documents with Large Language Models](https://arxiv.org/abs/2612.35133v1)**
  - *Qiang Mao, Jianping Zhang, Fusheng Wei et al.*
  - `2026-12-21`
  - Legal document review often requires classifying documents against a small, user-defined set of issues that varies by matter, making fixed-label supervised classifiers impractical. Large language models (LLMs) offer a flexible alternative, but the optimal prompting strategy remai…

- **[Plug-and-Compress with Frozen-model Inversion via per-eXAmple overfitted Token Embeddings](https://arxiv.org/abs/2612.34782v1)**
  - *Leonardo Magliolo, Gabriele Spadaro, Giuseppe Valenzise et al.*
  - `2026-12-21`
  - Extremely low bitrate image compression increasingly relies on pretrained diffusion decoders, whose generative prior synthesizes fine-grained details the bitstream cannot afford. In diffusion-based codecs such as StableCodec, however, the conditioning is purely descriptive, fixed…

- **[Learning near-identity transport from unlabelled particle snapshots](https://arxiv.org/abs/2612.34155v1)**
  - *E. Li, W. Cheng, J. Wong*
  - `2026-12-21`
  - Two point clouds can be close in Wasserstein distance while the particles generating them move substantially farther. We ask how many particles resolve the velocity of the distribution when the particle identities have been erased. In a periodic Sobolev model we obtain matching m…

- **[Insuring Agentic AI: Delegated Authority, Commercial Liability and Residual Financial Risk](https://arxiv.org/abs/2612.33699v1)**
  - *Mohammad Saleh Torkestani, Taha Mansouri*
  - `2026-12-20`
  - A manufacturer whose purchasing agent exceeds its authority may have to pay the supplier in full. Even if the parties agree that the software malfunctioned, what loss has the manufacturer suffered, and which part has it insured. This article argues that the appropriate unit of an…

- **[Personalization in the Age of Large Models](https://arxiv.org/abs/2612.33295v1)**
  - *Omid Rafieian, Yuyan Wang, Asim Ansari et al.*
  - `2026-12-20`
  - Large language models and other foundation models are fundamentally changing personalization. Consumers can express their preferences and needs in natural language, planners can generate personalized content rather than select from predefined alternatives, and AI agents can act o…

- **[AIDA automates multi-part CAD assembly geometric design from open-ended functional intent](https://arxiv.org/abs/2612.33261v1)**
  - *Lingjia Zhang, Tianze Huang, Haoyang Zhao et al.*
  - `2026-12-20`
  - Automating early-embodiment design of multi-part computer-aided design (CAD) assemblies from functional intent remains challenging because existing generative design approaches struggle to resolve geometric interdependencies among components without predefined design specificatio…

- **[A Graded Delegation Architecture for Agentic Commerce](https://arxiv.org/abs/2612.31368v1)**
  - *Chi-Jen Wu, Yun-Chien Lin, Ying-Hsin Lu et al.*
  - `2026-12-20`
  - Consumer agentic commerce places an autonomous agent between a person and an irreversible payment. Deployments that differ widely in financial exposure are described with one word, although the difference that matters lies in what the surrounding system will let the model commit.…

- **[Socratic Elenchus-Inspired Multi-Agent Debate for Mitigating Hallucinations in Large Language Models](https://arxiv.org/abs/2612.33133v1)**
  - *Jiacheng Huang, Tao Han, Ning Yu et al.*
  - `2026-12-20`
  - Hallucination in large language models poses a substantial barrier to their reliable application in high-stakes engineering and decision-making domains. Existing post-hoc correction methods, such as self-reflection and agent-based debate, offer partial relief but often suffer fro…

- **[Security Challenges and Malicious Skills in AI Agent Ecosystems](https://arxiv.org/abs/2612.32876v1)**
  - *Mahesh Kumar, Vishal Sanghani, Gyanendar Manohar*
  - `2026-12-20`
  - Agent skills---natural-language instruction packages that extend large language model agents---execute with the full privileges of the invoking agent and are distributed through open marketplaces. The security response has been imported from software supply-chain practice: signin…

- **[FinBACE: Branch-Aware Credit Assignment for Evidence Seeking in Financial Risk Investigations](https://arxiv.org/abs/2612.32824v1)**
  - *Suyang Zhong, Jingzhe Zhu, Xutian Chen et al.*
  - `2026-12-20`
  - Financial risk investigations require an agent to request missing evidence and stop when further requests are no longer needed. Grouped reinforcement learning can lose corrective feedback for these decisions: when all sampled responses choose the wrong ask-or-stop branch and rece…

- **[BenchPress: Evaluation Planning with Cognitive-Ability Tags Aligned to LLM Benchmark Score Patterns](https://arxiv.org/abs/2612.33010v1)**
  - *Giyoon Jang, Seonghyeon Cho, Doyun Kim et al.*
  - `2026-12-20`
  - As the ecosystem for evaluating Large Language Models (LLMs) expands, selecting the right benchmarks has become a decision-making bottleneck. While existing leaderboards and frameworks partially alleviate this, they do not directly support constructing evaluation sets tailored to…

- **[LLM-Guided Factor Evolution via Fertility-Aware Selection and Structured Program Variation](https://arxiv.org/abs/2612.33636v1)**
  - *Ruitao Feng, Qinhong Lin, Hongwei Mo et al.*
  - `2026-12-20`
  - Large language models can discover alpha factors by translating financial hypotheses into executable programs and revising them under evaluation feedback. However, two fundamental limitations constrain this evolution: fitness-based parent selection ignores lineage stagnation, con…

- **[Sader at FinReason Cup 2026: Exact Financial Computation and Audit Verification from Structured Evidence](https://arxiv.org/abs/2612.33034v1)**
  - *Tao Yan, Wentao Song*
  - `2026-12-20`
  - When can a financial answer change even though its underlying facts stay fixed? We study two sources of variation in Sader, our submission to FinReason Cup 2026. For Task 1, reviewed programs separate exact rational calculations from rounded checkpoints. After adapting the progra…

- **[Firms Are Portfolios: Measuring Corporate Diversification with Language-Model Representations](https://arxiv.org/abs/2612.33512v1)**
  - *Marcus Gawronsky, Chun-Sung Huang*
  - `2026-12-20`
  - We develop a geometric theory of corporate diversification when a firm's latent activities are proxied by the spherical distribution of language-model representations of its news articles. Under isotropic threshold shocks, consolidated firm variance depends solely on the arcsine…


---
*Generated 2026-12-23 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
