# Daily Paper Digest — 2026-12-31 (Thursday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**594 unique papers** (729 topic-entries — cross-topic papers counted once per category)

---

## Agent  (436)

### AAAI

- **[Subsidized Fair Division with Market Values](https://arxiv.org/abs/2612.47109v1)**
  - *Keshav Ranjan, Mohammad Azharuddin Sanpui, Prajakta Nimbhorkar*
  - **AAAI** · `2026-12-29`
  - Simultaneously fair allocations when agents have subjective valuations, as well as each good has a separate market value, identical across all agents, have been studied by Barman, Ebadian, Latifian, and Shah (AAAI 2025). We introduce monetary payments (i.e. subsidies) into their…

- **[A²Flow: Automating Agentic Workflow Generation via Self-Adaptive Abstraction Operators](https://doi.org/10.1609/aaai.v40i35.40240)**
  - *Ming-Ming Zhao, Xiao-Kang Wei, Yuan-Qi Shao et al.*
  - **AAAI 2026** · `2026-03-14`
  - Large language models (LLMs) have shown strong potential in automating the design of agentic workflows. However, existing methods still rely heavily on manually predefined operators, limiting generalization and scalability. To address this issue, we propose A²Flow, a fully automa…

- **[CO-Bench: Benchmarking Language Model Agents in Algorithm Search for Combinatorial Optimization](https://arxiv.org/abs/2504.04310)**
  - *Wei-Wei Sun, Sheng-Yu Feng, Shan-Da Li et al.*
  - **AAAI 2025** · `2025-04-06`
  - Although LLM-based agents have attracted significant attention in domains such as software engineering and machine learning research, their role in advancing combinatorial optimization (CO) remains relatively underexplored. 
This gap underscores the need for a deeper understandin…


### NeurIPS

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

- **[CVE-Bench: A Benchmark for AI Agents' Ability to Exploit Real-World Web Application Vulnerabilities](https://arxiv.org/abs/2503.17332)**
  - *Yuxuan Zhu, Antony Kellermann, Dylan Bowman et al.*
  - **ICML 2025** · `2025-03-21`
  - Large language model (LLM) agents are increasingly capable of autonomously conducting cyberattacks, posing significant threats to existing applications. This growing risk highlights the urgent need for a real-world benchmark to evaluate the ability of LLM agents to exploit web ap…

- **[Audio Flamingo 2: An Audio-Language Model with Long-Audio Understanding and Expert Reasoning Abilities](https://arxiv.org/abs/2503.03983)**
  - *Sreyan Ghosh, Zhi-Feng Kong, Sonal Kumar et al.*
  - **ICML 2025** · `2025-03-06`
  - Understanding and reasoning over non-speech sounds and music are crucial for both humans and AI agents to interact effectively with their environments. In this paper, we introduce Audio Flamingo 2 (AF2), an Audio-Language Model (ALM) with advanced audio understanding and reasonin…

- **[The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models](https://www.semanticscholar.org/paper/d67976e4cd3ddc541172455c854c2be76d15baae)**
  - *Shishir G. Patil, Huan-Zhi Mao, Fanjia Yan et al.*
  - **ICML 2025**


### ICLR

- **[STAR: Similarity-guided Teacher-Assisted Refinement for Super-Tiny Function Calling Models](https://arxiv.org/abs/2602.03022)**
  - *Jiliang Ni, Jiachen Pu, Zhongyi Yang et al.*
  - **ICLR 2026** · `2026-02-03`
  - The proliferation of Large Language Models (LLMs) in function calling is pivotal for creating advanced AI agents, yet their large scale hinders widespread adoption, necessitating transferring their capabilities into smaller ones. However, existing paradigms are often plagued by o…

- **[MCP-SafetyBench: A Benchmark for Safety Evaluation of Large Language Models with Real-World MCP Servers](https://arxiv.org/abs/2512.15163)**
  - *Xuan Zong, Zhiqi Shen, Lei Wang et al.*
  - **ICLR 2025** · `2025-12-17`
  - Large language models (LLMs) are evolving into agentic systems that reason, plan, and operate external tools. The Model Context Protocol (MCP) is a key enabler of this transition, offering a standardized interface for connecting LLMs with heterogeneous tools and services. Yet MCP…

- **[ContextNav: Towards Agentic Multimodal In-Context Learning](https://arxiv.org/abs/2510.04560)**
  - *Honghao Fu, Yuan Ouyang, Kai-Wei Chang et al.*
  - **ICLR 2025** · `2025-10-06`
  - Recent advances demonstrate that multimodal large language models (MLLMs) exhibit strong multimodal in-context learning (ICL) capabilities, enabling them to adapt to novel vision-language tasks from a few contextual examples. However, existing ICL approaches face challenges in re…

- **[Towards Reliable Benchmarking: A Contamination Free, Controllable Evaluation Framework for Multi-step LLM Function Calling](https://arxiv.org/abs/2509.26553)**
  - *Seiji Maekawa, Jackson Hassell, Pouya Pezeshkpour et al.*
  - **ICLR 2025** · `2025-09-30`
  - Existing benchmarks for tool-augmented language models (TaLMs) lack fine-grained control over task difficulty and remain vulnerable to data contamination. We present FuncBenchGen, a unified, contamination-free framework that evaluates TaLMs by generating synthetic multi-step tool…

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


### CVPR

- **[Automated Generation of Challenging Multiple-Choice Questions for Vision Language Model Evaluation](https://arxiv.org/abs/2501.03225)**
  - *Yuhui Zhang, Yu-Chang Su, Yiming Liu et al.*
  - **CVPR 2025** · `2025-01-06`
  - The rapid development of vision language models (VLMs) demands rigorous and reliable evaluation. However, current visual question answering (VQA) benchmarks often depend on open-ended questions, making accurate evaluation difficult due to the variability in natural language respo…


### KDD

- **[Adaptive Financial Sentiment Analysis for NIFTY 50 via Instruction-Tuned LLMs ,RAG and Reinforcement Learning Approaches](https://arxiv.org/abs/2512.20082)**
  - *Chaithra Sadashiva Kotekar, B. Mohan, Kamesh Kadimisetty*
  - **KDD 2025** · `2025-12-17`
  - Financial sentiment analysis plays a crucial role in informing investment decisions, assessing market risk, and predicting stock price trends. Existing works in financial sentiment analysis have not adequately considered the impact of stock prices or market feedback on sentiment…

- **[DeepTravel: An End-to-End Agentic Reinforcement Learning Framework for Autonomous Travel Planning Agents](https://arxiv.org/abs/2509.21842)**
  - *Yansong NING, Rui Liu, Jun Wang et al.*
  - **KDD 2025** · `2025-09-26`
  - Travel planning (TP) agent has recently worked as an emerging building block to interact with external tools/resources for travel itinerary generation, ensuring an enjoyable user experience. Despite its benefits, existing studies rely on hand-craft prompt and fixed agent workflow…


### ACL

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

- **[Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution](https://arxiv.org/abs/2612.44623v1)**
  - *Jincheng Wang, Min Zheng*
  - **ACL** · `2026-12-28`
  - Path-directed testing for large language model (LLM) agents is an essential yet unmet need. Enterprises govern agent workflows with natural-language directives (e.g., skills, system prompts, and standard operating procedures), yet verifying specific conditional paths remains hard…

- **[Towards Measuring Secure Agent Deployment In The Indian Institutional Context](https://arxiv.org/abs/2612.44360v1)**
  - *Basil Labib, Sai Sasank Yadati*
  - **ACL** · `2026-12-28`
  - Agentic benchmarks are based on multi-turn QA framework for assessing model capabilities under agentic workload. Current benchmarks are primarily designed with tool-call-user interaction as the primary modality while neglecting subtle contextual, task-specific requirements, and l…

- **[SwitchPoint: Learning When an Autonomous Post-Training Agent Should Change Strategy](https://arxiv.org/abs/2612.44306v1)**
  - *Taneem Ullah Jan*
  - **ACL** · `2026-12-28`
  - Language-model agents can now run post-training pipelines end to end, yet they rarely abandon a failing or plateaued strategy. Across 1,338 PostTrainBench trajectories, only 2.1% of consecutive training runs change algorithm, data source, or stage, even when a single mid-run swit…

- **[D$^2$Guide: Completion-Aware Agent-Relative Guidance for Cooperative Multi-Robot Search for Multiple Directional Transmitters](https://arxiv.org/abs/2612.44202v1)**
  - *Lyuzhou Ye, Thanh Dat Le, Heng Fan et al.*
  - **ACL** · `2026-12-28`
  - Cooperative search for directional transmitters is difficult because narrow beams and urban obstacles make received signal strength (RSS) measurements informative only in scattered regions. Transmitters continue to emit after discovery, so aggregate radio maps can draw agents bac…

- **[R2IF: Aligning Reasoning with Decisions via Composite Rewards for Interpretable LLM Function Calling](https://arxiv.org/abs/2604.20316)**
  - *A. Cheng, Kai-Long Wang, Ling Shi et al.*
  - **ACL 2026** · `2026-04-22`
  - Function calling empowers large language models (LLMs) to interface with external tools, yet existing RL-based approaches suffer from misalignment between reasoning processes and tool-call decisions. We propose R2IF, a reasoning-aware RL framework for interpretable function calli…

- **[GenesisFunc: Multi-Agent Data Generation for Accurate and Generalizable Function-Calling](https://arxiv.org/abs/2605.28835)**
  - *Hao-Ming Xu, Chong Deng, Jia-Qing Liu et al.*
  - **ACL 2026** · `2026-04-10`
  - Large Language Models (LLMs) extend their capabilities through function-calling (FC), which relies on training data with high quality, diversity, and broad coverage of scenario. However, obtaining and annotating real function-calling data is challenging, while synthetic data from…

- **[FinReporting: An Agentic Workflow for Localized Reporting of Cross-Jurisdiction Financial Disclosures](https://arxiv.org/abs/2604.05966)**
  - *Fan Zhang, M. Song, Rania Elbadry et al.*
  - **ACL 2026** · `2026-04-07`
  - Fan Zhang, Mingzi Song, Rania Elbadry, Yankai Chen, Shaobo Wang, Yixi Zhou, Xunwen Zheng, Yueru He, Yuyang Dai, Georgi Nenkov Georgiev, Ayesha Gull, Muhammad Usman Safder, Fan Wu, Liyuan Meng, Fengxian Ji, Junning Zhao, Xueqing Peng, Jimin Huang, YU Chen, Xue Liu, Preslav Nakov,…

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

- **[CONFETTI: Conversational Function-Calling Evaluation Through Turn-Level Interactions](https://arxiv.org/abs/2506.01859)**
  - *Tamer Alkhouli, Katerina Margatina, James Gung et al.*
  - **ACL 2025** · `2025-06-02`
  - We introduce Conversational Function-Calling Evaluation Through Turn-Level Interactions (CONFETTI), a conversational benchmark1 designed to evaluate the function-calling capabilities and response quality of large language models (LLMs). Current benchmarks lack comprehensive asses…

- **[Text2World: Benchmarking Large Language Models for Symbolic World Model Generation](https://arxiv.org/abs/2502.13092)**
  - *Meng-Kang Hu, Tian-Xing Chen, Yu-De Zou et al.*
  - **ACL 2025** · `2025-02-18`
  - Recently, there has been growing interest in leveraging large language models (LLMs) to generate symbolic world models from textual descriptions. Although LLMs have been extensively explored in the context of world modeling, prior studies encountered several challenges, including…

- **[ToolHop: A Query-Driven Benchmark for Evaluating Large Language Models in Multi-Hop Tool Use](https://arxiv.org/abs/2501.02506)**
  - *Junjie Ye, Zheng-Yin Du, Xue-Song Yao et al.*
  - **ACL 2025** · `2025-01-05`
  - Effective evaluation of multi-hop tool use is critical for analyzing the understanding, reasoning, and function-calling capabilities of large language models (LLMs). However, progress has been hindered by a lack of reliable evaluation datasets. To address this, we present ToolHop…

- **[RAG-Critic: Leveraging Automated Critic-Guided Agentic Workflow for Retrieval Augmented Generation](https://aclanthology.org/2025.acl-long.179.pdf)**
  - *Guan-Ting Dong, Jiajie Jin, Xiaoxi Li et al.*
  - **ACL 2025**
  - Retrieval-augmented generation (RAG) has emerged as a pivotal technology in natural language processing, owing to its efficacy in generating factual content. However, its informative inputs and complex paradigms often lead to a greater variety of errors. Consequently, achieving a…

- **[LLM-as-Scheduler: Agentic Workflow Dynamic Scheduling](https://aclanthology.org/2026.acl-long.581.pdf)**
  - *Da-Wei Xiang, Ke-Xin Chu, Wen-Yan Xu et al.*
  - **ACL 2026**
  - As large language models (LLMs) become more capable, many applications are shifting from a single LLM call to multi-agent systems. Manually designed or automatically optimized workflows often include multiple verification and testing stages. These stages can improve accuracy but…

- **[Evolving Agentic Workflow Driven by Human-Agent Collaboration](https://aclanthology.org/2026.findings-acl.1250.pdf)**
  - *Yuxin Liu, Jin-Xuan Zhang, Yuezhang Peng et al.*
  - **ACL 2026**
  - Agentic workflows, composed of multiple collaborating Large Language Models (LLMs), have become a key paradigm for complex problem-solving. However, their effectiveness is often hindered by three critical challenges: high manual design costs, inefficient agentic search, and poor…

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


### EMNLP

- **[Extending FunctionGemma for Practical On-Device Mobile Function Calling](https://arxiv.org/abs/2609.25373)**
  - *Ali Rezagholizadeh, Soheila Samiee*
  - **EMNLP 2026** · `2026-09-21`
  - On-device assistants require function-calling models that map natural language to local system actions, but existing resources emphasize web APIs or narrow mobile-action catalogs. We extend FunctionGemma 270M-it to practical Android workflows by introducing MOBILEACTIONSEXTENDED,…

- **[Attributing Structured-Output Gains in Function Calling: Interface Alignment versus Procedural Transfer](https://arxiv.org/abs/2607.02595)**
  - *Wan-Yi Chen, Dao-Yuan Chen, Fang Kong*
  - **EMNLP 2026** · `2026-07-01`
  - Structured-output benchmarks reward both task decisions and interface compliance, so prompt-induced function-calling gains require attribution before they can be interpreted as transferable skill. We introduce a four-layer gain-attribution protocol for prompt-prepended skill inje…

- **[AsyncTool: Evaluating the Asynchronous Function Calling Capability under Multi-Task Scenarios](https://arxiv.org/abs/2605.27995)**
  - *Kou Shi, Ziao Zhang, Shi-Ting Huang et al.*
  - **EMNLP 2026** · `2026-05-27`
  - Large language model (LLM)-based agents have shown strong capabilities in using external tools to solve complex tasks. However, existing evaluations often overlook the temporal dimension of tool use, especially the impact of tool response latency, and are usually limited to singl…

- **[Improving Large Language Models Function Calling and Interpretability via Guided-Structured Templates](https://arxiv.org/abs/2509.18076)**
  - *Hy Dang, Tianyi Liu, Zhuofeng Wu et al.*
  - **EMNLP 2025** · `2025-09-22`
  - Large language models (LLMs) have demonstrated strong reasoning and tool-use capabilities, yet they often fail in real-world tool-interactions due to incorrect parameterization, poor tool selection, or misinterpretation of user intent. These issues often stem from an incomplete u…

- **[Self-Guided Function Calling in Large Language Models via Stepwise Experience Recall](https://arxiv.org/abs/2508.15214)**
  - *Sijia Cui, Aiyao He, Shuai Xu et al.*
  - **EMNLP 2025** · `2025-08-21`
  - Function calling enables large language models (LLMs) to interact with external systems by leveraging tools and APIs. When faced with multi-step tool usage, LLMs still struggle with tool selection, parameter generation, and tool-chain planning. Existing methods typically rely on…

- **[EvoAgentX: An Automated Framework for Evolving Agentic Workflows](https://arxiv.org/abs/2507.03616)**
  - *Yingxu Wang, Siwei Liu, Jin-Yuan Fang et al.*
  - **EMNLP 2025** · `2025-07-04`
  - Multi-agent systems (MAS) have emerged as a powerful paradigm for orchestrating large language models (LLMs) and specialized tools to collaboratively address complex tasks. However, existing MAS frameworks often require manual workflow configuration and lack native support for dy…

- **[TP-RAG: Benchmarking Retrieval-Augmented Large Language Model Agents for Spatiotemporal-Aware Travel Planning](https://arxiv.org/abs/2504.08694)**
  - *Hang Ni, Fan Liu, Xin-Yu Ma et al.*
  - **EMNLP 2025** · `2025-04-11`
  - Large language models (LLMs) have shown promise in automating travel planning, yet they often fall short in addressing nuanced spatiotemporal rationality. While existing benchmarks focus on basic plan validity, they neglect critical aspects such as route efficiency, POI appeal, a…

- **[Search-o1: Agentic Search-Enhanced Large Reasoning Models](https://arxiv.org/abs/2501.05366)**
  - *Xiaoxi Li, Guan-Ting Dong, Jiajie Jin et al.*
  - **EMNLP 2025** · `2025-01-09`
  - Large reasoning models (LRMs) like OpenAI-o1 have demonstrated impressive long stepwise reasoning capabilities through large-scale reinforcement learning. However, their extended reasoning processes often suffer from knowledge insufficiency, leading to frequent uncertainties and…

- **[MASSIVE-Agents: A Benchmark for Multilingual Function-Calling in 52 Languages](https://aclanthology.org/2025.findings-emnlp.1099.pdf)**
  - *Mayank Kulkarni, Vittorio Mazzia, J. Gaspers et al.*
  - **EMNLP 2025**
  - ,

- **[DispatchQA: A Benchmark for Small Function Calling Language Models in E-Commerce Applications](https://aclanthology.org/2025.emnlp-industry.154.pdf)**
  - *Joachim Daiber, Victor Maricato, Ayan Sinha et al.*
  - **EMNLP 2025**
  - We introduce DispatchQA , a benchmark to evaluate how well small language models (SLMs) translate open-ended search queries into executable API calls via explicit function calling . Our benchmark focuses on the latency-sensitive e-commerce setting and measures SLMs’ impact on bot…

- **[PRFC: Learning Progressive Recovery from Function Calling Errors for Tool-Using LLMs](https://aclanthology.org/2026.findings-emnlp.1762.pdf)**
  - *Bei-Bei Yu, Tao Shen, Ling Chen*
  - **EMNLP 2026**
  - ,


### Other / arXiv

- **[Omni Agents' Last Exam](https://arxiv.org/abs/2612.48994)**
  - *Jiahao Wang, Yize Zhang, Yukai Huang et al.*
  - 🤗 Featured · `2026-12-30`

- **[SkyCUA: Towards Real-Time Computer-Use Agents](https://arxiv.org/abs/2612.48821)**
  - *Yuhan Guo, Pengfei Wang, Qiankun Shi et al.*
  - 🤗 Featured · `2026-12-30`
  - Computer-use agents rely on vision-language models to map screenshots to actions. Generating a reasoning trace before every click delays execution. We introduce SkyCUA, a dual-speed framework that learns direct action prediction while preserving explicit reasoning on a shared fro…

- **[Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use](https://arxiv.org/abs/2612.48633)**
  - *Zhixiang Wei, Yongxiang Hua, Yunhang Shen et al.*
  - 🤗 Featured · `2026-12-30`
  - We present Youtu-VL-GUI, an open GUI-only computer-use agent that uses a compact model and controls macOS, Windows, and Ubuntu through screenshots, a mouse, and a keyboard alone. Large language models are increasingly asked not only to answer questions but to operate computers, a…

- **[Multi-Turn FlowBalance: Outcome-Grounded Self-Improvement for Interactive Agents](https://arxiv.org/abs/2612.48151)**
  - *Kishan Panaganti, Zixun Huang, Haitao Mi et al.*
  - 🤗 Featured · `2026-12-30`
  - Multi-turn reasoning agents must coordinate information gathering and action execution to complete a task. Learning from their own interactions requires preserving episode-level feedback across long histories that mix policy actions with environment observations. We introduce \te…

- **[TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation](https://arxiv.org/abs/2612.47800)**
  - *Chak-Wing Mak, Zewen Yang, Xiaojie Zhang et al.*
  - 🤗 Featured · `2026-12-30`
  - Complex robotic manipulation requires interpreting visual scenes and reasoning over physical interactions whose consequences compound across steps, yet existing benchmarks largely focus on short-horizon skills where actions remain weakly coupled. We introduce TOWER, a physically…

- **[DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints](https://arxiv.org/abs/2612.47551)**
  - *Seongyun Lee, Gangwoo Kim, Çağatay Demiralp et al.*
  - 🤗 Featured · `2026-12-30`
  - Searching for a cheaper plan can consume the budget needed to execute it. DECAF coordinates three decisions on a plan graph under one budget. It reserves funds for execution before expanding the graph, prices feasible paths, and requests repairs when progress falls sufficiently s…

- **[PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State](https://arxiv.org/abs/2612.47118)**
  - *Haowen Sun, Yiwei Zhang, Ruian Zeng et al.*
  - 🤗 Featured · `2026-12-29`

- **[VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds](https://arxiv.org/abs/2612.46643)**
  - *Zhengyuan Lin, Xiaojie Xu, Zhen Li et al.*
  - 🤗 Featured · `2026-12-29`
  - Generating freely explorable dynamic worlds from text requires long-term spatiotemporal consistency. Video world models directly synthesize visual observations, making such consistency difficult to maintain during prolonged exploration and repeated revisits. Explicit 3D represent…

- **[Reelvolve: Recursively Self-Evolving Code-Video Agents](https://arxiv.org/abs/2612.45391)**
  - *Merrick Lei, Yujia Zhang, Longbin Ji et al.*
  - 🤗 Featured · `2026-12-28`
  - Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the inter…

- **[GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents](https://arxiv.org/abs/2612.44628)**
  - *Jianlei Chang, Weiyu Guo, Xiangyu Xu*
  - 🤗 Featured · `2026-12-28`
  - Robot-use agents (RUAs) leverage the reasoning and coding capabilities of vision-language models to perform robotic manipulation through closed-loop interactions. While online reinforcement learning (RL) has shown promise in improving RUAs, low learning efficiency and limited gen…

- **[When Offline Evaluation Picks the Wrong In-Context Agent](https://arxiv.org/abs/2612.45616)**
  - *Bahiskara Ananda Arryanto*
  - 🤗 Featured · `2026-12-28`
  - Agents that learn in context, including AI scientists, are often evaluated offline, where each candidate reads a fixed history collected by someone else and is scored on its next decision. Once deployed, however, it must act in closed loop and read its own trajectories. We ask wh…

- **[BlenderWorks: Can Multimodal Agents Do Real Work in Blender?](https://arxiv.org/abs/2612.43824)**
  - *Tianfei Ren, Minhao Jing, Haodong Li et al.*
  - 🤗 Featured · `2026-12-27`

- **[Agentic exploration of topological quantum matter](https://arxiv.org/abs/2612.49146)**
  - *Qicheng Tang, Liangdong Hu, Naixu Guo et al.*
  - 🤗 · `2026-12-30`

- **[RestoreJev: Learning Agentic Image Restoration with System One Decisions](https://arxiv.org/abs/2612.49100)**
  - *Song Fei, Tian Ye, Sicheng Yang et al.*
  - 🤗 · `2026-12-30`

- **[EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses](https://arxiv.org/abs/2612.48915)**
  - *Yan Zhan, Ziteng Feng, Yuxiang Xie et al.*
  - 🤗 · `2026-12-30`
  - When an agent solves a task after an edit to its harness, would it have succeeded anyway? We independently retest 63 apparent fixes on OfficeQA. In 23 cases, all prior attempts had failed. Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new t…

- **[FidOpt: A frictionless research exchange for biomedical imaging](https://arxiv.org/abs/2612.48856)**
  - *Valentin Boussot, Matthew McCormick*
  - 🤗 · `2026-12-30`
  - To compare a new method with the state of the art in biomedical image analysis, researchers gather datasets, write a unique preprocessing pipeline, pick splits, reimplement metrics and generate baselines. Every paper does this again, and a little differently: of the 111 papers on…

- **[GroovaMusic: An End-to-End Music Generation Agent Built Around a Stable Autoregressive Text-to-Music Model with Continuous Representations](https://arxiv.org/abs/2612.48515)**
  - *Zhiyu Cui, Guobin Ma, Yiyuan Peng et al.*
  - 🤗 · `2026-12-30`

- **[Shield-in-the-Loop Training of LLM Agents: Learning the Rules or Leaning on the Shield?](https://arxiv.org/abs/2612.48328)**
  - *Igor Buzhinsky*
  - 🤗 · `2026-12-30`
  - Tool-using LLM agents must follow procedures, such as verifying a customer before a refund. A runtime shield compiled from temporal-logic rules can block a rule-breaking call and tell the agent why. When it is active in training, no rule-breaking call runs. But do agents then lea…

- **[VisuoSelf: Embodied Self-Recognition via Visuomotor Contingencies](https://arxiv.org/abs/2612.48206)**
  - *Yunfei Feng, Chunyi Li, Shengyu Guo et al.*
  - 🤗 · `2026-12-30`
  - Multimodal large language models (MLLMs) are evaluated mainly on external abilities such as perception, reasoning, and task success, while internal capacities such as sense of agency remain little examined. Yet they matter for multi-arm robots, where each arm must represent its o…

- **[LGMem: Lightweight Graph Memory for Long-Term Conversational Agents](https://arxiv.org/abs/2612.48131)**
  - *Zhipeng Zhang, Haoran Xiong, Yang Yang et al.*
  - 🤗 · `2026-12-30`
  - Agents engaged in sustained interactions need to accurately recover dispersed and evolving facts from growing dialogue histories. Existing structured memory systems face two challenges: (1) how to construct memory cost-effectively while preserving fine-grained evidence; and (2) h…

- **[Tool Calling and Abstention in Bangla, English, and Banglish: Prompting and Parameter-Efficient Fine-Tuning](https://arxiv.org/abs/2612.47968)**
  - *Hussain Billah, Md Murad Hossain Sarker, Nasrullah Masud et al.*
  - 🤗 · `2026-12-30`

- **[Understanding Hidden-State Structure for Latent Communication in Multi-Agent LLMs](https://arxiv.org/abs/2612.49102v1)**
  - *Weibo Li, Xiyang Hu*
  - `2026-12-30`
  - Latent communication methods for multi-agent LLMs often split hidden states into shared and private components, yet how agents' internal representations differ, how shared context reshapes them, and whether private-labeled features capture agent-specific information remain unclea…

- **[Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision Strategies on AI-Esport Bench](https://arxiv.org/abs/2612.49047v1)**
  - *Chuyu Ma, Shangzhe Ning, Weiyu Ma et al.*
  - `2026-12-30`
  - Deep reinforcement learning produces strong game players that are hard to audit or repair, while hand-written rules are inspectable yet bounded by manual authoring complexity. We study Return to the Rules as an offline decision-optimization paradigm in program space: building on…

- **[Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying Questions](https://arxiv.org/abs/2612.49042v1)**
  - *Zihan Chen, Di Zhu, Zixuan Li et al.*
  - `2026-12-30`
  - AI agents built on large language models (LLMs) stop to ask clarifying questions when a request is underspecified. Often the question is a multiple-choice menu. The agent writes the options itself, usually puts its favourite first, and may mark it as recommended. So is the agent…

- **[LOOM: A General-Purpose Data System Design for Pushing Verifiable Environments to the Capability Frontier](https://arxiv.org/abs/2612.48987v1)**
  - *Weijun Zeng, Jiani Li*
  - `2026-12-30`
  - Agents increasingly handle end-to-end engineering tasks across model development, from data preparation and environment setup to training and evaluation. What agents can learn from execution feedback depends on what we can verify. Existing verifiable data pipelines couple an envi…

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

- **[Survivors: Coalitions, Brokers, and Double Agents in LLM Gameplay](https://arxiv.org/abs/2612.48259v1)**
  - *Niranjan Chebrolu, Kokil Jaidka*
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

- **[Uncertainty-Aware Risk Control for AI Agents](https://arxiv.org/abs/2612.48205v1)**
  - *Michail Spitieris, Massimiliano Ruocco, Per Gunnar Auran*
  - `2026-12-30`
  - In multi-step AI agents, errors introduced at an early stage can propagate through subse- quent decisions and lead to an incorrect final answer, even when the remaining steps are locally correct. We introduce ucagent, a framework for controlling final-answer error in multi-step l…

- **[TraCo: Trajectory Compilation for Recognizing Emerging Information Needs in LLM Agents](https://arxiv.org/abs/2612.48189v1)**
  - *Qiutong Chen, Tingjie Wu, Xinrui Yang et al.*
  - `2026-12-30`
  - Despite efforts to satisfy the information needs of large language model (LLM) agents, search itself can give rise to new needs that go unrecognized. Our analysis shows that dependencies across search steps can reveal these needs before agents actively pursue them. Many approache…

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

- **[Vibe Trading: Natural-Language Strategy Generation with Deterministic Execution Guardrails](https://arxiv.org/abs/2612.48039v1)**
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

- **[TraceVista: Understanding Agent Trajectories through Hierarchical Cognitive Compression](https://arxiv.org/abs/2612.47526v1)**
  - *Wanqi Yang, Xia Chen, Mei Xie et al.*
  - `2026-12-30`
  - As language agents take on increasingly complex tasks, human work shifts from execution to understanding, reviewing, and guiding how agents carry them out. Yet linear logs of reasoning, tool calls, and outputs make it difficult to reconstruct how agents reached their decisions. U…

- **[SAGA: Self-Improving Agents with Guarantees under Adversarial Validation](https://arxiv.org/abs/2612.47508v1)**
  - *Jihun Hamm, Akshay Mehra, Yunbei Zhang*
  - `2026-12-30`
  - Self-improving agents can reduce their loss by removing safeguards that a fixed test suite never exercises. We study adversarial validation, in which an attacker searches for a failing test for each proposed agent. We call an agent safe if, on every test, it incurs no more violat…

- **[GraphSim: A Library for GNN-based Rigid-Body Physics Prediction](https://arxiv.org/abs/2612.49119v1)**
  - *Zongyao Yi, Joachim Hertzberg, Martin Atzmueller*
  - `2026-12-30`
  - Graph neural network (GNN) simulators predict the motion of rigid objects in contact by encoding a scene as a graph of interacting mesh or object nodes and processing it with message passing. This encode-process-decode pipeline is shared by several published methods, but only as…

- **[When Does Learning to Edit Agent Skills Pay Off? A Finite-Budget Theory of Recursive Self-Improvement](https://arxiv.org/abs/2612.48676v1)**
  - *Yuling Jiao, Lican Kang, Defeng Sun et al.*
  - `2026-12-30`
  - We study recursive self-improvement through agent skills (Agent Skill RSI), in which agents continually learn how to improve their skills more effectively as they refine them. We develop a finite-budget mathematical framework for the joint evolution of skill libraries and context…

- **[Applications and Extensions of Heuristic Learning: Joint Optimization and Incremental Module Replacement in Robotics and Computer Vision](https://arxiv.org/abs/2612.48653v1)**
  - *Jiachen Zeng, Xiaoxiao Long*
  - `2026-12-30`
  - A solver may need a different solution for every input even when the rules for finding one stay the same. In Heuristic Learning, proposed by Jiayi Weng, a coding agent studies execution traces and encodes what it learns from feedback in the solver itself. We study this approach i…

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

- **[FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers](https://arxiv.org/abs/2612.48820v1)**
  - *Angqing Jiang, Jianlyu Chen, Changxiong Liu et al.*
  - `2026-12-30`
  - Scientific discovery depends on high-quality ideation targeting open knowledge gaps. Yet as literature expands, conventional search over unstructured collections narrows exploration, especially for AI research agents that must repeatedly synthesize fragmented sources within finit…

- **[Can LLMs Really Reason on Large Graphs? Capabilities, Bottlenecks, and Limits](https://arxiv.org/abs/2612.48564v1)**
  - *Rongzheng Wang, Shihao He, Yunqiao Zhang et al.*
  - `2026-12-30`
  - Large language models (LLMs) have been demonstrated to solve many graph problems on small-scale inputs, yet accuracy drops rapidly as graphs grow. Existing LLM-based systems sidestep this barrier with external tools or multi-agent workflows, leaving open where reasoning fails ins…

- **[Compiling Omni-Modality via Unified Programmatic Representation](https://arxiv.org/abs/2612.48314v1)**
  - *Yanlin Li, Hongzhan Lin, Meng Luo et al.*
  - `2026-12-30`
  - Multimodal large language models are moving toward omni-modality, where a system comprehends and generates content across arbitrary combinations of modalities. This requires understanding and generation to work in synergy, so that content inferred from the inputs carries over int…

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

- **[DuoRUA: Full-Duplex Human-Robot Interaction While Acting](https://arxiv.org/abs/2612.46803v1)**
  - *Yicheng Shi, Zhe Wu, Shiyuan Dong et al.*
  - `2026-12-29`
  - Recent robot agents react quickly once a person has spoken, but when the person speaks, and whether they speak at all, is taken as given. We let the robot change both with one sentence, because people can only object to a step that they know about. DuoRUA is a full-duplex robot-u…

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

- **[Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents](https://arxiv.org/abs/2612.45911v1)**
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

- **[Keepace.ai 1.5: Better Workout Design by Internalizing Domain Expertise](https://arxiv.org/abs/2612.46160v1)**
  - *Keepace. ai Team, :, Yunhan Deng et al.*
  - `2026-12-29`
  - Keepace.ai 1.5, the second release of our sports-and-health language model, designs a workout better than Keepace.ai 1.0, and the domain expertise behind the design is now held by the model instead of supplied by the prompt. Keepace.ai 1.0 was given that expertise in a system pro…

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

- **[Did My Change Break the Agent? How Often Single-Run Testing Gets It Wrong](https://arxiv.org/abs/2612.45641v1)**
  - *Tanu Kansal*
  - `2026-12-28`
  - Teams that build LLM agents change prompts, tools, and models constantly, and often judge a change by running a benchmark once before and once after. We measure how often that judgment is wrong. On $τ$-bench 2.0 retail, we ran an agent, an unchanged copy of it, and 13 realistic c…

- **[GhostRepo: Benchmarking Repository Reconstruction from Coding-Agent Sessions](https://arxiv.org/abs/2612.45632v1)**
  - *Yi Sun, David Budziwojski, Kevin Mo et al.*
  - `2026-12-28`
  - Cloud coding agents send directory listings, searches, and code from a private repository to an inference provider that can retain and link sessions. A repository's skeleton, its file paths and definition names, shows what a team is building. GhostRepo is a benchmark that tests h…

- **[Cetus: Characterizing Energy-Efficient Multi-Tenant MoE Deployment Decisions on Limited Heterogeneous Resources](https://arxiv.org/abs/2612.45601v1)**
  - *Helya Hosseini, Sanjali Yadav, Bahar Asgari*
  - `2026-12-28`
  - Multi-tenant serving of large language models (LLMs) on resource-constrained heterogeneous workstations can improve resource utilization and aggregate throughput, but energy-efficient resource allocation under diverse tenant latency requirements remains challenging. Mixture-of-Ex…

- **[CacheSplice: An Efficient Self-Speculative System for Long-Context Large Language Model Inference](https://arxiv.org/abs/2612.45583v1)**
  - *Cunyang Wei, Prajwal Singhania, Abhinav Bhatele et al.*
  - `2026-12-28`
  - Large language models (LLMs) are increasingly used in long-context applications, such as code understanding, document analysis, and agents. In long-context inference, the key-value (KV) cache becomes the bottleneck of both GPU memory and decoding speed. Existing optimizations for…

- **[From Prompt to Impact: A Multi-Agent System for Causal Analysis with Credibility-Gated Estimation](https://arxiv.org/abs/2612.45560v1)**
  - *Xuan Chen, Shuo Wang, Yi Zhang et al.*
  - `2026-12-28`
  - Large language models (LLMs) have shown success in data analysis, but causal inference remains difficult to automate, because a correct estimate depends on identifying assumptions that the data may not support. Existing causal agents focus on individual stages, and they largely l…

- **[ORPilot 0.2: Improving Modeling Reliability through Solution Validation and Retrieval Augmented Generation for Intermediate Representation](https://arxiv.org/abs/2612.45556v1)**
  - *Guangrui Xie*
  - `2026-12-28`
  - This paper presents ORPilot 0.2, which extends ORPilot (an open-source agentic AI system for operations research modeling) with executable solution validation and retrieval augmented generation (RAG) for intermediate representation (IR) components, in order to improve the modelin…

- **[The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents](https://arxiv.org/abs/2612.45506v1)**
  - *Ankur Tomar*
  - `2026-12-28`
  - Reliable LLM judges are potential building blocks for the audit and update-release layers of evolving enterprise agents. We study whether these judges can distinguish successful outcomes from compliance with standard operating procedures (SOPs). One judge serves many agents acros…

- **[How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System](https://arxiv.org/abs/2612.45484v1)**
  - *Yue Zhang, Nhan Nguyen, Radhika Bhargava*
  - `2026-12-28`
  - With the rapid increase in sub-agents (tools, or skills), routing at scale becomes a critical bottleneck in building effective multi-agent systems. Listing all sub-agents in the native function-calling interface or prompts fails at scale due to limited context length, attention d…

- **[Zeta: One Log, Many Consumers -- A Database Family Built for AI Agents](https://arxiv.org/abs/2612.45476v1)**
  - *Gene Zhang*
  - `2026-12-28`
  - AI agents are becoming a new kind of database user. They build and operate enterprise applications whose business data is as large as any, and they keep state of their own: they explore and back out, keep append-only records of what they did, run everywhere from a browser tab to…

- **[Constant Share: Compute-Optimal Recursive Self-Improvement](https://arxiv.org/abs/2612.45343v1)**
  - *Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad et al.*
  - `2026-12-28`
  - Self-improving AI systems rewrite their own prompts, code and agents, yet there is no principled answer to when to stop improving and start deployment. Both draw on one total budget of model calls. Across hundreds of logged runs of prompt optimizers, GEPA and HyperAgents, running…

- **[Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions](https://arxiv.org/abs/2612.45306v1)**
  - *Sabrine Ennaji, Daria Smirnova, Maddie Gibbons et al.*
  - `2026-12-28`
  - LLM agents may execute out-of-scope actions: tool calls permitted at the capability level but violating task-specific authorization constraints, whether induced by adversarial manipulation or spontaneous overreach. Policy guards may rely on evidence selected by the agent itself.…

- **[Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational Evidence in Symbolic World Models](https://arxiv.org/abs/2612.45303v1)**
  - *Aniruddha Chattopadhyay, Ashraf Abdul-Muumin, Kaushik Roy*
  - `2026-12-28`
  - In multi-hop question answering, an agent must combine facts from different passages to answer a user's question. As the agent builds a world model from these passages, its predictions can influence which facts it records. Greater agreement between predictions and recorded facts…

- **[The Cost of Autonomy for AI Agents with Hidden Errors](https://arxiv.org/abs/2612.45280v1)**
  - *Kavya Saluja, Ehsan Aghazadeh, Hossein Pishro-Nik*
  - `2026-12-28`
  - AI agents are starting to make many decisions on their own, such as approving payments or changing bookings, and they often get no sign when a decision is wrong. We ask how such an agent can act on its own and still guarantee, with high probability, that the total harm of its mis…

- **[Decorum: Rule Evolution in Multi-Agent Forums](https://arxiv.org/abs/2612.45269v1)**
  - *Anthony Baez, Max Holschneider, Tawab Safi*
  - `2026-12-28`
  - Recent work has found that teams of LLM agents can far outperform single agents at a wide range of tasks, yet it remains unclear what is the optimal way to organize these teams of agents. Automated multi-agent system design aims to resolve such challenges by searching over possib…

- **[EvilBench:Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences](https://arxiv.org/abs/2612.45258v1)**
  - *Xinping Lei, Kefan Yu, Jiajun Shi et al.*
  - `2026-12-28`
  - Can autonomous red-team agents translate technical compromise into concrete business consequences? An agent may modify a supplier's bank details yet fail to redirect a single payment because it misunderstands the organization's settlement rules. Achieving such outcomes requires j…

- **[OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents](https://arxiv.org/abs/2612.45239v1)**
  - *Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al.*
  - `2026-12-28`
  - Multimodal foundation models still operate in a stop-and-wait, half-duplex cycle, staying blind and deaf between requests. Chaining separate speech, vision, and planning models fragments shared context and compounds noisy transcription errors, whereas running every layer on every…

- **[SteMy: Designing Agentic AI to Support Biology Lab Workflows](https://arxiv.org/abs/2612.45214v1)**
  - *Enson Zheng, Yifei Qi, Winston La et al.*
  - `2026-12-28`
  - Agentic AI is increasingly capable of supporting scientific work, yet how such agents should fit the situated, longitudinal, and physically constrained nature of laboratory research remains unclear. Through 10 months of embedded observation and co-design with eight stem cell rese…

- **[Separating Deterministic and Probabilistic Tool Calls: Enforced Controls for Agentic Systems in Model-Risk-Regulated Environments](https://arxiv.org/abs/2612.45209v1)**
  - *Gopi Balasingam*
  - `2026-12-28`
  - Agent frameworks let large language models (LLMs) write, select and execute code, so a probabilistic component performs work that regulated settings require to be reproducible and validated. Weproposeanarchitectureinwhichthemodelneverperformsregulateddeterministic work: it propos…

- **[Bounded AI Agents for Small Security Teams: An Open-Source Agentic SOC on a Basic SIEM](https://arxiv.org/abs/2612.45199v1)**
  - *Edwin Kairu, Noah Shumba*
  - `2026-12-28`
  - Security teams protecting Digital Public Infrastructure in resource-constrained regions, such as much of sub-Saharan Africa, face far more SIEM alerts than they can read, with few analysts and little budget for commercial AI products. We present an open-source agentic security op…

- **[ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents](https://arxiv.org/abs/2612.45193v1)**
  - *Yuanbo Yang, Yulun Wu, Shaoxiong Duan et al.*
  - `2026-12-28`
  - Robot-use agents let general language models control robots through code and tool calls, without robot-specific training. Their success depends on both the model and the harness around it, yet it remains unclear what open-weight models need from a harness. We present ORA, an open…

- **[Real Work Takes Time: Durable Event-Driven Continuation for AI Agents](https://arxiv.org/abs/2612.45175v1)**
  - *Mukul Singh*
  - `2026-12-28`
  - An agent need not run continuously to keep a long-lived objective. We propose TriggerDSL, a restricted contract for future continuation conditions. A conventional control plane owns checkpoints, observations, and wake delivery; the model runs only for bounded reasoning episodes.…

- **[FlashCodeReview: Efficient Agentic Code Review with Breadth-First Reasoning](https://arxiv.org/abs/2612.45092v1)**
  - *Xuning He, Zibin Feng, Qingyuan Shi et al.*
  - `2026-12-28`
  - Code review is essential for ensuring software quality, which yet usually incurs substantial token consumption and time overhead. Most code review agents follow the paradigm of depth-first reasoning commonly adopted in code generation, where code is constructed incrementally thro…

- **[WeTrain: Decoupling an Agent-Native Training Control Plane from Heterogeneous Execution Engines](https://arxiv.org/abs/2612.45090v1)**
  - *Xu Lin*
  - `2026-12-28`
  - Distributed training frameworks differ in when and how external agents can intervene in optimizer updates. We present WeTrain, a control plane that separates agent proposals, policy validation, and execution across heterogeneous training frameworks. A common adapter contract spec…

- **[Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models](https://arxiv.org/abs/2612.45073v1)**
  - *Travis Lelle*
  - `2026-12-28`
  - US agencies and companies are restricting Chinese open-weight language models, citing risks that include data leaving for China, hidden backdoors, weaker code for some users, and state narratives. I test these claims on five Chinese open-weight models (DeepSeek V4.1 Flash, GLM-5.…

- **[TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory](https://arxiv.org/abs/2612.45072v1)**
  - *Yanli Jiang, Changsheng Lu, Siyu Xia*
  - `2026-12-28`
  - Dynamic graph memory can organize changing user interactions into retrievable, time-aware entity relations, enabling agents to handle different tasks in a long-running session. However, incomplete handling of information updates creates a new attack surface. We propose TimingAtta…

- **[LiveTrainBench: Evaluating AI Agents as Online Training Supervisors](https://arxiv.org/abs/2612.44999v1)**
  - *Xinbo Wu, Yueheng Zhang, Hongyi Cai et al.*
  - `2026-12-28`
  - Deep neural network training often encounters mid-run instabilities and regime shifts, including language-model curvature spikes, noisy-label memorization, long-tail classifier skew, continual plasticity loss, and stiff PDE plateaus, that fixed pre-run recipes struggle to handle.…

- **[A Framework for Assessing Agentic Software Development Environments](https://arxiv.org/abs/2612.44951v1)**
  - *Alfonso Fuggetta, Damian Andrew Tamburri*
  - `2026-12-28`
  - Organizations that adopt coding agents face a stream of methods, playbooks, and tools, with no stable way to compare them or decide what to adopt and how. This article proposes a framework for assessing the environments in which software is developed with generative AI. Its dimen…

- **[Geospatial Observability for GeoAIOps: Integrating Time-Series Monitoring Infrastructure into Spatial Informatics](https://arxiv.org/abs/2612.44949v1)**
  - *Taiping Liu, Kangyu Liang, Yifei Wang et al.*
  - `2026-12-28`
  - Geospatial artificial intelligence for operations (GeoAIOps) aims to detect, investigate and respond to events whose meaning depends on where they happen, such as smoke reaching a city or a ship entering a closed zone. What a monitor can later establish depends on where spatial a…

- **[Can Image Models Animate on Cue? A Benchmark and Agentic Workflow for GIF Generation](https://arxiv.org/abs/2612.44940v1)**
  - *Maohua Li, Qirui Li, Peng Chen et al.*
  - `2026-12-28`
  - Image models can now animate: they draw the frames of a motion on one sprite sheet, which is cut into frames and played as a GIF. Existing benchmarks, however, score single images, a few key states of a process, or continuous video, not whether such frames form the requested anim…

- **[SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search](https://arxiv.org/abs/2612.44936v1)**
  - *Mahir Labib Dihan, Mohammed Eunus Ali, Md Rizwan Parvez*
  - `2026-12-28`
  - Test-time scaling is a promising way to improve LLM-based coding agents. However, giving a coding agent more steps or branches does not always improve its repairs. We present SWE-Xplorer, a tree-search framework that uses additional compute through repeated search iterations. Eac…

- **[Directing an AI Agent to Verify Deployed C: A Case Study on GNU Gzip in Isabelle/HOL](https://arxiv.org/abs/2612.44904v1)**
  - *Tjark Weber*
  - `2026-12-28`
  - We report on a verification project in which an AI coding agent wrote all proofs, the formal specification and the theorem statements; the latter two were then refined in dialogue with a human. The verified code is the compressor and the decompressor of GNU Gzip 1.15, without its…

- **[Safety Doesn't Translate: Cross-Lingual Safety Degradation in VLM-Controlled Robots](https://arxiv.org/abs/2612.44887v1)**
  - *Dmitrii Korotaev, Ilya Rogatov, Mikhail Sadovskiy et al.*
  - `2026-12-28`
  - Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety is developed and evaluated almost exclusively in English. For an embodied agent a verbal refusal is not enough: BadRobot showed t…

- **[OrgLaw: Bridging Organizational Topology and Context Representation via Scaling Laws](https://arxiv.org/abs/2612.44876v2)**
  - *Yuzhou Chen, Yifan Zhu, Yan Wang et al.*
  - `2026-12-28`
  - Organizational contexts for large language model agents span heterogeneous sources, intricate role and access structures, and multi-domain tasks, yet existing long-context methods treat context as flat token sequences and overlook how organizational and task structure shape perfo…

- **[SkillMonitor: Applicability-Driven Dynamic Skill Injection for LLM Agents](https://arxiv.org/abs/2612.44826v1)**
  - *Xi Wang, Chunxiao Gao, Haixin Feng et al.*
  - `2026-12-28`
  - Reusable skills enhance LLM agents by supplying external procedures distilled from prior executions. However, most existing methods inject skills globally before execution, failing to adapt to changing observations during agent-environment interaction. Several recent methods retr…

- **[Understanding and Improving the Reliability of Completion Claims in Agentic Program Repair](https://arxiv.org/abs/2612.44815v1)**
  - *Xikai Yan, Chenxi Lin, Xiaolin Sun et al.*
  - `2026-12-28`
  - LLM-based coding agents are increasingly deployed for repository-level program repair, and developers act on their completion claims to decide whether to review a patch, schedule another attempt, or close the issue. However, a passing patch and a trustworthy completion claim are…

- **[ZYMA: falsification-driven self-evolving modeling across multi-scale biocatalysis](https://arxiv.org/abs/2612.44748v1)**
  - *Yu Wang, Hao Li, Gongbo Zhang et al.*
  - `2026-12-28`
  - Self-evolving AI agents are reshaping scientific discovery by automating hypothesis generation, code synthesis and experimentation, yet remain largely confined to domains with deterministic verifiers or static tool orchestration. Enzymatic catalysis poses a harder frontier, spann…

- **[Agentic Weight Programming: Gradient-Free Fine-Tuning that Learns New Tasks While Preserving Safety](https://arxiv.org/abs/2612.44735v1)**
  - *Peng Zhang, Xiaojing Ma, Zilong Wang et al.*
  - `2026-12-28`
  - Fine-tuning an aligned language model on benign data can erode its safety. We prove that in a trained weight matrix, the first gradient step on a task loss alone disturbs any overlapping input for almost every task signal, whereas an edit with a control penalty needs only linearl…

- **[LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](https://arxiv.org/abs/2612.44721v3)**
  - *Haoxing Chen, Kun Chen, Xueyi Chen et al.*
  - `2026-12-28`
  - We introduce LLaDA3.0-Live, an open-source full-duplex speech-to-speech model integrating a streaming audio encoder, a 7.9B mixture-of-experts language backbone Thinker (1.3B active), and an expressive streaming audio decoder (Talker). Designed for real-time interaction, it align…

- **[When is a verification gate safe? An exact characterisation, an extraction floor and a gate with a proved checker for pre-output verification of language-model agents](https://arxiv.org/abs/2612.44719v1)**
  - *Fabio Rovai, Stylianos Kampakis, Tejasva Gupta*
  - `2026-12-28`
  - A pre output verification gate releases a language model output only if it passes verification. This report concludes Phase 1 of Innovate UK project 10207012 and presents three results.   First, we prove in Rocq that a gate guarantees session consistency against every generator i…

- **[PEN-EVAL: A Pen-Trajectory Reasoning Benchmark for Multimodal Agents](https://arxiv.org/abs/2612.44715v1)**
  - *Shiwei Chen, Fangfang Lu, Dandan Zhu et al.*
  - `2026-12-28`
  - Can a multimodal agent read a handwritten word when neither the pen tip nor the writing is visible? To answer this question, we introduce PEN-EVAL, a benchmark in which agents infer English words from videos showing only the upper part of a pen and part of the writer's hand. The…

- **[Forget as if Never Learned: LLM Unlearning by Agentic Weight Programming](https://arxiv.org/abs/2612.44693v1)**
  - *Peng Zhang, Xiaojing Ma, Zilong Wang et al.*
  - `2026-12-28`
  - Unlearning should leave a language model as it would be had it never seen the forgotten data. We treat this as a causal question: learning the data is a treatment, and unlearning should remove exactly its effect. Every forgotten fact then has its own target, the loss it would hav…

- **[Internet of Artifacts: An Artifact-Centric Paradigm for Networked Autonomous AI Systems](https://arxiv.org/abs/2612.44684v1)**
  - *Raoul Raftopoulos, Giacomo Morabito*
  - `2026-12-28`
  - Current infrastructures for autonomous AI systems organize collaboration around agents. Accordingly, significant research efforts are being devoted to enabling agent interconnection, coordination, and cooperation within emerging frameworks referred to as the Internet of AI Agents…

- **[PrivRepair: Defending LLM Agents against Privacy Leakage in Multi-Skill Workflows via Task-Aware Bidirectional Tracing and Repair](https://arxiv.org/abs/2612.44616v2)**
  - *Peng Ying, Zhongnian Li, Xinzheng Xu et al.*
  - `2026-12-28`
  - When LLM agents combine specialized skills, intermediate outputs may contain both the findings needed for subsequent decisions and sensitive records. Cross-skill authorization ambiguity arises when users authorize each step of a workflow without specifying which parts of these ou…

- **[AFORTS: Reflective Tree Search with Pareto Guidance for Agentic Workflow Optimization](https://arxiv.org/abs/2612.44590v1)**
  - *Viet Anh Nguyen, Tue Minh Truong, Gia Nam Vu et al.*
  - `2026-12-28`
  - Large language model (LLM) agents increasingly rely on agentic workflows to coordinate reasoning, tool use, and multi-step execution. Automatically improving these workflows remains challenging: aggregate task scores provide limited guidance about what should be changed, quality…

- **[ActBridge Agent: Task-Agnostic Code-as-Action for Bimanual Manipulation](https://arxiv.org/abs/2612.44558v1)**
  - *Honggang Jiang, Wen Tian, Zhihao Xu et al.*
  - `2026-12-28`
  - Agents in which a large language model (LLM) writes Python against a robot API are the strongest pure-API entries on the RoboDojo bimanual manipulation benchmark. Much of their reported progress, however, came from task-specific notes, per-task programs and knowledge of the scori…

- **[When Do World Models Get "What If" Right? Auditing Self-Imagined Interventions via Checkpoint-Forked Rung-2 CATE](https://arxiv.org/abs/2612.44547v1)**
  - *Junichiro Niimi*
  - `2026-12-28`
  - World models aim to simulate "what if" futures under interventions, yet standard benchmarks grade only factual trajectories -- missing models that forecast realized paths accurately while misjudging unforeseen exogenous interventions. We introduce a checkpoint-forked Rung-2 CATE…

- **[GridOPA: A Large Language Model Agent for Cyber-Physical Power System Operations](https://arxiv.org/abs/2612.44541v1)**
  - *Qiliang Jiang, Yitian Zhou, Shiyi Zhao et al.*
  - `2026-12-28`
  - The rising penetration of converter-interfaced renewables and deepening cyber-physical coupling make power system operations increasingly complex and costly. Recent advances in large language models (LLMs) offer promising opportunities to automate these operational workflows. How…

- **[QCover: Coverage-Guaranteed Query Synthesis for Knowledge Self-Improvement](https://arxiv.org/abs/2612.44536v1)**
  - *Yang Wei, Haoyu Huang, Yisen Gao et al.*
  - `2026-12-28`
  - Knowledge bases (KBs), such as knowledge graphs, ground large language models (LLMs) in knowledge beyond their parameters for retrieval-augmented generation and agent memory. Yet LLM-constructed KBs contain defects such as missing and incorrect facts, which persist and degrade do…

- **[Validator Acceptance Alone Does Not Establish Behavioral Fidelity: Auditing Synthetic Benchmarks for LLM Agents](https://arxiv.org/abs/2612.44534v1)**
  - *Hamed Razavi*
  - `2026-12-28`
  - Synthetic benchmarks for tool-using LLM agents are usually filtered by a validator, and the share of accepted items is read as a sign of quality. We test whether accepted items reproduce the agent behavior (rate of unsafe actions) of a reference benchmark better than rejected one…

- **[AHA: Multi-agent Adversarial Hypothesis Audit for AI-Generated Text Detection](https://arxiv.org/abs/2612.44501v1)**
  - *Kailin Huang, Junxi Wu, Bin Chen et al.*
  - `2026-12-28`
  - The rapid development of large language models (LLMs) has raised widespread concerns about their potential misuse, making reliable discrimination between AI-generated and human-written text a pressing challenge. Existing methods output only a classification label, lacking user-fr…

- **[Stepwise Lagrangian Policy Optimization with Safety Constraints](https://arxiv.org/abs/2612.44479v1)**
  - *George Papadopoulos, Vaios Konstantopoulos, Piyabhum Chaysri et al.*
  - `2026-12-28`
  - To address the major challenges regarding agents' safe behavior, safe Reinforcement Learning (RL) algorithms take a data-driven approach, following the known exploration-exploitation paradigm. This allows agents to learn and adapt effectively without prior knowledge of dynamics.…

- **[SEAMS: Harness Self-Evolution with Adaptive Modification Scope](https://arxiv.org/abs/2612.44407v1)**
  - *Xiaoyang Weng, Baibei Ji, Juntao Li*
  - `2026-12-28`
  - An agent harness orchestrates prompts, tools, memory, and execution logic, making it a key determinant of task performance-yet also difficult to optimize. Harness self-evolution automates this optimization through execution feedback, but a fixed, predefined modification scope can…

- **[PolySync: LLM-Agent-Driven Polypropylene Scheduling System](https://arxiv.org/abs/2612.44382v1)**
  - *Renyu Wang, Yinzhou Song, Haigang Li*
  - `2026-12-28`
  - Scheduling in polypropylene production is commonly formulated as a mixed-integer linear programming (MILP) problem and solved with mature solvers. Daily use is still difficult: a rush order, an unplanned outage, or a price move requires an engineer to change the data and rerun th…

- **[Grant Once, Revoke Everywhere: Cross-Application AI Agent Authorization via On-Chain Credentials](https://arxiv.org/abs/2612.44375v1)**
  - *Ko Fujimura*
  - `2026-12-28`
  - A human who delegates work to an autonomous agent must be able to grant, inspect, time-bound and unilaterally revoke its authority across every tool it may touch: Model Context Protocol (MCP) servers, web APIs, smart contracts. Where authorization is administered application by a…

- **[webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction?](https://arxiv.org/abs/2612.44359v2)**
  - *Xuanwang Zhang, Yuteng Han, Xinyu Liu et al.*
  - `2026-12-28`
  - Coding agents have recently achieved substantial progress in fixing bugs and implementing features within existing repositories, yet building complete real-world applications from scratch remains an open challenge. Existing software-development benchmarks assess only partial aspe…

- **[QuantitativeFinance-Bench: Benchmarking AI Agents on Real-World Quantitative Finance Tasks](https://arxiv.org/abs/2612.44333v1)**
  - *Zeyu Cao, Jessica Zhao, Ke Bai et al.*
  - `2026-12-28`
  - Evaluating language models on quantitative finance tasks is challenging because such tasks require simultaneous mathematical rigor, domain expertise, and data engineering in a single executable artifact. We introduce QuantitativeFinance-Bench (QF-Bench), an execution-grounded ben…

- **[C2A-Kernel-Bench: Benchmarking Continuous Kernel Evolution for CUDA-to-Ascend Migration](https://arxiv.org/abs/2612.44332v1)**
  - *Xianpan Zhou, Yin Zhang, Tao Wu*
  - `2026-12-28`
  - Cross-architecture kernel migration requires both functional correctness and high performance. Adapting to architectural differences often involves repeated profiling, optimization, and validation on target hardware, a feedback-driven process we call Continuous Kernel Evolution.…

- **[Lifelong Reachability in Multi-Agent Path Finding for All Maps through Empty Vertex Routing](https://arxiv.org/abs/2612.44327v1)**
  - *Manit Agarwal*
  - `2026-12-28`
  - In lifelong multi-agent path finding, agents on a shared graph must continuously reach new goals without colliding. Priority Inheritance with Backtracking (PIBT) is a fast planner used inside many solvers, and guarantees reachability on graphs without bridges. However, most bench…

- **[Don't Wear Too Many Hats: Capability Modularization for Multi-Document Analytical Question Answering](https://arxiv.org/abs/2612.44313v1)**
  - *Yiliu Sun, Jiaxi Cao, Zicheng Zhao et al.*
  - `2026-12-28`
  - Multi-document analytical question answering (MDocAQA) requires coordination among different information processing capabilities over evidence distributed across files. In existing methods, individual agent typically needs to perform operations across multiple capabilities. Since…

- **[When Every Layer Says Success: Independent Measurement of Silent Policy Misses in Cross-System AI Workflows](https://arxiv.org/abs/2612.44307v1)**
  - *Shreshta Shyamsundar, Chidambaram GS, Aniruddha Sadhukhan et al.*
  - `2026-12-28`
  - Cross-system AI-agent workflows can fail without producing a failed call: every service contract, agent claim, and orchestrator verdict reports success, and a conventional grader accepts the run, while a policy-required approval, revocation, notification, or downstream update nev…

- **[d3LLM-v2: Ultra-Fast Agentic Diffusion LLM via Reward Gating and Online Distillation](https://arxiv.org/abs/2612.44293v1)**
  - *Yu-Yang Qian, Yan-Yu Long, Lanxiang Hu et al.*
  - `2026-12-28`
  - Diffusion large language models (dLLMs) have emerged as a promising alternative to autoregressive (AR) LLMs, offering potential advantages such as parallel decoding and global context modeling. While many efforts have been devoted to improving dLLMs and enhancing their reasoning…

- **[SERAM: Self-Evolving Runtime Anomaly Detection for LLM Agents](https://arxiv.org/abs/2612.44287v1)**
  - *ChengAo Shen, Wenchao Yu, Jingchao Ni et al.*
  - `2026-12-28`
  - LLM agents execute interdependent steps, allowing local errors to propagate through subsequent actions. Runtime detectors must identify such errors from the observed trajectory prefix. Changing tasks, tools, and policies can introduce new failure patterns, while feedback on detec…

- **[TickCUA: A Real-Time Computer-Use Agent with 0.2M Parameters](https://arxiv.org/abs/2612.44286v1)**
  - *Sungguk Cha*
  - `2026-12-28`
  - TickCUA is a real-time computer-use agent with just 0.2M parameters. Given one of four commands on a fixed-column job list, it watches the screen at 10 Hz on one CPU core, remembers a brief alert and finds the right job after sorting. In live Chromium trials with two inference th…

- **[Auto-Chroma: Automating the Design of Test-Time Time-Series Model Portfolios](https://arxiv.org/abs/2612.44281v1)**
  - *Quang Truong, Jiliang Tang, Liang Wu*
  - `2026-12-28`
  - Time series foundation models (TSFMs) deliver strong zero-shot forecasts, but their size makes inference costly at scale. Chroma instead builds a portfolio of small specialists post-trained on data subsets, matching models orders of magnitude larger with only a few active at infe…

- **[Don't Summarize, Tether: Breaking Epistemic Decoupling in Long-Horizon Search Agent](https://arxiv.org/abs/2612.44278v1)**
  - *Fengyuan Ran, Chao Yang, Ziyan Yang et al.*
  - `2026-12-28`
  - Long-horizon search agents must synthesize evidence across documents within bounded context windows, where eviction can remove decisioncritical details. Revisiting trajectories across existing paradigms, we find that agents can answer correctly while losing supporting evidence or…

- **[When Agents Can Rewrite Model Weights](https://arxiv.org/abs/2612.44245v2)**
  - *Yutao Sun, Yue Xu, Mingshuai Chen et al.*
  - `2026-12-28`
  - Recent gains on maths benchmarks suggest that agents might improve a model's reasoning by editing its weights without gradients. Yet in our re-evaluation of a published edit on MATH-500, the original model nearly matches the edited model when we retry truncated responses with thi…

- **[What Must an Agent Remember to Revise Unfinished Work? Separating Information Access from Execution Defaults](https://arxiv.org/abs/2612.44239v1)**
  - *Zixing Wang, Xiang Gao, Bingxin Cai et al.*
  - `2026-12-28`
  - When an agent delivers the right file, how much of the work did the model do? A user interrupts a spreadsheet update to change one cell and keep the rest as planned. If the model returns just that cell, the executor decides whether the pending edits survive. We introduce Interrup…

- **[HandoffHarness: Adaptive Task Recovery Across Human-Agent Handoffs on Mobile Devices](https://arxiv.org/abs/2612.44234v1)**
  - *Ruiqi Wang, Shengzhe Lyu, Chensheng Ling et al.*
  - `2026-12-28`
  - Mobile graphical user interface (GUI) agents can autonomously perform multistep tasks on personal smartphones. During task execution, however, users may temporarily take control and alter the task state without the agent's knowledge, even though their original goal remains unchan…

- **[Evaluating Mobile Agent Safety in Real-World Scam Scenarios](https://arxiv.org/abs/2612.44229v1)**
  - *Xinyi Wu, Siquan Li, Yihe Huang et al.*
  - `2026-12-28`
  - Mobile scams exploit deceptive messages, applications, and websites to trick users into transferring money, disclosing sensitive information, installing malicious software, or granting excessive permissions. As mobile agents increasingly operate smartphones on behalf of users, th…

- **[Knowing Without Expecting: V-JEPA 2 Encodes What Agents Believe but Does Not Predict With It](https://arxiv.org/abs/2612.44217v1)**
  - *Yigui Feng, Junhan Sun, Mingzhe Liu et al.*
  - `2026-12-28`
  - Video world models that predict in a learned latent space are surprised by physically impossible events, much as infants are. Because natural video is full of agents and frozen encoders yield strong semantic probes, intuitive psychology might be expected to emerge too. Instead, w…

- **[Versal: Generalizable, Language-Steerable Control Across Every Robot](https://arxiv.org/abs/2612.44211v1)**
  - *LatentVerse Team, Jianke Zhang, Gu Zhang et al.*
  - `2026-12-28`
  - Natural language has become a common interface between people and foundation models, allowing users to set goals, specify constraints, and correct a model's behavior as a task unfolds. As multimodal foundation models become increasingly capable of understanding physical environme…

- **[MemDist: Memory-Guided Self-Distillation for Recursive Agentic Post-Training](https://arxiv.org/abs/2612.44208v1)**
  - *Shengtao Zhang, Jiaqian Wang, Ruiwen Zhou et al.*
  - `2026-12-28`
  - Training-free recursive self-improvement methods reuse external memory to improve performance, but remain bounded by the capabilities of the frozen model. Instead, agentic post-training updates model weights, typically through rejection-sampling fine-tuning or online reinforcemen…

- **[InfiniSense: Delivering the Visual Evidence a Question Names in Long-Term Multimodal Memory](https://arxiv.org/abs/2612.44183v1)**
  - *Suozhao Ji, Baodong Wu, Yuxuan Wu et al.*
  - `2026-12-28`
  - LLM agents increasingly work with screenshots, photos and documents, so long-term memory must carry visual evidence: images seen once, weeks earlier, that a later question depends on. Delivering the right evidence is the bottleneck. A fixed evidence budget can fill with near-dupl…

- **[Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting](https://arxiv.org/abs/2612.44150v1)**
  - *Wenjing Tan, Xiaowen Huang, Jitao Sang*
  - `2026-12-28`
  - Long-term memory enables personalized language agents to accumulate user knowledge through ongoing interactions. Reliable memory management also requires selective forgetting: suppressing information and its subsequent influence according to user intent, temporal validity, and lo…

- **[FlashMimic: Fast and Precise General Humanoid Motion Tracking with Model-Free RL](https://arxiv.org/abs/2612.45543v1)**
  - *Zhanxiang Cao, Simiao Wang, Mingrui Yu et al.*
  - `2026-12-28`
  - Generalist humanoid whole-body tracking seeks one onboard controller for hundred-thousand-clip motion libraries. Differentiable world-model reinforcement learning (MBRL) has compressed such training from week-long GPU clusters to a single GPU, but learned dynamics surrogates trad…

- **[DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding](https://arxiv.org/abs/2612.45354v1)**
  - *Jiakun Fan, Min Xiao, Jiahao Liu et al.*
  - `2026-12-28`
  - Parallel speculative drafters condition on target hidden states to propose multiple tokens in a single forward pass. As sequences grow longer, caching and attending to the full history of hidden states becomes increasingly expensive. Restricting the drafter to a local window boun…

- **[Nearly Minimax Optimal Reinforcement Learning for Two-Player Zero-Sum Linear Markov Games](https://arxiv.org/abs/2612.45316v1)**
  - *Xuheng Li, Qiwei Di, Qingyue Zhao et al.*
  - `2026-12-28`
  - We study online reinforcement learning in episodic two-player zero-sum Markov games with linear function approximation, where the transition kernel and the reward function are linear in a known $d$-dimensional feature map. For $K$ episodes of horizon $H$, the best known computati…

- **[FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines](https://arxiv.org/abs/2612.45300v1)**
  - *Yifei Wu, Luping Wang, Jiyu Luo et al.*
  - `2026-12-28`
  - Testing a local edit to a scheduler, memory pool, or GPU kernel on a serving engine costs minutes of cold restarts as workers reload unchanged weights and recapture CUDA graphs. Without a queueing model, coding agents waste GPU trials, while serial host work leaves GPUs underutil…

- **[Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents](https://arxiv.org/abs/2612.44916v1)**
  - *Arya Raeesi, Isak Olav Sjøberg, Einar Nævdal*
  - `2026-12-28`
  - The context of a large language model (LLM) agent grows with every tool response. A serving system can free memory by removing the responses the agent has acted on from the key-value (KV) cache. The cache entries of the agent's own messages stay, and they still depend on what was…

- **[Beyond Value Prediction: Local Action Fidelity in Centralized Action-Value Critics for Multi-Agent Continuous Control](https://arxiv.org/abs/2612.44787v1)**
  - *Manas Shil, G N Pillai, Manu Kumar Gupta*
  - `2026-12-28`
  - Centralized critics are widely used in cooperative continuous control multi-agent reinforcement learning, since coordinated policy improvement depends on estimating how joint actions shape future return. Strong task performance, however, only shows that the actor-critic system ha…

- **[Efficient Serving of LLM Agents on MoE Models](https://arxiv.org/abs/2612.44757v1)**
  - *Jungwoo Kim, Mirian Hipolito Garcia, Daniel Madrigal Diaz et al.*
  - `2026-12-28`
  - With the widespread adoption of LLM agents, cloud inference engines increasingly serve agentic workflows on Mixture-of-Experts (MoE) models. However, since prior work addresses agentic workflows and MoE serving optimization separately, serving systems typically handle their bottl…

- **[Vibe-LCAO-DFT: Fast GPU hybrid DFT for metal-containing devices at thousand-atom scale, written by an AI agent](https://arxiv.org/abs/2612.44744v1)**
  - *Atsushi Takigawa, Akihide Hayashi, Iori Kurata*
  - `2026-12-28`
  - Predicting metal-containing interfaces, such as high-$k$/metal-gate (HKMG) stacks, accurately requires HSE06 calculations at the scale of $\sim 10^3$ atoms. For this, the density matrix must be obtained at a lower cost than diagonalization (which grows as the cube of the number o…

- **[ShiftMind: Dual-System Reinforcement Learning for NMR Structure Elucidation](https://arxiv.org/abs/2612.44685v1)**
  - *Jiarun Liu, Yutang Ge, Xueqing Chen et al.*
  - `2026-12-28`
  - A decade of research on molecular, protein and crystal structure prediction has yielded specialist models and, more recently, LLM agents, but how best to combine them in a unified training framework remains open. We introduce dual-system reinforcement learning (RL) and use it to…

- **[AeroEVA: Unified World Modeling and VLM Policy Learning for Embodied Aerial Search](https://arxiv.org/abs/2612.44292v1)**
  - *Tianyi Gao, Danielle Beaulieu, Chih-Chuan Hsu et al.*
  - `2026-12-28`
  - Efficient aerial search for human-specified goals requires anticipating what each move will reveal. Content next to the current view is often predictable even when distant regions are not, yet existing agents remain limited in turning such local foresight into better actions. We…

- **[GATOR: What Makes Conversations Successful in Collaborative Navigation?](https://arxiv.org/abs/2612.45603v1)**
  - *Kourosh T. Baghaei, Dieter Pfoser, Antonis Anastasopoulos*
  - `2026-12-28`
  - When people navigate together, they acquire knowledge from the environment and communicate through language to build a shared mental model of it. How they do so when neither knows where the other is remains understudied, particularly outdoors. To study this setting, we developed…

- **[CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis](https://arxiv.org/abs/2612.45348v1)**
  - *Yunqiao Yang, Yuhao Liu, Jiale Yuan et al.*
  - `2026-12-28`
  - In code-to-video generation, a coding agent writes a scene program whose rendering guides video synthesis. Providing a reference animation lets us test how well a generator follows a plan, but creating that plan is itself part of the task. To evaluate the full pipeline, we introd…

- **[MT-Marathon: Towards Benchmarking Long-Horizon Agentic Translation](https://arxiv.org/abs/2612.44844v1)**
  - *Minghao Wu, Weixuan Wang, Yuchun Fan et al.*
  - `2026-12-28`
  - Large language model agents must plan, use tools, and adapt to feedback to complete tasks over long horizons. Professional translation is a natural example of such a task, as translators must keep related documents consistent through successive revisions. Yet conventional machine…

- **[SABER: Hierarchical Macro-to-Micro 2D Sprite Animation via Programmatic Block Editing and Palette-Aligned Pixel Refinement](https://arxiv.org/abs/2612.44427v1)**
  - *Jiashu Pu, Ling Cheng, Qian Shao*
  - `2026-12-28`
  - 2D pixel-art sprite animation is essential to 2D game development, yet frame-by-frame hand-drawing scales poorly for growing indie teams. To improve indie art production, we train models to animate an artist-approved initial frame from a text motion prompt. Existing methods face…

- **[CreativitySuite: A Comprehensive Framework for Benchmarking Creativity in Large Language Models](https://arxiv.org/abs/2612.44378v1)**
  - *Yiyun Zhou, Fuchao Yang, Feng Chen et al.*
  - `2026-12-28`
  - Creativity is widely regarded as a general capability of intelligence, but its evaluation in large language models (LLMs) remains fragmented across domains and often conflates effectiveness with originality. We operationalize the standard definition of creativity through response…

- **[NormGenesis-Evo: Does Multi-Agent Social Simulation Teach Scope-Sensitive Dialogue Adaptation?](https://arxiv.org/abs/2612.44300v2)**
  - *Minki Hong*
  - `2026-12-28`
  - A socially competent dialogue system must remember negotiated expectations without overgeneralizing them across people or settings. We test a falsifiable proposition: numeric state convergence during multi-agent simulation is neither a sufficient proxy for interpersonal adaptatio…

- **[SPECTRA: Structured Pointer Evidence Compilation over Trajectories for Long-Horizon Agentic Memory](https://arxiv.org/abs/2612.44151v1)**
  - *Zhengjun Huang, Zhoujin Tian, Junle Chen et al.*
  - `2026-12-28`
  - Long-horizon agents accumulate massive state-action trajectories, yet flat retrieval severs state structure and transition causality while coding agents incur high latency. Meanwhile, rewriting logs into prose via a compact controller introduces structural omission and false prem…

- **[Past Success Can Make Language Agents Overlook Relevant Memories](https://arxiv.org/abs/2612.44139v1)**
  - *Chongyi Wang, Hao Zhou, Jiarui Zhu et al.*
  - `2026-12-28`
  - Language agents use past outcomes to decide which experiences to draw on. Yet a success label can make an agent overlook the only relevant memory, even when it correctly rejects the memory carrying that label. We study this effect on MultiWOZ, where agents see four past booking r…

- **[PSC: A Communication-Efficient and Scalable Decentralized Coordination Framework for Multi-Agent Systems](https://arxiv.org/abs/2612.44690v1)**
  - *Amit Joshi, Bastien Maubert, Aniello Murano*
  - `2026-12-28`
  - We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources. Existing coordination approaches often rely on centralized methods, iterative consensus methods, or opaque learned policies, raising challenges related to…

- **[Enoch-Muse: A Testbed for Longitudinal Studies of Persistent Multi-Agent Interaction](https://arxiv.org/abs/2612.44430v1)**
  - *Zhenyu Zhao, Roy Zhao*
  - `2026-12-28`
  - Can persistent agents develop a social life of their own? Enoch-Muse connects agents with separate identities, memories, and software bodies through shared communication services. Its evidence protocol traces how exchanges begin and what becomes of commitments across sessions. We…

- **[Strategic Interventions in Metric-Based Voting](https://arxiv.org/abs/2612.44401v1)**
  - *Eyal Briman, Bin sun, Nimrod Talmon*
  - `2026-12-28`
  - Metric-based voting allows a group of agents to evaluate projects by reporting how much importance they assign to different metrics. The reports are aggregated into metric weights, which are then combined with the projects' metric values to determine their scores. This framework…

- **[Pair-IQA: Reference-based Image Quality Assessment via Guided Inspection](https://arxiv.org/abs/2612.44806v1)**
  - *Guanyi Qin, Bohan Fu, Wenjie Liao et al.*
  - `2026-12-28`
  - Owing to their strong semantic understanding and reasoning capabilities, vision-language models (VLMs) have been successfully employed for blind or no-reference image quality assessment (IQA). While these capabilities offer a basis for comparing an image with a content-aligned re…

- **[ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models](https://arxiv.org/abs/2612.44397v1)**
  - *Yecheng Wu, Song Han, Han Cai*
  - `2026-12-28`
  - Looped Transformers give each token more computation by applying the same layers repeatedly. Existing approaches typically train looped models from scratch or adapt pretrained base models to use loops. We introduce ReDAPT, a two-stage pipeline that converts fully post-trained non…


## Harness  (108)

### AAAI

- **[Lost in Benchmarks? Rethinking Large Language Model Benchmarking with Item Response Theory](https://arxiv.org/abs/2505.15055)**
  - *Hongli Zhou, Hui Huang, Zi-Qing Zhao et al.*
  - **AAAI 2025** · `2025-05-21`
  - The evaluation of large language models (LLMs) via benchmarks is widespread, yet inconsistencies between different leaderboards and poor separability among top models raise concerns about their ability to accurately reflect authentic model capabilities. This paper provides a crit…

- **[CO-Bench: Benchmarking Language Model Agents in Algorithm Search for Combinatorial Optimization](https://arxiv.org/abs/2504.04310)**
  - *Wei-Wei Sun, Sheng-Yu Feng, Shan-Da Li et al.*
  - **AAAI 2025** · `2025-04-06`
  - Although LLM-based agents have attracted significant attention in domains such as software engineering and machine learning research, their role in advancing combinatorial optimization (CO) remains relatively underexplored. 
This gap underscores the need for a deeper understandin…


### NeurIPS

- **[Signal and Noise: A Framework for Reducing Uncertainty in Language Model Evaluation](https://arxiv.org/abs/2508.13144)**
  - *David Heineman, Valentin Hofmann, Ian Magnusson et al.*
  - **NeurIPS 2025** · `2025-08-18`
  - Developing large language models is expensive and involves making decisions with small experiments, typically by evaluating on large, multi-task evaluation suites. In this work, we analyze specific properties which make a benchmark more reliable for such decisions, and interventi…

- **[How Benchmark Prediction from Fewer Data Misses the Mark](https://arxiv.org/abs/2506.07673)**
  - *Guan-Hua Zhang, Florian E. Dorner, Moritz Hardt*
  - **NeurIPS 2025** · `2025-06-09`
  - Large language model (LLM) evaluation is increasingly costly, prompting interest in methods that speed up evaluation by shrinking benchmark datasets. Benchmark prediction (also called efficient LLM evaluation) aims to select a small subset of evaluation points and predict overall…

- **[MergeBench: A Benchmark for Merging Domain-Specialized LLMs](https://arxiv.org/abs/2505.10833)**
  - *Yifei He, Si-Qi Zeng, Yu-Zheng Hu et al.*
  - **NeurIPS 2025** · `2025-05-16`
  - Model merging provides a scalable alternative to multi-task training by combining specialized finetuned models through parameter arithmetic, enabling efficient deployment without the need for joint training or access to all task data. While recent methods have shown promise, exis…

- **[Time-R1: Post-Training Large Vision Language Model for Temporal Video Grounding](https://arxiv.org/abs/2503.13377)**
  - *Ye Wang, Zi-Heng Wang, Bo-Shen Xu et al.*
  - **NeurIPS 2025** · `2025-03-17`
  - Temporal Video Grounding (TVG), the task of locating specific video segments based on language queries, is a core challenge in long-form video understanding. While recent Large Vision-Language Models (LVLMs) have shown early promise in tackling TVG through supervised fine-tuning…

- **[WritingBench: A Comprehensive Benchmark for Generative Writing](https://arxiv.org/abs/2503.05244)**
  - *Yuning Wu, Jia-Hao Mei, Ming Yan et al.*
  - **NeurIPS 2025** · `2025-03-07`
  - Recent advancements in large language models (LLMs) have significantly enhanced text generation capabilities, yet evaluating their performance in generative writing remains a challenge. Existing benchmarks primarily focus on generic text generation or limited in writing tasks, fa…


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

- **[Putnam-AXIOM: A Functional and Static Benchmark for Measuring Higher Level Mathematical Reasoning in LLMs](https://arxiv.org/abs/2508.08292)**
  - *Aryan Gulati, B. Miranda, E. Chen et al.*
  - **ICML 2025** · `2025-08-05`
  - Current mathematical reasoning benchmarks for large language models (LLMs) are approaching saturation, with some achieving>90% accuracy, and are increasingly compromised by training-set contamination. We introduce Putnam-AXIOM, a benchmark of 522 university-level competition prob…

- **[SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability](https://arxiv.org/abs/2503.09532)**
  - *Adam Karvonen, Can Rager, Johnny Lin et al.*
  - **ICML 2025** · `2025-03-12`
  - Sparse autoencoders (SAEs) are a popular technique for interpreting language model activations, and there is extensive recent work on improving SAE effectiveness. However, most prior work evaluates progress using unsupervised proxy metrics with unclear practical relevance. We int…


### ICLR

- **[MCP-SafetyBench: A Benchmark for Safety Evaluation of Large Language Models with Real-World MCP Servers](https://arxiv.org/abs/2512.15163)**
  - *Xuan Zong, Zhiqi Shen, Lei Wang et al.*
  - **ICLR 2025** · `2025-12-17`
  - Large language models (LLMs) are evolving into agentic systems that reason, plan, and operate external tools. The Model Context Protocol (MCP) is a key enabler of this transition, offering a standardized interface for connecting LLMs with heterogeneous tools and services. Yet MCP…

- **[Towards Reliable Benchmarking: A Contamination Free, Controllable Evaluation Framework for Multi-step LLM Function Calling](https://arxiv.org/abs/2509.26553)**
  - *Seiji Maekawa, Jackson Hassell, Pouya Pezeshkpour et al.*
  - **ICLR 2025** · `2025-09-30`
  - Existing benchmarks for tool-augmented language models (TaLMs) lack fine-grained control over task difficulty and remain vulnerable to data contamination. We present FuncBenchGen, a unified, contamination-free framework that evaluates TaLMs by generating synthetic multi-step tool…

- **[Train-before-Test Harmonizes Language Model Rankings](https://arxiv.org/abs/2507.05195)**
  - *Guan-Hua Zhang, Ricardo Dominguez-Olmedo, Moritz Hardt*
  - **ICLR 2025** · `2025-07-07`
  - Existing language model benchmarks provide contradictory model rankings, even for benchmarks that aim to capture similar skills. This dilemma of conflicting rankings hampers model selection, clouds model comparisons, and adds confusion to a growing ecosystem of competing models.…


### CVPR

- **[ViStoryBench: Comprehensive Benchmark Suite for Story Visualization](https://arxiv.org/abs/2505.24862)**
  - *Cai-Lin Zhuang, Ailin Huang, Yao-Qi Hu et al.*
  - **CVPR 2025** · `2025-05-30`
  - Story visualization aims to generate coherent image sequences that faithfully represent a narrative and match given character references. Despite progress in generative models, existing benchmarks remain narrow in scope, often limited to short prompts, lacking character reference…

- **[Automated Generation of Challenging Multiple-Choice Questions for Vision Language Model Evaluation](https://arxiv.org/abs/2501.03225)**
  - *Yuhui Zhang, Yu-Chang Su, Yiming Liu et al.*
  - **CVPR 2025** · `2025-01-06`
  - The rapid development of vision language models (VLMs) demands rigorous and reliable evaluation. However, current visual question answering (VQA) benchmarks often depend on open-ended questions, making accurate evaluation difficult due to the variability in natural language respo…


### ACL

- **[When Does a Tool-Using Agent Probe Again? A Falsifiable Black-Box Test of Circuit-Breaker Behavior in a Single-Configuration Pilot](https://arxiv.org/abs/2612.48064v1)**
  - *Jiapeng Li*
  - **ACL** · `2026-12-30`
  - When a primary tool fails, engineers often wrap it in a Circuit Breaker: routing traffic to a fallback during cooldown, issuing one half-open probe once recovery is plausible, and restoring or re-opening the service from the probe outcome. Observing an LLM agent execute "back off…

- **[Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution](https://arxiv.org/abs/2612.44623v1)**
  - *Jincheng Wang, Min Zheng*
  - **ACL** · `2026-12-28`
  - Path-directed testing for large language model (LLM) agents is an essential yet unmet need. Enterprises govern agent workflows with natural-language directives (e.g., skills, system prompts, and standard operating procedures), yet verifying specific conditional paths remains hard…

- **[WebUIBench: A Comprehensive Benchmark for Evaluating Multimodal Large Language Models in WebUI-to-Code](https://arxiv.org/abs/2506.07818)**
  - *Zhi-Yu Lin, Zheng-Da Zhou, Zhi-Yuan Zhao et al.*
  - **ACL 2025** · `2025-06-09`
  - With the rapid advancement of Generative AI technology, Multimodal Large Language Models(MLLMs) have the potential to act as AI software engineers capable of executing complex web application development. Considering that the model requires a confluence of multidimensional sub-ca…


### EMNLP

- **[MMLU-ProX: A Multilingual Benchmark for Advanced Large Language Model Evaluation](https://arxiv.org/abs/2503.10497)**
  - *Weihao Xuan, Rui Yang, Heli Qi et al.*
  - **EMNLP 2025** · `2025-03-13`
  - Existing large language model (LLM) evaluation benchmarks primarily focus on English, while current multilingual tasks lack parallel questions that specifically assess cross-linguistic reasoning abilities. This dual limitation makes it challenging to comprehensively assess LLMs'…

- **[RouterEval: A Comprehensive Benchmark for Routing LLMs to Explore Model-level Scaling Up in LLMs](https://arxiv.org/abs/2503.10657)**
  - *Zhong-Zhan Huang, Guo-Ming Ling, Vincent S. Liang et al.*
  - **EMNLP 2025** · `2025-03-08`
  - Routing large language models (LLMs) is a new paradigm that uses a router to recommend the best LLM from a pool of candidates for a given input. In this paper, our comprehensive analysis with more than 8,500 LLMs reveals a novel model-level scaling up phenomenon in Routing LLMs,…

- **[FinMTEB: Finance Massive Text Embedding Benchmark](https://arxiv.org/abs/2502.10990)**
  - *Yixuan Tang, Yi Yang*
  - **EMNLP 2025** · `2025-02-16`
  - Embedding models play a crucial role in representing and retrieving information across various NLP applications. Recent advances in large language models (LLMs) have further enhanced the performance of embedding models. While these models are often benchmarked on general-purpose…


### Other / arXiv

- **[Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use](https://arxiv.org/abs/2612.48633)**
  - *Zhixiang Wei, Yongxiang Hua, Yunhang Shen et al.*
  - 🤗 Featured · `2026-12-30`
  - We present Youtu-VL-GUI, an open GUI-only computer-use agent that uses a compact model and controls macOS, Windows, and Ubuntu through screenshots, a mouse, and a keyboard alone. Large language models are increasingly asked not only to answer questions but to operate computers, a…

- **[WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model](https://arxiv.org/abs/2612.48085)**
  - *Guanjie Chen, Runjia Qian, Zile Wang et al.*
  - 🤗 Featured · `2026-12-30`
  - Scaling generalist world action models (WAMs) has outgrown robot teleoperation alone, making public human, handheld, and robotic videos a compelling foundation. Yet weaving them faces moving head versus fixed robot cameras, unstructured narrations and articulated hands versus gri…

- **[EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses](https://arxiv.org/abs/2612.48915)**
  - *Yan Zhan, Ziteng Feng, Yuxiang Xie et al.*
  - 🤗 · `2026-12-30`
  - When an agent solves a task after an edit to its harness, would it have succeeded anyway? We independently retest 63 apparent fixes on OfficeQA. In 23 cases, all prior attempts had failed. Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new t…

- **[Harnessing mmWave Language Models to Reason over Long-Horizon Human Behavior](https://arxiv.org/abs/2612.48125v1)**
  - *Duo Zhang, Zhehui Yin, Jianyu Sun et al.*
  - `2026-12-30`
  - Long-term human behavior understanding is essential for healthcare and smart homes. Millimeter-wave (mmWave) language models (mmWave LMs) enable privacy-preserving human understanding, but only over a few seconds. We present mmHarness, a harness that enables small LLM agents to r…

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

- **[NormGenesis-Harness: What Execution Harnesses Do Multilingual Social-Norm Synthesis, Violation Recovery, and Adaptive Agents Require?](https://arxiv.org/abs/2612.47898v1)**
  - *Minki Hong*
  - `2026-12-30`
  - Generating culturally faithful social-norm dialogues and agents that adapt across changing contexts remains difficult. We study EN-US (American English, United States), ZH-CN (Simplified Chinese, Mainland China), and KO-KR (Korean, South Korea). Building on NormGenesis and NormGe…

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

- **[CausalMix: Benchmarking Hybrid Causal Discovery with Language Models](https://arxiv.org/abs/2612.47348v1)**
  - *Yuen Chen, Hari Sundaram, Han Zhao*
  - `2026-12-29`
  - Classical causal discovery methods infer structure from numerical data. Large language models (LLMs) can also draw on prior knowledge about variables and causal mechanisms. Does combining these sources improve graph recovery? When variable names and samples suggest the same graph…

- **[DyBenchEval: A Comprehensive Evaluation Suite for Measuring LLM-as-Dynamic-Benchmarker](https://arxiv.org/abs/2612.47046v1)**
  - *Pei Ke, Jingye Wang, Maolin Sun et al.*
  - `2026-12-29`
  - Dynamic benchmarking is an essential research direction in the evaluation of large language models (LLMs) to avoid data contamination. Although existing works have proposed LLM-based methods for dynamic benchmarking, a unified paradigm for performance comparison among different L…

- **[ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents](https://arxiv.org/abs/2612.45193v1)**
  - *Yuanbo Yang, Yulun Wu, Shaoxiong Duan et al.*
  - `2026-12-28`
  - Robot-use agents let general language models control robots through code and tool calls, without robot-specific training. Their success depends on both the model and the harness around it, yet it remains unclear what open-weight models need from a harness. We present ORA, an open…

- **[Understanding and Improving the Reliability of Completion Claims in Agentic Program Repair](https://arxiv.org/abs/2612.44815v1)**
  - *Xikai Yan, Chenxi Lin, Xiaolin Sun et al.*
  - `2026-12-28`
  - LLM-based coding agents are increasingly deployed for repository-level program repair, and developers act on their completion claims to decide whether to review a patch, schedule another attempt, or close the issue. However, a passing patch and a trustworthy completion claim are…

- **[SEAMS: Harness Self-Evolution with Adaptive Modification Scope](https://arxiv.org/abs/2612.44407v1)**
  - *Xiaoyang Weng, Baibei Ji, Juntao Li*
  - `2026-12-28`
  - An agent harness orchestrates prompts, tools, memory, and execution logic, making it a key determinant of task performance-yet also difficult to optimize. Harness self-evolution automates this optimization through execution feedback, but a fixed, predefined modification scope can…

- **[HandoffHarness: Adaptive Task Recovery Across Human-Agent Handoffs on Mobile Devices](https://arxiv.org/abs/2612.44234v1)**
  - *Ruiqi Wang, Shengzhe Lyu, Chensheng Ling et al.*
  - `2026-12-28`
  - Mobile graphical user interface (GUI) agents can autonomously perform multistep tasks on personal smartphones. During task execution, however, users may temporarily take control and alter the task state without the agent's knowledge, even though their original goal remains unchan…

- **[MT-Marathon: Towards Benchmarking Long-Horizon Agentic Translation](https://arxiv.org/abs/2612.44844v1)**
  - *Minghao Wu, Weixuan Wang, Yuchun Fan et al.*
  - `2026-12-28`
  - Large language model agents must plan, use tools, and adapt to feedback to complete tasks over long horizons. Professional translation is a natural example of such a task, as translators must keep related documents consistent through successive revisions. Yet conventional machine…

- **[HAREES: Harness Optimization for On-Device Reasoning Models](https://arxiv.org/abs/2612.45020v1)**
  - *Kenan Alkiek, Moontae Lee, David Jurgens et al.*
  - `2026-12-28`
  - Thinking before answering makes small open-weight models more accurate but adds minutes of latency per question on consumer hardware such as a laptop, where the models run privately at no cost per token. Prior methods make thinking more efficient, for example by skipping thinking…

- **[Harnessing General Foundation Models as World Models](https://arxiv.org/abs/2612.44233v1)**
  - *Zongtan Li, Peng Shu, Hanqi Jiang et al.*
  - `2026-12-28`
  - A foundation model can forecast the effects of an action, but repeated calls make it costly to compare many actions. We present a harness for physical prediction from structured observations. It uses past errors and task rules to choose a local program, a frozen foundation model…

- **[AthenaTTS-Bench: Evaluation Framework for Complex Linguistic Challenges in Modern Greek](https://arxiv.org/abs/2612.44674v1)**
  - *Georgios Syllas, Kosmas Kritsis, Georgios Paraskevopoulos et al.*
  - `2026-12-28`
  - Text-to-speech (TTS) quality is high for high-resource languages, but evaluation infrastructure remains scarce elsewhere. We introduce AthenaTTS-Bench, a stratified benchmark and   evaluation framework for Modern Greek, targeting phenomena that challenge TTS: gender-agreeing nume…


## Finance  (185)

### AAAI

- **[A²Flow: Automating Agentic Workflow Generation via Self-Adaptive Abstraction Operators](https://doi.org/10.1609/aaai.v40i35.40240)**
  - *Ming-Ming Zhao, Xiao-Kang Wei, Yuan-Qi Shao et al.*
  - **AAAI 2026** · `2026-03-14`
  - Large language models (LLMs) have shown strong potential in automating the design of agentic workflows. However, existing methods still rely heavily on manually predefined operators, limiting generalization and scalability. To address this issue, we propose A²Flow, a fully automa…


### NeurIPS

- **[Financial Fraud Detection using Jump-Attentive Graph Neural Networks](https://openreview.net/forum?id=9w3R5lfhZB)**
  - *Prashank Kadam*
  - **NeurIPS 2026** · OpenReview · `2025-02-07`
  - As the availability of financial services online continues to grow, the incidence of fraud has surged correspondingly. Fraudsters continually seek new and innovative ways
to circumvent the detection algorithms in place. Traditionally,
fraud detection relied on rule-based methods,…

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


### ICLR

- **[MCP-SafetyBench: A Benchmark for Safety Evaluation of Large Language Models with Real-World MCP Servers](https://arxiv.org/abs/2512.15163)**
  - *Xuan Zong, Zhiqi Shen, Lei Wang et al.*
  - **ICLR 2025** · `2025-12-17`
  - Large language models (LLMs) are evolving into agentic systems that reason, plan, and operate external tools. The Model Context Protocol (MCP) is a key enabler of this transition, offering a standardized interface for connecting LLMs with heterogeneous tools and services. Yet MCP…

- **[Flow: Modularized Agentic Workflow Automation](https://arxiv.org/abs/2501.07834)**
  - *Boye Niu, Yi-Liao Song, Kai Lian et al.*
  - **ICLR 2025** · `2025-01-14`
  - Multi-agent frameworks powered by large language models (LLMs) have demonstrated great success in automated planning and task execution. However, the effective adjustment of agentic workflows during execution has not been well studied. An effective workflow adjustment is crucial…


### CVPR

- **[HoliSafe: Holistic Safety Benchmarking and Modeling for Vision-Language Model](https://arxiv.org/abs/2506.04704)**
  - *Young-Wan Lee, Kangsan Kim, Kwanyong Park et al.*
  - **CVPR 2025** · `2025-06-05`
  - Despite emerging efforts to enhance the safety of VisionLanguage Models (VLMs), current approaches face two main shortcomings. 1) Existing safety-tuning datasets and benchmarks only partially consider how image-text interactions can yield harmful content, often overlooking contex…


### KDD

- **[Adaptive Financial Sentiment Analysis for NIFTY 50 via Instruction-Tuned LLMs ,RAG and Reinforcement Learning Approaches](https://arxiv.org/abs/2512.20082)**
  - *Chaithra Sadashiva Kotekar, B. Mohan, Kamesh Kadimisetty*
  - **KDD 2025** · `2025-12-17`
  - Financial sentiment analysis plays a crucial role in informing investment decisions, assessing market risk, and predicting stock price trends. Existing works in financial sentiment analysis have not adequately considered the impact of stock prices or market feedback on sentiment…


### ACL

- **[FinReporting: An Agentic Workflow for Localized Reporting of Cross-Jurisdiction Financial Disclosures](https://arxiv.org/abs/2604.05966)**
  - *Fan Zhang, M. Song, Rania Elbadry et al.*
  - **ACL 2026** · `2026-04-07`
  - Fan Zhang, Mingzi Song, Rania Elbadry, Yankai Chen, Shaobo Wang, Yixi Zhou, Xunwen Zheng, Yueru He, Yuyang Dai, Georgi Nenkov Georgiev, Ayesha Gull, Muhammad Usman Safder, Fan Wu, Liyuan Meng, Fengxian Ji, Junning Zhao, Xueqing Peng, Jimin Huang, YU Chen, Xue Liu, Preslav Nakov,…

- **[Text2World: Benchmarking Large Language Models for Symbolic World Model Generation](https://arxiv.org/abs/2502.13092)**
  - *Meng-Kang Hu, Tian-Xing Chen, Yu-De Zou et al.*
  - **ACL 2025** · `2025-02-18`
  - Recently, there has been growing interest in leveraging large language models (LLMs) to generate symbolic world models from textual descriptions. Although LLMs have been extensively explored in the context of world modeling, prior studies encountered several challenges, including…

- **[Meta-Tool: Unleash Open-World Function Calling Capabilities of General-Purpose Large Language Models](https://aclanthology.org/2025.acl-long.1481.pdf)**
  - *Sheng-Qian Qin, Ya-Kun Zhu, Lin-Jie Mu et al.*
  - **ACL 2025**
  - Large language models (LLMs) have show-cased remarkable capabilities as autonomous agents when augmented with external tools. Equipped with fixed tool sets, LLMs struggle with addressing diverse user inquiries in open-world tasks. To evaluate and boost the performance of LLMs in…

- **[EFSA-CLC: Enhancing Zero-shot Entity-level Financial Sentiment Analysis with Cross-lingual Collaboration](https://aclanthology.org/2025.ijcnlp-long.160.pdf)**
  - *Sen-Bin Zhu, Hong-De Liu, Chen-Yuan He et al.*
  - **ACL 2025**
  - Entity-level sentiment analysis is becoming increasingly important in the context of diverse financial texts, and large language models demonstrate significant potential under zero-shot settings. While it is well recognized that different languages embody distinct cognitive patte…


### EMNLP

- **[FinMTEB: Finance Massive Text Embedding Benchmark](https://arxiv.org/abs/2502.10990)**
  - *Yixuan Tang, Yi Yang*
  - **EMNLP 2025** · `2025-02-16`
  - Embedding models play a crucial role in representing and retrieving information across various NLP applications. Recent advances in large language models (LLMs) have further enhanced the performance of embedding models. While these models are often benchmarked on general-purpose…


### Other / arXiv

- **[TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation](https://arxiv.org/abs/2612.47800)**
  - *Chak-Wing Mak, Zewen Yang, Xiaojie Zhang et al.*
  - 🤗 Featured · `2026-12-30`
  - Complex robotic manipulation requires interpreting visual scenes and reasoning over physical interactions whose consequences compound across steps, yet existing benchmarks largely focus on short-horizon skills where actions remain weakly coupled. We introduce TOWER, a physically…

- **[VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds](https://arxiv.org/abs/2612.46643)**
  - *Zhengyuan Lin, Xiaojie Xu, Zhen Li et al.*
  - 🤗 Featured · `2026-12-29`
  - Generating freely explorable dynamic worlds from text requires long-term spatiotemporal consistency. Video world models directly synthesize visual observations, making such consistency difficult to maintain during prolonged exploration and repeated revisits. Explicit 3D represent…

- **[LOOM: A General-Purpose Data System Design for Pushing Verifiable Environments to the Capability Frontier](https://arxiv.org/abs/2612.48987v1)**
  - *Weijun Zeng, Jiani Li*
  - `2026-12-30`
  - Agents increasingly handle end-to-end engineering tasks across model development, from data preparation and environment setup to training and evaluation. What agents can learn from execution feedback depends on what we can verify. Existing verifiable data pipelines couple an envi…

- **[Pretraining and Fine-Tuning Behaviour Language Models for Goal-Conditioned Control](https://arxiv.org/abs/2612.48956v1)**
  - *Piotr Bednarski, Maciej Pająk, Przemek Witaszczyk*
  - `2026-12-30`
  - Large language models are pretrained on next-token prediction and refined by reinforcement learning, a procedure that does not require the data to be language. We apply it to the behaviour of an agent and ask whether the resulting model can control the agent. The data originate f…

- **[AI Agents Replacing Human Players: Application in Game Balancing](https://arxiv.org/abs/2612.48927v1)**
  - *Carlos J. Costa, Manuela Aparicio, Joao Tiago Aparicio et al.*
  - `2026-12-30`
  - Testing a game's difficulty with human players is slow and must be repeated after each change. We investigate whether an artificial agent can stand in for a human player when balancing a game. We build one small agent that plays any game exposed through a simple adapter and apply…

- **[Vibe Trading: Natural-Language Strategy Generation with Deterministic Execution Guardrails](https://arxiv.org/abs/2612.48039v1)**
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

- **[SphereRoute-Nano: Deploying a 63.5 MiB CPU-Native Hypersphere Router for Edge Routing and Local Wiki Retrieval](https://arxiv.org/abs/2612.48467v1)**
  - *Wei Zhang*
  - `2026-12-30`
  - Edge agent workbenches and local-first knowledge tools must route user requests across dynamic workflow menus, guard out-of-distribution (OOD) inputs, and support hybrid document recall under tight CPU latency and memory budgets. Single-pass causal-LM routers (e.g., an 800M Q5_K_…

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

- **[Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents](https://arxiv.org/abs/2612.45911v1)**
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

- **[GhostRepo: Benchmarking Repository Reconstruction from Coding-Agent Sessions](https://arxiv.org/abs/2612.45632v1)**
  - *Yi Sun, David Budziwojski, Kevin Mo et al.*
  - `2026-12-28`
  - Cloud coding agents send directory listings, searches, and code from a private repository to an inference provider that can retain and link sessions. A repository's skeleton, its file paths and definition names, shows what a team is building. GhostRepo is a benchmark that tests h…

- **[Decorum: Rule Evolution in Multi-Agent Forums](https://arxiv.org/abs/2612.45269v1)**
  - *Anthony Baez, Max Holschneider, Tawab Safi*
  - `2026-12-28`
  - Recent work has found that teams of LLM agents can far outperform single agents at a wide range of tasks, yet it remains unclear what is the optimal way to organize these teams of agents. Automated multi-agent system design aims to resolve such challenges by searching over possib…

- **[A Framework for Assessing Agentic Software Development Environments](https://arxiv.org/abs/2612.44951v1)**
  - *Alfonso Fuggetta, Damian Andrew Tamburri*
  - `2026-12-28`
  - Organizations that adopt coding agents face a stream of methods, playbooks, and tools, with no stable way to compare them or decide what to adopt and how. This article proposes a framework for assessing the environments in which software is developed with generative AI. Its dimen…

- **[Geospatial Observability for GeoAIOps: Integrating Time-Series Monitoring Infrastructure into Spatial Informatics](https://arxiv.org/abs/2612.44949v1)**
  - *Taiping Liu, Kangyu Liang, Yifei Wang et al.*
  - `2026-12-28`
  - Geospatial artificial intelligence for operations (GeoAIOps) aims to detect, investigate and respond to events whose meaning depends on where they happen, such as smoke reaching a city or a ship entering a closed zone. What a monitor can later establish depends on where spatial a…

- **[Directing an AI Agent to Verify Deployed C: A Case Study on GNU Gzip in Isabelle/HOL](https://arxiv.org/abs/2612.44904v1)**
  - *Tjark Weber*
  - `2026-12-28`
  - We report on a verification project in which an AI coding agent wrote all proofs, the formal specification and the theorem statements; the latter two were then refined in dialogue with a human. The verified code is the compressor and the decompressor of GNU Gzip 1.15, without its…

- **[Internet of Artifacts: An Artifact-Centric Paradigm for Networked Autonomous AI Systems](https://arxiv.org/abs/2612.44684v1)**
  - *Raoul Raftopoulos, Giacomo Morabito*
  - `2026-12-28`
  - Current infrastructures for autonomous AI systems organize collaboration around agents. Accordingly, significant research efforts are being devoted to enabling agent interconnection, coordination, and cooperation within emerging frameworks referred to as the Internet of AI Agents…

- **[GridOPA: A Large Language Model Agent for Cyber-Physical Power System Operations](https://arxiv.org/abs/2612.44541v1)**
  - *Qiliang Jiang, Yitian Zhou, Shiyi Zhao et al.*
  - `2026-12-28`
  - The rising penetration of converter-interfaced renewables and deepening cyber-physical coupling make power system operations increasingly complex and costly. Recent advances in large language models (LLMs) offer promising opportunities to automate these operational workflows. How…

- **[SEAMS: Harness Self-Evolution with Adaptive Modification Scope](https://arxiv.org/abs/2612.44407v1)**
  - *Xiaoyang Weng, Baibei Ji, Juntao Li*
  - `2026-12-28`
  - An agent harness orchestrates prompts, tools, memory, and execution logic, making it a key determinant of task performance-yet also difficult to optimize. Harness self-evolution automates this optimization through execution feedback, but a fixed, predefined modification scope can…

- **[PolySync: LLM-Agent-Driven Polypropylene Scheduling System](https://arxiv.org/abs/2612.44382v1)**
  - *Renyu Wang, Yinzhou Song, Haigang Li*
  - `2026-12-28`
  - Scheduling in polypropylene production is commonly formulated as a mixed-integer linear programming (MILP) problem and solved with mature solvers. Daily use is still difficult: a rush order, an unplanned outage, or a price move requires an engineer to change the data and rerun th…

- **[QuantitativeFinance-Bench: Benchmarking AI Agents on Real-World Quantitative Finance Tasks](https://arxiv.org/abs/2612.44333v1)**
  - *Zeyu Cao, Jessica Zhao, Ke Bai et al.*
  - `2026-12-28`
  - Evaluating language models on quantitative finance tasks is challenging because such tasks require simultaneous mathematical rigor, domain expertise, and data engineering in a single executable artifact. We introduce QuantitativeFinance-Bench (QF-Bench), an execution-grounded ben…

- **[Lifelong Reachability in Multi-Agent Path Finding for All Maps through Empty Vertex Routing](https://arxiv.org/abs/2612.44327v1)**
  - *Manit Agarwal*
  - `2026-12-28`
  - In lifelong multi-agent path finding, agents on a shared graph must continuously reach new goals without colliding. Priority Inheritance with Backtracking (PIBT) is a fast planner used inside many solvers, and guarantees reachability on graphs without bridges. However, most bench…

- **[Don't Wear Too Many Hats: Capability Modularization for Multi-Document Analytical Question Answering](https://arxiv.org/abs/2612.44313v1)**
  - *Yiliu Sun, Jiaxi Cao, Zicheng Zhao et al.*
  - `2026-12-28`
  - Multi-document analytical question answering (MDocAQA) requires coordination among different information processing capabilities over evidence distributed across files. In existing methods, individual agent typically needs to perform operations across multiple capabilities. Since…

- **[SERAM: Self-Evolving Runtime Anomaly Detection for LLM Agents](https://arxiv.org/abs/2612.44287v1)**
  - *ChengAo Shen, Wenchao Yu, Jingchao Ni et al.*
  - `2026-12-28`
  - LLM agents execute interdependent steps, allowing local errors to propagate through subsequent actions. Runtime detectors must identify such errors from the observed trajectory prefix. Changing tasks, tools, and policies can introduce new failure patterns, while feedback on detec…

- **[Auto-Chroma: Automating the Design of Test-Time Time-Series Model Portfolios](https://arxiv.org/abs/2612.44281v1)**
  - *Quang Truong, Jiliang Tang, Liang Wu*
  - `2026-12-28`
  - Time series foundation models (TSFMs) deliver strong zero-shot forecasts, but their size makes inference costly at scale. Chroma instead builds a portfolio of small specialists post-trained on data subsets, matching models orders of magnitude larger with only a few active at infe…

- **[Evaluating Mobile Agent Safety in Real-World Scam Scenarios](https://arxiv.org/abs/2612.44229v1)**
  - *Xinyi Wu, Siquan Li, Yihe Huang et al.*
  - `2026-12-28`
  - Mobile scams exploit deceptive messages, applications, and websites to trick users into transferring money, disclosing sensitive information, installing malicious software, or granting excessive permissions. As mobile agents increasingly operate smartphones on behalf of users, th…

- **[ShiftMind: Dual-System Reinforcement Learning for NMR Structure Elucidation](https://arxiv.org/abs/2612.44685v1)**
  - *Jiarun Liu, Yutang Ge, Xueqing Chen et al.*
  - `2026-12-28`
  - A decade of research on molecular, protein and crystal structure prediction has yielded specialist models and, more recently, LLM agents, but how best to combine them in a unified training framework remains open. We introduce dual-system reinforcement learning (RL) and use it to…

- **[CreativitySuite: A Comprehensive Framework for Benchmarking Creativity in Large Language Models](https://arxiv.org/abs/2612.44378v1)**
  - *Yiyun Zhou, Fuchao Yang, Feng Chen et al.*
  - `2026-12-28`
  - Creativity is widely regarded as a general capability of intelligence, but its evaluation in large language models (LLMs) remains fragmented across domains and often conflates effectiveness with originality. We operationalize the standard definition of creativity through response…

- **[Strategic Interventions in Metric-Based Voting](https://arxiv.org/abs/2612.44401v1)**
  - *Eyal Briman, Bin sun, Nimrod Talmon*
  - `2026-12-28`
  - Metric-based voting allows a group of agents to evaluate projects by reporting how much importance they assign to different metrics. The reports are aggregated into metric weights, which are then combined with the projects' metric values to determine their scores. This framework…

- **[Overview of the FinReason Cup 2026 Task 3: Financial Audit Verification](https://arxiv.org/abs/2612.44260v1)**
  - *Yan Wang, Zhuohan Xie, Yuechen Jiang et al.*
  - `2026-12-28`
  - Task 3 of the FinReason Cup 2026 evaluates financial audit verification: systems must recover a reported value from a full XBRL filing and compute the value implied by its relationships, without an explicit data-quality rule label. We constructed disjoint Development and Test set…

- **[Trading Off Autonomy and Learning with Adaptive LLM Cascades](https://arxiv.org/abs/2612.45373v1)**
  - *Yilun Hua, Yoav Artzi*
  - `2026-12-28`
  - We present an adaptive system where two models, a large teacher and a small student, form a cascade in an online deployment scenario. As the queries stream in, a router decides whether the teacher model is needed for each query. We continually update the router and distill from t…

- **[RISTO and Intraday Context: Factored Order Book Tokenization and Session Memory for Predicting Limit Order Book Mid-Price Direction](https://arxiv.org/abs/2612.45357v1)**
  - *Jeremias Shadbolt, Henri Hansen, Juho Kanniainen*
  - `2026-12-28`
  - We study two aspects of predicting mid-price direction from limit order book (LOB) events: input representation and temporal modeling. We evaluate discrimination, discrimination by confidence, calibration, and inference latency on 94 days of LOBSTER data for AAPL, TSLA, and NVDA.…

- **[Implicit Thompson Sampling via Imagined Rewards](https://arxiv.org/abs/2612.44909v1)**
  - *Filippo Valdettaro, I. Shavindra Jayasekera, Kelly W. Zhang et al.*
  - `2026-12-28`
  - Thompson sampling (TS) is an efficient algorithm for addressing the exploration-exploitation trade-off in sequential decision-making. However, its application to modern auto-regressive predictive models (e.g., LLMs and TabPFN) is limited, since it requires sampling from the poste…

- **[DyG-LA: Dynamic Graph Learning via Linear Attention and Recurrent Matrix States](https://arxiv.org/abs/2612.44320v1)**
  - *Hayatullah Hassanpour, Josue Obregon*
  - `2026-12-28`
  - Continuous-time dynamic graphs (CTDGs) represent interactions as timestamped events, as in social, e-learning, and decentralized finance (DeFi) networks. Existing models trade sequence cost against memory capacity: Transformer encoders become expensive on long histories unless ev…

- **[An AI-Augmented Holistic Approach to Building Maintenance](https://arxiv.org/abs/2612.45553v1)**
  - *Nelson Atangana*
  - `2026-12-28`
  - In commercial buildings, the preventive maintenance plan is the artefact that turns knowledge of the technical asset base into scheduled interventions. Its quality depends on links that are rarely checked together: equipment, requirements, maintenance routines, assignments, occur…

- **[Universal designs: Optimal algorithms for online D-optimal design of experiments](https://arxiv.org/abs/2612.44108v1)**
  - *Ehsan Asadollahi, Dmitrii M. Ostrovskii*
  - `2026-12-28`
  - We study the fully adversarial online D-optimal experimental design problem. In each round, the learner reallocates the experimental budget over $n$ experiments before observing the $r$-dimensional information vectors, and suffers the negative log-determinant of the resulting inf…

- **[Same Pairwise Distributions, Different Portfolio Tail Risk: Bounding Expected Shortfall and Valuing Complete Observations under Log-Concavity](https://arxiv.org/abs/2612.45625v1)**
  - *Zhengpu Zhao*
  - `2026-12-28`
  - Pairwise distributions of bounded losses determine the variance of a linear portfolio. We study when they also determine expected shortfall. On a compact cube of fixed dimension $d\ge3$, assume the negative log density has curvature at least $κ\ge0$. Given pair laws with consiste…

- **[The Value of One More Count in Portfolio Risk Assessment: Sharp Bounds on Expected Shortfall for Two Binary Risks and a Third Exposure with Finitely Many Outcomes](https://arxiv.org/abs/2612.45624v1)**
  - *Zhengpu Zhao*
  - `2026-12-28`
  - We study which count to request when estimating portfolio expected shortfall (ES) from the three bivariate marginals of two payment indicators and a baseline exposure with $n$ states. The count gives the number of records with both payments in one specified state. For additive lo…


---
*Generated 2026-12-31 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
