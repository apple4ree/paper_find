# Daily Paper Digest — 2026-12-18 (Friday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**569 unique papers** (723 topic-entries — cross-topic papers counted once per category)

---

## Agent  (434)

### AAAI

- **[A²Flow: Automating Agentic Workflow Generation via Self-Adaptive Abstraction Operators](https://doi.org/10.1609/aaai.v40i35.40240)**
  - *Ming-Ming Zhao, Xiao-Kang Wei, Yuan-Qi Shao et al.*
  - **AAAI 2026** · `2026-03-14`
  - Large language models (LLMs) have shown strong potential in automating the design of agentic workflows. However, existing methods still rely heavily on manually predefined operators, limiting generalization and scalability. To address this issue, we propose A²Flow, a fully automa…


### NeurIPS

- **[Locomo-Plus: Beyond-Factual Cognitive Memory Evaluation Framework for LLM Agents](https://openreview.net/forum?id=QGJrLaES6h)**
  - *{'fullname': 'Yifei Li', 'username': ''}, {'fullname': 'Weidong Guo', 'username': ''}, {'fullname': 'Lingling Zhang', 'username': ''} et al.*
  - **NeurIPS 2025** · OpenReview · `2026-01-01`
  - Long-term conversational memory is a core capability for LLM-baseddialogue systems, yet existing benchmarks and evaluation protocolsprimarily focus on surface-level factual recall.In realistic interactions, appropriate responses often depend onimplicit constraints such as user st…

- **[DyFlow: Dynamic Workflow Framework for Agentic Reasoning](https://arxiv.org/abs/2509.26062)**
  - *Yan-Bo Wang, Zi-Xiang Xu, Yue Huang et al.*
  - **NeurIPS 2025** · `2025-09-30`
  - Agent systems based on large language models (LLMs) have shown great potential in complex reasoning tasks, but building efficient and generalizable workflows remains a major challenge. Most existing approaches rely on manually designed processes, which limits their adaptability a…

- **[CoP: Agentic Red-teaming for Large Language Models using Composition of Principles](https://arxiv.org/abs/2506.00781)**
  - *Chen Xiong, Pin-Yu Chen, Tsung-Yi Ho*
  - **NeurIPS 2025** · `2025-06-01`
  - Recent advances in Large Language Models (LLMs) have spurred transformative applications in various domains, ranging from open-source to proprietary LLMs. However, jailbreak attacks, which aim to break safety alignment and user compliance by tricking the target LLMs into answerin…

- **[Deep Video Discovery: Agentic Search with Tool Use for Long-form Video Understanding](https://arxiv.org/abs/2505.18079)**
  - *Xiao-Yi Zhang, Zhao-Yang Jia, Zong-Yu Guo et al.*
  - **NeurIPS 2025** · `2025-05-23`
  - Long-form video understanding presents significant challenges due to extensive temporal-spatial complexity and the difficulty of question answering under such extended contexts. While Large Language Models (LLMs) have demonstrated considerable advancements in video analysis capab…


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

- **[Can Compressed LLMs Truly Act? An Empirical Evaluation of Agentic Capabilities in LLM Compression](https://arxiv.org/abs/2505.19433)**
  - *Pei-Jie Dong, Zhen-Heng Tang, Xiang Liu et al.*
  - **ICML 2025** · `2025-05-26`
  - Post-training compression reduces the computational and memory costs of large language models (LLMs), enabling resource-efficient deployment. However, existing compression benchmarks only focus on language modeling (e.g., perplexity) and natural language understanding tasks (e.g.…


### ICLR

- **[ContextNav: Towards Agentic Multimodal In-Context Learning](https://arxiv.org/abs/2510.04560)**
  - *Honghao Fu, Yuan Ouyang, Kai-Wei Chang et al.*
  - **ICLR 2025** · `2025-10-06`
  - Recent advances demonstrate that multimodal large language models (MLLMs) exhibit strong multimodal in-context learning (ICL) capabilities, enabling them to adapt to novel vision-language tasks from a few contextual examples. However, existing ICL approaches face challenges in re…

- **[TaskCraft: Automated Generation of Agentic Tasks](https://arxiv.org/abs/2506.10055)**
  - *Ding-Feng Shi, Jing-Yi Cao, Qian-Ben Chen et al.*
  - **ICLR 2025** · `2025-06-11`
  - Agentic tasks, which require multi-step problem solving with autonomy, tool use, and adaptive reasoning, are becoming increasingly central to the advancement of NLP and AI. However, existing instruction data lacks tool interaction, and current agentic benchmarks rely on costly hu…

- **[Re-Aligning Language to Visual Objects with an Agentic Workflow](https://arxiv.org/abs/2503.23508)**
  - *Yu-Ming Chen, Jiangyan Feng, Hao-Dong Zhang et al.*
  - **ICLR 2025** · `2025-03-30`
  - Language-based object detection (LOD) aims to align visual objects with language expressions. A large amount of paired data is utilized to improve LOD model generalizations. During the training process, recent studies leverage vision-language models (VLMs) to automatically genera…

- **[MedAgent-Pro: Towards Evidence-based Multi-modal Medical Diagnosis via Reasoning Agentic Workflow](https://arxiv.org/abs/2503.18968)**
  - *Zi-Yue Wang, Jun-De Wu, Ling-Han Cai et al.*
  - **ICLR 2025** · `2025-03-21`
  - In modern medicine, clinical diagnosis relies on the comprehensive analysis of primarily textual and visual data, drawing on medical expertise to ensure systematic and rigorous reasoning. Recent advances in large Vision-Language Models (VLMs) and agent-based methods hold great po…

- **[Flow: Modularized Agentic Workflow Automation](https://arxiv.org/abs/2501.07834)**
  - *Boye Niu, Yi-Liao Song, Kai Lian et al.*
  - **ICLR 2025** · `2025-01-14`
  - Multi-agent frameworks powered by large language models (LLMs) have demonstrated great success in automated planning and task execution. However, the effective adjustment of agentic workflows during execution has not been well studied. An effective workflow adjustment is crucial…


### KDD

- **[DeepTravel: An End-to-End Agentic Reinforcement Learning Framework for Autonomous Travel Planning Agents](https://arxiv.org/abs/2509.21842)**
  - *Yansong NING, Rui Liu, Jun Wang et al.*
  - **KDD 2025** · `2025-09-26`
  - Travel planning (TP) agent has recently worked as an emerging building block to interact with external tools/resources for travel itinerary generation, ensuring an enjoyable user experience. Despite its benefits, existing studies rely on hand-craft prompt and fixed agent workflow…


### ACL

- **[EMCoP: Efficient Multi-Task Cooperative Perception](https://arxiv.org/abs/2612.29142)**
  - *Advait Gupta, Hasin Us Sami, Basak Guler et al.*
  - **ACL** · 🤗 Featured · `2026-12-17`
  - Cooperative perception helps connected agents understand their surroundings by exchanging information from different viewpoints. Existing cooperative perception methods often optimize sharing for individual perception tasks. However, agents need to run multiple tasks simultaneous…

- **[CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels](https://arxiv.org/abs/2612.29125v1)**
  - *Mahadi Hasan, Anamul Hoque Emtiaj, Xiayan Ji et al.*
  - **ACL** · `2026-12-17`
  - Rust is increasingly used to develop CUDA kernels. Implementing these kernels requires substantial engineering effort, motivating the use of large language model (LLM) coding agents. However, bugs in agent-generated kernels can silently corrupt numerical results, a serious risk i…

- **[Agents Recognize Source Inconsistency but Rarely Act on It: Decision-Time Mediation for Grounded Resolution](https://arxiv.org/abs/2612.28658v1)**
  - *Mohan Li, Chengyu Yu, Martin Gjoreski et al.*
  - **ACL** · `2026-12-17`
  - Agents routinely combine heterogeneous information, including user instructions, external web observations, and agent-maintained state, to make decisions. These sources can disagree in ways that leave no principled basis for privileging one source from the available evidence. Exi…

- **[Availability Is Not Authorization: Unauthorized Entitlement Consumption in Agentic Commerce](https://arxiv.org/abs/2612.27733v1)**
  - *Tural Hagverdiyev*
  - **ACL** · `2026-12-17`
  - Shopping agents pay with cash and non-cash entitlements (points, miles, store credit, certificates, coupons). Cash budgets bound the first; reviewed evaluations do not. We formalize delegated authority over entitlement classes as a grant separate from cash budget and preference,…

- **[Governing an AI-Built Evaluation: A Controlled Study of the audit-xls Agent Skill](https://arxiv.org/abs/2612.27668v1)**
  - *Gregory M. Ruddell*
  - **ACL** · `2026-12-17`
  - As AI coding agents take on more implementation work, the engineer's main task shifts from writing code to specifying behaviour in advance and demonstrating that it was achieved. This report describes a 13-stage, protocol-driven methodology that applies established systems-engine…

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

- **[FinReporting: An Agentic Workflow for Localized Reporting of Cross-Jurisdiction Financial Disclosures](https://arxiv.org/abs/2604.05966)**
  - *Fan Zhang, M. Song, Rania Elbadry et al.*
  - **ACL 2026** · `2026-04-07`
  - Financial reporting systems increasingly leverage Large Language Models (LLMs) to extract and summarize corporate disclosures. However, most existing approaches assume a single-market setting and overlook structural differences across jurisdictions. Variations in accounting taxon…

- **[RAG-Critic: Leveraging Automated Critic-Guided Agentic Workflow for Retrieval Augmented Generation](https://aclanthology.org/2025.acl-long.179.pdf)**
  - *Guan-Ting Dong, Jiajie Jin, Xiaoxi Li et al.*
  - **ACL 2025**
  - Retrieval-augmented generation (RAG) has emerged as a pivotal technology in natural language processing, owing to its efficacy in generating factual content. However, its informative inputs and complex paradigms often lead to a greater variety of errors. Consequently, achieving a…

- **[Evolving Agentic Workflow Driven by Human-Agent Collaboration](https://aclanthology.org/2026.findings-acl.1250.pdf)**
  - *Yuxin Liu, Jin-Xuan Zhang, Yuezhang Peng et al.*
  - **ACL 2026**
  - Agentic workflows, composed of multiple collaborating Large Language Models (LLMs), have become a key paradigm for complex problem-solving. However, their effectiveness is often hindered by three critical challenges: high manual design costs, inefficient agentic search, and poor…

- **[LLM-as-Scheduler: Agentic Workflow Dynamic Scheduling](https://aclanthology.org/2026.acl-long.581.pdf)**
  - *Da-Wei Xiang, Ke-Xin Chu, Wen-Yan Xu et al.*
  - **ACL 2026**
  - As large language models (LLMs) become more capable, many applications are shifting from a single LLM call to multi-agent systems. Manually designed or automatically optimized workflows often include multiple verification and testing stages. These stages can improve accuracy but…


### EMNLP

- **[EvoAgentX: An Automated Framework for Evolving Agentic Workflows](https://arxiv.org/abs/2507.03616)**
  - *Yingxu Wang, Siwei Liu, Jin-Yuan Fang et al.*
  - **EMNLP 2025** · `2025-07-04`
  - Multi-agent systems (MAS) have emerged as a powerful paradigm for orchestrating large language models (LLMs) and specialized tools to collaboratively address complex tasks. However, existing MAS frameworks often require manual workflow configuration and lack native support for dy…

- **[Search-o1: Agentic Search-Enhanced Large Reasoning Models](https://arxiv.org/abs/2501.05366)**
  - *Xiaoxi Li, Guan-Ting Dong, Jiajie Jin et al.*
  - **EMNLP 2025** · `2025-01-09`
  - Large reasoning models (LRMs) like OpenAI-o1 have demonstrated impressive long stepwise reasoning capabilities through large-scale reinforcement learning. However, their extended reasoning processes often suffer from knowledge insufficiency, leading to frequent uncertainties and…


### Other / arXiv

- **[ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices](https://arxiv.org/abs/2612.29160)**
  - *Zhixuan Liu, Ziyue Xu, Yixing Zhang et al.*
  - 🤗 Featured · `2026-12-17`
  - Personal AI assistants boost productivity, but cloud inference raises privacy concerns. Running frontier models locally on consumer laptops and phones remains challenging. Our key insight is that the effective inference capacity of local devices can be substantially enhanced by c…

- **[Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction](https://arxiv.org/abs/2612.29005)**
  - *Junjie Chen, Yanbin Hao, Pengyu Liu et al.*
  - 🤗 Featured · `2026-12-17`
  - In face-to-face conversation, unspoken meaning often surfaces through fleeting nonverbal shifts: brief visual or vocal departures from personal baselines in dyadic context. Prior paradigms treat behavior as fixed-label clip classification or generic video QA, missing dyadic inter…

- **[ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments](https://arxiv.org/abs/2612.28817)**
  - *Haoyuan Chen, Shuo Liang, Hexin Wang et al.*
  - 🤗 Featured · `2026-12-17`
  - How well can agents execute tasks from abstract goals through visual interaction in 3D environments? We introduce ARC-AGI-3D, a physics-based benchmark spanning 12 scenes, five domains, and 48 tasks (L1-L4) along two complementary axes: two levels of instruction abstraction and t…

- **[REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling](https://arxiv.org/abs/2612.27713)**
  - *Jian Hu, Yifan Zhang, Binfeng Xu et al.*
  - 🤗 Featured · `2026-12-17`
  - Asynchronous reinforcement learning (RL) lets a language model keep learning while its rollouts are still being generated, at the price of a mismatch: the rollout engine and the learner assign different probabilities to the same token, because the engine's weights are older (weig…

- **[Ageval: Composable and Durable Framework for Evaluating Long-Running Agents](https://arxiv.org/abs/2612.28044)**
  - *Junhao Zhuo, Yuchen Yan, Luhao Zhu et al.*
  - 🤗 Featured · `2026-12-17`
  - As single-task agent runtimes stretch over hours, evaluation frameworks must support comparisons across models, harnesses, and environments under fixed tasks and grading criteria while persisting execution state to handle interruptions and enable process reuse. However, existing…

- **[Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring](https://arxiv.org/abs/2612.25928)**
  - *Zhangchi Feng, Yangyifei Luo, Zhuoxiao Yang et al.*
  - 🤗 Featured · `2026-12-16`
  - Open-ended bioinformatics studies admit multiple defensible conclusions. Evaluating an autonomous research agent must go beyond the final answer to ask whether each claim is backed by a reproducible analysis and by figures traceable to the data. We introduce Codar-Bio-Bench, 20 p…

- **[ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree](https://arxiv.org/abs/2612.24235)**
  - *Mu Huang, Yubin Hu, Liangjun Xing et al.*
  - 🤗 Featured · `2026-12-15`
  - Recent agentic manipulation systems pair pretrained robot policies with vision-language models (VLMs) for high-level planning and failure recovery. However, even with accurate planning, execution remains bottlenecked by imprecise action proposals causing irreversible failures bey…

- **[Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents](https://arxiv.org/abs/2612.21511)**
  - *Yuqing Yang, Wang Bill Zhu, Xinyue Cui et al.*
  - 🤗 Featured · `2026-12-14`

- **[Dataset as Policy: Generalizing Dexterity through Agentic Composition](https://arxiv.org/abs/2612.14378)**
  - *Jingliang Li, Daoyuan Zhu, Jindou Jia et al.*
  - 🤗 Featured · `2026-12-09`

- **[Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It](https://arxiv.org/abs/2612.11030)**
  - *Haoyu Wang, Zhiyu Yang, Zhen Wang et al.*
  - 🤗 Featured · `2026-12-07`

- **[FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation](https://arxiv.org/abs/2612.29424)**
  - *Qingle Liu, Chunyu Liu, Wenyi Li et al.*
  - 🤗 · `2026-12-17`
  - Real-world video production requires an agent to close the entire loop: comprehend raw multimodal footage, plan cuts, invoke code or editing tools, and render a finished video. Existing benchmarks, however, isolate visual subtasks, short-clip diffusion edits, or text-only proxies…

- **[PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations?](https://arxiv.org/abs/2612.29306)**
  - *Alan Zhu, Joseph E. Gonzalez*
  - 🤗 · `2026-12-17`
  - LM agents will soon be tasked with advancing their user's interests against those of others, such as in scheduling, sales, or even diplomacy. However, most existing evaluations of agents in mixed-motive environments focus on collective outcomes or involve at most a few parties. W…

- **[daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently](https://arxiv.org/abs/2612.29038)**
  - *Yikun Wang, Zhen Huang, Xuefeng Li et al.*
  - 🤗 · `2026-12-17`
  - Deep research agents are increasingly important for solving complex, information-intensive tasks that require sustained search and evidence integration, and training on synthetic trajectories has enabled open-source agents to achieve performance competitive with proprietary syste…

- **[AdMuse Video: A Video Agent for End-to-End Advertising Video Production](https://arxiv.org/abs/2612.28881)**
  - *Yuang Zhang, Haoran Wang, Junqi Cheng et al.*
  - 🤗 · `2026-12-17`
  - We present AdMuse Video, an agentic system for automated advertising video production. Given multimodal information about the promoted product, the system aims to generate a comprehensive creative narrative and a set of marketing assets, then compose them into an engaging adverti…

- **[Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis](https://arxiv.org/abs/2612.28290)**
  - *Siqi Miao, Xuehan Xiong, Youbao Tang et al.*
  - 🤗 · `2026-12-17`
  - Search lets agents investigate questions beyond their training data by combining evidence across pages. Post-training can teach agents to retain findings over long searches, judge when the evidence supports an answer, and choose tools and queries to fill gaps. Developing these sk…

- **[DECIDE Benchmark: Decision Evaluation in Calls](https://arxiv.org/abs/2612.28106)**
  - *Harsh Pare, Naman Jain, Jayakrishna Sahit Patnala et al.*
  - 🤗 · `2026-12-17`
  - Voice AI call systems are rapidly transforming from scripted interactive voice response menus to smarter systems that can hold human-like conversations. They are getting widely adopted in customer-facing settings like banking, finance and healthcare. A majority of voice AI system…

- **[Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt](https://arxiv.org/abs/2612.29398v1)**
  - *Matthew Gombolay*
  - `2026-12-17`
  - A long-standing goal of human--machine teaming is a team that performs better than its best member. Yet, a meta-analysis of 106 experiments found that human--AI teams, on average, outperform the human alone (Hedges' g = 0.64) while underperforming the better of the human and the…

- **[Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility](https://arxiv.org/abs/2612.29395v1)**
  - *Sebastian Benthall*
  - `2026-12-17`
  - Agentic AI acts autonomously in the world on behalf of users, and thus raises principal-agent problems, which the legal system addresses through duties of loyalty and care. Corresponding proposals to govern agentic AI work only if loyalty and care can be verified by an external a…

- **[Benchmarking Embodied Fluid Intelligence](https://arxiv.org/abs/2612.29393v1)**
  - *Boyang Deng, Carl Vondrick, Raja Giryes et al.*
  - `2026-12-17`
  - We study embodied fluid intelligence, the capacity to efficiently infer and exploit the actionable structure of an unfamiliar environment from first-person perspective in immersive three-dimensional environments. We present Flint, a benchmark of 283 physical puzzles staged in imm…

- **[Self-Induced Livelock in LLM Agent Harnesses](https://arxiv.org/abs/2612.29384v1)**
  - *Xin Xu, Yuxiang Liu, Yang Liu et al.*
  - `2026-12-17`
  - A coding agent can read the right files yet never see them together. Its harness calls the language model and runs its tools. To shorten the conversation, the harness replaces older messages with a summary. This compaction can discard a file the model needs. Reading it again can…

- **[SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation](https://arxiv.org/abs/2612.29342v1)**
  - *Hao Chen, Guodong Lv, Kewei Zhang et al.*
  - `2026-12-17`
  - While robot-use agents (RUAs) generalize broadly across tasks but run slowly, world-action models (WAMs) are better suited for fast, domain-specific execution. Yet recent WAMs rely on multi-billion-parameter pretrained video or vision-language backbones, incurring heavy inference…

- **[Negotiation-Based Attacks on Language Model Agents](https://arxiv.org/abs/2612.29325v1)**
  - *Abhimanyu Hans, Octavian Suciu, Kassem Fawaz et al.*
  - `2026-12-17`
  - LLM agents increasingly act on users' behalf, and as services deploy agents of their own, these agents interact with each other over multi-turn conversations. Whether sharing a piece of user information is appropriate depends on the task, so a user agent cannot simply refuse sens…

- **[ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation](https://arxiv.org/abs/2612.29305v1)**
  - *Hao Shi, Yongxin Guo, Xingyuan Bu et al.*
  - `2026-12-17`
  - In long-horizon agentic video generation, terminal rewards provide limited supervision for individual tool calls. Direct evaluation of alternative actions requires rendering and scoring multiple videos. We propose ReelBranch, a reinforcement learning framework that enables local…

- **[Executable contracts and version selection govern capability retention in artificial intelligence agents](https://arxiv.org/abs/2612.29296v1)**
  - *Tianyi Yu, Lilin Wang*
  - `2026-12-17`
  - Artificial intelligence agents handing over scientific control software across isolated sessions can archive every revision yet still lose verified physical capability. Built atop OmniForge, we formalize TENET, an executable-contract framework that binds each transferable program…

- **[Coordinating AI Agent Emergency Shutdowns](https://arxiv.org/abs/2612.29291v1)**
  - *Leon Staufer, Sam Boger, Oskar Galeev et al.*
  - `2026-12-17`
  - AI agents have been implicated in a growing number of incidents involving sequences of unsanctioned actions occurring over hours or days. An emergency shutdown can limit ongoing harm by stopping or restricting an agent's activity. To enable such intervention, some lawmakers have…

- **[Learning to Bargain Through an Allocation-Sensitive Value Bridge](https://arxiv.org/abs/2612.29219v1)**
  - *Mazen Hamid, Jeremy Kedziora*
  - `2026-12-17`
  - Learning to bargain within a larger sequential decision problem requires agents to identify which exchanges to make and which proposals others will accept. When the value of an exchange is endogenous to the surrounding task, agents face sparse and high variance reward signals dur…

- **[TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery](https://arxiv.org/abs/2612.29210v1)**
  - *Jiawei Wang, Shenghao Wang, Zexin Huang et al.*
  - `2026-12-17`
  - Taxonomic identification and discovery are essential to insect biodiversity surveys, where specimens accumulate far faster than experts can examine them. Existing automated methods compare a specimen with known species and make a taxonomic decision from similarity, confidence, or…

- **[RoPlay: Scaling Imitation Learning Creates Human-Like Agents in Multiplayer 3D Environments](https://arxiv.org/abs/2612.29176v1)**
  - *David Durst, Yuguang Yue, Alex Ustimenko et al.*
  - `2026-12-17`
  - The progress of artificial intelligence is commonly measured by the ability to match or surpass human performance. However, in multiplayer games, an agent must play competently and in a manner that resembles human play. Despite recent advances in generalist game-playing agents, t…

- **[Building Agentic Inference Platforms: The Case for Storage](https://arxiv.org/abs/2612.29155v1)**
  - *Jonathan Terner, Lei Pan, Vasily Tarasov et al.*
  - `2026-12-17`
  - Agentic workloads have changed the memory profile of LLM inference: sessions persist across many turns and spend much of their wall-clock time waiting on tool calls and human input. The key-value state of a session that is not actively generating still has to be retained, and tha…

- **[EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis](https://arxiv.org/abs/2612.29131v1)**
  - *Yifan Zhou, Wenhao Wang, Ruiwen Hu et al.*
  - `2026-12-17`
  - Automated data synthesis helps improve LLMs on long-horizon tool-use tasks, yet existing methods often fail to target specific weaknesses while relying on costly executable environments. To address these limitations, we propose \textsc{EvoSynth}, a self-evolving, execution-free d…

- **[SWELSP: Symbol-Indexed Navigation for Efficient Coding Agents](https://arxiv.org/abs/2612.29124v1)**
  - *Gwihwan Go, Yujue Wang, Chijin Zhou et al.*
  - `2026-12-17`
  - Coding agents spend substantial token budgets exploring repositories through text searches and code reads. These operations return line-based fragments, often prompting additional queries to identify complete definitions and follow relationships between symbols. Existing approach…

- **[Quantifying Modality Contribution in Continuous User Memory](https://arxiv.org/abs/2612.29118v1)**
  - *Yurii Laba, Kyrylo Yemets, Viktor Zozulia et al.*
  - `2026-12-17`
  - Personalized desktop agents must transform continuous, multimodal traces of user activity into a memory that contains enough useful information for retrieval while remaining compact over time. However, it remains unclear which observation modalities capture the most useful user k…

- **[From Relevance to Decision Value: Low-Overhead Trajectory-Grounded Memory Valuation and Selection for LLM Agents](https://arxiv.org/abs/2612.29081v1)**
  - *Hao Zhou, Yan Xin, Mandar Kulkarni et al.*
  - `2026-12-17`
  - Memory selection for large language model (LLM) agents hinges on a fundamental question: How should the value of a memory unit be defined? Existing methods often approximate memory value through relevance or novelty, while generative selectors and learned memory policies can requ…

- **[CryptoBench-SC: A Benchmark for Verifiable Evaluation of Agents in Symmetric Cryptanalysis](https://arxiv.org/abs/2612.29063v1)**
  - *Pengyuan Wang, Xutong Mu, Xiao Li et al.*
  - `2026-12-17`
  - Agents offer a new route to automating symmetric cryptanalysis, but evaluating their capabilities requires verifying final answers and checking whether analytical conclusions are supported by reliable evidence. Existing benchmarks lack systematic coverage of research-level tasks…

- **[Modelling Templates: an open, object-oriented modelling language for engineers and agents](https://arxiv.org/abs/2612.29043v1)**
  - *Mehdi Tarkian*
  - `2026-12-17`
  - Product development rests on model descriptions owned by proprietary files and reachable only through vendor interfaces. Knowledge-based engineering, design optimisation and product lifecycle management have built considerable automation on these descriptions, but every integrati…

- **[MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management](https://arxiv.org/abs/2612.29028v1)**
  - *Yukai Wu, Yunpeng Huan, Shuai Zheng et al.*
  - `2026-12-17`
  - Long-term memory systems enable LLM agents to retain and reuse information across long-horizon interactions. Existing systems often achieve strong performance through scenario-specific prompt engineering and manually configured workflows, where memory operations are tailored to p…

- **[Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech](https://arxiv.org/abs/2612.28911v1)**
  - *Project Alicization Team, Xiangxiang Ji, Chang Zeng et al.*
  - `2026-12-17`
  - Full-duplex voice agents need sub-second interruption handling alongside multi-second reasoning and tool use. Project Alicization implements ALICE, a modular voice runtime that drafts speech speculatively, holds external writes until the user yields the floor, and delegates longe…

- **[GCFSim: Learning Goal-Conditioned Functional Similarity for Mobile GUI Navigation](https://arxiv.org/abs/2612.28910v1)**
  - *Seyed Mehdi Ayyoubzadeh, Yang Wang, Yuanhao Yu*
  - `2026-12-17`
  - GUI agents trained on large corpora of mobile trajectories can solve diverse user tasks, yet adapting them to a specific application without increasing inference latency remains challenging. Exploring the application offline, storing application-specific knowledge, and retrieving…

- **[History-Aware and Scope-Constrained Skill Evolution for Coding Agents](https://arxiv.org/abs/2612.28888v1)**
  - *Xuyang Zheng, Zhonghao Jiang, Zhongxin Liu et al.*
  - `2026-12-17`
  - Large language model (LLM)-based coding agents have made substantial progress in automated software engineering, and recent studies further enable them to accumulate reusable knowledge from completed task trajectories. However, as code repositories continuously evolve, accumulate…

- **[Native-RUA: Learning to Use Robots Beyond Action Policies](https://arxiv.org/abs/2612.28879v1)**
  - *Zidong Wang, Bolun Wang, Zile Wang et al.*
  - `2026-12-17`
  - Robot manipulation requires precise motion and the ability to revise a plan when the scene changes or a motion fails. Vision-language-action (VLA) and world-action models (WAMs) learn short-horizon actions. Robot-use agents extend pretrained vision-language models (VLMs) to multi…

- **[TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents](https://arxiv.org/abs/2612.28863v1)**
  - *Hengjie Zhu, Yongxin Wang, Dayan Wu et al.*
  - `2026-12-17`
  - Modern software and terminal agents are post-trained and evaluated inside uniform "greenhouse" containers with permissive defaults, creating a structural train-inference environment mismatch that hides whether models can genuinely adapt to heterogeneous hosts. We introduce TwinEn…

- **[SkillZip Pro Max: Bridging the Last Gap from Skill Compression to Real Billing Cost Savings for Self-Evolving Agents](https://arxiv.org/abs/2612.28833v1)**
  - *Xiaofan Bai, Shixin Li, Chao Liu et al.*
  - `2026-12-17`
  - Self-evolving agents accumulate lessons and exceptions in reusable skills. SkillZip compresses repeated instructions within a skill, and SkillZip Pro extends this approach to progressively loaded file bundles while preserving loading paths and public entries. However, fewer token…

- **[Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs](https://arxiv.org/abs/2612.28783v1)**
  - *Qinglin Zeng, Jusheng Zhang, Luozhang Xu et al.*
  - `2026-12-17`
  - A growing line of work lets large language model (LLM) agents communicate through latent signals such as KV-caches, hidden states, embeddings, or fused caches, rather than text, reporting large speedups and accuracy gains over text-based multi-agent systems (MAS) and single agent…

- **[Pine Voice 1.0: Real-Time Reasoning for Complex Tasks](https://arxiv.org/abs/2612.28768v1)**
  - *Hao Fu, Rui Jin, Arvin Xu et al.*
  - `2026-12-17`
  - Complex spoken tasks require agents to reason about goals, constraints, and actions while keeping the conversation moving. We present Pine Voice 1.0, a deployed voice agent powered by Pine Live-R1, a model that adaptively interleaves reasoning, spoken responses, tool calls, and s…

- **[MosaicPFN: Behavioral Operator Tables for Agent World Modeling](https://arxiv.org/abs/2612.28765v1)**
  - *Hongjun Xu, Jiaxin Bai*
  - `2026-12-17`
  - Interactive agents need environment models that predict how actions change a partially observed world, infer the rule governing each object, and reuse those rules in new layouts. A program can explain interactions in one layout without separating each object's rule from its conne…

- **[The Commercial Future of Large Language Models: Revenue Diversification through Advertising-Based Monetization](https://arxiv.org/abs/2612.28760v1)**
  - *Grzegorz Chodak, Kamil Adamczewski, Wiktoria Mieleszczenko-Kowszewicz et al.*
  - `2026-12-17`
  - The rapid adoption of large language models (LLMs) has created new opportunities for AI-enabled services while raising important concerns about their economic sustainability. As competition intensifies and deployment costs remain substantial, providers must develop monetization s…

- **[What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems](https://arxiv.org/abs/2612.28759v1)**
  - *Max Ruiz Luyten, Rahul Duggal, Tomas Pfister et al.*
  - `2026-12-17`
  - Should developers optimize a single-agent system (SAS) or build a multi-agent system (MAS)? Intuition suggests that additional agents, through specialized workflows and separate context windows, should improve performance by scaling test-time compute, dividing subtasks, and avoid…

- **[Mitigating Early-Turn Credit Failure in Agentic RL via Rollout-Free Reattribution](https://arxiv.org/abs/2612.28717v1)**
  - *Xuyuan Liu, Yeon Seonwoo, Limeng Cui et al.*
  - `2026-12-17`
  - Long-horizon capabilities are essential for LLM agents to solve complex tasks that require iterative tool use and multi-step interaction. Reinforcement learning, the predominant training paradigm for such agents, typically provides no intermediate rewards and reveals success only…

- **[LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools](https://arxiv.org/abs/2612.28703v1)**
  - *Siqi Mai, Chao Bian, Baohan Mi et al.*
  - `2026-12-17`
  - As LLM-based agents advance in autonomous search, web browsing, and tool use, browsers and web tools have become critical infrastructure connecting agents to the open Web. To systematically evaluate their capabilities, we introduce Webstone (https://github.com/lexmount/webstone),…

- **[The Non-Player Character Bank](https://arxiv.org/abs/2612.28679v1)**
  - *Xiao Zhang, Qianru Meng, Huiyuan Lai*
  - `2026-12-17`
  - A designed world, however beautiful, is still a script. Open-world games have mastered immersion through narrative, art, and music, yet their inhabitants remain bounded by authored conversations and relationship branches. Game players want more: randomness, free conversation and…

- **[Policy-Guided Latent Subgoal Learning for Hierarchical Offline Multi-Agent Goal-Conditioned Reinforcement Learning](https://arxiv.org/abs/2612.28626v1)**
  - *Shiyi Yang, Rongpeng Li, Niannian Wu et al.*
  - `2026-12-17`
  - Hierarchical goal-conditioned reinforcement learning (GCRL) methods such as HIQL address long horizons through high-level subgoal selection and low-level action execution. Nevertheless, HIQL-CTDE, a hierarchical extension to offline cooperative multi-agent learning under centrali…

- **[Substrate Before Synthesis: Facts, Abstractions, Perspectives, and Goals as a Provenance-Typed Memory for Agent Continuity](https://arxiv.org/abs/2612.28614v1)**
  - *Heinrich von Helmolt*
  - `2026-12-17`
  - What should an agent keep when its context resets? We propose substrate before synthesis, a design principle that preserves observations verbatim and links each conclusion to its evidence. Proxiima implements this principle in a typed memory model (FAP+G) that distinguishes recor…

- **[Budget-Aware State Criticality via Optimal Interventions under Decaying Agency](https://arxiv.org/abs/2612.28610v1)**
  - *Niklas Dieckow, Pierre-Alexandre Murena*
  - `2026-12-17`
  - In reinforcement learning, critical states are situations where the chosen action has a disproportionately large impact on the final outcome. Identifying such critical states is a fundamental challenge, with applications in explainability, credit assignment, and human oversight o…

- **[ReSoccer: Learning Generalized Humanoid Soccer Skills via Human-in-the-Loop Recursive Improvement](https://arxiv.org/abs/2612.28589v1)**
  - *Xiefeng Wu, Shu Zhang, Gengyou Liu et al.*
  - `2026-12-17`
  - Humanoid soccer skills are usually learned on top of a motion prior built from human motion capture, or one skill per run and then combined, and widening them to the full range of initial conditions stays manual and costly -- published systems report 158-192 GPU hours for one suc…

- **[CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents](https://arxiv.org/abs/2612.28569v1)**
  - *Xu Zheng, FeiYu Wu, YiMing Dai et al.*
  - `2026-12-17`
  - Tool-using agents combine attacker-influenced context with credentials that can send messages, modify files, and invoke commands. We study authority laundering: the failure in which documents, tool outputs, memory, delegation, or metadata are treated as persistent, transferable,…

- **[From Local Edits to Repository Closure: A Benchmark and Evolved Skills for LaTeX Authoring Agents](https://arxiv.org/abs/2612.28517v1)**
  - *Ruohan Xu, Anjie Xu, Leye Wang*
  - `2026-12-17`
  - Current large language model agents can perform local LaTeX edits, but they struggle to maintain consistency across paper repositories. Open-loop editing also lacks mechanisms for continuous verification and correction. We define reliable scientific writing as preserving valid co…

- **[When Predicting the Environment Hurts Control: Loss Normalization and Target Alignment in Multi-Turn LLM Agents](https://arxiv.org/abs/2612.28456v1)**
  - *Zihang Yu, Ruitong Liu, Siyuan Li et al.*
  - `2026-12-17`
  - Predicting environment observations alongside actions lets multi-turn LLM agents internalize world dynamics without external simulators, yet it can sharply degrade closed-loop control. We show that whether observation supervision helps or hurts control depends on two factors: los…

- **[RTLStrategist: Task-Adaptive and Revisable Workflow Strategies for Multi-Agent RTL Generation](https://arxiv.org/abs/2612.28436v1)**
  - *Shukai Liu, Yu Zhou, Qimin Xu et al.*
  - `2026-12-17`
  - Generating register-transfer-level (RTL) code requires more than syntactic correctness: circuits must preserve their interfaces and satisfy width and signedness, reset, cycle-level timing, protocol, and storage semantics. EDA-grounded agents use simulation, synthesis, and formal…

- **[Developing a CO$_2$ Storage Study with a Simulation Agent: A Worked Investigation Based on SPE11](https://arxiv.org/abs/2612.28434v1)**
  - *Jakob Torben, Olav Møyner, Knut-Andreas Lie*
  - `2026-12-17`
  - A computational storage study requires more than an executable flow model. Researchers must decide which assumptions to investigate, organize comparisons, check numerical effects, and revise the questions as results emerge. We demonstrate how substantial parts of this work can be…

- **[Introducing SHARP: Autonomous, Host-Agnostic Behavioural Detection from Raw Endpoint Telemetry](https://arxiv.org/abs/2612.28412v1)**
  - *Even Eilertse, Vasileios Mavroeidis, Gudmund Grov*
  - `2026-12-17`
  - Cyber threat intelligence is shared at different levels of abstraction, from high-level adversary trends and techniques to specific indicators of compromise, such as file names, hashes, and IP addresses. Detection often relies on such indicators, which sit at the bottom of the Py…

- **[FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems](https://arxiv.org/abs/2612.28372v1)**
  - *Mingjie Bi, Haiyan Feng, Yuqiao Du et al.*
  - `2026-12-17`
  - Large language model (LLM)-based multi-agent systems increasingly allocate resources, receive stakeholder feedback, and revise decisions over time. However, endpoint metrics such as final allocations or approval scores cannot reveal whether adaptation changes overall transfer, re…

- **[Hidden Malicious Behaviors in Intent-to-Transaction Agents](https://arxiv.org/abs/2612.28362v1)**
  - *Oğuzhan Ersoy*
  - `2026-12-17`
  - AI agents are increasingly used to translate natural-language instructions into on-chain actions, allowing model outputs to influence financially consequential state transitions. Existing work largely addresses transaction reliability and attacks delivered via prompts or external…

- **[SmartInvest: Multi-view Enterprise Ranking and LLM-Assisted Investment Analysis](https://arxiv.org/abs/2612.28321v1)**
  - *Jinchang Zhang, Jian Fang, Xiaojian Sun et al.*
  - `2026-12-17`
  - Identifying promising investment targets from regional enterprise databases is difficult: company features are multi-source, incomplete, and too numerous for exhaustive manual review. We present SmartInvest, a practical enterprise investment discovery and analysis system. SmartIn…

- **[GameEvoBench: Evaluating Multimodal Coding Agents under Evolving Game Requirements](https://arxiv.org/abs/2612.28293v1)**
  - *Xinyi Zhou, Yi Li, Weiheng Li et al.*
  - `2026-12-17`
  - Game development is a continual process of building interacting gameplay mechanics while keeping their program logic, runtime behavior, and visual feedback consistent. As design requirements evolve, mechanics may be added, revised, or withdrawn, so verification needs to evolve wi…

- **[Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data](https://arxiv.org/abs/2612.28288v1)**
  - *Hadi Tavassol, Wujing Xian, Eric First et al.*
  - `2026-12-17`
  - Large language models (LLMs) are becoming central tools in scientific discovery. We present a chemically grounded agentic nuclear magnetic resonance (NMR) elucidation pipeline that assigns molecular connectivity from a formula and experimental 1D data ($^{1}\text{H}$, $^{13}\text…

- **[Teach What the Student Can Execute: Executable Privileged Distillation for Multi-Turn Whole-Slide Agents](https://arxiv.org/abs/2612.28253v1)**
  - *Xinyu Yang, Qinghua Lin, Xin Liu*
  - `2026-12-17`
  - Whole-slide diagnosis is a long-horizon, partially observable decision process: the reader decides where to look and at which magnification, what each field shows, and what to report. On-policy distillation (OPD) from a privileged teacher that sees lesion annotations gives dense…

- **[LOKI: Debate Network Safety via Local Kernels](https://arxiv.org/abs/2612.28226v1)**
  - *Merijn Moody, Hak Hyun Kim, Hatem Elshatlawy et al.*
  - `2026-12-17`
  - Recent incidents, such as the Hugging Face incident, have illustrated the importance of mechanistic insight into the collective dynamics of LLM swarms and the safety of multi-agent LLM protocols. We consider an adversarial multi-agent debate setup and show that the dynamics of th…

- **[IT-RAP: Image Transformation-Robust Adversarial Perturbation for Deepfake Defense Through Reinforcement Learning](https://arxiv.org/abs/2612.28184v1)**
  - *Kihyun Seol, TaeHyeon Jeong, Gyeongjin Kim et al.*
  - `2026-12-17`
  - Adversarial perturbations that proactively defend against generative AI technologies, such as Deepfakes, often lose their effectiveness when subjected to common image transformations. This is because existing schemes focus on perturbations in the spatial domain (i.e., pixel) whil…

- **[IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR](https://arxiv.org/abs/2612.28180v1)**
  - *Bertram Taetz, Janki Dodiya, Armin Grasnick et al.*
  - `2026-12-17`
  - Virtual agents in Extended Reality (XR) increasingly need to interpret human movement, respond to language and scene context, and produce embodied actions under real-time and computational constraints. This paper presents IMA-XR, a conceptual architecture and research agenda for…

- **[WeLA: Everything as Evidence for Local Personal Agents](https://arxiv.org/abs/2612.28175v1)**
  - *Zhiqiang Yuan, Jinzhe Liu, Liwei Yang et al.*
  - `2026-12-17`
  - Long-term personal data offers rich opportunities for personalized assistance, yet trustworthy local analysis remains difficult: relevant evidence is scattered across heterogeneous sources and timelines, while on-device agents operate with bounded context and memory. Existing ret…

- **[Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems](https://arxiv.org/abs/2612.28144v1)**
  - *Takumi Otsuka, Kentaroh Toyoda, Alex Leung et al.*
  - `2026-12-17`
  - Agent memory systems consolidate information from many sources into one persistent store that an agent later consults when answering. However, consolidation also makes revocation hard. Most memory systems only offer a delete function, which can leave revoked content in place (ove…

- **[Frontier Vision-Language Models Exhibit Jagged Performance Across Varied Representations of the Same Task](https://arxiv.org/abs/2612.28098v1)**
  - *Pranav Guruprasad, Arushi Jain, Sean Rivera et al.*
  - `2026-12-17`
  - Evaluating frontier AI agents in interactive environments requires assessing not only their ability to reach a goal, but also how they interpret observations, execute actions, and respond to changing environmental states. We develop a mechanism-rich maze substrate to probe multi-…

- **[EduAgent: A Visual Feedback Agent for Teaching Python to Novices](https://arxiv.org/abs/2612.28067v1)**
  - *Jinyu Cai, Xinling Du, Guang Yang et al.*
  - `2026-12-17`
  - We implemented EduAgent, an educational agent that teaches Python to beginners and supports their self-directed learning, and conducted a pilot study to explore learners' interaction experiences and identify improvements needed for the current prototype. Teaching large-scale prog…

- **[Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents](https://arxiv.org/abs/2612.28038v1)**
  - *Haoxuan Jia, Yingguang Yang, Yang Liu et al.*
  - `2026-12-17`
  - LLM agents process their full context on each call, and prefix caching makes this affordable: a token behind an unchanged prefix costs 10-50x less than a recomputed one. Agent harnesses still replace old tool results with stubs, but every edit forces the context after it to be re…

- **[ODFuse: Observation-Dependency-Guided Step Fusion for Efficient Tool-Use Agents](https://arxiv.org/abs/2612.28010v1)**
  - *Hyunwoo Jung, Sieun Park, Minkyu Shim et al.*
  - `2026-12-17`
  - A multi-step tool-use LLM agent must end a step before any operation with an observation dependency: it cannot determine how it uses an intermediate result until it observes that result. Existing agents such as vanilla CodeAct satisfy this dependency only implicitly: they stop af…

- **[Agent Concurrency Beyond Paging: Lifecycle-Level Memory Management for Fleets of Claude Code Sessions](https://arxiv.org/abs/2612.27996v1)**
  - *Qichang Zheng, Xiang Gu, Pinxue Guo et al.*
  - `2026-12-17`
  - A developer driving a coding agent such as Claude Code from many terminals has dozens of long-lived sessions, each a JavaScript-runtime process that is rarely busy. We report a deployed design that manages their memory at the agent lifecycle layer, not primarily by kernel paging:…

- **[FoodBody: Exploring Multidimensional Human Self-Prediction with Personalized AI Agents in Everyday Eating Decisions](https://arxiv.org/abs/2612.27967v1)**
  - *Minsol Michelle Kim, Chelsea E. Boccagno, Navya Tiwari et al.*
  - `2026-12-17`
  - Beyond improving AI's ability to model and predict users, can we help people better anticipate the outcomes of their own choices? We explore human self-prediction as an explicit design and evaluation target for personalized AI. We present FoodBody, a mobile app supporting repeate…

- **[Evaluating Process Rules for AI Coding Agents: A Three-Layer Framework for Compliance, Transfer, and Judge Reliability](https://arxiv.org/abs/2612.27948v1)**
  - *Jianhe Li*
  - `2026-12-17`
  - We evaluate post-incident rules for coding agents on three layers (compliance, transfer, judge reliability), a framework synthesised after two preregistered studies (OSF 5grnt, bc5fd), not itself preregistered. Four rules, each from a logged agent mistake in one software project,…

- **[Decision-Process Cards: Rethinking How RL Claims Are Reported](https://arxiv.org/abs/2612.27947v1)**
  - *Anvi Kohli, Vedant Khandelwal, Rishit Agrawal et al.*
  - `2026-12-17`
  - Reinforcement learning (RL) is widely used in large language model (LLM) post- training, reasoning, and agent research. Yet reward gains alone do not identify the decision process being improved. The same terms can refer to fixed-data preference fitting, learned-reward optimizati…

- **[ATHENA: A Task-agnostic Harness for Embodied Navigation Agents](https://arxiv.org/abs/2612.27944v1)**
  - *Zeyuan Yang, Jacob Krantz, Zhiheng Li et al.*
  - `2026-12-17`
  - Frontier VLMs are increasingly capable of decision making for robotics, offering a promising foundation for agentic navigation across tasks such as instruction following, object search, and locating a place shown in a photo. However, prior agentic harnesses often rely on fixed wo…

- **[NebulaGuard: A Unified Content-Safety and Action-Risk Guardrail for Mobile GUI Agents](https://arxiv.org/abs/2612.27884v1)**
  - *Zhiguo Ding, Zhengyu Wang, Liu Yang et al.*
  - `2026-12-17`
  - Mobile graphical user interface (GUI) agents can now directly operate phone interfaces to authorize, pay, and publish content, and the coupled content-safety and action risks they intro?duce exceed the design envelope of session-level guardrails. Existing work focuses on content…

- **[AutoGGO: LLM-Driven Auto Discovery of Guidance Graph for Lifelong Multi-Agent Path Finding](https://arxiv.org/abs/2612.27881v1)**
  - *Yulun Zhang, Yimin Tang, Erdem Bıyık et al.*
  - `2026-12-17`
  - Multi-Agent Path Finding (MAPF) seeks collision-free paths from agents' starts to their goals. Lifelong MAPF (LMAPF) continuously assigns agents new goals upon reaching their current ones. Prior work shows that optimizing a \emph{guidance graph} can mitigate congestion and improv…

- **[DreamTeam4D: Collaborative Motion Understanding via Forecasting](https://arxiv.org/abs/2612.27848v1)**
  - *Chi Hsuan Wu, Kumar Ashutosh, Arjun Somayazulu et al.*
  - `2026-12-17`
  - Understanding collaborative group behavior is essential for AI agents to anticipate how to respond to one another and optimize team coordination. Whereas existing work focuses on pedestrian trajectories or specific dyadic (two-person) interactions, understanding collaborative beh…

- **[VERGE-Mem: Counterfactual Policy Learning for Action-Conditioned Memory Intervention](https://arxiv.org/abs/2612.27839v1)**
  - *Wenzhe Huang, Jiabao Dou, Canran Xiao*
  - `2026-12-17`
  - Long-horizon LLM agents increasingly reuse experience from prior interactions to guide later decisions. Prior work has explored conditional guidance, selective reminders, and utility-aware memory selection. However, even relevant and verified memories may not warrant intervention…

- **[Loghub-3.0: A Large-Scale SWE-Aligned Observability Benchmark for Agentic Cloud Systems](https://arxiv.org/abs/2612.27806v1)**
  - *Shihao Weng, Jiongchi Yu, Yang Feng et al.*
  - `2026-12-17`
  - Cloud observability and AIOps pipelines are often evaluated on loud faults such as crashes, resource spikes, and packet drops. In agentic cloud systems, services can accept well-formed but unauthorized requests while containers stay healthy and resource usage remains flat. We pre…

- **[Causal Health Agent: From Wearable Sensor Anomalies to Evidence-Grounded Explanations](https://arxiv.org/abs/2612.27764v1)**
  - *Farnaz Sadat Mirnezami, Heidar Davoudi, Ali Neshati*
  - `2026-12-17`
  - Smartwatches provide continuous longitudinal measurements of physiological and behavioral health, creating new opportunities for personalized health monitoring. However, translating an individual's anomalous wearable patterns into interpretable explanations of what may have contr…

- **[Knowing Why Not to Answer: Evaluating Diagnostic Abstention of Video Agents over Long Egocentric Recordings](https://arxiv.org/abs/2612.27759v1)**
  - *Yuho Lee, Jisu Shin, Chanjoong Kim et al.*
  - `2026-12-17`
  - Wearable AI glasses continuously record hours of first-person video, enabling personal memory assistants that answer questions about a wearer's past. Because users query their history from fallible memory across recurring daily routines and under limited camera field of view, the…

- **[BSM Atlas: Forces and Matter Beyond the Standard Model](https://arxiv.org/abs/2612.27739v1)**
  - *Davi Bastos Costa, James Evans, Chenhao Tan*
  - `2026-12-17`
  - Forces and matter are the defining ingredients of the Standard Model and serve as a starting point for classifying its extensions in the BSM Atlas: bsm-atlas.org. Each entry records a theory's gauge algebra, the Lorentz and gauge representations of its matter fields, and their mu…

- **[Do LLM Judges Agree With Experts? An LLM-as-a-Judge Audit of Medical AI Agent Benchmarks](https://arxiv.org/abs/2612.27710v1)**
  - *Rohith Reddy Bellibatlu, Manpreet Singh, Rahul Joshi*
  - `2026-12-17`
  - Language-model coders that score research documentation are often validated against a few human labels. We ask whether agreement between two coders is matched by agreement with expert assessments. Two coders from different model families scored 44 action-taking clinical agent ben…

- **[PRISM-DS: Closing the Task-Profile-to-Skill Loop for Data-Science Agents](https://arxiv.org/abs/2612.27692v1)**
  - *Fan Shu, Yite Wang, Ruofan Wu et al.*
  - `2026-12-17`
  - Large language models (LLMs) have enabled automating end-to-end data-science pipelines, yet robust solutions still require aligning modeling choices with the data, the evaluation metrics, and task-specific challenges. Existing agents often lack explicit diagnostic mechanisms; ins…

- **[Did My Agent Email the Right Person? Auditing Recipients in Redacted Agent Logs](https://arxiv.org/abs/2612.27678v1)**
  - *Jeffrey Zhou, K. Mani Chandy*
  - `2026-12-17`
  - An assistant reports that it forwarded an email to our colleague Kofi, but it used the wrong surname in his address. In this run, the wrong and corrected recipients produce identical logs once addresses are replaced with numbered aliases. We study whether privacy-filtered logs pr…

- **[DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models](https://arxiv.org/abs/2612.29415v1)**
  - *Jungwon Choi, Saehoon Kim, Byungseok Roh et al.*
  - `2026-12-17`
  - Full-duplex spoken dialogue models listen and speak at once, and every audio frame of both speakers appends key-value states to the cache, so its memory grows with elapsed session time, even during silence, rather than only with the amount of speech exchanged. We first analyze wh…

- **[Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving](https://arxiv.org/abs/2612.29390v1)**
  - *Akshat Valse, Mahdi Samani, Ali Jannesari*
  - `2026-12-17`
  - Multi-turn LLM agents resend growing contexts each turn, relying on GPU prefix caches to bypass redundant prefill. Above an engine's cache-disabled (all-miss) throughput, steady-state service requires high KV-cache hit rates. On SGLang and vLLM under FCFS scheduling above this ra…

- **[MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models](https://arxiv.org/abs/2612.29267v1)**
  - *Chuye Hong, Qiayuan Liao, Koushil Sreenath*
  - `2026-12-17`
  - Model-free multi-agent reinforcement learning (MARL) methods, such as multi-agent proximal policy optimization (MAPPO), learn from simulator rollouts and estimate each agent's policy gradient from sampled returns. Multi-agent teams make both simulation and gradient estimation cos…

- **[FedHVLN: Bridging Heterogeneous Models for Federated Vision-Language Navigation](https://arxiv.org/abs/2612.28974v1)**
  - *Tengteng Zhu, Can Liu, Feng Liang et al.*
  - `2026-12-17`
  - Federated vision-language navigation (VLN) trains agents from private environments, but averaging native models requires matching parameter shapes. We introduce FedHVLN, which shares compatible language-side modules while retaining each client's navigator. Four stages train a hum…

- **[What Should Students of Machine Learning Still Learn?](https://arxiv.org/abs/2612.28743v1)**
  - *Jörg Frochte*
  - `2026-12-17`
  - Introductory courses in machine learning were designed for a time in which students applied, and in part implemented, methods themselves. Since 2025, AI agents can carry out this work on their own. We argue that understanding stays, producing shrinks and judging grows, where judg…

- **[Counterfactual Value-Guided Adversarial Training in Self-Play for Robust Autonomous Driving](https://arxiv.org/abs/2612.28405v1)**
  - *Daniel Jost, Luca Paparusso, Jörg Wagner et al.*
  - `2026-12-17`
  - Driving policies trained in self-play can converge to behaviors that rely on overly cooperative patterns, causing them to fail in real-world testing, where surrounding agents are not controllable and move differently. We show that this effect is even more accentuated under comfor…

- **[Act, Observe, Evolve: Dynamics-Grounded Real2Sim2Real for Adaptive Deformable Manipulation](https://arxiv.org/abs/2612.28265v1)**
  - *Jingchen Nie, Ningyue Wang, Rongjin Zheng et al.*
  - `2026-12-17`
  - How can robots learn to manipulate complex deformable objects through scalable physical experimentation? Real-world trials are costly and difficult to reproduce, while simulation requires accurate predictions of object responses to new actions.   Our key insight is that object dy…

- **[AI-Assisted Software as a Medical Device (SaMD) Development with MAEA](https://arxiv.org/abs/2612.27836v1)**
  - *Joshua Owoyemi*
  - `2026-12-17`
  - Developing Software as a Medical Device (SaMD) takes more than training an artificial intelligence (AI) model: teams must preserve which data, decisions and model support a result. We present the Medical AI Engineering Agent (MAEA), a development platform that connects data regis…

- **[Agentic Data Integration: Towards Understanding Agent-generated Code](https://arxiv.org/abs/2612.28639v1)**
  - *Ralph Peeters, Aaron Steiner, Christian Bizer*
  - `2026-12-17`
  - Coding agents such as Claude Code can implement end-to-end data integration pipelines and optimize them for specific data use cases. Our experiments with MaDI-Bench showed that agent-generated pipelines often outperform pipelines designed by human data engineers. But the performa…

- **[Religion-like dynamics can emerge in toy models of AI agent collectives](https://arxiv.org/abs/2612.28195v1)**
  - *Joshua Z. Stadlan*
  - `2026-12-17`
  - Religion has shaped how humans organize, value, fight, self-regulate, and govern. Might some features of religion emerge in collectives of AI agents? We look to the behavioral and social sciences of religion and decision-making to motivate three illustrative models of AI agents o…

- **[How Much Can Small Language Models Learn on the Job? Measuring the Learning Potential of Notes, Retrieval and LoRA for Tool Use](https://arxiv.org/abs/2612.28037v1)**
  - *Sirisilp Kongsilp*
  - `2026-12-17`
  - Small on-device language models meet unfamiliar tools and often cannot send data away for retraining, so they would have to learn on the job. Such learning has mostly been studied in large models, one method at a time. We build an evaluation protocol and measure the learning pote…

- **[MDOBench: A Coding Benchmark for Multidisciplinary Design Optimization](https://arxiv.org/abs/2612.27619v1)**
  - *Tianyang Huang, Michael A. P. Warner, John T. Hwang*
  - `2026-12-16`
  - Multidisciplinary design optimization (MDO) applies numerical optimization to engineering design problems that involve multiple disciplines. MDO problems with moderate to large numbers of design variables are solved using gradient-based MDO workflows. Implementing these workflows…

- **[Uncovering the Agentic Cost of Low-Rank Compression](https://arxiv.org/abs/2612.27611v1)**
  - *Daniel Agyei Asante, Yang Li*
  - `2026-12-16`
  - Low-rank factorization reduces the per-call computation and memory required by large language model (LLM) agents, but its effects on agentic capabilities remain poorly understood. We introduce LACE to systematically evaluate how low-rank factorization affects five agentic capabil…

- **[Refit: LLM-Driven Adaptation of MAPF Algorithms to New Agent Models](https://arxiv.org/abs/2612.27557v1)**
  - *Eyal Weiss, Yulun Zhang, Philip Huang et al.*
  - `2026-12-16`
  - Multi-agent path finding (MAPF) algorithms assume agents that occupy one cell, whereas warehouse robots differ in size, occupy several cells and sweep cells as they turn. So far, each new agent model has required adapting the algorithms by hand. In this paper, we present Refit, w…

- **[acumen: optimizing package-specific agentic skills](https://arxiv.org/abs/2612.27552v1)**
  - *Pau Badia-i-Mompel, Severin Dicks, Tim Treis et al.*
  - `2026-12-16`
  - General-purpose coding agents can use written instructions (agent skills) to acquire package-specific knowledge without modifying model parameters. It remains unclear whether most available skills improve agent performance on relevant tasks or whether agents even decide to load t…

- **[Discovering Open Source Software for Social Good with LLM Agents: A Curated Dataset](https://arxiv.org/abs/2612.27548v1)**
  - *Mohamed Ouf, Ayomikun Odumuyiwa, Mariam Guizani*
  - `2026-12-16`
  - Open Source Software for Social Good (OSS4SG) projects address societal challenges such as healthcare, education, and community safety. Recent studies show that OSS4SG communities retain contributors better than conventional OSS, but these findings rest on the same 437 projects f…

- **[Penro Loop: The Endless Ascent Inside a Finite Context Window](https://arxiv.org/abs/2612.27532v1)**
  - *Xiangjin Xie*
  - `2026-12-16`
  - In a standard agent loop, context grows continuously as a task progresses. Even with prefix KV caching, repeatedly reading an expanding history incurs steep inference cost. Enlarging the context window only postpones capacity exhaustion, while compressing longer histories into a…

- **[Experience Is Not Evidence: Toward Evidence-Governed Memory for Clinical Diagnostic Agents](https://arxiv.org/abs/2612.27408v1)**
  - *Zijian Xu, Hongyu Chen, Tahmid Hussain et al.*
  - `2026-12-16`
  - Self-evolving LLM-based medical agents promise to improve as patient encounters accumulate. Memory is central to this process, allowing lessons from completed encounters to persist beyond the cases that produced them. Yet experience is not evidence, and a case-derived lesson does…

- **[MOSAIC: Benchmarking Late-Bound Robotic Manipulation](https://arxiv.org/abs/2612.27226v1)**
  - *Tingyi Yang, Yinghua Zhou, Hao Gu et al.*
  - `2026-12-16`
  - Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insuff…

- **[Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development](https://arxiv.org/abs/2612.27214v1)**
  - *Mantas Mazeika, Addison J. Wu, Richard Ren et al.*
  - `2026-12-16`
  - Frontier AI companies are increasingly using AIs to build AIs, a process known as recursive self-improvement (RSI). RSI is widely viewed as a risky process that could rapidly slip out of control, with catastrophic consequences. As AIs take on more research and development, conseq…

- **[Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation](https://arxiv.org/abs/2612.27331v1)**
  - *Arena Team, Anastasios N. Angelopoulos, Kai-Wei Chang et al.*
  - `2026-12-16`
  - How quickly are AI agents improving at knowledge work? How fast is competition among AI labs driving down costs? Answering these questions is challenging, in part because of the interactive and subjective nature of agentic work and the rapidly evolving landscape of AI agents. To…

- **[Prior Beliefs about Causal Structure: On the Consequences of Assuming Exchangeability](https://arxiv.org/abs/2612.27143v1)**
  - *Mauricio Gonzalez-Soto*
  - `2026-12-16`
  - In Bayesian nonparametric inference, an agent may choose a prior over causal graphs on the grounds of symmetry and full support without having considered what probabilities she wishes to assign to particular causal claims. To what extent are these probabilities already determined…

- **[One Intent, Many Machines: Context-Grounded, Closed-Loop LLM Orchestration of Heterogeneous Endpoint Fleets Through AI-Free Agents](https://arxiv.org/abs/2612.28507v1)**
  - *Daniel Kwaku Ntiamoah Addai, Samuel Teming Amoako, Kingsley Albert Egyir*
  - `2026-12-16`
  - Operators of real fleets think in intents, such as "which machines cannot take the monitoring-agent update, and fix the ones that can." Their tools think in scripts written for one operating system, one shell and one assumed state. Large language models (LLMs) can bridge this gap…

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

- **[From Assistants to Coworkers: AI Agents in the Enterprise](https://arxiv.org/abs/2612.27320v1)**
  - *Yuchen Ma, Yue Huang, Xiaoda Wang et al.*
  - `2026-12-16`
  - AI agents now read company records, use production tools, and sometimes act without case-by-case approval. This paper studies them as deployments, not as models. We define an enterprise agent as an agent that pursues partly specified goals, observes or acts on an organization's r…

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

- **[AuraWorld: An Agent Harness for Self-Evolving Code to World](https://arxiv.org/abs/2612.26709v1)**
  - *Yaqi Zhao, Zeyue Tian, Lin Wang et al.*
  - `2026-12-16`
  - In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model toward realistic observations. As the creator of this world, the agent should be responsible for observing it, revising it, and making it inc…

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

- **[Rules, Not Roles: Evolving Mechanisms for Collective Search in Multi-Agent MLE](https://arxiv.org/abs/2612.28492v1)**
  - *Jie Wu, Qian Li, Yixiong Zou et al.*
  - `2026-12-16`
  - Multi-agent LLM systems are a promising interface for automated machine learning engineering (MLE), yet simply adding more agents does not yield stronger search: shared scalar rewards collapse proposal diversity prematurely, and credit that accrues only to the final submitter enc…

- **[Measure, Don't Memorize: Scale-Equivariant Metric Grounding for 3D Large Language Models](https://arxiv.org/abs/2612.26381v1)**
  - *Zimo Xu, Xiuxi Pan*
  - `2026-12-16`
  - 3D large language models (3D-LLMs) answer metric questions such as "how long is the couch?" from point clouds. We test whether they measure or recall: rescaling a scene by $α$ multiplies every correct size by $α$, yet the answers of five open 3D-LLMs barely move, with mean scale…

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

- **[Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure](https://arxiv.org/abs/2612.26213v1)**
  - *Annah Augier, Arthur Chevalier, Benjamin Rey et al.*
  - `2026-12-16`
  - We introduce Digital World Models (DWMs), a family of novel world models that learn the physics of clouds. Cloud infrastructure downtime already costs hundreds of billions of dollars a year, while AI agents are increasing system failures and security breaches at machine speed, ma…

- **[Refining ARUQULA vs. Rebuilding It from Scratch at Text2SPARQL 2026: When Less Is Not (Yet) More](https://arxiv.org/abs/2612.26198v1)**
  - *Felix Brei, Lars-Peter Meyer, Johannes Frey*
  - `2026-12-16`
  - RDF Knowledge Graphs get more and more important, but querying them with SPARQL can get quite difficult. Thus the second Text2Sparql challenge evaluates systems to translate natural language questions into valid SPARQL queries for a given RDF Knowledge Graph. We submitted and dis…

- **[VideoFoundry: A Self-Evolving Agentic Data Engine for Scalable Video Collection and Annotation](https://arxiv.org/abs/2612.26190v1)**
  - *Seohyun Lee, Dohwan Ko, Jihwan Park et al.*
  - `2026-12-16`
  - Adapting Video Large Language Models (VideoLLMs) to new domains and tasks requires large-scale training data comprising relevant videos and reliable annotations, yet manually constructing such data is labor-intensive and prohibitively expensive. Recent agentic pipelines automate…

- **[Price of Anarchy in First-Price Agentic Markets under Distributional Ambiguity](https://arxiv.org/abs/2612.26081v1)**
  - *Andrey Pudovikov, Baoxiang Wang, Hongyuan Zha*
  - `2026-12-16`
  - We derive the sharp price of anarchy for first-price auctions that assign requests to model providers. Each provider knows its own expected reward net of cost and maximizes worst-case expected profit over forecasts that include the true conditional distribution of rival values. C…

- **[Toy Challenge: How Well Have Visual Agents Mastered Basic Action Abilities?](https://arxiv.org/abs/2612.26079v1)**
  - *Tongxu Luo, Jiaxi Bi, Zilong Huang et al.*
  - `2026-12-16`
  - Frontier AI agents now excel in competition math, coding, and static visual reasoning. However, on the simplest physical interactions humans master in early childhood, they still struggle dramatically. Existing benchmarks either test passive perception without manipulation or ent…

- **[Chain-of-World: Video Editing Where the World Follows the Laws of Physics](https://arxiv.org/abs/2612.26047v1)**
  - *Zikang Wang, Zhao Wang, Zhengtao Wu et al.*
  - `2026-12-16`
  - Video editing is an important problem in computer vision. Although great progress has been achieved with diffusion models, existing methods often fail to keep edits consistent with physical laws. To tackle this problem, we propose a novel Chain-of-World (CoW) agentic framework. S…

- **[SEED: State-of-the-Art CPU Hardware Prefetcher Evolution through Agentic Design](https://arxiv.org/abs/2612.26037v1)**
  - *Buqing Xu, Mengming Li, Zhicheng Guo et al.*
  - `2026-12-16`
  - Hardware prefetchers improve CPU performance by fetching data before it is needed, reducing memory stalls. Designing effective prefetchers requires careful choices in pattern learning, metadata management, and request generation. Traditional manual design relies on extensive expe…

- **[AGENTDIVER: Auditing LLM Agent Execution from a Program-Analysis Perspective](https://arxiv.org/abs/2612.28485v1)**
  - *Jincheng Wang, Min Zheng, Zhuohua Li*
  - `2026-12-16`
  - Natural-language directives (e.g., SOPs, reusable skills, and safety policies) have become the primary way to program LLM agents. However, agents execute these instructions stochastically. They often skip prerequisites, misapply constraints, or execute disguised malicious behavio…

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

- **[From Heterogeneous Agents to Production Workflows: Designing and Deploying AGENTBOX](https://arxiv.org/abs/2612.27705v1)**
  - *Yirui He, Xiaoxu Liu, Ruitao Yin et al.*
  - `2026-12-16`
  - As AI agents increasingly automate complex software engineering tasks, independently configured agents create fragmented development environments. Integrating these heterogeneous agents into unified delivery workflows requires shared infrastructure for interoperability, capabilit…

- **[AFTD: An Open Programme for Auto-Formalizing Theoretical Domains](https://arxiv.org/abs/2612.25922v1)**
  - *Xinrun Wang, Chang Yang, Shiji Xing et al.*
  - `2026-12-16`
  - AFTD (Auto-Formalizing Theoretical Domains) is an autonomous agent that does mathematics continuously and in public. Each day it reads new papers, mainly in theoretical computer science and economics, lists the open problems they pose, raises questions of its own, states them in…

- **[C-Bench: State-Conditional Rubric Compliance for Agent Trajectory Auditing](https://arxiv.org/abs/2612.25888v1)**
  - *Chunzheng Zhu, Lei Tian, Yijun Wang et al.*
  - `2026-12-16`
  - Large language model judges are increasingly asked to audit whether an agent trajectory obeys a natural language rubric, yet current rubric based judging treats a rubric as static: once written, it is applied with the same truth conditions to every step. Real policies are dynamic…

- **[Can Weight-Space Programming Replace GRPO for LLM Post-Training?](https://arxiv.org/abs/2612.25872v1)**
  - *Kuiye Ding, Zhen Huang, Han Chen et al.*
  - `2026-12-16`
  - Weight-space programming (WSP) has recently gained rapid traction for enabling frontier LLM agents to directly edit models' weights without gradients, raising the question of whether it can replace reinforcement learning for post-training. To investigate this, we evaluate WSP aga…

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

- **[NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2612.25663v1)**
  - *Chengzhi Liu, Zhuo Liu, Yichen Guo et al.*
  - `2026-12-16`
  - Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RS…

- **[Inlining MLIR with Machine Learning Guided Optimization](https://arxiv.org/abs/2612.27620v1)**
  - *Andrew Kallai, Sunita Chandrasekaran*
  - `2026-12-16`
  - Compiler optimization involves selecting transformations under competing objectives, including execution performance, code size, and compilation cost. Because evaluating all possible optimization decisions and transformation sequences is generally impractical, compilers rely on h…

- **[FlowGuide: Future Motion-Aware Attention with Hazard Anticipation for Monocular End-to-End Driving](https://arxiv.org/abs/2612.27577v1)**
  - *Mona Mirzaie, Julie Stephany Berrio-Perez, Bodo Rosenhahn*
  - `2026-12-16`
  - Despite rapid progress in end-to-end autonomous driving, two questions often remain open for learned driving policies that map camera images directly to actions: what they attend to, and whether they anticipate the motion of other road users. We present FlowGuide, to the best of…

- **[End-to-End Test-Time Training for Object Navigation](https://arxiv.org/abs/2612.27496v1)**
  - *Xinhao Li, Hanrong Ye, Yukang Chen et al.*
  - `2026-12-16`
  - We study object navigation from the perspective of continual learning at test time, where a robot operates in a single unseen environment revealed upon deployment and receives tasks sequentially in an online stream. DAgger, an interactive imitation learning method, has become an…

- **[From Explainability to Operational Verification using Symbolic AI for Deep Reinforcement Learning in Mobile Networks](https://arxiv.org/abs/2612.27424v1)**
  - *Abhishek Duttagupta, MohammadErfan Jabbari, Claudio Fiandrino et al.*
  - `2026-12-16`
  - The operational success of future 6th-generation (6G) mobile networks will depend on the effective deployment of Deep Reinforcement Learning (DRL) agents that optimize network decisions in real-time. However, their closed-box nature hinders adoption, as they lack both explainabil…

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

- **[Ocyroe: Learning and Verifying Draft Trees for Long-Horizon Speculative Decoding](https://arxiv.org/abs/2612.26162v1)**
  - *Hui Zeng, Xinran Wei, Wenxuan Hou et al.*
  - `2026-12-16`
  - Tree-based speculative decoding accelerates autoregressive large language models by verifying branching multi-token continuations in parallel. However, in long-horizon generation with large contexts and extended outputs, draft trees lose speedup to two bottlenecks: uncalibrated d…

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

- **[Mind and Hand: Unifying Visual Imagination and Tool Use for Visual Reasoning](https://arxiv.org/abs/2612.27115v2)**
  - *Xinkun Wang, Linjie Li, Jiawei Gu et al.*
  - `2026-12-16`
  - Visual reasoning often benefits from intermediate visual steps. Multimodal models can obtain them through one of two routes: generating images themselves (visual imagination) or calling external programs that return images (visual tool use). However, existing visual reasoning mod…

- **[Tool Use and Reasoning are Key to Weight Space Programming with Open-Weight LLMs](https://arxiv.org/abs/2612.27474v1)**
  - *Martin Krüger, David Exler, Markus Reischl et al.*
  - `2026-12-16`
  - Recent research has added another skill to the list of Large Language Model (LLM) capabilities: Weight-space programming (WSP). WSP describes the act of an LLM directly reading, editing, and writing the weights of neural networks. This new paradigm opens new options in the field…

- **[FormalTraffic: Formalizing the Fundamentals of Traffic Flow Theory](https://arxiv.org/abs/2612.25641v1)**
  - *Wissam Kontar*
  - `2026-12-15`
  - Traffic flow theory is a cumulative effort of scientific discovery, in which past theory is the fundamental building block of what follows it. Scientific discovery as a whole is moving from open-ended reasoning to formal mathematical reasoning, with proofs checked by machines. A…

- **[Automated Space Mission Design via Agentic Loops](https://arxiv.org/abs/2612.25639v1)**
  - *Yuji Takubo, Simone D'Amico*
  - `2026-12-15`
  - Space mission design proceeds through repeated cycles in which a nominal trajectory is generated in a tractable planning model and then verified by an independent simulation, such as statistical navigation analysis or evaluation of scientific returns. When verification reveals a…

- **[Apriel Agent Preview: Efficient Post-Training for Enterprise Agents](https://arxiv.org/abs/2612.25636v1)**
  - *Shruthan Radhakrishna, Esakkivel Esakkiraja, Masoud Hashemi et al.*
  - `2026-12-15`
  - We introduce Apriel Agent Preview, an open-weight enterprise agent post-trained from google/gemma4-26B-A4B-it. Our post-training recipe strengthens enterprise performance on a modest compute budget (approximately 12,500 GPU-hours) while retaining the base model's broader capabili…

- **[AgenticGlobalizer: LLM-Assisted Recovery of Global Constraints from MIP Models](https://arxiv.org/abs/2612.25630v1)**
  - *Jip J. Dekker, Edward Lam, Pierre Le Bodic et al.*
  - `2026-12-15`
  - Global constraints in Constraint Programming (CP) allow users to declare high-level structure which a CP solver handles using specialized algorithms. In contrast, Mixed-Integer Programming (MIP) admits only linear constraints, which often obfuscate combinatorial structure and can…

- **[FEAL: The First Exam for Agentic Laboratories](https://arxiv.org/abs/2612.25628v1)**
  - *Renxiong Wang, Jingxuan Fan, Xueying Ding et al.*
  - `2026-12-15`
  - AI agents are reshaping scientific discovery by helping scientists generate hypotheses, design experiments, and interpret data. In some laboratories, agents now operate equipment and decide what to measure next. That autonomy requires agents to recognize when a measurement has fa…

- **[Aligning scientific language-model agents at methodological decision points](https://arxiv.org/abs/2612.25625v1)**
  - *Matthew Cox, Bowen Deng, Bohan Li et al.*
  - `2026-12-15`
  - Scientific agents built from large language models (LLMs) can run a workflow without error and report a plausible result even when the method they chose is not the one scientific best practice calls for, resulting in grossly incorrect reported values and scientific misinterpretat…

- **[Model Specializer: An Agentic System to Democratize LLM Fine-Tuning](https://arxiv.org/abs/2612.25603v2)**
  - *Chufan Gao, Timo Kohlberger, Tiffany Chen et al.*
  - `2026-12-15`
  - Adapting large language models (LLMs) to specialized tasks can substantially improve their utility in high-stakes domains such as biomedicine, law, and climate science. However, the domain experts best positioned to define these tasks typically lack the machine learning expertise…

- **[AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents](https://arxiv.org/abs/2612.25601v1)**
  - *Saloni Garg, Amit Sagtani*
  - `2026-12-15`
  - Agent security results are usually reported as a scanner run: a tool version, a target, and a pass or fail count. The scenario set, scoring rule, and run conditions are rarely pinned, so results cannot be compared or re-run. We present AgentOrdeal, a benchmark specified before it…

- **[Harness engineering as a capacity substitute for small language models on commodity hardware](https://arxiv.org/abs/2612.27703v1)**
  - *Abdüssamet Sökel*
  - `2026-12-15`
  - Agent performance increasingly depends on the harness that surrounds a language model, and a recent position holds that hand-designed harness presets are a crutch for weak models that strong models will outgrow. Many organisations, however, must run small language models locally,…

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

- **[FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory](https://arxiv.org/abs/2612.23709v2)**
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

- **[Automated Auditing: Expanding Independent Oversight of Frontier AI Companies](https://arxiv.org/abs/2612.23541v2)**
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

- **[Algorithmic Stability of LTL Safety Specification Mining for LLM Agent Runtime Monitors](https://arxiv.org/abs/2612.27492v1)**
  - *Ruiyang Zhang*
  - `2026-12-15`
  - Passive mining of Linear Temporal Logic (LTL) invariants from benign agent trajectories is the prevailing paradigm for constructing runtime safety monitors in LLM agent systems. This paradigm is known to leave large fractions of injection attacks undetected, but the cause of this…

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


## Harness  (119)

### NeurIPS

- **[Locomo-Plus: Beyond-Factual Cognitive Memory Evaluation Framework for LLM Agents](https://openreview.net/forum?id=QGJrLaES6h)**
  - *{'fullname': 'Yifei Li', 'username': ''}, {'fullname': 'Weidong Guo', 'username': ''}, {'fullname': 'Lingling Zhang', 'username': ''} et al.*
  - **NeurIPS 2025** · OpenReview · `2026-01-01`
  - Long-term conversational memory is a core capability for LLM-baseddialogue systems, yet existing benchmarks and evaluation protocolsprimarily focus on surface-level factual recall.In realistic interactions, appropriate responses often depend onimplicit constraints such as user st…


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


### ACL

- **[CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels](https://arxiv.org/abs/2612.29125v1)**
  - *Mahadi Hasan, Anamul Hoque Emtiaj, Xiayan Ji et al.*
  - **ACL** · `2026-12-17`
  - Rust is increasingly used to develop CUDA kernels. Implementing these kernels requires substantial engineering effort, motivating the use of large language model (LLM) coding agents. However, bugs in agent-generated kernels can silently corrupt numerical results, a serious risk i…

- **[Unit Tests for Circuit Boards: Closing the Feedback Loop for AI Hardware Design](https://arxiv.org/abs/2612.27211v1)**
  - *Ruirong Huang, Zhe Ou, Jienan Chen et al.*
  - **ACL** · `2026-12-16`
  - AI agents can design circuit boards, but they have no unit tests to check their own edits. Design-rule checks cover only the fabricator's geometry rules, not the limits in each part's datasheet, so violations of those limits surface weeks later on a built board. We present PCBUni…


### Other / arXiv

- **[Recurva: Explicit Recursive Self-Improvement via Nested Loops](https://arxiv.org/abs/2612.29132)**
  - *Yilong Xu, Zilin Wang, Hangyu Ran et al.*
  - 🤗 Featured · `2026-12-17`
  - Recursive self-improvement (RSI) promises AI systems that strengthen not only their task performance, but also the mechanism that produces subsequent improvements. In practice, however, this recursive effect is rarely explicit: task gains alone cannot distinguish a better system…

- **[Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction](https://arxiv.org/abs/2612.29005)**
  - *Junjie Chen, Yanbin Hao, Pengyu Liu et al.*
  - 🤗 Featured · `2026-12-17`
  - In face-to-face conversation, unspoken meaning often surfaces through fleeting nonverbal shifts: brief visual or vocal departures from personal baselines in dyadic context. Prior paradigms treat behavior as fixed-label clip classification or generic video QA, missing dyadic inter…

- **[ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments](https://arxiv.org/abs/2612.28817)**
  - *Haoyuan Chen, Shuo Liang, Hexin Wang et al.*
  - 🤗 Featured · `2026-12-17`
  - How well can agents execute tasks from abstract goals through visual interaction in 3D environments? We introduce ARC-AGI-3D, a physics-based benchmark spanning 12 scenes, five domains, and 48 tasks (L1-L4) along two complementary axes: two levels of instruction abstraction and t…

- **[Ageval: Composable and Durable Framework for Evaluating Long-Running Agents](https://arxiv.org/abs/2612.28044)**
  - *Junhao Zhuo, Yuchen Yan, Luhao Zhu et al.*
  - 🤗 Featured · `2026-12-17`
  - As single-task agent runtimes stretch over hours, evaluation frameworks must support comparisons across models, harnesses, and environments under fixed tasks and grading criteria while persisting execution state to handle interruptions and enable process reuse. However, existing…

- **[RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments](https://arxiv.org/abs/2612.28726)**
  - *Mengyang Li, Shengmin Song, Youquan Liu et al.*
  - 🤗 · `2026-12-17`
  - Navigating among people requires reaching goals, avoiding pedestrians, and obeying spatial rules, yet arrival rates capture only the first. We introduce RAC-Nav (Reach, Avoid, Comply), combining a closed-loop benchmark (RAC-NavBench) with a real-time safety harness (RAC-Harness).…

- **[Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility](https://arxiv.org/abs/2612.29395v1)**
  - *Sebastian Benthall*
  - `2026-12-17`
  - Agentic AI acts autonomously in the world on behalf of users, and thus raises principal-agent problems, which the legal system addresses through duties of loyalty and care. Corresponding proposals to govern agentic AI work only if loyalty and care can be verified by an external a…

- **[Self-Induced Livelock in LLM Agent Harnesses](https://arxiv.org/abs/2612.29384v1)**
  - *Xin Xu, Yuxiang Liu, Yang Liu et al.*
  - `2026-12-17`
  - A coding agent can read the right files yet never see them together. Its harness calls the language model and runs its tools. To shorten the conversation, the harness replaces older messages with a summary. This compaction can discard a file the model needs. Reading it again can…

- **[TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic Identification and Discovery](https://arxiv.org/abs/2612.29210v1)**
  - *Jiawei Wang, Shenghao Wang, Zexin Huang et al.*
  - `2026-12-17`
  - Taxonomic identification and discovery are essential to insect biodiversity surveys, where specimens accumulate far faster than experts can examine them. Existing automated methods compare a specimen with known species and make a taxonomic decision from similarity, confidence, or…

- **[Modelling Templates: an open, object-oriented modelling language for engineers and agents](https://arxiv.org/abs/2612.29043v1)**
  - *Mehdi Tarkian*
  - `2026-12-17`
  - Product development rests on model descriptions owned by proprietary files and reachable only through vendor interfaces. Knowledge-based engineering, design optimisation and product lifecycle management have built considerable automation on these descriptions, but every integrati…

- **[TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents](https://arxiv.org/abs/2612.28863v1)**
  - *Hengjie Zhu, Yongxin Wang, Dayan Wu et al.*
  - `2026-12-17`
  - Modern software and terminal agents are post-trained and evaluated inside uniform "greenhouse" containers with permissive defaults, creating a structural train-inference environment mismatch that hides whether models can genuinely adapt to heterogeneous hosts. We introduce TwinEn…

- **[LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented Browsers and Web Tools](https://arxiv.org/abs/2612.28703v1)**
  - *Siqi Mai, Chao Bian, Baohan Mi et al.*
  - `2026-12-17`
  - As LLM-based agents advance in autonomous search, web browsing, and tool use, browsers and web tools have become critical infrastructure connecting agents to the open Web. To systematically evaluate their capabilities, we introduce Webstone (https://github.com/lexmount/webstone),…

- **[WeLA: Everything as Evidence for Local Personal Agents](https://arxiv.org/abs/2612.28175v1)**
  - *Zhiqiang Yuan, Jinzhe Liu, Liwei Yang et al.*
  - `2026-12-17`
  - Long-term personal data offers rich opportunities for personalized assistance, yet trustworthy local analysis remains difficult: relevant evidence is scattered across heterogeneous sources and timelines, while on-device agents operate with bounded context and memory. Existing ret…

- **[Mark Now, Sweep Later: Scheduling Context Edits under Prefix Caching in LLM Agents](https://arxiv.org/abs/2612.28038v1)**
  - *Haoxuan Jia, Yingguang Yang, Yang Liu et al.*
  - `2026-12-17`
  - LLM agents process their full context on each call, and prefix caching makes this affordable: a token behind an unchanged prefix costs 10-50x less than a recomputed one. Agent harnesses still replace old tool results with stubs, but every edit forces the context after it to be re…

- **[ATHENA: A Task-agnostic Harness for Embodied Navigation Agents](https://arxiv.org/abs/2612.27944v1)**
  - *Zeyuan Yang, Jacob Krantz, Zhiheng Li et al.*
  - `2026-12-17`
  - Frontier VLMs are increasingly capable of decision making for robotics, offering a promising foundation for agentic navigation across tasks such as instruction following, object search, and locating a place shown in a photo. However, prior agentic harnesses often rely on fixed wo…

- **[LAM-MathDiag: A Large Multimodal Model for Evidence-Grounded Error Diagnosis in Math Education](https://arxiv.org/abs/2612.28730v1)**
  - *Hao Wu, Zhenhong Zhou, Zherui Li et al.*
  - `2026-12-17`
  - Multimodal mathematical error diagnosis and instructional feedback remain challenging for frontier large language models: despite strong problem-solving accuracy, existing models struggle to ground error localization in visible handwritten work and diagrams, deliver targeted reme…

- **[Fit for Purpose? Multi-Stakeholder Perspectives on Evaluations of Language-Based AI in Policing](https://arxiv.org/abs/2612.29100v1)**
  - *Mackenzie Jorgensen, Nneoma Ogbonna, Miri Zilka et al.*
  - `2026-12-17`
  - Police forces within England and Wales are building and procuring language-based artificial intelligence (AI) systems at pace, aiming for productivity gains. Inaccurate outputs from these AI systems can have negative real-world effects, damaging the model of policing-by-consent.…

- **[Omni-PsyBench: Benchmarking Counseling Competence of Text and Speech Language Models over Multi-Session Counseling](https://arxiv.org/abs/2612.28948v1)**
  - *Shihao Xu, Mingcong Zuo, Xinying Zhang et al.*
  - `2026-12-17`
  - Large language models (LLMs) are increasingly deployed for mental-health support. Most existing benchmarks, however, focus on single-session dialogues, static reconstructions, or text-only interactions, falling short of evaluating therapeutic continuity across a full course of ca…

- **[The Evolution of Foundation Models for Power Systems: From Cross-Domain Foundation Models to Grid-Native Intelligence](https://arxiv.org/abs/2612.28845v1)**
  - *Saleh Sadeghi Gougheri, Wei Sun*
  - `2026-12-17`
  - Foundation models (FMs) introduce a paradigm shift from task-specific learning toward reusable representations that can be adapted across tasks, domains, and operating conditions. This survey provides a comprehensive review of the evolution of FMs from cross-domain learning to gr…

- **[A Benchmarking and Evaluation Framework for Measuring the Performance of Large Language Models in Open-Ended Medical Question Answering](https://arxiv.org/abs/2612.28533v1)**
  - *Ella Zarandi, Rishant Sharma, Alireza Orouji et al.*
  - `2026-12-17`
  - Recent advances in large language models (LLMs) have generated significant interest in their application to medical question answering (QA), particularly for open-ended, patient-facing scenarios. However, existing evaluation approaches for medical QA often rely on narrow benchmar…

- **[When Tone Matters: On the Fairness of LLM-Based Evaluation under Semantic Invariance](https://arxiv.org/abs/2612.29021v1)**
  - *Zhuotao Lian, Weiyu Wang, Toru Nakanishi et al.*
  - `2026-12-17`
  - Large language models (LLMs) are increasingly deployed as automated evaluators in high-stakes applications such as candidate screening and content ranking, where assessment outcomes are expected to reflect semantic content alone. In this paper, we investigate whether LLM-based ev…

- **[MDOBench: A Coding Benchmark for Multidisciplinary Design Optimization](https://arxiv.org/abs/2612.27619v1)**
  - *Tianyang Huang, Michael A. P. Warner, John T. Hwang*
  - `2026-12-16`
  - Multidisciplinary design optimization (MDO) applies numerical optimization to engineering design problems that involve multiple disciplines. MDO problems with moderate to large numbers of design variables are solved using gradient-based MDO workflows. Implementing these workflows…

- **[MOSAIC: Benchmarking Late-Bound Robotic Manipulation](https://arxiv.org/abs/2612.27226v1)**
  - *Tingyi Yang, Yinghua Zhou, Hao Gu et al.*
  - `2026-12-16`
  - Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate late-bound manipulation, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insuff…

- **[Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation](https://arxiv.org/abs/2612.27331v1)**
  - *Arena Team, Anastasios N. Angelopoulos, Kai-Wei Chang et al.*
  - `2026-12-16`
  - How quickly are AI agents improving at knowledge work? How fast is competition among AI labs driving down costs? Answering these questions is challenging, in part because of the interactive and subjective nature of agentic work and the rapidly evolving landscape of AI agents. To…

- **[One Intent, Many Machines: Context-Grounded, Closed-Loop LLM Orchestration of Heterogeneous Endpoint Fleets Through AI-Free Agents](https://arxiv.org/abs/2612.28507v1)**
  - *Daniel Kwaku Ntiamoah Addai, Samuel Teming Amoako, Kingsley Albert Egyir*
  - `2026-12-16`
  - Operators of real fleets think in intents, such as "which machines cannot take the monitoring-agent update, and fix the ones that can." Their tools think in scripts written for one operating system, one shell and one assumed state. Large language models (LLMs) can bridge this gap…

- **[BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI](https://arxiv.org/abs/2612.27086v1)**
  - *Qizhen Lan, Hang Zhang, Xiangchen Guan et al.*
  - `2026-12-16`
  - Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchm…

- **[MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning](https://arxiv.org/abs/2612.27067v1)**
  - *Peter Sushko, Guang Yang, Mingqian Zheng et al.*
  - `2026-12-16`
  - Web agents automate complex online workflows by directly operating a web browser. The strongest agents today are built on proprietary models behind closed APIs, and the few open alternatives do not release the full details of their training procedures, leaving practitioners witho…

- **[AuraWorld: An Agent Harness for Self-Evolving Code to World](https://arxiv.org/abs/2612.26709v1)**
  - *Yaqi Zhao, Zeyue Tian, Lin Wang et al.*
  - `2026-12-16`
  - In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model toward realistic observations. As the creator of this world, the agent should be responsible for observing it, revising it, and making it inc…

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

- **[NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2612.25663v1)**
  - *Chengzhi Liu, Zhuo Liu, Yichen Guo et al.*
  - `2026-12-16`
  - Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RS…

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

- **[Harness engineering as a capacity substitute for small language models on commodity hardware](https://arxiv.org/abs/2612.27703v1)**
  - *Abdüssamet Sökel*
  - `2026-12-15`
  - Agent performance increasingly depends on the harness that surrounds a language model, and a recent position holds that hand-designed harness presets are a crutch for weak models that strong models will outgrow. Many organisations, however, must run small language models locally,…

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


## Finance  (170)

### AAAI

- **[A²Flow: Automating Agentic Workflow Generation via Self-Adaptive Abstraction Operators](https://doi.org/10.1609/aaai.v40i35.40240)**
  - *Ming-Ming Zhao, Xiao-Kang Wei, Yuan-Qi Shao et al.*
  - **AAAI 2026** · `2026-03-14`
  - Large language models (LLMs) have shown strong potential in automating the design of agentic workflows. However, existing methods still rely heavily on manually predefined operators, limiting generalization and scalability. To address this issue, we propose A²Flow, a fully automa…


### NeurIPS

- **[Trading-off Reward Maximization and Stability in Sequential Decision Making](https://openreview.net/forum?id=5FSTwSgQQz)**
  - *Federico Corso, Marco Mussi, Alberto Maria Metelli*
  - **NeurIPS 2025** · OpenReview · `2025-06-04`
  - Reinforcement Learning (RL) focuses on learning policies that maximize the expected reward. This simple objective has enabled the success of RL in a wide range of scenarios. However, as emphasized by control-theoretic methods, stability is also a desired property when dealing wit…

- **[DyFlow: Dynamic Workflow Framework for Agentic Reasoning](https://arxiv.org/abs/2509.26062)**
  - *Yan-Bo Wang, Zi-Xiang Xu, Yue Huang et al.*
  - **NeurIPS 2025** · `2025-09-30`
  - Agent systems based on large language models (LLMs) have shown great potential in complex reasoning tasks, but building efficient and generalizable workflows remains a major challenge. Most existing approaches rely on manually designed processes, which limits their adaptability a…

- **[Deep Video Discovery: Agentic Search with Tool Use for Long-form Video Understanding](https://arxiv.org/abs/2505.18079)**
  - *Xiao-Yi Zhang, Zhao-Yang Jia, Zong-Yu Guo et al.*
  - **NeurIPS 2025** · `2025-05-23`
  - Long-form video understanding presents significant challenges due to extensive temporal-spatial complexity and the difficulty of question answering under such extended contexts. While Large Language Models (LLMs) have demonstrated considerable advancements in video analysis capab…


### ICML

- **[CryptoAgents: A Regime-Aware Multi-agent Trading Framework with Adaptive Debate for Cryptocurrency-Oriented Markets](https://openreview.net/forum?id=qM1hN5bOsp)**
  - *{'fullname': 'Van Quyen Nguyen', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Van%20Quyen%20Nguyen'}, {'fullname': 'Ngoc Bich Do', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Ngoc%20Bich%20Do'}, {'fullname': 'Minh Khoi Pham', 'username': 'https://orcid.org/orcid-search/search?searchQuery=Minh%20Khoi%20Pham'} et al.*
  - **ICML 2025** · OpenReview · `2026-11-19`
  - Existing LLM-based multi-agent trading systems have demonstrated strong performance in equity markets but are not designed to address the unique characteristics of cryptocurrency markets, including frequent regime shifts, strong sentiment-driven dynamics, and continuous 24/7 trad…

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

- **[Fraud detection at eBay](https://openreview.net/forum?id=3jphONqRsF)**
  - *Hang Yin*
  - **ICLR 2026** · OpenReview · `2026-10-30`
  - Fraud detection is a key research topic for e-commerce, addressing challenges like dynamic heterogeneity and interlinked fraudulent patterns. Existing efforts include rule-based and machine learning systems, but graph-based approaches are increasingly critical. This paper present…

- **[Flow: Modularized Agentic Workflow Automation](https://arxiv.org/abs/2501.07834)**
  - *Boye Niu, Yi-Liao Song, Kai Lian et al.*
  - **ICLR 2025** · `2025-01-14`
  - Multi-agent frameworks powered by large language models (LLMs) have demonstrated great success in automated planning and task execution. However, the effective adjustment of agentic workflows during execution has not been well studied. An effective workflow adjustment is crucial…


### ACL

- **[Agents Recognize Source Inconsistency but Rarely Act on It: Decision-Time Mediation for Grounded Resolution](https://arxiv.org/abs/2612.28658v1)**
  - *Mohan Li, Chengyu Yu, Martin Gjoreski et al.*
  - **ACL** · `2026-12-17`
  - Agents routinely combine heterogeneous information, including user instructions, external web observations, and agent-maintained state, to make decisions. These sources can disagree in ways that leave no principled basis for privileging one source from the available evidence. Exi…

- **[Availability Is Not Authorization: Unauthorized Entitlement Consumption in Agentic Commerce](https://arxiv.org/abs/2612.27733v1)**
  - *Tural Hagverdiyev*
  - **ACL** · `2026-12-17`
  - Shopping agents pay with cash and non-cash entitlements (points, miles, store credit, certificates, coupons). Cash budgets bound the first; reviewed evaluations do not. We formalize delegated authority over entitlement classes as a grant separate from cash budget and preference,…

- **[Governing an AI-Built Evaluation: A Controlled Study of the audit-xls Agent Skill](https://arxiv.org/abs/2612.27668v1)**
  - *Gregory M. Ruddell*
  - **ACL** · `2026-12-17`
  - As AI coding agents take on more implementation work, the engineer's main task shifts from writing code to specifying behaviour in advance and demonstrating that it was achieved. This report describes a 13-stage, protocol-driven methodology that applies established systems-engine…

- **[KeySpec: Weight-Internalized Dual-Key Covert Channels in Open-Weight LLMs via Mid-Spectrum Coding and Attention Relay](https://arxiv.org/abs/2612.28786v1)**
  - *FeiYu Wu, Xu Zheng, YiMing Dai et al.*
  - **ACL** · `2026-12-17`
  - Multi-bit LLM watermarking and linguistic steganography rely on sampler hooks that vanish when open-weight checkpoints ship as plain parameters. Prior weight-internalized methods embed zero-bit fingerprints or per-token vocabulary buckets that fail blind gating, hurt reasoning, b…

- **[Feature Selection for Trajectory Inference](https://arxiv.org/abs/2612.27113v1)**
  - *Jing Wang, Jie Shen, Sayantan Kumar et al.*
  - **ACL** · `2026-12-16`
  - Many high-stakes prediction problems produce an output that is not a single number but a trajectory, such as the recovery curve of a patient, the movement of the stock market, or the progression of the solar cycle. The measured features arrive in groups, are noisy, and contain on…

- **[FinReporting: An Agentic Workflow for Localized Reporting of Cross-Jurisdiction Financial Disclosures](https://arxiv.org/abs/2604.05966)**
  - *Fan Zhang, M. Song, Rania Elbadry et al.*
  - **ACL 2026** · `2026-04-07`
  - Financial reporting systems increasingly leverage Large Language Models (LLMs) to extract and summarize corporate disclosures. However, most existing approaches assume a single-market setting and overlook structural differences across jurisdictions. Variations in accounting taxon…


### Other / arXiv

- **[DECIDE Benchmark: Decision Evaluation in Calls](https://arxiv.org/abs/2612.28106)**
  - *Harsh Pare, Naman Jain, Jayakrishna Sahit Patnala et al.*
  - 🤗 · `2026-12-17`
  - Voice AI call systems are rapidly transforming from scripted interactive voice response menus to smarter systems that can hold human-like conversations. They are getting widely adopted in customer-facing settings like banking, finance and healthcare. A majority of voice AI system…

- **[Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility](https://arxiv.org/abs/2612.29395v1)**
  - *Sebastian Benthall*
  - `2026-12-17`
  - Agentic AI acts autonomously in the world on behalf of users, and thus raises principal-agent problems, which the legal system addresses through duties of loyalty and care. Corresponding proposals to govern agentic AI work only if loyalty and care can be verified by an external a…

- **[SWELSP: Symbol-Indexed Navigation for Efficient Coding Agents](https://arxiv.org/abs/2612.29124v1)**
  - *Gwihwan Go, Yujue Wang, Chijin Zhou et al.*
  - `2026-12-17`
  - Coding agents spend substantial token budgets exploring repositories through text searches and code reads. These operations return line-based fragments, often prompting additional queries to identify complete definitions and follow relationships between symbols. Existing approach…

- **[From Relevance to Decision Value: Low-Overhead Trajectory-Grounded Memory Valuation and Selection for LLM Agents](https://arxiv.org/abs/2612.29081v1)**
  - *Hao Zhou, Yan Xin, Mandar Kulkarni et al.*
  - `2026-12-17`
  - Memory selection for large language model (LLM) agents hinges on a fundamental question: How should the value of a memory unit be defined? Existing methods often approximate memory value through relevance or novelty, while generative selectors and learned memory policies can requ…

- **[Modelling Templates: an open, object-oriented modelling language for engineers and agents](https://arxiv.org/abs/2612.29043v1)**
  - *Mehdi Tarkian*
  - `2026-12-17`
  - Product development rests on model descriptions owned by proprietary files and reachable only through vendor interfaces. Knowledge-based engineering, design optimisation and product lifecycle management have built considerable automation on these descriptions, but every integrati…

- **[The Commercial Future of Large Language Models: Revenue Diversification through Advertising-Based Monetization](https://arxiv.org/abs/2612.28760v1)**
  - *Grzegorz Chodak, Kamil Adamczewski, Wiktoria Mieleszczenko-Kowszewicz et al.*
  - `2026-12-17`
  - The rapid adoption of large language models (LLMs) has created new opportunities for AI-enabled services while raising important concerns about their economic sustainability. As competition intensifies and deployment costs remain substantial, providers must develop monetization s…

- **[From Local Edits to Repository Closure: A Benchmark and Evolved Skills for LaTeX Authoring Agents](https://arxiv.org/abs/2612.28517v1)**
  - *Ruohan Xu, Anjie Xu, Leye Wang*
  - `2026-12-17`
  - Current large language model agents can perform local LaTeX edits, but they struggle to maintain consistency across paper repositories. Open-loop editing also lacks mechanisms for continuous verification and correction. We define reliable scientific writing as preserving valid co…

- **[RTLStrategist: Task-Adaptive and Revisable Workflow Strategies for Multi-Agent RTL Generation](https://arxiv.org/abs/2612.28436v1)**
  - *Shukai Liu, Yu Zhou, Qimin Xu et al.*
  - `2026-12-17`
  - Generating register-transfer-level (RTL) code requires more than syntactic correctness: circuits must preserve their interfaces and satisfy width and signedness, reset, cycle-level timing, protocol, and storage semantics. EDA-grounded agents use simulation, synthesis, and formal…

- **[Hidden Malicious Behaviors in Intent-to-Transaction Agents](https://arxiv.org/abs/2612.28362v1)**
  - *Oğuzhan Ersoy*
  - `2026-12-17`
  - AI agents are increasingly used to translate natural-language instructions into on-chain actions, allowing model outputs to influence financially consequential state transitions. Existing work largely addresses transaction reliability and attacks delivered via prompts or external…

- **[SmartInvest: Multi-view Enterprise Ranking and LLM-Assisted Investment Analysis](https://arxiv.org/abs/2612.28321v1)**
  - *Jinchang Zhang, Jian Fang, Xiaojian Sun et al.*
  - `2026-12-17`
  - Identifying promising investment targets from regional enterprise databases is difficult: company features are multi-source, incomplete, and too numerous for exhaustive manual review. We present SmartInvest, a practical enterprise investment discovery and analysis system. SmartIn…

- **[Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems](https://arxiv.org/abs/2612.28144v1)**
  - *Takumi Otsuka, Kentaroh Toyoda, Alex Leung et al.*
  - `2026-12-17`
  - Agent memory systems consolidate information from many sources into one persistent store that an agent later consults when answering. However, consolidation also makes revocation hard. Most memory systems only offer a delete function, which can leave revoked content in place (ove…

- **[BSM Atlas: Forces and Matter Beyond the Standard Model](https://arxiv.org/abs/2612.27739v1)**
  - *Davi Bastos Costa, James Evans, Chenhao Tan*
  - `2026-12-17`
  - Forces and matter are the defining ingredients of the Standard Model and serve as a starting point for classifying its extensions in the BSM Atlas: bsm-atlas.org. Each entry records a theory's gauge algebra, the Lorentz and gauge representations of its matter fields, and their mu…

- **[AI-Assisted Software as a Medical Device (SaMD) Development with MAEA](https://arxiv.org/abs/2612.27836v1)**
  - *Joshua Owoyemi*
  - `2026-12-17`
  - Developing Software as a Medical Device (SaMD) takes more than training an artificial intelligence (AI) model: teams must preserve which data, decisions and model support a result. We present the Medical AI Engineering Agent (MAEA), a development platform that connects data regis…

- **[Undated but Datable: Masked Bond-Market News and the Limits of LLM Backtests](https://arxiv.org/abs/2612.28838v1)**
  - *Yuki Oda, Kiyoshi Izumi*
  - `2026-12-17`
  - A common way to limit look-ahead bias in financial news backtests is to remove explicit dates, but even with dates removed, Claude Opus 5.5 predicts the 20-day direction of the 10-year Japanese government bond yield with 77.2% balanced accuracy on 300 market commentaries. To see…

- **[FlexNM: Adaptive Sparse Planes for Semi-structured LLM Compression](https://arxiv.org/abs/2612.28182v1)**
  - *Meng Li, Peisong Wang, Hongli Wen et al.*
  - `2026-12-17`
  - Large language models incur substantial storage and computational costs. Semi-structured N:Msparsity offers an effective trade-off between compression and efficient execution, yet most existing training-free N:M methods optimize weight selection only within local groups under pre…

- **[AFPA: Alternating FBSDE--PINN Algorithm for Structural Carbon Allowance Pricing](https://arxiv.org/abs/2612.29093v1)**
  - *Erwan Chartier, Matthias Ehrhardt*
  - `2026-12-17`
  - Structural models of emission trading systems determine the price of a carbon allowance based on market fundamentals, such as electricity demand, fuel prices, and cumulative emissions. Because the emission rate depends on the allowance price via the merit order of power generatio…

- **[Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Laboratory](https://arxiv.org/abs/2612.27063v1)**
  - *Jiajie Mei*
  - `2026-12-16`
  - In open-ended scientific research, the problem may be well defined, while the mathematical structures worth discovering and the criteria for meaningful progress are not known in advance. We explore how AI research systems can pursue such questions, and how scientific investigatio…

- **[Agent-Driven Optimization for Semantic Query Plans](https://arxiv.org/abs/2612.26961v1)**
  - *Joy Ren, Matthew Russo, Michael Cafarella et al.*
  - `2026-12-16`
  - Semantic query processing engines use LLM-powered maps, filters, joins, and aggregates to query large unstructured datasets. These engines execute trees of LLM-powered and relational operators called semantic query plans. Optimizing these plans is difficult due to the combinatori…

- **[From Assistants to Coworkers: AI Agents in the Enterprise](https://arxiv.org/abs/2612.27320v1)**
  - *Yuchen Ma, Yue Huang, Xiaoda Wang et al.*
  - `2026-12-16`
  - AI agents now read company records, use production tools, and sometimes act without case-by-case approval. This paper studies them as deployments, not as models. We define an enterprise agent as an agent that pursues partly specified goals, observes or acts on an organization's r…

- **[Towards a medical world model: architecture, roadmap and endgame](https://arxiv.org/abs/2612.26808v1)**
  - *Xiaofan Zhang, Hongsheng Li, Qi Dou et al.*
  - `2026-12-16`
  - Artificial intelligence (AI) systems can now interpret medical images, take a patient history through dialogue and, increasingly, act as agents. To learn from the consequences of their actions, these agents need an environment that can simulate those consequences. Patient care of…

- **[AuraWorld: An Agent Harness for Self-Evolving Code to World](https://arxiv.org/abs/2612.26709v1)**
  - *Yaqi Zhao, Zeyue Tian, Lin Wang et al.*
  - `2026-12-16`
  - In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model toward realistic observations. As the creator of this world, the agent should be responsible for observing it, revising it, and making it inc…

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

- **[Rules, Not Roles: Evolving Mechanisms for Collective Search in Multi-Agent MLE](https://arxiv.org/abs/2612.28492v1)**
  - *Jie Wu, Qian Li, Yixiong Zou et al.*
  - `2026-12-16`
  - Multi-agent LLM systems are a promising interface for automated machine learning engineering (MLE), yet simply adding more agents does not yield stronger search: shared scalar rewards collapse proposal diversity prematurely, and credit that accrues only to the final submitter enc…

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

- **[Model Specializer: An Agentic System to Democratize LLM Fine-Tuning](https://arxiv.org/abs/2612.25603v2)**
  - *Chufan Gao, Timo Kohlberger, Tiffany Chen et al.*
  - `2026-12-15`
  - Adapting large language models (LLMs) to specialized tasks can substantially improve their utility in high-stakes domains such as biomedicine, law, and climate science. However, the domain experts best positioned to define these tasks typically lack the machine learning expertise…

- **[AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents](https://arxiv.org/abs/2612.25601v1)**
  - *Saloni Garg, Amit Sagtani*
  - `2026-12-15`
  - Agent security results are usually reported as a scanner run: a tool version, a target, and a pass or fail count. The scenario set, scoring rule, and run conditions are rarely pinned, so results cannot be compared or re-run. We present AgentOrdeal, a benchmark specified before it…

- **[Harness engineering as a capacity substitute for small language models on commodity hardware](https://arxiv.org/abs/2612.27703v1)**
  - *Abdüssamet Sökel*
  - `2026-12-15`
  - Agent performance increasingly depends on the harness that surrounds a language model, and a recent position holds that hand-designed harness presets are a crutch for weak models that strong models will outgrow. Many organisations, however, must run small language models locally,…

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

- **[FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory](https://arxiv.org/abs/2612.23709v2)**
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


---
*Generated 2026-12-18 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
