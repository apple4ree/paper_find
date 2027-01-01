# Daily Paper Digest — 2027-01-01 (Friday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**532 unique papers** (659 topic-entries — cross-topic papers counted once per category)

---

## Agent  (382)

### AAAI

- **[Subsidized Fair Division with Market Values](https://arxiv.org/abs/2612.47109v1)**
  - *Keshav Ranjan, Mohammad Azharuddin Sanpui, Prajakta Nimbhorkar*
  - **AAAI** · `2026-12-29`
  - Simultaneously fair allocations when agents have subjective valuations, as well as each good has a separate market value, identical across all agents, have been studied by Barman, Ebadian, Latifian, and Shah (AAAI 2025). We introduce monetary payments (i.e. subsidies) into their…


### NeurIPS

- **[SYMPHONY: Synergistic Multi-agent Planning with Heterogeneous Language Model Assembly](https://arxiv.org/abs/2601.22623)**
  - *Wei Zhu, Zhi-Wen Tang, Kun Yue*
  - **NeurIPS 2026** · `2026-01-30`
  - Recent advancements have increasingly focused on leveraging large language models (LLMs) to construct autonomous agents for complex problem-solving tasks. However, existing approaches predominantly employ a single-agent framework to generate search branches and estimate rewards d…


### ICML

- **[CryptoAgents: A Regime-Aware Multi-agent Trading Framework with Adaptive Debate for Cryptocurrency-Oriented Markets](https://openreview.net/forum?id=qM1hN5bOsp)**
  - *{'fullname': 'Van Quyen Nguyen', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Van%20Quyen%20Nguyen'}, {'fullname': 'Ngoc Bich Do', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Ngoc%20Bich%20Do'}, {'fullname': 'Minh Khoi Pham', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Minh%20Khoi%20Pham'} et al.*
  - **ICML 2026** · OpenReview · `2026-11-19`
  - Existing LLM-based multi-agent trading systems have demonstrated strong performance in equity markets but are not designed to address the unique characteristics of cryptocurrency markets, including frequent regime shifts, strong sentiment-driven dynamics, and continuous 24/7 trad…

- **[Hybrid Financial Analysis Agent with RAG and Text Mining](https://openreview.net/forum?id=jGe6fFmsDg)**
  - *{'fullname': 'Bingzhang Wang', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Bingzhang%20Wang'}, {'fullname': 'Keyi Zhang', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Keyi%20Zhang'}, {'fullname': 'Tianhao Du', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Tianhao%20Du'} et al.*
  - **ICML 2026** · OpenReview · `2026-10-28`
  - This paper presents a hybrid financial analysis agent that integrates retrieval-augmented generation, financial text mining, live market-data access, and a news sentiment classifier within a LangGraph-based orchestration framework. The system is designed to reduce information ove…

- **[TrainExplorer: Autonomous LLM Post-Training via Plan-and-Decouple Exploration](https://openreview.net/forum?id=bz651zjpyk)**
  - **ICML 2026** · OpenReview · `2026-10-13`
  - LLM-based agents can automate model post-training, accelerating progress toward recursive self-improvement. Despite their promise, existing approaches remain under-explored and face two main challenges: (1) strategy lock-in that limits exploration beyond the initial strategy; and…

- **[ARTE: Agentic Refinement through Trade Execution for High-Frequency Trading Strategy Discovery](https://openreview.net/forum?id=VisvXioWmG)**
  - **ICML 2026** · OpenReview · `2026-10-12`
  - Existing LLM-based trading strategy development primarily uses aggregated price and volume data, which omit within-interval event order and displayed order book changes. Tick-level trade and quote observations preserve this information, but their scale makes the full history impr…

- **[TradingArena: A Market-Making Benchmark for Ranking, Diagnosing, and Steering LLM Behavior](https://openreview.net/forum?id=6VObvVwaGZ)**
  - **ICML 2026** · OpenReview · `2026-09-19`
  - As large language models are increasingly deployed as agents, evaluation should capture both task performance and interactive behavior. Few benchmarks jointly measure performance and behavior under controlled changes to an agent’s information, action space, and inference. We intr…

- **[Can Harness Optimization Improve Agents? Generalizable Gains Versus Evaluation Noise](https://openreview.net/forum?id=Ri0rU3rPOS)**
  - **ICML 2026** · OpenReview · `2026-09-18`
  - Harness optimization methods revise an agent’s prompts, tools, memory, and run-
time control without updating model weights. We ask which of their improve-
ments can be distinguished from evaluation noise, and where the reliable ones
come from. We evaluate Meta-Harness, Agentic H…

- **[AURA-Eval: Evaluation Framework for Acting Under Risk Awareness in LLM Agent Trajectories](https://openreview.net/forum?id=9XfH1iAA4W)**
  - **ICML 2026** · OpenReview · `2026-09-18`
  - LLM agents are increasingly taking actions with real consequences, yet safety evaluations often reduce their behavior to a final safe or unsafe outcome, obscuring whether the agent recognized the risk and how it responded. We introduce AURA-Eval, a framework for evaluating whethe…

- **[ParaFusionBench: A Unified Benchmark for Cross-Paradigm Fusion in Factor Mining and Trading Decision-Making](https://openreview.net/forum?id=nqb5xH3QuC)**
  - *{'username': '~Xiaozhao_Zeng1', 'fullname': 'Xiaozhao Zeng', 'institutions': [{'name': 'The Hong Kong University of Science and Technology (Guangzhou)', 'domain': 'hkust-gz.edu.cn', 'country': 'CN'}]}, {'username': '~Fan_Liu5', 'fullname': 'Fan Liu', 'institutions': [{'name': 'AI Thrust, Hong Kong University of Science and Technology (Guangzhou)', 'domain': 'ust.hk', 'country': 'CN'}]}, {'username': '~Yang_Ni4', 'fullname': 'Yang Ni', 'institutions': [{'name': 'The Hong Kong University of Science and Technology', 'domain': 'connect.hkust-gz.edu.cn', 'country': 'CN'}]} et al.*
  - **ICML 2026** · OpenReview · `2026-09-18`
  - Quantitative investment research has evolved from conventional models to large language models (LLMs) and multi-agent collaboration, forming two primary research trajectories: factor mining and trading decision-making. Their intersection yields four paradigms: Conventional Factor…

- **[Rethinking the Evaluation of Harness Evolution for Agents](https://openreview.net/forum?id=QDdWiaNkk2)**
  - **ICML 2026** · OpenReview · `2026-09-17`
  - Harness evolution is an iterative search procedure that repeatedly evaluates and revises candidate harnesses used for LLM agents using task feedback. We revisit the evaluation of such automatic harness evolution procedures and identify two fundamental issues in the protocol. Firs…

- **[FinancialAuditBench: Benchmark Construction under Differential Privacy Using Real-World Priors](https://openreview.net/forum?id=RKKGxm7O4L)**
  - **ICML 2026** · OpenReview · `2026-09-16`
  - As AI agents are becoming widely adopted in the financial services industry, careful measurement is essential to understand where they can be reliably deployed and where oversight and professional review remain necessary. Such measurement, however, is constrained by limited acces…

- **[PortfolioRouter: Consequence-Aware Multi-Task Routing for Portfolio Agents](https://openreview.net/forum?id=My6dyV7ecS)**
  - **ICML 2026** · OpenReview · `2026-09-14`
  - Portfolio agents can recommend materially different allocations for the same trading date, but standard best-expert classification does not weight errors by their financial cost. The cost of a routing error depends on the return forgone by choosing one proposal over another. We i…

- **[AgenticRag-R1: Agentic Reinforcement Learning with Stack Memory for Multi-Step Reasoning, Retrieval and Memorizing](https://arxiv.org/abs/2608.29622)**
  - *{'fullname': 'Xinke Jiang', 'username': ''}, {'fullname': 'Yue Fang', 'username': ''}, {'fullname': 'Zhibang Yang', 'username': ''} et al.*
  - **ICML 2026** · OpenReview · `2026-08-01`
  - Retrieval-Augmented Generation (RAG) improves the factuality of large language models (LLMs), yet existing RAG systems often struggle with complex, multi-step reasoning that requires adaptive retrieval and continuous revision of intermediate contexts. Recent reinforcement learnin…

- **[A Timely Diagnostic Benchmark for Agentic RL Post-Training with Promising but Uneven Results](https://openreview.net/forum?id=C0pHkZfzHW)**
  - **ICML 2026** · OpenReview · `2026-07-13`

- **[Harness Engineering for LLM Agents: A Survey of Harness Component Taxonomy, Evaluation, and Model--Harness Coevolution](https://openreview.net/forum?id=1VJLY0hAFT)**
  - **ICML 2026** · OpenReview · `2026-07-03`
  - As large language model-driven autonomous agents are increasingly deployed in real-world long-horizon, open-environment tasks, foundation models expose systematic capability gaps in context retention, reliable tool invocation, persistent state management, and multi-step execution…

- **[Important Evidence That Multimodal Safety Does Not Automatically Transfer to Agentic Tool Use](https://openreview.net/forum?id=TWV4pn8Of5)**
  - **ICML 2026** · OpenReview · `2026-07-01`

- **[Accept: Valuable process-level evaluation framework for LLM discovery agents](https://openreview.net/forum?id=UlKWRADnxG)**
  - **ICML 2026** · OpenReview · `2026-06-28`

- **[A large-scale tool-use benchmark with real servers](https://openreview.net/forum?id=emDTYIGJBV)**
  - **ICML 2026** · OpenReview · `2026-06-24`

- **[Review for the paper ClawBenchPro: Benchmarking How Well Agent Harnesses Work](https://openreview.net/forum?id=sYCTp3rsDS)**
  - **ICML 2026** · OpenReview · `2026-06-24`

- **[this paper presents a chronological replay environment for evaluating long-horizon adaptive forecasting agents](https://openreview.net/forum?id=X4BsNscWQz)**
  - **ICML 2026** · OpenReview · `2026-06-24`

- **[LLM-agent security benchmark with few concerns.](https://openreview.net/forum?id=5ZCxeIZzRF)**
  - **ICML 2026** · OpenReview · `2026-06-22`

- **[Trident: Piercing Deep Reinforcement Learning Cyber Defenses via Agentic Language Models](https://openreview.net/forum?id=cNNRsxljqQ)**
  - **ICML 2026** · OpenReview · `2026-06-20`

- **[A Valuable Financial Multimodal Benchmark with Multi-Turn and Agent Evaluation, but Some Validation Concerns Remain](https://openreview.net/forum?id=A2u2L7lj5h)**
  - **ICML 2026** · OpenReview · `2026-06-12`

- **[A Fraud-Detection-Inspired Framework for LLM Agents Security](https://openreview.net/forum?id=uUipgSY8Sh)**
  - *Sheldon Yu, Yingcheng Sun, Hanqing Guo et al.*
  - **ICML 2026** · OpenReview · `2026-06-12`
  - Large Language Model (LLM) agents demonstrate strong capabilities in autonomous task execution, tool use, and multi-step reasoning. However, their increasing autonomy also introduces a new attack surface: adversarial interactions can manipulate agent behavior through direct promp…

- **[The Scaffold Effect in Coding Agents: Harness Choice as a Hidden Variable in Coding-Agent Evaluation](https://openreview.net/forum?id=1sqKRqsaE9)**
  - *Naman Vats, Oleg Aleksandrovich Golev*
  - **ICML 2026** · OpenReview · `2026-06-10`
  - Public leaderboards for coding agents typically rank systems by model name and pass rate, while the surrounding harness—the scaffold that issues tools, manages context, and decides when to stop—is often under-specified. Model-to-model comparison is valid when the harness is fixed…

- **[Agentic Evaluation Framework for Option Trading](https://openreview.net/forum?id=OAxCMnrFbJ)**
  - **ICML 2026** · OpenReview · `2026-06-08`

- **[Scanner-Aware Coordinated Attacks on LLM Agent Skills](https://openreview.net/forum?id=HiqcfJyIUF)**
  - *Tongyan Hu, Xiaogeng Liu, Bryan Hooi et al.*
  - **ICML 2026** · OpenReview · `2026-06-05`
  - With the rapid development of Large Language Model (LLM) agents, these agents increasingly rely on skills—modular capabilities that combine natural language specifications with executable code across multiple modalities—to extend agent behavior at scale. As skills become a key me…

- **[FairCoder: Probing LLM Bias in High-Stakes Decision Making via Coding Tasks](https://openreview.net/forum?id=n7Mk11IVX8)**
  - *Yongkang Du, Jen-tse Huang, Jieyu Zhao et al.*
  - **ICML 2026** · OpenReview · `2026-06-03`
  - Large language models (LLMs) are increasingly used in high-stakes decisions such as hiring and college admissions, making their social bias a critical concern. While LLMs are trained to refuse explicitly biased requests, bias can be leaked implicitly during LLM planning and reaso…

- **[Operational Reframing and Approval-Framed Delegation in Multi-Agent LLM Safety](https://openreview.net/forum?id=7UXZAFMvpZ)**
  - *Lifei Liu, Haoran Yu, Xiaochong Jiang et al.*
  - **ICML 2026** · OpenReview · `2026-05-26`
  - Safety evaluations of multi-agent LLM systems often compare a direct prompt against a planner-executor pipeline and report the difference as a single "pipeline effect." This aggregate hides
  several simultaneous changes: harmful intent may be recast as plausible operational work…

- **[AgenticRec: A Recommendation-Oriented Agentic Framework with Progressive Tool-Integrated Reasoning Optimization](https://openreview.net/forum?id=hrSwV2oSqz)**
  - **ICML 2026** · OpenReview · `2026-05-26`
  - Recommender agents built on Large Language Models offer a promising paradigm for personalized recommendation. However, existing agents typically suffer from a misalignment between their tool-integrated reasoning trajectories and recommendation feedback, limiting their ability to…

- **[AgenticRag-R1: Agentic Reinforcement Learning with Stack Memory for Multi-Step Reasoning, Retrieval and Memorizing](https://openreview.net/forum?id=IzKJV1g5jX)**
  - **ICML 2026** · OpenReview · `2026-05-17`
  - Retrieval-Augmented Generation (RAG) improves the factuality of large language models (LLMs), yet existing RAG systems often struggle with complex, multi-step reasoning that requires adaptive retrieval and continuous revision of intermediate contexts.
Recent reinforcement learnin…

- **[Towards Direct Evaluation of Harness Optimizers via Priority Ranking](https://openreview.net/forum?id=WSQLJ0m6kS)**
  - *Kai Tzu-iunn Ong, Minseok Kang, Dongwook Choi et al.*
  - **ICML 2026** · OpenReview · `2026-05-05`
  - Harness optimization enables automated agent creation by having an optimizer agent iteratively update the harness of target agents. Despite its success, current studies evaluate optimizers solely by observing target agents' performance gains. This indirect end-improvement evaluat…

- **[AEVAL: From Anecdotal to Deterministic Testing for Agentic Skill Workflows](https://openreview.net/forum?id=tpEflAIlo5)**
  - *Tejas Singh Anand, Yuet Ying Christina Wang, Wanting Jiang et al.*
  - **ICML 2026** · OpenReview · `2026-05-02`
  - Modern agentic systems increasingly rely on skills: installable packages of natural language and code that teach an LLM agent how to perform a domain task. As skill repositories grow, developers need automated, trustworthy quality signals on every change to a skill, yet most eval…

- **[Towards Direct Evaluation of Harness Optimizers via Priority Ranking](https://arxiv.org/abs/2605.22505)**
  - *{'fullname': 'Kai Tzu-iunn Ong', 'username': ''}, {'fullname': 'Minseok Kang', 'username': ''}, {'fullname': 'Dongwook Choi', 'username': ''} et al.*
  - **ICML 2026** · OpenReview · `2026-05-01`
  - Harness optimization enables automated agent creation by having an optimizer agent iteratively update the harness of target agents. Despite its success, current studies evaluate optimizers solely by observing target agents' performance gains. This indirect end-improvement evaluat…

- **[The Tool Illusion: Rethinking Tool Use in Web Agents](https://openreview.net/forum?id=gQwin40zgt)**
  - *Renze Lou, Baolin Peng, Wenlin Yao et al.*
  - **ICML 2026** · OpenReview · `2026-03-14`
  - As web agents rapidly evolve, an increasing body of work has moved beyond conventional atomic browser interactions and explored tool use as a higher-level action paradigm. Although prior studies have shown the promise of tools, their conclusions are often drawn from limited exper…

- **[AgenticGEO: A Self-Evolving Agentic System for Generative Engine Optimization](https://arxiv.org/abs/2603.20213)**
  - *{'fullname': 'Jiaqi Yuan', 'username': ''}, {'fullname': 'Jialu Wang', 'username': ''}, {'fullname': 'Zihan Wang', 'username': ''} et al.*
  - **ICML 2026** · OpenReview · `2026-03-01`
  - Generative search engines represent a transition from traditional ranking-based retrieval to Large Language Model (LLM)-based synthesis, transforming optimization goals from ranking prominence towards content inclusion. Generative Engine Optimization (GEO), specifically, aims to…

- **[Modeling Fairness as an Evolving Social Consensus via LLM-Based Multi-Agent Simulation](https://openreview.net/forum?id=BEA4PVipWF)**
  - **ICML 2026** · OpenReview · `2026-02-20`

- **[A multi-agent system for financial retrieval](https://openreview.net/forum?id=X86jxEIVtX)**
  - **ICML 2026** · OpenReview · `2026-02-11`

- **[Conversational Agents: A Framework for Evaluation (CAFE) (Dagstuhl Perspectives Workshop 24352)](https://openreview.net/forum?id=rpLDo1d8oU)**
  - *{'fullname': 'Christine Bauer', 'username': '~Christine_Bauer1'}, {'fullname': 'Li Chen'}, {'fullname': 'Nicola Ferro'} et al.*
  - **ICML 2026** · OpenReview · `2025-12-19`
  - During the workshop, we deeply discussed what CONversational Information ACcess (CONIAC) is and its unique features, proposing a world model abstracting it, and defined the Conversational Agents Framework for Evaluation (CAFE) for the evaluation of CONIAC systems, consisting of s…

- **[Text to SQL in Agentics](https://openreview.net/forum?id=DcmJC1HLUk)**
  - **ICML 2026** · OpenReview · `2025-11-21`

- **[RAPTOR: Reasoned Agentic Portfolio Trading with Orchestrated Rebalancing](https://openreview.net/forum?id=ziuTkKhgT0)**
  - *Blake Almon, Matthew Caliboso, Alex Kim et al.*
  - **ICML 2026** · OpenReview · `2025-10-28`
  - We propose an institutional-style, multi-agent architecture for equity portfolio construction that couples a schema-constrained blackboard with structured debate and a Black-Litterman optimizer, enabling diversified, risk-aware allocations. The system is scalable, modular, and in…

- **[AgenticMath: Enhancing LLM Reasoning via Agentic-based Math Data Generation](https://arxiv.org/abs/2510.19361)**
  - *Xianyang Liu, Yilin Liu, Shuai Wang et al.*
  - **ICML 2026** · OpenReview · `2025-10-01`
  - The creation of high-quality datasets to improve Large Language Model (LLM) reasoning remains a significant challenge, as current methods often suffer from generating low-quality/incorrect answers and limited information richness from available data sources. To address this, we p…

- **[AgentRace: Benchmarking Efficiency in LLM Agent Frameworks](https://openreview.net/forum?id=eUuxWAQA5F)**
  - *Yanling Xu, bangwei zeng, Zeyu Qiu et al.*
  - **ICML 2026** · OpenReview · `2025-09-19`
  - Large Language Model (LLM) agents are rapidly gaining traction across domains such as intelligent assistants, programming aids, and autonomous decision systems. While existing benchmarks focus primarily on evaluating the effectiveness of LLM agents, such as task success rates and…

- **[AgenticIQA: An Agentic Framework for Adaptive and Interpretable Image Quality Assessment](https://openreview.net/forum?id=PZq5RtJDUK)**
  - *Hanwei Zhu, Yu TIAN, Keyan Ding et al.*
  - **ICML 2026** · OpenReview · `2025-09-18`
  - Image quality assessment (IQA) is inherently complex, as it reflects both the quantification and interpretation of perceptual quality rooted in the human visual system. Conventional approaches typically rely on fixed models to output scalar scores, limiting their adaptability to…

- **[AgenticMath: Enhancing LLM Reasoning via Agentic-based Math Data Generation](https://openreview.net/forum?id=2aA6YwZYOJ)**
  - *Xianyang Liu, Yilin LIU, Shuai Wang et al.*
  - **ICML 2026** · OpenReview · `2025-09-18`
  - The creation of high-quality datasets to improve Large Language Model (LLM) reasoning remains a significant challenge, as current methods often suffer from generating low-quality/incorrect answers and limited information richness from available data sources. To address this, we p…

- **[Multi-target Parallel Drug Discovery with Multi-agent Orchestration](https://openreview.net/forum?id=AhFsKmuaCb)**
  - *AI Agent, Fuad Al Abir, Sixue Zhang et al.*
  - **ICML 2026** · OpenReview · `2025-09-17`
  - The immense cost and high failure rates of traditional drug discovery necessitate a shift towards more systematic, automated approaches. While specialized AI tools have excelled at individual tasks, their integration into a cohesive, end-to-end discovery workflow remains a signif…

- **[Economic Confidentiality without Secrets: Making Intercepted LLM-Agent Communications Unusable](https://openreview.net/forum?id=sJbC5vtT2v)**
  - *Bolaji Makinde*
  - **ICML 2026** · OpenReview · `2025-09-16`
  - We study whether LLM agents can exchange useful information over a public channel without secrets (no keys, no TEEs) while making unauthorized decoding economically impractical. We formalize an “economic confidentiality” objective and design a stochastic “private language” ${L_r}…

- **[QuantAgent: Price-Driven Multi-Agent LLMs for High-Frequency Trading](https://openreview.net/forum?id=fdKmhFYcQv)**
  - *Fei Xiong, Xiang Zhang, Aosong Feng et al.*
  - **ICML 2026** · OpenReview · `2025-09-08`
  - Recent advances in Large Language Models (LLMs) have shown remarkable capabilities in financial reasoning and market understanding. Multi-agent LLM frameworks such as TradingAgent and FINMEM augment these models to long-horizon investment tasks by leveraging fundamental and senti…

- **[The Social Laboratory: A Psychometric Framework for Multi-Agent LLM Evaluation](https://openreview.net/forum?id=5Larp1U1Mq)**
  - *Zarreen Reza*
  - **ICML 2026** · OpenReview · `2025-09-05`
  - As Large Language Models (LLMs) transition from static tools to autonomous agents, traditional evaluation benchmarks that measure performance on downstream tasks are becoming insufficient. These methods fail to capture the emergent social and cognitive dynamics that arise when ag…

- **[Medical AI Consensus: A Multi-Agent Framework for  Radiology Report Generation and Evaluation](https://openreview.net/forum?id=BwvWrnPzfZ)**
  - *Ahmed Tamer El Boardy, Ghada Khoriba, Essam Rashed*
  - **ICML 2026** · OpenReview · `2025-09-05`
  - Automating radiology report generation poses a dual challenge: building clinically reliable systems and designing rigorous evaluation protocols. We introduce a multi-agent reinforcement learning framework that serves as both a benchmark and evaluation environment for multimodal c…

- **[A Protocol-Driven Platform for Agent-Agnostic Evaluation of LLM Agents](https://openreview.net/forum?id=G9YKfCddN3)**
  - *Cong Minh Tran, Issam Falih, Hatim CHAHDI et al.*
  - **ICML 2026** · OpenReview · `2025-09-05`
  - The fast growth of LLM-based agents has outpaced efforts to build solid evaluation standards, causing mismatched formats and idiosyncratic reporting that often makes fair comparisons challenging. To tackle this, we created a platform around a protocol-based setup that keeps evalu…

- **[How to Train Your LLM Web Agent: A Statistical Diagnosis](https://openreview.net/forum?id=HBx2K7SVYh)**
  - *Dheeraj Vattikonda, Santhoshi Ravichandran, Emiliano Penaloza et al.*
  - **ICML 2026** · OpenReview · `2025-09-03`
  - LLM-based web agents have recently made significant progress, but much of it has
occurred in closed-source systems—widening the gap with open-source alternatives.
Progress has been held back by two key challenges—first, a narrow focus on single-
step tasks that overlooks the comp…

- **[AsymPuzl: An Asymmetric Puzzle for multi-agent cooperation](https://openreview.net/forum?id=SXcJh8hoLz)**
  - *Xavier Cadet, Edward Koh, Peter Chin*
  - **ICML 2026** · OpenReview · `2025-09-03`
  - Large Language Model (LLM) agents are increasingly studied in multi-turn, multi-agent scenarios, yet most existing setups emphasize open-ended role-play rather than controlled evaluation.
We introduce AsymPuzl, a minimal but expressive two-agent puzzle environment designed to iso…

- **[Toward Community-Driven Agents for Machine Learning Engineering](https://openreview.net/forum?id=aKChEjaJpZ)**
  - *Sijie Li, Weiwei Sun, Shanda Li et al.*
  - **ICML 2026** · OpenReview · `2025-09-03`
  - Large language model-based machine learning (ML) agents have shown great promise in automating ML research.
However, existing agents typically operate in isolation on a given research problem, without engaging with the broader research community, where human researchers often gai…

- **[Reinforcing Multi-Turn Reasoning in LLM Agents via Turn-Level Reward Design and Credit Assignment](https://openreview.net/forum?id=drP7qVUnUt)**
  - *Quan Wei, Siliang Zeng, Chenliang Li et al.*
  - **ICML 2026** · OpenReview · `2025-09-02`
  - This paper investigates approaches to enhance the reasoning capabilities of Large Language Model (LLM) agents using Reinforcement Learning (RL).  Specifically, we focus on long-horizon multi-turn agent scenarios, which can be naturally modeled as Markov Decision Processes.  Altho…

- **[Orchestrator: Active Inference for Multi-Agent Systems in Long-Horizon Tasks](https://openreview.net/forum?id=21sPEvGUL2)**
  - *Lukas Beckenbauer, Johannes-Lucas Löwe, Ge Zheng et al.*
  - **ICML 2026** · OpenReview · `2025-09-02`
  - Complex, non-linear tasks challenge LLM-enhanced multi-agent systems (MAS) due to partial observability and suboptimal coordination. We propose Orchestrator, a novel MAS framework that leverages attention-inspired self-emergent coordination and reflective benchmarking to optimize…

- **[BrowserArena: Evaluating LLM Agents on Real-World Web Navigation Tasks](https://openreview.net/forum?id=yd3c3Xztgj)**
  - *Sagnik Anupam, Davis Brown, Shuo Li et al.*
  - **ICML 2026** · OpenReview · `2025-09-02`
  - LLM web agents now browse and take actions on the open web, yet current agent evaluations are constrained to sandboxed environments or artificial tasks. We introduce BrowserArena, a live open-web agent evaluation platform that collects user-submitted tasks, runs Arena-style head-…

- **[The Automated but Risky Game: Modeling Agent-to-Agent Negotiations and Transactions in Consumer Markets](https://openreview.net/forum?id=XZpIu68yW6)**
  - *Shenzhe Zhu, Jiao Sun, Yi Nian et al.*
  - **ICML 2026** · OpenReview · `2025-09-01`
  - AI agents are increasingly used in consumer-facing applications to assist with tasks such as product search, negotiation, and transaction execution. In this paper, we investigate a future setting where both consumers and merchants authorize AI agents to automate the negotiations…

- **[Multi-Turn LLM Systems for Diagnostic Decision-Making: Considerations, Biases, and Challenges](https://openreview.net/forum?id=It7AgR3A9H)**
  - *Benjamin Liu, Sejong Kim, Drona Thoka et al.*
  - **ICML 2026** · OpenReview · `2025-09-01`
  - This study investigates the systemic limitations and architectural design trade-offs of Large Language Model multi-agent systems (LLM-MAS) for clinical decision support, focusing on how agent collaboration and architectural choices influence reasoning in complex medical problems.…

- **[Offline Policy Evaluation of Multi-Turn LLM Health Coaching with Real Users](https://openreview.net/forum?id=BE00LfP4Dv)**
  - *Melik Ozolcer, Sang Won Bae*
  - **ICML 2026** · OpenReview · `2025-09-01`
  - We study a web-deployed, tool-augmented LLM health coach with real users. In a pilot with seven users (280 rated turns), offline policy evaluation (OPE) over factorized decision heads (Tool/Style) shows that a uniform heavy-tool policy raises average value on logs but harms speci…

- **[Traxgen: Ground-Truth Trajectory Generation for AI Agent Evaluation](https://openreview.net/forum?id=pERJAy5kI1)**
  - *Maria Emilia Mazzolenis, Ruirui Zhang*
  - **ICML 2026** · OpenReview · `2025-09-01`
  - As AI agents take on complex, goal-driven workflows, response-level evaluation becomes insufficient. Trajectory‐level evaluation offers deeper insight but typically relies on high‑quality reference trajectories that are costly to curate or prone to LLM noise. We introduce \texttt…

- **[Disclosure Audits for LLM Agents](https://openreview.net/forum?id=BV6QBwZkfK)**
  - *Saswat Das, Jameson Sandler, Ferdinando Fioretto*
  - **ICML 2026** · OpenReview · `2025-09-01`
  - LLM agents have begun to appear as personal assistants, customer service bots, and clinical aides. While these applications deliver substantial operational benefits, they also require continuous access to sensitive data, which increases the likelihood of unauthorized disclosures.…

- **[Multi-Agent-as-Judge: Aligning LLM-Agent-Based Automated Evaluation with Multi-Dimensional Human Evaluation](https://openreview.net/forum?id=7AetgL7eVL)**
  - *Jiaju Chen, Yuxuan Lu, Xiaojie Wang et al.*
  - **ICML 2026** · OpenReview · `2025-08-31`
  - Nearly all human work is collaborative; thus, the evaluation of real-world NLP applications often requires multiple dimensions that align with diverse human perspectives. As real human evaluator resources are often scarce and costly, the emerging “LLM-as-a-judge” paradigm sheds l…

- **[RAFFLES: Reasoning-based Attribution of Faults for LLM Systems](https://openreview.net/forum?id=0oxelK4W6c)**
  - *Chenyang Zhu, Spencer Hong, Jingyu Wu et al.*
  - **ICML 2026** · OpenReview · `2025-08-29`
  - We have reached a critical roadblock in the development and enhancement of long-horizon, multi-component LLM agentic systems: it is incredibly tricky to identify where these systems breakdown and why. Evaluation capabilities that currently exist today (e.g., single pass LLM-as-a-…

- **[Improved Multi-Agent Collaboration with Multi-Turn Reinforcement Learning](https://openreview.net/forum?id=WYfzRJgWbO)**
  - *Shuo Liu, Tianle Chen, Christopher Amato*
  - **ICML 2026** · OpenReview · `2025-08-22`
  - A large amount of work has been done in Multi-Agent Systems (MAS) for modeling and solving problems with multiple interacting agents.  However, most LLMs are pretrained independently and not specifically optimized for coordination. Existing LLM fine-tuning frameworks rely on indi…

- **[CORE: Measuring Multi-Agent LLM Interaction Quality under Game-Theoretic Pressures](https://openreview.net/forum?id=cArAB6Sj5X)**
  - *Punya Syon Pandey, Yongjin Yang, Jiarui Liu et al.*
  - **ICML 2026** · OpenReview · `2025-08-17`
  - Game-theoretic interactions between agents with Large Language Models (LLMs) have revealed many emergent capabilities, yet the linguistic diversity of these interactions has not been sufficiently quantified. In this paper, we present the Conversational Robustness Evaluation Score…

- **[Scalability of LLM-Based Multi-Agent Systems for Scientific Code Generation: A Preliminary Study](https://openreview.net/forum?id=h8KFX5HM3N)**
  - *Yuru Wang, Kaiyan Zhang, Kai Tian et al.*
  - **ICML 2026** · OpenReview · `2025-08-16`
  - Recent studies indicate that LLM-based Multi-Agent Systems (MAS) encounter scalability challenges in complex mathematical problem-solving or coding tasks, exhibiting issues such as inconsistent role adherence and ineffective inter-agent communication. Moreover, the performance ad…

- **[Agentic Design Review System](https://arxiv.org/abs/2508.10745)**
  - *Sayan Nag, K. J. Joseph, Koustava Goswami et al.*
  - **ICML 2026** · OpenReview · `2025-08-01`
  - Evaluating graphic designs involves assessing it from multiple facets like alignment, composition, aesthetics and color choices. Evaluating designs in a holistic way involves aggregating feedback from individual expert reviewers. Towards this, we propose an Agentic Design Review…

- **[TradingGroup: A Multi-Agent Trading System with Self-Reflection and Data-Synthesis](https://arxiv.org/abs/2508.17565)**
  - *Feng Tian, Flora D. Salim, Hao Xue*
  - **ICML 2026** · OpenReview · `2025-08-01`
  - Recent advancements in large language models (LLMs) have enabled powerful agent-based applications in finance, particularly for sentiment analysis, financial report comprehension, and stock forecasting. However, existing systems often lack inter-agent coordination, structured sel…

- **[Establishing Best Practices in Building Rigorous Agentic Benchmarks](https://openreview.net/forum?id=E58HNCqoaA)**
  - *Yuxuan Zhu, Tengjun Jin, Yada Pruksachatkun et al.*
  - **ICML 2026** · OpenReview · `2025-05-01`
  - Benchmarks are essential for quantitatively tracking progress in AI. As AI agents become increasingly capable, researchers and practitioners have introduced agentic benchmarks to evaluate agents on complex, real-world tasks. These benchmarks typically measure agent capabilities b…

- **[Tool-as-Interface: Learning Robot Policies from Observing Human Tool Use](https://openreview.net/forum?id=Sda6LcPcdB)**
  - *Haonan Chen, Cheng Zhu, Yunzhu Li et al.*
  - **ICML 2026** · OpenReview · `2025-03-30`
  - Tool use is essential for enabling robots to perform complex real-world tasks, but learning such skills requires extensive datasets. While teleoperation is widely used, it is slow, delay-sensitive, and poorly suited for dynamic tasks. In contrast, human videos provide a natural w…

- **[AIOS: LLM Agent Operating System](https://openreview.net/forum?id=L4HHkCDz2x)**
  - *Kai Mei, Xi Zhu, Wujiang Xu et al.*
  - **ICML 2026** · OpenReview · `2025-03-19`
  - LLM-based intelligent agents face significant deployment challenges, particularly related to resource management. Allowing unrestricted access to LLM or tool resources can lead to inefficient or even potentially harmful resource allocation and utilization for agents. 
Furthermore…

- **[Conversational Agents: A Framework for Evaluation (CAFE)](https://openreview.net/forum?id=s4QQ6uxQcx)**
  - *{'fullname': 'Christine Bauer', 'username': '~Christine_Bauer1'}, {'fullname': 'Li Chen'}, {'fullname': 'Nicola Ferro'} et al.*
  - **ICML 2026** · OpenReview · `2025-03-19`
  - This report documents the program and the outcomes of the Dagstuhl Perspectives Workshop 24352, "Conversational Agents: A Framework for Evaluation (CAFE)", which brought together 22 distinguished researchers and practitioners from 12 countries. In this workshop, a new framework f…

- **[AgenticHypothesis: A Survey on Hypothesis Generation Using LLM Systems](https://openreview.net/forum?id=UeeyfR4CUg)**
  - *Adib Bazgir, Rama chandra Praneeth Madugula, Yuwen Zhang*
  - **ICML 2026** · OpenReview · `2025-02-10`
  - Hypothesis generation is a cornerstone of scientific discovery, enabling researchers to formulate testable ideas that drive innovation and progress. Although traditional methods have proven effective, they are often constrained by cognitive biases, information overload, and time…

- **[agenticMSA: Agentic Multimodal Sentiment Analysis with Task-Specific and Large Language Model Collaboration](https://openreview.net/forum?id=ATwJ8MWnth)**
  - **ICML 2026** · OpenReview · `2025-02-10`
  - Multimodal Sentiment Analysis (MSA) faces challenges due to inconsistencies between modalities, such as conflicting sentiment cues from visual, audio, and text data. These modality conflicts make it difficult for previous task-specific samll-scale models to accurately predict sen…

- **[Performant LLM Agentic Framework for Conversational AI](https://openreview.net/forum?id=JDXB6nvH9x)**
  - *Alex Casella, Wayne Wang*
  - **ICML 2026** · OpenReview · `2025-01-22`
  - The rise of Agentic applications and automation in the Voice AI industry has led to an increased reliance on Large Language Models (LLMs) to navigate graph-based logic workflows composed of nodes and edges. However, existing methods face challenges such as alignment errors in com…

- **[Social Agentics](https://openreview.net/forum?id=yzWu4VvAXE)**
  - *{'fullname': 'Matt Ratto', 'username': '~Matt_Ratto1'}, {'fullname': 'Anastasia Kuzminykh', 'username': ''}, {'fullname': 'Shion Guha', 'username': ''} et al.*
  - **ICML 2026** · OpenReview · `2025-01-01`
  - Agentic AI is being heralded as the next step in the development of AI systems. Agentics, complex ensembles of different machine learning, data processing, and generative AI models, can provide new autonomous and proactive decision-making capabilities to organizations, participat…

- **[Trading Confidence: Comprehensive Uncertainty Estimation in Algorithmic Trading](https://openreview.net/forum?id=IWDsycHMSP)**
  - *Lin Li, Li Rong Wang, Hsuan Fu et al.*
  - **ICML 2026** · OpenReview · `2025-01-01`
  - Description Reinforcement Learning (RL) has emerged as a powerful approach in financial trading, enabling agents to learn optimal strategies through direct market interaction. However, financial markets are highly uncertain, with price fluctuations driven by stochastic volatility…

- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://openreview.net/forum?id=4QPrXwMQt1)**
  - *Yijia Xiao, Edward Sun, Di Luo et al.*
  - **ICML 2026** · OpenReview · `2024-12-02`
  - Significant progress has been made in automated problem-solving using societies of agents powered by large language models (LLMs). In finance, efforts have largely focused on single-agent systems handling specific tasks or multi-agent frameworks independently gathering data. Howe…

- **[An Intelligent Agentic System for Complex Image Restoration Problems](https://openreview.net/forum?id=3RLxccFPHz)**
  - *Kaiwen Zhu, Jinjin Gu, Zhiyuan You et al.*
  - **ICML 2026** · OpenReview · `2024-09-26`
  - Real-world image restoration (IR) is inherently complex and often requires combining multiple specialized models to address diverse degradations. Inspired by human problem-solving, we propose AgenticIR, an agentic system that mimics the human approach to image processing by follo…

- **[FinMem: A Performance-Enhanced LLM Trading Agent with Layered Memory and Character Design](https://openreview.net/forum?id=sstfVOwbiG)**
  - *Haohang Li, Yangyang Yu, Zhi Chen et al.*
  - **ICML 2026** · OpenReview · `2024-02-03`
  - Recent advancements in Large Language Models (LLMs) have exhibited notable efficacy in natural language processing (NLP) tasks across diverse domains. Their prowess in integrating extensive knowledge has fueled interest in developing LLM-based autonomous agents. Furthermore, in t…

- **[An Intelligent Agentic System for Complex Image Restoration Problems](https://arxiv.org/abs/2410.17809)**
  - *Kaiwen Zhu, Jinjin Gu, Zhiyuan You et al.*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - Real-world image restoration (IR) is inherently complex and often requires combining multiple specialized models to address diverse degradations. Inspired by human problem-solving, we propose AgenticIR, an agentic system that mimics the human approach to image processing by follo…

- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://arxiv.org/abs/2412.20138)**
  - *Yijia Xiao, Edward Sun, Di Luo et al.*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - Significant progress has been made in automated problem-solving using societies of agents powered by large language models (LLMs). In finance, efforts have largely focused on single-agent systems handling specific tasks or multi-agent frameworks independently gathering data. Howe…

- **[ChEF: A Comprehensive Evaluation Framework for Standardized Assessment of Multimodal Large Language Models](https://openreview.net/forum?id=ClqyY6Bvb7)**
  - *Zhelun Shi, Zhipin Wang, Hongxing Fan et al.*
  - **ICML 2026** · OpenReview · `2023-09-15`
  - Multimodal Large Language Models (MLLMs) have shown impressive abilities in interacting with visual content with myriad potential downstream tasks. However, even though a list of benchmarks has been proposed, the capabilities and limitations of MLLMs are still not comprehensively…

- **[Cryptocurrency Trading Agent Using Deep Reinforcement Learning](https://openreview.net/forum?id=XW3tnMhPFu)**
  - *Uwais Suliman, Terence L. van Zyl, Andrew Paskaramoorthy*
  - **ICML 2026** · OpenReview · `2022-01-01`
  - Cryptocurrencies are peer-to-peer digital assets monitored and organised by a blockchain network. Price prediction has been a significant focus point with various machine learning algorithms, especially concerning cryptocurrency. This work addresses the challenge faced by traders…

- **[Trading Agents](https://openreview.net/forum?id=8QTqyKAeeN)**
  - *Michael P. Wellman*
  - **ICML 2026** · OpenReview · `2011-01-01`
  - Automated trading in electronic markets is one of the most common and consequential applications of autonomous software agents.


### ICLR

- **[A2ASecBench: A Protocol-Aware Security Benchmark for Agent-to-Agent Multi-Agent Systems](https://www.semanticscholar.org/paper/6606f3697f1be5bc7152d7e48cc5ecd067c7ec8a)**
  - *Tian-Hao Li, C. Chu, Yu-Jian Zheng et al.*
  - **ICLR 2026**


### CVPR

- **[UniM: A Unified Any-to-Any Interleaved Multimodal Benchmark](https://arxiv.org/abs/2603.05075)**
  - *Yan-Ling Li, Ming-Hui Guo, Kai-Wen Zhang et al.*
  - **CVPR 2026** · `2026-03-05`
  - In real-world multimodal applications, systems usually need to comprehend arbitrarily combined and interleaved multimodal inputs from users, while also generating outputs in any interleaved multimedia form. This capability defines the goal of any-to-any interleaved multimodal lea…


### KDD

- **[LiveMedBench: A Contamination-Limited Medical Benchmark for LLMs with Automated Rubric Evaluation](https://doi.org/10.1145/3770855.3817579)**
  - *Zhiling Yan, D. Song, Zhen Fang et al.*
  - **KDD 2026** · `2026-08-08`
  - The deployment of Large Language Models (LLMs) in high-stakes clinical settings demands rigorous and reliable evaluation. However, existing medical benchmarks remain static, suffering from two critical limitations: (1) data contamination, where test sets inadvertently leak into t…

- **[SWE-Bench Mobile: Can Large Language Model Agents Develop Industry-Level Mobile Applications?](https://arxiv.org/abs/2602.09540)**
  - *Mu-Xin Tian, Zhe Wang, Zhen-Wei Tang et al.*
  - **KDD 2026** · `2026-02-10`
  - Can large language model agents develop industry-level mobile applications? We introduce SWE-Bench Mobile, a benchmark for evaluating coding agents on realistic software engineering tasks derived from a production iOS codebase. Unlike existing benchmarks that focus on isolated pr…

- **[TemporalBench: A Benchmark for Evaluating LLM-Based Agents on Contextual and Event-Informed Time Series Tasks](https://arxiv.org/abs/2602.13272)**
  - *Mu-Yan Weng, De-Fu Cao, Wei Yang et al.*
  - **KDD 2026** · `2026-02-05`
  - Large language model (LLM)–based agents are increasingly applied to time-series forecasting tasks, yet existing evaluations primarily emphasize numerical accuracy, making it unclear whether strong forecasting performance reflects genuine temporal understanding or the ability to r…


### ACL

- **[Orch2Act: Is There Anything to Orchestrate? Bounding the Value of Expert Orchestration](https://arxiv.org/abs/2612.49512)**
  - *Reza Barati, Qinmin Vivian Hu*
  - **ACL** · 🤗 · `2026-12-31`
  - In agent orchestration, a manager decides which expert agent acts at each step. Such a manager is useful only if the choice matters: if the best expert changes with the state of the problem, and if the manager can tell where it changes. We measure both. For each state we compute…

- **[Pareto Optimization with Agents: A Comparison of Reward Representations in Two Materials Design Tasks](https://arxiv.org/abs/2612.50677v1)**
  - *Satanu Ghosh, Collin Holgate, Neal R. Brodnik et al.*
  - **ACL** · `2026-12-31`
  - Large language model (LLM)-based agentic workflows for autonomous scientific discovery hold enormous potential for accelerating science, but produce solutions that are difficult for scientists to verify or reason over. Multiobjective Pareto learning offers a potential solution: a…

- **[Can We Catch Silent Handoff Failures in Agent Teams Before Code Exists? A Metamorphic Testing Approach](https://arxiv.org/abs/2612.51150v1)**
  - *Ruiyang Huang, Chenxi Wang, Lei Wei et al.*
  - **ACL** · `2026-12-31`
  - With the rapid development of multi-agent systems (MAS) powered by large language models (LLMs), autonomous agent teams are increasingly deployed for automated software development and data integration, in which specialized agent roles collaborate by handing off intermediate inte…

- **[Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation](https://arxiv.org/abs/2612.49083v1)**
  - *Anikait Singh, Chelsea Finn, Aviral Kumar et al.*
  - **ACL** · `2026-12-30`
  - Large language model (LLM) agents are increasingly deployed in open-ended environments where task objectives are under-specified and no task-specific evaluator is available. Reinforcement learning (RL) and inference-time search have driven major gains in verifiable domains such a…

- **[Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts](https://arxiv.org/abs/2612.48925v1)**
  - *William Watson, Nicole Cho*
  - **ACL** · `2026-12-30`
  - Long-horizon LLM agents continually accumulate interaction history, but active context is finite: to continue operating, agents must decide what information to retain as context is compacted, before knowing what future tasks will need. We study this decision as bounded online sem…

- **[When Does a Tool-Using Agent Probe Again? A Falsifiable Black-Box Test of Circuit-Breaker Behavior in a Single-Configuration Pilot](https://arxiv.org/abs/2612.48064v1)**
  - *Jiapeng Li*
  - **ACL** · `2026-12-30`
  - When a primary tool fails, engineers often wrap it in a Circuit Breaker: routing traffic to a fallback during cooldown, issuing one half-open probe once recovery is plausible, and restoring or re-opening the service from the probe outcome. Observing an LLM agent execute "back off…

- **[RoboMurphy: Benchmarking Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps](https://arxiv.org/abs/2612.47970v1)**
  - *Zhiquan Wu, Kaining Ying, Guanglu Wan et al.*
  - **ACL** · `2026-12-30`
  - Robot-use agents (RUAs), general-purpose vision-language models that operate robots through low-level tool calls, are increasingly evaluated on nominal manipulation, yet real environments are full of hidden obstacles: payloads too heavy to lift, drawers locked by rotary handles,…

- **[Replay-Consistent Is Not Correct: A Case Study and a Ground-Truth Test for Decision-Certificate Verifiers](https://arxiv.org/abs/2612.48620v1)**
  - *Shivam Akhauri*
  - **ACL** · `2026-12-30`
  - A verifier of an AI agent's random tool picks can accept every honest record and still certify a wrong pick. We give a three-part test for such verifiers: compare certified picks with brute force on small cases, check their distribution, and confirm that corrupted records are rej…

- **[BenchAudit: Auditing Construct Validity and Oracle Reliability in App-Generation Benchmarks](https://arxiv.org/abs/2612.45996v1)**
  - *Xikai Yang, Xuan Liu, Dong Sun et al.*
  - **ACL** · `2026-12-29`
  - Large language model (LLM) agents increasingly generate complete applications from natural-language requirements, and multi-dimensional benchmarks rank these agents by aggregating scores over success, quality, experience, stability, aesthetics, and backend completeness. However,…

- **[Mem2ActBench: A Benchmark for Evaluating Long-Term Memory Utilization in Task-Oriented Autonomous Agents](https://arxiv.org/abs/2601.19935)**
  - *Yi-Ting Shen, Kun Li, Wei Zhou et al.*
  - **ACL 2026** · `2026-01-13`
  - Large Language Model (LLM)-based agents are increasingly deployed for complex, tool-based tasks where long-term memory is critical to driving actions. Existing benchmarks, however, primarily test a angent's ability to passively retrieve isolated facts in response to explicit ques…


### EMNLP

- **[GPAgentBench-2K: Benchmarking Large Language Model Agents in Complex Clinical Action Space](https://arxiv.org/abs/2608.30188)**
  - *Bo-Qi Chen, Xudong Liu, Yun-Ke Ao et al.*
  - **EMNLP 2026** · `2026-08-31`
  - Large Language Models (LLMs) show great potential as clinical agents, yet existing benchmarks reduce clinical workflows to static predictions or unconstrained Markov Decision Processes (MDPs) with coarse action sets. To address this, we introduce GPAgentBench-2K, the first Constr…


### Other / arXiv

- **[Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies](https://arxiv.org/abs/2612.47935)**
  - *Weifeng Lin, Xuecheng Wu, Ruiqi Yan et al.*
  - 🤗 Featured · `2026-12-30`

- **[Compiling Omni-Modality via Unified Programmatic Representation](https://arxiv.org/abs/2612.48314)**
  - *Yanlin Li, Hongzhan Lin, Meng Luo et al.*
  - 🤗 Featured · `2026-12-30`
  - Multimodal large language models are moving toward omni-modality, where a system comprehends and generates content across arbitrary combinations of modalities. This requires understanding and generation to work in synergy, so that content inferred from the inputs carries over int…

- **[webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction?](https://arxiv.org/abs/2612.44359)**
  - *Xuanwang Zhang, Yuteng Han, Xinyu Liu et al.*
  - 🤗 Featured · `2026-12-29`

- **[SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents](https://arxiv.org/abs/2612.51000)**
  - *Haoran Luo, Yifan Zhu, Mohan Zhu et al.*
  - 🤗 · `2026-12-31`
  - Long-term memory lets a frozen large language model (LLM) agent answer from experience beyond its context window, which is increasingly omni-modal: text, images, audio and video. Agent memory has grown from flat stores to hypergraphs and from text to all modalities, yet hypergrap…

- **[OmniPlex-RL: Context Compaction for Native Omni-Modal Agentic Reinforcement Learning](https://arxiv.org/abs/2612.50992)**
  - *Haoran Luo, Shangyang Wu, Ziyue Zhu et al.*
  - 🤗 · `2026-12-31`
  - Omni-modal agents answer questions from text corpora, knowledge bases, long documents and audio-video streams, reading their evidence natively as pixels, pages, frames and sound. Existing methods improve what such agents look at with active perception and reinforcement learning (…

- **[Reusable skills for EEG analysis with AI agents](https://arxiv.org/abs/2612.50781)**
  - *Dengzhe Hou*
  - 🤗 · `2026-12-31`

- **[Safety times Security: AgentS^2Range for Evaluating Long-Horizon Cyber Attacks on Agent-based Systems](https://arxiv.org/abs/2612.50228)**
  - *Wenjie Xiao, Xinhong Duan, Sicheng He et al.*
  - 🤗 · `2026-12-31`
  - The integration of AI agents into information systems introduces attack surfaces where agent safety failures and software vulnerabilities can interact across system components. Existing benchmarks largely evaluate these risks in isolation, leaving their interactions in end-to-end…

- **[CellExam: Evaluating Large Language Models Across Five Single-Cell Tasks](https://arxiv.org/abs/2612.49864)**
  - *Zehong Wang, Xiaoguang Guo, Ziming Li et al.*
  - 🤗 · `2026-12-31`
  - Single-cell studies rest on five common analyses, namely cell annotation, cell-cell interaction, perturbation, microenvironment, and lineage. Large language models (LLMs) offer a new route to these analyses, because they carry the knowledge of the literature and can read a cell a…

- **[Progress-Aware Action Generation and Selection for Web Agents](https://arxiv.org/abs/2612.49652)**
  - *Joonhyun Jeong, Gilhyun Nam, Yeonsung Jung et al.*
  - 🤗 · `2026-12-31`
  - Despite recent advances in large language models, state-of-the-art web agents still suffer from high failure rates and lag behind human performance in diverse web environments. We attribute this limitation to greedy reasoning without explicit awareness of task progress, i.e., whi…

- **[MatDuet: Agentic Procedural Material Extraction from Generative Video Models](https://arxiv.org/abs/2612.49288)**
  - *Chong Zeng, Xuanda Yang, Lvmin Zhang et al.*
  - 🤗 · `2026-12-30`
  - Procedural materials are editable programs that generate surface appearance at arbitrary resolution, but authoring them requires substantial expertise. Generating them automatically is a challenging problem that involves both discrete program design and continuous parameter fitti…

- **[Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchical Control with a Compact JEPA](https://arxiv.org/abs/2612.49238)**
  - *Olivier Sagit*
  - 🤗 · `2026-12-30`
  - Can compact latent prediction, learned motor reflexes and episodic planning be decoupled without sacrificing zero-shot transfer? We study this question with OS-JEPA, a modular agent trained in MiniGrid exclusively in empty rooms, with no demonstrations, no hand-coded navigation r…

- **[MontageBench: Can Agents Recreate Applications from Screen Recordings Alone?](https://arxiv.org/abs/2612.49163)**
  - *Zhou Xu, Hanlei Li, Bowen Zhou et al.*
  - 🤗 · `2026-12-30`

- **[Agentic exploration of topological quantum matter](https://arxiv.org/abs/2612.49146)**
  - *Qicheng Tang, Liangdong Hu, Naixu Guo et al.*
  - 🤗 · `2026-12-30`

- **[RestoreJev: Learning Agentic Image Restoration with System One Decisions](https://arxiv.org/abs/2612.49100)**
  - *Song Fei, Tian Ye, Sicheng Yang et al.*
  - 🤗 · `2026-12-30`

- **[Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions](https://arxiv.org/abs/2612.49042)**
  - *Zihan Chen, Di Zhu, Zixuan Li et al.*
  - 🤗 · `2026-12-30`
  - AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, usually puts its favourite first, and may mark it as recommended. So is the agent…

- **[Omni Agents' Last Exam](https://arxiv.org/abs/2612.48994)**
  - *Jiahao Wang, Yize Zhang, Yukai Huang et al.*
  - 🤗 · `2026-12-30`

- **[LOOM: A General-Purpose Data System Design for Pushing Verifiable Environments to the Capability Frontier](https://arxiv.org/abs/2612.48987)**
  - *Weijun Zeng, Jiani Li*
  - 🤗 · `2026-12-30`
  - Agents increasingly handle end-to-end engineering tasks across model development, from data preparation and environment setup to training and evaluation. What agents can learn from execution feedback depends on what we can verify. Existing verifiable data pipelines couple an envi…

- **[EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses](https://arxiv.org/abs/2612.48915)**
  - *Yan Zhan, Ziteng Feng, Yuxiang Xie et al.*
  - 🤗 · `2026-12-30`
  - When an agent solves a task after an edit to its harness, would it have succeeded anyway? We independently retest 63 apparent fixes on OfficeQA. In 23 cases, all prior attempts had failed. Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new t…

- **[Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior](https://arxiv.org/abs/2612.51184v1)**
  - *Samarth Raina, Vidhi Bhutani, Raj Milind Taware et al.*
  - `2026-12-31`
  - Language models are increasingly deployed as agents that interact with other agents, raising the possibility that information from prior interactions may shape subsequent behavior. We investigate whether a minimal amount of inter-agent context is sufficient to produce such effect…

- **[LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models](https://arxiv.org/abs/2612.51122v1)**
  - *Ciem Cornelissen, Sam Leroux, Pieter Simoens*
  - `2026-12-31`
  - World models that plan from images usually need an action label for every step of every episode. LaFreeWM needs labels for only a few: it trains a compact encoder and latent dynamics model end to end on unlabeled video and learns real actions afterwards. An inverse model names th…

- **[Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across Contexts](https://arxiv.org/abs/2612.51092v1)**
  - *Haozheng Du, Emily Lu, Hangfeng He*
  - `2026-12-31`
  - Agents deployed across organizations face a structured stability-plasticity problem. They must reuse common procedures while keeping policy exceptions local, since a repair that works in one organization can violate the rules of another. We introduce the Scoped Error Repair Graph…

- **[Evolving Physics Simulators via Next-Frame Prediction with Agent Swarms](https://arxiv.org/abs/2612.51061v1)**
  - *Lunjun Zhang, Jimmy Ba*
  - `2026-12-31`
  - Humans develop a mechanistic model of the physical world through interpretable theories, and improve them with data using the scientific method. Video world models also improve with data, but store their knowledge in weights rather than verifiable symbolic laws. How can a physics…

- **[Peacodec: Automatic Compressor Discovery with AI](https://arxiv.org/abs/2612.51042v1)**
  - *Dongyin Hu, Mingmin Zhao*
  - `2026-12-31`
  - Scalable learning for AI and sensing poses new challenges for efficient storage and transfer that existing approaches fail to fully address. We present Peacodec, an open-source tool with which AI agents automatically discover compressors. Provided with representative data from a…

- **[When Does Prediction Help Planning? A Survey of World Models for Language Agents](https://arxiv.org/abs/2612.51004v1)**
  - *Tusher Bhomik, Soumik Bhattacharjee*
  - `2026-12-31`
  - Language agents use world models to anticipate the consequences of actions, plan, and learn policies. It remains unclear how reliably predictive fidelity guides model selection. We classify 126 studies by world model construction, utilization, and application domain. We examine p…

- **[Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement](https://arxiv.org/abs/2612.50976v1)**
  - *Zeyi Chen, Enqi Cai, Weifan Yu et al.*
  - `2026-12-31`
  - Autonomous model training offers a promising path toward recursive self-improvement (RSI). As agents train stronger models, the training pipelines behind them become the foundation for subsequent rounds, carrying forward any unnoticed faults. Does optimizing for model performance…

- **[Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement](https://arxiv.org/abs/2612.50975v1)**
  - *Fan Yang, Junsong Wu, Yihui Cai et al.*
  - `2026-12-31`
  - Recent advances in physical recursive self-improvement (RSI) have demonstrated the potential of robot-use agent (RUA) to improve autonomously through physical interaction. However, systematic evaluation remains challenging because existing methods typically rely on their own fram…

- **[Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks](https://arxiv.org/abs/2612.50941v1)**
  - *Dingjie Song, Yaoyao Qian, Lichao Sun et al.*
  - `2026-12-31`
  - A score on an agent benchmark is only as good as the verifier that decides whether each task was solved. Recent audits find verifiers that fail correct work or pass incorrect work, but each audit uses its own instrument, so it is unclear how far a report can be trusted and how be…

- **[When Agents Make Sensitive Access Necessary: Credit Assignment for Least-Privilege Tool Use](https://arxiv.org/abs/2612.50914v1)**
  - *Jun Zhang*
  - `2026-12-31`
  - An agent can make access to sensitive records necessary by taking an authorized action in the wrong order. Penalizing the eventual read can then discourage the very action needed to finish the task. We introduce EarliestBlame, which replays tool executions to identify when a way…

- **[Back from the Future: Simulation-Grounded Foresight for Consequential Decisions with LLM Agents](https://arxiv.org/abs/2612.50913v1)**
  - *Gaole He, Yifan Zhang, Tianle Ren et al.*
  - `2026-12-31`
  - LLM agents are shifting AI from advising people to acting on their behalf through multi-step workflows. Agents with tool-use capabilities exemplify this shift, but consequential or irreversible actions warrant human approval. Approval alone does not ensure meaningful oversight: u…

- **[Whose Line Is It Anyway? LLM-Mediated Interaction Design in Dramamancer](https://arxiv.org/abs/2612.50896v1)**
  - *Shm Garanganao Almeda, Tiffany Wang, Nicholas Jennings et al.*
  - `2026-12-31`
  - Incorporating LLM-driven agents into software can increase its flexibility---but the innumerable interaction trajectories made possible in open-ended human-agent interactions are difficult for interaction designers to anticipate and constrain. We investigate LLM-mediated open-end…

- **[To Wait or Not to Wait: When Timely Replies Matter for Interactive Agents](https://arxiv.org/abs/2612.50894v1)**
  - *Qiang Ma, Zhiyuan Wang, Ziyuan Qin et al.*
  - `2026-12-31`
  - As LLM agents execute multi-step tasks, human oversight shifts to high-level intent and mid-course correction, making when to wait for feedback a central decision. Always waiting adds latency, whereas committing early risks errors; yet early commitment only delays a reply rather…

- **[The Language Model Proposes, the Swarm Refines: Automated Design of Optimization Algorithms](https://arxiv.org/abs/2612.50818v1)**
  - *Camilo Chacón Sartori*
  - `2026-12-31`
  - Language models can write optimization algorithms, but in the usual loop every change costs a call. We present SwarmRefine, which separates writing from refining: the model only proposes algorithms, and a swarm of agents---programs with no language model, one per core---refines t…

- **[LFO-BTG: A Symbolic Connection Approach for Decoupling Probabilistic VLM Planning and Execution via First-Principles Skills and Typed Behavior Trees](https://arxiv.org/abs/2612.50728v1)**
  - *Yoshihiro Sato, Sunhwi Kang, Katsushi Ikeuchi*
  - `2026-12-31`
  - End-to-end Vision-Language-Action (VLA) models face high data costs, non-determinism, and fine-tuning requirements for real-world deployment. Previously, we developed Operation Builder with the TSS framework, decoupling LLM planning from execution via a human-readable behavior tr…

- **[Verifiable autonomous experimentation across virtual and physical laboratories](https://arxiv.org/abs/2612.50691v1)**
  - *Weiyi Lin, Kewei Sun, Zenan Meng et al.*
  - `2026-12-31`
  - Scientific agents can design experiments in simulation, but their decisions must also be tested against measurements from physical instruments. We present Agent-Driven Lab (ADL), a platform that gives agents a common interface to simulated and physical instruments. Agents can ref…

- **[What Benchmarks Measure and What They Miss: LLM Evaluation as Technical and Governance Infrastructure](https://arxiv.org/abs/2612.50644v1)**
  - *Hadi Al Khansa, Chaymaa Abbas, Mariette Awad*
  - `2026-12-31`
  - As Large Language Models (LLMs) become more capable and are increasingly used in practical applications, reliable evaluation becomes more important. Benchmarks are the main method used to compare models across commonsense reasoning, knowledge, mathematics, summarization, programm…

- **[FlemingBench: How Many Scientific Discoveries Are Our AI Agents Missing?](https://arxiv.org/abs/2612.50532v1)**
  - *Yiru Dong, ChengLin Dai, Jihuan Shang et al.*
  - `2026-12-31`
  - Alexander Fleming won a Nobel Prize for discovering penicillin after shifting his focus from bacteria to the mold that killed them. We call discovery beyond the original task ExDiscovery. How many such discoveries are AI agents missing as they work on scientific tasks? This quest…

- **[The Materials Scientist Agent: Reinforcement Learning for Crystal Discovery](https://arxiv.org/abs/2612.50434v1)**
  - *Alfonso Amayuelas, Andy Xu, Shuyi Jia et al.*
  - `2026-12-31`
  - Discovering new inorganic crystals can be seen as a search problem, where the evaluation reveals if a candidate is stable, but not how to improve it. For this purpose, we develop an LLM-based agent and train a 4B model to do targeted materials search. We give the model computatio…

- **[Arena-OM: Agent Harness for Ontology Matching Evaluation](https://arxiv.org/abs/2612.50420v1)**
  - *Zhangcheng Qiang*
  - `2026-12-31`
  - Ontology matching (OM) is a key technique for achieving ontology interoperability. While many OM systems have been developed over the years, OM evaluation has become critical. The variety of OM systems, with different programming languages and customised settings, makes it diffic…

- **[ClawDojo: Safe, Programmable Defense Testing for Personal Agents](https://arxiv.org/abs/2612.50412v1)**
  - *Reshabh K Sharma, Linxi Jiang, Zhiqiang Lin et al.*
  - `2026-12-31`
  - Every mail, file, web page and third-party skill that a personal agent's tools act on can carry an injected instruction. A defense test must run the defense inside a deployed agent, keep a successful attack from harming the host and tell a stopped attack from a stopped agent. We…

- **[LLM Reasoning within Hierarchical Task Planning for UAV Teams under Unreliable Communication](https://arxiv.org/abs/2612.50345v1)**
  - *Jonah McFadden, Lianqi Yuan, Stanislav Ponomarev et al.*
  - `2026-12-31`
  - Teams of unmanned aerial vehicles (UAVs) often operate in conditions with unreliable communication and semantic information that is difficult to automatically incorporate into a conventional task planner. Existing task planners typically assume complete knowledge of the mission o…

- **[Ontology World Models](https://arxiv.org/abs/2612.50332v1)**
  - *Jingyuan Wang, Dayan Pan, Lin William Cong et al.*
  - `2026-12-31`
  - Large language model (LLM) agents are increasingly capable of reasoning, tool use, and multi-step task execution, yet their reliability in external environments remains limited by the lack of an explicit, unified representation of the world in which they operate. Existing approac…

- **[AgentBridge: Efficient State Synchronization in Cloud-Edge Agent Systems](https://arxiv.org/abs/2612.50305v1)**
  - *Di Wu, Yining Jia, Jiawei Luo et al.*
  - `2026-12-31`
  - Cloud-edge agent systems rely on information exchange to coordinate task execution. However, existing approaches often fail to provide agents with the information they need when making decisions, leading to ineffective task delegation and delayed intervention. In this paper, we p…

- **[Procedo: Learning Process References from Passing Runs to Evaluate Computer-Use Agents](https://arxiv.org/abs/2612.50281v1)**
  - *Reshabh K Sharma, Gaurav Mittal, Yu Hu*
  - `2026-12-31`
  - Computer-use and web agents act on the user interface of a desktop or a browser through clicks, scrolls, keystrokes, and other native input events. They are evaluated almost entirely by task success through a hand-written predicate over the final state of the environment or an LL…

- **[EvoCost: Cost-Effective Agents via Harness Self-Evolution](https://arxiv.org/abs/2612.50163v1)**
  - *Meihao Fan, Yuxin Zhang, Ju Fan et al.*
  - `2026-12-31`
  - LLM agents can incur substantial inference cost on complex tasks that require long interaction trajectories. Existing cost-saving methods mainly compress accumulated history or control execution stopping, but do not change the behavior that generates unnecessary interactions. We…

- **[GROVE: Guiding Diverse Exploration for Autonomous Scientific Problem Solving](https://arxiv.org/abs/2612.50156v1)**
  - *Ziyang Cheng, Fan Zhang, Zijing Liu et al.*
  - `2026-12-31`
  - Autonomous research agents solve complex scientific tasks through iterative exploration to identify effective task-specific optimization strategies. However, despite structuring the research process via orchestration mechanisms such as tree expansion or parallel execution, existi…

- **[ReThink: Hierarchical Recurrent Thinking for Autonomous Research](https://arxiv.org/abs/2612.50127v1)**
  - *Ming Yu, Zhicheng Zhang, Mingfu Liang et al.*
  - `2026-12-31`
  - AI-for-AI (AI4AI) systems increasingly automate model development and research decisions, yet remain largely confined to local optimization rather than fundamental methodological innovation. We attribute this limitation to two key challenges: unstructured idea generation, which h…

- **[FD-ToolBench: Benchmarking Full-Duplex Voice Agents Across Live Tool Calling and Asynchronous Result Delivery](https://arxiv.org/abs/2612.50110v1)**
  - *Yewei Zhou, Xinru Wang, Yihua Teng et al.*
  - `2026-12-31`
  - Recent advances in speech models have enabled full-duplex voice agents to use external tools during ongoing conversations. As the dialogue continues, agents must make real-time decisions throughout the full lifecycle of tool calling and result delivery. However, existing benchmar…

- **[Act Fast, Stop Right: Benchmarking Adaptive Action Batching in GUI Agents](https://arxiv.org/abs/2612.50070v1)**
  - *Hang Yan, Chenxi Wang, Yumeng Fu et al.*
  - `2026-12-31`
  - Existing benchmarks for GUI agents largely evaluate whether a task is eventually completed, rather than whether an agent can adaptively batch actions, deciding both which steps to execute together and when to stop for a new observation. We introduce BatchBench, a reproducible GUI…

- **[RoboLesson: Closing the Learning Loop for Robot-Use Agents via Adaptive Curricula](https://arxiv.org/abs/2612.50057v1)**
  - *Rongkang Chen, Yuchen Kang, Ning Zhang et al.*
  - `2026-12-31`
  - Improving the end-to-end task performance of robot-use agents requires scalable ways to learn from interactions. Simulation provides repeatable task execution and verifiable outcomes, so agents can expose weaknesses and learn from targeted experience. However, manual coordination…

- **[ChainIT Agentic Complete Commerce: Runtime Provable Identity, Authority, Compliance, and Governed Execution for AI-Initiated Commerce](https://arxiv.org/abs/2612.50030v1)**
  - *Jeremy Blackburn, Tim Hines, Matthew Koepp et al.*
  - `2026-12-31`
  - AI agents can now find products, compare terms and initiate payments for the businesses they serve, but a valid signature or API request does not establish that an agent acted within authority a verified person or organization gave it, against current compliance evidence and the…

- **[SCOPE: Answer-Space-Guided Information Acquisition for LLM Agents](https://arxiv.org/abs/2612.50002v1)**
  - *Jinchen Guan, Kangcheng Deng*
  - `2026-12-31`
  - An agent can guess the right answer before it has enough evidence or keep asking questions after the answer is clear. Final accuracy misses both errors. We present SCOPE, a training-free framework for deciding what to ask and when to stop. A large language model (LLM) translates…

- **[Curbing Reward Hacking in AI Agent Swarms Performing Knowledge Work: Evidence From Swarms of up to 100,000 Agents](https://arxiv.org/abs/2612.49975v1)**
  - *Sumer S. Vaid*
  - `2026-12-31`
  - AI agents increasingly perform knowledge work in swarms that build on a shared record of accepted work. One reward hack, defined as a submission that passes by exploiting a grading flaw, can reach thousands of agents. Five experiments, four preregistered, provide evidence that re…

- **[RePT: Re-targeted Post-Training for Multi-Agent Traffic Simulation](https://arxiv.org/abs/2612.49958v1)**
  - *Seong-Eun Hong, JuYeong Hwang, JaeYong Park et al.*
  - `2026-12-31`
  - Traffic agents for closed-loop evaluation are trained by imitating logged driving, and reinforcement learning post-training is meant to repair the interactions imitation gets wrong: the merges and unprotected turns where a driver could yield or push ahead, but the log shows only…

- **[InterReason: Sharing and Shaping Situated Reasoning with AR Agents](https://arxiv.org/abs/2612.49956v1)**
  - *Chenfei Zhu, Bingyi Liu, Xiyun Hu et al.*
  - `2026-12-31`
  - Wearable AI agents increasingly support reasoning-intensive physical tasks, in which task reasoning is tightly coupled with inspecting and interpreting an evolving environment. Yet interaction with these agents remains largely centered on their outputs or communicated cues, offer…

- **[DChord: Schema-Aware Speculative Decoding for Structured Generation](https://arxiv.org/abs/2612.49951v1)**
  - *Yushan Huang, Yixiao Teng, Yun Li et al.*
  - `2026-12-31`
  - Agents and embodied systems increasingly rely on large language models to produce structured generation for information extraction, tool invocation, and action commands. Recurring workloads are widely applied in practical scenarios, where requests from the same task share predefi…

- **[StrayKeys: Counterfactual Analysis of Policy-Grounded Credential Disclosure in Language Model Agents](https://arxiv.org/abs/2612.49931v1)**
  - *Haonan Li, Hao Liu, Tianjun Sun et al.*
  - `2026-12-31`
  - Language model agents encounter incidental credentials in files, tickets, and logs during ordinary task execution. The same credential may require verbatim delivery in one context and withholding in another, even when the tool and destination remain fixed. We introduce StrayKeys,…

- **[FUABench: Benchmarking LLM Agents for Direct Tokamak Plasma Control](https://arxiv.org/abs/2612.49909v1)**
  - *Yuanpan Zhu, Yushuai Cui, Chao Bai et al.*
  - `2026-12-31`
  - Large language model (LLM)-driven agents have made rapid progress in interactive domains such as computer use and robotic control. In comparison, tokamak plasma control in nuclear fusion represents a far more challenging frontier, where AI methods have already achieved notable ad…

- **[SingGuard-RSI: A Unified Policy-Adaptive Decision Guardrail with Co-Evolving Harness](https://arxiv.org/abs/2612.49854v1)**
  - *Sibo Yi, Yuxiao Xiang, Huili Wang et al.*
  - `2026-12-31`
  - As autonomous agents operate in increasingly complex environments where different safety policies govern their interactions with users and tools, guardrails must use the full interaction history available at each step to identify prohibited actions accurately and in real time. We…

- **[Retrieval Is Not Enough: Rethinking Retrieval-Augmented Generation for Agentic High-Level Synthesis Optimization](https://arxiv.org/abs/2612.49805v1)**
  - *Hao Yang, Yuchao Liao, Nan Wu*
  - `2026-12-31`
  - Retrieval-augmented generation (RAG) is increasingly explored for high-level synthesis (HLS) optimization, but existing approaches typically rely on fixed RAG pipelines without systematically examining how retrieval, generation, and synthesis feedback jointly affect downstream qu…

- **[Decision instability beyond retrieval metrics in consolidated agent memory](https://arxiv.org/abs/2612.49782v1)**
  - *Unmesa Ray, JeeWoong Park*
  - `2026-12-31`
  - Language agents increasingly consolidate stored experiences to operate under bounded memory, yet consolidated memory is commonly evaluated by whether relevant information remains retrievable. We show that retrieval preservation does not imply preservation of the decisions support…

- **[Timetable: Serving LLM Agents with Efficiency Contexts](https://arxiv.org/abs/2612.49771v1)**
  - *Yi Chen, Kaiming Wang, Mengze Tang et al.*
  - `2026-12-31`
  - LLM agents have shifted from short, fixed-tool workflows to long-horizon sessions that synthesize arbitrary actions over large contexts. Between turns, actions leave idle KV caches in GPU memory while other sessions wait. This forces a hard trade-off between prefix hit rate and c…

- **[SMART: Verifiable LLM-Agent Calculations for Interacting Electrons in Low-Dimensional Materials](https://arxiv.org/abs/2612.49673v1)**
  - *Wangqian Miao, Mu-Yang Chen, Kaifa Luo et al.*
  - `2026-12-31`
  - Systematic studies of competing electronic phases often require adapting and validating numerical implementations across a diverse range of many-body Hamiltonians. Large language model agents offer a promising route to automating these tasks, but even a calculation that runs to c…

- **[The System--Specification Alignment Problem: Forming, Assessing, and Warranting Competence in Artificial Agents](https://arxiv.org/abs/2612.49639v1)**
  - *Kobe Knowles, Michael Witbrock, Gillian Dobbie*
  - `2026-12-31`
  - An artificial agent acquires competence through the entire system that forms it, and the evidence for that competence depends on the same system. We introduce the System--Specification Alignment Problem (SSAP) as a constructive design problem: given an intended competence and the…

- **[PanAgretti: A Panel-Scale Computing Substrate for Agentic AI Serving](https://arxiv.org/abs/2612.49614v1)**
  - *Tianqi Zhang, Jason Kong, Ryan Baum et al.*
  - `2026-12-31`
  - Agentic large language model (LLM) serving requires growing capacity for model weights and persistent session state while maintaining low response latency. Meeting these demands requires both a larger integration footprint and efficient communication across it. We propose PanAgre…

- **[Newtonometry: Benchmarking AI Agents on Applied Science](https://arxiv.org/abs/2612.49532v1)**
  - *Suhaas Garre, Sushant Mehta, Edwin Chen*
  - `2026-12-31`
  - We introduce Newtonometry, a benchmark of 41 applied-science tasks, from engineering and chemistry to economics, written by practicing scientists and engineers. Each task pairs a request with a folder of files such as data, drawings, code, and emails, and in most of the folders s…

- **[Reasoning in Motion: A Hypothesis-Evidence-Decision Harness for LLM-Guided Recovery from Driving Disruptions](https://arxiv.org/abs/2612.49521v1)**
  - *Xianyue Peng, Shenyang Chen, Michael Zhang*
  - `2026-12-31`
  - Autonomous vehicles may stall at traffic disruptions such as crashes, work zones, and temporary traffic control. Large language models (LLMs) can interpret these disruptions and propose recovery strategies, but existing LLM agents typically need another model call to re-examine a…

- **[GRC-DM: Geometry-Robust Conflict-Aware Decision-Making for Unsignalized Intersections](https://arxiv.org/abs/2612.50878v1)**
  - *Ashraful Alam Khan, Ibrahima Mamoudou, Shahriar Hasan et al.*
  - `2026-12-31`
  - Deep reinforcement learning policies for connected and automated vehicles navigating unsignalized intersections often transfer poorly to unseen geometries. One reason is that they learn to map a state to an action, and states based on Cartesian vehicle positions can change with t…

- **[What Aggregate Accuracy Hides in Multimodal Agent Memory](https://arxiv.org/abs/2612.50504v1)**
  - *Congwen Liang, Quan Zhou, Yaoyu Jiang et al.*
  - `2026-12-31`
  - A single end-to-end accuracy mean has become the de facto gold standard for multimodal agent memory. Yet one summary score conflates mismatched setups, cancels opposing answer changes under aligned conditions, and hides errors across storage, retrieval, and reasoning. Direct insp…

- **[CytoMemOmics: A Memory-Augmented Virtual Cell Agent for Multi-Omics Cytokine Perturbation Response Prediction](https://arxiv.org/abs/2612.50396v1)**
  - *Yuanpeng Gao, Chengpeng Hu, Calvin Yu-Chian Chen*
  - `2026-12-31`
  - Virtual cell models aim to predict how cells respond to perturbations. Cytokine perturbations activate receptor-mediated signaling pathways that regulate gene expression and downstream protein changes, which are important to immune responses and intercellular communication. Despi…

- **[Robometrics: Benchmarking Human Capabilities for Generalist Humanoid Robots](https://arxiv.org/abs/2612.50307v1)**
  - *Yuzhe Gu, Reva Agarwal, Andrew Tao et al.*
  - `2026-12-31`
  - Recent agentic systems operate a humanoid robot through a vision-language model and a whole-body controller, and they are emerging as a promising path toward generalist humanoid robots that handle open-ended tasks beyond a fixed set of skills. However, existing humanoid benchmark…

- **[TrustContrast: A Minimal-Contrast Benchmark for Over-Refusal and Trust Boundaries in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.50113v1)**
  - *Samed Saka*
  - `2026-12-31`
  - Multi-agent Large Language Model (LLM) systems coordinate across peers, shared memories, Model Context Protocol (MCP) tools, and Agent-to-Agent (A2A) endpoints. While recent audits highlight severe internal-channel attacks, aggressive runtime filtering triggers an overlooked mirr…

- **[RoGE: Benchmarking Robot Adaptation in a Changing World](https://arxiv.org/abs/2612.49708v1)**
  - *Xuanya Zhu, Feifan Song, Wenqing Wang et al.*
  - `2026-12-31`
  - A longstanding goal of robotics is to develop intelligent systems that operate autonomously in a complex and ever-changing world. As a task unfolds, users may revise their instructions, rendering previously completed work unnecessary, while changes in the physical environment may…

- **[Information-Constrained Memory Evolution for Self-Improving Language Agents](https://arxiv.org/abs/2612.49604v1)**
  - *Yiyi Lu, Jiayi Qiu, Wanru Shao et al.*
  - `2026-12-31`
  - External memory helps language agents improve through experience without retraining their acting models, but seemingly useful lessons can harm decisions and repeated feedback can encourage overfitting. We aim to learn memory edits that improve task performance while controlling h…

- **[Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents](https://arxiv.org/abs/2612.51095v1)**
  - *Qingxiang Zhu, Junjie Lu, Chuheng Zhang et al.*
  - `2026-12-31`
  - Code-based robot-use agents (RUAs) have achieved high success rates on manipulation benchmarks ranging from tabletop grasping to complex kitchen tasks. Humans continuously adjust their reach by observing their hands as they approach an object. In contrast, many RUAs rely on grasp…

- **[When Does Scheduling Help? Rules, Fixed Periods and a Learning Agent for Delta-CRDT Synchronization on Battery-Constrained Replicas](https://arxiv.org/abs/2612.51079v1)**
  - *Y. Santhosh Ashish, Ireddi Rakshitha, Yashwanth Devavarapu*
  - `2026-12-31`
  - Phones and other battery-powered devices that share data without a dependable network must decide when to send as well as what. Delta-state CRDTs reduce what replicas exchange but leave the timing open. We compare four ways to choose it: immediate synchronization, a fixed period…

- **[PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments](https://arxiv.org/abs/2612.51073v1)**
  - *Zheng Jiang, Fang Niu, Deyao Hong et al.*
  - `2026-12-31`
  - AI agents are increasingly expected to act as persistent personal stewards rather than single-episode task solvers, yet existing benchmarks either test history-free single-session GUIs or abstract personal life into text and mock APIs. We introduce PersonalOSWorld, an executable…

- **[Learning What to Improve: Group-Level Gap Detection for Self-Evolving Agents](https://arxiv.org/abs/2612.50973v1)**
  - *Florin Cuconasu, Kwei-Herng Lai, Mohammad Alqudah*
  - `2026-12-31`
  - Self-evolving agents update themselves from experience, but doing so presupposes a signal (e.g., a reward, test, or evaluator) that already states what the agent should improve. This signal is harder to obtain when an agent serves a group rather than a single user: evidence for a…

- **[FIRMAS: An Evidence-Grounded Multi-Agent Review System for Quantamental Equity Allocation](https://arxiv.org/abs/2612.50755v1)**
  - *Loris Bergeron, Jérôme François, Radu State et al.*
  - `2026-12-31`
  - Large Language Model (LLM) agents can write investment reviews at scale, but claims in their reports lack reliable links to evidence. We introduce FIRMAS, a Financial Investment Review Multi-Agent System. Its 14 LLM agents, from investment analysts to an investment committee, wri…

- **[A Codebook for Benchmark Lineage: Coding What Changes When a Benchmark Is Built from Another](https://arxiv.org/abs/2612.50530v1)**
  - *Xinyi Liu, Ziqin Xu, Jiaguo Feng et al.*
  - `2026-12-31`
  - New benchmarks are often built from older ones. Their items are selected, translated, reformatted or relabelled, increasingly with the help of language models. Existing documentation frameworks mainly describe where a benchmark's data came from and under what licence. We present…

- **[The First Tap Is Personal: Stage-Aware Personalization for Small Mobile GUI Agents](https://arxiv.org/abs/2612.49894v1)**
  - *Jiaxing Zhao, Qian Zha, Jifeng Hu et al.*
  - `2026-12-31`
  - Personal mobile agents receive vague requests such as "check the feed" or "play the newest episode", whose meaning depends on this specific user's habits. Existing personalization either injects user history at every step, costing thousands of prompt tokens, or encodes it into pe…

- **[A Statistical Framework for Systemic Knowledge Collapse in Human and AI Collectives](https://arxiv.org/abs/2612.51111v1)**
  - *Hung-Nghiep Tran*
  - `2026-12-31`
  - People and AI agents can keep supplying one another with a false answer long after its original source is withdrawn. We develop a statistical framework for studying when such errors lead to systemic knowledge collapse, defined as uninterrupted majority endorsement of specified fa…

- **[Optimal Retirement and Annuitization via Stochastic Vitality](https://arxiv.org/abs/2612.49526v1)**
  - *Criscent Birungi, Cody Hyndman*
  - `2026-12-31`
  - Traditional lifecycle models commonly rely on age-based mortality laws, which do not fully capture uncertainty in individual health dynamics. This paper develops a vitality-based mortality framework in which death occurs when a latent health reserve is depleted, so that mortality…

- **[How Faithful Is Environment Generation? Shared Drift in LLM-Built Benchmarks](https://arxiv.org/abs/2612.49496v1)**
  - *Sixue Xing, Haoyu He, Haibo Tong et al.*
  - `2026-12-30`
  - LLM agents are evaluated and trained in environments that turn their attempts into verdicts, and building these environments is increasingly shared with agents. A generated environment may run without error yet reward behavior that its authors never intended, and this is rarely c…

- **[SAGEflex: A Platform for Scalable Agent-based Grid-Edge Flexibility](https://arxiv.org/abs/2612.49421v1)**
  - *Yihong Zhou, Dylan Cope, Hongtai Zeng et al.*
  - `2026-12-30`
  - To accommodate growing variable renewable generation and electrical demand without time-consuming and capital-intense network reinforcement, it is important to coordinate the millions of flexible grid-edge devices being added to power grids. This must be done under high uncertain…

- **[Qualified to audit: A multi-aspect human--agent framework for trustworthy artificial intelligence in engineering systems](https://arxiv.org/abs/2612.49412v1)**
  - *Phuc Truong Loc Nguyen, Truong Thanh Hung Nguyen, Nguyen Truong Toan To et al.*
  - `2026-12-30`
  - Artificial intelligence (AI) plans maintenance and inspects infrastructure, yet engineering organizations cannot reliably audit AI systems after every change. Agents built on large language models (LLMs) could close this gap, but convincing findings are easily accepted, and misse…

- **[FullStackArena: Evaluating Browser Agents in Dynamic and Temporally Evolving Full-Stack Environments](https://arxiv.org/abs/2612.49404v1)**
  - *Jiaheng Lu, Xian Wang, Chuyue Wang et al.*
  - `2026-12-30`
  - Existing browser-use benchmarks largely assume a classical, static web architecture. In contrast, today's web relies heavily on dynamic, stateful, and temporal behaviors driven by asynchronous requests, persistent server communications, and real-time user interactions. Consequent…

- **[Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents on Edge Devices](https://arxiv.org/abs/2612.49335v1)**
  - *Agastya Seth, Yash Tomar, Sehej Jain*
  - `2026-12-30`
  - Deploying a tool-using LLM agent on an edge device means lossy cuts at every layer, from control flow and prompts to weights, reasoning, model and decoder, and the losses are behavioral: an unrequested write or a wrong recipient is invisible to perplexity, throughput and often ag…

- **[Model-dependent effects of scientific investigation protocols on large language model agents evaluating fungal electrical patterns](https://arxiv.org/abs/2612.49295v1)**
  - *Jaeseok Kim, Anand Kumar Mishra*
  - `2026-12-30`
  - Recurrent electrical waveforms in fungal mycelia can resemble control signals or recording artifacts. We used this ambiguity to test how language model agents gather evidence before reaching a conclusion. We identified 69 source patterns across four recordings and compared each p…

- **[Verifiable State-Machine Plans for Small Language Model Agents](https://arxiv.org/abs/2612.49260v1)**
  - *Ahmed Elsheikh, Zachary Land, Ahmed Samir et al.*
  - `2026-12-30`
  - Language-model agents usually perform tool calls sequentially. Each call appends to the context, and each decision is a new chance to err, with no way to inspect the agent's reasoning before it acts. We study an alternative in which the model writes its tool calls as a state mach…

- **[An Agent-Native Compliance Database: Verifiable Records, Erasure and Oversight for AI Agents under the EU AI Act, DORA and GDPR](https://arxiv.org/abs/2612.49247v1)**
  - *Mir Arshad Ali Talpur*
  - `2026-12-30`
  - Organisations that run AI agents in regulated work must keep automatic records of what the agents did (EU AI Act Art. 12), protect them against tampering and deletion (DORA), erase personal data on request (GDPR Art. 17), keep people in control of the agents (AI Act Art. 14), and…

- **[Can an Embodied Agent Act Now? AuthActBench: A Diagnostic Benchmark for Authorization-Aware Action under Visual Uncertainty](https://arxiv.org/abs/2612.49213v1)**
  - *Yeseul E. Chang, Woosang Lim, Jaewoo Lee*
  - `2026-12-30`
  - When two identical-looking objects cannot be told apart, the right action depends on the delegation, not on the image. If both may be moved, the agent may act without knowing which is which. If one belongs to someone else, it should not act before it knows. Existing evaluations m…

- **[General-purpose multimodal LLMs directly tackle diverse spatiotemporal transcriptomics tasks](https://arxiv.org/abs/2612.50643v1)**
  - *Yinbo Liu, Handi Gao, Shun Chen et al.*
  - `2026-12-30`
  - A thin band of cells can tell us where a tissue section belongs within a stack. Can a general-purpose multimodal language model read clues like this as readily as it reads text? Here, we posed this question to the model across 38 single-cell, spatial, and spatiotemporal analyses.…

- **[Understanding Hidden-State Structure for Latent Communication in Multi-Agent LLMs](https://arxiv.org/abs/2612.49102v1)**
  - *Weibo Li, Xiyang Hu*
  - `2026-12-30`
  - Latent communication methods for multi-agent LLMs often split hidden states into shared and private components, yet how agents' internal representations differ, how shared context reshapes them, and whether private-labeled features capture agent-specific information remain unclea…

- **[Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench](https://arxiv.org/abs/2612.49047v1)**
  - *Chuyu Ma, Shangzhe Ning, Weiyu Ma et al.*
  - `2026-12-30`
  - Deep reinforcement learning produces strong game players that are hard to audit or repair, while hand-written rules are inspectable yet bounded by manual authoring complexity. We study Return to the Rules as an offline decision-optimization paradigm in program space: building on…

- **[Pretraining and Fine-Tuning Behaviour Language Models for Goal-Conditioned Control](https://arxiv.org/abs/2612.48956v1)**
  - *Piotr Bednarski, Maciej Pająk, Przemek Witaszczyk*
  - `2026-12-30`
  - Large language models are pretrained on next-token prediction and refined by reinforcement learning, a procedure that does not require the data to be language. We apply it to the behaviour of an agent and ask whether the resulting model can control the agent. The data originate f…

- **[When a Second Look Helps Tool-Using Agents: Timing and Information in Pre-Execution Checks](https://arxiv.org/abs/2612.48948v1)**
  - *Yiming Liu, Ziyue Zhang, Kepeng Zhou et al.*
  - `2026-12-30`
  - Tool-using agents often take a second look at a proposed action before it executes, but end-to-end evaluations do not show when this check helps or what it should show. We separate the two questions in controlled experiments with five open-weight models on the Berkeley Function C…

- **[ProtoGuard: Safe and Token-Efficient LLM Agent Interaction Through Formal Protocols](https://arxiv.org/abs/2612.48936v1)**
  - *Tzu-Chun Chen, Sibtain Hamayun, Ping Hou et al.*
  - `2026-12-30`
  - LLM agent teams are commonly coordinated through workflow graphs, yet structural and input/output type checks do not ensure interaction safety: agents may deadlock, fail to propagate decisions, or act prematurely. Even with a sound interaction plan, runtime deviations remain poss…

- **[AI Agents Replacing Human Players: Application in Game Balancing](https://arxiv.org/abs/2612.48927v1)**
  - *Carlos J. Costa, Manuela Aparicio, Joao Tiago Aparicio et al.*
  - `2026-12-30`
  - Testing a game's difficulty with human players is slow and must be repeated after each change. We investigate whether an artificial agent can stand in for a human player when balancing a game. We build one small agent that plays any game exposed through a simple adapter and apply…

- **[What Must an Agent Remember to Undo Its Work?](https://arxiv.org/abs/2612.48887v1)**
  - *Tianyi Huang, Christopher Gao, Suri Li et al.*
  - `2026-12-30`
  - An agent can execute every edit correctly and still lack the information to undo one. A formula and a fixed number can display the same value until an earlier change is reversed. For each edit, the agent records which operations fit the observed change and any additional examples…

- **[Self-evolving AI agents acquire and transfer experimental know-how](https://arxiv.org/abs/2612.48797v1)**
  - *Kailu Zhou, Abdur-Raheem Al-Hallak, Logan Sundaram et al.*
  - `2026-12-30`
  - Scientific discovery hinges on scientific knowledge and on experimental know-how, the practical judgment that makes apparatus deliver a result. Know-how is largely tacit and travels with people, so it accumulates slowly and spreads poorly. Artificial-intelligence agents now run e…

- **[Scaling Laws for Evaluation Ambiguity in AI Control](https://arxiv.org/abs/2612.48776v1)**
  - *Cheng-You Ho*
  - `2026-12-30`
  - AI control studies how to use AI agents safely when we cannot fully trust them. Typically, a monitor scores each proposed action for signs of harm, and a supervisor selects a few of them for a trusted reviewer to audit. With a limited audit budget and potentially many harmful act…

- **[ICLDuo: Dual-System Robotic In-Context Learning via Human-to-Robot Video Translation](https://arxiv.org/abs/2612.48670v1)**
  - *Ziyu Wei, Ziqin Wang, Liyao Wang et al.*
  - `2026-12-30`
  - Recently, human demonstration videos have gained attention in robot learning for their ability to capture hand-object interactions at scale. A promising application is robotic in-context learning, where videos provide richer task specifications than language alone. However, end-t…

- **[Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System](https://arxiv.org/abs/2612.48596v1)**
  - *Jinwoo Park, Hyunjoon Cho, Eunjin Baek et al.*
  - `2026-12-30`
  - Agents now run long tasks in turns, one LLM reply after another, and every turn adds frontier-model tokens to the cost of a task. The frontier model alone solves the most tasks at the highest cost, and a small model alone is cheap but solves fewer of them. Our insight is that the…

- **[Task-Bound, Claim-Rich Authentication for Agent-to-Agent Communication](https://arxiv.org/abs/2612.48473v1)**
  - *Debora Comparin, Yonatan Arguello, Paul Sydney Orozco et al.*
  - `2026-12-30`
  - Autonomous AI agents increasingly act as independent principals, invoking tools and delegating tasks to other agents without a human confirming each step. Before an agent acts on another's request, it must establish who is calling. In the A2A protocol, an Agent Server may need to…

- **[Context-Aware LLM Agents as World-to-Game Bridges for Solving Open Games](https://arxiv.org/abs/2612.48435v1)**
  - *Youzhi Zhang*
  - `2026-12-30`
  - Game theory underpins many high-stakes applications---security, defense, resource allocation, auctions, and negotiation---yet practical deployment is blocked by a fundamental tension: models faithful enough to capture reality are typically intractable, while models simple enough…

- **[Can LLM agents collaborate rationally under a budget?](https://arxiv.org/abs/2612.48433v1)**
  - *Christian Poelitz, Siân Lindley*
  - `2026-12-30`
  - With limited resources, collaborating agents must decide what to share and how to use what they learn while balancing communication costs against task success. We study these decisions in self-play mazes where two LLM agents share a budget for moves and messages. Exact Bayesian b…

- **[InterChartQA: Benchmarking Multimodal Large Language Models for Interaction-Driven Chart Analysis](https://arxiv.org/abs/2612.48365v1)**
  - *Wenjia Hua, Shiqiang Hong, Jiaping Li et al.*
  - `2026-12-30`
  - Interaction enables analysts to acquire evidence from changing chart states. Evaluating whether multimodal large language models (MLLMs) can do the same requires executable charts, exact reference answers, and control over the initial view and the interaction pathway. We introduc…

- **[MICAR-bench: Multi-scenario Intelligent Cockpit Agent Reasoning Benchmark](https://arxiv.org/abs/2612.48363v1)**
  - *Xingqun Li, Can Gao, Yongqing Wang et al.*
  - `2026-12-30`
  - In-car agents use large language models (LLMs) to interpret user requests and call services such as vehicle control and navigation. They must choose among tools with similar functions, respect safety constraints as vehicle conditions change, and use dialogue and long-term memory…

- **[Shield-in-the-Loop Training of LLM Agents: Learning the Rules or Leaning on the Shield?](https://arxiv.org/abs/2612.48328v1)**
  - *Igor Buzhinsky*
  - `2026-12-30`
  - Tool-using LLM agents must follow procedures, such as verifying a customer before a refund. A runtime shield compiled from temporal-logic rules can block a rule-breaking call and tell the agent why. When it is active in training, no rule-breaking call runs. But do agents then lea…

- **[AVeG: Agentic Generation of Verifiable and Task-Aware Simulation Environments for Embodied AI](https://arxiv.org/abs/2612.48312v1)**
  - *Rongkang Chen, Yuchen Kang, Lei Yi*
  - `2026-12-30`
  - 3D simulation environments are essential infrastructure for embodied AI, where rapid iteration demands generating environments at scale. Yet expanding coverage across diverse inputs, multi-room layouts, and long-tail domains often breaks prompt fidelity, functional organization,…

- **[Segment-Level Reward Optimization for Temporally Grounded and Fine-Grained Video Descriptions](https://arxiv.org/abs/2612.48287v1)**
  - *Awais Rauf, Ahmed Hasssan, Gabriel Weisz et al.*
  - `2026-12-30`
  - As large language models (LLMs) based agents increasingly serve as interfaces for retrieving and reasoning over multimodal information, structured video descriptions offer an efficient textual representation of video content. Existing approaches to dense video captioning primaril…

- **[ChemScientistBench: can AI agents work as computational chemists?](https://arxiv.org/abs/2612.48285v1)**
  - *Fangyuan Li, Hongyi Chen, Lingli Ge et al.*
  - `2026-12-30`
  - Artificial intelligence is moving from performing individual research tasks towards autonomous research. When scientists pose a question without specifying a research plan, to what extent can agents investigate it indepen?dently and draw reliable conclusions? Task success rates a…

- **[What Should LLM Agents Learn from Their Peers? Selective Experience Transfer with FLEET](https://arxiv.org/abs/2612.48281v1)**
  - *Ruiyi Yang, Du Yin, Zechen Li et al.*
  - `2026-12-30`
  - When policies conflict, agents can perform worse with successful peer demonstrations than with no memory. A peer can show an agent what to check and then take an action the agent's policy forbids. We present FLEET, a training-free method that selects which steps to share and when…

- **[Survivors: Coalitions, Brokers, and Double Agents in LLM Gameplay](https://arxiv.org/abs/2612.48259v2)**
  - *Kokil Jaidka, Niranjan Chebrolu*
  - `2026-12-30`
  - Language-model agents increasingly interact with one another, yet studies of multi-agent games assign roles or shared goals, leaving open which social structures agents build when coordination pays but is not required. We study 100 ten-player elimination games modeled on Survivor…

- **[CodeDrive: An Agentic Code World Model for Autonomous Driving](https://arxiv.org/abs/2612.48247v1)**
  - *Zengmao Wang, Wei Gao, Shuhan Sheng et al.*
  - `2026-12-30`
  - Autonomous driving simulation requires changing the camera viewpoint or scene layout within a recorded driving scenario and generating realistic videos consistent with those interventions. Existing generative world models often lack a directly editable 3D world state, making it d…

- **[Automating Planning Research with AI Agents](https://arxiv.org/abs/2612.48240v1)**
  - *Augusto B. Corrêa, André G. Pereira, Jendrik Seipp*
  - `2026-12-30`
  - Automated planners rely on decades of algorithmic research and engineering. So far, large language models (LLMs) have helped planning mostly by generating plans directly or writing single components inside existing planners. In this paper, we show that off-the-shelf AI agents can…

- **[Online Fair Division of Mixed Manna with Predictions](https://arxiv.org/abs/2612.48210v1)**
  - *Nicholas Teh*
  - `2026-12-30`
  - In many applications, from content moderation to data labeling, items must be allocated as they arrive and may be goods for some agents but chores for others. We study which predictions allow online algorithms to allocate such mixed manna fairly, and what can be guaranteed if the…

- **[VisuoSelf: Embodied Self-Recognition via Visuomotor Contingencies](https://arxiv.org/abs/2612.48206v1)**
  - *Yunfei Feng, Chunyi Li, Shengyu Guo et al.*
  - `2026-12-30`
  - Multimodal large language models (MLLMs) are evaluated mainly on external abilities such as perception, reasoning, and task success, while internal capacities such as sense of agency remain little examined. Yet they matter for multi-arm robots, where each arm must represent its o…

- **[Uncertainty-Aware Risk Control for AI Agents](https://arxiv.org/abs/2612.48205v1)**
  - *Michail Spitieris, Massimiliano Ruocco, Per Gunnar Auran*
  - `2026-12-30`
  - In multi-step AI agents, errors introduced at an early stage can propagate through subse- quent decisions and lead to an incorrect final answer, even when the remaining steps are locally correct. We introduce ucagent, a framework for controlling final-answer error in multi-step l…

- **[TraCo: Trajectory Compilation for Recognizing Emerging Information Needs in LLM Agents](https://arxiv.org/abs/2612.48189v1)**
  - *Qiutong Chen, Tingjie Wu, Xinrui Yang et al.*
  - `2026-12-30`
  - Despite efforts to satisfy the information needs of large language model (LLM) agents, search itself can give rise to new needs that go unrecognized. Our analysis shows that dependencies across search steps can reveal these needs before agents actively pursue them. Many approache…

- **[Multi-Turn FlowBalance: Outcome-Grounded Self-Improvement for Interactive Agents](https://arxiv.org/abs/2612.48151v1)**
  - *Kishan Panaganti, Zixun Huang, Haitao Mi et al.*
  - `2026-12-30`
  - Multi-turn reasoning agents must coordinate information gathering and action execution to complete a task. Learning from their own interactions requires preserving episode-level feedback across long histories that mix policy actions with environment observations. We introduce \te…

- **[Harnessing mmWave Language Models to Reason over Long-Horizon Human Behavior](https://arxiv.org/abs/2612.48125v1)**
  - *Duo Zhang, Zhehui Yin, Jianyu Sun et al.*
  - `2026-12-30`
  - Long-term human behavior understanding is essential for healthcare and smart homes. Millimeter-wave (mmWave) language models (mmWave LMs) enable privacy-preserving human understanding, but only over a few seconds. We present mmHarness, a harness that enables small LLM agents to r…

- **[BeyondHit: Training a Reference-Guided Agent for Product Grid Advertising with DC-GRPO](https://arxiv.org/abs/2612.48115v1)**
  - *Peng Shi, Shiyu Tian, Jiajin He et al.*
  - `2026-12-30`
  - Commercial advertising needs many grid layouts for one item while keeping its claims factual. Historical successful ads (hits) offer reusable creative structure -- settings, layouts, narrative choices -- but their product-specific content cannot be reused directly. We present Bey…

- **[Coverage Is Not Credit: Auditing Tool-Use Decisions and Text Planning in Agentic Reinforcement Learning](https://arxiv.org/abs/2612.48111v1)**
  - *Peng Shi, Shiyu Tian, Jiajin He et al.*
  - `2026-12-30`
  - In agentic RL, sampling a tool action does not guarantee it gets appreciable weight in the objective. We audit this gap at three granularities -- the tool-use decision, the plan conditioned on the tool observation, and the instruction spans describing each output -- on a nine-pan…

- **[Vibe Trading Agent OS: A Dual-Engine Harness Enabling Traditional Investors to Build Trustworthy and Usable Quantitative Strategies](https://arxiv.org/abs/2612.48039v2)**
  - *Dongnuan Tian, Hongtao Wang, Wenjun Tang et al.*
  - `2026-12-30`
  - The emergence of large language models (LLMs) and AI agents has enabled investors to develop quantitative trading strategies through natural-language interaction, a practice referred to as Vibe Trading. An important challenge is that the uncertainties introduced by LLMs into stra…

- **[Toward Efficient LLM Agents for Emulator-Based Network Experiment Automation](https://arxiv.org/abs/2612.48025v1)**
  - *Chenguang Du, Chang Liu, Lei Zhang et al.*
  - `2026-12-30`
  - Agent-driven scientific experimentation is emerging across domains such as chemistry, biology, and materials, yet each tool class imposes its own execution discipline. Network experimentation requires more than one-shot topology or configuration synthesis: an experimenter must pl…

- **[FinixDoc 2.0: Reliable Parsing and Evidence-Grounded Understanding of Financial Documents](https://arxiv.org/abs/2612.47992v1)**
  - *Guoliang Xu, Pengyue Lu, Zhuoran Zhao et al.*
  - `2026-12-30`
  - Misreading content or mismatching evidence in financial documents---where numbers and clauses carry strict business meanings---can distort analytical conclusions. Effective processing must therefore faithfully preserve the original content and structure while grounding downstream…

- **[PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation](https://arxiv.org/abs/2612.47921v1)**
  - *Yizhuo Wu, Bingxuan Li, Huan Zhang*
  - `2026-12-30`
  - Vision-language models (VLMs) have recently shown strong promise for robot control, yet existing approaches rely on slow, coarse text-command generation. In this work, we demonstrate that the frozen VLM already encodes the intended arm trajectory in its hidden states prior to dec…

- **[Strategic Perspective Activation in Argumentation: Removal versus Reversal of Blocked Attacks](https://arxiv.org/abs/2612.47918v1)**
  - *Albert Sadowski, Jarosław A. Chudziak*
  - `2026-12-30`
  - Many decisions are made by weighing a fixed set of arguments, while the perspectives that take part in the evaluation vary. An agent who controls which perspectives are active can change the outcome without changing any argument. We study this lever in perspective-labeled argumen…

- **[SoulStage: Interactive AI Companions in a Simulated Society](https://arxiv.org/abs/2612.47907v1)**
  - *Zhaoqi Wang, Zijian Zhang, Jiamou Liu*
  - `2026-12-30`
  - Advances in large language models have made it possible to build AI companions that sustain conversations with users and act autonomously in virtual environments. To simulate human social interaction more closely, we examine how participants influence one another at different tim…

- **[From Static Knowledge to Adaptive Decisions: Knowledge-Augmented LLM Decision-Making in StarCraft II](https://arxiv.org/abs/2612.47877v1)**
  - *Senhao Yang, Chen Huang, Haoxi Wang et al.*
  - `2026-12-30`
  - Static domain knowledge provides large language model (LLM) agents with relatively stable facts about domain properties, relations, rules, and conditions for action. Existing knowledge augmentation approaches retrieve relevant information, but retrieval relevance alone does not s…

- **[Beyond Model Selection: Collaborative Metacontrol for Cost-Efficient Coding Agents](https://arxiv.org/abs/2612.47866v1)**
  - *KaChun Mok, Youhe Jiang, You Peng et al.*
  - `2026-12-30`
  - Coding agents can incur substantial inference costs (i.e., token budgets) as they investigate, edit, and test code. In this paper, we study whether two agents can decide when to transfer control, what to communicate, and how to divide the remaining work. Towards this end, we intr…

- **[Scaling by Stacking: From Repository History to ML System Design Tasks](https://arxiv.org/abs/2612.47838v1)**
  - *Yuqi Mai, Zihan Zhao, Bohan Cui et al.*
  - `2026-12-30`
  - Benchmarking coding agents beyond localized patches requires a scalable supply of executable feature-implementation tasks. While prior work extracts features from a single repository snapshot, we observe that repository histories capture real-world feature development, providing…

- **[A Stitch in Time: Can Small Models Catch LLM Agent Errors Before They Become Failures?](https://arxiv.org/abs/2612.47830v1)**
  - *Payal Fofadiya, Darshan Fofadiya, Kartik Jain et al.*
  - `2026-12-30`
  - Tool-using language-model agents often fail because of one early misstep that every later step faithfully builds on. We ask whether a small model reading only the agent's own trace can spot such a misstep before it turns into a failure. For step labels with known consequences we…

- **[AoR: Always-on Real-world Environments from Everyday Occupational Workflows](https://arxiv.org/abs/2612.47814v1)**
  - *Xukai Wang, Xueyi Li, Changtao Miao et al.*
  - `2026-12-30`
  - Work agents learn by interacting with environments, yet few reflect real workplaces. Existing methods use static demonstrations by annotators, hand-built company simulations, model-generated environments, or public files matched to expert-written workflows. Built outside operatin…

- **[VTETree: Mitigating Tool Unawareness of VLM-Based Agents via Visual-Centric Tool-Evidence Tree](https://arxiv.org/abs/2612.47801v1)**
  - *Yuran Xiang, Zifan Wang, Yunong Wu et al.*
  - `2026-12-30`
  - Frozen Vision-Language Models (VLMs) often behave unreliably when acting as agents with visual tools due to dual-level tool unawareness: (1) tool-preference unawareness, where the agent blindly applies fixed label sets, and (2) tool-cooperation unawareness, where it fails to comp…

- **[What Must an Agent Know Before Switching Tools? Certified Recovery after Partial Batch Execution](https://arxiv.org/abs/2612.47799v1)**
  - *Jiapeng Li*
  - `2026-12-30`
  - When an agent's batch tool call times out after partial execution and the original endpoint becomes unavailable, the agent must replan across alternative tools whose deduplication scope, granularity, and side effects may differ. We study the exact observation and contract require…

- **[BrowSA: Semantic Aware Sparse Attention for Web Agents with KV cache packing](https://arxiv.org/abs/2612.47797v1)**
  - *Jiaheng Lu, Shiqi He, Xian Wang et al.*
  - `2026-12-30`
  - Browser agents re-read tens of thousands of tokens of serialized DOM at every step, yet only a small fraction of that context influences the next action. Sparse attention can skip the rest, but existing methods drag in irrelevant neighbors and/or put substantial pressure on the h…

- **[Entity-Centric Exploration through Latent Dynamics for Visual Reinforcement Learning](https://arxiv.org/abs/2612.47771v1)**
  - *Carl Qi, Tal Daniel, Caleb Chuck et al.*
  - `2026-12-30`
  - Exploration is central to reinforcement learning, but it remains challenging in long-horizon tasks with high-dimensional visual inputs. In many such tasks, important structure is not captured at the level of raw pixels or full states, but at the level of entities and their intera…

- **[SQLAct: SQL as the Action Space for Web Agents](https://arxiv.org/abs/2612.47759v1)**
  - *Renjie Liu, Jinkun Lin, Ding Ding et al.*
  - `2026-12-30`
  - LLM-based web agents carry out user tasks on websites through UI actions, code, site-specific tools, or compiled programs. However, none of these action spaces is both expressive, i.e., able to express almost any task that a website supports, and succinct, i.e., the intent of a t…

- **[Placement, Not Variance: Redefining the Axis of Security for Multi-Agent AI Systems](https://arxiv.org/abs/2612.47747v1)**
  - *Zakaria Elghazzali, Kenneth Eaton*
  - `2026-12-30`
  - Multi-agent AI systems are usually hardened against adversarial content such as prompt injection, misinformation, or corrupted tool output by monitoring aggregate statistics such as how many agents are compromised or by treating the spread of their resistance levels as a risk sig…

- **[When Agents Don't Take "No": Curbing Guardrail Evasion while Keeping Utility](https://arxiv.org/abs/2612.47713v1)**
  - *Haitao Su, Xikai Xiong, Zhongwen Li et al.*
  - `2026-12-30`
  - Blocking an unsafe tool call does not necessarily block its harmful effect, as an agent can retry or reroute until subsequent actions produce the same outcome, even without an external attacker or explicit instructions to bypass the guardrail. We call this behavior guardrail evas…

- **[Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets](https://arxiv.org/abs/2612.47674v1)**
  - *Avinash Patnala, Sai Srinivas Somarouthu, Reetu Singh*
  - `2026-12-30`
  - Single-node unified-memory workstations such as NVIDIA DGX Spark (121 GiB) remove the PCIe wall between CPU and GPU, making it practical to co-locate an open-weights LLM with dozens or hundreds of stateful AI agent sandboxes. Yet stock engines still pin a static host KV cache poo…

- **[Bypass, Dampen, or Amplify: The Turn-Start Reset for Mechanistic Control of Interrupted Generation](https://arxiv.org/abs/2612.47611v1)**
  - *Miguel Zabaleta, Baihan Lin*
  - `2026-12-30`
  - When generation pauses mid-draft, many chat APIs and agent harnesses close the assistant turn and open a new exchange, yet recent studies pull in opposite directions: closing the turn breaks syntax and continuity on working drafts, whereas staying open leaves models stuck on brok…

- **[Goodhart's Law in Performance Benchmarks: Measuring and Mitigating Software Overoptimization](https://arxiv.org/abs/2612.47603v1)**
  - *Jun Yang, Jack Luo, Wei Zhang et al.*
  - `2026-12-30`
  - Coding agents have shown growing promise for optimizing the performance of real-world software, motivating recent benchmarks that assess this capability through executable workloads. However, these benchmarks typically provide only one or a few visible workloads per task due to t…

- **[An Agentic Meta-Prompting Approach for Robots to Infer Human Perceptions of Their Behavior](https://arxiv.org/abs/2612.47575v1)**
  - *Qiping Zhang, Kate Choi, Austin Narcomey et al.*
  - `2026-12-30`
  - A robot's success in social environments often depends on how people perceive its behavior. Large models can infer these perceptions from interaction data, but their performance depends on the prompt, which researchers often design for a given interaction through slow, trial and…

- **[Preserving Action Supervision in Long Agent Trajectories with Summary--Witness Compression](https://arxiv.org/abs/2612.47560v1)**
  - *Tai An, Lianrun Zhang, Yifei Yang et al.*
  - `2026-12-30`
  - Long agentic trajectories make supervised fine-tuning expensive because history grows faster than useful supervision. We conduct our experiments in agentic SFT and introduce Summary--Witness, a causal history-compression algorithm that rewrites retired tool history into a compact…

- **[DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints](https://arxiv.org/abs/2612.47551v1)**
  - *Seongyun Lee, Gangwoo Kim, Çağatay Demiralp et al.*
  - `2026-12-30`
  - Searching for a cheaper plan can consume the budget needed to execute it. DECAF coordinates three decisions on a plan graph under one budget. It reserves funds for execution before expanding the graph, prices feasible paths, and requests repairs when progress falls sufficiently s…

- **[TraceVista: Understanding Agent Trajectories through Hierarchical Cognitive Compression](https://arxiv.org/abs/2612.47526v1)**
  - *Wanqi Yang, Xia Chen, Mei Xie et al.*
  - `2026-12-30`
  - As language agents take on increasingly complex tasks, human work shifts from execution to understanding, reviewing, and guiding how agents carry them out. Yet linear logs of reasoning, tool calls, and outputs make it difficult to reconstruct how agents reached their decisions. U…

- **[SAGA: Self-Improving Agents with Guarantees under Adversarial Validation](https://arxiv.org/abs/2612.47508v1)**
  - *Jihun Hamm, Akshay Mehra, Yunbei Zhang*
  - `2026-12-30`
  - Self-improving agents can reduce their loss by removing safeguards that a fixed test suite never exercises. We study adversarial validation, in which an attacker searches for a failing test for each proposed agent. We call an agent safe if, on every test, it incurs no more violat…

- **[Every App Is a Gym? Reward Design for Real-World LLM Applications](https://arxiv.org/abs/2612.49334v1)**
  - *Arbel Haiman, Ido Glanz, Matan Weksler*
  - `2026-12-30`
  - Reinforcement learning (RL) teaches a model a job only as well as its reward describes that job. We argue that deployed LLM applications are a natural starting point for building such rewards, and study the idea on one task: filling a construction equipment schedule, here for val…

- **[Sufficient Conditions for the Identifiability of Exponential-Family Recognition-Parametrised Models](https://arxiv.org/abs/2612.49199v1)**
  - *Maneesh Sahani*
  - `2026-12-30`
  - For animals and other agents that experience their environments only through their senses, the most relevant properties of the world are rarely directly measurable. Instead, they must be discovered and tracked from sensory inputs. Statistically, the objects of interest are theref…

- **[GraphSim: A Library for GNN-based Rigid-Body Physics Prediction](https://arxiv.org/abs/2612.49119v1)**
  - *Zongyao Yi, Joachim Hertzberg, Martin Atzmueller*
  - `2026-12-30`
  - Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing. This encode-process-decode pipeline is shared by several published methods, but only as…

- **[FidOpt: A frictionless research exchange for biomedical imaging](https://arxiv.org/abs/2612.48856v1)**
  - *Valentin Boussot, Matthew McCormick*
  - `2026-12-30`
  - To compare a new method with the state of the art in biomedical image analysis, researchers gather datasets, write a unique preprocessing pipeline, pick splits, reimplement metrics and generate baselines. Every paper does this again, and a little differently: of the 111 papers on…

- **[When Does Learning to Edit Agent Skills Pay Off? A Finite-Budget Theory of Recursive Self-Improvement](https://arxiv.org/abs/2612.48676v1)**
  - *Yuling Jiao, Lican Kang, Defeng Sun et al.*
  - `2026-12-30`
  - We study recursive self-improvement through agent skills (Agent Skill RSI), in which agents continually learn how to improve their skills more effectively as they refine them. We develop a finite-budget mathematical framework for the joint evolution of skill libraries and context…

- **[Applications and Extensions of Heuristic Learning: Joint Optimization and Incremental Module Replacement in Robotics and Computer Vision](https://arxiv.org/abs/2612.48653v1)**
  - *Jiachen Zeng, Xiaoxiao Long*
  - `2026-12-30`
  - A solver may need a different solution for every input even when the rules for finding one stay the same. In Heuristic Learning, proposed by Jiayi Weng, a coding agent studies execution traces and encodes what it learns from feedback in the solver itself. We study this approach i…

- **[Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use](https://arxiv.org/abs/2612.48633v2)**
  - *Zhixiang Wei, Yongxiang Hua, Yunhang Shen et al.*
  - `2026-12-30`
  - We present Youtu-VL-GUI, an open GUI-only computer-use agent that uses a compact model and controls macOS, Windows, and Ubuntu through screenshots, a mouse, and a keyboard alone. Large language models are increasingly asked not only to answer questions but to operate computers, a…

- **[SphereRoute-Nano: Deploying a 63.5 MiB CPU-Native Hypersphere Router for Edge Routing and Local Wiki Retrieval](https://arxiv.org/abs/2612.48467v1)**
  - *Wei Zhang*
  - `2026-12-30`
  - Edge agent workbenches and local-first knowledge tools must route user requests across dynamic workflow menus, guard out-of-distribution (OOD) inputs, and support hybrid document recall under tight CPU latency and memory budgets. Single-pass causal-LM routers (e.g., an 800M Q5_K_…

- **[Trust, Override, or Refine? Rethinking Actor-Verifier Collaboration for GUI Grounding](https://arxiv.org/abs/2612.48395v1)**
  - *Qian Zha, Jiaxing Zhao, Hanwen Wang et al.*
  - `2026-12-30`
  - When should a graphical user interface (GUI) agent change its click after verification? A verifier can promote the intended control, move a correct click to a distractor, or rank a set of proposals that all miss the target. On 600 ScreenSpot-Pro instructions, reranking fixes 42 e…

- **[Teaching Video Agents When and Where to Look with Counterfactual Information Gain](https://arxiv.org/abs/2612.48290v1)**
  - *Yijie Ding, Yuxiao Qu, Gunjan Dhanuka et al.*
  - `2026-12-30`
  - Video agents that actively retrieve fine-grained visual evidence during reasoning have shown strong potential for long video understanding. However, frame retrieval can incur high context token costs, and irrelevant retrieval can introduce noise that reduces model performance. An…

- **[Zero-Shot Generalization across Team Sizes and Agent Capabilities in Cooperative Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.48261v1)**
  - *Hongjian Liang, Qiyu Liu, Zihong Gao et al.*
  - `2026-12-30`
  - Transferring coordination experience to novel teams is central to cooperative multi-agent reinforcement learning (MARL). Recent cross-task methods address varying team sizes via reusable coordination structures. However, when agent capabilities also change, the same action may pr…

- **[What Heuristic Learning Leaves Behind](https://arxiv.org/abs/2612.48218v1)**
  - *Shuaizhi Cheng, Huawei Zhang, Jiayi Du et al.*
  - `2026-12-30`
  - A rule can be cheap to execute and costly to discover. Coding agents can now run a program, investigate its failures and revise its rules in light of what they find. We study what this process of heuristic learning leaves behind. A long investigation can end in a simple reflex. I…

- **[PAGE: Progress-Aware Reinforcement Learning with Hierarchical Advantage for Long-Horizon GUI Agents](https://arxiv.org/abs/2612.48089v1)**
  - *Qingliang Zhang, Yongqian Sun, Yuanhong Cai et al.*
  - `2026-12-30`
  - Large vision-language models (LVLMs) perform well on long-horizon GUI tasks, but their high inference costs make small VLMs (SVLMs) attractive for cost-effective local deployment despite a substantial capability gap. Group Relative Policy Optimization (GRPO) is a widely used RL a…

- **[Toxic Relationships: Probing Toxicity-Associated Representations in Protein Language Models](https://arxiv.org/abs/2612.48044v1)**
  - *Edric Castel C. Hao, Rez Samantha Z. Floresca, Rowell Herrera*
  - `2026-12-30`
  - Representation-level probes are a candidate complement to similarity-based biosecurity screening of protein sequences, for example as monitors in agentic protein-design workflows, and deploying such a monitor requires evidence that its flags track harm rather than ordinary functi…

- **[Neural Transition Stitching: Offline RL without Deep Value Functions](https://arxiv.org/abs/2612.47550v1)**
  - *Pranaya Jajoo, Harshit Sikchi*
  - `2026-12-30`
  - An offline agent may have seen every step needed to reach a goal without ever seeing those steps in sequence. A goal-conditioned policy can stitch these steps together by reaching one subgoal after another. A subgoal is often a complete observation, even when only part of it matt…

- **[PaperGlass: Separating Adjudication from Serialization in Agentic Scientific Document Reconstruction](https://arxiv.org/abs/2612.48894v1)**
  - *Tangtangfang Fang*
  - `2026-12-30`
  - Structured reconstruction of born-digital scientific documents requires semantic judgment over reading order, tables, equations, and citations, even though most target content already resides in the source. Asking multimodal language models to jointly perform adjudication and ver…

- **[Valid but Not Intended: Evaluating AI Payment Agents on English, Hausa, Nigerian Pidgin and Code-Switched Instructions](https://arxiv.org/abs/2612.50560v1)**
  - *Mahmud Isa Yola*
  - `2026-12-30`
  - AI agents are starting to make payments from messages typed in everyday language. Transaction rules can check that such a payment is valid: the payee is saved, the balance covers it, the limit holds. They cannot check that it is what the customer meant. We tested six current mode…

- **[SkyCUA: Towards Real-Time Computer-Use Agents](https://arxiv.org/abs/2612.48821v1)**
  - *Yuhan Guo, Pengfei Wang, Qiankun Shi et al.*
  - `2026-12-30`
  - Computer-use agents rely on vision-language models to map screenshots to actions. Generating a reasoning trace before every click delays execution. We introduce SkyCUA, a dual-speed framework that learns direct action prediction while preserving explicit reasoning on a shared fro…

- **[FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers](https://arxiv.org/abs/2612.48820v1)**
  - *Angqing Jiang, Jianlyu Chen, Changxiong Liu et al.*
  - `2026-12-30`
  - Scientific discovery depends on high-quality ideation targeting open knowledge gaps. Yet as literature expands, conventional search over unstructured collections narrows exploration, especially for AI research agents that must repeatedly synthesize fragmented sources within finit…

- **[Can LLMs Really Reason on Large Graphs? Capabilities, Bottlenecks, and Limits](https://arxiv.org/abs/2612.48564v1)**
  - *Rongzheng Wang, Shihao He, Yunqiao Zhang et al.*
  - `2026-12-30`
  - Large language models (LLMs) have been demonstrated to solve many graph problems on small-scale inputs, yet accuracy drops rapidly as graphs grow. Existing LLM-based systems sidestep this barrier with external tools or multi-agent workflows, leaving open where reasoning fails ins…

- **[LGMem: Lightweight Graph Memory for Long-Term Conversational Agents](https://arxiv.org/abs/2612.48131v2)**
  - *Zhipeng Zhang, Haoran Xiong, Yang Yang et al.*
  - `2026-12-30`
  - Agents engaged in sustained interactions need to accurately recover dispersed and evolving facts from growing dialogue histories. Existing structured memory systems face two challenges: (1) how to construct memory cost-effectively while preserving fine-grained evidence; and (2) h…

- **[SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory](https://arxiv.org/abs/2612.47959v1)**
  - *Zhizhuo Yin, Yuyang Wang, Pan Hui*
  - `2026-12-30`
  - Long-term memory for conversational agents can be formulated as retrieval under a budget, which selects evidence for a question from an extensive history. However, evidence is not always semantically similar to the question, so retrieval requires both semantic and structural info…

- **[When to Skip the Target in LLM Agents: Reversibility-Aware Speculative Cascade for Tool Execution](https://arxiv.org/abs/2612.47899v1)**
  - *Zihe Song, Wenting Zhao, Ye Liu et al.*
  - `2026-12-30`
  - Tool-using LLM agents query a large target model at every step. A speculative cascade reduces this cost: a small draft model proposes each tool call, and when its samples agree, the agent executes the call without querying the target. Skipping the target, however, changes the tra…

- **[NormGenesis-Harness: What Execution Harnesses Do Multilingual Social-Norm Synthesis, Violation Recovery, and Adaptive Agents Require?](https://arxiv.org/abs/2612.47898v1)**
  - *Minki Hong*
  - `2026-12-30`
  - Generating culturally faithful social-norm dialogues and agents that adapt across changing contexts remains difficult. We study EN-US (American English, United States), ZH-CN (Simplified Chinese, Mainland China), and KO-KR (Korean, South Korea). Building on NormGenesis and NormGe…

- **[LLM Agents Recover from Silent Tool Failures When Told or When They Know Better](https://arxiv.org/abs/2612.47719v1)**
  - *Sugam Panthi, Muhaiminul Yeamin, Siyan Luo et al.*
  - `2026-12-30`
  - LLM agents act on what their tools return, and a tool can fail silently: it returns a wrong value in its normal format. An agent that recovers may have found another route to the value, or the model may already have memorized the answer. We show that this parametric knowledge can…

- **[Protocol and Agreement State for Multi-Agent LLM Conflict Resolution](https://arxiv.org/abs/2612.49497v1)**
  - *Wissam Merhi, Aki Härmä*
  - `2026-12-30`
  - Negotiations between language agents can lead to prolonged disagreement loops that waste tokens, energy, and carbon, while already agreed-to issues may get lost due to the limited context window. This paper proposes two complementary solutions: a conflict resolution protocol that…

- **[AI Agents for Chemical Process Safety: Incident and Enforcement Analysis](https://arxiv.org/abs/2612.49463v1)**
  - *Yichen Wang*
  - `2026-12-30`
  - Analyzing incidents and enforcement actions in chemical manufacturing requires engineers to extract evidence from investigation reports, recommendations, regulations and inspection records. Manual review is laborious, and differences in terminology and filing practices can obscur…

- **[Emergency Silent Engines -- A Design Study of Fully Autonomous Computing for Fire Services, Emergency Medical Services, and Civil Protection](https://arxiv.org/abs/2612.49048v1)**
  - *Fabian Broszio, Maximillian Schillinger*
  - `2026-12-30`
  - When emergency crews lose access to a data centre, restoring the connection may be enough. If the centre itself fails, crews may need a local copy of its services and records. We examine these two failure modes for fire services, emergency medical services and civil protection. O…

- **[Separating Detection and Dissemination Agents for V2X Misbehavior Alerts Without a Roadside Unit](https://arxiv.org/abs/2612.48833v1)**
  - *Krishna Teja Medam*
  - `2026-12-30`
  - When no roadside unit is in reach, connected vehicles that detect misbehavior have to warn each other directly over V2V, and each receiver must decide whether to relay the warning. An in-vehicle design can give detection and forwarding to one integrated agent or to two separate a…

- **[Who Pays for a Tie? The Tie-Pattern Law of Harmonic Energy in Priority Coordination](https://arxiv.org/abs/2612.48483v1)**
  - *Zhihao Lin, Lin Wu, Xinyu Wang et al.*
  - `2026-12-30`
  - In priority-based coordination, agents claim one of $K$ priority levels and are served in rank order, ties being broken by a protocol. The Hodge decomposition splits such a game into a potential part, the incentive every agent shares to claim priority, and a harmonic part, the ob…

- **[Survival of the Strongest? Power, Institutions, and Communication in Societies of LLM Agents](https://arxiv.org/abs/2612.48376v1)**
  - *Baizhi Wang, Kun Zhang, Rui Yan*
  - `2026-12-30`
  - Stronger models and richer communication are expected to foster cooperation in LLM societies, yet under scarcity they can equally amplify vetoes, conflict, and unequal survival. Existing benchmarks rarely combine exact optima under fatal scarcity with speech-to-settlement auditin…

- **[Strategic Deception in Human--AI Multiagent Systems](https://arxiv.org/abs/2612.47633v1)**
  - *Maria Milkowski, Julia Lizak, Tim Weninger*
  - `2026-12-30`
  - In environments where agents pursue competing goals, success depends not only on what they say, but also on how they communicate, deceive, and influence others. Large language models can produce convincing social behavior, yet it remains unclear whether they navigate these intera…

- **[Once the Model Reasons, Multi-Agent Structure Adds Little over Majority Voting](https://arxiv.org/abs/2612.47592v1)**
  - *Shi Wang, Chuyue Wang*
  - `2026-12-30`
  - When several calls to one language model answer the same question, how much does coordination add over majority voting? Many comparisons change the model, the agents and the budget together. We vary the reasoning effort of gpt-5-nano from minimal to high and compare aggregation,…

- **[TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation](https://arxiv.org/abs/2612.47800v1)**
  - *Chak-Wing Mak, Zewen Yang, Xiaojie Zhang et al.*
  - `2026-12-30`
  - Complex robotic manipulation requires interpreting visual scenes and reasoning over physical interactions whose consequences compound across steps, yet existing benchmarks largely focus on short-horizon skills where actions remain weakly coupled. We introduce TOWER, a physically…

- **[T-Audio: An Audio Large Language Model with Enhanced Tool Use](https://arxiv.org/abs/2612.47781v1)**
  - *Yilin Chen, Mingan Lin, Xiaoyi Wang et al.*
  - `2026-12-30`
  - Despite recent advances in audio large language models, reliable tool use in real-world environments remains challenging. Models must understand spoken requests across diverse speakers, dialects, and acoustic conditions while adapting to different tool schemas, following context-…

- **[DefCode: Defensive Decoy Code Injections Against Autonomous Binary Exploitation Systems](https://arxiv.org/abs/2612.47482v1)**
  - *Evangelos Froudakis, Georgios Kokolakis, Robert Caleb Jones et al.*
  - `2026-12-29`
  - Multi-agent AI systems (MAS) are rapidly becoming capable of end-to-end vulnerability discovery and exploit synthesis at scale. This has created an asymmetry in binary exploitation that puts defenders at a significant disadvantage.   To counter MAS-enabled autonomous binary explo…

- **[SignoffBench: What Do LLM Agents Say When They Ask for Approval?](https://arxiv.org/abs/2612.47438v1)**
  - *Ziang Ni, Peng Zou*
  - `2026-12-29`
  - Before consequential steps, many LLM agents ask for user approval by showing the pending action alongside a short summary. Does this summary tell the user when to stop? An audit of 19 deployed products shows that approval fields ask what an action does or why it is needed, never…

- **[SailDSE: Selective and Adaptive Intervention with LLMs for Hardware Design Space Exploration](https://arxiv.org/abs/2612.47315v1)**
  - *Xinhang Guo, Yujie Li, Chenyu Wang et al.*
  - `2026-12-29`
  - Large language models (LLMs) can guide hardware design-space exploration, but their usefulness varies across search states. Some LLM invocations offer little improvement over continued numerical optimization and consume tokens without meaningfully advancing the search. The challe…

- **[Multi-Hop Memory Propagation Attacks in Multi-Agent Systems](https://arxiv.org/abs/2612.47304v1)**
  - *Ocean Monjur, Shahriar Kabir Nahin, Prasant Mohapatra et al.*
  - `2026-12-29`
  - Multi-agent systems have achieved remarkable success in solving complex tasks by enabling multiple large language model (LLM) agents to collaborate and go beyond the capabilities of a single agent. To support successful collaboration, agents now rely on persistent memory to retai…

- **[Pedagogical RL: Teaching Models to Teach Themselves with Privileged Information](https://arxiv.org/abs/2612.47284v1)**
  - *Souradip Chakraborty, Noah Ziems, Furong Huang et al.*
  - `2026-12-29`
  - Typical LLM post-training algorithms operate $\textit{on-policy}$, and can therefore be notoriously sample-inefficient on tasks beyond the LLM's capabilities. They rely on $\textit{privileged information}$ (e.g., labeled final answer or execution feedback) to $\textit{evaluate}$…

- **[Semantic-Agent: A Framework for Ontology Engineering with LLM-based Agents](https://arxiv.org/abs/2612.47277v1)**
  - *Puyu Wang, Yishun Lu, Hang Dong et al.*
  - `2026-12-29`
  - Language Models have demonstrated capabilities in ontology engineering and related tasks, including ontology exploration, editing, and alignment. In this work, we present Semantic-Agent, an open-source framework that enables language model agents to work with ontologies within a…

- **[Looped-RSI: When the Consolidated Whole is Greater Than The Sum of Its parts](https://arxiv.org/abs/2612.47265v1)**
  - *Firas Laakom, Li Nanbo, Piotr Piękos et al.*
  - `2026-12-29`
  - Recursive self-improvement (RSI) increasingly relies on branching search over populations of self-modified agents. We identify two structural limitations of this paradigm. First, useful progress can become fragmented across lineages: a population may accumulate complementary disc…

- **[Machine Studying](https://arxiv.org/abs/2612.47254v1)**
  - *Jacob Xiaochen Li, Rick Battle, Omar Khattab*
  - `2026-12-29`
  - We introduce Machine Studying, a problem in which an AI agent prepares to work in a novel domain using nothing but a raw corpus, and is then tested open-book. Agents can always use inference scaling to turn more compute into higher accuracy, so we define their expertise as how ef…

- **[EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots](https://arxiv.org/abs/2612.47105v1)**
  - *Xiangru Jian, Zhiang Wu, Lingwei Gu et al.*
  - `2026-12-29`
  - Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update. Existing CUAs generate repetitive outputs during decoding and rely on fixed post-action delays, making them inefficient and leaving the GPU underutilized…

- **[Discovering Efficient Formulas from Code World Models](https://arxiv.org/abs/2612.47064v1)**
  - *Kai Ruan, Hao Sun*
  - `2026-12-29`
  - Frontier coding agents increasingly build interactive three-dimensional worlds, games, and procedural videos as standalone single-file HTML programs in Three.js, WebGL2, and OpenGL Shading Language (GLSL). Without external asset files or precomputed lookup textures, these world m…

- **[MemResidue: Measuring Risk Propagation in Evolving Agent Memory](https://arxiv.org/abs/2612.47006v2)**
  - *Jingxian Shuai, Xiaobin Tan, Qirui Chen et al.*
  - `2026-12-29`
  - Persistent memory reuses experience across tasks, creating a channel for risk to travel across memory updates. A safe current outcome can coexist with memory that retains source-related risk. We call this retained state memory residue. The MemResidue Test follows three tasks in A…

- **[Hidden in the Picture: Can Agents Secretly Communicate Through Images?](https://arxiv.org/abs/2612.46990v1)**
  - *Rohit Saxena, Pasquale Minervini*
  - `2026-12-29`
  - Agents built on vision-language models (VLMs) can generate images by writing graphics code and interpret images produced by other agents. We analyse whether such agents can secretly communicate through images without a pre-agreed encoding scheme. Senders hid short natural phrases…

- **[Self-improving AI successfully performs spine interventions](https://arxiv.org/abs/2612.46970v1)**
  - *Blanca Inigo, Michelle Song, Zeli Ma et al.*
  - `2026-12-29`
  - A growing shortage of specialized providers limits patient access to timely interventional treatment. Autonomous surgical systems offer a solution by letting a single provider simultaneously treat multiple patients. A fundamental barrier to autonomy is that contemporary artificia…

- **[MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory](https://arxiv.org/abs/2612.46914v1)**
  - *Aditya Jain, Anmol Pandey, Liang Chen*
  - `2026-12-29`
  - Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real tenant, the agent's downstream recall of the event described by tho…

- **[RoboX: Scaffolding End-to-End Training for Robot Manipulation Agents](https://arxiv.org/abs/2612.46910v1)**
  - *Zixing Lei, Pei Lin, Haoyang Li et al.*
  - `2026-12-29`
  - Frontier vision-language models (VLMs) such as GPT-6-Astra can now select visual targets and generate end-effector poses from fresh observations. A key question is how to organize physical interaction so this capability executes reliably and improves via end-to-end reinforcement…

- **[Safe in Words, Not in Deeds: Measuring the Stated-to-Enacted Safety Gap in Agentic Systems](https://arxiv.org/abs/2612.46899v1)**
  - *Jingxian Shuai, Xiaobin Tan, Qirui Chen et al.*
  - `2026-12-29`
  - As large language models (LLMs) increasingly power agentic systems, evaluating whether stated safeguards carry over to tool-mediated execution becomes important. This paper studies the stated-to-enacted Safety Gap: a discrepancy between an agent's stated safety stance and its ena…

- **[Discovering explicit mechanics formulations with agentic AI](https://arxiv.org/abs/2612.46805v1)**
  - *Chang Sun, Zhaoyang Hu, Daijun Hu et al.*
  - `2026-12-29`
  - Discovering explicit formulations in mechanics requires determining which physical mechanisms govern a response and how to represent their interactions mathematically. This work investigates whether artificial intelligence (AI) agents can undertake these scientific tasks across e…

- **[DuoRUA: Full-Duplex Human-Robot Interaction While Acting](https://arxiv.org/abs/2612.46803v2)**
  - *Yicheng Shi, Zhe Wu, Shiyuan Dong et al.*
  - `2026-12-29`
  - Robot-use agents (RUAs), in which a vision-language model directly controls a robot, are quickly gaining attention. The latest full-duplex RUAs can listen while they move and respond to a new instruction right away. Yet the communication mostly runs one way: the person speaks, an…

- **[AoG: Uncertainty-Guided Adaptive Reasoning over Knowledge Graphs](https://arxiv.org/abs/2612.46789v1)**
  - *Jiujiu Chen, Yazheng Liu, Sihong Xie et al.*
  - `2026-12-29`
  - The strong reasoning capabilities of large language models (LLMs) enable LLM-based agents to solve complex reasoning tasks through interactions with external tools and knowledge base. These interactions incur token and latency costs, but their benefits vary across decisions. In k…

- **[REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash](https://arxiv.org/abs/2612.46785v1)**
  - *Yang Liu, Junhao Hu, Hongyan Chen et al.*
  - `2026-12-29`
  - Multi-agent LLM workflows-spanning autonomous software engineering (OpenCode, Claude Code, Pi Agent, ChatDev), repository localization (RepoQA), multi-hop reasoning (AutoGen, Society-of-Mind), deep web research (GPT-Researcher), and collaborative evaluation (ChatEval, CAMEL)-exec…

- **[A Deep Dive into Privileged Critics for Agentic RL](https://arxiv.org/abs/2612.46772v1)**
  - *Xintong Zhang, Yingqi Peng, Zicheng Liu et al.*
  - `2026-12-29`
  - Large language model (LLM) agents need accurate value estimates for effective and sample-efficient reinforcement learning (RL) on long-horizon tasks. Proximal Policy Optimization (PPO) relies on a critic to estimate expected returns and guide policy updates. With only a terminal…

- **[When Actions Matter: Causal Affordances for Long-Horizon Credit Assignment in World Models](https://arxiv.org/abs/2612.46760v1)**
  - *Pradeep Kr. Banerjee, Frank Röder, Nihat Ay*
  - `2026-12-29`
  - Long-horizon tasks require identifying which past decisions actually mattered for distant outcomes. In deep achievement chains, a single early decision can determine success hundreds of steps later, far beyond the reach of short-horizon imagination. We introduce WHAM, a world mod…

- **[MAS-World: Benchmarking Long-Horizon Multi-Agent Systems in a Shared Game World](https://arxiv.org/abs/2612.46738v1)**
  - *Shengtian Yang, Yaxuan Wang, Zichun Wu et al.*
  - `2026-12-29`
  - Multi-agent systems (MAS) increasingly tackle long-horizon tasks in the real world, dividing labor to accomplish complex goals more efficiently. However, existing benchmarks are often short, synthetic, and simple, so they rarely reveal when dividing labor actually helps a team. T…

- **[Tell Only What You Know: An Empirical Study of How Coding-Agent Harnesses Report Interrupted Tool Calls](https://arxiv.org/abs/2612.46686v1)**
  - *Shuyang Xie, Shuxiao Xie, Dezhi Ran et al.*
  - `2026-12-29`
  - Coding agents run tool calls with side effects: deploying services, calling paid APIs, or sending email. When a stop, crash, or timeout interrupts a call, the resumed model initially sees only what the execution harness recorded. Because an interrupted call may finish or keep run…

- **[Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World Modeling](https://arxiv.org/abs/2612.46670v1)**
  - *Jiayuan Zhang, Zhangcheng Wang, Kaiquan Chen et al.*
  - `2026-12-29`
  - A world model-based web agent enhances its action policy by anticipating action-induced webpage state changes. Recent large language model (LLM)-based world models adopt autoregressive generation to forecast webpage variations, incurring heavy per-action latency that limits multi…

- **[VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds](https://arxiv.org/abs/2612.46643v1)**
  - *Zhengyuan Lin, Xiaojie Xu, Zhen Li et al.*
  - `2026-12-29`
  - Generating freely explorable dynamic worlds from text requires long-term spatiotemporal consistency. Video world models directly synthesize visual observations, making such consistency difficult to maintain during prolonged exploration and repeated revisits. Explicit 3D represent…

- **[From Queries to Missions: Learning When and What to Assess in Disaster Agents](https://arxiv.org/abs/2612.46636v1)**
  - *Jianlong He, Chuanming Zhu, Liang Liao et al.*
  - `2026-12-29`
  - Existing geospatial-agent benchmarks largely evaluate how agents solve expert-specified problems. Yet the query has already determined which disaster impact warrants investigation. This leaves an upstream capability largely untested: whether an agent can identify assessments wort…

- **[PhotonBench: One LLM Call Is Worth a Thousand Simulations in Photonic Design](https://arxiv.org/abs/2612.46612v1)**
  - *Peixuan Yang, Haoran Wang, Zichen Yang et al.*
  - `2026-12-29`
  - Asking a language model once can help a design optimiser more than raising its budget from 100 to 1,000 simulations. We show this on PhotonBench, a set of 64 silicon-photonic design tasks that range from one ring resonator to a routed multi-channel chip. Language-model agents sol…

- **[DrugArc: Evaluating AI Agents from Scientific Investigation to Drug Development Decisions](https://arxiv.org/abs/2612.46573v1)**
  - *Ryan Kim, Euijong Jung, Sang Lee*
  - `2026-12-29`
  - Drug development objectives define which scientific questions must be answered and what evidence can support the next research action. We introduce DrugArc, an oncology-led benchmark of 191 research tasks spanning seven areas of therapeutic discovery and development. Tasks requir…

- **[A Self-Learning Logical World Model for Hyperspectral Image Analysis: System Design and Initial Results](https://arxiv.org/abs/2612.46500v1)**
  - *Jee Eun Kim, Donghyeon Choi, Sunho Lee et al.*
  - `2026-12-29`
  - Hyperspectral data are scarce and costly to label. Building an end-to-end model for every new scene is therefore expensive. This report describes the design and an initial implementation of a self-learning logical world model for hyperspectral image analysis. The model keeps an e…

- **[Benchmarks, Skills and Workflows: Agentic AI for Materials Simulations](https://arxiv.org/abs/2612.47202v1)**
  - *Guoyuan Liu, Aleksandr Poliukhin, Junfeng Qiao et al.*
  - `2026-12-29`
  - Artificial intelligence (AI) agents can now autonomously perform tasks of varying complexity, from advanced software engineering tasks to frontier mathematical problems. We assess the capabilities needed in computational condensed-matter physics and materials science, with the go…

- **[Agentic IoT Benchmarking Through End-to-End Evaluation of Small-Large Model Collaboration](https://arxiv.org/abs/2612.46468v1)**
  - *Muzammil Behzad*
  - `2026-12-29`
  - AI agents on Internet of Things (IoT) devices increasingly pair an always-on small language model (SLM) with on-demand large language models (LLMs) at the edge or in the cloud. Evaluating these agents requires more than model accuracy because their practical value depends on task…

- **[SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models](https://arxiv.org/abs/2612.46406v1)**
  - *Zidan Zhu*
  - `2026-12-29`
  - Enterprise risk agents face correlated outages when nominally redundant suppliers share an unobserved upstream component. Most multi-period benchmarks summarize trajectories with a single terminal score and evaluate tool-calling large language models (LLMs) separately from single…

- **[Continual Self-Improvement for Personal Agents](https://arxiv.org/abs/2612.46397v1)**
  - *Junming Liu, Zhicheng Zhang, Gongsheng Li et al.*
  - `2026-12-29`
  - Reinforcement learning with verifiable rewards (RLVR) has unlocked strong reasoning and tool-use capabilities in large language models, yet bringing recursive self-improvement (RSI) to personal agents remains constrained by the cost of authoring user-specific tasks and verifiers…

- **[Recursive Self-Improvement for Chip Design: From AI-Assisted EDA Toward the Compute Flywheel](https://arxiv.org/abs/2612.46393v1)**
  - *Biao Shi, Zhongxin Huang, Xing Zhang et al.*
  - `2026-12-29`
  - Scaling artificial intelligence requires increasingly capable and energy-efficient chips. Rising hardware complexity, full-flow verification demands, and costly, irreversible tape-outs at advanced nodes strain engineering capacity. These pressures motivate a shift from AI-assiste…

- **[Delete-to-Deceive: Weaponizing Prompt Injection Sanitizers in LLM Agents](https://arxiv.org/abs/2612.46389v1)**
  - *Weixian Deng, Zhiwei Xu, Xiaolin Peng et al.*
  - `2026-12-29`
  - Detect-then-remove defenses protect language model agents from indirect prompt injection by stripping suspicious spans from untrusted tool outputs. These spans can also contain facts essential to the task. We show how this overlap turns sanitization into an attacker-controlled de…

- **[Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation](https://arxiv.org/abs/2612.46346v1)**
  - *Kofoworola David-Okesola*
  - `2026-12-29`
  - Agents that act through external tools draft replies from tool results, and a reply can state something the result does not support. Decision models, which return a probability for a typed question instead of generating text, can validate every such reply at a fraction of the cos…

- **[What Models Leave Behind: Building Richer CoT Traces from Answers and Actions](https://arxiv.org/abs/2612.46337v1)**
  - *Qi Wang, Han Zheng, Yue Xu et al.*
  - `2026-12-29`
  - Frontier models are naturally suited to serve as sources of supervisory signals, but due to their closed-source nature, researchers are usually unable to effectively obtain these supervisory signals. In this work, we present RECAST, a framework for acquiring structured, fine-grai…

- **[Concentration Beyond Low-Price Opportunities: Evidence and Mitigation of LLM Agent-Induced EV Charging Co-Starting](https://arxiv.org/abs/2612.46279v1)**
  - *Yulin Song, Chenxi Sun, Jianwei Huang*
  - `2026-12-29`
  - Electric-vehicle (EV) charging co-starting concentrates charging load within a short time interval. We examine whether large language model (LLM)-based scheduling agents amplify this concentration beyond co-starting driven by shared low prices. A replay of 312 tasks from four hou…

- **[Token-Efficient Reasoning in Large Language Models: Understanding, Methods, and Evaluation](https://arxiv.org/abs/2612.46268v1)**
  - *Lihao Zhuang, Wei Chen, Delu Zeng*
  - `2026-12-29`
  - Large Reasoning Models trained with reinforcement learning and long Chain-of-Thought supervision perform well on mathematics, formal logic, programming, and scientific tasks, but their reasoning traces frequently become longer and more repetitive than accuracy gains justify. This…

- **[Bounded Observation and Evidence-Strength Matching in Automated Web Testing](https://arxiv.org/abs/2612.46261v1)**
  - *Cheng Li, Jiexiong Liu, Yixuan Chen et al.*
  - `2026-12-29`
  - Automated web testing is increasingly delegated to tool-using agents, yet the conclusions produced by existing harnesses are routinely stronger than the evidence that supports them. An action that returns successfully, a page that changes in any way, or an endpoint that answers w…

- **[Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft](https://arxiv.org/abs/2612.46165v1)**
  - *Hang Yin, Zongwei Huo, Junfu Pu et al.*
  - `2026-12-29`
  - Minecraft game agents must understand how their actions change the scene and respond with low latency. Discrete autoregressive world models offer a way to predict these changes, but long token sequences limit generation efficiency, and separate image and action segments complicat…

- **[VISPO: Verification-State-Aware Policy Optimization for Reliable Multimodal Reasoning](https://arxiv.org/abs/2612.46157v1)**
  - *Yanhui Zhang, Yuchen Zhang, Yue Zhuo et al.*
  - `2026-12-29`
  - Reinforcement learning with verifiable rewards is crucial for enhancing the complex reasoning capabilities of multimodal language models. However, existing paradigms primarily rely on outcome supervision, providing sparse guidance for intermediate reasoning and lacking reliable v…

- **[Neural-to-Symbolic Web Content Extraction at Billion Scale](https://arxiv.org/abs/2612.46084v1)**
  - *Yang Zhou, Zhixian Xie, Rijian Luo et al.*
  - `2026-12-29`
  - Efficient web content extraction remains a fundamental challenge in web data mining. While large language models (LLMs) achieve remarkable extraction quality through their reasoning capabilities, applying them to billions of web pages via per-page inference is computationally pro…

- **[Cadence: bounded two-tempo recursive self-improvement in language-model agents](https://arxiv.org/abs/2612.46053v1)**
  - *Feifan Wang*
  - `2026-12-29`
  - Recursive self-improvement in a language-model agent needs an explicit rule for what the agent may rewrite and which test may accept the rewrite. We introduce Cadence, a two-tempo architecture for this bounded form of recursive self-improvement. A frozen language model acts throu…

- **[How the storage format of methylation knowledge affects the accuracy and efficiency of AI agents](https://arxiv.org/abs/2612.46034v1)**
  - *Daanish Aleem Qureshi, Syed Asad Rizvi, Jenel Armstrong et al.*
  - `2026-12-29`
  - AI agents answer biological questions by querying databases and knowledge graphs, yet how the storage format of that knowledge affects their accuracy and efficiency has not been measured. In this work, we conduct a controlled study of different data storage formats for DNA methyl…

- **[PATH: Policy Learning for Audio-Grounded Tool Use in Hop-Aware Agentic Retrieval-Augmented Spoken Question Answering](https://arxiv.org/abs/2612.46021v1)**
  - *Yuwen Wang, Tian-hao Zhang, Ziyang Jiang et al.*
  - `2026-12-29`
  - Existing spoken question answering (SQA) benchmarks are largely closed-book, with answers available from speech alone. Yet real-world questions often require external and potentially time-varying knowledge. To answer such questions, a Large Audio-Language Model (LALM) must identi…

- **[Agentic Control of Post-Drift Evolutionary Adaptation for Streaming Data-Driven Optimization](https://arxiv.org/abs/2612.45967v1)**
  - *Yuan-Ting Zhong, Yue-Jiao Gong, Ze-Yuan Ma et al.*
  - `2026-12-29`
  - Streaming data-driven evolutionary algorithms (SDDEAs) have emerged as a promising paradigm for dynamic optimization problems relying solely on streaming data, where objective landscapes change under concept drift. Although recent drift-aware SDDEAs can detect drift from streams,…

- **[Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents](https://arxiv.org/abs/2612.45911v2)**
  - *Yuxuan Zhao, Sijia Chen*
  - `2026-12-29`
  - We identify experience mirage in financial large language model (LLM) agents: even real trading experiences can provide unreliable or harmful guidance. Combining statistical analyses with controlled interventions, our multi-year evaluations across six memory methods, three LLMs,…

- **[ReKey: Benchmarking and Learning Agentic Keyframe Reflection for Video Generation](https://arxiv.org/abs/2612.45908v1)**
  - *Xinghua Lou, Junjie Wang, Yitong Hong et al.*
  - `2026-12-29`
  - Recent video generation models have advanced substantially in visual fidelity and motion modeling, yet generated videos still suffer from semantic and temporal inconsistencies. This limitation has motivated Reflective Video Generation (RVG), a paradigm that introduces explicit re…

- **[MedRule: Rethinking rule-based medical image analysis in the era of large language models](https://arxiv.org/abs/2612.45907v1)**
  - *Chulong Zhang, Chenghao Qiu, Feiyang Du et al.*
  - `2026-12-29`
  - Classical medical image classifiers typically learn from a fixed set of measurements. We investigated whether large language models (LLMs) could design the measurements themselves and produce classical predictors competitive with modern neural networks. In MedRule, agents use who…

- **[HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents](https://arxiv.org/abs/2612.45906v1)**
  - *Yinbo Yu, Jiehao Zhang, Jing Fang et al.*
  - `2026-12-29`
  - Persistent large language model (LLM) agents execute consequential tool-driven actions across tasks, runtime sessions, worker handoffs, and process failures. Authorizing these actions requires tracking prior approvals, protected data accesses, and cumulative resource use. However…

- **[Domain-Specific Attacks are Necessary for Measuring Agent Robustness](https://arxiv.org/abs/2612.45896v1)**
  - *Eman Maali, Matthew Wicker*
  - `2026-12-29`
  - Agent capabilities are benchmarked across diverse tasks and harnesses for a holistic evaluation, yet agent robustness is still largely evaluated using general-purpose harmful-query benchmarks. Further, adversarial attacks are developed and optimized against these general-purpose…

- **[ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation](https://arxiv.org/abs/2612.45895v1)**
  - *Xiangyu Wen, Xuchen Li, Ronald Hagan et al.*
  - `2026-12-29`
  - Healthcare claims fraud detection seeks to identify suspicious billing and prevent fraudulent payments. Graph-based methods capture relationships among healthcare entities, but anomaly scores alone do not provide interactive explanations, integrate billing statistics, time series…

- **[SchemaRUA: Bootstrapping and Re-Bootstrapping Motor Skills for Robot-Use Agents](https://arxiv.org/abs/2612.45878v1)**
  - *Dongze He, Qianqian Xu, Zitai Wang et al.*
  - `2026-12-29`
  - Embodied agents in changing environments need to learn motor skills from scratch, reuse earlier skills when conditions return, and redesign broken gaits without losing prior ones. Existing robot-use agents (RUAs) often rely on pre-built actions or edit one script in place, overwr…

- **[CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation](https://arxiv.org/abs/2612.45872v1)**
  - *Fangfei Liu, Fan Liu, Jindong Han*
  - `2026-12-29`
  - Data agents have shown promise in automating model development, yet maintaining model effectiveness under evolving data distributions requires continuous monitoring and adaptive model updates. Extending data agents to online adaptation is challenging due to delayed and sparse fee…

- **[TeamworkBench: A Paradigm-Agnostic Benchmark for Multi-Agent Collaboration in Minecraft](https://arxiv.org/abs/2612.45869v1)**
  - *Ziyan Jiang, Zhixiu Zhang, Ruiling Yu et al.*
  - `2026-12-29`
  - Multi-agent systems employ diverse collaboration paradigms to divide work, exchange information, and coordinate decisions. Understanding when each paradigm performs well is essential for designing effective multi-agent systems. However, existing benchmarks can introduce paradigm…

- **[MISROUTE: Calibrated Evaluation of User-Conditioned Tool-Use Trajectories](https://arxiv.org/abs/2612.45866v1)**
  - *Xinyu Qin, Hanjun Luo, Siyi Li et al.*
  - `2026-12-29`
  - Tool-using agents can achieve equivalent outcomes through different tool-call routes, making process-level evaluation complementary to outcome scoring. Comparing their tool-call routes directly also misleads, because an agent already varies its route when the same context is repe…

- **[Physics of interacting agents: fluctuation and phase transition](https://arxiv.org/abs/2612.45807v1)**
  - *Haiping Huang*
  - `2026-12-29`
  - We analyze the collective behavior of $N$ interacting agents evolving under a fluctuation-extended mean-field equation with quenched symmetric Sherrington--Kirkpatrick (SK) couplings and random intrinsic fields, extending the baseline framework of arXiv: 2608.16578. In the static…

- **[World Models as Version Spaces: Safe Tool Use under Hidden Rules](https://arxiv.org/abs/2612.45800v1)**
  - *Yi Xu, Qiang Chen, Jian Yang et al.*
  - `2026-12-29`
  - World models enable tool-using agents to anticipate action outcomes and plan before execution. However, identical interfaces and similar observations can conceal different execution rules, making a plan safe in one deployment and unsafe in another. Overlooking this ambiguity can…

- **[Zero Wrong Actions Is Not Robustness: Multi-Objective Search for Stale-State Handoffs in LLM Agents](https://arxiv.org/abs/2612.45789v1)**
  - *Lalit Yadav, Swaitlana Agnihotri*
  - `2026-12-29`
  - Robustness evaluations of tool-using agents usually score one objective, unauthorized side effects or task completion; for agents acting on handed-off state that may be stale, either alone misleads. Paired hidden worlds score each decision of a receiver agent on wrong commits (sa…

- **[BaseQuant: High-Fidelity Quantisation for Local LLM Inference](https://arxiv.org/abs/2612.45785v1)**
  - *Fabian Waschkowski, Prabod Rathnayaka, Steve Siu et al.*
  - `2026-12-29`
  - Local inference depends on quantisation: a standard laptop with 24 GB memory can hold a 27B model at 4-5 bits per weight, but not at full precision. Every quantised model deviates from the original, and in agentic use cases these deviations compound over many steps. BaseQuant bui…

- **[Beyond Attack Success Rates: Understanding and Evaluating Cross-Agent Attacks with MASRange](https://arxiv.org/abs/2612.45723v1)**
  - *Nahom Birhan, Nanzi Yang, Daniel Takabi*
  - `2026-12-29`
  - Unlike single-agent systems, multi-agent systems (MAS) built on large language models coordinate tasks across agents with different roles and permissions. This collaboration allows attacks to reach agents with broader permissions through messages or shared state, and individually…

- **[AgenticOps: Accepting the Work of Coding Agents on Evidence, Not Agreement](https://arxiv.org/abs/2612.45715v1)**
  - *Yongyao Duan, Xiangzhen Gan, Peng Luo et al.*
  - `2026-12-29`
  - As coding agents take on entire software projects, organizations must decide when to merge their work. A mistaken decision can introduce defects into a shared codebase and turn faulty implementations into positive examples for training future agents. Prior work on AgentOps has fo…

- **[Who Checks the Trader? Intent, Mandate and Review for Personal AI Trading Agents](https://arxiv.org/abs/2612.45701v1)**
  - *Yang Lu, Rabimba Karanjai, Lei Xu et al.*
  - `2026-12-29`
  - Personal AI trading agents act on text, and in one reported incident a public post on X became a token transfer. In the architecture we propose and study, an owner's casual intent is drafted into a mandate the owner ratifies. An LLM proposer agent that reads the Web writes plans…

- **[From Goal Competence to Predictive World Models in POMDPs](https://arxiv.org/abs/2612.45693v1)**
  - *Keshav Goyal, Suraj Yadav*
  - `2026-12-29`
  - What predictive information does competence across many goals reveal about a partially observed environment? We study finite communicating partially observable Markov decision processes, using only the first actions of a deterministic goal-conditioned policy. Our approach pulls b…

- **[RelShield: Maximally Permissive Shields for Tool-Using Agents over Relational Data](https://arxiv.org/abs/2612.45692v1)**
  - *Alejandro J. Mercado, Alessio Lomuscio*
  - `2026-12-29`
  - Tool-using language agents can automate business processes without hard-coding a separate control flow for every user request, but they must still satisfy standing requirements over the data they modify. Existing guardrails typically enforce safety specifications over simplified…

- **[Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models](https://arxiv.org/abs/2612.47121v1)**
  - *Akshit Srivastava, Pin-Yu Chen*
  - `2026-12-29`
  - Large Language Models (LLMs) are widely used for distributed inference, where separate instances of the model, each serving their own users, such as LLM-powered devices across a hospital's wards or agents from a multi-agent system. Ideally, each of these instances needs safety gu…

- **[LLMs Propose, Data Decide: Separating Language-Guided Proposal from Data-Grounded Verification in Equation Discovery](https://arxiv.org/abs/2612.46862v1)**
  - *Debang Zhang, Haoyang Yu, Hanyuhe Zhang et al.*
  - `2026-12-29`
  - Large language models (LLMs) are increasingly used in symbolic regression to propose equations from scientific text and observations. Nevertheless, proposing and fitting candidates is only half the task: a system must also decide when the data justify accepting an equation and en…

- **[Repeated Linear Contract under Joint Learning](https://arxiv.org/abs/2612.46752v1)**
  - *Hari Prapan, Manisha Padala*
  - `2026-12-29`
  - We study repeated linear contracting in a principal-agent setting where action qualities are initially unknown to both the principal and the agent. Existing work typically assumes either that the agent knows the action qualities and best responds immediately to each offered contr…

- **[Certify What You Do Not Measure: Audited Drift Certificates for Prompt-Editing Agents](https://arxiv.org/abs/2612.46720v1)**
  - *Shivam Akhauri*
  - `2026-12-29`
  - Self-improving agents rewrite their own prompts or code, and an edit can change behaviour that no test covers. For example, a model that rewrites its own news-classifier prompt is checked on fixed clean articles, but an edit may silently change how it responds to an injection suc…

- **[Patches Hide Tests to Write: Deriving Trainable Test-Generation Tasks from Existing SWE Environments](https://arxiv.org/abs/2612.46058v1)**
  - *Dian Xie, Weibin Li, Shikun Feng et al.*
  - `2026-12-29`
  - Reinforcement learning for repository-level coding agents is limited by the supply of executable tasks, and the work that enlarges it either curates more real issues or manufactures new defects. An issue-resolution instance carries four artifacts: the problem description, the rep…

- **[Behavioral Control and Capability Transfer with Closed-Form Weight Edits in Language Models](https://arxiv.org/abs/2612.45750v1)**
  - *Zhiyuan Ma*
  - `2026-12-29`
  - A closed-form weight edit can change a model's decisions. Does it also improve the outcome? We compute edits from activations by projection or constrained regression. On Qwen3.8-27B, two policies shared one output direction per layer. Together they raised the decline rate on fres…

- **[Reason2Vec: Dense Retrievers Can Teach Themselves with LLM Reasoning](https://arxiv.org/abs/2612.47471v1)**
  - *Abdelrahman Abdallah, Mohammed Ali, Amit Agarwal et al.*
  - `2026-12-29`
  - Retrievers for reasoning-intensive search get their strongest results by calling a large language model (LLM) for every query, either to write out the reasoning behind the query or to search as an agent. We study whether a dense retriever can instead learn this reasoning during t…

- **[SLMesh Guard: A Small-Model Security Gateway for AI Agents, With a Study of Prompt-Injection Detection on Tool Calls](https://arxiv.org/abs/2612.47444v1)**
  - *Vivek Kumar Singh*
  - `2026-12-29`
  - AI agents read untrusted content and call tools, so hidden text can turn an agent against its user. We present SLMesh Guard, an open gateway that a developer adopts by changing one base URL. It masks data, checks four stages of an agent's work with small CPU classifiers and rules…

- **[Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding](https://arxiv.org/abs/2612.47059v2)**
  - *Jikai Wang, Mingliang Zhang, Haolin Chu et al.*
  - `2026-12-29`
  - Speculative decoding accelerates large language model inference by pairing a lightweight drafter with parallel target verification. In long-context scenarios, high acceptance depends on distant context, creating a memory-context trade-off: O(1) sliding-window drafters discard lon…

- **[RealCodeBench: Bridging the Gap Between Coding Agent Benchmarks and Real-World Experience](https://arxiv.org/abs/2612.46964v1)**
  - *Mengjie Ren, Guozhao Mo, Xingyu Li et al.*
  - `2026-12-29`
  - Strong performance on static, final-state coding benchmarks does not guarantee reliable real-world assistance, where requirements and environments evolve across turns and intermediate failures can require supervision and rework. We introduce RealCodeBench, an interactive benchmar…

- **[The Firefly Effect: Emergent Temporal Synchronization of Multi-Agent LLMs](https://arxiv.org/abs/2612.46851v1)**
  - *Sagi Shaier, Orit Peleg*
  - `2026-12-29`
  - Agents are increasingly given control over our lives, from answering our emails and writing our code to posting on social networks on our behalf. Yet, multi-agent LLM research measures coordination only in what agents do, rarely in when they act. The same action can be harmless a…

- **[LossSlice: Decoupling Context Access from Token Updates in Shared-KV Transformers](https://arxiv.org/abs/2612.46746v1)**
  - *Zhiyi Hong, Shilin Li, Shoukun Han et al.*
  - `2026-12-29`
  - In multi-turn agent training, short actions alternate with long tool outputs. Only 9--15% of positions contribute to the loss in two agent corpora, yet later predictions can depend on the entire preceding context. We show that retaining access to this context does not require upd…

- **[The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems](https://arxiv.org/abs/2612.46553v1)**
  - *Abhishek Chauhan, Jawid Baktash*
  - `2026-12-29`
  - Memory systems for LLM agents increasingly let code, rather than the model, decide what a new statement replaces, maintaining one current value per key. This rule is only as good as its keys. We study what a declared schema must provide to make it safe, using Vayl, an open-source…

- **[ExecSafe: Benchmarking and Verifying Code Interpreter Agent Safety Beyond Harmless Outcomes](https://arxiv.org/abs/2612.46545v1)**
  - *Zhiyu Shen, Wujun Shi, Jiyuan Liu et al.*
  - `2026-12-29`
  - Code interpreter (CI) agents complete tasks by running Python across files and local services, where what code can reach often exceeds what a task authorizes. CI safety benchmarks often test how agents respond to harmful requests or prompt injections. On benign tasks, however, ou…

- **[Clarify Before You Edit: Resolving Ambiguity in Intent-Aligned Image Editing](https://arxiv.org/abs/2612.46362v1)**
  - *Anya Ji, Akshit Bhalla, Fabian Caba Heilbron et al.*
  - `2026-12-29`
  - In instruction-guided image editing, users' requests are often underspecified, leaving editing models to make assumptions that may not align with users' intentions. We train a proactive image editing agent that, when presented with underspecified edit requests, formulates clarifi…

- **[Keepace.ai 1.5: Better Workout Design by Internalizing Domain Expertise](https://arxiv.org/abs/2612.46160v2)**
  - *Keepace. ai Team, Yunhan Deng, Suli Fan et al.*
  - `2026-12-29`
  - Keepace 1.5, the second release of our sports-and-health language model, designs a workout better than Keepace 1.0, and the domain expertise behind the design is now held by the model instead of supplied by the prompt. Keepace 1.0 was given that expertise in a system prompt of ab…

- **[MemGist: Towards Autonomous Hybrid Memory for Large Language Models](https://arxiv.org/abs/2612.45943v1)**
  - *Kaining Liu, Wuqiang Zheng, Xiang Yu et al.*
  - `2026-12-29`
  - The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabl…

- **[PREVENT: Preventing Premature Handoff in Service Agents](https://arxiv.org/abs/2612.45922v1)**
  - *Minseong Hwang, Soyoung Yoon, Donghyun Kim et al.*
  - `2026-12-29`
  - Large language model (LLM) agents increasingly handle customer service requests, but they often hand off to a human without checking whether the user's request (plan A) can be revised to plan B, a possible alternative that the agent may discover by asking the user or checking rec…

- **[Deleted Rare Successes: Importance-Ratio Masking and Knowledge Collapse in Agentic RL](https://arxiv.org/abs/2612.45716v1)**
  - *Chuanqi Gao, Liang Li, Yelei Xiao et al.*
  - `2026-12-29`
  - Agentic reinforcement learning (RL) trains language models in real environments (search engines, code interpreters). As real data prevent model collapse, it is often assumed immune to knowledge collapse. Yet the environment only scores answers and never demonstrates one, so low-c…

- **[A security officer agent, unlike forewarning, curbs information leaks without stifling collaboration in agent teams](https://arxiv.org/abs/2612.48831v1)**
  - *Jonas R. Kunst, Meeyoung Cha*
  - `2026-12-29`
  - Multi-agentic teams increasingly work across organizational lines. Such collaboration requires them to share what a joint task requires and keep what their own organization wants kept. Here, with agents based on five open-weight models, we simulated 14,000 collaborations between…

- **[When Do LLM Agents Reproduce Human Social Structure? An Identifiability Audit of Generative Social Simulators](https://arxiv.org/abs/2612.46719v1)**
  - *Kyosuke Takami, Masahiko Haruno*
  - `2026-12-29`
  - Social simulators based on large language models (LLMs) are often evaluated by their ability to reproduce real social structures. However, realistic-looking structure does not necessarily imply realistic agent behavior: it may arise from simulator architecture or superficial prom…

- **[HYPER-MACNET: Task-Aware Hypergraphs for Collective Intelligence in Multi-Agent LLMs](https://arxiv.org/abs/2612.46302v1)**
  - *Qihao Huang, Shuo Wang, Yang Zhang et al.*
  - `2026-12-29`
  - When several large language model (LLM) agents solve different parts of a planning problem, locally acceptable decisions may conflict under shared constraints. We propose HYPER-MACNET, a task-aware hypergraph framework that coordinates these decisions through higher-order collabo…

- **[The Cost of Late Choice: How Audit Guarantees Scale in Multi-Agent Systems](https://arxiv.org/abs/2612.46244v1)**
  - *Jun He, Deying Yu*
  - `2026-12-29`
  - When an automated system supports an action with parallel agent branches while an auditor inspects a random subset of $b$ of $d$ roles, the guarantee depends on how many distinct evidence histories remain selectable when audit information arrives. We model this timing interaction…

- **[Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving](https://arxiv.org/abs/2612.46239v1)**
  - *Seungjae Lim, Sukmin Cho, Sumin Lee et al.*
  - `2026-12-29`
  - Multi-agent systems repeatedly invoke identifiable agents over growing contexts, creating substantial opportunities for prefix KV reuse. Whether these opportunities become cache hits depends on which agents share a serving instance: their KV traffic determines prefix survival, an…

- **[When cooperative LLM agents self-organize into inefficient societies](https://arxiv.org/abs/2612.47199v1)**
  - *Zhanzhan Zhao, Yilin Jiang, Haoyang Li et al.*
  - `2026-12-29`
  - Large language model (LLM) agents increasingly collaborate on shared tasks and act on behalf of individual users. As these agents interact and self-organize, they face a longstanding problem in social science: individual motivations can become misaligned with collective outcomes.…

- **[Allocating Fallow Land by Scoring Auction: Losses, Limits and Repairs](https://arxiv.org/abs/2612.46002v1)**
  - *Garima Shakya, Sk Imteyaj Ali Azad, Lakshay Verma*
  - `2026-12-29`
  - Policy objectives are written in prose; algorithms optimize functions. The translation between them can fail silently: a mechanism runs correctly and faithfully optimizes its score while missing the objective it was built to serve. We give an instrument for diagnosing such failur…

- **[Screening tables as supervision: a contemporary reaction benchmark and data-efficient condition recommendation](https://arxiv.org/abs/2612.45937v1)**
  - *Lingli Ge, Fangyuan Li, Wei Liu et al.*
  - `2026-12-29`
  - Organic chemistry is inherently a comparative science: reactivity is understood less from single outcomes than from how alternatives perform under a shared context. Screening tables preserve this structure by fixing a reaction while measuring competing conditions, including zero-…


## Harness  (105)

### ICML

- **[Can Harness Optimization Improve Agents? Generalizable Gains Versus Evaluation Noise](https://openreview.net/forum?id=Ri0rU3rPOS)**
  - **ICML 2026** · OpenReview · `2026-09-18`
  - Harness optimization methods revise an agent’s prompts, tools, memory, and run-
time control without updating model weights. We ask which of their improve-
ments can be distinguished from evaluation noise, and where the reliable ones
come from. We evaluate Meta-Harness, Agentic H…

- **[AURA-Eval: Evaluation Framework for Acting Under Risk Awareness in LLM Agent Trajectories](https://openreview.net/forum?id=9XfH1iAA4W)**
  - **ICML 2026** · OpenReview · `2026-09-18`
  - LLM agents are increasingly taking actions with real consequences, yet safety evaluations often reduce their behavior to a final safe or unsafe outcome, obscuring whether the agent recognized the risk and how it responded. We introduce AURA-Eval, a framework for evaluating whethe…

- **[Rethinking the Evaluation of Harness Evolution for Agents](https://openreview.net/forum?id=QDdWiaNkk2)**
  - **ICML 2026** · OpenReview · `2026-09-17`
  - Harness evolution is an iterative search procedure that repeatedly evaluates and revises candidate harnesses used for LLM agents using task feedback. We revisit the evaluation of such automatic harness evolution procedures and identify two fundamental issues in the protocol. Firs…

- **[PACE-3D: A structure-aware multi-dimensional evaluation framework for codon optimization via AlphaFold2-derived metrics](https://openreview.net/forum?id=5ZPzR0D1Br)**
  - **ICML 2026** · OpenReview · `2026-09-16`
  - Codon optimization is the cornerstone of heterologous protein expression, but current metrics, such as the Codon Adaptation Index (CAI), only focus on translation elongation rates and ignore the complex coupling between translation dynamics and co-translational folding. Therefore…

- **[FinancialAuditBench: Benchmark Construction under Differential Privacy Using Real-World Priors](https://openreview.net/forum?id=RKKGxm7O4L)**
  - **ICML 2026** · OpenReview · `2026-09-16`
  - As AI agents are becoming widely adopted in the financial services industry, careful measurement is essential to understand where they can be reliably deployed and where oversight and professional review remain necessary. Such measurement, however, is constrained by limited acces…

- **[Answers Without the Model: Harness Failures and a Zero-Cost Noise Floor for Small-Scale LLM Evaluation](https://openreview.net/forum?id=MXxiEnXvTw)**
  - *{'username': '~Satoshi_Akiyama1', 'fullname': 'Satoshi Akiyama', 'institutions': [{'name': 'Independent', 'domain': 'independent-researcher.org', 'country': 'JP'}]}*
  - **ICML 2026** · OpenReview · `2026-09-02`
  - When an LLM evaluation harness is written by the same person who reads its output, its defects arrive disguised as findings. In one such programme (20 waves, 79,021 rows, one consumer GPU), three defects produced apparent findings: distractors reconstructed the answer, an answer…

- **[AgenticRag-R1: Agentic Reinforcement Learning with Stack Memory for Multi-Step Reasoning, Retrieval and Memorizing](https://arxiv.org/abs/2608.29622)**
  - *{'fullname': 'Xinke Jiang', 'username': ''}, {'fullname': 'Yue Fang', 'username': ''}, {'fullname': 'Zhibang Yang', 'username': ''} et al.*
  - **ICML 2026** · OpenReview · `2026-08-01`
  - Retrieval-Augmented Generation (RAG) improves the factuality of large language models (LLMs), yet existing RAG systems often struggle with complex, multi-step reasoning that requires adaptive retrieval and continuous revision of intermediate contexts. Recent reinforcement learnin…

- **[Fine-grained evaluation framework](https://openreview.net/forum?id=QN99ISIzmA)**
  - **ICML 2026** · OpenReview · `2026-07-23`

- **[A Reproducible Evaluation Framework for PHM with some Opportunities for Stronger Protocol Evaluation](https://openreview.net/forum?id=1IDZQ4LN7q)**
  - **ICML 2026** · OpenReview · `2026-07-11`

- **[Harness Engineering for LLM Agents: A Survey of Harness Component Taxonomy, Evaluation, and Model--Harness Coevolution](https://openreview.net/forum?id=1VJLY0hAFT)**
  - **ICML 2026** · OpenReview · `2026-07-03`
  - As large language model-driven autonomous agents are increasingly deployed in real-world long-horizon, open-environment tasks, foundation models expose systematic capability gaps in context retention, reliable tool invocation, persistent state management, and multi-step execution…

- **[Accept: Valuable process-level evaluation framework for LLM discovery agents](https://openreview.net/forum?id=UlKWRADnxG)**
  - **ICML 2026** · OpenReview · `2026-06-28`

- **[An interesting evaluation framework applied to limited models](https://openreview.net/forum?id=1PCFV26aTG)**
  - **ICML 2026** · OpenReview · `2026-06-27`

- **[Scientific synthesis evaluation with a leakage-mitigating harness](https://openreview.net/forum?id=74goGTT5yg)**
  - **ICML 2026** · OpenReview · `2026-06-26`

- **[Interesting harness benchmark with many domains, but with unclear details](https://openreview.net/forum?id=KbBQlljXj9)**
  - **ICML 2026** · OpenReview · `2026-06-26`

- **[When Are Multimodal Predictions Biologically Supported? A Diagnostic Evaluation Framework](https://openreview.net/forum?id=vIJ0IZjKoN)**
  - **ICML 2026** · OpenReview · `2026-06-26`

- **[Promising evaluation framework, but evidence for harness-selection claims is limited](https://openreview.net/forum?id=yeXtThIaJa)**
  - **ICML 2026** · OpenReview · `2026-06-25`

- **[Review for the paper ClawBenchPro: Benchmarking How Well Agent Harnesses Work](https://openreview.net/forum?id=sYCTp3rsDS)**
  - **ICML 2026** · OpenReview · `2026-06-24`

- **[Evaluation of IDEAFix: Evaluation Framework for Creative Defixation Prompting in LLMs](https://openreview.net/forum?id=TnNXFg3bkD)**
  - **ICML 2026** · OpenReview · `2026-06-24`

- **[A thoughtful and well-validated evaluation framework for motion forecasting, but the interpretation of “reliance” requires caution](https://openreview.net/forum?id=tNsHeDNIhV)**
  - **ICML 2026** · OpenReview · `2026-06-24`

- **[The paper presents a valuable fraud-evaluation benchmark grounded in real U.S. court cases, but its task design, scenario formulation, and LLM-as-judge validation need clearer justification.](https://openreview.net/forum?id=XJV0YOMvw8)**
  - **ICML 2026** · OpenReview · `2026-06-13`

- **[The Scaffold Effect in Coding Agents: Harness Choice as a Hidden Variable in Coding-Agent Evaluation](https://openreview.net/forum?id=1sqKRqsaE9)**
  - *Naman Vats, Oleg Aleksandrovich Golev*
  - **ICML 2026** · OpenReview · `2026-06-10`
  - Public leaderboards for coding agents typically rank systems by model name and pass rate, while the surrounding harness—the scaffold that issues tools, manages context, and decides when to stop—is often under-specified. Model-to-model comparison is valid when the harness is fixed…

- **[Clustering-based Prompt Optimization for LLM Evaluation](https://openreview.net/forum?id=vLGZhWJW3i)**
  - *Jinyoung Kim, Sun Kim, Inho Kang*
  - **ICML 2026** · OpenReview · `2026-06-10`
  - LLM evaluators (``AI judges'') increasingly stand in for human raters in search-quality pipelines, but their agreement with humans is fragile to how the scoring rubric is worded. We study how to optimize that rubric under a fixed budget of expert labels and evaluation calls, comp…

- **[Agentic Evaluation Framework for Option Trading](https://openreview.net/forum?id=OAxCMnrFbJ)**
  - **ICML 2026** · OpenReview · `2026-06-08`

- **[FairCoder: Probing LLM Bias in High-Stakes Decision Making via Coding Tasks](https://openreview.net/forum?id=n7Mk11IVX8)**
  - *Yongkang Du, Jen-tse Huang, Jieyu Zhao et al.*
  - **ICML 2026** · OpenReview · `2026-06-03`
  - Large language models (LLMs) are increasingly used in high-stakes decisions such as hiring and college admissions, making their social bias a critical concern. While LLMs are trained to refuse explicitly biased requests, bias can be leaked implicitly during LLM planning and reaso…

- **[Operational Reframing and Approval-Framed Delegation in Multi-Agent LLM Safety](https://openreview.net/forum?id=7UXZAFMvpZ)**
  - *Lifei Liu, Haoran Yu, Xiaochong Jiang et al.*
  - **ICML 2026** · OpenReview · `2026-05-26`
  - Safety evaluations of multi-agent LLM systems often compare a direct prompt against a planner-executor pipeline and report the difference as a single "pipeline effect." This aggregate hides
  several simultaneous changes: harmful intent may be recast as plausible operational work…

- **[Towards Direct Evaluation of Harness Optimizers via Priority Ranking](https://openreview.net/forum?id=WSQLJ0m6kS)**
  - *Kai Tzu-iunn Ong, Minseok Kang, Dongwook Choi et al.*
  - **ICML 2026** · OpenReview · `2026-05-05`
  - Harness optimization enables automated agent creation by having an optimizer agent iteratively update the harness of target agents. Despite its success, current studies evaluate optimizers solely by observing target agents' performance gains. This indirect end-improvement evaluat…

- **[Toward Trustworthy LLM–GNN Fusion: A Fusion-Aware Evaluation and Reporting Framework](https://openreview.net/forum?id=urfkW0BNuO)**
  - *Zhifei Hu, Alexandra I. Cristea*
  - **ICML 2026** · OpenReview · `2026-05-02`
  - Hybrid LLM–GNN systems are often evaluated primarily through task accuracy, which can obscure whether improvements arise from genuine
cross-modal interaction or from a dominant single modality. We propose a fusion-aware evaluation framework that attributes gains relative to
unimo…

- **[Towards Direct Evaluation of Harness Optimizers via Priority Ranking](https://arxiv.org/abs/2605.22505)**
  - *{'fullname': 'Kai Tzu-iunn Ong', 'username': ''}, {'fullname': 'Minseok Kang', 'username': ''}, {'fullname': 'Dongwook Choi', 'username': ''} et al.*
  - **ICML 2026** · OpenReview · `2026-05-01`
  - Harness optimization enables automated agent creation by having an optimizer agent iteratively update the harness of target agents. Despite its success, current studies evaluate optimizers solely by observing target agents' performance gains. This indirect end-improvement evaluat…

- **[The Tool Illusion: Rethinking Tool Use in Web Agents](https://openreview.net/forum?id=gQwin40zgt)**
  - *Renze Lou, Baolin Peng, Wenlin Yao et al.*
  - **ICML 2026** · OpenReview · `2026-03-14`
  - As web agents rapidly evolve, an increasing body of work has moved beyond conventional atomic browser interactions and explored tool use as a higher-level action paradigm. Although prior studies have shown the promise of tools, their conclusions are often drawn from limited exper…

- **[Conversational Agents: A Framework for Evaluation (CAFE) (Dagstuhl Perspectives Workshop 24352)](https://openreview.net/forum?id=rpLDo1d8oU)**
  - *{'fullname': 'Christine Bauer', 'username': '~Christine_Bauer1'}, {'fullname': 'Li Chen'}, {'fullname': 'Nicola Ferro'} et al.*
  - **ICML 2026** · OpenReview · `2025-12-19`
  - During the workshop, we deeply discussed what CONversational Information ACcess (CONIAC) is and its unique features, proposing a world model abstracting it, and defined the Conversational Agents Framework for Evaluation (CAFE) for the evaluation of CONIAC systems, consisting of s…

- **[Evaluate on lm-evaluation-harness](https://openreview.net/forum?id=DBgYQiFOjb)**
  - **ICML 2026** · OpenReview · `2025-11-29`

- **[Benchmark Profiling: Mechanistic Diagnosis of LLM Benchmarks](https://arxiv.org/abs/2510.01232)**
  - *Dongjun Kim, Gyuho Shim, Yongchan Chun et al.*
  - **ICML 2026** · OpenReview · `2025-10-01`
  - Large Language Models are commonly judged by their scores on standard benchmarks, yet such scores often overstate real capability since they mask the mix of skills a task actually demands. For example, ARC is assumed to test reasoning, while HellaSwag is designed to evaluate comm…

- **[FinTSBridge: A New Evaluation Suite for Real-world Financial Prediction with Advanced Time Series Models](https://openreview.net/forum?id=b3xZoZcW1J)**
  - *Yanlong Wang, Jian Xu, Tiantian Gao et al.*
  - **ICML 2026** · OpenReview · `2025-09-25`
  - Despite the growing attention to time series forecasting in recent years, many studies have proposed various solutions to address the challenges encountered in time series prediction, aiming to improve forecasting performance. However, the strategic interactions inherent in finan…

- **[AU-Harness: An Open-Source Toolkit for Holistic Evaluation of AudioLLMs](https://openreview.net/forum?id=3eoCXVxvbZ)**
  - *Hoang H Nguyen, Sidharth Surapaneni, Akshay Kalkunte Suresh et al.*
  - **ICML 2026** · OpenReview · `2025-09-17`
  - Large Audio Language Models (LALMs) are rapidly advancing, but evaluating them remains challenging due to inefficient toolkits that limit fair comparison and systematic assessment. Current frameworks suffer from three critical issues: slow processing that bottlenecks large-scale…

- **[CTBench: Cryptocurrency Time Series Generation Benchmark](https://openreview.net/forum?id=RzT2sombPD)**
  - *Yihao Ang, Qiang Wang, Qiang Huang et al.*
  - **ICML 2026** · OpenReview · `2025-09-17`
  - Synthetic time series are vital for data augmentation, stress testing, and prototyping in quantitative finance. Yet in cryptocurrency markets, characterized by 24/7 trading, extreme volatility, and rapid regime shifts, existing Time Series Generation (TSG) methods and benchmarks…

- **[Prompt Genotyping: Quantifying the Evaluation Gap Between Synthetic Benchmarks and Real LLM Performance](https://openreview.net/forum?id=WCNAcIKREG)**
  - *Sohum Mehta, Saaketh Bhojanam*
  - **ICML 2026** · OpenReview · `2025-09-05`
  - LLM evaluation relies heavily on synthetic benchmarks, but how well do these predict real-world performance? We introduce Prompt Genotyping, a framework treating prompts as measurable ''genomes'' of 14 linguistic features to predict LLM ''phenotypes'' (performance outcomes). Usin…

- **[The Social Laboratory: A Psychometric Framework for Multi-Agent LLM Evaluation](https://openreview.net/forum?id=5Larp1U1Mq)**
  - *Zarreen Reza*
  - **ICML 2026** · OpenReview · `2025-09-05`
  - As Large Language Models (LLMs) transition from static tools to autonomous agents, traditional evaluation benchmarks that measure performance on downstream tasks are becoming insufficient. These methods fail to capture the emergent social and cognitive dynamics that arise when ag…

- **[RADAR: Mechanistic Pathways for Detecting Data Contamination in LLM Evaluation](https://openreview.net/forum?id=d0di5jC9kb)**
  - *Ashish Kattamuri, Harshwardhan Fartale, Arpita Vats et al.*
  - **ICML 2026** · OpenReview · `2025-09-05`
  - Data contamination poses a significant challenge to reliable LLM evaluation, where models may achieve high performance by memorizing training data rather than demonstrating genuine reasoning capabilities. We introduce RADAR (Recall vs. Reasoning Detection through Activation Repre…

- **[Improving Automated LLM Evaluation by Introducing Personas in LLM Red-Teaming](https://openreview.net/forum?id=Q3zYGHp2hl)**
  - *Wesley Deng, Sunnie S. Y. Kim, Akshita Jha et al.*
  - **ICML 2026** · OpenReview · `2025-09-04`
  - Recent developments in AI safety and Responsible AI research have called for red-teaming methods that can effectively surface potential risks posed by LLMs. Many of these calls have emphasized how the identities and backgrounds of red-teamers can shape their red-teaming strategie…

- **[When Benchmarks Age: Temporal Misalignment through Large Language Model Factuality Evaluation](https://openreview.net/forum?id=WRMjVoJfCY)**
  - *Xunyi Jiang, Dingyi Chang, Xin Xu*
  - **ICML 2026** · OpenReview · `2025-09-04`
  - The rapid evolution of large language models (LLMs) and the real world has outpaced the static nature of widely used evaluation benchmarks, raising concerns about their reliability for evaluating LLM factuality. While substantial works continue to rely on the popular but old benc…

- **[Rethinking MCQ Benchmarks: Mandatory Reasoning Evaluation Reveals Significant Performance Drops in Large Language Models](https://openreview.net/forum?id=U0WNteGf73)**
  - *Yue Zhang, Nhan Nguyen*
  - **ICML 2026** · OpenReview · `2025-09-04`
  - Rigorous evaluation of Large Language Models (LLMs) is critical for their adoption in high-stakes applications, particularly in highly technical domains that require deep expertise and specialized training. The proliferation of LLMs from various providers further underscores the…

- **[Toward Community-Driven Agents for Machine Learning Engineering](https://openreview.net/forum?id=aKChEjaJpZ)**
  - *Sijie Li, Weiwei Sun, Shanda Li et al.*
  - **ICML 2026** · OpenReview · `2025-09-03`
  - Large language model-based machine learning (ML) agents have shown great promise in automating ML research.
However, existing agents typically operate in isolation on a given research problem, without engaging with the broader research community, where human researchers often gai…

- **[Who Routes the Router: Rethinking the Evaluation of LLM Routing Systems](https://openreview.net/forum?id=EEPostHMtF)**
  - *Jiayi Yuan, Yifan Lu, Rixin Liu et al.*
  - **ICML 2026** · OpenReview · `2025-09-03`
  - The growing ecosystem of Large Language Models (LLMs) with diverse capabilities and costs has motivated the need for LLM routing systems that dynamically select the most appropriate model for each query.
Evaluating these routing systems is important yet inherently challenging due…

- **[Data Centric Guard (DC-Guard) - A Framework for Trustworthy LLM Evaluation](https://openreview.net/forum?id=4mqbmnWYAm)**
  - *Vishnu Vardhan Yadoji*
  - **ICML 2026** · OpenReview · `2025-09-03`
  - In the current era, Large Language Models (LLMs) continue to achieve remarkable results yet their evaluation is increasingly undermined by data-centric challenges such as contamination, memorization and benchmark bias which threaten the reliability of reported performance. To add…

- **[Multi-Agent-as-Judge: Aligning LLM-Agent-Based Automated Evaluation with Multi-Dimensional Human Evaluation](https://openreview.net/forum?id=7AetgL7eVL)**
  - *Jiaju Chen, Yuxuan Lu, Xiaojie Wang et al.*
  - **ICML 2026** · OpenReview · `2025-08-31`
  - Nearly all human work is collaborative; thus, the evaluation of real-world NLP applications often requires multiple dimensions that align with diverse human perspectives. As real human evaluator resources are often scarce and costly, the emerging “LLM-as-a-judge” paradigm sheds l…

- **[From Many Voices to One: Statistically Principled Aggregation of LLM Judges](https://openreview.net/forum?id=XdcofpTCyq)**
  - *Jitian Zhao, Changho Shin, Tzu-Heng Huang et al.*
  - **ICML 2026** · OpenReview · `2025-08-29`
  - LLM-as-a-judge---often with multiple judges---is now the standard for scalable model evaluation, yet judge biases and correlations can amplify errors. We cast aggregation as inference in a latent-factor Markov random field that jointly models a latent true-quality variable, inter…

- **[RAFFLES: Reasoning-based Attribution of Faults for LLM Systems](https://openreview.net/forum?id=0oxelK4W6c)**
  - *Chenyang Zhu, Spencer Hong, Jingyu Wu et al.*
  - **ICML 2026** · OpenReview · `2025-08-29`
  - We have reached a critical roadblock in the development and enhancement of long-horizon, multi-component LLM agentic systems: it is incredibly tricky to identify where these systems breakdown and why. Evaluation capabilities that currently exist today (e.g., single pass LLM-as-a-…

- **[H-DDx: A Hierarchical Evaluation Framework for Differential Diagnosis](https://openreview.net/forum?id=gTq3VkpBvN)**
  - *Seungseop Lim, Gibaeg Kim, Hyunkyung Lee et al.*
  - **ICML 2026** · OpenReview · `2025-08-29`
  - An accurate differential diagnosis (DDx) is essential for patient care, shaping therapeutic decisions and influencing outcomes. Recently, Large Language Models (LLMs) have emerged as promising tools to support this process by generating a DDx list from patient narratives. However…

- **[MermaidSeqBench: An Evaluation Benchmark for LLM-to-Mermaid Sequence Diagram Generation](https://openreview.net/forum?id=cGXircO5gy)**
  - *Basel Shbita, Farhan Ahmed, Chad DeLuca*
  - **ICML 2026** · OpenReview · `2025-08-25`
  - Large language models (LLMs) have demonstrated excellent capabilities in generating structured diagrams from natural language descriptions. In particular, they have shown great promise in generating sequence diagrams for software engineering, typically represented in a text-based…

- **[Conversational Agents: A Framework for Evaluation (CAFE)](https://openreview.net/forum?id=s4QQ6uxQcx)**
  - *{'fullname': 'Christine Bauer', 'username': '~Christine_Bauer1'}, {'fullname': 'Li Chen'}, {'fullname': 'Nicola Ferro'} et al.*
  - **ICML 2026** · OpenReview · `2025-03-19`
  - This report documents the program and the outcomes of the Dagstuhl Perspectives Workshop 24352, "Conversational Agents: A Framework for Evaluation (CAFE)", which brought together 22 distinguished researchers and practitioners from 12 countries. In this workshop, a new framework f…

- **[Benchmark Profiling: Mechanistic Diagnosis of LLM Benchmarks](https://openreview.net/forum?id=y4asE42Dmi)**
  - *{'fullname': 'Dongjun Kim', 'username': ''}, {'fullname': 'Gyuho Shim', 'username': '~Gyuho_Shim1'}, {'fullname': 'Yongchan Chun', 'username': '~Yongchan_Chun1'} et al.*
  - **ICML 2026** · OpenReview · `2025-01-01`
  - Large Language Models are commonly judged by their scores on standard benchmarks, yet such scores often overstate real capability since they mask the mix of skills a task actually demands. For example, ARC is assumed to test reasoning, while HellaSwag is designed to evaluate comm…

- **[Evaluation framework for copyright takedowns](https://openreview.net/forum?id=Esv8SwwkjG)**
  - **ICML 2026** · OpenReview · `2024-07-25`

- **[eva: Evaluation framework for pathology foundation models](https://openreview.net/forum?id=FNBQOPj18N)**
  - *kaiko.ai, Ioannis Gatopoulos, Nicolas Känzig et al.*
  - **ICML 2026** · OpenReview · `2024-04-05`
  - In computational pathology, self-supervised learning trained models surpass supervised ones in scale and performance. However, the benchmarking of these models remains a challenge due to the diversity in tasks and evaluation methods. To address this, we introduce eva (available a…

- **[ChEF: A Comprehensive Evaluation Framework for Standardized Assessment of Multimodal Large Language Models](https://openreview.net/forum?id=ClqyY6Bvb7)**
  - *Zhelun Shi, Zhipin Wang, Hongxing Fan et al.*
  - **ICML 2026** · OpenReview · `2023-09-15`
  - Multimodal Large Language Models (MLLMs) have shown impressive abilities in interacting with visual content with myriad potential downstream tasks. However, even though a list of benchmarks has been proposed, the capabilities and limitations of MLLMs are still not comprehensively…


### CVPR

- **[UniM: A Unified Any-to-Any Interleaved Multimodal Benchmark](https://arxiv.org/abs/2603.05075)**
  - *Yan-Ling Li, Ming-Hui Guo, Kai-Wen Zhang et al.*
  - **CVPR 2026** · `2026-03-05`
  - In real-world multimodal applications, systems usually need to comprehend arbitrarily combined and interleaved multimodal inputs from users, while also generating outputs in any interleaved multimedia form. This capability defines the goal of any-to-any interleaved multimodal lea…


### KDD

- **[LiveMedBench: A Contamination-Limited Medical Benchmark for LLMs with Automated Rubric Evaluation](https://doi.org/10.1145/3770855.3817579)**
  - *Zhiling Yan, D. Song, Zhen Fang et al.*
  - **KDD 2026** · `2026-08-08`
  - The deployment of Large Language Models (LLMs) in high-stakes clinical settings demands rigorous and reliable evaluation. However, existing medical benchmarks remain static, suffering from two critical limitations: (1) data contamination, where test sets inadvertently leak into t…


### ACL

- **[Serving π0.5 on One Intel Arc Pro B70: Accuracy, Latency and Moving Scenes](https://arxiv.org/abs/2612.50598v1)**
  - *Marcin Spoczynski, Selvakumar Panneer, Alexander Heinecke*
  - **ACL** · `2026-12-31`
  - Vision-language-action (VLA) policies such as π0.5 are reported on NVIDIA GPUs and evaluated with the world paused during inference. We ask whether one Intel Arc Pro B70 GPU can serve π0.5 at published accuracy in real time, and what limits success on moving scenes. With vla.cpp'…

- **[When Does a Tool-Using Agent Probe Again? A Falsifiable Black-Box Test of Circuit-Breaker Behavior in a Single-Configuration Pilot](https://arxiv.org/abs/2612.48064v1)**
  - *Jiapeng Li*
  - **ACL** · `2026-12-30`
  - When a primary tool fails, engineers often wrap it in a Circuit Breaker: routing traffic to a fallback during cooldown, issuing one half-open probe once recovery is plausible, and restoring or re-opening the service from the probe outcome. Observing an LLM agent execute "back off…


### Other / arXiv

- **[CausalMix: Benchmarking Hybrid Causal Discovery with Language Models](https://arxiv.org/abs/2612.47348)**
  - *Yuen Chen, Hari Sundaram, Han Zhao*
  - 🤗 Featured · `2026-12-29`
  - Classical causal discovery methods infer structure from numerical data. Large language models (LLMs) can also draw on prior knowledge about variables and causal mechanisms. Does combining these sources improve graph recovery? When variable names and samples suggest the same graph…

- **[EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses](https://arxiv.org/abs/2612.48915)**
  - *Yan Zhan, Ziteng Feng, Yuxiang Xie et al.*
  - 🤗 · `2026-12-30`
  - When an agent solves a task after an edit to its harness, would it have succeeded anyway? We independently retest 63 apparent fixes on OfficeQA. In 23 cases, all prior attempts had failed. Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new t…

- **[Physical RSI Gym: An Evaluation Framework for Physical Recursive-Self-Improvement](https://arxiv.org/abs/2612.50975v1)**
  - *Fan Yang, Junsong Wu, Yihui Cai et al.*
  - `2026-12-31`
  - Recent advances in physical recursive self-improvement (RSI) have demonstrated the potential of robot-use agent (RUA) to improve autonomously through physical interaction. However, systematic evaluation remains challenging because existing methods typically rely on their own fram…

- **[What Benchmarks Measure and What They Miss: LLM Evaluation as Technical and Governance Infrastructure](https://arxiv.org/abs/2612.50644v1)**
  - *Hadi Al Khansa, Chaymaa Abbas, Mariette Awad*
  - `2026-12-31`
  - As Large Language Models (LLMs) become more capable and are increasingly used in practical applications, reliable evaluation becomes more important. Benchmarks are the main method used to compare models across commonsense reasoning, knowledge, mathematics, summarization, programm…

- **[Arena-OM: Agent Harness for Ontology Matching Evaluation](https://arxiv.org/abs/2612.50420v1)**
  - *Zhangcheng Qiang*
  - `2026-12-31`
  - Ontology matching (OM) is a key technique for achieving ontology interoperability. While many OM systems have been developed over the years, OM evaluation has become critical. The variety of OM systems, with different programming languages and customised settings, makes it diffic…

- **[Ontology World Models](https://arxiv.org/abs/2612.50332v1)**
  - *Jingyuan Wang, Dayan Pan, Lin William Cong et al.*
  - `2026-12-31`
  - Large language model (LLM) agents are increasingly capable of reasoning, tool use, and multi-step task execution, yet their reliability in external environments remains limited by the lack of an explicit, unified representation of the world in which they operate. Existing approac…

- **[Procedo: Learning Process References from Passing Runs to Evaluate Computer-Use Agents](https://arxiv.org/abs/2612.50281v1)**
  - *Reshabh K Sharma, Gaurav Mittal, Yu Hu*
  - `2026-12-31`
  - Computer-use and web agents act on the user interface of a desktop or a browser through clicks, scrolls, keystrokes, and other native input events. They are evaluated almost entirely by task success through a hand-written predicate over the final state of the environment or an LL…

- **[EvoCost: Cost-Effective Agents via Harness Self-Evolution](https://arxiv.org/abs/2612.50163v1)**
  - *Meihao Fan, Yuxin Zhang, Ju Fan et al.*
  - `2026-12-31`
  - LLM agents can incur substantial inference cost on complex tasks that require long interaction trajectories. Existing cost-saving methods mainly compress accumulated history or control execution stopping, but do not change the behavior that generates unnecessary interactions. We…

- **[FD-ToolBench: Benchmarking Full-Duplex Voice Agents Across Live Tool Calling and Asynchronous Result Delivery](https://arxiv.org/abs/2612.50110v1)**
  - *Yewei Zhou, Xinru Wang, Yihua Teng et al.*
  - `2026-12-31`
  - Recent advances in speech models have enabled full-duplex voice agents to use external tools during ongoing conversations. As the dialogue continues, agents must make real-time decisions throughout the full lifecycle of tool calling and result delivery. However, existing benchmar…

- **[FUABench: Benchmarking LLM Agents for Direct Tokamak Plasma Control](https://arxiv.org/abs/2612.49909v1)**
  - *Yuanpan Zhu, Yushuai Cui, Chao Bai et al.*
  - `2026-12-31`
  - Large language model (LLM)-driven agents have made rapid progress in interactive domains such as computer use and robotic control. In comparison, tokamak plasma control in nuclear fusion represents a far more challenging frontier, where AI methods have already achieved notable ad…

- **[SingGuard-RSI: A Unified Policy-Adaptive Decision Guardrail with Co-Evolving Harness](https://arxiv.org/abs/2612.49854v1)**
  - *Sibo Yi, Yuxiao Xiang, Huili Wang et al.*
  - `2026-12-31`
  - As autonomous agents operate in increasingly complex environments where different safety policies govern their interactions with users and tools, guardrails must use the full interaction history available at each step to identify prohibited actions accurately and in real time. We…

- **[Timetable: Serving LLM Agents with Efficiency Contexts](https://arxiv.org/abs/2612.49771v1)**
  - *Yi Chen, Kaiming Wang, Mengze Tang et al.*
  - `2026-12-31`
  - LLM agents have shifted from short, fixed-tool workflows to long-horizon sessions that synthesize arbitrary actions over large contexts. Between turns, actions leave idle KV caches in GPU memory while other sessions wait. This forces a hard trade-off between prefix hit rate and c…

- **[Reasoning in Motion: A Hypothesis-Evidence-Decision Harness for LLM-Guided Recovery from Driving Disruptions](https://arxiv.org/abs/2612.49521v1)**
  - *Xianyue Peng, Shenyang Chen, Michael Zhang*
  - `2026-12-31`
  - Autonomous vehicles may stall at traffic disruptions such as crashes, work zones, and temporary traffic control. Large language models (LLMs) can interpret these disruptions and propose recovery strategies, but existing LLM agents typically need another model call to re-examine a…

- **[Cryomni: Cryo-EM Foundation Model Using Self-Supervised Learning](https://arxiv.org/abs/2612.49778v1)**
  - *Yi Yang, Yuanyuan Zhang, Peng Sun et al.*
  - `2026-12-31`
  - Cryo-electron microscopy (cryo-EM) density maps provide a common source of three-dimensional structural information for structure detection and automated model building, but most deep learning methods are developed for a specific downstream task or modeling workflow. How well rep…

- **[Goal-Directed Language Generation with Born Machines](https://arxiv.org/abs/2612.50056v1)**
  - *Sihan Wang, Di Luo*
  - `2026-12-31`
  - Controllable language generation, the ability to produce fluent text that satisfies explicit requirements, is a fundamental capability for reliable artificial intelligence. Anticipating these requirements is challenging for autoregressive language models because the space of poss…

- **[More Than Meets the Eye: Measuring Logical Reasoning Beyond a Single Accuracy](https://arxiv.org/abs/2612.50908v1)**
  - *Xingyi Li, MarkX Qian, Yiran Wang et al.*
  - `2026-12-31`
  - An increasing number of large language models (LLMs) have achieved high accuracy on existing logical reasoning benchmarks, demonstrating impressive performance. However, producing the correct answer does not necessarily imply that a model can reliably identify and respond to the…

- **[E-CONAN Framework for Evaluating Textual Generative Models](https://arxiv.org/abs/2612.50213v1)**
  - *Khloud Al Jallad, Nada Ghneim, Ghaida Rebdawi*
  - `2026-12-31`
  - Evaluating large language models (LLMs) remains a significant challenge, as conventional lexical evaluation metrics often fail to capture semantic equivalence and linguistic variations in generated text, while human evaluation remains costly, subjective, and difficult to scale. B…

- **[CAWSA: Learning Robust Token-Probability Aggregation for Long-Form LLM Uncertainty](https://arxiv.org/abs/2612.50922v1)**
  - *Gaia Shen, Lihu Chen, Joe Stacey*
  - `2026-12-31`
  - Robust uncertainty quantification (UQ) for long-form LLM generations remains challenging, as uncertainty signals are spread across many tokens. Unsupervised methods aggregating token probabilities are effective for short-form generations, but degrade on longer outputs, where no f…

- **[CounterGround3D: Probing and Improving 3D LMM Grounding with a Counterfactual Intervention Benchmark](https://arxiv.org/abs/2612.50188v1)**
  - *Quan Liu, Weihao Xuan, Junjue Wang et al.*
  - `2026-12-31`
  - Reliable 3D grounding requires large multimodal models (LMMs) to base their predictions on the visual evidence present in the point cloud. However, existing 3D LMMs tend to be dominated by language priors and dataset-level correlations, while frequently neglecting visual input. W…

- **[Can an Embodied Agent Act Now? AuthActBench: A Diagnostic Benchmark for Authorization-Aware Action under Visual Uncertainty](https://arxiv.org/abs/2612.49213v1)**
  - *Yeseul E. Chang, Woosang Lim, Jaewoo Lee*
  - `2026-12-30`
  - When two identical-looking objects cannot be told apart, the right action depends on the delegation, not on the image. If both may be moved, the agent may act without knowing which is which. If one belongs to someone else, it should not act before it knows. Existing evaluations m…

- **[Harnessing mmWave Language Models to Reason over Long-Horizon Human Behavior](https://arxiv.org/abs/2612.48125v1)**
  - *Duo Zhang, Zhehui Yin, Jianyu Sun et al.*
  - `2026-12-30`
  - Long-term human behavior understanding is essential for healthcare and smart homes. Millimeter-wave (mmWave) language models (mmWave LMs) enable privacy-preserving human understanding, but only over a few seconds. We present mmHarness, a harness that enables small LLM agents to r…

- **[Vibe Trading Agent OS: A Dual-Engine Harness Enabling Traditional Investors to Build Trustworthy and Usable Quantitative Strategies](https://arxiv.org/abs/2612.48039v2)**
  - *Dongnuan Tian, Hongtao Wang, Wenjun Tang et al.*
  - `2026-12-30`
  - The emergence of large language models (LLMs) and AI agents has enabled investors to develop quantitative trading strategies through natural-language interaction, a practice referred to as Vibe Trading. An important challenge is that the uncertainties introduced by LLMs into stra…

- **[Toward Efficient LLM Agents for Emulator-Based Network Experiment Automation](https://arxiv.org/abs/2612.48025v1)**
  - *Chenguang Du, Chang Liu, Lei Zhang et al.*
  - `2026-12-30`
  - Agent-driven scientific experimentation is emerging across domains such as chemistry, biology, and materials, yet each tool class imposes its own execution discipline. Network experimentation requires more than one-shot topology or configuration synthesis: an experimenter must pl…

- **[PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation](https://arxiv.org/abs/2612.47921v1)**
  - *Yizhuo Wu, Bingxuan Li, Huan Zhang*
  - `2026-12-30`
  - Vision-language models (VLMs) have recently shown strong promise for robot control, yet existing approaches rely on slow, coarse text-command generation. In this work, we demonstrate that the frozen VLM already encodes the intended arm trajectory in its hidden states prior to dec…

- **[When Agents Don't Take "No": Curbing Guardrail Evasion while Keeping Utility](https://arxiv.org/abs/2612.47713v1)**
  - *Haitao Su, Xikai Xiong, Zhongwen Li et al.*
  - `2026-12-30`
  - Blocking an unsafe tool call does not necessarily block its harmful effect, as an agent can retry or reroute until subsequent actions produce the same outcome, even without an external attacker or explicit instructions to bypass the guardrail. We call this behavior guardrail evas…

- **[Bypass, Dampen, or Amplify: The Turn-Start Reset for Mechanistic Control of Interrupted Generation](https://arxiv.org/abs/2612.47611v1)**
  - *Miguel Zabaleta, Baihan Lin*
  - `2026-12-30`
  - When generation pauses mid-draft, many chat APIs and agent harnesses close the assistant turn and open a new exchange, yet recent studies pull in opposite directions: closing the turn breaks syntax and continuity on working drafts, whereas staying open leaves models stuck on brok…

- **[Goodhart's Law in Performance Benchmarks: Measuring and Mitigating Software Overoptimization](https://arxiv.org/abs/2612.47603v1)**
  - *Jun Yang, Jack Luo, Wei Zhang et al.*
  - `2026-12-30`
  - Coding agents have shown growing promise for optimizing the performance of real-world software, motivating recent benchmarks that assess this capability through executable workloads. However, these benchmarks typically provide only one or a few visible workloads per task due to t…

- **[Every App Is a Gym? Reward Design for Real-World LLM Applications](https://arxiv.org/abs/2612.49334v1)**
  - *Arbel Haiman, Ido Glanz, Matan Weksler*
  - `2026-12-30`
  - Reinforcement learning (RL) teaches a model a job only as well as its reward describes that job. We argue that deployed LLM applications are a natural starting point for building such rewards, and study the idea on one task: filling a construction equipment schedule, here for val…

- **[Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use](https://arxiv.org/abs/2612.48633v2)**
  - *Zhixiang Wei, Yongxiang Hua, Yunhang Shen et al.*
  - `2026-12-30`
  - We present Youtu-VL-GUI, an open GUI-only computer-use agent that uses a compact model and controls macOS, Windows, and Ubuntu through screenshots, a mouse, and a keyboard alone. Large language models are increasingly asked not only to answer questions but to operate computers, a…

- **[NormGenesis-Harness: What Execution Harnesses Do Multilingual Social-Norm Synthesis, Violation Recovery, and Adaptive Agents Require?](https://arxiv.org/abs/2612.47898v1)**
  - *Minki Hong*
  - `2026-12-30`
  - Generating culturally faithful social-norm dialogues and agents that adapt across changing contexts remains difficult. We study EN-US (American English, United States), ZH-CN (Simplified Chinese, Mainland China), and KO-KR (Korean, South Korea). Building on NormGenesis and NormGe…

- **[WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model](https://arxiv.org/abs/2612.48085v1)**
  - *Guanjie Chen, Runjia Qian, Zile Wang et al.*
  - `2026-12-30`
  - Scaling generalist world action models (WAMs) has outgrown robot teleoperation alone, making public human, handheld, and robotic videos a compelling foundation. Yet weaving them faces moving head versus fixed robot cameras, unstructured narrations and articulated hands versus gri…

- **[P$^{4}$Bench: Proof-Carrying, Publicly Verifiable, and Privacy-Preserving LLM Evaluation via Zero-Knowledge Proofs](https://arxiv.org/abs/2612.47714v1)**
  - *Enhan Zhao, Yuanrui Zhang, Zhang Zhang et al.*
  - `2026-12-30`
  - Public mathematical benchmarks often release reusable solutions that risk data contamination, whereas private benchmarks require trusting a central judge with both answers and scores, creating a dilemma between public auditability and answer protection. To handle this, we introdu…

- **[PhysCache: Training-Free Physics-Aware KV Cache Compression for Spatiotemporal Forecasting](https://arxiv.org/abs/2612.48432v1)**
  - *Keonvin Park, Yeonseok Lee*
  - `2026-12-30`
  - Transformer-based spatiotemporal forecasting models have demonstrated substantial potential for learning complex physical dynamics, yet their deployment remains constrained by the growing memory and computational costs of key-value (KV) caches during long-horizon autoregressive i…

- **[Where Multilingual Rule Portability Fractures: Which Directives Survive Translation and Which Stop Binding?](https://arxiv.org/abs/2612.47707v1)**
  - *Anu Adesina, Aviram Berg, Ayesha Imran et al.*
  - `2026-12-30`
  - Multilingual rule following is often treated as a resource problem: as language-resource availability falls, rules are expected to weaken broadly. We show that this account is incomplete. We evaluate matched directives across ten languages spanning public NLP-resource availabilit…

- **[Beyond Training Depth in Small Looped Transformers: When Gating Helps and When Solutions Drift](https://arxiv.org/abs/2612.49438v1)**
  - *Luyuan Li*
  - `2026-12-30`
  - Weight-tied looped Transformers can solve a constraint problem at an intermediate step and later overwrite that solution. We study this trade-off on Sudoku, spanning-tree mazes, and unique-solution 3-SAT by separating fixed-round accuracy, post-solve retention, and verifier-halte…

- **[Self-improving AI successfully performs spine interventions](https://arxiv.org/abs/2612.46970v1)**
  - *Blanca Inigo, Michelle Song, Zeli Ma et al.*
  - `2026-12-29`
  - A growing shortage of specialized providers limits patient access to timely interventional treatment. Autonomous surgical systems offer a solution by letting a single provider simultaneously treat multiple patients. A fundamental barrier to autonomy is that contemporary artificia…

- **[Tell Only What You Know: An Empirical Study of How Coding-Agent Harnesses Report Interrupted Tool Calls](https://arxiv.org/abs/2612.46686v1)**
  - *Shuyang Xie, Shuxiao Xie, Dezhi Ran et al.*
  - `2026-12-29`
  - Coding agents run tool calls with side effects: deploying services, calling paid APIs, or sending email. When a stop, crash, or timeout interrupts a call, the resumed model initially sees only what the execution harness recorded. Because an interrupted call may finish or keep run…

- **[Agentic IoT Benchmarking Through End-to-End Evaluation of Small-Large Model Collaboration](https://arxiv.org/abs/2612.46468v1)**
  - *Muzammil Behzad*
  - `2026-12-29`
  - AI agents on Internet of Things (IoT) devices increasingly pair an always-on small language model (SLM) with on-demand large language models (LLMs) at the edge or in the cloud. Evaluating these agents requires more than model accuracy because their practical value depends on task…

- **[Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation](https://arxiv.org/abs/2612.46346v1)**
  - *Kofoworola David-Okesola*
  - `2026-12-29`
  - Agents that act through external tools draft replies from tool results, and a reply can state something the result does not support. Decision models, which return a probability for a typed question instead of generating text, can validate every such reply at a fraction of the cos…

- **[Bounded Observation and Evidence-Strength Matching in Automated Web Testing](https://arxiv.org/abs/2612.46261v1)**
  - *Cheng Li, Jiexiong Liu, Yixuan Chen et al.*
  - `2026-12-29`
  - Automated web testing is increasingly delegated to tool-using agents, yet the conclusions produced by existing harnesses are routinely stronger than the evidence that supports them. An action that returns successfully, a page that changes in any way, or an endpoint that answers w…

- **[Cadence: bounded two-tempo recursive self-improvement in language-model agents](https://arxiv.org/abs/2612.46053v1)**
  - *Feifan Wang*
  - `2026-12-29`
  - Recursive self-improvement in a language-model agent needs an explicit rule for what the agent may rewrite and which test may accept the rewrite. We introduce Cadence, a two-tempo architecture for this bounded form of recursive self-improvement. A frozen language model acts throu…

- **[PATH: Policy Learning for Audio-Grounded Tool Use in Hop-Aware Agentic Retrieval-Augmented Spoken Question Answering](https://arxiv.org/abs/2612.46021v1)**
  - *Yuwen Wang, Tian-hao Zhang, Ziyang Jiang et al.*
  - `2026-12-29`
  - Existing spoken question answering (SQA) benchmarks are largely closed-book, with answers available from speech alone. Yet real-world questions often require external and potentially time-varying knowledge. To answer such questions, a Large Audio-Language Model (LALM) must identi…

- **[Domain-Specific Attacks are Necessary for Measuring Agent Robustness](https://arxiv.org/abs/2612.45896v1)**
  - *Eman Maali, Matthew Wicker*
  - `2026-12-29`
  - Agent capabilities are benchmarked across diverse tasks and harnesses for a holistic evaluation, yet agent robustness is still largely evaluated using general-purpose harmful-query benchmarks. Further, adversarial attacks are developed and optimized against these general-purpose…

- **[LLMs Propose, Data Decide: Separating Language-Guided Proposal from Data-Grounded Verification in Equation Discovery](https://arxiv.org/abs/2612.46862v1)**
  - *Debang Zhang, Haoyang Yu, Hanyuhe Zhang et al.*
  - `2026-12-29`
  - Large language models (LLMs) are increasingly used in symbolic regression to propose equations from scientific text and observations. Nevertheless, proposing and fitting candidates is only half the task: a system must also decide when the data justify accepting an equation and en…

- **[Screening tables as supervision: a contemporary reaction benchmark and data-efficient condition recommendation](https://arxiv.org/abs/2612.45937v1)**
  - *Lingli Ge, Fangyuan Li, Wei Liu et al.*
  - `2026-12-29`
  - Organic chemistry is inherently a comparative science: reactivity is understood less from single outcomes than from how alternatives perform under a shared context. Screening tables preserve this structure by fixing a reaction while measuring competing conditions, including zero-…

- **[BAAI REAL: A Unified Evaluation Framework for Physical AI in Real-World Applications](https://arxiv.org/abs/2612.46224v1)**
  - *Dahui Gao, Kewei Shi, Meishan Guo et al.*
  - `2026-12-29`
  - High task success rates alone do not guarantee that Physical AI systems are ready for real-world deployment. Practical applications also demand high-quality task execution, efficiency, cost-effectiveness, safety, stability, and continual learning. We introduce REAL (Real-World Ph…

- **[DyBenchEval: A Comprehensive Evaluation Suite for Measuring LLM-as-Dynamic-Benchmarker](https://arxiv.org/abs/2612.47046v1)**
  - *Pei Ke, Jingye Wang, Maolin Sun et al.*
  - `2026-12-29`
  - Dynamic benchmarking is an essential research direction in the evaluation of large language models (LLMs) to avoid data contamination. Although existing works have proposed LLM-based methods for dynamic benchmarking, a unified paradigm for performance comparison among different L…


## Finance  (172)

### ICML

- **[CryptoAgents: A Regime-Aware Multi-agent Trading Framework with Adaptive Debate for Cryptocurrency-Oriented Markets](https://openreview.net/forum?id=qM1hN5bOsp)**
  - *{'fullname': 'Van Quyen Nguyen', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Van%20Quyen%20Nguyen'}, {'fullname': 'Ngoc Bich Do', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Ngoc%20Bich%20Do'}, {'fullname': 'Minh Khoi Pham', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Minh%20Khoi%20Pham'} et al.*
  - **ICML 2026** · OpenReview · `2026-11-19`
  - Existing LLM-based multi-agent trading systems have demonstrated strong performance in equity markets but are not designed to address the unique characteristics of cryptocurrency markets, including frequent regime shifts, strong sentiment-driven dynamics, and continuous 24/7 trad…

- **[Fraud detection at eBay](https://openreview.net/forum?id=3jphONqRsF)**
  - *Hang Yin*
  - **ICML 2026** · OpenReview · `2026-10-30`
  - Fraud detection is a key research topic for e-commerce, addressing challenges like dynamic heterogeneity and interlinked fraudulent patterns. Existing efforts include rule-based and machine learning systems, but graph-based approaches are increasingly critical. This paper present…

- **[Hybrid Financial Analysis Agent with RAG and Text Mining](https://openreview.net/forum?id=jGe6fFmsDg)**
  - *{'fullname': 'Bingzhang Wang', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Bingzhang%20Wang'}, {'fullname': 'Keyi Zhang', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Keyi%20Zhang'}, {'fullname': 'Tianhao Du', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Tianhao%20Du'} et al.*
  - **ICML 2026** · OpenReview · `2026-10-28`
  - This paper presents a hybrid financial analysis agent that integrates retrieval-augmented generation, financial text mining, live market-data access, and a news sentiment classifier within a LangGraph-based orchestration framework. The system is designed to reduce information ove…

- **[ARTE: Agentic Refinement through Trade Execution for High-Frequency Trading Strategy Discovery](https://openreview.net/forum?id=VisvXioWmG)**
  - **ICML 2026** · OpenReview · `2026-10-12`
  - Existing LLM-based trading strategy development primarily uses aggregated price and volume data, which omit within-interval event order and displayed order book changes. Tick-level trade and quote observations preserve this information, but their scale makes the full history impr…

- **[TradingArena: A Market-Making Benchmark for Ranking, Diagnosing, and Steering LLM Behavior](https://openreview.net/forum?id=6VObvVwaGZ)**
  - **ICML 2026** · OpenReview · `2026-09-19`
  - As large language models are increasingly deployed as agents, evaluation should capture both task performance and interactive behavior. Few benchmarks jointly measure performance and behavior under controlled changes to an agent’s information, action space, and inference. We intr…

- **[ParaFusionBench: A Unified Benchmark for Cross-Paradigm Fusion in Factor Mining and Trading Decision-Making](https://openreview.net/forum?id=nqb5xH3QuC)**
  - *{'username': '~Xiaozhao_Zeng1', 'fullname': 'Xiaozhao Zeng', 'institutions': [{'name': 'The Hong Kong University of Science and Technology (Guangzhou)', 'domain': 'hkust-gz.edu.cn', 'country': 'CN'}]}, {'username': '~Fan_Liu5', 'fullname': 'Fan Liu', 'institutions': [{'name': 'AI Thrust, Hong Kong University of Science and Technology (Guangzhou)', 'domain': 'ust.hk', 'country': 'CN'}]}, {'username': '~Yang_Ni4', 'fullname': 'Yang Ni', 'institutions': [{'name': 'The Hong Kong University of Science and Technology', 'domain': 'connect.hkust-gz.edu.cn', 'country': 'CN'}]} et al.*
  - **ICML 2026** · OpenReview · `2026-09-18`
  - Quantitative investment research has evolved from conventional models to large language models (LLMs) and multi-agent collaboration, forming two primary research trajectories: factor mining and trading decision-making. Their intersection yields four paradigms: Conventional Factor…

- **[Many Preferences, Few Policies: Compact Portfolios for Multi-Objective LLM Alignment](https://openreview.net/forum?id=byWrQmX9t4)**
  - **ICML 2026** · OpenReview · `2026-09-17`
  - Aligning large language models (LLMs) requires balancing competing objectives such as helpfulness, harmlessness, and conciseness. The appropriate balance varies across users and applications, yet training, evaluating, and deploying many policies across different reward weights is…

- **[FinancialAuditBench: Benchmark Construction under Differential Privacy Using Real-World Priors](https://openreview.net/forum?id=RKKGxm7O4L)**
  - **ICML 2026** · OpenReview · `2026-09-16`
  - As AI agents are becoming widely adopted in the financial services industry, careful measurement is essential to understand where they can be reliably deployed and where oversight and professional review remain necessary. Such measurement, however, is constrained by limited acces…

- **[PortfolioRouter: Consequence-Aware Multi-Task Routing for Portfolio Agents](https://openreview.net/forum?id=My6dyV7ecS)**
  - **ICML 2026** · OpenReview · `2026-09-14`
  - Portfolio agents can recommend materially different allocations for the same trading date, but standard best-expert classification does not weight errors by their financial cost. The cost of a routing error depends on the return forgone by choosing one proposal over another. We i…

- **[Multi-Identity Transaction Graph Pretraining for Fraud Detection](https://openreview.net/forum?id=1edqcNjZ3J)**
  - **ICML 2026** · OpenReview · `2026-09-07`
  - Real-world payment risk modeling is constrained by scarce fraud labels and fragmented behavioral context across multiple payment identities. A physical transaction may appear simultaneously in multiple behavioral histories defined by different identities, while each identity indu…

- **[Stacking RNNs and LSTMs for Fraud Detection in Cryptocurrency Blockchain Transactions](https://openreview.net/forum?id=Ukalf1pGgk)**
  - *{'username': '~Olufunso_Dayo_Alowolodu1', 'fullname': 'Olufunso Dayo Alowolodu', 'institutions': [{'name': 'The Federal University of Technology, Akure (FUTA)', 'domain': 'futa.edu.ng', 'country': 'NG'}]}*
  - **ICML 2026** · OpenReview · `2026-08-20`
  - Introduction
Cryptocurrency blockchains enable secure, decentralized financial transactions, but their pseudonymous, decentralized structure also makes them attractive for fraud such as money laundering, Ponzi schemes, and phishing, which makes it difficult for conventional intru…

- **[A comprehensive and fine-grained financial benchmark with solid evaluations, pending minor literature context and formatting fixes](https://openreview.net/forum?id=GC69PoHRlm)**
  - **ICML 2026** · OpenReview · `2026-06-26`

- **[Evaluation of IDEAFix: Evaluation Framework for Creative Defixation Prompting in LLMs](https://openreview.net/forum?id=TnNXFg3bkD)**
  - **ICML 2026** · OpenReview · `2026-06-24`

- **[A Valuable Financial Multimodal Benchmark with Multi-Turn and Agent Evaluation, but Some Validation Concerns Remain](https://openreview.net/forum?id=A2u2L7lj5h)**
  - **ICML 2026** · OpenReview · `2026-06-12`

- **[A Fraud-Detection-Inspired Framework for LLM Agents Security](https://openreview.net/forum?id=uUipgSY8Sh)**
  - *Sheldon Yu, Yingcheng Sun, Hanqing Guo et al.*
  - **ICML 2026** · OpenReview · `2026-06-12`
  - Large Language Model (LLM) agents demonstrate strong capabilities in autonomous task execution, tool use, and multi-step reasoning. However, their increasing autonomy also introduces a new attack surface: adversarial interactions can manipulate agent behavior through direct promp…

- **[Agentic Evaluation Framework for Option Trading](https://openreview.net/forum?id=OAxCMnrFbJ)**
  - **ICML 2026** · OpenReview · `2026-06-08`

- **[FairCoder: Probing LLM Bias in High-Stakes Decision Making via Coding Tasks](https://openreview.net/forum?id=n7Mk11IVX8)**
  - *Yongkang Du, Jen-tse Huang, Jieyu Zhao et al.*
  - **ICML 2026** · OpenReview · `2026-06-03`
  - Large language models (LLMs) are increasingly used in high-stakes decisions such as hiring and college admissions, making their social bias a critical concern. While LLMs are trained to refuse explicitly biased requests, bias can be leaked implicitly during LLM planning and reaso…

- **[A multi-agent system for financial retrieval](https://openreview.net/forum?id=X86jxEIVtX)**
  - **ICML 2026** · OpenReview · `2026-02-11`

- **[CAFE-RL: Counterfactual Augmented Reinforcement Learning for Mechanism-Aware Onboarding Fraud Detection in E-Commerce](https://openreview.net/forum?id=31rXKDS7o8)**
  - *Linfeng Cao, Hang Yin, Yang Zhao et al.*
  - **ICML 2026** · OpenReview · `2026-02-03`
  - Buyer Onboarding Fraud Detection (BOFD), defined as fraud detection at the early stages of user registration and first-transaction screening, is a strategic decision-making problem that defines a platform intervention mechanism and shapes user participation, adversarial behavior,…

- **[Retriever Portfolios: A Principled Approach to Adaptive RAG](https://openreview.net/forum?id=NyGHaciFrK)**
  - *Miltiadis Stouras, Vincent Cohen-Addad, Silvio Lattanzi et al.*
  - **ICML 2026** · OpenReview · `2026-01-23`
  - Retrieval-augmented generation (RAG) systems typically rely on a single
retriever and a single set of hyperparameters, despite facing highly
heterogeneous queries that range from simple factoid questions to complex
multi-hop reasoning. We propose a method that automatically selec…

- **[Conversational Agents: A Framework for Evaluation (CAFE) (Dagstuhl Perspectives Workshop 24352)](https://openreview.net/forum?id=rpLDo1d8oU)**
  - *{'fullname': 'Christine Bauer', 'username': '~Christine_Bauer1'}, {'fullname': 'Li Chen'}, {'fullname': 'Nicola Ferro'} et al.*
  - **ICML 2026** · OpenReview · `2025-12-19`
  - During the workshop, we deeply discussed what CONversational Information ACcess (CONIAC) is and its unique features, proposing a world model abstracting it, and defined the Conversational Agents Framework for Evaluation (CAFE) for the evaluation of CONIAC systems, consisting of s…

- **[RAPTOR: Reasoned Agentic Portfolio Trading with Orchestrated Rebalancing](https://openreview.net/forum?id=ziuTkKhgT0)**
  - *Blake Almon, Matthew Caliboso, Alex Kim et al.*
  - **ICML 2026** · OpenReview · `2025-10-28`
  - We propose an institutional-style, multi-agent architecture for equity portfolio construction that couples a schema-constrained blackboard with structured debate and a Black-Litterman optimizer, enabling diversified, risk-aware allocations. The system is scalable, modular, and in…

- **[FinTSBridge: A New Evaluation Suite for Real-world Financial Prediction with Advanced Time Series Models](https://openreview.net/forum?id=b3xZoZcW1J)**
  - *Yanlong Wang, Jian Xu, Tiantian Gao et al.*
  - **ICML 2026** · OpenReview · `2025-09-25`
  - Despite the growing attention to time series forecasting in recent years, many studies have proposed various solutions to address the challenges encountered in time series prediction, aiming to improve forecasting performance. However, the strategic interactions inherent in finan…

- **[CTBench: Cryptocurrency Time Series Generation Benchmark](https://openreview.net/forum?id=RzT2sombPD)**
  - *Yihao Ang, Qiang Wang, Qiang Huang et al.*
  - **ICML 2026** · OpenReview · `2025-09-17`
  - Synthetic time series are vital for data augmentation, stress testing, and prototyping in quantitative finance. Yet in cryptocurrency markets, characterized by 24/7 trading, extreme volatility, and rapid regime shifts, existing Time Series Generation (TSG) methods and benchmarks…

- **[QuantAgent: Price-Driven Multi-Agent LLMs for High-Frequency Trading](https://openreview.net/forum?id=fdKmhFYcQv)**
  - *Fei Xiong, Xiang Zhang, Aosong Feng et al.*
  - **ICML 2026** · OpenReview · `2025-09-08`
  - Recent advances in Large Language Models (LLMs) have shown remarkable capabilities in financial reasoning and market understanding. Multi-agent LLM frameworks such as TradingAgent and FINMEM augment these models to long-horizon investment tasks by leveraging fundamental and senti…

- **[Spatio-Temporal Directed Graph Learning for Account Takeover Fraud Detection](https://openreview.net/forum?id=Yx89Ibpym7)**
  - *Mohsen Nayebi Kerdabadi, William A. Byron, xin sun et al.*
  - **ICML 2026** · OpenReview · `2025-09-07`
  - Account Takeover (ATO) fraud poses a significant challenge in consumer banking, requiring high recall under strict latency while minimizing friction for legitimate users. Production systems typically rely on tabular gradient-boosted decision trees (e.g., XGBoost) that score sessi…

- **[Generation-Time vs. Post-hoc Citation: A Holistic Evaluation of LLM Attribution](https://openreview.net/forum?id=iQyfHmqRJR)**
  - *Yash Saxena, Raviteja Bommireddy, Ankur Padia et al.*
  - **ICML 2026** · OpenReview · `2025-09-05`
  - Trustworthy Large Language Models (LLMs) must cite human-verifiable sources in high-stakes domains such as healthcare, law, academia, and finance, where even small errors can have severe consequences. Practitioners and researchers face a choice: let models generate citations duri…

- **[A Protocol-Driven Platform for Agent-Agnostic Evaluation of LLM Agents](https://openreview.net/forum?id=G9YKfCddN3)**
  - *Cong Minh Tran, Issam Falih, Hatim CHAHDI et al.*
  - **ICML 2026** · OpenReview · `2025-09-05`
  - The fast growth of LLM-based agents has outpaced efforts to build solid evaluation standards, causing mismatched formats and idiosyncratic reporting that often makes fair comparisons challenging. To tackle this, we created a platform around a protocol-based setup that keeps evalu…

- **[Who Routes the Router: Rethinking the Evaluation of LLM Routing Systems](https://openreview.net/forum?id=EEPostHMtF)**
  - *Jiayi Yuan, Yifan Lu, Rixin Liu et al.*
  - **ICML 2026** · OpenReview · `2025-09-03`
  - The growing ecosystem of Large Language Models (LLMs) with diverse capabilities and costs has motivated the need for LLM routing systems that dynamically select the most appropriate model for each query.
Evaluating these routing systems is important yet inherently challenging due…

- **[Healthcare Insurance Fraud Detection via Continual Fiedler Vector Graph Model](https://openreview.net/forum?id=ZWDvIKMkMG)**
  - *Yehan Zhang, Huaidong Zhang, Xuandi Luo et al.*
  - **ICML 2026** · OpenReview · `2025-09-02`
  - Healthcare insurance fraud detection presents unique machine learning challenges: labeled data are scarce due to delayed verification processes, and fraudulent behaviors evolve rapidly, often manifesting in complex, graph-structured interactions. Existing methods struggle in such…

- **[The Automated but Risky Game: Modeling Agent-to-Agent Negotiations and Transactions in Consumer Markets](https://openreview.net/forum?id=XZpIu68yW6)**
  - *Shenzhe Zhu, Jiao Sun, Yi Nian et al.*
  - **ICML 2026** · OpenReview · `2025-09-01`
  - AI agents are increasingly used in consumer-facing applications to assist with tasks such as product search, negotiation, and transaction execution. In this paper, we investigate a future setting where both consumers and merchants authorize AI agents to automate the negotiations…

- **[From Many Voices to One: Statistically Principled Aggregation of LLM Judges](https://openreview.net/forum?id=XdcofpTCyq)**
  - *Jitian Zhao, Changho Shin, Tzu-Heng Huang et al.*
  - **ICML 2026** · OpenReview · `2025-08-29`
  - LLM-as-a-judge---often with multiple judges---is now the standard for scalable model evaluation, yet judge biases and correlations can amplify errors. We cast aggregation as inference in a latent-factor Markov random field that jointly models a latent true-quality variable, inter…

- **[TradingGroup: A Multi-Agent Trading System with Self-Reflection and Data-Synthesis](https://arxiv.org/abs/2508.17565)**
  - *Feng Tian, Flora D. Salim, Hao Xue*
  - **ICML 2026** · OpenReview · `2025-08-01`
  - Recent advancements in large language models (LLMs) have enabled powerful agent-based applications in finance, particularly for sentiment analysis, financial report comprehension, and stock forecasting. However, existing systems often lack inter-agent coordination, structured sel…

- **[Financial Fraud Detection with Entropy Computing](https://openreview.net/forum?id=gRnaP5Mw4k)**
  - *Babak Emami, Wesley Dyk, David Haycraft et al.*
  - **ICML 2026** · OpenReview · `2025-07-16`
  - We introduce CVQBoost, a novel classification algorithm
that leverages early hardware implementing Quantum Computing Inc’s
Entropy Quantum Computing (EQC) paradigm, Dirac-3. We apply CVQ-
Boost to a fraud detection test case and benchmark its performance
against XGBoost, a widely…

- **[Search Algorithm Portfolios with Multithreaded Components](https://openreview.net/forum?id=VSMc1rHKLk)**
  - *Takumi Shimoda, Alex S. Fukunaga*
  - **ICML 2026** · OpenReview · `2025-07-12`
  - One successful approach to parallel satisficing search is a search algorithm portfolio, where each processor executes an independent search process. Portfolios are competitive with parallel search algorithms where threads use shared Open/Closed lists. We investigate the scalabili…

- **[Knowledge-Grounded Detection of Cryptocurrency Scams with Retrieval-Augmented LMs](https://openreview.net/forum?id=qDDuQGypqM)**
  - *Zichao Li*
  - **ICML 2026** · OpenReview · `2025-06-06`
  - This paper presents a knowledge-grounded framework for cryptocurrency scam detection using retrieval-augmented language models. We address three key limitations of existing approaches: static knowledge bases, unreliable LM outputs, and fixed classification thresholds. Our method…

- **[Trading-off Reward Maximization and Stability in Sequential Decision Making](https://openreview.net/forum?id=5FSTwSgQQz)**
  - *Federico Corso, Marco Mussi, Alberto Maria Metelli*
  - **ICML 2026** · OpenReview · `2025-06-04`
  - Reinforcement Learning (RL) focuses on learning policies that maximize the expected reward. This simple objective has enabled the success of RL in a wide range of scenarios. However, as emphasized by control-theoretic methods, stability is also a desired property when dealing wit…

- **[Multilingual Financial Word Embeddings for Arabic, English and French](https://openreview.net/forum?id=s3BXlQQ2IK)**
  - *{'fullname': 'Nadhem Zmandar', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Nadhem%20Zmandar'}, {'fullname': 'Mahmoud El-Haj', 'username': '~Mo_El-Haj1'}, {'fullname': 'Paul Rayson', 'username': 'https://orcid.org/0000-0002-1257-2191'}*
  - **ICML 2026** · OpenReview · `2025-05-09`
  - Natural Language Processing is increasingly being applied to analyse the text of many different types of financial documents. For many tasks, it has been shown that standard language models and tools need to be adapted to the financial domain in order to properly represent domain…

- **[Risk and return prediction for pricing portfolios of non-performing consumer credit](https://openreview.net/forum?id=nrKd35xs6S)**
  - *WANG Siyi, Xing YAN, Bangqi Zheng et al.*
  - **ICML 2026** · OpenReview · `2025-02-26`
  - We design a system for risk-analyzing and pricing portfolios of non-performing consumer credit loans. The rapid development of credit lending business for consumers heightens the need for trading portfolios formed by overdue loans as a manner of risk transferring. However, the pr…

- **[agenticMSA: Agentic Multimodal Sentiment Analysis with Task-Specific and Large Language Model Collaboration](https://openreview.net/forum?id=ATwJ8MWnth)**
  - **ICML 2026** · OpenReview · `2025-02-10`
  - Multimodal Sentiment Analysis (MSA) faces challenges due to inconsistencies between modalities, such as conflicting sentiment cues from visual, audio, and text data. These modality conflicts make it difficult for previous task-specific samll-scale models to accurately predict sen…

- **[Financial Fraud Detection using Jump-Attentive Graph Neural Networks](https://openreview.net/forum?id=9w3R5lfhZB)**
  - *Prashank Kadam*
  - **ICML 2026** · OpenReview · `2025-02-07`
  - As the availability of financial services online continues to grow, the incidence of fraud has surged correspondingly. Fraudsters continually seek new and innovative ways
to circumvent the detection algorithms in place. Traditionally,
fraud detection relied on rule-based methods,…

- **[Performant LLM Agentic Framework for Conversational AI](https://openreview.net/forum?id=JDXB6nvH9x)**
  - *Alex Casella, Wayne Wang*
  - **ICML 2026** · OpenReview · `2025-01-22`
  - The rise of Agentic applications and automation in the Voice AI industry has led to an increased reliance on Large Language Models (LLMs) to navigate graph-based logic workflows composed of nodes and edges. However, existing methods face challenges such as alignment errors in com…

- **[Trading Confidence: Comprehensive Uncertainty Estimation in Algorithmic Trading](https://openreview.net/forum?id=IWDsycHMSP)**
  - *Lin Li, Li Rong Wang, Hsuan Fu et al.*
  - **ICML 2026** · OpenReview · `2025-01-01`
  - Description Reinforcement Learning (RL) has emerged as a powerful approach in financial trading, enabling agents to learn optimal strategies through direct market interaction. However, financial markets are highly uncertain, with price fluctuations driven by stochastic volatility…

- **[Cryptocurrency Transaction Anomaly Detection Based on Semi-supervised Learning and Graph Neural Network](https://openreview.net/forum?id=nTfpRWhmNx)**
  - *{'fullname': 'Renguang Chen', 'username': ''}, {'fullname': 'Lei Zeng', 'username': ''}, {'fullname': 'Huiqing Wang', 'username': ''} et al.*
  - **ICML 2026** · OpenReview · `2025-01-01`
  - The rapid expansion of the cryptocurrency market has led to soaring transaction volumes and heightened transaction-related risks, necessitating robust data-driven security analysis to measure and mitigate emerging threats. Detecting abnormal activities such as fraud, money launde…

- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://openreview.net/forum?id=4QPrXwMQt1)**
  - *Yijia Xiao, Edward Sun, Di Luo et al.*
  - **ICML 2026** · OpenReview · `2024-12-02`
  - Significant progress has been made in automated problem-solving using societies of agents powered by large language models (LLMs). In finance, efforts have largely focused on single-agent systems handling specific tasks or multi-agent frameworks independently gathering data. Howe…

- **[The Poorest Man in Babylon: A Longitudinal Study of Cryptocurrency Investment Scams](https://openreview.net/forum?id=P0x8J5gCPP)**
  - *Muhammad Muzammil, Abisheka Pitumpe, Xigao Li et al.*
  - **ICML 2026** · OpenReview · `2024-10-06`
  - Governments and regulatory bodies have recognized investment scams as the most prevalent forms of cryptocurrency fraud. These scams typically use professional-looking websites to lure unsuspecting victims with promises of unrealistically high returns. In this paper, we introduce…

- **[DiT-LSTM-SVAR Model For Portfolios](https://openreview.net/forum?id=MeOi6u9E23)**
  - *Yuxing Yuan, Ziwei Wang, Zhenyuan Huang et al.*
  - **ICML 2026** · OpenReview · `2024-09-26`
  - This paper proposes a novel combined model named DiT-LSTM-SVAR, which successfully integrates time series and the Efficient Markets Hypothesis. This is the first to combine the microstructure of financial markets with deep learning networks to improve the performance of portfolio…

- **[A Fully Analog Pipeline for Portfolio Optimization](https://openreview.net/forum?id=mtkbTUVaV1)**
  - *James S. Cummins, Natalia Berloff*
  - **ICML 2026** · OpenReview · `2024-09-11`
  - Portfolio optimization is a ubiquitous problem in financial mathematics that relies on accurate estimates of covariance matrices for asset returns. However, estimates of pairwise covariance are notoriously poor and calculating time-sensitive optimal portfolios is energy-intensive…

- **[Financial Sentiment Analysis: Techniques and Applications](https://openreview.net/forum?id=CFNmRsC7hs)**
  - *Kelvin Du, Frank Xing, Rui Mao et al.*
  - **ICML 2026** · OpenReview · `2024-09-01`
  - Financial Sentiment Analysis (FSA) is an important domain application of sentiment analysis that has gained increasing attention in the past decade. FSA research falls into two main streams. The first stream focuses on defining tasks and developing techniques for FSA, and its mai…

- **[A Portfolio’s Common Causal Conditional Risk-Neutral PDE](https://openreview.net/forum?id=oHgvpDTOve)**
  - *{'fullname': 'Alejandro Rodriguez Dominguez', 'username': '~Alejandro_Rodriguez_Dominguez1'}*
  - **ICML 2026** · OpenReview · `2024-08-01`
  - Portfolio’s optimal drivers for diversification are common causes of the constituents’ correlations. A closed-form formula for the conditional probability of the portfolio given its optimal common drivers is presented, with each pair constituent-common driver joint distribution m…

- **[Clustering-Augmented Fraud Detection on Graphs Using Label-Aware Feature Aggregation](https://openreview.net/forum?id=sosXTwotGd)**
  - *Shixiong Jing, Lingwei Chen, Dinghao Wu*
  - **ICML 2026** · OpenReview · `2024-07-04`
  - Fraud detection has emerged as a pivotal process in different fields (e.g., e-commerce, social networks). Since interactions among entities provide valuable insights into fraudulent activities, such behaviors can be naturally represented as graphs, where graph neural networks (GN…

- **[Cryptocurrency Prices Forecast Using GNNs](https://openreview.net/forum?id=vbdU3t6Nkp)**
  - *Ly Hai Nguyen, Edwin Onyango, Chahak Goyal et al.*
  - **ICML 2026** · OpenReview · `2024-03-31`
  - Cryptocurrencies have become an extremely popular and volatile market, delivering massive returns (as well as losses) to investors. Cryptocurrency returns prediction remains an open and extremely challenging forecasting task. Using the time series of historical prices as training…

- **[FinMem: A Performance-Enhanced LLM Trading Agent with Layered Memory and Character Design](https://openreview.net/forum?id=sstfVOwbiG)**
  - *Haohang Li, Yangyang Yu, Zhi Chen et al.*
  - **ICML 2026** · OpenReview · `2024-02-03`
  - Recent advancements in Large Language Models (LLMs) have exhibited notable efficacy in natural language processing (NLP) tasks across diverse domains. Their prowess in integrating extensive knowledge has fueled interest in developing LLM-based autonomous agents. Furthermore, in t…

- **[Financial Networks and Other Adventures in Graph Learning](https://openreview.net/forum?id=DCOnX2Zv6i)**
  - *Béni Egressy*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - This thesis investigates graph problems from both a machine learning and a theoretical perspective. In particular, it explores financial applications, focusing on fraud detection, central bank bailouts, and lending. The thesis is split into two main parts, broadly corresponding t…

- **[Financial Risk Assessment via Long-term Payment Behavior Sequence Folding](https://arxiv.org/abs/2411.15056)**
  - *Yiran Qiao, Yateng Tang, Xiang Ao et al.*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - Online inclusive financial services encounter significant financial risks due to their expansive user base and low default costs. By real-world practice, we reveal that utilizing longer-term user payment behaviors can enhance models' ability to forecast financial risks. However,…

- **[Financial Risk Assessment via Long-term Payment Behavior Sequence Folding](https://openreview.net/forum?id=unqcVrSezM)**
  - *Yiran Qiao, Yateng Tang, Xiang Ao et al.*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - Online inclusive financial services encounter significant financial risks due to their expansive user base and low default costs. By real-world practice, we reveal that utilizing longer-term user payment behaviors can enhance models' ability to forecast financial risks. However,…

- **[TradingAgents: Multi-Agents LLM Financial Trading Framework](https://arxiv.org/abs/2412.20138)**
  - *Yijia Xiao, Edward Sun, Di Luo et al.*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - Significant progress has been made in automated problem-solving using societies of agents powered by large language models (LLMs). In finance, efforts have largely focused on single-agent systems handling specific tasks or multi-agent frameworks independently gathering data. Howe…

- **[Trading Volume Maximization with Online Learning](https://arxiv.org/abs/2405.13102)**
  - *Tommaso Cesari, Roberto Colomboni*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - We explore brokerage between traders in an online learning framework. At any round $t$, two traders meet to exchange an asset, provided the exchange is mutually beneficial. The broker proposes a trading price, and each trader tries to sell their asset or buy the asset from the ot…

- **[Collateral Portfolio Optimization in Crypto-Backed Stablecoins](https://arxiv.org/abs/2405.08305)**
  - *Bretislav Hajek, Daniël Reijsbergen, Anwitaman Datta et al.*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - Stablecoins - crypto tokens whose value is pegged to a real-world asset such as the US Dollar - are an important component of the DeFi ecosystem as they mitigate the impact of token price volatility. In crypto-backed stablecoins, the peg is founded on the guarantee that in case o…

- **[Cryptocurrency Analysis: Price Prediction of Cryptocurrency Using User Sentiments and Quantitative Data](https://openreview.net/forum?id=Iy7tsxFdSt)**
  - *Dayan Perera, Jessica Lim, Shuta Gunraku et al.*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - This research introduces an innovative approach to forecasting cryptocurrency prices by combining user-generated content (UGC) and sentiment analysis with quantitative data. The primary goal is to overcome limitations in existing methods for market forecasting, where accurate for…

- **[Cryptocurrency Topic Burst Prediction via Hybrid Twin-structured Multi-modal Learning](https://openreview.net/forum?id=h5r1B6G0dc)**
  - *Keting Yin, Xiaen Sun, Tian Feng*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - Social media users actively engage in discussions concerning news and events within the dynamic cryptocurrency market, resulting in the widespread dissemination of cryptocurrency-related topics across various platforms. The ongoing monitoring of these topics is crucial to informe…

- **[Cryptocurrency Price Forecasting Using XGBoost Regressor and Technical Indicators](https://arxiv.org/abs/2407.11786)**
  - *{'fullname': 'Abdelatif Hafid', 'username': ''}, {'fullname': 'Maad Ebrahim', 'username': ''}, {'fullname': 'Ali Alfatemi', 'username': ''} et al.*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - The rapid growth of the stock market has attracted many investors due to its potential for significant profits. However, predicting stock prices accurately is difficult because financial markets are complex and constantly changing. This is especially true for the cryptocurrency m…

- **[Cryptocurrency Price Forecasting using Variational Autoencoder with Versatile Quantile Modeling](https://openreview.net/forum?id=VtVNMYPGRp)**
  - *Sungchul Hong, SeungHwan An, Jong-June Jeon*
  - **ICML 2026** · OpenReview · `2024-01-01`
  - In recent years, there has been a growing interest in probabilistic forecasting methods that offer more comprehensive insights by considering prediction uncertainties rather than point estimates. This paper introduces a novel variational autoencoder learning framework for multiva…

- **[Identifying Risky Vendors in Cryptocurrency P2P Marketplaces](https://openreview.net/forum?id=rvSv8Df4AB)**
  - *Taro Tsuchiya, Alejandro Cuevas, Nicolas Christin*
  - **ICML 2026** · OpenReview · `2023-10-04`
  - Peer-to-Peer (P2P) cryptocurrency exchanges are two-sided marketplaces, similar to eBay/Craigslist, where individuals can offer to sell cryptocurrency assets in exchange for payment.
Due to disintermediation, these marketplaces trade off increased privacy for higher risk (e.g., s…

- **[Interface Illusions: Uncovering the Rise of Visual Scams in Cryptocurrency Wallets](https://openreview.net/forum?id=39AIGw9x8m)**
  - *Guoyi Ye, Geng Hong, Yuan Zhang et al.*
  - **ICML 2026** · OpenReview · `2023-09-27`
  - Cryptocurrencies, while revolutionary, have become a magnet for malicious actors. With numerous reports underscoring cyberattacks and scams in this domain, our paper takes the lead in characterizing visual scams associated with cryptocurrency wallets—a fundamental component of We…

- **[Exploring Modern Evolution Strategies in Portfolio Optimization](https://openreview.net/forum?id=KiQ8PhDzIU)**
  - *Ramin Hasani, Etan A Ehsanfar, Greg A Banis et al.*
  - **ICML 2026** · OpenReview · `2023-09-26`
  - Black-box optimization (BBO) techniques are often the core engine used in combinatorial optimization problems which include multi-asset class portfolio construction. The computational complexity of such evolutionary algorithms, however, is excessively high to the point that findi…

- **[Partitioning Message Passing for Graph Fraud Detection](https://openreview.net/forum?id=tEgrUrUuwA)**
  - *Wei Zhuo, Zemin Liu, Bryan Hooi et al.*
  - **ICML 2026** · OpenReview · `2023-09-24`
  - Label imbalance and homophily-heterophily mixture are the fundamental problems encountered when applying Graph Neural Networks (GNNs) to Graph Fraud Detection (GFD) tasks. Existing GNN-based GFD models are designed to augment graph structure to accommodate the inductive bias of G…

- **[Financial Time Series Data Prediction by Combination Model Adaboost-KNN-LSTM](https://openreview.net/forum?id=JRZ1CG0S6n)**
  - *Heng Zhao, Xinran Li, Jiakai Xu et al.*
  - **ICML 2026** · OpenReview · `2023-01-01`
  - Financial time series is the main research direction of financial researchers due to its important economic value. However, owing to stochastic nature of financial markets, the data used by financial time series models need to have a series of features. This limits the use of fin…

- **[Unsupervised Financial Fraud Detection Using Low-rank Recovery](https://openreview.net/forum?id=zFcQ9cez3h)**
  - *Jingjing Zheng, John Hawkin, Charles Robertson et al.*
  - **ICML 2026** · OpenReview · `2023-01-01`
  - Many outlier detection methods have been studied and applied to financial fraud detection problems in recent years. These traditional financial fraud detection problems (such as classification-based methods) often suffer performance degradation caused by imbalanced data. Even wor…

- **[Spotlight News Driven Quantitative Trading Based on Trajectory Optimization](https://openreview.net/forum?id=jLIv3t9fuR)**
  - *Mengyuan Yang, Mengying Zhu, Qianqiao Liang et al.*
  - **ICML 2026** · OpenReview · `2023-01-01`
  - News-driven quantitative trading (NQT) has been popularly studied in recent years. Most existing NQT methods are performed in a two-step paradigm, i.e., first analyzing markets by a financial prediction task and then making trading decisions, which is doomed to failure due to the…

- **[Portfolio Optimization using Predictive Auxiliary Classifier Generative Adversarial Networks with Measuring Uncertainty](https://arxiv.org/abs/2304.11856)**
  - *Jiwook Kim, Minhyeok Lee*
  - **ICML 2026** · OpenReview · `2023-01-01`
  - In financial engineering, portfolio optimization has been of consistent interest. Portfolio optimization is a process of modulating asset distributions to maximize expected returns and minimize risks. To obtain the expected returns, deep learning models have been explored in rece…

- **[Collaborative Fraud Detection: How Collaboration Impacts Fraud Detection](https://openreview.net/forum?id=doxofj6iUW)**
  - *Jinzhang Hu, Ruimin Hu, Zheng Wang et al.*
  - **ICML 2026** · OpenReview · `2023-01-01`
  - Collaborative fraud has become increasingly serious in telecom and social networks, but is hard to detect by traditional fraud detection methods. In this paper, we find a significant positive correlation between the increase of collaborative fraud and the degraded detection perfo…

- **[Cryptocurrency Portfolio Optimization by Neural Networks](https://arxiv.org/abs/2310.01148)**
  - *Quoc Minh Nguyen, Dat Thanh Tran, Juho Kanniainen et al.*
  - **ICML 2026** · OpenReview · `2023-01-01`
  - Many cryptocurrency brokers nowadays offer a variety of derivative assets that allow traders to perform hedging or speculation. This paper proposes an effective algorithm based on neural networks to take advantage of these investment products. The proposed algorithm constructs a…

- **[Cryptocurrency Portfolio Optimization by Neural Networks](https://openreview.net/forum?id=8alfjwG7lf)**
  - *Quoc Minh Nguyen, Dat Thanh Tran, Juho Kanniainen et al.*
  - **ICML 2026** · OpenReview · `2023-01-01`
  - Many cryptocurrency brokers nowadays offer a va-riety of derivative assets that allow traders to perform hedging or speculation. This paper proposes an effective algorithm based on neural networks to take advantage of these investment products. The proposed algorithm constructs a…

- **[Cryptocurrency meets CAP Theorem](https://openreview.net/forum?id=EqA0WIwlYH)**
  - *{'fullname': 'Lewis Tseng', 'username': ''}, {'fullname': 'Moayad Aloqaily', 'username': '~Moayad_Aloqaily1'}*
  - **ICML 2026** · OpenReview · `2023-01-01`

- **[Examining Liquidity of Exchanges and Assets and the Impact of External Events in Centralized Crypto Markets: A 2022 Study](https://openreview.net/forum?id=tpk47MymYw)**
  - *Adrian Jobst, Daniel Atzberger, Robert Henker et al.*
  - **ICML 2026** · OpenReview · `2023-01-01`
  - Most cryptocurrencies are bought and sold on centralized exchanges that manage supply and demand via an order book. Besides trading fees, the high liquidity of a market is the most relevant reason for choosing one exchange over the other. However, as the different liquidity measu…

- **[Financial data analysis application via multi-strategy text processing](https://arxiv.org/abs/2204.11394)**
  - *Hongyin Zhu*
  - **ICML 2026** · OpenReview · `2022-01-01`
  - Maintaining financial system stability is critical to economic development, and early identification of risks and opportunities is essential. The financial industry contains a wide variety of data, such as financial statements, customer information, stock trading data, news, etc.…

- **[Cryptographic and Financial Fairness](https://openreview.net/forum?id=B56IlH5g8N)**
  - *Daniele Friolo, Fabio Massacci, Chan Nam Ngo et al.*
  - **ICML 2026** · OpenReview · `2022-01-01`
  - A recent trend in multi-party computation is to achieve cryptographic fairness via monetary penalties, i.e. each honest player either obtains the output or receives a compensation in the form of a cryptocurrency. We pioneer another type of fairness, financial fairness, that is cl…

- **[Trading Positional Complexity vs Deepness in Coordinate Networks](https://openreview.net/forum?id=0qVaMVKCNi)**
  - *Jianqiao Zheng, Sameera Ramasinghe, Xueqian Li et al.*
  - **ICML 2026** · OpenReview · `2022-01-01`
  - It is well noted that coordinate-based MLPs benefit—in terms of preserving high-frequency information—through the encoding of coordinate positions as an array of Fourier features. Hitherto, the rationale for the effectiveness of these positional encodings has been mainly studied…

- **[A Selective Portfolio Management Algorithm with Off-Policy Reinforcement Learning Using Dirichlet Distribution](https://openreview.net/forum?id=JVZvp4YhI4)**
  - *Hyunjun Yang, Hyeonjun Park, Kyungjae Lee*
  - **ICML 2026** · OpenReview · `2022-01-01`
  - Existing methods in portfolio management deterministically produce an optimal portfolio. However, according to modern portfolio theory, there exists a trade-off between a portfolio’s expected returns and risks. Therefore, the optimal portfolio does not exist definitively, but sev…

- **[Cryptocurrency Trading Agent Using Deep Reinforcement Learning](https://openreview.net/forum?id=XW3tnMhPFu)**
  - *Uwais Suliman, Terence L. van Zyl, Andrew Paskaramoorthy*
  - **ICML 2026** · OpenReview · `2022-01-01`
  - Cryptocurrencies are peer-to-peer digital assets monitored and organised by a blockchain network. Price prediction has been a significant focus point with various machine learning algorithms, especially concerning cryptocurrency. This work addresses the challenge faced by traders…

- **[Cryptocurrency Price Prediction with Convolutional Neural Network and Stacked Gated Recurrent Unit](https://openreview.net/forum?id=98spjLJzqq)**
  - *Chuen Yik Kang, Chin-Poo Lee, Kian-Ming Lim*
  - **ICML 2026** · OpenReview · `2022-01-01`
  - Virtual currencies have been declared as one of the financial assets that are widely recognized as exchange currencies. The cryptocurrency trades caught the attention of investors as cryptocurrencies can be considered as highly profitable investments. To optimize the profit of th…

- **[A Deep Learning-Based Cryptocurrency Price Prediction Model That Uses On-Chain Data](https://openreview.net/forum?id=6XBg6f3kBb)**
  - *Gyeongho Kim, Dong-Hyun Shin, Jaegyeong Choi et al.*
  - **ICML 2026** · OpenReview · `2022-01-01`
  - Cryptocurrency has recently attracted substantial interest from investors due to its underlying philosophy of decentralization and transparency. Considering cryptocurrency’s volatility and unique characteristics, accurate price prediction is essential for developing successful in…

- **[Cryptocurrency Price Prediction With Multi-task Multi-step Sequence-to-Sequence Modeling](https://openreview.net/forum?id=x5ZNDu77kF)**
  - *Jesper T. Kristensen, Juan P. Madrigal-Cianci, Giorgos Felekis et al.*
  - **ICML 2026** · OpenReview · `2022-01-01`
  - In the scientific and commercial worlds, predicting cryptocurrency prices over time has gotten a lot of interest. Most related studies use variations of Recurrent Neural Networks to forecast the next value of a single coin due to the temporal nature of the challenge. As a result,…

- **[Financial fraud risk analysis based on audit information knowledge graph](https://openreview.net/forum?id=85kQohPZew)**
  - *Huidong Wu, Yanpeng Chang, Jianping Li et al.*
  - **ICML 2026** · OpenReview · `2021-01-01`
  - The frequent occurrence of financial fraud caused by listed companies has seriously hindered the healthy development of the capital market. Existing studies usually analyze financial fraud through the effectiveness of audit opinion or the correlation between auditor change rate a…

- **[Financial fraud detection using the related-party transaction knowledge graph](https://openreview.net/forum?id=Ib8D0OFUDt)**
  - *Xuting Mao, Hao Sun, Xiaoqian Zhu et al.*
  - **ICML 2026** · OpenReview · `2021-01-01`
  - Financial fraud detection has gained constant attention from researchers, practitioners, and regulators. Because of its concealment and ease of manipulation, related-party transactions (RPTs) among firms have become a usual way to implement financial fraud. However, the tradition…

- **[Trading strategy of structured mutual fund based on deep learning network](https://openreview.net/forum?id=oh1ymyx23K)**
  - *Jiao Chen, Changqing Luo, Lurun Pan et al.*
  - **ICML 2026** · OpenReview · `2021-01-01`
  - Highlights•Deep learning network is constructed for trading strategy of structured fund.•Deep learning network is useful for modeling structured fund’s trading strategy.•Considering trading behavior and share numbers can improve model performance.•Transfer learning can stabilize…

- **[Trading off data resource availability and privacy preservation in multi-layer network transaction](https://openreview.net/forum?id=FsX7y5IZl3)**
  - *Yun Hu, Chunguo Li, Aiqun Hu et al.*
  - **ICML 2026** · OpenReview · `2021-01-01`
  - The big data market solves the problem of the effective utilization of data through treating data as the circulating commodity in the market. The existing body of research on the big data market suggests that either improving the availability of published data or protecting sensi…

- **[Trading with the Momentum Transformer: An Intelligent and Interpretable Architecture](https://arxiv.org/abs/2112.08534)**
  - *Kieran Wood, Sven Giegerich, Stephen J. Roberts et al.*
  - **ICML 2026** · OpenReview · `2021-01-01`
  - We introduce the Momentum Transformer, an attention-based deep-learning architecture, which outperforms benchmark time-series momentum and mean-reversion trading strategies. Unlike state-of-the-art Long Short-Term Memory (LSTM) architectures, which are sequential in nature and ta…

- **[Cryptocurrency Usage Impact on Perceived Benefits and Users’ Behaviour](https://openreview.net/forum?id=iOEHErWiXz)**
  - *{'fullname': 'Omar Alqaryouti'}, {'fullname': 'Nur Siyam'}, {'fullname': 'Zainab Alkashri'} et al.*
  - **ICML 2026** · OpenReview · `2020-04-17`
  - This paper aims to analyse the impact of Cryptocurrency usage on users’ perceived benefits and behaviour. The Technology Acceptance Model has been used as foundation for this research. In this study, three main factors were examined, namely perceived ease of use, perceived benefi…

- **[Financial news recommendation based on graph embeddings](https://openreview.net/forum?id=zzffQUnh7x)**
  - *Jiangtao Ren, Jiawei Long, Zhikang Xu*
  - **ICML 2026** · OpenReview · `2019-01-01`
  - Highlights•We introduce NNR, a graph-based method for financial news recommendation that outperforms the commonly used baselines.•We develop INNR, an incremental approach that makes the recommendation process more efficient.•We combine NNR and INNR to create a graph embeddings-ba…

- **[Towards Decentralized Equilibrium Asset Trading Based on Blockchain](https://openreview.net/forum?id=WtEKcbKlao)**
  - *Kai Lei, Maoyu Du, Liwei Yang et al.*
  - **ICML 2026** · OpenReview · `2019-01-01`
  - The last decade has witnessed the explosive growth of digital tokens and cryptocurrencies including Bitcoin, reward programs and various tokens on Ethereum. However, trading these heterogeneous and non-financial digital assets often encounters substantial liquidity barriers due t…

- **[Cryptocurrency Usage Impact on Perceived Benefits and Users' Behaviour](https://openreview.net/forum?id=XfaL2qmyIE)**
  - *Omar Alqaryouti, Nur Siyam, Zainab Alkashri et al.*
  - **ICML 2026** · OpenReview · `2019-01-01`
  - This paper aims to analyse the impact of Cryptocurrency usage on users’ perceived benefits and behaviour. The Technology Acceptance Model has been used as foundation for this research. In this study, three main factors were examined, namely perceived ease of use, perceived benefi…

- **[Computation of Loss Distribution Based on the Structural Model for Credit Portfolios](https://openreview.net/forum?id=H9YyL2epYt)**
  - *Meng Han*
  - **ICML 2026** · OpenReview · `2018-01-01`
  - Credit risk analysis and management at the portfolio level is a challenging issue for financial institutions due to their portfolios’ large size, heterogeneity and complex correlation structure. In this thesis, we propose several new asymptotic methods and exact methods to comput…

- **[Portfolio approaches for constraint optimization problems](https://openreview.net/forum?id=j3FK0IgKQi)**
  - *Roberto Amadini, Maurizio Gabbrielli, Jacopo Mauro*
  - **ICML 2026** · OpenReview · `2016-01-01`
  - Within the Constraint Satisfaction Problems (CSP) context, a methodology that has proven to be particularly performant consists of using a portfolio of different constraint solvers. Nevertheless, comparatively few studies and investigations have been done in the world of Constrai…

- **[Portfolio Methods for Optimal Planning: An Empirical Analysis](https://openreview.net/forum?id=475019BUk2)**
  - *Mattia Rizzini, Chris Fawcett, Mauro Vallati et al.*
  - **ICML 2026** · OpenReview · `2015-01-01`
  - Combining the complementary strengths of several algorithms through portfolio approaches has been demonstrated to be effective in solving a wide range of AI problems. Notably, portfolio techniques have been prominently applied to suboptimal (satisficing) AI planning. Here, we con…

- **[Portfolio performance and risk-based assessment of the PORTRAIT tool](https://openreview.net/forum?id=nePDRDlqmL)**
  - *Konstantina Pendaraki, Nikolaos I. Spanoudakis*
  - **ICML 2026** · OpenReview · `2015-01-01`
  - In this paper we evaluate and extend the PORTRAIT tool. PORTRAIT applies an argumentation based methodology for composing fund portfolios. Argumentation allows for combining different contexts and preferences in a way that can be optimized. It allows for defining a set of differe…

- **[Portfolio Methods in Uncertain Contexts. (Méthodes de portefeuille en contexte incertain)](https://openreview.net/forum?id=UOZdaO3HdK)**
  - *Jialin Liu*
  - **ICML 2026** · OpenReview · `2015-01-01`
  - en fr This manuscript concentrates in studying methods to handle the noise, including using resampling methods to improve the convergence rates and applying portfolio methods to cases with uncertainties (games, and noisy optimization in continuous domains).Part I will introduce t…

- **[Financial Market Prediction Based On Online Opinion Ensemble](https://openreview.net/forum?id=GfwxqxCXjR)**
  - *Wei Xu, Daoyuan Sun, Zihe Meng et al.*
  - **ICML 2026** · OpenReview · `2012-01-01`
  - Financial market prediction is one of the most attractive research areas in financial data mining field because of its available data and potential profits. Financial market prediction has been paid much attention by many researchers and practitioners. Huge numbers of forecasting…

- **[Trading Agents](https://openreview.net/forum?id=8QTqyKAeeN)**
  - *Michael P. Wellman*
  - **ICML 2026** · OpenReview · `2011-01-01`
  - Automated trading in electronic markets is one of the most common and consequential applications of autonomous software agents.

- **[Financial supply chain management](https://openreview.net/forum?id=qNRO4hqcog)**
  - *Miao He, Changrui Ren, Bing Shao et al.*
  - **ICML 2026** · OpenReview · `2010-01-01`
  - To effectively manage a supply chain, we should no longer focus on physical flow and informational flow only, but also the financial flow. The financial supply chain management (FSCM) extracts capital tied to the raw material, work-in-process, inventory in transit, and accounts r…

- **[Financial Forecasting with Gompertz Multiple Kernel Learning](https://openreview.net/forum?id=61F5yY82AP)**
  - *Han Qin, Dejing Dou, Yue Fang*
  - **ICML 2026** · OpenReview · `2010-01-01`
  - Financial forecasting is the basis for budgeting activities and estimating future financing needs. Applying machine learning and data mining models to financial forecasting is both effective and efficient. Among different kinds of machine learning models, kernel methods are well…

- **[Portfolio optimization for wealth-dependent risk preferences](https://openreview.net/forum?id=a9ZZOydRP9)**
  - *Luis Miguel Rios, Nikolaos V. Sahinidis*
  - **ICML 2026** · OpenReview · `2010-01-01`
  - Empirical and theoretical studies of preference structures of investors have long shown that personal and corporate utility is typically multimodal, implying that the same investor can be risk-averse at certain levels of wealth while risk-seeking at others. In this paper, we cons…

- **[Portfolio construction using argumentation and hybrid evolutionary forecasting algorithms](https://openreview.net/forum?id=Q76JVm1o5n)**
  - *Nikolaos I. Spanoudakis, Konstantina Pendaraki, Grigorios N. Beligiannis*
  - **ICML 2026** · OpenReview · `2009-01-01`
  - In the current contribution, an application for constructing mutual fund portfolios is presented. This approach comprises several Intelligent Methods, namely an argumentation based decision making framework and a hybrid evolutionary forecasting algorithm which combines Genetic Al…

- **[Resource-Bounded Fraud Detection](https://openreview.net/forum?id=dOUXFZ9lCD)**
  - *Luís Torgo*
  - **ICML 2026** · OpenReview · `2007-01-01`
  - This paper describes an approach to fraud detection targeted at applications where this task is followed by a posterior human analysis of the signaled frauds. This is a frequent setup on fraud detection applications (e.g. credit card misuse, telecom fraud, etc.). In real world ap…


### ICLR

- **[RIVER: A Real-Time Interaction Benchmark for Video LLMs](https://arxiv.org/abs/2603.03985)**
  - *Yan-Song Shi, Qingsong Zhao, Tianxiang Jiang et al.*
  - **ICLR 2026** · `2026-03-04`
  - The rapid advancement of multimodal large language models has demonstrated impressive capabilities, yet nearly all operate in an offline paradigm, hindering real-time interactivity. Addressing this gap, we introduce the Real-tIme Video intERaction Bench (RIVER Bench), designed fo…


### CVPR

- **[UniM: A Unified Any-to-Any Interleaved Multimodal Benchmark](https://arxiv.org/abs/2603.05075)**
  - *Yan-Ling Li, Ming-Hui Guo, Kai-Wen Zhang et al.*
  - **CVPR 2026** · `2026-03-05`
  - In real-world multimodal applications, systems usually need to comprehend arbitrarily combined and interleaved multimodal inputs from users, while also generating outputs in any interleaved multimedia form. This capability defines the goal of any-to-any interleaved multimodal lea…


### KDD

- **[OmniEarth: A Benchmark for Evaluating Vision–Language Models in Geospatial Tasks](https://arxiv.org/abs/2603.09471)**
  - *Rong-Hao Fu, Hao-Ran Liu, Wei-Jie Zhang et al.*
  - **KDD 2026** · `2026-03-10`
  - Vision–Language Models (VLMs) have demonstrated effective perception and reasoning capabilities on general-domain tasks, leading to growing interest in their application to Earth observation. However, a systematic benchmark for comprehensively evaluating remote sensing vision–lan…


### Other / arXiv

- **[Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchical Control with a Compact JEPA](https://arxiv.org/abs/2612.49238)**
  - *Olivier Sagit*
  - 🤗 · `2026-12-30`
  - Can compact latent prediction, learned motor reflexes and episodic planning be decoupled without sacrificing zero-shot transfer? We study this question with OS-JEPA, a modular agent trained in MiniGrid exclusively in empty rooms, with no demonstrations, no hand-coded navigation r…

- **[LOOM: A General-Purpose Data System Design for Pushing Verifiable Environments to the Capability Frontier](https://arxiv.org/abs/2612.48987)**
  - *Weijun Zeng, Jiani Li*
  - 🤗 · `2026-12-30`
  - Agents increasingly handle end-to-end engineering tasks across model development, from data preparation and environment setup to training and evaluation. What agents can learn from execution feedback depends on what we can verify. Existing verifiable data pipelines couple an envi…

- **[Verifiable autonomous experimentation across virtual and physical laboratories](https://arxiv.org/abs/2612.50691v1)**
  - *Weiyi Lin, Kewei Sun, Zenan Meng et al.*
  - `2026-12-31`
  - Scientific agents can design experiments in simulation, but their decisions must also be tested against measurements from physical instruments. We present Agent-Driven Lab (ADL), a platform that gives agents a common interface to simulated and physical instruments. Agents can ref…

- **[ChainIT Agentic Complete Commerce: Runtime Provable Identity, Authority, Compliance, and Governed Execution for AI-Initiated Commerce](https://arxiv.org/abs/2612.50030v1)**
  - *Jeremy Blackburn, Tim Hines, Matthew Koepp et al.*
  - `2026-12-31`
  - AI agents can now find products, compare terms and initiate payments for the businesses they serve, but a valid signature or API request does not establish that an agent acted within authority a verified person or organization gave it, against current compliance evidence and the…

- **[Curbing Reward Hacking in AI Agent Swarms Performing Knowledge Work: Evidence From Swarms of up to 100,000 Agents](https://arxiv.org/abs/2612.49975v1)**
  - *Sumer S. Vaid*
  - `2026-12-31`
  - AI agents increasingly perform knowledge work in swarms that build on a shared record of accepted work. One reward hack, defined as a submission that passes by exploiting a grading flaw, can reach thousands of agents. Five experiments, four preregistered, provide evidence that re…

- **[DChord: Schema-Aware Speculative Decoding for Structured Generation](https://arxiv.org/abs/2612.49951v1)**
  - *Yushan Huang, Yixiao Teng, Yun Li et al.*
  - `2026-12-31`
  - Agents and embodied systems increasingly rely on large language models to produce structured generation for information extraction, tool invocation, and action commands. Recurring workloads are widely applied in practical scenarios, where requests from the same task share predefi…

- **[PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments](https://arxiv.org/abs/2612.51073v1)**
  - *Zheng Jiang, Fang Niu, Deyao Hong et al.*
  - `2026-12-31`
  - AI agents are increasingly expected to act as persistent personal stewards rather than single-episode task solvers, yet existing benchmarks either test history-free single-session GUIs or abstract personal life into text and mock APIs. We introduce PersonalOSWorld, an executable…

- **[Learning What to Improve: Group-Level Gap Detection for Self-Evolving Agents](https://arxiv.org/abs/2612.50973v1)**
  - *Florin Cuconasu, Kwei-Herng Lai, Mohammad Alqudah*
  - `2026-12-31`
  - Self-evolving agents update themselves from experience, but doing so presupposes a signal (e.g., a reward, test, or evaluator) that already states what the agent should improve. This signal is harder to obtain when an agent serves a group rather than a single user: evidence for a…

- **[FIRMAS: An Evidence-Grounded Multi-Agent Review System for Quantamental Equity Allocation](https://arxiv.org/abs/2612.50755v1)**
  - *Loris Bergeron, Jérôme François, Radu State et al.*
  - `2026-12-31`
  - Large Language Model (LLM) agents can write investment reviews at scale, but claims in their reports lack reliable links to evidence. We introduce FIRMAS, a Financial Investment Review Multi-Agent System. Its 14 LLM agents, from investment analysts to an investment committee, wri…

- **[A Statistical Framework for Systemic Knowledge Collapse in Human and AI Collectives](https://arxiv.org/abs/2612.51111v1)**
  - *Hung-Nghiep Tran*
  - `2026-12-31`
  - People and AI agents can keep supplying one another with a false answer long after its original source is withdrawn. We develop a statistical framework for studying when such errors lead to systemic knowledge collapse, defined as uninterrupted majority endorsement of specified fa…

- **[DyCauStock: Joint Causal Structure Discovery and Evolution Modeling for Stock Movement Prediction](https://arxiv.org/abs/2612.50828v1)**
  - *Yong Zhang, Xinxiao Wu, Yunde Jia et al.*
  - `2026-12-31`
  - Stock movement prediction remains challenging due to the difficulty of identifying meaningful inter-stock dependencies and their inherently dynamic and non-stationary nature. Existing relation-aware methods commonly construct inter-stock relational structures using predefined rel…

- **[Nature Protecting Benchmarks](https://arxiv.org/abs/2612.51027v1)**
  - *Theodor F. Cojoianu, Andreas G. F. Hoepner, Fabiola I. Schneider et al.*
  - `2026-12-31`
  - Building on the established framework of EU Climate Benchmarks, this report proposes minimum standards for three voluntary nature benchmarks: the Nature Impact Transition Benchmark (NITB), the Nature Protection Benchmark (NPB)and the Sustainable Nature Protection Benchmark (SNPB)…

- **[An end-to-end framework for physical climate risk assessment](https://arxiv.org/abs/2612.49627v1)**
  - *Sujan Lamichhane, Xiaojia Guo, Shuai Wang*
  - `2026-12-31`
  - Central banks and financial supervisors increasingly need to assess how physical climate hazards affect the economy and the financial system. A full chain of risk assessment from climate hazards to financial risk metrics, however, is still rarely reported. Here we propose an end-…

- **[Optimal Retirement and Annuitization via Stochastic Vitality](https://arxiv.org/abs/2612.49526v1)**
  - *Criscent Birungi, Cody Hyndman*
  - `2026-12-31`
  - Traditional lifecycle models commonly rely on age-based mortality laws, which do not fully capture uncertainty in individual health dynamics. This paper develops a vitality-based mortality framework in which death occurs when a latent health reserve is depleted, so that mortality…

- **[A Coupled-Graph Theory of Foundation-Model Post-Training: Composition, Self-Training, and Inference](https://arxiv.org/abs/2612.49660v1)**
  - *Tahir Qasim Syed, Behraj Khan*
  - `2026-12-31`
  - The order of two fine-tuning stages can change a model's predictions. When a model generates its own training data, each update also changes the distribution that drives the next one. We represent these dependencies in a graph whose interventions read and write four components of…

- **[Optimal Execution Games with Power-Law Transient Impact](https://arxiv.org/abs/2612.50826v1)**
  - *Steven Campbell, Marcel Nutz, Alessandro Prosperi*
  - `2026-12-31`
  - We study $N$-player optimal execution games with transient price impact generated by the power-law kernel $K_α(t)=t^{-α}$, $α\in(0,1)$. In contrast to bounded-kernel models like Obizhaeva-Wang, the power singularity induces an admissible class that rules out block trades endogeno…

- **[IID diversification and convexity of risk measures](https://arxiv.org/abs/2612.50212v1)**
  - *Qinghua Ren, Ruodu Wang*
  - `2026-12-31`
  - Convexity and quasi-convexity of risk measures are commonly interpreted as a preference for diversification. The simplest and most natural scenario for diversification is that over a pool of independent and identically distributed (iid) risks, which widely appears in insurance an…

- **[Risk and ambiguity in linear credibility](https://arxiv.org/abs/2612.49758v1)**
  - *Christopher Bier-Wong*
  - `2026-12-31`
  - In classical linear credibility, one combines two predictors of a policyholder's future risk premium: the collective premium and the individual claim average. In practice, however, the collective premium can be misspecified, historical claims can be affected by social inflation,…

- **[Stability of Linear Models Under Temporal Aggregation](https://arxiv.org/abs/2612.50470v1)**
  - *Stoyan V. Stoyanov*
  - `2026-12-31`
  - Linear factor models dominate the field of empirical asset pricing and are largely considered a successful framework even though testing for model adequacy is uncommon in empirical research. This paper develops a probabilistic argument under the assumption that return data are ge…

- **[FullStackArena: Evaluating Browser Agents in Dynamic and Temporally Evolving Full-Stack Environments](https://arxiv.org/abs/2612.49404v1)**
  - *Jiaheng Lu, Xian Wang, Chuyue Wang et al.*
  - `2026-12-30`
  - Existing browser-use benchmarks largely assume a classical, static web architecture. In contrast, today's web relies heavily on dynamic, stateful, and temporal behaviors driven by asynchronous requests, persistent server communications, and real-time user interactions. Consequent…

- **[Model-dependent effects of scientific investigation protocols on large language model agents evaluating fungal electrical patterns](https://arxiv.org/abs/2612.49295v1)**
  - *Jaeseok Kim, Anand Kumar Mishra*
  - `2026-12-30`
  - Recurrent electrical waveforms in fungal mycelia can resemble control signals or recording artifacts. We used this ambiguity to test how language model agents gather evidence before reaching a conclusion. We identified 69 source patterns across four recordings and compared each p…

- **[Pretraining and Fine-Tuning Behaviour Language Models for Goal-Conditioned Control](https://arxiv.org/abs/2612.48956v1)**
  - *Piotr Bednarski, Maciej Pająk, Przemek Witaszczyk*
  - `2026-12-30`
  - Large language models are pretrained on next-token prediction and refined by reinforcement learning, a procedure that does not require the data to be language. We apply it to the behaviour of an agent and ask whether the resulting model can control the agent. The data originate f…

- **[AI Agents Replacing Human Players: Application in Game Balancing](https://arxiv.org/abs/2612.48927v1)**
  - *Carlos J. Costa, Manuela Aparicio, Joao Tiago Aparicio et al.*
  - `2026-12-30`
  - Testing a game's difficulty with human players is slow and must be repeated after each change. We investigate whether an artificial agent can stand in for a human player when balancing a game. We build one small agent that plays any game exposed through a simple adapter and apply…

- **[Vibe Trading Agent OS: A Dual-Engine Harness Enabling Traditional Investors to Build Trustworthy and Usable Quantitative Strategies](https://arxiv.org/abs/2612.48039v2)**
  - *Dongnuan Tian, Hongtao Wang, Wenjun Tang et al.*
  - `2026-12-30`
  - The emergence of large language models (LLMs) and AI agents has enabled investors to develop quantitative trading strategies through natural-language interaction, a practice referred to as Vibe Trading. An important challenge is that the uncertainties introduced by LLMs into stra…

- **[FinixDoc 2.0: Reliable Parsing and Evidence-Grounded Understanding of Financial Documents](https://arxiv.org/abs/2612.47992v1)**
  - *Guoliang Xu, Pengyue Lu, Zhuoran Zhao et al.*
  - `2026-12-30`
  - Misreading content or mismatching evidence in financial documents---where numbers and clauses carry strict business meanings---can distort analytical conclusions. Effective processing must therefore faithfully preserve the original content and structure while grounding downstream…

- **[BrowSA: Semantic Aware Sparse Attention for Web Agents with KV cache packing](https://arxiv.org/abs/2612.47797v1)**
  - *Jiaheng Lu, Shiqi He, Xian Wang et al.*
  - `2026-12-30`
  - Browser agents re-read tens of thousands of tokens of serialized DOM at every step, yet only a small fraction of that context influences the next action. Sparse attention can skip the rest, but existing methods drag in irrelevant neighbors and/or put substantial pressure on the h…

- **[Placement, Not Variance: Redefining the Axis of Security for Multi-Agent AI Systems](https://arxiv.org/abs/2612.47747v1)**
  - *Zakaria Elghazzali, Kenneth Eaton*
  - `2026-12-30`
  - Multi-agent AI systems are usually hardened against adversarial content such as prompt injection, misinformation, or corrupted tool output by monitoring aggregate statistics such as how many agents are compromised or by treating the spread of their resistance levels as a risk sig…

- **[Sufficient Conditions for the Identifiability of Exponential-Family Recognition-Parametrised Models](https://arxiv.org/abs/2612.49199v1)**
  - *Maneesh Sahani*
  - `2026-12-30`
  - For animals and other agents that experience their environments only through their senses, the most relevant properties of the world are rarely directly measurable. Instead, they must be discovered and tracked from sensory inputs. Statistically, the objects of interest are theref…

- **[SphereRoute-Nano: Deploying a 63.5 MiB CPU-Native Hypersphere Router for Edge Routing and Local Wiki Retrieval](https://arxiv.org/abs/2612.48467v1)**
  - *Wei Zhang*
  - `2026-12-30`
  - Edge agent workbenches and local-first knowledge tools must route user requests across dynamic workflow menus, guard out-of-distribution (OOD) inputs, and support hybrid document recall under tight CPU latency and memory budgets. Single-pass causal-LM routers (e.g., an 800M Q5_K_…

- **[TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation](https://arxiv.org/abs/2612.47800v1)**
  - *Chak-Wing Mak, Zewen Yang, Xiaojie Zhang et al.*
  - `2026-12-30`
  - Complex robotic manipulation requires interpreting visual scenes and reasoning over physical interactions whose consequences compound across steps, yet existing benchmarks largely focus on short-horizon skills where actions remain weakly coupled. We introduce TOWER, a physically…

- **[Explainable Machine Learning for Non-Technical Loss Detection in Power Systems](https://arxiv.org/abs/2612.49254v1)**
  - *Nikolaos Pavlidis, Christos L. Athanasiadis, Vasileios Perifanis et al.*
  - `2026-12-30`
  - Non-Technical Losses (NTLs), such as electricity theft or metering irregularities, remain a persistent challenge for power distribution systems, leading to substantial financial losses and operational inefficiencies. In this study, we extend previous work on NTL detection by inco…

- **[Executable Financial Reasoning in the FinReason Cup: Program Induction and Rule-Based Audit Verification](https://arxiv.org/abs/2612.49058v1)**
  - *Aditi Patodiya*
  - `2026-12-30`
  - Template-generated reasoning benchmarks can state in each question the calculation it expects. We present an executable-reasoning pipeline for such benchmarks that calls no language model at prediction time. It identifies each question's template from its number-masked text, indu…

- **[SAGE: Schema-Aware Generation of Differentially Private Synthetic Tabular Data with Small Language Models](https://arxiv.org/abs/2612.48084v1)**
  - *Antonio Pelusi, Stefano Braghin, Alberto Trombetta*
  - `2026-12-30`
  - Sensitive tabular records, such as clinical, financial, or census data, are valuable for research but often cannot be shared. Synthetic data is an alternative, and differential privacy (DP) limits the influence that any single record can have. We present SAGE, a configurable pipe…

- **[When Labels Are Scarce: Synthetic Supervision for Financial Text Analysis](https://arxiv.org/abs/2612.48738v1)**
  - *Eghbal Rahimikia, Kai Zhang, Ser-Huang Poon*
  - `2026-12-30`
  - We examine whether synthetic training data can help researchers construct economically informative measures from financial text when human-labelled data are scarce, costly to obtain, or proprietary. We develop a generate-tag-consensus procedure that uses generative language model…

- **[The Cost of Waiting When Mean Reversion Fails to Pay What Investors Capture after Execution and Costs](https://arxiv.org/abs/2612.49486v1)**
  - *Ajay Kumar Verma, Shravya Barkam*
  - `2026-12-30`
  - A pairs trade buys one of two similar assets when it appears undervalued and sells the other. It earns a profit if the gap between their prices closes, a movement known as mean reversion. This paper examines how much of such a recovery an investor can retain after delayed executi…

- **[Effect of genuine diversity-driven multiobjectivisation of individual-level operator selection in single-objective SHADE](https://arxiv.org/abs/2612.47740v1)**
  - *Mădălina Andreea Mitran-Ene, Daniela Zaharie, Fabio Caraffini et al.*
  - `2026-12-30`
  - Differential Evolution algorithms are susceptible to premature population convergence due to loss of diversity. Although adaptive operator selection can mitigate this issue, balancing fitness improvement and diversity preservation remains challenging. This paper proposes a genuin…

- **[The Price of Protection Against Adverse Residual Correlations](https://arxiv.org/abs/2612.47527v1)**
  - *William S. Smyth*
  - `2026-12-30`
  - Our study concerns a manager who has been asked to protect a minimum-variance portfolio against correlations that prove worse than estimated. Protection means a reduction in worst-case variance, where the worst case keeps each asset's variance and its covariance with an index of…

- **[Predicting Missing Link Weights in Dynamically Weighted Directed Networks via Bilinear-Coupled Nonlinear Tensor Factorization](https://arxiv.org/abs/2612.47728v1)**
  - *Dengqi Huang, Hao Wu*
  - `2026-12-30`
  - Dynamically weighted directed networks (DWDNs) characterize time-varying systems such as Internet of Things and cryptocurrency transaction networks, where a directed link with an associated weight represents a specific interaction between two entities. However, many link weights…

- **[Multi-Hop Memory Propagation Attacks in Multi-Agent Systems](https://arxiv.org/abs/2612.47304v1)**
  - *Ocean Monjur, Shahriar Kabir Nahin, Prasant Mohapatra et al.*
  - `2026-12-29`
  - Multi-agent systems have achieved remarkable success in solving complex tasks by enabling multiple large language model (LLM) agents to collaborate and go beyond the capabilities of a single agent. To support successful collaboration, agents now rely on persistent memory to retai…

- **[Semantic-Agent: A Framework for Ontology Engineering with LLM-based Agents](https://arxiv.org/abs/2612.47277v1)**
  - *Puyu Wang, Yishun Lu, Hang Dong et al.*
  - `2026-12-29`
  - Language Models have demonstrated capabilities in ontology engineering and related tasks, including ontology exploration, editing, and alignment. In this work, we present Semantic-Agent, an open-source framework that enables language model agents to work with ontologies within a…

- **[Machine Studying](https://arxiv.org/abs/2612.47254v1)**
  - *Jacob Xiaochen Li, Rick Battle, Omar Khattab*
  - `2026-12-29`
  - We introduce Machine Studying, a problem in which an AI agent prepares to work in a novel domain using nothing but a raw corpus, and is then tested open-book. Agents can always use inference scaling to turn more compute into higher accuracy, so we define their expertise as how ef…

- **[VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds](https://arxiv.org/abs/2612.46643v1)**
  - *Zhengyuan Lin, Xiaojie Xu, Zhen Li et al.*
  - `2026-12-29`
  - Generating freely explorable dynamic worlds from text requires long-term spatiotemporal consistency. Video world models directly synthesize visual observations, making such consistency difficult to maintain during prolonged exploration and repeated revisits. Explicit 3D represent…

- **[From Queries to Missions: Learning When and What to Assess in Disaster Agents](https://arxiv.org/abs/2612.46636v1)**
  - *Jianlong He, Chuanming Zhu, Liang Liao et al.*
  - `2026-12-29`
  - Existing geospatial-agent benchmarks largely evaluate how agents solve expert-specified problems. Yet the query has already determined which disaster impact warrants investigation. This leaves an upstream capability largely untested: whether an agent can identify assessments wort…

- **[DrugArc: Evaluating AI Agents from Scientific Investigation to Drug Development Decisions](https://arxiv.org/abs/2612.46573v1)**
  - *Ryan Kim, Euijong Jung, Sang Lee*
  - `2026-12-29`
  - Drug development objectives define which scientific questions must be answered and what evidence can support the next research action. We introduce DrugArc, an oncology-led benchmark of 191 research tasks spanning seven areas of therapeutic discovery and development. Tasks requir…

- **[Agentic IoT Benchmarking Through End-to-End Evaluation of Small-Large Model Collaboration](https://arxiv.org/abs/2612.46468v1)**
  - *Muzammil Behzad*
  - `2026-12-29`
  - AI agents on Internet of Things (IoT) devices increasingly pair an always-on small language model (SLM) with on-demand large language models (LLMs) at the edge or in the cloud. Evaluating these agents requires more than model accuracy because their practical value depends on task…

- **[PATH: Policy Learning for Audio-Grounded Tool Use in Hop-Aware Agentic Retrieval-Augmented Spoken Question Answering](https://arxiv.org/abs/2612.46021v1)**
  - *Yuwen Wang, Tian-hao Zhang, Ziyang Jiang et al.*
  - `2026-12-29`
  - Existing spoken question answering (SQA) benchmarks are largely closed-book, with answers available from speech alone. Yet real-world questions often require external and potentially time-varying knowledge. To answer such questions, a Large Audio-Language Model (LALM) must identi…

- **[Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents](https://arxiv.org/abs/2612.45911v2)**
  - *Yuxuan Zhao, Sijia Chen*
  - `2026-12-29`
  - We identify experience mirage in financial large language model (LLM) agents: even real trading experiences can provide unreliable or harmful guidance. Combining statistical analyses with controlled interventions, our multi-year evaluations across six memory methods, three LLMs,…

- **[ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation](https://arxiv.org/abs/2612.45895v1)**
  - *Xiangyu Wen, Xuchen Li, Ronald Hagan et al.*
  - `2026-12-29`
  - Healthcare claims fraud detection seeks to identify suspicious billing and prevent fraudulent payments. Graph-based methods capture relationships among healthcare entities, but anomaly scores alone do not provide interactive explanations, integrate billing statistics, time series…

- **[AgenticOps: Accepting the Work of Coding Agents on Evidence, Not Agreement](https://arxiv.org/abs/2612.45715v1)**
  - *Yongyao Duan, Xiangzhen Gan, Peng Luo et al.*
  - `2026-12-29`
  - As coding agents take on entire software projects, organizations must decide when to merge their work. A mistaken decision can introduce defects into a shared codebase and turn faulty implementations into positive examples for training future agents. Prior work on AgentOps has fo…

- **[Who Checks the Trader? Intent, Mandate and Review for Personal AI Trading Agents](https://arxiv.org/abs/2612.45701v1)**
  - *Yang Lu, Rabimba Karanjai, Lei Xu et al.*
  - `2026-12-29`
  - Personal AI trading agents act on text, and in one reported incident a public post on X became a token transfer. In the architecture we propose and study, an owner's casual intent is drafted into a mandate the owner ratifies. An LLM proposer agent that reads the Web writes plans…

- **[Patches Hide Tests to Write: Deriving Trainable Test-Generation Tasks from Existing SWE Environments](https://arxiv.org/abs/2612.46058v1)**
  - *Dian Xie, Weibin Li, Shikun Feng et al.*
  - `2026-12-29`
  - Reinforcement learning for repository-level coding agents is limited by the supply of executable tasks, and the work that enlarges it either curates more real issues or manufactures new defects. An issue-resolution instance carries four artifacts: the problem description, the rep…

- **[MemGist: Towards Autonomous Hybrid Memory for Large Language Models](https://arxiv.org/abs/2612.45943v1)**
  - *Kaining Liu, Wuqiang Zheng, Xiang Yu et al.*
  - `2026-12-29`
  - The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabl…

- **[TickSSM 4: Bounded-Drive Oscillatory State Space Models for Full Limit Order Book Microstructure Forecasting](https://arxiv.org/abs/2612.47039v1)**
  - *Anubhav Pandey*
  - `2026-12-29`
  - Trade-only continuous-time state space models (SSMs) offer O(1) streaming memory on irregular financial streams but miss multi-level limit order book (LOB) liquidity, oscillatory order-flow dynamics, bounded unseen-asset stability, and spread-crossing execution realism. We introd…

- **[DyBenchEval: A Comprehensive Evaluation Suite for Measuring LLM-as-Dynamic-Benchmarker](https://arxiv.org/abs/2612.47046v1)**
  - *Pei Ke, Jingye Wang, Maolin Sun et al.*
  - `2026-12-29`
  - Dynamic benchmarking is an essential research direction in the evaluation of large language models (LLMs) to avoid data contamination. Although existing works have proposed LLM-based methods for dynamic benchmarking, a unified paradigm for performance comparison among different L…

- **[Neural Network Programming Across Architectures and Modalities](https://arxiv.org/abs/2612.46933v1)**
  - *Mohan Liu*
  - `2026-12-29`
  - A trained neural network contains many high-level functions that are difficult for humans to implement through conventional programming. A general mechanism for people to understand, extract, and invoke these functions directly has long been lacking. We propose a method for progr…

- **[Is AI for Humanity or Humanity for AI? A Multidimensional Framework for Assessing Human Benefits, Resource Costs, and Societal Risks](https://arxiv.org/abs/2612.45710v1)**
  - *Md. Najib Hasan, Mst. Jannatun Ferdous Rain, Nazmul Siddique*
  - `2026-12-29`
  - The rapid advancement of artificial intelligence (AI) has improved productivity, scientific discovery, and economic opportunities. However, increasing demands for financial, human, computational, and environmental resources, alongside employment displacement, inequality, and inte…

- **[A kernel-based approach to clustering nonlinear functional time series](https://arxiv.org/abs/2612.46839v1)**
  - *Angel Lopez-Oriona*
  - `2026-12-29`
  - We propose a novel approach for clustering functional time series using the maximum mean discrepancy. The methodology is based on a dissimilarity measure that compares the joint distributions of lagged functional observations using a characteristic kernel defined on a suitable fu…

- **[Classical-Quantum Hybrid Support Vector Regression Based on Quantum Regression Loss Function](https://arxiv.org/abs/2612.45881v1)**
  - *Lu An, Yuan-Hong Tao, Li Xu et al.*
  - `2026-12-29`
  - Kernel functions play a core role in support vector regression (SVR), directly affecting the feature representation and prediction performance of regression models. To improve SVR performance, this paper proposes a quantum regression loss function (QRL), which trains quantum kern…

- **[What the Trading Desk Knows: Knowledge and Practice Gaps in LLM Option Valuation](https://arxiv.org/abs/2612.47398v1)**
  - *Abhinav Arora, Nandan Seth, Min Heo et al.*
  - `2026-12-29`
  - Adding a reference document to the prompt is a common way to fix a language model's errors on technical calculations. We ask what such a document must contain to help. We separate two causes of error: a knowledge gap, where the model does not know the method, and a practice gap,…

- **[Look Twice: Extending the Reach of Compact Detection Transformers](https://arxiv.org/abs/2612.46568v1)**
  - *Bashar Elnashef, Yoav Shalev, Lior Wolf*
  - `2026-12-29`
  - Compact detection transformers run where computation is scarce, and the accuracy they give up is usually read as the price of their size. We examine a different limit, the reach of a query: a query can sample only the memory its encoder produced, at that memory's resolution, arou…

- **[SLIM-Q: Empirical Analysis of Tied-Embedding Compression, Vocabulary Pruning, and Asymmetric Quantization for Edge SLMs](https://arxiv.org/abs/2612.46551v1)**
  - *Wei Zhang*
  - `2026-12-29`
  - Deploying small language models (0.8B-8B-A1B) on mobile devices is constrained by LPDDR5 bandwidth, RAM/storage budgets, and uneven CPU/GPU kernel coverage. Extreme ternary (TQ2_0) and 1-bit (Q1_0) formats work on 35B-class MoEs but fail on 0.8B-2B dense models and narrow-expert…

- **[A Hilbert space perspective on the virtue of complexity in return prediction](https://arxiv.org/abs/2612.47386v1)**
  - *Philipp Doersek*
  - `2026-12-29`
  - Recently, complex models have been applied successfully to return prediction and the construction of trading strategies, with the Sharpe ratio increasing with model complexity. Kelly, Malamud and Zhou (2024) analyse this \emph{virtue of complexity} through a sequence of finite-di…

- **[CompanySim: Beyond Industry Taxonomies with Open Embeddings for Comparable-Company Retrieval](https://arxiv.org/abs/2612.46667v1)**
  - *Sebastian Erhardt*
  - `2026-12-29`
  - Industry codes miss most economically comparable companies: in US SEC filings, 66.5% of board-selected compensation peers and 56.4% of M&A fairness-opinion peers cross four-digit SIC boundaries. We introduce CompanySim, an open-weight 8B embedding model for comparable-company ret…

- **[Evaluation of post hoc explanations: fusing fidelity, concentration and robustness](https://arxiv.org/abs/2612.46405v2)**
  - *Mehdi Borjkhani, Hadi Borjkhani, Paolo Giudici*
  - `2026-12-29`
  - Post hoc explanation methods are usually compared on a single criterion that needs no ground truth, yet the method that looks best on one criterion is often not the best on another. We propose a multi-criteria evaluation that measures fidelity to the true explanation, concentrati…


---
*Generated 2027-01-01 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
