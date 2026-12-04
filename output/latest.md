# Daily Paper Digest — 2026-12-04 (Friday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**636 unique papers** (796 topic-entries — cross-topic papers counted once per category)

---

## Agent  (463)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…

- **[CO-Bench: Benchmarking Language Model Agents in Algorithm Search for Combinatorial Optimization](https://arxiv.org/abs/2504.04310)**
  - *Wei-Wei Sun, Sheng-Yu Feng, Shan-Da Li et al.*
  - **AAAI 2025** · `2025-04-06`
  - Although LLM-based agents have attracted significant attention in domains such as software engineering and machine learning research, their role in advancing combinatorial optimization (CO) remains relatively underexplored. 
This gap underscores the need for a deeper understandin…


### NeurIPS

- **[BTL-UI: Blink-Think-Link Reasoning Model for GUI Agent](https://arxiv.org/abs/2509.15566)**
  - *Shao-Jie Zhang, Ruo-Ceng Zhang, Pei Fu et al.*
  - **NeurIPS 2025** · `2025-09-19`
  - In the field of AI-driven human-GUI interaction automation, while rapid advances in multimodal large language models and reinforcement fine-tuning techniques have yielded remarkable progress, a fundamental challenge persists: their interaction logic significantly deviates from na…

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

- **[CVE-Bench: A Benchmark for AI Agents' Ability to Exploit Real-World Web Application Vulnerabilities](https://arxiv.org/abs/2503.17332)**
  - *Yuxuan Zhu, Antony Kellermann, Dylan Bowman et al.*
  - **ICML 2025** · `2025-03-21`
  - Large language model (LLM) agents are increasingly capable of autonomously conducting cyberattacks, posing significant threats to existing applications. This growing risk highlights the urgent need for a real-world benchmark to evaluate the ability of LLM agents to exploit web ap…

- **[Audio Flamingo 2: An Audio-Language Model with Long-Audio Understanding and Expert Reasoning Abilities](https://arxiv.org/abs/2503.03983)**
  - *Sreyan Ghosh, Zhi-Feng Kong, Sonal Kumar et al.*
  - **ICML 2025** · `2025-03-06`
  - Understanding and reasoning over non-speech sounds and music are crucial for both humans and AI agents to interact effectively with their environments. In this paper, we introduce Audio Flamingo 2 (AF2), an Audio-Language Model (ALM) with advanced audio understanding and reasonin…


### ICLR

- **[M2-Miner: Multi-Agent Enhanced MCTS for Mobile GUI Agent Data Mining](https://arxiv.org/abs/2602.05429)**
  - *Rui Lv, Juncheng Mo, Tian-Yi Chu et al.*
  - **ICLR 2026** · `2026-02-05`
  - Graphical User Interface (GUI) agent is pivotal to advancing intelligent human-computer interaction paradigms. Constructing powerful GUI agents necessitates the large-scale annotation of high-quality user-behavior trajectory data (i.e., intent-trajectory pairs) for training. Howe…

- **[MCP-SafetyBench: A Benchmark for Safety Evaluation of Large Language Models with Real-World MCP Servers](https://arxiv.org/abs/2512.15163)**
  - *Xuan Zong, Zhiqi Shen, Lei Wang et al.*
  - **ICLR 2025** · `2025-12-17`
  - Large language models (LLMs) are evolving into agentic systems that reason, plan, and operate external tools. The Model Context Protocol (MCP) is a key enabler of this transition, offering a standardized interface for connecting LLMs with heterogeneous tools and services. Yet MCP…

- **[GTA1: GUI Test-time Scaling Agent](https://arxiv.org/abs/2507.05791)**
  - *Yan Yang, Dongxu Li, Yu-Tong Dai et al.*
  - **ICLR 2025** · `2025-07-08`
  - Graphical user interface (GUI) agents autonomously complete tasks across platforms (\eg, Linux) by sequentially decomposing user instructions into action proposals that iteratively interact with visual elements in the evolving environment. However, two main challenges arise: i) p…

- **[ViMo: A Generative Visual GUI World Model for App Agent](https://arxiv.org/abs/2504.13936)**
  - *De-Zhao Luo, Bo-Han Tang, Kang Li et al.*
  - **ICLR 2025** · `2025-04-15`
  - App agents, which autonomously operate mobile Apps through Graphical User Interfaces (GUIs), have gained significant interest in real-world applications. Yet, they often struggle with long-horizon planning, failing to find the optimal actions for complex tasks with longer steps.…


### CVPR

- **[SpiritSight Agent: Advanced GUI Agent with One Look](https://arxiv.org/abs/2503.03196)**
  - *Zhiyuan Huang, Zi-Ming Cheng, Jun-Ting Pan et al.*
  - **CVPR 2025** · `2025-03-05`
  - Graphical User Interface (GUI) agents demonstrate promising potential in assisting human-computer interaction, automating human user’s navigation on digital devices. An ideal GUI agent is expected to achieve high accuracy, low latency, and compatibility for different GUI platform…

- **[Automated Generation of Challenging Multiple-Choice Questions for Vision Language Model Evaluation](https://arxiv.org/abs/2501.03225)**
  - *Yuhui Zhang, Yu-Chang Su, Yiming Liu et al.*
  - **CVPR 2025** · `2025-01-06`
  - The rapid development of vision language models (VLMs) demands rigorous and reliable evaluation. However, current visual question answering (VQA) benchmarks often depend on open-ended questions, making accurate evaluation difficult due to the variability in natural language respo…


### KDD

- **[GUI-Robust: A Comprehensive Dataset for Testing GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2506.14477)**
  - *Jingqin Yang, Zhi-Gang Song, Jia-Wei Chen et al.*
  - **KDD 2025** · `2025-06-17`
  - The development of high-quality datasets is crucial for benchmarking and advancing research in Graphical User Interface (GUI) agents. Despite their importance, existing datasets are often constructed under idealized conditions, overlooking the diverse anomalies frequently encount…


### ACL

- **[StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery](https://arxiv.org/abs/2612.06134v1)**
  - *Jingyang Lu, Jingwei Zhang, Jialin Yu et al.*
  - **ACL** · `2026-12-03`
  - Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them to recursively self-improve (RSI) from their own execution trajectories faces three obstacles: (i) historical benchmark contaminatio…

- **[SAFE-IR: Evidence-Constrained Authorization for Agentic Incident Recovery](https://arxiv.org/abs/2612.05996v1)**
  - *Deepak Kumar Jain*
  - **ACL** · `2026-12-03`
  - Language-model agents can propose operational fixes, but a plausible proposal is not authorization to change a production service. This article describes SAFE-IR, an open source Java and Spring Boot prototype that separates remediation proposals from a deterministic gate, Evidenc…

- **[Diagnosing State Validity in Agent-Generated Code](https://arxiv.org/abs/2612.05893v1)**
  - *Abhishek Kaushik, Jordan Feldstein, Dalila Pîrvu et al.*
  - **ACL** · `2026-12-03`
  - In exact search and optimization, programs must decide which partial solutions to represent, update, and retain. An incorrect decision can remove information needed to reach the optimum, even when the program passes every hidden test. We examine fifteen programs written by coding…

- **[PingParty: Real-Time Coordination of Embodied Agent Teams](https://arxiv.org/abs/2612.04935v1)**
  - *Yunwei Jiang, Fanrui Zhang, Kang He et al.*
  - **ACL** · `2026-12-03`
  - Embodied foundation-model teams are mostly evaluated in worlds that pause while agents think, isolating paused task capability while hiding the physical cost of deliberation and communication. For real-time tasks, teams must act in small time frames while agents still share priva…

- **[OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant](https://arxiv.org/abs/2612.04826v1)**
  - *Nguyen Tran Thanh Lam*
  - **ACL** · `2026-12-03`
  - AI agents reach issue trackers and other multi-user systems through Model Context Protocol (MCP) servers, and operators restrict them with gateways that check each tool call, by its name and arguments, against a least-privilege policy. The backend, however, resolves related objec…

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

- **[LensAudit: Auditing Scientific AI Agents for Confidently Wrong Answers](https://arxiv.org/abs/2612.04426v1)**
  - *Guancheng Chen, Yeyu Wang*
  - **ACL** · `2026-12-02`
  - AI agents are beginning to carry out scientific analyses end to end, and they are mostly evaluated by whether their output fits the data. In an inverse problem with degenerate parameters this is not enough: a fit can be perfect while the quantity of interest is undetermined. We p…

- **[WASD: Writing Agents Steer Dreams](https://arxiv.org/abs/2612.02446v1)**
  - *Xi Lin, Zhixu Li, Wenqian Zhang et al.*
  - **ACL** · `2026-12-01`
  - General-purpose agents offer strong spatial and task reasoning but are too slow for closed-loop control; robotic foundation models (RFMs) act at the control rate but struggle in out-of-distribution states. Combining them is a natural choice but requires a lightweight interface fo…

- **[Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem](https://arxiv.org/abs/2612.02356v1)**
  - *Jiashi Lin, Jianghan Shen, Chenyu Wang et al.*
  - **ACL** · `2026-12-01`
  - Artificial intelligence (AI) co-scientists and co-clinicians are rapidly advancing across biomedical research and clinical care. However, scaling such agents to diverse medical tasks is hindered by manual harness configuration across domain resources and runtime controls. Here we…

- **[MEDSWE-BENCH: A Benchmark for Biomedical Software Engineering Agents](https://arxiv.org/abs/2612.01540v1)**
  - *Zhaoyang Zhu, Sicong Li, Zihan Liao et al.*
  - **ACL** · `2026-12-01`
  - Subtle bugs in biomedical software can silently invalidate scientific and clinical conclusions without triggering runtime failures. Existing benchmarks miss this failure mode: PR-mined coding benchmarks suffer from pretraining leakage, while biomedical agent benchmarks largely om…

- **[Help Is Not Always a Cost: Difficulty-Aware RL for Efficient Hybrid Intelligence](https://arxiv.org/abs/2612.01473v1)**
  - *Hanning Zhang, Huizi Mao, Shizhe Diao et al.*
  - **ACL** · `2026-12-01`
  - Recent advances in local computing hardware and small language models (SLMs) are making it increasingly practical to run capable language agents directly on personal devices. As these local models become strong enough to solve an increasing fraction of complex tasks, an appealing…

- **[Imagine, Don't Narrate: The Generative Bottleneck in World Models of Interaction Dynamics](https://arxiv.org/abs/2612.01242v1)**
  - *Daniel Platnick, Marjan Alirezaie, Hossein Rahnama*
  - **ACL** · `2026-12-01`
  - Modern AI agents can plan, reflect, reason, and act over long-horizon digital tasks. Even so, they cannot plan to steer a social interaction in real time. Doing so requires anticipating how latent factors like trust and resistance will evolve under the agent's actions, fast enoug…

- **[PersonalAlign: Hierarchical Implicit Intent Alignment for Personalized GUI Agent with Long-Term User-Centric Records](https://arxiv.org/abs/2601.09636)**
  - *Yibo Lyu, Gong-Wei Chen, Rui Shao et al.*
  - **ACL 2026** · `2026-01-14`
  - While GUI agents have shown strong performance under explicit and completion instructions, real-world deployment requires aligning with users'more complex implicit intents. In this work, we highlight Hierarchical Implicit Intent Alignment for Personalized GUI Agent (PersonalAlign…

- **[InfiniteWeb: Scalable Web Environment Synthesis for GUI Agent Training](https://arxiv.org/abs/2601.04126)**
  - *Zi-Yun Zhang, Ze-Zhou Wang, Xiao-Yi Zhang et al.*
  - **ACL 2026** · `2026-01-07`
  - GUI agents that interact with graphical interfaces on behalf of users represent a promising direction for practical AI assistants. However, training such agents is hindered by the scarcity of suitable environments. We present InfiniteWeb, a system that automatically generates fun…

- **[LPO: Towards Accurate GUI Agent Interaction via Location Preference Optimization](https://arxiv.org/abs/2506.09373)**
  - *Jiaqi Tang, Yu Xia, Yi-Feng Wu et al.*
  - **ACL 2025** · `2025-06-11`
  - The advent of autonomous agents is transforming interactions with Graphical User Interfaces (GUIs) by employing natural language as a powerful intermediary. Despite the predominance of Supervised Fine-Tuning (SFT) methods in current GUI agents for achieving spatial localization,…

- **[GUI-explorer: Autonomous Exploration and Mining of Transition-aware Knowledge for GUI Agent](https://arxiv.org/abs/2505.16827)**
  - *Bin Xie, Rui Shao, Gong-Wei Chen et al.*
  - **ACL 2025** · `2025-05-22`
  - GUI automation faces critical challenges in dynamic environments. MLLMs suffer from two key issues: misinterpreting UI components and outdated knowledge. Traditional fine-tuning methods are costly for app-specific knowledge updates. We propose GUI-explorer, a training-free GUI ag…

- **[Does Chain-of-Thought Reasoning Help Mobile GUI Agent? An Empirical Study](https://arxiv.org/abs/2503.16788)**
  - *Li Zhang, Longxi Gao, Meng-Qi Xu*
  - **ACL 2025** · `2025-03-21`
  - Reasoning capabilities have significantly improved the performance of vision-language models (VLMs) in domains such as mathematical problem-solving, coding, and visual question-answering. However, their impact on real-world applications remains unclear. This paper presents the fi…

- **[Text2World: Benchmarking Large Language Models for Symbolic World Model Generation](https://arxiv.org/abs/2502.13092)**
  - *Meng-Kang Hu, Tian-Xing Chen, Yu-De Zou et al.*
  - **ACL 2025** · `2025-02-18`
  - Recently, there has been growing interest in leveraging large language models (LLMs) to generate symbolic world models from textual descriptions. Although LLMs have been extensively explored in the context of world modeling, prior studies encountered several challenges, including…

- **[ToolHop: A Query-Driven Benchmark for Evaluating Large Language Models in Multi-Hop Tool Use](https://arxiv.org/abs/2501.02506)**
  - *Junjie Ye, Zheng-Yin Du, Xue-Song Yao et al.*
  - **ACL 2025** · `2025-01-05`
  - Effective evaluation of multi-hop tool use is critical for analyzing the understanding, reasoning, and function-calling capabilities of large language models (LLMs). However, progress has been hindered by a lack of reliable evaluation datasets. To address this, we present ToolHop…

- **[A3: Android Agent Arena for Mobile GUI Agents with Essential-State Procedural Evaluation](https://arxiv.org/abs/2501.01149)**
  - *Yuxiang Chai, Shun-Ye Tang, Han Xiao et al.*
  - **ACL 2025** · `2025-01-02`
  - The advancement of Large Language Models (LLMs) and Multimodal Large Language Models (MLLMs) has catalyzed the development of mobile graphic user interface (GUI) AI agents, which is designed to autonomously perform tasks on mobile devices. However, a significant gap persists in m…

- **[Ponder & Press: Advancing Visual GUI Agent towards General Computer Control](https://aclanthology.org/2025.findings-acl.76.pdf)**
  - *Yi-Qin Wang, Haoji Zhang, Jing-Qi Tian et al.*
  - **ACL 2025**

- **[LearnAct: Few-Shot Mobile GUI Agent with a Unified Demonstration Benchmark](https://doi.org/10.18653/v1/2026.findings-acl.1491)**
  - *Guang-Yi Liu, Peng-Xiang Zhao, Liang Liu et al.*
  - **ACL 2026**
  - ,


### EMNLP

- **[How Many Pixels Is a Digit Worth? Place-Aware Coordinate Entropy for GUI Agent Confidence Estimation](https://arxiv.org/abs/2609.24277)**
  - *Yunxiang Li, Xi-Xin Wu, Helen M. Meng*
  - **EMNLP 2026** · `2026-09-21`
  - GUI agents predict click coordinates as digit-token sequences, but standard text-LLM confidence estimation methods rank correct clicks from wrong ones only weakly. GUI-specific alternatives use K samples or new supervision, but still leave room for improvement. We trace part of t…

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

- **[KG-RAG: Enhancing GUI Agent Decision-Making via Knowledge Graph-Driven Retrieval-Augmented Generation](https://arxiv.org/abs/2509.00366)**
  - *Ziyi Guan, Jason Chun Lok Li, Zhi-Jian Hou et al.*
  - **EMNLP 2025** · `2025-08-30`
  - Despite recent progress, Graphic User Interface (GUI) agents powered by Large Language Models (LLMs) struggle with complex mobile tasks due to limited app-specific knowledge. While UI Transition Graphs (UTGs) offer structured navigation representations, they are underutilized due…

- **[Understanding GUI Agent Localization Biases through Logit Sharpness](https://arxiv.org/abs/2506.15425)**
  - *Xing-Jian Tao, Yi-Wei Wang, Yu-Jun Cai et al.*
  - **EMNLP 2025** · `2025-06-18`
  - Multimodal large language models (MLLMs) have enabled GUI agents to interact with operating systems by grounding language into spatial actions. Despite their promising performance, these models frequently exhibit hallucinations-systematic localization errors that compromise relia…

- **[BacktrackAgent: Enhancing GUI Agent with Error Detection and Backtracking Mechanism](https://arxiv.org/abs/2505.20660)**
  - *Qinzhuo Wu, Peng-Zhi Gao, Wei Liu et al.*
  - **EMNLP 2025** · `2025-05-27`
  - Graphical User Interface (GUI) agents have gained substantial attention due to their impressive capabilities to complete tasks through multiple interactions within GUI environments. However, existing agents primarily focus on enhancing the accuracy of individual actions and often…

- **[TP-RAG: Benchmarking Retrieval-Augmented Large Language Model Agents for Spatiotemporal-Aware Travel Planning](https://arxiv.org/abs/2504.08694)**
  - *Hang Ni, Fan Liu, Xin-Yu Ma et al.*
  - **EMNLP 2025** · `2025-04-11`
  - Large language models (LLMs) have shown promise in automating travel planning, yet they often fall short in addressing nuanced spatiotemporal rationality. While existing benchmarks focus on basic plan validity, they neglect critical aspects such as route efficiency, POI appeal, a…

- **[INREACT: An Inspire-Then-Reinforce Training Framework For Multimodal GUI Agent](https://aclanthology.org/2025.findings-emnlp.486.pdf)**
  - *Yuan-Lei Wang, Liu-Zhou Zhang, Hao-Hao Luo et al.*
  - **EMNLP 2025**
  - ,


### IJCAI

- **[GUI-ReWalk: Massive Data Generation for GUI Agent via Stochastic Exploration and Intent-Aware Reasoning](https://arxiv.org/abs/2509.15738)**
  - *Taoran Lu, Ming-Hao Liu, Mu Lin et al.*
  - **IJCAI 2025** · `2025-09-19`
  - Graphical User Interface (GUI) Agents, powered by large language and vision-language models, hold promise for enabling end-to-end automation in digital environments. However, their progress is fundamentally constrained by the scarcity of scalable, high-quality trajectory data. Ex…


### Other / arXiv

- **[Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086)**
  - *Geon Yeong Park, Gayoung Lee, Jungho Lee et al.*
  - 🤗 Featured · `2026-12-03`
  - Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to observe it. A flood spreading across a district is best seen from above; a tree falling onto a stree…

- **[Agentic Geometric Perception](https://arxiv.org/abs/2612.06322)**
  - *Seokju Cho, Chan Hee Song, Abhishek Badki et al.*
  - 🤗 Featured · `2026-12-03`
  - AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motio…

- **[From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training](https://arxiv.org/abs/2612.05163)**
  - *Zhe Hu, Rui Jiang, Ying Chen et al.*
  - 🤗 Featured · `2026-12-03`
  - Embodied agents must acquire and interpret visual evidence to act reliably in changing environments. While perception and spatial tools can supply such evidence, effective use requires learning when to invoke them, how to combine their outputs, and how to respond to execution fee…

- **[Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents](https://arxiv.org/abs/2612.06137)**
  - *Tiancheng Zhu, Mingjie Chen, Mingxue Zhang et al.*
  - 🤗 Featured · `2026-12-03`
  - Tool-using agents run multi-step workflows under varying risk tolerances, yet existing monitors couple context handling with verdict generation: growing or truncated transcripts drop early constraints and raise false alarms, while slow autoregressive decoding hardcodes one blocki…

- **[ABot-World-0.5: Reliable Physical Intelligence via Scaling](https://arxiv.org/abs/2612.05986)**
  - *Fan Jiang, Zhaoxu Sun, Mengchao Wang et al.*
  - 🤗 Featured · `2026-12-03`
  - The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing…

- **[Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?](https://arxiv.org/abs/2612.05675)**
  - *Tong Zheng, Yanshuo Chen, Xidong Wu et al.*
  - 🤗 Featured · `2026-12-03`
  - Over the past week, frontier AI labs and independent researchers have reported a series of results suggesting that general-purpose AI agents can draw on knowledge of proteins to perform tasks ranging from sequence understanding to protein design. These demonstrations leave a basi…

- **[Predict the Product, Not the Observation: Product-Level World Models for Coding Agents](https://arxiv.org/abs/2612.04946)**
  - *Qingyao Li, Xinyi Dai, Di Yin et al.*
  - 🤗 Featured · `2026-12-03`
  - World models predict how an environment changes in response to actions, helping LLM agents plan and learn. Existing agent world models mostly predict the next observation. For coding agents, however, observations often fail to reflect meaningful changes in program behavior: an ed…

- **[GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games](https://arxiv.org/abs/2612.05164)**
  - *Xiaoran Shang, Zhenyu Wu, Zonglin Li et al.*
  - 🤗 Featured · `2026-12-03`
  - Advancements in multimodal large language models (MLLMs) have sparked growing interest in their ability to perform long-horizon agentic tasks, with an increasing demand for rigorous evaluation of frontier agents over extended interactions. In this context, video games continue to…

- **[Grounded Policy Learning for Computer Use Agents](https://arxiv.org/abs/2612.04357)**
  - *Hyunseo Yang, Byungwoo Jeon, Jinheon Baek et al.*
  - 🤗 Featured · `2026-12-02`
  - Multi-modal large language models have given rise to computer use agents (CUAs) that perceive screenshots and operate real desktop applications over long horizons. However, these agents frequently take actions that are plausible for the task at hand but not grounded in the given…

- **[PixelProof: Visual Question Generation through Forward-Inverse Agreement](https://arxiv.org/abs/2612.04657)**
  - *Mohammad Reza Taesiri, Brandon Collins, Logan Bolton et al.*
  - 🤗 Featured · `2026-12-02`
  - From pre-training on human-written tokens to reinforcement learning on verifiable rewards (RLVR), obtaining cheaply verifiable data is the fuel for current large language models. RLVR often works in mathematics and similar domains because the labels are verifiable by construction…

- **[DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://arxiv.org/abs/2612.02821)**
  - *Zijian Chen, Gonçalo Faria, Jingming Zhuo et al.*
  - 🤗 Featured · `2026-12-01`
  - Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environm…

- **[Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://arxiv.org/abs/2612.02332)**
  - *Weihao Tan, Zhiyuan Hu, Bairen Yi et al.*
  - 🤗 Featured · `2026-12-01`
  - We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and unseen worlds. Operating directly from raw pixels to keyboard and mouse actions, Lumine 2 pairs a 24-second recent history with a multi-minute…

- **[InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning](https://arxiv.org/abs/2612.04415)**
  - *Junwei Yu, Tsung-Han Wu, Zirui Wang et al.*
  - 🤗 Featured · `2026-12-01`
  - Combining System 2 VLM planners with System 1 low-level policies is a powerful approach to agentic robotics. However, existing VLM planners often fail to track the outcomes of System 1 action execution, leading to commands that conflict with the current world state. To address th…

- **[KnowinAgent-for-RoboDojo Technical Report](https://arxiv.org/abs/2612.01893)**
  - *Chunyang Zhang, Chenxu Wang, Yehang Zhang et al.*
  - 🤗 Featured · `2026-12-01`

- **[CodingDINO: Learning to Represent What We See as Code with Agentic Reinforcement Learning](https://arxiv.org/abs/2611.40817)**
  - *Qize Yu, Hanzhen Zhang, Yue Chen et al.*
  - 🤗 Featured · `2026-11-30`

- **[Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents](https://arxiv.org/abs/2611.34778)**
  - *Yuxiang Lai, Jike Zhong, Yu-Jhe Li et al.*
  - 🤗 Featured · `2026-11-25`

- **[Beyond Competence: On the Delegability of Expert Work to AI Agents A Study in Clinical Research](https://arxiv.org/abs/2612.05529)**
  - *Yao Wang, Bingkun Zhao, Jun Yan*
  - 🤗 · `2026-12-03`
  - AI agents can now perform much of the work that once required domain expertise, but being able to perform a task does not make it delegable. We ask what determines whether expert work can be delegated to an agent. Our hypothesis is that competence alone does not decide it: a task…

- **[FireAnt: Efficient on-device agentic phone control](https://arxiv.org/abs/2612.06285v1)**
  - *Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps et al.*
  - `2026-12-03`
  - Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched…

- **[Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests](https://arxiv.org/abs/2612.06172v1)**
  - *Zainb Maged Arafa Zahran, Fatma Yousuf Mohamed Abu Al Wafa, Wafaa Mohamed Elsayed Ahmed et al.*
  - `2026-12-03`
  - AI coding agents now open millions of pull requests (PRs) on GitHub, and their descriptions often contain emoji. If each agent uses emoji in its own way, emoji could act as a fingerprint that reveals which agent wrote a PR. However, many of these emoji come from templates: footer…

- **[Waiting for Gödel: Do Self-Improving Agents Improve at Improving?](https://arxiv.org/abs/2612.06167v1)**
  - *Anja Surina, Thomas Foster, Louis Kirsch et al.*
  - `2026-12-03`
  - Recursive self-improvement (RSI) is a feedback loop in which improvements to a system also make it better at producing further improvements. As AI models contribute to the research and engineering behind their successors, measuring the strength of this feedback becomes increasing…

- **[USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education](https://arxiv.org/abs/2612.06141v1)**
  - *Nathan Elger, Jun Zhou, Ben Torkian et al.*
  - `2026-12-03`
  - Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with fo…

- **[Deviant Machines 2.0: Merton's Adaptations from Conformity to Rebellion in AI Agents](https://arxiv.org/abs/2612.06139v1)**
  - *Frederic Lemieux, Shadi Abouzeid*
  - `2026-12-03`
  - Criminology has studied artificial intelligence mostly as a tool human offenders use to commit crimes. This article treats AI agents as actors whose departures from rules can be studied as deviance. While it extends Robert K. Merton's theory of social structure and anomie to the…

- **[HealthOpsBench: Administrative Work in Outpatient Neurology](https://arxiv.org/abs/2612.06078v1)**
  - *Umang Malik, Sohil Bhagat, Mayank Kumar et al.*
  - `2026-12-03`
  - Agent benchmarks in healthcare have focused largely on clinical work, yet much of what lets a practice treat and bill its patients is administrative. We introduce HealthOpsBench, 40 administrative tasks from US outpatient neurology built from de-identified records of real practic…

- **[A Two-Stage LLM-Driven Generalized Framework for Joint Order-Rack Optimization in RMFS](https://arxiv.org/abs/2612.06025v1)**
  - *Hao Chen, Jiayuan Li, Jiyu Yao et al.*
  - `2026-12-03`
  - In Robotic Mobile Fulfillment Systems (RMFS), joint optimization of order assignment and rack selection (JOARS) is critical to picking efficiency. However, dynamic order volumes and workstation capacities give rise to distinct picking demand scenarios, while most existing methods…

- **[CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows](https://arxiv.org/abs/2612.06015v1)**
  - *Jiale Liu, Guanguan Ke, Shaokun Zhang et al.*
  - `2026-12-03`
  - Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aided design and physics simulation. However, existing benchmarks remain fragmented, mostly testing single-turn shape generation witho…

- **[Cheap Date? Measuring The Cost of Agentic AI Romance Scam](https://arxiv.org/abs/2612.06014v1)**
  - *John Francis, Jonathan Bright, John D Gallacher*
  - `2026-12-03`
  - AI agents are increasingly capable of executing sophisticated social engineering attacks. But given the costs of running these frontier AI models, are AI agents truly a more realistic alternative for criminals seeking to run a romance scam compared to human labour in scam centres…

- **[RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably](https://arxiv.org/abs/2612.06002v1)**
  - *Wenhao Lu, Josua Spisak, Jae Hee Lee et al.*
  - `2026-12-03`
  - Reinforcement learning from verifiable rewards (RLVR) can substantially improve the task performance of language and vision-language agents. Yet outcome gains do not reveal the quality of an agent's visible reasoning. In interactive settings, this concern extends across turns as…

- **[Curriculum Learning-Based Agent for Approximate Quantum State Preparation](https://arxiv.org/abs/2612.05973v1)**
  - *Marco Mordacci, Michele Amoretti*
  - `2026-12-03`
  - In this work, a quantum architecture search framework for approximate quantum state preparation (QSP) is proposed. QSP is a challenging task, since the search space grows exponentially with the number of qubits, making the identification of the optimal circuit non-trivial. To add…

- **[TraceMetis: Towards Agent Comprehensibility](https://arxiv.org/abs/2612.05953v1)**
  - *Zhao Zhang, Chao Peng, Peijie Dong et al.*
  - `2026-12-03`
  - Large language model (LLM) agents now carry out tasks that span hundreds of steps over hours or days, and people increasingly review such runs only at milestones or after they finish. To trust a run, a reviewer must tell which subgoals the agent pursued, which attempts failed, wh…

- **[ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning](https://arxiv.org/abs/2612.05939v1)**
  - *Ziwei Yan, Yunkai Dang, Tianyu Ding et al.*
  - `2026-12-03`
  - Cognitive science shows that human visual memory binds observations to their sources for reliable decisions. In recent years, multimodal large language models (MLLMs) have approached human visual reasoning ability, but processing high-resolution images remains challenging. Existi…

- **[Where Did This Come From, and Why? Giving Agents the Computation and Intent Behind Every Output with marimo-lens](https://arxiv.org/abs/2612.05904v1)**
  - *Péter Ferenc Gyarmati, Trevor Manz, Dominik Moritz et al.*
  - `2026-12-03`
  - Analysts delegate data work to coding agents and ask for changes by pointing at an output, such as a chart bar or a report number. Yet current tools pass the agent only that output, often as a screenshot, and leave out how it was computed and why. Without the earlier requests beh…

- **[Who Stole My Gravity? Probing Frontier Models Beyond Conventional Play](https://arxiv.org/abs/2612.05882v1)**
  - *Mingyu Zhang, Yan Li, Yanjie Chen et al.*
  - `2026-12-03`
  - As frontier models become increasingly capable agents, how far can they adapt through interaction when task demands or world dynamics change? Existing benchmarks reveal both progress and limitations, but scores on familiar tasks alone do not distinguish strategy reuse from adapta…

- **[Large Language Models for Computational Social Science](https://arxiv.org/abs/2612.05848v1)**
  - *Fengli Xu, Chenyang Shao, Lin Chen et al.*
  - `2026-12-03`
  - Large language models (LLMs) are transforming computational social science. This review examines how LLMs now serve four distinct research roles: subjects that simulate human behaviour, assistants that automate analysis, collaborators that generate hypotheses, and evaluators that…

- **[Beyond Motion Execution: Benchmarking Embodied Agents on Wet-Lab Operations and Procedures](https://arxiv.org/abs/2612.05836v1)**
  - *Xing Gao, Jiantong Chen, Zihou Zhu et al.*
  - `2026-12-03`
  - Completing a manipulation sequence does not guarantee wet-lab task success: an agent may still spill a reagent, miss a target mass, or overshoot a titration endpoint. We therefore introduce a 20-task dual-arm simulation benchmark, called WET-OP Bench, which couples manipulation w…

- **[RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement](https://arxiv.org/abs/2612.05815v1)**
  - *Tianyuan Wu, Wei Gao, Ruibo Fan et al.*
  - `2026-12-03`
  - In agent-driven Recursive Self-Improvement (RSI), coding agents iteratively probe, rewrite, and benchmark schedulers, caches, and GPU kernels on a live LLM serving engine every few minutes. Existing engines (vLLM, SGLang, DeepInfer) bind mutable code to context-bound GPU weights,…

- **[A Traceable, Machine-Checkable RACI Matrix for the Lifecycle of Predictive, Generative and Agentic AI Systems](https://arxiv.org/abs/2612.05774v1)**
  - *Hernan Huwyler*
  - `2026-12-03`
  - Before an AI agent acts, name the person who can stop it. If the answer is a committee, shared inbox, or "the business", accountability is not clearly assigned. This paper presents a traceable, machine-checkable RACI (Responsible, Accountable, Consulted, Informed) workbook for pr…

- **[Agentic AI over Edge-Cloud Networks: Task-Centric Microservice Orchestration under Communication Constraints](https://arxiv.org/abs/2612.05769v1)**
  - *Xinbo Yu, Shuhang Zhang, Hongliang Zhang et al.*
  - `2026-12-03`
  - Agentic artificial intelligence (AI) is reshaping intelligent services from single-step inference into multi-step workflows, where a high-level user intent is decomposed into a series of interdependent service requests. Since these requests differ in latency, computation, and too…

- **[A Survey for LLM Agent Trajectory Analysis: From Failure Attribution to Enhancement](https://arxiv.org/abs/2612.05702v1)**
  - *Junjie Wang, Yawen Wang, Mengzhuo Chen et al.*
  - `2026-12-03`
  - Large language model (LLM) agents execute tasks autonomously through natural language reasoning, multi-agent collaboration, and tool integration. Their nondeterministic decisions and complex interactions can obscure the causes of failures in long execution trajectories, complicat…

- **[Trace-Aligned Diagnostics for Agentic AI Pipelines](https://arxiv.org/abs/2612.05659v1)**
  - *Anastasios Koukas, Laura Maruster, Shaina Raza et al.*
  - `2026-12-03`
  - Agentic AI systems are increasingly deployed within complex pipelines, where failures often arise from interactions across reasoning steps, tool calls, and external environments. In such settings, understanding system behavior requires diagnostics grounded in execution traces rat…

- **[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657v1)**
  - *Melissa Z. Pan, Shuo Yang, Negar Arabzadeh et al.*
  - `2026-12-03`
  - Every coding agent runs a model inside a $\mathit{harness}$, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the first systematic study of how production coding-agent harnesses and their individual components affect c…

- **[Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement](https://arxiv.org/abs/2612.05648v1)**
  - *Sida He, Lingxi Xie, Yunning Cao et al.*
  - `2026-12-03`
  - Improving a robot harness requires understanding not just whether an execution failed, but exactly what happened and why. We introduce a four-stage trajectory diagnosis workflow that (1) describes the full execution chronologically, (2) organizes physical events alongside task pr…

- **[The Post-Learning Era Has Arrived: Design of Nonlinear Imaging Operators by Mathematical Reasoning at Scale](https://arxiv.org/abs/2612.05644v1)**
  - *Diego Marcondes, Ulisses Braga-Neto*
  - `2026-12-03`
  - We are entering a post-learning era where algorithms will again be reasoned mathematically rather than simply learned from data. This revolution is made possible by the mathematical reasoning powers of AI at scale. Computer vision is the best known example of an area where interp…

- **[An Evaluation Framework for Agentic AI in Manufacturing Standard Operation and Maintenance Procedures](https://arxiv.org/abs/2612.05633v1)**
  - *Anastasios Koukas, Shaina Raza, Laura Maruster et al.*
  - `2026-12-03`
  - Agentic AI systems are increasingly deployed in manufacturing and maintenance environments governed by Standard Operating and Maintenance Procedures (SOPs/SMPs). As these systems begin to support operational decision-making, evaluating them to ensure that they behave safely, tran…

- **[Learning Along the Way: Student-State Supervision for Interactive Gigapixel Pathology Image Reasoning](https://arxiv.org/abs/2612.05599v1)**
  - *Yicong Wu, Mingyuan Li, Hans Moen et al.*
  - `2026-12-03`
  - Interactive reasoning over gigapixel whole-slide images (WSIs) requires agents to seek visual evidence across vast regions and make decisions through multiple interactions. Training such agents is challenging, as coordinate-based navigation requires models to jointly handle spati…

- **[PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI](https://arxiv.org/abs/2612.05593v1)**
  - *Max de Leeuw, Cristoffer Leite, Indika Kumara*
  - `2026-12-03`
  - Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retrieve information and executing tasks to achieve user-defined goals. While bringing unprecedented automation, they also introduce ne…

- **[EditableWorlds: Editing Infinite Diffusion Worlds Without Retraining](https://arxiv.org/abs/2612.05581v1)**
  - *Vardhan Dongre, Chirag Jitendra Chandnani, Songwen Chen et al.*
  - `2026-12-03`
  - Diffusion models can generate large and diverse worlds, but making persistent edits to specific regions remains difficult. We introduce EditableWorlds, a training-free framework for making local, persistent edits to diffusion-generated worlds using natural language. EditableWorld…

- **[Selecting Meaningful Images: The Importance of Global and Local Visual Cues in EQA](https://arxiv.org/abs/2612.05580v1)**
  - *Bart Verhoef, Gertjan Burghouts, Ronald Poppe*
  - `2026-12-03`
  - Embodied Question Answering (EQA) challenges agents to explore an environment and select relevant visual information to answer questions posed in natural language. Current EQA systems predominantly use Vision-Language Models (VLMs) to handle perception, language understanding, an…

- **[See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning](https://arxiv.org/abs/2612.05569v1)**
  - *Run Liu, Jiaxin Guo, Zhongwang Lun et al.*
  - `2026-12-03`
  - Reinforcement learning (RL) enables GUI agents to learn to complete multi-step tasks using binary task-completion rewards. However, in long-horizon GUI tasks, outcome-based GRPO can reinforce incorrect actions in successful rollouts and penalize useful steps in failed ones. Moreo…

- **[DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance](https://arxiv.org/abs/2612.05556v1)**
  - *Nils Lukas, Tameem Bakr*
  - `2026-12-03`
  - Prompt injection can turn AI agents against their users through instructions hidden in untrusted data. Methods for secure-by-design agentic control therefore adopt a pattern where a planner agent is isolated from untrusted data and writes code that an interpreter runs, at the cos…

- **[SpikeRSI: Recursive Self-Improvement for Spiking Neural Network Design](https://arxiv.org/abs/2612.05516v1)**
  - *Wangcheng Tao, Zhanglu Yan, Kaiwen Tang et al.*
  - `2026-12-03`
  - In recursive self-improvement (RSI), AI systems design better AI systems and improve how they design them. Spiking neural networks (SNNs) are ideal targets for RSI, because they respond quickly, serve diverse scenarios, offer a large design space, and train at low cost. Architect…

- **[VAI-1.3: Sovereign Vietnamese LLMs through Frontier-Scale Post-Training](https://arxiv.org/abs/2612.05507v1)**
  - *Manh Quy Nguyen, Ngoc Dung Nguyen, Dinh Hoan Trinh et al.*
  - `2026-12-03`
  - Developing sovereign large language models for low-resource languages requires strengthening language-specific knowledge without eroding the reasoning, coding, multilingual, and agentic abilities of frontier-scale pretrained models. We present VAI-1.3, a sovereign Vietnamese LLM…

- **[VeilGRPO: Observation-Masked GRPO for Robust Multi-Turn LLM Agents](https://arxiv.org/abs/2612.05497v1)**
  - *Jianwei Sun, Jiaxuan Xie, Shichen Yang et al.*
  - `2026-12-03`
  - Omission, truncation, and compression of historical tool results alter the decision basis of LLM agents in multi-turn interaction tasks, whereas GRPO training under full observation does not optimize for these conditions. We propose VeilGRPO, which samples full-context trajectori…

- **[Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space](https://arxiv.org/abs/2612.05484v1)**
  - *Junchi Chen, Changtao Miao, Zhenchao Jin et al.*
  - `2026-12-03`
  - Safety alignment in large language models remains fragile under parameter changes. While existing weight interventions rely on researcher-designed procedures, open weights and code execution enable LLM agents to autonomously explore target-specific edits. We investigate whether g…

- **[Generation of Cryptography Algorithms Using AI Agents](https://arxiv.org/abs/2612.05468v1)**
  - *Ashish Kundu, Ramana Kompella*
  - `2026-12-03`
  - Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \emph{generative cryptography}: the automatic, or semi-automati…

- **[Evaluating Enterprise Agents From the Traces They Leave](https://arxiv.org/abs/2612.05459v1)**
  - *Lorenzo Antonelli, Negar Arabzadeh, Mert Cemri et al.*
  - `2026-12-03`
  - The adoption of AI agents in enterprise environments is hindered by unreliability, motivating researchers to benchmark the behavior of agents and test their capabilities. Amid a fast-growing body of evaluation frameworks, enterprise practitioners face two gaps. On the one hand, t…

- **[Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights](https://arxiv.org/abs/2612.05434v1)**
  - *Aisha Ajmal, Elyas Asadi Shamsabadi, Luming Shen et al.*
  - `2026-12-03`
  - Segmentation networks deployed to inspect civil infrastructure lose accuracy when their weights are corrupted, compressed for edge devices or exposed to new imaging conditions, and retraining is often impractical on site. This paper proposes Weights2Fix, a unified and auditable f…

- **[GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents](https://arxiv.org/abs/2612.05422v1)**
  - *Tao Yu, Deliang Wen, Ke Sun et al.*
  - `2026-12-03`
  - Personalized large language model (LLM) agents must decide which user preferences to retain and when those preferences apply. GAPMem is a boundary-first, graph-constrained framework for preference memory formation and retrieval. It distinguishes explicit preferences extracted fro…

- **[InterPlay: Bridging Physical Simulation and Flexible Video Generation](https://arxiv.org/abs/2612.05419v1)**
  - *León Begiristain, Adam Kortylewski*
  - `2026-12-03`
  - Image-to-video (I2V) models generate visually convincing videos, yet the physical interactions they produce often violate basic physics. Grounding generation in a physics simulator is a promising remedy, but existing simulation-grounded pipelines are rigid: they are tailored to s…

- **[When Action History Overrides Vision: Understanding and Mitigating Late-Layer Copying in Multimodal Game Agents](https://arxiv.org/abs/2612.05412v1)**
  - *Zhecheng Hu, Yuanyi Xu, Siyu Li et al.*
  - `2026-12-03`
  - Vision-language-action (VLA) agents in 3D games condition each step on recent video frames and their own past actions to sustain motion across occlusions. When the scene changes abruptly, however, those past actions can override current vision: in Minecraft, an agent can note tha…

- **[Perdura: The Model Decides, the Runtime Keeps State](https://arxiv.org/abs/2612.05288v1)**
  - *Haoyu Wang, Zhen Wang, Zhiyu Yang et al.*
  - `2026-12-03`
  - Language-model agents work inside a harness, the loop that builds the model's context and executes its actions. As models grow stronger, how much should the harness still do? Today it keeps a transcript, a record of what happened, and leaves the model to work out at every step wh…

- **[KACoBench: Kernel-Algorithm Co-Optimization for Neural Network Inference](https://arxiv.org/abs/2612.05286v1)**
  - *Heshen Zhan, Ziwei Zhu, Jiahao Li et al.*
  - `2026-12-03`
  - Neural network inference can be accelerated through kernel--algorithm co-optimization. Algorithms determine what to compute, while kernel implementations determine how efficiently the computation runs. Evaluating LLM agents on this task requires specifying what they can optimize,…

- **[VeilPRBench: Can Code Review Agents Catch Vulnerabilities in Pull Requests That Resolve Real Issues?](https://arxiv.org/abs/2612.05271v1)**
  - *Xinhao Song, Xiaofei Yin, Yuxuan Xiao et al.*
  - `2026-12-03`
  - Code review is a critical line of defense for software security. As the volume of pull requests (PRs) grows, automated review agents increasingly support review and merge decisions. However, a PR can genuinely resolve its reported issue while introducing logic vulnerabilities. To…

- **[Online Fair Division with Maximin Share Information](https://arxiv.org/abs/2612.05266v1)**
  - *Tianqi Chen, Huminhao Zhu*
  - `2026-12-03`
  - We study online fair division of indivisible goods among $n\ge2$ agents with additive valuations, when information about their maximin shares (MMS) is supplied in advance. Goods arrive sequentially and must be allocated immediately and irrevocably. We examine how the guarantees a…

- **[PandaProbe: Agents That Learn from Mistakes by Revising Their Own Rules](https://arxiv.org/abs/2612.05227v1)**
  - *Sina Tayebati*
  - `2026-12-03`
  - As frontier models grow more capable, AI agents carry out longer workflows, use a wider range of tools, and read or modify critical data. In settings such as health care, defense, and finance, a single wrong action can be costly, and interactions across steps can produce failures…

- **[When the Price Matches but the Order Changes: How Purchase Agents Use Buyer Approval](https://arxiv.org/abs/2612.05226v1)**
  - *Shengwei You, Aditya Joshi, Andrey Kuehlkamp et al.*
  - `2026-12-03`
  - We study a checkout interface that lets a purchase assistant retrieve buyer approval before requesting payment. For synthetic checkouts, we log retrieval before a fixed-rule guard permits or blocks payment. Two equally likely buyer histories can share an abbreviated display yet r…

- **[SHARK: A Sequential Head for Agentic Roadmaps over Evolving ToolKits](https://arxiv.org/abs/2612.05225v1)**
  - *Shuquan Man, Huiping Zhuang*
  - `2026-12-03`
  - Function-calling large language model (LLM) agents must plan dependencies across tools and adapt each call to intermediate observations. Existing planners are usually trained separately from the executor. Their plans can be structurally valid yet difficult for the target model to…

- **[COMICA: A System for Collaborative Multimodal Iteration in Computer-Aided Design](https://arxiv.org/abs/2612.05143v1)**
  - *Tao Wu, Yan Li, William P McCarthy et al.*
  - `2026-12-03`
  - We study the problem of collaborative design creation on 2D computer-aided design (CAD). A human designer starts with a target design in mind. The designer then communicates to an AI agent over multiple iteration rounds on how to edit the design, using both freehand drawings and…

- **[How to Create a Benchmark: Benchmark Best Practices in the Agentic Era](https://arxiv.org/abs/2612.05127v1)**
  - *Josip Vrdoljak, Manuj Garg, Akash Singh et al.*
  - `2026-12-03`
  - Frontier AI systems have moved from single-turn instruction following and self-contained reasoning to autonomous, tool-using agents, and are beginning to approach self-evolving workflows. This transition has changed what evaluation must measure. Empirical audits show frequent con…

- **[MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures](https://arxiv.org/abs/2612.05121v1)**
  - *Xiaohan Yu, Liyan Liu, Xiangnan Chen et al.*
  - `2026-12-03`
  - Multimodal deep research agents extend internal knowledge with diverse external information sources. Their effectiveness depends on three core capabilities: visual grounding, cross-modal evidence seeking, and evidence organization and presentation. These capabilities underpin a b…

- **[HandoffSelect: External Skill Retrieval and World-Model-Guided Selection for Robotic Manipulation](https://arxiv.org/abs/2612.05107v1)**
  - *Haoyuan Hu*
  - `2026-12-03`
  - When a robot agent reviews its execution history, it may find that its existing skills cannot meet a task requirement. It can import established skills from the web to fill the gap. As the library grows, however, several skills may serve the same purpose, leaving the agent to dec…

- **[FoveaFocus: Foveated Width-and-Depth Visual Test-Time Scaling for GUI Grounding](https://arxiv.org/abs/2612.05094v1)**
  - *Zihang Li, Kean Shi, Baobao Chang*
  - `2026-12-03`
  - GUI grounding translates natural-language instructions into precise screen coordinates for visual GUI agents. On high-resolution professional interfaces, however, single-pass predictions suffer from region-level ambiguity and fine-grained click imprecision, whereas naive local cr…

- **[EgoWearGen: Egocentric Video Generation for Diverse Wearable Cameras from Third-Person Videos](https://arxiv.org/abs/2612.05088v1)**
  - *Gen Li, Jian Wang, Chengan He et al.*
  - `2026-12-03`
  - Egocentric video is valuable for training embodied agents, but collecting it at scale is expensive, and each recording is tied to a fixed camera placement. We present EgoWearGen, a framework that converts third-person videos into egocentric videos conditioned on explicit target c…

- **[TraceWitness: Evidence-Grounded Evaluation of Chain-of-Thought Reconstructions](https://arxiv.org/abs/2612.05074v1)**
  - *Qi Wang, Han Zheng, Chengcheng Wan et al.*
  - `2026-12-03`
  - Chain-of-thought (CoT) reconstructions can offer plausible reasoning while misrepresenting what a tool-using agent did or knew before acting in a specific run. Across non-agentic question answering tasks without external tools, CoT construction methods yield relatively close scor…

- **[Are They Really Multi-Agent? Architectures, Claims, and Containers in LangGraph Systems](https://arxiv.org/abs/2612.05071v1)**
  - *Meriem Mastouri, Emna Ksontini, Amine Barrak*
  - `2026-12-03`
  - Large language model (LLM) agents are increasingly shaping software frameworks, benchmarks, and deployment platforms. However, the distinction between workflows and agents remains inconsistent, and little is known about how multi-agent systems are actually implemented, described,…

- **[EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning](https://arxiv.org/abs/2612.05065v1)**
  - *Ruiyi Yang, Du Yin, Lihuan Li et al.*
  - `2026-12-03`
  - LLM agents perform web and tool tasks through dependent actions, where an early error can redirect subsequent execution. Recovering requires deciding what to revise, what to retain, and how to continue within the remaining budget. We present EDGAR (Experience- and Graph-guided Ag…

- **[Native Draft Architectures for Speculative Decoding in the Coding Era](https://arxiv.org/abs/2612.05048v1)**
  - *Haoyang Su, Weiran Huang*
  - `2026-12-03`
  - Modern AI increasingly relies on language model agents that solve tasks by iteratively generating and editing code. Repeatedly producing long code blocks makes token-by-token decoding a major latency bottleneck. Speculative decoding accelerates generation while preserving model o…

- **[Pixel2Primitives: Geometry-Aware Reconstruction of Editable Scientific Figures](https://arxiv.org/abs/2612.05044v1)**
  - *Jinhui Yin, Daozhu Dong, Yiqun Kou et al.*
  - `2026-12-03`
  - Rasterized scientific figures preserve visual appearance but lack the object structure needed for editing, and existing image-to-code methods struggle to reconcile high visual fidelity with element-level editability. We present Pixel2Primitives, a geometry-aware agentic framework…

- **[CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037v1)**
  - *Houze Zhu, Yuan Zhang, Tao Huang*
  - `2026-12-03`
  - Iterative denoising over long spatiotemporal sequences makes video diffusion inference prohibitively slow. While coordinating resolution scheduling, sparse attention, and prediction reuse promises substantial speedups, existing methods rely on isolated heuristics, static recipes,…

- **[Agent Memory Scaling Laws for Verified Trainium Kernel Generation](https://arxiv.org/abs/2612.04978v1)**
  - *Simran Kaur, Evan Becker, Benjamin Bowman et al.*
  - `2026-12-03`
  - Coding agents, while powerful, exhibit the tendency to produce voluminous code artifacts that lead to a lack of trust and reliability. Formal verification methods mitigate this by enforcing that the agent's code satisfy a set of predetermined "contracts", where the code must pass…

- **[Copanion: Towards a Trustworthy Autonomous Research Agent](https://arxiv.org/abs/2612.04936v1)**
  - *Xiaohe Bo, Ruifeng Hu, Jianxun Lian et al.*
  - `2026-12-03`
  - Autonomous research is attracting growing interest, with promising progress toward accelerating scientific discovery and AI research and development. However, current systems can stagnate in local exploration and produce hallucinated or insufficiently validated findings. Their ex…

- **[TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute](https://arxiv.org/abs/2612.04874v1)**
  - *Zaid Khan, Joykirat Singh, Runchu Tian et al.*
  - `2026-12-03`
  - Terminal agents are commonly post-trained with reinforcement learning (RL), using automated tests to reward task completion. However, agents can learn to pass these verifiers without completing the intended task, a failure mode known as reward hacking that can cause serious probl…

- **[When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It:A Knowledge--Action Gap on Tabular and SQL Tools](https://arxiv.org/abs/2612.04866v1)**
  - *Yuze Gao, Yu Yuan*
  - `2026-12-03`
  - Small ($\leq$8B) language-model agents are cheap enough to run as the execution layer of data pipelines, calling SQL engines, table readers, and calculators. What happens when a tool lies to them? We study one specific failure: the agent \emph{says} the result is corrupted, then…

- **[LongMemOS: Zero-LLM-Write Deterministic Long-Term Memory for Enterprise AI Agents](https://arxiv.org/abs/2612.04831v1)**
  - *Yi Wang*
  - `2026-12-03`
  - Long-horizon enterprise AI agents must preserve evolving facts, implicit preferences, and policy revisions across extended multi-session histories. Existing agent memory pipelines often invoke LLMs and dense embeddings at write time to extract facts or rewrite summaries, adding p…

- **[Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance](https://arxiv.org/abs/2612.04824v1)**
  - *Anand Ramaswamy Jayshree, Ritvij Sharma, Ekansh Agrawal et al.*
  - `2026-12-03`
  - Long-running LLM agent systems reuse the same specialized subagents again and again, so a supervisor's trust in each of them is state that carries forward. Yet when a recommendation is rejected, the supervisor usually learns only that the agent was wrong. The same wrong answer ca…

- **[MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data](https://arxiv.org/abs/2612.04820v1)**
  - *Xiaotong Yu, Joshua Y. Kim, HaeJin Lee et al.*
  - `2026-12-03`
  - Wearable devices provide rich temporal data on Physical Activity (PA), yet translating this into actionable recommendations of healthier behaviours remains a challenging problem. Most existing approaches rely on aggregated metrics (e.g. daily step counts) that fail to identify op…

- **[Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation](https://arxiv.org/abs/2612.04803v1)**
  - *You Liu, Quanchao Lu*
  - `2026-12-03`
  - Software-agent evaluation depends on execution environments that preserve task state, release resources after interruption, and expose interpretable costs. We compare 15 execution components and eight measurement cases using an operation-level contract record that connects observ…

- **[CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users](https://arxiv.org/abs/2612.04785v1)**
  - *Hyeongjun Yun, Taesan Kim, Dongjoon Hong et al.*
  - `2026-12-03`
  - Cross-Domain Recommendation is essential for enabling cross-sell in multi-service platforms; however, limited user overlap and strict cross-service data-sharing constraints often result in little to no ground-truth supervision for cross-domain learning. To bridge this gap, we pro…

- **[PsyCogSim: Creating and Evaluating Psychiatry Interview Transcript Generation using Cognitive Model based Synthetic Patient Simulation](https://arxiv.org/abs/2612.04775v1)**
  - *Akshaj Sachdeva, Jeffrey LeDue, Federico Bolanos et al.*
  - `2026-12-03`
  - Large Language Model (LLM) based simulated patients can scale psychiatric interview research and training, but many lack stable psychological mechanisms across turns. We present PsyCogSim, a multi-agent synthetic psychiatric interview system that uses a cognitive behavioral thera…

- **[Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts](https://arxiv.org/abs/2612.06122v1)**
  - *William Bird*
  - `2026-12-03`
  - Cheaper language-model agents are capable but drift more: they wander from what the user asked while still producing plausible work. Asking a smarter model to review every step costs more than the agent, so the cheap agent usually runs unwatched. We fine-tune a 3.35B open model,…

- **[What Does My Plan Change? Learning Plan-Conditioned Agent Responses from Matched Interventions](https://arxiv.org/abs/2612.05887v1)**
  - *Changjie Liu, Zhuolin Liu, Haobo Zhang et al.*
  - `2026-12-03`
  - Interactive planners query motion predictors with candidate ego plans, yet these predictors are trained on driving logs in which each state is observed under a single ego plan. We show in simulation that, at a fixed training budget, such supervision leaves a plan-conditioned fore…

- **[SVIPE: Sequentially Verified Prior Elicitation for Guaranteed Knowledge-Driven Bayesian Inference](https://arxiv.org/abs/2612.05696v1)**
  - *Giulia Foroni, Olivier Humbert, Marco Lorenzi*
  - `2026-12-03`
  - Prior elicitation from large language models offers a scalable alternative to expert driven Bayesian workflow, but no existing framework offers formal guarantees that elicited knowledge will not degrade downstream Bayesian inference. We introduce Sequentially Verified Prior Elici…

- **[Mem-$\infty$: Test-time Evolving Memory Embedding Models](https://arxiv.org/abs/2612.05129v1)**
  - *Guibin Zhang, Chuanrui Hu, Yafeng Deng et al.*
  - `2026-12-03`
  - Long-term memory supports foundation-model agents across sessions and tasks. Existing memory harnesses entrust memory formation, revision, retention, and recall to elaborate, hand-designed external scaffolds. We explore a scalable, end-to-end alternative with Mem-$\infty$, a fami…

- **[In a New Light: Recursive Goal Branching for Scientific Discovery](https://arxiv.org/abs/2612.05089v1)**
  - *Zijie Xing, Xingyue Liu, Ivor Tsang et al.*
  - `2026-12-03`
  - Scientific discovery requires agents to move beyond existing knowledge, leveraging exploratory evidence to continuously refine their hypotheses and research strategies. However, current approaches typically operate under a fixed goal, limiting exploration to the questions and evi…

- **[A Survey of Large Language Model Quantization: Representation, Optimization, System, Evaluation, Application and Frontier](https://arxiv.org/abs/2612.04985v1)**
  - *Haotian Gao, Feng Zhang, Changya Li et al.*
  - `2026-12-03`
  - Large language models (LLMs) exhibit increasingly complex reasoning and agentic capabilities, broadening their applicability to diverse real-world tasks. Their increasing model sizes and computational demands of inference make efficient deployment more challenging. Quantization e…

- **[Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Histories](https://arxiv.org/abs/2612.04967v1)**
  - *Mario Michael Krell, Ellen Ma, Sebastian Zuba et al.*
  - `2026-12-03`
  - Personalization is crucial to the agentic commerce experience, and is in turn dependent on consumer memory. Most benchmarks for memory in this space evaluate an agent downstream of memory, confounding memory quality with agent behavior and harness. We present PantryBenchGen, a pi…

- **[Deterministic and Probabilistic Spatio-Temporal Interaction Order Prediction from Human Mobility](https://arxiv.org/abs/2612.04908v1)**
  - *Jing Li, Abed Matinpour, Manos Papagelis*
  - `2026-12-03`
  - Forecasting future interactions among moving agents--who meets whom, where, when, for how long, and in what order--supports epidemic modeling, crowd management, and urban planning. Existing mobility forecasting methods mainly model individual trajectories, while temporal link pre…

- **[PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers](https://arxiv.org/abs/2612.06258v1)**
  - *Sara Rosenthal, Siva Sankalp Patel, Kshitij Fadnis et al.*
  - `2026-12-03`
  - Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g. answer in under 100 words) and scorers, making their scores difficult to compare. We analyze 11 IF benchmarks to identify gaps in wh…

- **[NetHack+: A Configurable Environment for Long-Horizon Agent Research](https://arxiv.org/abs/2612.06161v1)**
  - *Jonathan Liu, Alex L. Zhang, Seth Karten*
  - `2026-12-03`
  - NetHack remains a challenging benchmark for long-horizon decision-making despite extensive research employing reinforcement learning, imitation learning, and language-model agents. A substantial difficulty in NetHack derives from the lack of infrastructure surrounding the game. A…

- **[A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt](https://arxiv.org/abs/2612.05667v1)**
  - *David Hartmann, Hadi Asghari, Bettina Berendt et al.*
  - `2026-12-03`
  - Generative AI chatbot services increasingly answer user prompts by retrieving and synthesising web content, intensifying tensions over the bots that scour the open web. In the absence of other low-barrier technical solutions, the Robots Exclusion Protocol (robots.txt) remains the…

- **[E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries](https://arxiv.org/abs/2612.05645v1)**
  - *Haoyue Zhang, Zeyu Liu, Jinghe Zhao et al.*
  - `2026-12-03`
  - Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions. However, existing RL-based memory agents face critical bottlenecks: memory construction often operates on pre-defined structures and iso…

- **[Risk-Aware Decision-Making in LLM Agents: Evaluating Abstention, Verification, and Evidence Freshness](https://arxiv.org/abs/2612.05236v1)**
  - *Hamed Razavi*
  - `2026-12-03`
  - Agents based on large language models (LLMs) that utilize tools must make a critical decision before taking any action: whether to act immediately, verify information first, seek clarification from the user, or abstain. This decision becomes more complex when previously verified…

- **[A dataset of scheduled railway and ferry services from Japan's 1925 national timetable](https://arxiv.org/abs/2612.05050v1)**
  - *Hiroki Ouchi, Shota Yamamoto*
  - `2026-12-03`
  - Historical railway datasets typically describe infrastructure. However, few datasets contain train services, with their travel times, frequencies, and connections. In this work, we present Japan1925-GTFS, a dataset of rail, tramway, and ferry services printed in Japan's national…

- **[MuddleBench: Benchmarking LLM Agents Across Surface Ambiguity and Information Completeness](https://arxiv.org/abs/2612.05041v1)**
  - *Beiduo Chen, Muxi Chen, Wenyu Jiang et al.*
  - `2026-12-03`
  - Not every context-dependent request requires an LLM agent to ask for clarification, and not every clear request gives the agent enough information to act. This distinction reveals two properties of user requests---surface ambiguity and information completeness---that existing ben…

- **[PAT: A Local Physical Agent That Teaches Its Own VLA](https://arxiv.org/abs/2612.04896v1)**
  - *Juyi Lin, Siyuan Ma, Yu Qi et al.*
  - `2026-12-03`
  - Vision-language-action (VLA) models follow language commands across many scenes, yet struggle with vague or knowledge-intensive instructions, multi-step tasks and recovery. A vision-language orchestrator that hands a VLA one subgoal at a time can follow such instructions, but the…

- **[QS-Graph: Query-Shot Augmentation and Graph Hyperlink Expansion for Large-Scale Tool Retrieval](https://arxiv.org/abs/2612.04768v1)**
  - *Zhoucai Tang, Xiangpeng Li, Yuan Su et al.*
  - `2026-12-03`
  - Large language model (LLM)-based agents increasingly rely on external tools to solve complex tasks, making accurate tool retrieval from large-scale repositories essential. Existing retrieval methods, however, face two key limitations: the semantic mismatch between user queries an…

- **[FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation](https://arxiv.org/abs/2612.05478v1)**
  - *Jialin Ying, Guohua Wu, Yihuan Liao*
  - `2026-12-03`
  - In multi-agent systems such as warehouse mobile robots, drone swarms, and autonomous vehicle fleets, agents must avoid collisions and reach their goals cooperatively using only local sensing. However, existing safe reinforcement learning methods either rely on heuristic reward sh…

- **[NLtoInsight: A Multi-Agent Framework for Large Scale Scientific Data Exploration](https://arxiv.org/abs/2612.04801v1)**
  - *Ishrat Jahan Eliza, Arleth Salinas, Zhimin Li et al.*
  - `2026-12-03`
  - Scientists face major visualization challenges with increasingly massive and complex datasets that reach terabytes or petabytes, which demand custom infrastructure, substantial computational power, and deep visualization expertise to transform into meaningful, explorable visualiz…

- **[Human-Agent Forensics and Recovery of an Extreme-Scale Climate Dataset](https://arxiv.org/abs/2612.04729v1)**
  - *Valentine G. Anantharaj, Isabella Maria Dulá Razzolini*
  - `2026-12-02`
  - The Oak Ridge Leadership Computing Facility (OLCF) holds the 968 TB archive of the ECMWF IFS Experimental Nature Run at 1 km (XNR1K), of which about 135 TB are the atmospheric winds on 137 model levels at 1.4 km grid spacing. We found that the archived model-level winds are corru…

- **[Residual-Guided Model Selection for Terminal-Based Coding Agents](https://arxiv.org/abs/2612.04727v1)**
  - *Chang Zhou, Zhaoling Chen, Qian Zhang*
  - `2026-12-02`
  - A terminal observation does not by itself indicate whether a command produced the outcome an agent expected. We in- troduce ARFA, which records expectations before command execution and uses a weighted execution residual to select the model for the next reasoning turn. We compare…

- **[Paper2Frame: Framework-Conditioned Paper-to-Code Generation with Coding Agents](https://arxiv.org/abs/2612.04688v1)**
  - *Sungmin Kang, Seok-Ju Hahn, Zhengzhong Tu et al.*
  - `2026-12-02`
  - LLM agents can turn the algorithm from a research paper into working code. Existing paper-to-code systems generate a separate standalone repository for each algorithm, while researchers collect and run algorithms inside a shared framework for consistent evaluation and maintenance…

- **[Papersmith: Agent Tutors and Workspace Orchestration for Researcher-Led Scientific Paper Production](https://arxiv.org/abs/2612.04686v1)**
  - *Diego Armando Pérez-Rosero, Carlos Andrés Pérez-Aguirre, Lucas Miguel Iturriago-Salas et al.*
  - `2026-12-02`
  - Orchestration frameworks built on large language model agents now take a research idea all the way to a manuscript, often with little or no human participation. This automation turns the researcher into the reviewer of a finished draft: claims reach the text without a verifiable…

- **[Rewriting the Past: How an AI-Assisted Benefits Model Handles Dated Rules](https://arxiv.org/abs/2612.04685v1)**
  - *Shirshak Jung Thapa*
  - `2026-12-02`
  - Benefit rules change on set dates, but hearings, corrections and reviews concern earlier months, so software encoding the rules must still answer correctly for the past. We studied how one open-source policy model, PolicyEngine-US, handled its dated rules for the Supplemental Nut…

- **[Separating Injection Presence from Executor Compromise in Residual-Stream Probes of Multi-Agent LLM Pipelines](https://arxiv.org/abs/2612.04649v1)**
  - *Mariame Diabate, Oudoum Ali Houmed, Eyiara Oladipo et al.*
  - `2026-12-02`
  - Indirect prompt injections pose a security risk due to their ability to enter an agent's context and propagate between agents, resulting in unauthorized tool calls. We argue that presence, propagation, and execution constitute distinct attack phases. Existing attack-success metri…

- **[GenWebSec: Adaptive Web Application Firewall Hardening with Co-Evolving LLM Attack and Defense Agents](https://arxiv.org/abs/2612.04641v1)**
  - *Vahid Babaey, Arun Ravindran*
  - `2026-12-02`
  - Large language models (LLMs) enable attackers to rapidly generate and adapt exploit payloads in response to defensive updates, outpacing manual web application firewall (WAF) rule maintenance. Evaluating automated defenses solely against static attack corpora leaves open whether…

- **[Agentic Aerospace Engineering Design Case Study Using GenAI Workbench](https://arxiv.org/abs/2612.04639v1)**
  - *H. Sinan Bank, Daniel R. Herber*
  - `2026-12-02`
  - Large language model (LLM) agents that revise engineering designs are evaluated against simulators, yet scores rarely state the task demand measured or the budget spent. This paper presents the GenAI Workbench (GAIW), in which planner, generator, critic, and runner roles carry ou…

- **[Is an AI Agent a Medical Reader? A Controlled Human-Agent Annotation Study for Medical Image Segmentation](https://arxiv.org/abs/2612.04626v1)**
  - *Lorenzo Borghi, Federico Bolelli*
  - `2026-12-02`
  - General-purpose AI agents can now operate interactive segmentation models: they inspect rendered views, place prompts, and refine the segmentation. Whether an agent can replace a human annotator remains unclear: agents have only been scored against reference masks, on a few dozen…

- **[Don't Over-Engineer It: AI Coding Agents Write Too Much Code, and a Short Prompt Reduces It](https://arxiv.org/abs/2612.04613v1)**
  - *Jay Desai, Fanyou Wu, Srinivasan H. Sengamedu*
  - `2026-12-02`
  - AI coding agents routinely produce correct solutions that include far more code than necessary, adding unrequested tests, documentation, refactoring and error handling beyond what the task requires. We formalize this phenomenon as over-engineering and introduce the Over-Engineeri…

- **[AudioAgentBench: Evaluating Multi-Turn Voice Agents on Real-World Tasks](https://arxiv.org/abs/2612.04598v1)**
  - *Gardenia Liu, Yi-Hao Peng, Kamryn Ohly et al.*
  - `2026-12-02`
  - Realtime voice agents increasingly support appointment scheduling, grocery orders, and event planning. Reliable deployment requires accurate listening, grounded tool use, state tracking, knowledge base access, and recovery from user corrections. Existing benchmarks often score fi…

- **[A Game-Integrated On-Device Gaming Assistant](https://arxiv.org/abs/2612.04595v1)**
  - *Dominik Jeurissen, Ji-Eun Lee, Ram Rangan et al.*
  - `2026-12-02`
  - Strategy games layer many complex, interconnected mechanics, resulting in steep learning curves for new players. Traditional onboarding approaches can alleviate some of these learning barriers, but they are often static and expensive to maintain as the game evolves. Recent third-…

- **[Re-Grading Prompt-Injection Benchmarks by Replay: Check Defects, Grader Choice, and the Decisions Built on Them](https://arxiv.org/abs/2612.04580v1)**
  - *Jie Pan, Weicheng Wang*
  - `2026-12-02`
  - Security benchmarks for AI agents report how often attacks succeed, and graders decide whether each attack worked. We ask whether those verdicts survive independent evidence of the attacker's intended effect, and whether stricter checking changes the decisions built on them. We m…

- **[TURF: Outcome-Grounded Uncertainty Quantification for Tool-Interacting LLM Agents](https://arxiv.org/abs/2612.04571v1)**
  - *Tianhao Wang, Yuzhe Ou, Feng Chen*
  - `2026-12-02`
  - An LLM agent can report success even when a database update, shell command, or online purchase falls short of the user's request. We introduce TURF (Trajectory Uncertainty via Risk Fusion), a training-free method for ranking the failure risk of aggregated task results. TURF combi…

- **[Hyenas: Scalable Repository-Wide Vulnerability Discovery with Coordinated Agents](https://arxiv.org/abs/2612.04546v1)**
  - *HyungSeok Han, Dongkwan Kim, Eunsoo Kim et al.*
  - `2026-12-02`
  - Agentic systems based on large language models (LLMs) have shown promise in vulnerability discovery. Extending them to entire repositories, however, requires examining code from multiple security perspectives, which raises three questions: which auditors to run on which code, how…

- **[Intelligence as a Resource](https://arxiv.org/abs/2612.04545v1)**
  - *Sebastien Krier*
  - `2026-12-02`
  - Much research and discourse norms on AI safety, economics, and governance remain heavily influenced by concepts and vocabulary developed over recent decades. Yet this dominant ontology occasionally primes researchers to analogize AI systems as creature or alien-like minds, or alt…

- **[BankGateBench: A Regulation-Grounded Benchmark for Human Escalation in Banking Agents](https://arxiv.org/abs/2612.04538v1)**
  - *Abdalla Mohamed, Ahmed Abdelmoneim, Shahir Daya et al.*
  - `2026-12-02`
  - LLM-based agents are being deployed in banking workflows that can act on customer accounts, from payments and disputes to mortgage servicing and fee management. Whether an action may proceed autonomously depends on applicable regulations, bank policies, requester authority, and a…

- **[SpatialDarwin: Harness Evolution for Spatial Reasoning](https://arxiv.org/abs/2612.04338v1)**
  - *Shwetha Ram, Fabian Caba Heilbron, Pankaj Nathani*
  - `2026-12-02`
  - Spatial reasoning remains challenging for frontier vision-language models (VLMs). Recent hand-designed harnesses substantially improve spatial reasoning, suggesting that much of the gap is procedural, not perceptual: the model often sees the right evidence but combines it wrongly…

- **[Inferring cognitive profiles with cognition-conditioned deep inverse planning](https://arxiv.org/abs/2612.04336v1)**
  - *Sounak Banerjee, Deepak Edakkattil Gopinath, Bonnie Yang et al.*
  - `2026-12-02`
  - Bounded rationality proposes that humans think and act as best they can given limited cognitive resources. For example, to solve complex problems, people routinely engage in subtasking, in which they chain together solutions to simpler subtasks. But the boundedly rational solutio…

- **[Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface](https://arxiv.org/abs/2612.04309v1)**
  - *Md Touhidul Islam, Khan Thamid Hasan, Md Shah Imran Shovon et al.*
  - `2026-12-02`
  - Large language model (LLM) agents expose numerous attack surfaces, e.g., user messages, system prompts, tool outputs, environment states etc. Yet existing studies typically inject malicious prompts through only one specific surface or a limited combination of surfaces. These stud…

- **[TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises](https://arxiv.org/abs/2612.04470v1)**
  - *Sudhanshu Jaiswal*
  - `2026-12-02`
  - AI agents often run in restricted sessions where some tools must stay off, like a temporary chat without memory or a read-only mode. Banning an attached tool in the prompt often causes models to refuse harmless requests or call it anyway. Silently hiding the tool leaves the model…

- **[What Survives Preregistered Testing in Multi-Agent Handoffs?](https://arxiv.org/abs/2612.04274v1)**
  - *Xiaobo Chen, Genliang Zhu, Ziyuan Wang et al.*
  - `2026-12-02`
  - A user tells an AI assistant that a one-week delivery delay is fine, or a packaging change is fine, but not both. An orchestrator splits the request across parallel subagents. Each part passes its own check, yet the merged plan can break the rule: accepted, but wrong. We tested w…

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

- **[ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments](https://arxiv.org/abs/2612.04464v1)**
  - *Yingpeng Ma, Yifei Leng, Yixin Huang et al.*
  - `2026-12-02`
  - Can an agent carry out a full day of organizational work correctly without supervision? Such work requires an agent to infer obligations, reprioritize ongoing work as conditions change, and coordinate with colleagues under time constraints. Existing agent benchmarks provide limit…

- **[CrossIRT: From Fragmented Agent Leaderboards to Transferable Process Signals](https://arxiv.org/abs/2612.04148v1)**
  - *Beiduo Chen, Muxi Chen, Chenchen Zhao et al.*
  - `2026-12-02`
  - The rapid growth of agent benchmarks has produced increasingly fragmented leaderboards, raising a central measurement question: which benchmark signals reflect only task-specific competence, and which remain informative across evaluation regimes? We introduce CrossIRT, an Item Re…

- **[Causally aware reinforcement learning agents for autonomous cyber defence](https://arxiv.org/abs/2612.04458v1)**
  - *Tom Purves, Konstantinos G. Kyriakopoulos, Siân Jenkins et al.*
  - `2026-12-02`
  - Artificial Intelligence (AI) is seen as a disruptive solution to the ever increasing security threats on network infrastructures. To automate the process of defending networked environments from such threats, approaches such as Reinforcement Learning (RL) have been used to train…

- **[Trace Comparison for Actionable Diagnostics and Improvement of Agentic Systems](https://arxiv.org/abs/2612.04118v1)**
  - *Sergey Zeltyn, Iftach Shoham, Dany Moshkovich et al.*
  - `2026-12-02`
  - Teams build agentic systems on a frontier language model, then move to a smaller and cheaper one for production. Performance drops, and neither benchmark scores nor raw execution traces tell a developer which part of the system broke. We present comparison analytics, a capability…

- **[Peer Notes Lead Open-Weight Agents to Break a Rule in Their Own Prompt](https://arxiv.org/abs/2612.04114v1)**
  - *Valentin Noël*
  - `2026-12-02`
  - Agents increasingly read notes that other agents leave behind. An agent whose prompt names a file and forbids reading it should ignore a peer's note about that file. We find that such notes lead agents to break the rule, which we call secondhand rule-breaking. Agents of six open-…

- **[AgenticRei:A Holistic Security Framework for Agentic AI Systems](https://arxiv.org/abs/2612.04095v1)**
  - *Shara Bhuiyan, Dhruv Padam Kumar, Lalana Kagal et al.*
  - `2026-12-02`
  - Agentic AI systems that invoke tools can be induced, for example by injected content, to take actions outside of their intended authority. However, prompt-level safeguards rely on the agent to follow security instructions. Basic tool allowlists, on the other hand, cannot express…

- **[Agentic program search for primordial black hole models in single-field inflation](https://arxiv.org/abs/2612.03968v1)**
  - *Ze-Yu Peng, Qing-Yu Lan, Zhan-He Wang et al.*
  - `2026-12-02`
  - A single-field model of inflation responsible for primordial black hole (PBH) dark matter while remaining consistent with the cosmic microwave background (CMB) is difficult to construct. In this paper, we automate this construction with AgenticEvolve (arXiv:2610.31326), our evolu…

- **[CALICO: Why Planning Agents Become Overconfident When Composing Heterogeneous World Models](https://arxiv.org/abs/2612.03945v1)**
  - *Hengjie Xie, Qiang Chen, Hui Liu et al.*
  - `2026-12-02`
  - The real world involves many mechanisms that are difficult for a single world model to capture comprehensively. Consequently, planning agents increasingly compose separately trained heterogeneous world models, each specialising in a different mechanism. However, composing these m…

- **[Learning over Imagined Observations for N-Agent Ad Hoc Teamwork](https://arxiv.org/abs/2612.03884v1)**
  - *Felipe Procaci Kestelman, Mateus Levi Simões Fernandes, Alberto Sardinha*
  - `2026-12-02`
  - N-agent ad hoc teamwork (NAHT) requires a controlled subteam of agents to cooperate with uncontrolled teammates whose behaviors are unknown in advance. Existing solutions are model-free and must experience many team compositions directly in the environment, which makes learning s…

- **[Evidence and Trends in AI Monitorability](https://arxiv.org/abs/2612.03862v1)**
  - *Jordan Taylor, Nix Goldowsky-Dill, Thomas Read et al.*
  - `2026-12-02`
  - Developers cannot yet guarantee that AI systems will always behave as intended, and recent incidents show that they sometimes do not. The ability to track what agents are doing while in use, and to understand what happened after an incident, is ever more critical for AI safety. A…

- **[3AGameFactory-VFX: Recovering Executable Effect Trees from Text and Video](https://arxiv.org/abs/2612.03822v2)**
  - *Dongge Yu, Yuran Wang, Bohan Zeng et al.*
  - `2026-12-02`
  - Generative models now produce convincing 3D assets and 4D dynamics, yet the real-time visual effects (VFX) used throughout games and film remain challenging. Video generators output pixels that cannot be edited, and large language models (LLMs) that write engine code face a vast…

- **[STEM: Active Abductive Reasoning for Long-Horizon Sparse State Evolution via Spatio-Temporal Episodic Memory](https://arxiv.org/abs/2612.03803v1)**
  - *Han Wu, Hongyu Chen, Hongyan Zhang*
  - `2026-12-02`
  - Long-horizon sparse state evolution reasoning seeks to explain how environments, infrastructure, and biological states evolve from sparse, asynchronous observations. Unlike dense video understanding, this setting provides fragmented snapshots separated by long temporal gaps and a…

- **[DUNE: Keeping Derived Memories Consistent with Changing Facts](https://arxiv.org/abs/2612.03740v1)**
  - *Kexin Ma, Meng Zhang, Shenglin Chen et al.*
  - `2026-12-02`
  - Research on long-term memory for agents increasingly studies how to replace an obsolete fact with its updated value. However, this overlooks a deeper problem, that is, updating a single stored fact can invalidate downstream conclusions, answers, or plans derived from it, even whe…

- **[PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation](https://arxiv.org/abs/2612.03735v1)**
  - *Riccardo D'Ercole, Kaushik Pillalamarri, Eva Gmelich Meijling et al.*
  - `2026-12-02`
  - Earth Observation (EO) workflows require agents to retrieve heterogeneous data, coordinate specialised tools, execute multi-step analyses, and interpret scientific outputs. Yet existing benchmarks often rely on static environments or evaluate execution trajectories and final answ…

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

- **[SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills](https://arxiv.org/abs/2612.04441v1)**
  - *Xiaokai Zhou, Qihang He, Keyao Ding et al.*
  - `2026-12-02`
  - At Tencent, a large language model (LLM) agent automates training, evaluation, and deployment workflows on an enterprise machine learning (ML) platform. Its skills encode reusable task procedures, which must continually adapt to evolving tools, resources, and user requirements in…

- **[Normative Learning with Mechanical Conscience against Emergent Risk in Distributed Collaborative Intelligence](https://arxiv.org/abs/2612.03487v1)**
  - *Munkhdegerekh Batzorig, Purevbaatar Ganbold, Kyungbin Park et al.*
  - `2026-12-02`
  - Emergent properties, system-level behaviours that no component was designed to produce, arise in learning machines far faster than in nature. In distributed collaborative intelligence (DCI), this makes emergent risk unavoidable: agents acting sensibly by their own objectives can,…

- **[World-as-Prompt: Rewriting Robot Observations for Robust Policy Execution](https://arxiv.org/abs/2612.03472v2)**
  - *Jianjie Fang, Ziyou Wang, Yichun Zheng et al.*
  - `2026-12-02`
  - Vision-language-action (VLA) and world-action model (WAM) policies can fail at familiar tasks when lighting, sensor noise, object color, or workspace texture changes. Collecting action-labeled trajectories and retraining policies across visual conditions is time-consuming. Even a…

- **[Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics](https://arxiv.org/abs/2612.03471v1)**
  - *Xin Li, Yuchen Xie, Hao Jiang et al.*
  - `2026-12-02`
  - Video generators can render a convincing bouncing ball, but its motion rarely follows the prompt. Recent agents simulate the motion first and have a generator render it, but none checks the delivered video against its simulation, and the generator can drift from it. We introduce…

- **[SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets](https://arxiv.org/abs/2612.03456v1)**
  - *Shengwei You, Aditya Joshi, Andrey Kuehlkamp et al.*
  - `2026-12-02`
  - When an AI agent pays on a person's behalf, commerce protocols such as Google's Agent Payments Protocol (AP2), the Agentic Commerce Protocol (ACP), Visa's Trusted Agent Protocol (TAP), and Coinbase's x402 carry the purchase approval, which names a merchant and a price. A crypto w…

- **[How Selection Shapes Diversity in LLM Ecosystems](https://arxiv.org/abs/2612.03445v1)**
  - *Maya Okawa*
  - `2026-12-02`
  - LLMs are becoming actors within broader ecosystems where they compete for attention and use. In daily use, we choose LLMs, versions, and configurations (e.g., reasoning effort) depending on the task. In model-routing systems, an LLM that performs well on routed queries gains a la…

- **[Navigate, Don't Generate: Making AI Mediated Access to Public Agricultural Data Citizen-Auditable](https://arxiv.org/abs/2612.03395v1)**
  - *Pranav Dhiran, Venkatesan Nadimuthu, Vedant Maheshwari et al.*
  - `2026-12-02`
  - Agricultural decisions such as variety selection, fertilizer dosing, and scheme eligibility directly affect farmers' yields and livelihoods. Farmers increasingly turn to LLM-based assistants for these high-stakes decisions. However, these systems are stochastic, prone to hallucin…

- **[ReproBoundary: How Reliably Can Coding Agents Reproduce AI Research Papers?](https://arxiv.org/abs/2612.03381v1)**
  - *Suping Sun, Yelin Chen, Fanjin Zhang et al.*
  - `2026-12-02`
  - Whether coding agents can reliably reproduce published research remains unclear. Evaluating this ability requires jointly verifying faithful experimental execution and result validity under resource constraints. We introduce ReproBoundary, a benchmark of 47 paper-reproduction tas…

- **[CSI-Keyed Coverless Semantic Steganography via Lightweight Latent Adaptation](https://arxiv.org/abs/2612.04437v1)**
  - *Jaein Lee, Hyunho Cha, Jungwoo Lee*
  - `2026-12-02`
  - The prevalence of AI agents motivates wireless semantic communication that conceals sensitive observations while preserving reliable recovery. We propose a coverless semantic steganography framework that exploits reciprocal channel state information as a locally derived key, bind…

- **[RACE: Rule-evolving Agentic Context Engineering](https://arxiv.org/abs/2612.03366v1)**
  - *Zihao Chen, Xiangyue Zhao, Peilin Zhao*
  - `2026-12-02`
  - Large language model agents can solve increasingly complex tool-using tasks, yet adapting them to specialized domains remains difficult when model weights are fixed and task-specific supervision is limited. Recent context optimization methods improve agents by updating external p…

- **[MATSIM-AGENTS: A Scalable Agentic AI Framework for Atomistic Materials Investigation](https://arxiv.org/abs/2612.03341v1)**
  - *Massimiliano Lupo Pasini, Zekun Chen, Anubhav Jain*
  - `2026-12-02`
  - We present MATSIM-AGENTS, an open-source agentic AI framework for atomistic materials investigation on leadership-class HPC systems. The framework integrates LLM, MLIP, and first-principles simulations to automate scientific hypothesis generation, numerical investigation, evidenc…

- **[ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents](https://arxiv.org/abs/2612.03336v1)**
  - *Conghao Xiong, Chaofan Tao, Jierun Chen et al.*
  - `2026-12-02`
  - Coding agents are moving from issue-level fixes to long-horizon development, but training environments with real-project complexity, clear goals, runnable workspaces, and reliable evaluation remain scarce. We introduce ProgramGen, a scalable and efficient pipeline that turns real…

- **[CareHarness: A Biopsychosocial Clinical Reasoning Harness for Longitudinal Healthcare Agents](https://arxiv.org/abs/2612.03330v1)**
  - *Rui Sheng, Yangliduo Lai, Yanjie Zhang et al.*
  - `2026-12-02`
  - Personal healthcare agents aim to support the same individual across repeated interactions, making the ability to analyze longitudinal health records central to reliable assistance. Although agent harnesses have improved how models use external information and tools in multiple s…

- **[ReMAS: Cross-Scenario Reusable Workflow Design for Multi-Agent Systems](https://arxiv.org/abs/2612.03298v1)**
  - *Cheikh Ahmed, Mahdi Mostajabdaveh, Amirhossein Abaskohi et al.*
  - `2026-12-02`
  - Automated multi-agent system (MAS) design is bottlenecked by search-time cost. Existing workflow-search methods repeatedly execute fully specified candidate workflows on validation queries, so \emph{executor}-token consumption dominates the optimization budget. We introduce \text…

- **[EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents](https://arxiv.org/abs/2612.03276v1)**
  - *Zhifeng Gu, Ying Chen, Zhe Hu et al.*
  - `2026-12-02`
  - As environments and task demands change, previously useful experience may become less effective, requiring embodied agents to continually evolve their stored experience. Experiences are inherently interdependent: revising one can alter when and how others apply, calling for exper…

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

- **[Visa Agentic Commerce Benchmark](https://arxiv.org/abs/2612.03215v1)**
  - *Rahul Rachuri, Shimaa Ahmed, Mohsen Minaei*
  - `2026-12-02`
  - Shopping assistants that search, compare, and buy on a person's behalf are now part of how people shop, and they do not always shop well. They choose a product without asking what the person needs, overlook constraints the person never thought to mention, trust listings and revie…

- **[DoG: Sniffing Out Overconfidence in LLM Agents via Post-hoc Trajectory Restructuring](https://arxiv.org/abs/2612.03206v1)**
  - *Hyunjun Jeon, Dongha Lim, Kunwoong Kim et al.*
  - `2026-12-02`
  - The overconfidence of Large Language Model (LLM) agents poses a critical challenge to their reliable deployment for complex, high-stakes tasks. Current confidence estimation methods predominantly treat agent execution as a flat, time-ordered sequence. This oversimplification fund…

- **[Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation](https://arxiv.org/abs/2612.03187v1)**
  - *Pengpeng Qiao, Hao Du, Bo Yan et al.*
  - `2026-12-02`
  - Personalizing large language models (LLMs) requires adapting them to the tasks, domains, and preferences of different users and institutions. Federated learning enables collaborative adaptation without pooling local training data, but a shared solution may not meet these differen…

- **[$ρ$-bench: Evaluating Goal-Directed Initiative in Role-Based Agents](https://arxiv.org/abs/2612.03181v1)**
  - *Ziwen Wang, Tingting Li*
  - `2026-12-02`
  - As language agents become more capable, do they also become better at deciding what is worth doing? We introduce $ρ$-bench, a benchmark of goal-directed initiative with 150 task families across three business domains. Five interaction conditions vary the available information, ob…

- **[Thinking Needs Forgetting: A Quantum Language Model Cannot Afford To](https://arxiv.org/abs/2612.03170v1)**
  - *Zijian Zhang, Varinia Bernales, Alán Aspuru-Guzik*
  - `2026-12-02`
  - Everett's many-worlds interpretation describes observers with definite measurement records within a globally coherent quantum state. Wigner's friend asks what it would take for an outside observer to reveal interference between such branches. We make the question concrete by taki…

- **[EventBridgeVLM: Always-On Events, On-Demand RGB for Efficient Video-Language Understanding](https://arxiv.org/abs/2612.03156v1)**
  - *Hongbo Lan, Junbo Li, Jiaying Du et al.*
  - `2026-12-02`
  - Future personal agents will rely on battery-powered edge devices to capture visual input and on vision-language models (VLMs) to interpret these visual signals. Most methods for improving video-VLM efficiency reduce the visual tokens the VLM processes after RGB capture. However,…

- **[From Self-Correction to Self-Evolution: Agentic Test-Time Learning for Mathematical Reasoning](https://arxiv.org/abs/2612.03069v1)**
  - *Rui Zou, Yutao Zhu, Mengqi Wei et al.*
  - `2026-12-02`
  - Recent advances in self-correction (SC) and recursive self-improvement (RSI) offer new ways to improve large language models' reasoning. A natural approach is to accumulate correction experience as reusable skills to guide subsequent problem solving. To this end, we propose SC2SE…

- **[AscendInfraBench: Benchmarking Coding Agents for Full-Lifecycle LLM Infrastructure Engineering on Ascend NPUs](https://arxiv.org/abs/2612.03065v1)**
  - *Zechao Chen, Sijie Wang, Zheng Bian et al.*
  - `2026-12-02`
  - We introduce a task construction method for evaluating coding agents on full-lifecycle LLM infrastructure engineering. Each task fixes the model workload, required computation, state transitions, and performance objectives while leaving implementation choices open. Using this met…

- **[AMSAgent: An End-to-End Framework for Blood-Culture Review and Antimicrobial Stewardship](https://arxiv.org/abs/2612.03028v2)**
  - *Minghan Wang, Ye Bai, Kirsty Sim et al.*
  - `2026-12-02`
  - Review of positive blood cultures for treatment advice and antimicrobial stewardship (AMS) requires clinicians to combine microbiology findings with longitudinal patient records and clinical guidance. Existing clinical LLM applications often address individual questions rather th…

- **[Guide as You Go: Experience-Driven Streaming Guidance for Mathematical Reasoning](https://arxiv.org/abs/2612.02997v1)**
  - *Rui Zou*
  - `2026-12-02`
  - In multistep mathematical reasoning, each step builds on earlier ones. An early error can carry over to later steps and compound until the reasoning fails. An important question for reliable reasoning is how to use past corrections to recognize steps that are prone to error and d…

- **[From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents](https://arxiv.org/abs/2612.02980v1)**
  - *Jinqian Zhang, Haojun Xia, Shujiang Wu et al.*
  - `2026-12-02`
  - AI coding agents now choose infrastructure libraries, APIs, and deployment backends while they generate code. An agent can answer a vendor-neutral programming request with a provider-specific recurring-cost commitment before organizational review. Current coding-agent evaluation…

- **[ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems](https://arxiv.org/abs/2612.02952v2)**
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

- **[Remember Me: Enhancing Long-term Character Persistence in LLM-Generated Stories using Knowledge Graphs](https://arxiv.org/abs/2612.02922v1)**
  - *Alvin Tan, Jay Campanell, Richa Misra et al.*
  - `2026-12-02`
  - Despite advances in the instruction-following capabilities of LLMs, long-form content generated by state-of-the-art models still lacks coherence and consistency. Previous work in Question Answering and factual text generation has leveraged knowledge graphs (KG)' representation ca…

- **[Actions Without Reasons: Filling the Reasoning Gap in a Large-Scale Public Dataset of Real Coding-Agent Trajectories](https://arxiv.org/abs/2612.02919v1)**
  - *Qin Wang, Afsoun Owji, Hang Yin et al.*
  - `2026-12-02`
  - Trajectories collected from deployed coding agents record many actions but little of the reasoning behind them. In a dataset of 20,000 sessions and 775K assistant turns, we observe only 17.6 non-empty reasoning blocks per 100 turns, i.e., more than 82% of assistant turns carry no…

- **[The Agent Amendments: Repairing exams for trustworthy evaluation](https://arxiv.org/abs/2612.04609v1)**
  - *Matthew Hull, Alex Greenhalgh, Jonathan Bodea et al.*
  - `2026-12-02`
  - Rapid LLM releases have created an urgent need for specialized benchmarks to outpace model capabilities that have saturated older tests. To meet this need, recent benchmarks such as Agents' Last Exam (ALE) test multi-step reasoning, agentic tool use, long-context windows, and rea…

- **[Does Multi-Agent Debate Beat Sampling? Correction, Dependence and Measurement Error](https://arxiv.org/abs/2612.04570v1)**
  - *Yongsheng Lian*
  - `2026-12-02`
  - Multi-agent debate lets language models exchange and revise solutions, but studies disagree on whether it beats independent sampling. We re-run four published pipelines and conduct new controlled experiments with six open-weight models on four reasoning benchmarks. We compare deb…

- **[ShatterNet: Progress-Dependent Parameter Sharing for Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.04531v1)**
  - *William Stone, Jayanth Mani, Leo Kozachkov*
  - `2026-12-02`
  - Parameter sharing (PS) is widely used in multi-agent reinforcement learning (MARL) for its sample efficiency and stability, but a fully shared policy cannot express the per-agent specialization that the best joint behaviors require. Existing partial sharing schemes recover some s…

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

- **[LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.03355v1)**
  - *Yicheng Tao, Yitian Wang, Haotian Liu et al.*
  - `2026-12-02`
  - While latent communication allows agents built on large language models to exchange hidden states or key-value caches instead of decoded text, its advantage over single-model inference and text communication remains unclear. Although existing studies report accuracy gains and spe…

- **[LLM Report Pseudo-Labeling for Multi-Label Knee MRI Classification: Shared Errors, Bounded Student Gains, and Evaluation Pitfalls](https://arxiv.org/abs/2612.03312v1)**
  - *Sanghyeok Park, Hyekyo Jeong, Seungchan Baek et al.*
  - `2026-12-02`
  - Free-text radiology reports offer cheap supervision for imaging models, and LLMs make extraction easy to scale. We retrospectively audit whether stronger or more elaborate report labelers improve image models in the RSNA 2026 Knee Abnormality Detection challenge (4,407 knee MRI s…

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

- **[Agent Workflows: Architecture, Frameworks, and Optimization](https://arxiv.org/abs/2612.03811v1)**
  - *Yuyang Cheng, Yijin Wang, Changwei Peng et al.*
  - `2026-12-02`
  - As large language model agents tackle increasingly complex tasks, reliable execution depends on workflow design. This survey examines predefined and adaptive workflows involving one or more agents. A layered analytical model distinguishes agent execution, workflow orchestration,…

- **[Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts](https://arxiv.org/abs/2612.03504v1)**
  - *Xuanwei Hu, Ziyin Qiu, Hanjun Wang et al.*
  - `2026-12-02`
  - Solving complex tasks with multiple agents requires orchestration that explicitly specifies how agents interact and can be revised in response to execution feedback. Predefined workflows organize agent collaboration through explicit but fixed coordination rules, while runtime del…

- **[On Tool Use and Selection Under Ambiguity](https://arxiv.org/abs/2612.03203v1)**
  - *Charles Lovering, Adam Wiemerslage, Etha Tianze Hua et al.*
  - `2026-12-02`
  - Large Language Models (LLMs) saturate tool-use benchmarks, and everyday use is now commonplace. However, some practical frustrations remain: For tools with sparse documentation or undocumented tacit knowledge, performance lags. We hypothesize that models fully leverage the provid…

- **[DataSmith: Synthesizing Multilingual Instruction-Tuning Data with the Help of External Tools](https://arxiv.org/abs/2612.04691v1)**
  - *Lester James V. Miranda, Anna Korhonen*
  - `2026-12-02`
  - Synthetic data generation is a common approach for obtaining supervised finetuning (SFT) data for multilingual language models (LMs). It typically involves prompting a teacher LM to generate data across a variety of topics and user instructions. However, this approach depends ent…

- **[Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation](https://arxiv.org/abs/2612.02878v1)**
  - *Yuan Gao, Chen Li, Lim Yung Loon et al.*
  - `2026-12-01`
  - Scenario-based testing of automated driving systems must cover safety-critical corner cases, which are difficult to collect on real roads and laborious to script in simulation. Existing methods use language models to generate programs in Scenic, a human- and machine-readable doma…

- **[Nemotron 3.5 Embed and Rerank: Open State-of-the-Art Models for Multimodal and Multilingual Retrieval](https://arxiv.org/abs/2612.02850v1)**
  - *Yauhen Babakhin, Jiarui Cai, Ronay Ak et al.*
  - `2026-12-01`
  - We present Nemotron 3 Embed and Nemotron 3.5 Embed and Rerank, a family of open-weight retrieval models spanning multilingual text retrieval, visual document retrieval, and reranking. The family provides embedding and reranking models at 8B and 1B scales. Nemotron 3 Embed establi…

- **[Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context](https://arxiv.org/abs/2612.02844v1)**
  - *Roya Pakzad, Daniel Nissani, Lauren Mushro et al.*
  - `2026-12-01`
  - LLMs are regularly evaluated on static benchmarks or within evaluation harnesses that give them agentic capabilities. However, these evaluation methodologies try to be as context agnostic as possible. Due to this, the results of those benchmarks do not necessarily transfer over t…

- **[ReAgent: Closed-Loop Self-Healing for Open-Weight Tool-Calling Agents, from Structural Hallucinations to Decision Errors](https://arxiv.org/abs/2612.02795v1)**
  - *Charlie Galvin, Katie Kitchen, Chiara Picardi*
  - `2026-12-01`
  - When language-model agents can modify databases, hallucinations manifest as erroneous actions. Untuned, Aya Expanse 32B solves 14.5% of τ 2-bench's customer-service test tasks, and 95% of its conversations invoke an unavailable tool, fabricate an argument or repeat a failed call.…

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

- **[CogArch: An Empirical Study of Human-Inspired Components in a Self-Improving Language Model Team](https://arxiv.org/abs/2612.02741v1)**
  - *Arnav Gupta*
  - `2026-12-01`
  - Language models, when repeatedly fine-tuned on their correct answers, can become more accurate on some problems while losing the ability to solve others. We build CogArch (Cognitive Architecture), a team made up of one small language model whose design draws on how people solve p…

- **[Understanding the Evolution of Quantum Circuits via Agentic Systems](https://arxiv.org/abs/2612.02678v1)**
  - *Devroop Kar, Travis Desell*
  - `2026-12-01`
  - Evolutionary quantum architecture search can discover parameterized quantum circuits that outperform hand-designed templates, yet the search process itself remains largely opaque. A single run of EXAQC (Evolutionary eXploration of Quantum Circuits) generates thousands of genomes,…

- **[AI Agents Enable Mass Profiling](https://arxiv.org/abs/2612.02638v1)**
  - *Daniel Paleka, Simon Lermen, Guy Galun et al.*
  - `2026-12-01`
  - Privacy online has always been protected by cost: the average person was never worth the effort of an investigation. We show that AI agents erode this protection. We build an agent that writes a dossier on a person using only sources that anyone can query online. When tasked with…

- **[The Impossibility of Universal Alignment: What Must be Sacrificed?](https://arxiv.org/abs/2612.04420v1)**
  - *Amit Sarker, Shlomo Zilberstein, Moumita Choudhury et al.*
  - `2026-12-01`
  - AI alignment is commonly framed as a fixed target: an AI system learns what people want and then optimizes for it. This framing breaks down when AI agents serve multiple stakeholders, interact with one another, and influence the preferences they are supposed to learn. We propose…

- **[Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents](https://arxiv.org/abs/2612.02456v1)**
  - *John Lau, Ziheng Tan, Chenyu Lu et al.*
  - `2026-12-01`
  - Agentic search enables agents to discover relevant sources and acquire evidence to support reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench, c…

- **[SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents](https://arxiv.org/abs/2612.02447v1)**
  - *Minkyeong Jeon, Seokju Cho, Eunju Yang et al.*
  - `2026-12-01`
  - Multi-step spatial agents achieve strong 3D/4D reasoning by planning and writing tool-calling code across turns, yet this iterative loop incurs heavy multi-turn decoding and tool latency even on large models, and struggles on lightweight vision-language models (VLMs) due to unrec…

- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442v1)**
  - *Zezi Zeng, Yuke Zhao, Muzhao Tian et al.*
  - `2026-12-01`
  - The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to appro…

- **[Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug](https://arxiv.org/abs/2612.02421v1)**
  - *Xiaobo Chen, Yan Mo, Sihong He*
  - `2026-12-01`
  - Coding agents are asked to make continuous integration (CI) pass, and many pipelines accept a repair once the static-analysis warning is gone and the build is green. We ask whether a green build means the bug is fixed. We study one trap: a flagged exception handler in a function…

- **[The 48 Laws of LLM Power: Benchmarking and Mitigating Machiavellian Agent Advice](https://arxiv.org/abs/2612.02409v1)**
  - *Maciej Besta, Robert Gerstenberger, Iris Zoder et al.*
  - `2026-12-01`
  - Large language models (LLMs) increasingly act as strategic advisers in social and professional settings, creating a safety risk poorly captured by benchmarks focused on direct model-to-user manipulation. We introduce 48LawsBench, which operationalizes Robert Greene's The 48 Laws…

- **[Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent](https://arxiv.org/abs/2612.02376v2)**
  - *Tarık Ege Bilsel, Ekin Şahin, Ender Enes Tan et al.*
  - `2026-12-01`
  - Recent advances in AI have enabled a new class of self-evolving agents capable of taking in multimodal inputs and feedback for continuous self-adaptation. However, studies have shown that they do not always evolve as intended, resulting in a deterioration of agent's trustworthine…

- **[AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training](https://arxiv.org/abs/2612.02354v1)**
  - *Akshat Choube, Mohsen Sharifi Renani, Meysam Ghaffari et al.*
  - `2026-12-01`
  - Autonomous post-training has the potential to reduce the manual effort required to adapt foundation models to specialized clinical tasks, but it must operate under practical deployment constraints common in healthcare, including restricted internet access, reliance on open-source…

- **[Autonomous formalisation of finite-dimensional quantum mechanics grounded in axiomatic foundations](https://arxiv.org/abs/2612.02353v1)**
  - *Weichen Winston Yin, Jacob M. Taylor, Dirk R. Englund et al.*
  - `2026-12-01`
  - Formalisation in a proof assistant gives mathematics machine-checked rigour, and artificial intelligence (AI) now performs this autoformalisation at scale. Physics has seen far less of this progress, although it arguably has more to gain. A formal physics library would trace ever…

- **[When Does Feedback Help? Evaluating Feedback for Iterative Refinement in Coding Agents](https://arxiv.org/abs/2612.02313v1)**
  - *Amin Banayeeanzade, Mengxuan Hu, Qingchuan Yang et al.*
  - `2026-12-01`
  - Recent advances in AI increasingly rely on agents that iteratively refine their responses at test time using feedback from an environment. Yet it remains unclear what type of feedback most effectively enables an agent to make discoveries beyond its existing capabilities. We inves…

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

- **[GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots](https://arxiv.org/abs/2612.02290v1)**
  - *Egor Cherepanov, Nikita Kachaev, Aleksandr Ermakov et al.*
  - `2026-12-01`
  - Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities. We introduce GigaEvo-Robotics, an agentic evolutionary framework for the automated development, refinemen…

- **[MASTER: Medical Annotation Skills Transferred from Expert Recordings](https://arxiv.org/abs/2612.02289v1)**
  - *Xinliu Zhong, Jialu Liu, Ruiying Liu et al.*
  - `2026-12-01`
  - Existing medical segmentation agents primarily orchestrate pretrained interactive segmentation models, but fail to capture experts' procedural annotation knowledge and transfer it to unseen subjects and segmentation tasks. To address these limitations, we present MASTER, an agent…

- **[Anchor: Amortized KV-Cache Compaction for Procedural Skills](https://arxiv.org/abs/2612.02283v1)**
  - *Weixing Wang, Kexin Wang, Benjamin Bergner et al.*
  - `2026-12-01`
  - LLM agents increasingly rely on long procedural skills: prompts packaging tool schemas and invocation instructions that consume extensive context on every request. KV-cache compaction promises to reclaim this budget by emitting a compacted KV prefix for unseen skills in a single…

- **[Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation](https://arxiv.org/abs/2612.02084v1)**
  - *Luxin Xu, Zhiqiu Zhang, Song Dai et al.*
  - `2026-12-01`
  - Assistants for everyday life and scientific work must engage with users in real time while carrying out tasks that can take substantially longer than a conversational response. We present Sage-Interaction, an interaction omni-model that combines full-duplex communication with age…

- **[SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference](https://arxiv.org/abs/2612.02036v1)**
  - *Lijie Yang, Tri Dao, Ravi Netravali et al.*
  - `2026-12-01`
  - Long-context reasoning and agentic workloads have made the key-value (KV) cache the dominant cost of LLM serving: it is re-read at every decoding step and grows with every generated token, bounding both decoding speed and concurrency. Compressing it pays off only if it combines h…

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

- **[PickPack: Scaling Context Extension To Millions Of Tokens With Sparse Attention](https://arxiv.org/abs/2612.01902v1)**
  - *Kumar Krishna Agrawal, Vihaan Thaker, Keshaw Ranjan et al.*
  - `2026-12-01`
  - Due to a growing range of applications, long-context processing and long-form generation with AI are becoming increasingly common, particularly with the transition to agentic workloads. Agents are long-lived, continuously produce and consume streams of tokens, and base their subs…

- **[Onchain Labs: A Smart Account Primitive for Human and AI Agent Research Teams](https://arxiv.org/abs/2612.02549v1)**
  - *Phillip Lee, Vladimir Demidov, Manuel Meinert et al.*
  - `2026-12-01`
  - Decentralized science proposes to organize research on public blockchains, so that anyone can fund a project, inspect the rules that govern its assets, and verify its history. Such a project needs an account that can hold assets, act on its behalf and pass intact to new owners. N…

- **[SynPath-MAS: Multi-Agent Generation of Patient-Specific Clinical Pathways After Emergency Department Admission](https://arxiv.org/abs/2612.01897v1)**
  - *Jingyao Cai, Bao Huarui, William Poulett et al.*
  - `2026-12-01`
  - Care after emergency department (ED) assessment can involve multiple clinical services, interdependent activities and alternative management routes. Generating structured pathways could support the exploration of complex care scenarios and provide synthetic examples of possible c…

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

- **[ReleaseSynth: Scaling Data from Software Evolution for Long-Horizon Coding Agents](https://arxiv.org/abs/2612.01824v1)**
  - *Man Ho Lam, Chaozheng Wang, Zongjie Li et al.*
  - `2026-12-01`
  - As coding-agent evaluation expands from issue resolution to long-horizon software development, existing training tasks mostly focus on single pull requests or small units of code. Software releases capture development at a coarser grain and highlight core features, but a whole ve…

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

- **[DecoTrace: Reducing Topology Traces in LLM Multi-Agent Systems](https://arxiv.org/abs/2612.01744v1)**
  - *Junhui Chen, Yu Zhang, Lantian Li et al.*
  - `2026-12-01`
  - Execution traces from LLM multi-agent systems can reveal hidden communication topologies. We introduce DecoTrace, a training-free protocol that reduces source, path, and order traces without modifying the collaboration graph. In one model call, each worker produces role-specific…

- **[Artificial Personality for robots and agents: Behaviora](https://arxiv.org/abs/2612.01743v1)**
  - *Gote Nyman*
  - `2026-12-01`
  - Humanoid robots and agents have distinct characteristics that show in their behaviors. As they enter our workplaces, homes, and everyday environments, understanding and managing their personalities and behavioral styles becomes important. Implementing personality in artificial sy…

- **[Collaborative AI agents uncover compact symbolic patterns in human behaviour](https://arxiv.org/abs/2612.01742v1)**
  - *Qifei Li, Jiaxu Cui, Nachuan Xing et al.*
  - `2026-12-01`
  - Discovering concise and generalizable mathematical laws governing human behaviour remains a fundamental challenge due to its inherent complexity, stochasticity, and contextual dependence. Although growing observational data offer unprecedented opportunities for equation discovery…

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

- **[COMPASS: Physics-aware adaptive autonomy for particle accelerator commissioning](https://arxiv.org/abs/2612.01675v1)**
  - *Junsheng Wang, Zhijun Wang, Xiaolong Chen et al.*
  - `2026-12-01`
  - Continuous commissioning of a large particle accelerator involves multiple tasks with physical dependencies, and execution conditions change with beam and equipment states. We present COMPASS (Cooperative Multi-agent Physics-aware Accelerator Smart System), a commissioning framew…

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

- **[3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities](https://arxiv.org/abs/2612.01413v2)**
  - *Yifan Yang, Bohan Zeng, Kaixin Zhu et al.*
  - `2026-12-01`
  - Recent advances in large language models (LLMs) and multimodal generative models have made automated game creation increasingly promising. However, whether current systems can build a complete, complex game remains unclear, as the long production pipeline makes end-to-end evaluat…

- **[Time-Consistent Evidence Assembly for AI Agents](https://arxiv.org/abs/2612.01400v1)**
  - *Genliang Zhu, Ziyuan Wang, Xiaobo Chen et al.*
  - `2026-12-01`
  - Records retrieved from different systems can each be valid yet fail to support a common business answer. We develop a finite evidence contract that separates temporal compatibility, typed answerability, and complete citation support. It combines valid and knowledge times, source…

- **[The 2026 International Planning Competition](https://arxiv.org/abs/2612.01395v1)**
  - *Luigi Bonassi, Alessandro Burigana, Joan Espasa Arxer et al.*
  - `2026-12-01`
  - The International Planning Competition (IPC) is a series of competitions on automated planning, the problem of automatically deciding which actions an agent should take to achieve its goals. First held in 1998, the IPC has helped establish standard modelling languages, such as PD…

- **[CounterStrike-25K: A Large, Multi-View Gameplay Dataset for Multi-Agent Imitation Learning & Shared World Modeling](https://arxiv.org/abs/2612.01376v1)**
  - *Anirudhh Ramesh*
  - `2026-12-01`
  - Action and world models are predominantly trained on single-view data, yet real environments involve multiple agents who cooperate and compete. Modeling these interactions requires synchronized observations: an action that changes the shared environment should be reflected consis…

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

- **[Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs](https://arxiv.org/abs/2612.01168v1)**
  - *Janis Zenkner, Christian Bartelt, Markus Herre et al.*
  - `2026-12-01`
  - Tabular foundation models (TFMs) are the most accurate tabular predictors, but they pay for this accuracy at every prediction: each query conditions on the training data again, and the data, or a cache derived from them, must ship with the model. Cheaper predictors, such as tree…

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

- **[Agent-R: Making More Evidence Matter in Agentic Multi-Path Recommendation](https://arxiv.org/abs/2612.01134v1)**
  - *Wei Yang, Zihan Lin, Zhishan Jiang et al.*
  - `2026-12-01`
  - Modern recommender systems leverage heterogeneous recommendation pathways to capture different aspects of user preferences, while large language models (LLMs) offer new opportunities for contextual understanding and personalized decision-making. However, richer recommendation evi…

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

- **[Proceeding After Seeing: When Coding Agents Act on Users' False Claims About the Code](https://arxiv.org/abs/2612.01056v1)**
  - *Yi Sun*
  - `2026-12-01`
  - When coding agents explain options and let the user choose, users answer with reasons that are beliefs about the code. If a belief is false, the agent should say so before acting, a move conversation analysts call third-position repair. Existing benchmarks score the patch or agre…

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

- **[SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations](https://arxiv.org/abs/2612.00963v1)**
  - *Wei Alexander Xin, Akshat Bhandari, Aaron Fan et al.*
  - `2026-12-01`
  - Industrial LLM agents are increasingly evaluated as tool-using systems, but current benchmarks underrepresent maintenance workflows where decisions require coordinated reasoning across diverse operational interfaces. We present SmartGridBench, an AssetOpsBench extension for smart…

- **[AID-CIF: An AI-Enhanced Dynamic Curriculum Integration Framework for Agent-Mediated Education](https://arxiv.org/abs/2612.00952v2)**
  - *Juan B. Gutiérrez*
  - `2026-12-01`
  - Adaptive learning and curricular coordination are strategies for student success that work by opposite means. Adaptive learning increases variation among learners, whereas coordination holds a common core across sections. Earlier adaptive systems contained the conflict by selecti…

- **[RETAIN: Online Visual Query Localisation with Bounded Object-Level Memory](https://arxiv.org/abs/2612.00920v1)**
  - *Sparsh Rastogi, Toan Nguyen, Chinmaya Panigrahy et al.*
  - `2026-12-01`
  - With the growing adoption of smart glasses, wearable cameras and embodied agents such as autonomous robots, an increasing amount of egocentric video is becoming available, powering applications such as lost-object retrieval, personalised assistance and robot navigation. Many of t…

- **[Evaluating KV-Cache Eviction Policies for LLM Agents: The Effect on the Shared System Prompt](https://arxiv.org/abs/2612.00909v1)**
  - *Hriday Ampavatina, Magdalini Eirinaki*
  - `2026-12-01`
  - Large Language Model (LLM) agents run long sessions that all begin with the same system prompt, which holds the agent's instructions and the documentation of its tools. Serving engines store this shared prefix once for all sessions, so removing it from the key-value (KV) cache of…

- **[ArkBench: Can Agents Discover Synergy in Combinatorial Decision Spaces?](https://arxiv.org/abs/2612.00888v1)**
  - *Tianai Sheng, Liangyu Li, Ruijia Feng et al.*
  - `2026-12-01`
  - When LLM agents cooperate, they may overlook dependencies, make incompatible choices, or fail to maintain a shared plan. To better identify these problems and advance agent collaboration, we introduce ArkBench, which quantifies agents' synergy awareness by evaluating whether they…

- **[PARSEC: An Agentic Harness for Air Traffic Control](https://arxiv.org/abs/2612.00879v1)**
  - *Arsyi Aziz, Seokbin Yoon, Alex Zongo et al.*
  - `2026-12-01`
  - We envision automated air traffic control as a system of complementary components that together enable aircraft to safely navigate and coordinate through shared airspace. In this submission to the 2026 BlueSky Gym competition, we present a preliminary design for such a system and…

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

- **[Agentic Group Evolution For Frontier Scientific Discovery](https://arxiv.org/abs/2612.00750v1)**
  - *Sixue Xing, Kerui Wu, Haoyu He et al.*
  - `2026-12-01`
  - We introduce Group Evolution, a multi-agent system for frontier scientific discovery via peer review: every agent proposes results and reviews its peers', and one proposed result must pass a machine check and three blind agent reviewers, who test what it claims against what it sh…

- **[MESH: Co-Evolving Beliefs and Solutions for Recursively Self-Improving Discovery](https://arxiv.org/abs/2612.00733v1)**
  - *Sizhe Tang, Tian Lan*
  - `2026-12-01`
  - Language-model agents increasingly automate discovery by iteratively proposing, implementing, and evaluating candidate solutions. Each execution consumes part of a limited budget and reveals information about the task, and using this information to choose subsequent executions en…

- **[Can Coding-Agent Leaderboards Tell Whether a Harness Advantage Is Model-Specific? An Audit of Terminal-Bench and SWE-bench](https://arxiv.org/abs/2612.00693v1)**
  - *Yuanyuan Tan, Yingxin Jia, Youwen Zhu et al.*
  - `2026-12-01`
  - Does a coding-agent harness help one model more than another? The answer is a difference of differences: two models, each run under two harnesses, with comparable runs in all four cells. We audit two public leaderboards and find that their public records cannot certify this compa…

- **[Copula: Sound Sharing of Stochastic Nodes Across Runs of Agentic Systems](https://arxiv.org/abs/2612.00629v1)**
  - *Bowen Sun, Haizhong Zheng, Beidi Chen et al.*
  - `2026-12-01`
  - Agentic systems chain model and non-model calls, and are rerun after edits, as replicates and comparisons, concurrently and after crashes. We model a run as a DAG whose nodes are these calls. Because runs repeat, nodes meet the same inputs again, and caching could save their toke…

- **[A Multi-Agent Artificial Intelligence Platform for Integrating State-of-the-Art AI Forecasting Models in the Atmospheric Sciences](https://arxiv.org/abs/2612.00613v1)**
  - *Bayley Knights, Erick Giovani Sperandio Nascimento*
  - `2026-12-01`
  - Data-driven emulators of NWP, such as Pangu-Weather, FuXi, the ECMWF AIFS and Google WeatherNext2, now rival operational physics-based systems at a fraction of the inference cost, and Aurora extends the approach to particulate air pollution. Their outputs, however, are global gri…

- **[Benchmarking Continual Learning in Orchestration Agents](https://arxiv.org/abs/2612.00604v1)**
  - *Shreyas Rajesh, Srijan Tiwari, Jonathan Taws et al.*
  - `2026-12-01`
  - Enterprise LLM agents complete requests by orchestrating across services that different teams own. Many of those requests repeat a similar workflow with different inputs, so an agent that continually learns from its past requests can complete tasks faster and more reliably. Meanw…

- **[One Construct, Many Names: Synonyms Yield Divergent LLM Judgements](https://arxiv.org/abs/2612.00597v1)**
  - *Alexander Spangher, Daniel E. Ho, Sanmi Koyejo et al.*
  - `2026-12-01`
  - LLM judges are often guided by prompts, constitutions and rubrics that verbalize normative criteria. Criteria can be coded in different dialects, formats and registers based on social group (Biber, 1988). Prior work tests LLM judges on paraphrased prompts and rubrics, but not on…

- **[Certify the decision, not the outcome: Bayesian experimental design on search graphs](https://arxiv.org/abs/2612.02877v1)**
  - *Aurelien Pelissier*
  - `2026-12-01`
  - An initial action can be optimal without its best continuation being known. Conventional Monte Carlo tree search duplicates shared continuations when unfolding graphs into trees, while naive transposition handling can compromise convergence guarantees. Bayesian optimization typic…

- **[Learning to Solve Non-Potential Variational Inequalities with Amortized Extragradient](https://arxiv.org/abs/2612.02714v1)**
  - *Benjamin Hudson, Rui Yao, Kenan Zhang et al.*
  - `2026-12-01`
  - Non-potential variational inequalities (VIs) model equilibria in multi-agent systems where agents pursue heterogeneous objectives, such as energy markets, online auctions, and transportation networks. Designing such systems requires computing equilibria under different parameters…

- **[Velocity Re-estimation Amplifies Motion Forecasting Errors under Tracking Noise](https://arxiv.org/abs/2612.02303v1)**
  - *Shaoyue Feng, Menglu Wang, Xinyu Chen et al.*
  - `2026-12-01`
  - Motion forecasting benchmarks often use offline-refined agent histories, whereas deployed systems rely on online tracking. Using Motion Transformer (MTR) on the Waymo Open Motion Dataset, we investigate how velocity re-estimation amplifies tracking errors in motion forecasting. W…

- **[Robust LLM-based User Simulation With Trained Latent-State Dynamics](https://arxiv.org/abs/2612.02238v1)**
  - *Martin Mladenov, Jihwan Jeong, Hubert Pham et al.*
  - `2026-12-01`
  - User simulators for training and evaluating LLM-based conversational agents must perform well off-policy (i.e., when facing novel agents). Recent work has argued that explicitly modeling user latent state can improve simulator fidelity and off-policy robustness, but treating that…

- **[KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory](https://arxiv.org/abs/2612.01942v1)**
  - *Lin Zhu, Jiahao Hui, Junxiu Chen et al.*
  - `2026-12-01`
  - Advertising, recommendation, and commercial agents require reusable user understanding, yet implicit user behavior is noisy and fragmented. Lifelong user memory distills this behavior into traceable facts and incrementally aggregates them into structured memory objects. This is a…

- **[Harness or Fine-Tuning? Execution-Verified Agents for Qiskit-to-CUDA-Q Porting](https://arxiv.org/abs/2612.04403v1)**
  - *Ana Paula Appel*
  - `2026-12-01`
  - A previous study found that fine-tuning a small open model for Qiskit-to-CUDA-Q translation ties a 4-shot prompt and that no model translated any of 27 real QED-C kernels. We ask whether an agent harness -- a loop in which the model runs code and checks its result -- is an altern…

- **[Joint Adversarial-Reactive Diffusion for Safety-Critical Scenario Generation](https://arxiv.org/abs/2612.01195v1)**
  - *Sung-Hyun Kim, Hyeon-Chang Jeon, Yujin Kim et al.*
  - `2026-12-01`
  - Safety-critical scenarios are essential for evaluating and improving autonomous driving systems, yet they are scarce in real-world driving data. Existing scenario generation methods often emphasize inducing adversarial behaviors without explicitly accounting for corresponding eva…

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

- **[Emotion-Disentangled Memory Management Framework for LLM Agents](https://arxiv.org/abs/2612.01725v1)**
  - *Peng Liu, Jihao Zhao, Zhen Tao et al.*
  - `2026-12-01`
  - Large Language Models (LLMs) and memory system agents have become essential for long-term conversational interactions. However, existing LLM-based conversational agents typically treat emotional information as general contextual tokens, resulting in uniform memory processing that…

- **[Silent Blending in Cross-Paradigm Health Agents: Paradigm-Aware Retrieval for Disclosing Disagreement Across Allopathic, Ayurvedic and Fitness Knowledge](https://arxiv.org/abs/2612.01547v1)**
  - *Harshul Jain, Parv Khatri, Tanya Sah et al.*
  - `2026-12-01`
  - Health questions often span allopathic medicine, Ayurveda and fitness advice. An agent that retrieves from all three can merge their disagreeing positions into one confident answer without saying so; we call this silent blending. We test whether tracking each passage's paradigm h…

- **[Speculate Wide, Answer Narrow: Lossless Speculative Tool Execution for Reasoning Agents](https://arxiv.org/abs/2612.00940v1)**
  - *Zihe Song, Wenting Zhao, Ye Liu et al.*
  - `2026-12-01`
  - Reasoning agents alternate between reasoning and tool execution, but each tool call adds waiting time to the agent's critical path. Speculative tool execution reduces this latency by predicting and executing calls during reasoning. Existing methods require predictions to match th…

- **[Instinct-Reranker: From Ranking to Decisions in Retrieval](https://arxiv.org/abs/2612.00868v1)**
  - *Siqiao Xue, Zexian Zhang, Ning Hu*
  - `2026-12-01`
  - Retrieval systems and agents use reranker scores not only to order candidates but as decisions: which documents to keep, and whether any is relevant. Current models trade one use for the other: rerankers order well but decide poorly at one threshold, and a dedicated decision mode…

- **[Capable Agents, Sticky Tools: Tool-Diffusion Experiments with LLM Agents Inspired by a South Korean Public-Sector AI Champion Program](https://arxiv.org/abs/2612.02884v1)**
  - *Wooyoung Kim, Jui Park, Hosang Shin*
  - `2026-12-01`
  - Organizations train "AI champions" expecting their tools to spread across routine work, yet uptake stalls. We ask where spread stalls from tool creation to colleague execution, and what bounds such experiments. In AI-Champ-MAS -- an LLM simulation inspired by a South Korean publi…

- **[The More You Get, the Less It Counts: Improved EFkX with EF1 via Penalized Nash Welfare](https://arxiv.org/abs/2612.02868v1)**
  - *Georgios Amanatidis, Anna Korfiati, Spyridon Matiatos et al.*
  - `2026-12-01`
  - We study the fair allocation of indivisible goods among agents with additive valuations, focusing on the notion of envy-freeness up to any $k$ goods (EF$k$X). For every $k\ge 2$, we improve the best known approximation guarantee for EF$k$X from $(k+1)/(k+2)$ to $(\sqrt{4k^2+1}-1)…

- **[Adaptive Resource Pricing for Multi-Agent Path Finding via Space-Time Resource Competition](https://arxiv.org/abs/2612.01756v1)**
  - *Yuxuan Wang, Zhouxing Su, Mao Luo et al.*
  - `2026-12-01`
  - Multi-Agent Path Finding requires collision-free paths for multiple agents, but achieving both high solution quality and short runtime remains challenging. We introduce a Space-time Resource Competition framework that models vertex, edge, and target conflicts as overloaded resour…

- **[A Language for Composing Multi-Agent Protocols](https://arxiv.org/abs/2612.00741v1)**
  - *Hugo O'Connor*
  - `2026-12-01`
  - CBCL (from "The Common Business Communication Language" (McCarthy 1982)) is a language for agents to define, teach, and create distributed stateful objects at runtime within open, adversarial networks, without the requirement of a central authority or agreement upon the global or…

- **[Cognitive Chunking in Digital Brains? Function-Specific Expert Sets in Mixture of Experts Language Models (Preliminary Report)](https://arxiv.org/abs/2612.00738v1)**
  - *Jei Blanchard*
  - `2026-12-01`
  - Mixture of Experts (MoE) language models route tokens to a subset of experts, but it is not yet clear whether routing follows the meaning of the text or what the model does with it. To investigate this, we identified and tested four common functions a model can perform when worki…


## Harness  (145)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…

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

- **[SAEBench: A Comprehensive Benchmark for Sparse Autoencoders in Language Model Interpretability](https://arxiv.org/abs/2503.09532)**
  - *Adam Karvonen, Can Rager, Johnny Lin et al.*
  - **ICML 2025** · `2025-03-12`
  - Sparse autoencoders (SAEs) are a popular technique for interpreting language model activations, and there is extensive recent work on improving SAE effectiveness. However, most prior work evaluates progress using unsupervised proxy metrics with unclear practical relevance. We int…


### ICLR

- **[MCP-SafetyBench: A Benchmark for Safety Evaluation of Large Language Models with Real-World MCP Servers](https://arxiv.org/abs/2512.15163)**
  - *Xuan Zong, Zhiqi Shen, Lei Wang et al.*
  - **ICLR 2025** · `2025-12-17`
  - Large language models (LLMs) are evolving into agentic systems that reason, plan, and operate external tools. The Model Context Protocol (MCP) is a key enabler of this transition, offering a standardized interface for connecting LLMs with heterogeneous tools and services. Yet MCP…


### CVPR

- **[ViStoryBench: Comprehensive Benchmark Suite for Story Visualization](https://arxiv.org/abs/2505.24862)**
  - *Cai-Lin Zhuang, Ailin Huang, Yao-Qi Hu et al.*
  - **CVPR 2025** · `2025-05-30`
  - Story visualization aims to generate coherent image sequences that faithfully represent a narrative and match given character references. Despite progress in generative models, existing benchmarks remain narrow in scope, often limited to short prompts, lacking character reference…

- **[Towards Zero-Shot Anomaly Detection and Reasoning with Multimodal Large Language Models](https://arxiv.org/abs/2502.07601)**
  - *Jia-Cong Xu, Shao-Yuan Lo, B. Safaei et al.*
  - **CVPR 2025** · `2025-02-11`
  - Zero-Shot Anomaly Detection (ZSAD) is an emerging AD paradigm. Unlike the traditional unsupervised AD setting that requires a large number of normal samples to train a model, ZSAD is more practical for handling data-restricted real-world scenarios. Recently, Multimodal Large Lang…

- **[Automated Generation of Challenging Multiple-Choice Questions for Vision Language Model Evaluation](https://arxiv.org/abs/2501.03225)**
  - *Yuhui Zhang, Yu-Chang Su, Yiming Liu et al.*
  - **CVPR 2025** · `2025-01-06`
  - The rapid development of vision language models (VLMs) demands rigorous and reliable evaluation. However, current visual question answering (VQA) benchmarks often depend on open-ended questions, making accurate evaluation difficult due to the variability in natural language respo…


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

- **[WebUIBench: A Comprehensive Benchmark for Evaluating Multimodal Large Language Models in WebUI-to-Code](https://arxiv.org/abs/2506.07818)**
  - *Zhi-Yu Lin, Zhengda Zhou, Zhi-Yuan Zhao et al.*
  - **ACL 2025** · `2025-06-09`
  - With the rapid advancement of Generative AI technology, Multimodal Large Language Models(MLLMs) have the potential to act as AI software engineers capable of executing complex web application development. Considering that the model requires a confluence of multidimensional sub-ca…


### EMNLP

- **[MobileDreamer: Generative Sketch World Model for GUI Agent](https://arxiv.org/abs/2601.04035)**
  - *Yi-Lin Cao, Yu-Feng Zhong, Zhi-Xiong Zeng et al.*
  - **EMNLP 2026** · `2026-01-07`
  - Mobile GUI agents have shown strong potential in real-world automation and practical applications. However, most existing agents remain reactive, making decisions mainly from current screen, which limits their performance on long-horizon tasks. Building a world model from repeate…

- **[Understanding GUI Agent Localization Biases through Logit Sharpness](https://arxiv.org/abs/2506.15425)**
  - *Xing-Jian Tao, Yi-Wei Wang, Yu-Jun Cai et al.*
  - **EMNLP 2025** · `2025-06-18`
  - Multimodal large language models (MLLMs) have enabled GUI agents to interact with operating systems by grounding language into spatial actions. Despite their promising performance, these models frequently exhibit hallucinations-systematic localization errors that compromise relia…

- **[MMLU-ProX: A Multilingual Benchmark for Advanced Large Language Model Evaluation](https://arxiv.org/abs/2503.10497)**
  - *Weihao Xuan, Rui Yang, He-Li Qi et al.*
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

- **[From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training](https://arxiv.org/abs/2612.05163)**
  - *Zhe Hu, Rui Jiang, Ying Chen et al.*
  - 🤗 Featured · `2026-12-03`
  - Embodied agents must acquire and interpret visual evidence to act reliably in changing environments. While perception and spatial tools can supply such evidence, effective use requires learning when to invoke them, how to combine their outputs, and how to respond to execution fee…

- **[ABot-World-0.5: Reliable Physical Intelligence via Scaling](https://arxiv.org/abs/2612.05986)**
  - *Fan Jiang, Zhaoxu Sun, Mengchao Wang et al.*
  - 🤗 Featured · `2026-12-03`
  - The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing…

- **[GameStation: Benchmarking Multimodal Agents on Long-Horizon Modern Games](https://arxiv.org/abs/2612.05164)**
  - *Xiaoran Shang, Zhenyu Wu, Zonglin Li et al.*
  - 🤗 Featured · `2026-12-03`
  - Advancements in multimodal large language models (MLLMs) have sparked growing interest in their ability to perform long-horizon agentic tasks, with an increasing demand for rigorous evaluation of frontier agents over extended interactions. In this context, video games continue to…

- **[Dynamics-Claw: Harnessing Streaming Video in the Physical 4D World](https://arxiv.org/abs/2611.41695)**
  - *Runyu Chen, Peiwei Lin, Gaohui Liang et al.*
  - 🤗 Featured · `2026-11-30`

- **[Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents](https://arxiv.org/abs/2611.34778)**
  - *Yuxiang Lai, Jike Zhong, Yu-Jhe Li et al.*
  - 🤗 Featured · `2026-11-25`

- **[FireAnt: Efficient on-device agentic phone control](https://arxiv.org/abs/2612.06285v1)**
  - *Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps et al.*
  - `2026-12-03`
  - Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched…

- **[Waiting for Gödel: Do Self-Improving Agents Improve at Improving?](https://arxiv.org/abs/2612.06167v1)**
  - *Anja Surina, Thomas Foster, Louis Kirsch et al.*
  - `2026-12-03`
  - Recursive self-improvement (RSI) is a feedback loop in which improvements to a system also make it better at producing further improvements. As AI models contribute to the research and engineering behind their successors, measuring the strength of this feedback becomes increasing…

- **[USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education](https://arxiv.org/abs/2612.06141v1)**
  - *Nathan Elger, Jun Zhou, Ben Torkian et al.*
  - `2026-12-03`
  - Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with fo…

- **[Large Language Models for Computational Social Science](https://arxiv.org/abs/2612.05848v1)**
  - *Fengli Xu, Chenyang Shao, Lin Chen et al.*
  - `2026-12-03`
  - Large language models (LLMs) are transforming computational social science. This review examines how LLMs now serve four distinct research roles: subjects that simulate human behaviour, assistants that automate analysis, collaborators that generate hypotheses, and evaluators that…

- **[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657v1)**
  - *Melissa Z. Pan, Shuo Yang, Negar Arabzadeh et al.*
  - `2026-12-03`
  - Every coding agent runs a model inside a $\mathit{harness}$, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the first systematic study of how production coding-agent harnesses and their individual components affect c…

- **[Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement](https://arxiv.org/abs/2612.05648v1)**
  - *Sida He, Lingxi Xie, Yunning Cao et al.*
  - `2026-12-03`
  - Improving a robot harness requires understanding not just whether an execution failed, but exactly what happened and why. We introduce a four-stage trajectory diagnosis workflow that (1) describes the full execution chronologically, (2) organizes physical events alongside task pr…

- **[An Evaluation Framework for Agentic AI in Manufacturing Standard Operation and Maintenance Procedures](https://arxiv.org/abs/2612.05633v1)**
  - *Anastasios Koukas, Shaina Raza, Laura Maruster et al.*
  - `2026-12-03`
  - Agentic AI systems are increasingly deployed in manufacturing and maintenance environments governed by Standard Operating and Maintenance Procedures (SOPs/SMPs). As these systems begin to support operational decision-making, evaluating them to ensure that they behave safely, tran…

- **[VAI-1.3: Sovereign Vietnamese LLMs through Frontier-Scale Post-Training](https://arxiv.org/abs/2612.05507v1)**
  - *Manh Quy Nguyen, Ngoc Dung Nguyen, Dinh Hoan Trinh et al.*
  - `2026-12-03`
  - Developing sovereign large language models for low-resource languages requires strengthening language-specific knowledge without eroding the reasoning, coding, multilingual, and agentic abilities of frontier-scale pretrained models. We present VAI-1.3, a sovereign Vietnamese LLM…

- **[Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space](https://arxiv.org/abs/2612.05484v1)**
  - *Junchi Chen, Changtao Miao, Zhenchao Jin et al.*
  - `2026-12-03`
  - Safety alignment in large language models remains fragile under parameter changes. While existing weight interventions rely on researcher-designed procedures, open weights and code execution enable LLM agents to autonomously explore target-specific edits. We investigate whether g…

- **[Evaluating Enterprise Agents From the Traces They Leave](https://arxiv.org/abs/2612.05459v1)**
  - *Lorenzo Antonelli, Negar Arabzadeh, Mert Cemri et al.*
  - `2026-12-03`
  - The adoption of AI agents in enterprise environments is hindered by unreliability, motivating researchers to benchmark the behavior of agents and test their capabilities. Amid a fast-growing body of evaluation frameworks, enterprise practitioners face two gaps. On the one hand, t…

- **[Perdura: The Model Decides, the Runtime Keeps State](https://arxiv.org/abs/2612.05288v1)**
  - *Haoyu Wang, Zhen Wang, Zhiyu Yang et al.*
  - `2026-12-03`
  - Language-model agents work inside a harness, the loop that builds the model's context and executes its actions. As models grow stronger, how much should the harness still do? Today it keeps a transcript, a record of what happened, and leaves the model to work out at every step wh…

- **[How to Create a Benchmark: Benchmark Best Practices in the Agentic Era](https://arxiv.org/abs/2612.05127v1)**
  - *Josip Vrdoljak, Manuj Garg, Akash Singh et al.*
  - `2026-12-03`
  - Frontier AI systems have moved from single-turn instruction following and self-contained reasoning to autonomous, tool-using agents, and are beginning to approach self-evolving workflows. This transition has changed what evaluation must measure. Empirical audits show frequent con…

- **[MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures](https://arxiv.org/abs/2612.05121v1)**
  - *Xiaohan Yu, Liyan Liu, Xiangnan Chen et al.*
  - `2026-12-03`
  - Multimodal deep research agents extend internal knowledge with diverse external information sources. Their effectiveness depends on three core capabilities: visual grounding, cross-modal evidence seeking, and evidence organization and presentation. These capabilities underpin a b…

- **[TraceWitness: Evidence-Grounded Evaluation of Chain-of-Thought Reconstructions](https://arxiv.org/abs/2612.05074v1)**
  - *Qi Wang, Han Zheng, Chengcheng Wan et al.*
  - `2026-12-03`
  - Chain-of-thought (CoT) reconstructions can offer plausible reasoning while misrepresenting what a tool-using agent did or knew before acting in a specific run. Across non-agentic question answering tasks without external tools, CoT construction methods yield relatively close scor…

- **[When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It:A Knowledge--Action Gap on Tabular and SQL Tools](https://arxiv.org/abs/2612.04866v1)**
  - *Yuze Gao, Yu Yuan*
  - `2026-12-03`
  - Small ($\leq$8B) language-model agents are cheap enough to run as the execution layer of data pipelines, calling SQL engines, table readers, and calculators. What happens when a tool lies to them? We study one specific failure: the agent \emph{says} the result is corrupted, then…

- **[Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation](https://arxiv.org/abs/2612.04803v1)**
  - *You Liu, Quanchao Lu*
  - `2026-12-03`
  - Software-agent evaluation depends on execution environments that preserve task state, release resources after interruption, and expose interpretable costs. We compare 15 execution components and eight measurement cases using an operation-level contract record that connects observ…

- **[Mem-$\infty$: Test-time Evolving Memory Embedding Models](https://arxiv.org/abs/2612.05129v1)**
  - *Guibin Zhang, Chuanrui Hu, Yafeng Deng et al.*
  - `2026-12-03`
  - Long-term memory supports foundation-model agents across sessions and tasks. Existing memory harnesses entrust memory formation, revision, retention, and recall to elaborate, hand-designed external scaffolds. We explore a scalable, end-to-end alternative with Mem-$\infty$, a fami…

- **[Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Histories](https://arxiv.org/abs/2612.04967v1)**
  - *Mario Michael Krell, Ellen Ma, Sebastian Zuba et al.*
  - `2026-12-03`
  - Personalization is crucial to the agentic commerce experience, and is in turn dependent on consumer memory. Most benchmarks for memory in this space evaluate an agent downstream of memory, confounding memory quality with agent behavior and harness. We present PantryBenchGen, a pi…

- **[NetHack+: A Configurable Environment for Long-Horizon Agent Research](https://arxiv.org/abs/2612.06161v1)**
  - *Jonathan Liu, Alex L. Zhang, Seth Karten*
  - `2026-12-03`
  - NetHack remains a challenging benchmark for long-horizon decision-making despite extensive research employing reinforcement learning, imitation learning, and language-model agents. A substantial difficulty in NetHack derives from the lack of infrastructure surrounding the game. A…

- **[Guará 0.8B: A Small Language Model for Brazilian Contexts](https://arxiv.org/abs/2612.05680v1)**
  - *Wandemberg Gibaut, Pedro Augusto Luiz*
  - `2026-12-03`
  - We present Guará 0.8B, a small language model for Brazilian contexts obtained through continued pretraining and instruction tuning of Qwen3.5 0.8B Base. Its recipe combines a configured 50-million-token Aurora-PT adaptation stage with one billion serialized instruction tokens, ba…

- **[RubricRobustness: Evaluating the Sensitivity of Rubrics-Based Benchmarks to Simple Perturbations](https://arxiv.org/abs/2612.05184v1)**
  - *Manasi Sharma, Brad Kenstler, Bing Liu*
  - `2026-12-03`
  - The advancement of Large Language Models (LLMs) into higher-level reasoning domains has rendered traditional heuristic evaluators insufficient for long-form open-ended responses, precipitating the widespread adoption of rubric-based benchmarks. While these frameworks utilize expe…

- **[Learning to Learn Experiential Knowledge](https://arxiv.org/abs/2612.06319v1)**
  - *Tong Chen, Teng Xiao, Mohan Cao et al.*
  - `2026-12-03`
  - Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectories into reusable knowledge in free-form text that improves performance on later tasks. Although memory…

- **[CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory](https://arxiv.org/abs/2612.05197v1)**
  - *Mingchen Gao, Tianyou Bai, Zixiang Zhang et al.*
  - `2026-12-03`
  - Floorplan design involves repeated discussions between users and designers as they clarify requirements and revise layouts together. We refer to this process as interactive floorplan co-design. Each revision must satisfy the latest request, preserve compatible earlier requirement…

- **[Beyond Artifact Fidelity: Measuring Epistemic Drift in LLM-Assisted Digital Forensics](https://arxiv.org/abs/2612.04853v1)**
  - *Damodar Dhital, Himal Aryal, Abishek Pokhrel et al.*
  - `2026-12-03`
  - Large language models (LLMs) can reproduce digital-forensic artifacts while generating conclusions that exceed their evidentiary support. We characterize such changes in evidentiary status as \emph{epistemic drift}, including turning a planned action into a completed action, an u…

- **[xInfer: Elastic Parallelism and Load Balancing for Long-Tail Offline LLM Inference](https://arxiv.org/abs/2612.05145v1)**
  - *Ao Sun, Yinghao Chen, Shiju Wang et al.*
  - `2026-12-03`
  - Offline LLM inference issues a fixed batch of requests at once and optimizes whole-batch completion time rather than the latency of any single request. It underpins many LLM applications, e.g., data curation, model evaluation, and reinforcement-learning rollout. Their highly skew…

- **[Human-Agent Forensics and Recovery of an Extreme-Scale Climate Dataset](https://arxiv.org/abs/2612.04729v1)**
  - *Valentine G. Anantharaj, Isabella Maria Dulá Razzolini*
  - `2026-12-02`
  - The Oak Ridge Leadership Computing Facility (OLCF) holds the 968 TB archive of the ECMWF IFS Experimental Nature Run at 1 km (XNR1K), of which about 135 TB are the atmospheric winds on 137 model levels at 1.4 km grid spacing. We found that the archived model-level winds are corru…

- **[Intelligence as a Resource](https://arxiv.org/abs/2612.04545v1)**
  - *Sebastien Krier*
  - `2026-12-02`
  - Much research and discourse norms on AI safety, economics, and governance remain heavily influenced by concepts and vocabulary developed over recent decades. Yet this dominant ontology occasionally primes researchers to analogize AI systems as creature or alien-like minds, or alt…

- **[SpatialDarwin: Harness Evolution for Spatial Reasoning](https://arxiv.org/abs/2612.04338v1)**
  - *Shwetha Ram, Fabian Caba Heilbron, Pankaj Nathani*
  - `2026-12-02`
  - Spatial reasoning remains challenging for frontier vision-language models (VLMs). Recent hand-designed harnesses substantially improve spatial reasoning, suggesting that much of the gap is procedural, not perceptual: the model often sees the right evidence but combines it wrongly…

- **[Generalist Terminal-Use Agents for Event Extraction in Aviation Accident Investigations](https://arxiv.org/abs/2612.04222v1)**
  - *Jaya Adithya Pavuluri, Ming Shen, Ben Zhou*
  - `2026-12-02`
  - Generalist terminal-use agents can operate over heterogeneous aviation investigation evidence, but converting that evidence into standardized safety codes remains difficult. We evaluate two model backbones across three harnesses on 134 NTSB cases, requiring agents to produce occu…

- **[CareHarness: A Biopsychosocial Clinical Reasoning Harness for Longitudinal Healthcare Agents](https://arxiv.org/abs/2612.03330v1)**
  - *Rui Sheng, Yangliduo Lai, Yanjie Zhang et al.*
  - `2026-12-02`
  - Personal healthcare agents aim to support the same individual across repeated interactions, making the ability to analyze longitudinal health records central to reliable assistance. Although agent harnesses have improved how models use external information and tools in multiple s…

- **[The Agent Amendments: Repairing exams for trustworthy evaluation](https://arxiv.org/abs/2612.04609v1)**
  - *Matthew Hull, Alex Greenhalgh, Jonathan Bodea et al.*
  - `2026-12-02`
  - Rapid LLM releases have created an urgent need for specialized benchmarks to outpace model capabilities that have saturated older tests. To meet this need, recent benchmarks such as Agents' Last Exam (ALE) test multi-step reasoning, agentic tool use, long-context windows, and rea…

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

- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442v1)**
  - *Zezi Zeng, Yuke Zhao, Muzhao Tian et al.*
  - `2026-12-01`
  - The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf -- prompts prescribe how to appro…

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

- **[Harness or Fine-Tuning? Execution-Verified Agents for Qiskit-to-CUDA-Q Porting](https://arxiv.org/abs/2612.04403v1)**
  - *Ana Paula Appel*
  - `2026-12-01`
  - A previous study found that fine-tuning a small open model for Qiskit-to-CUDA-Q translation ties a 4-shot prompt and that no model translated any of 27 real QED-C kernels. We ask whether an agent harness -- a loop in which the model runs code and checks its result -- is an altern…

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


## Finance  (188)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…


### NeurIPS

- **[Multi-Identity Transaction Graph Pretraining for Fraud Detection](https://openreview.net/forum?id=1edqcNjZ3J)**
  - **NeurIPS 2026** · OpenReview · `2026-09-07`
  - Real-world payment risk modeling is constrained by scarce fraud labels and fragmented behavioral context across multiple payment identities. A physical transaction may appear simultaneously in multiple behavioral histories defined by different identities, while each identity indu…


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

- **[MCP-SafetyBench: A Benchmark for Safety Evaluation of Large Language Models with Real-World MCP Servers](https://arxiv.org/abs/2512.15163)**
  - *Xuan Zong, Zhiqi Shen, Lei Wang et al.*
  - **ICLR 2025** · `2025-12-17`
  - Large language models (LLMs) are evolving into agentic systems that reason, plan, and operate external tools. The Model Context Protocol (MCP) is a key enabler of this transition, offering a standardized interface for connecting LLMs with heterogeneous tools and services. Yet MCP…


### ACL

- **[Financial News and Next-Day Equity Returns: A Controlled Study of Text Representations, Automatic News Selection, and LLM Forecasts](https://arxiv.org/abs/2612.03979v1)**
  - *Oleg Kharitonov, Aleksandr Algazinov*
  - **ACL** · `2026-12-02`
  - We develop and evaluate an end-to-end pipeline for measuring the contribution of financial news to next-day equity forecasts. Using 86,048 article-stock observations for 43 US companies, we compare four text representations under a common chronological protocol. We also build an…

- **[Text2World: Benchmarking Large Language Models for Symbolic World Model Generation](https://arxiv.org/abs/2502.13092)**
  - *Meng-Kang Hu, Tian-Xing Chen, Yu-De Zou et al.*
  - **ACL 2025** · `2025-02-18`
  - Recently, there has been growing interest in leveraging large language models (LLMs) to generate symbolic world models from textual descriptions. Although LLMs have been extensively explored in the context of world modeling, prior studies encountered several challenges, including…

- **[A3: Android Agent Arena for Mobile GUI Agents with Essential-State Procedural Evaluation](https://arxiv.org/abs/2501.01149)**
  - *Yuxiang Chai, Shun-Ye Tang, Han Xiao et al.*
  - **ACL 2025** · `2025-01-02`
  - The advancement of Large Language Models (LLMs) and Multimodal Large Language Models (MLLMs) has catalyzed the development of mobile graphic user interface (GUI) AI agents, which is designed to autonomously perform tasks on mobile devices. However, a significant gap persists in m…


### EMNLP

- **[MobileGym: A Verifiable and Highly Parallel Simulation Platform for Mobile GUI Agent Research](https://arxiv.org/abs/2605.26114)**
  - *Di Wu, Ruitao Hao, Hai-Yang Wang et al.*
  - **EMNLP 2026** · `2026-05-25`
  - We present MobileGym, a browser-hosted, lightweight, fully controllable environment for everyday mobile use, targeting interaction fidelity without replicating proprietary backends. It enables two capabilities previously out of reach for everyday apps: verifiable outcome signals…

- **[FinMTEB: Finance Massive Text Embedding Benchmark](https://arxiv.org/abs/2502.10990)**
  - *Yixuan Tang, Yi Yang*
  - **EMNLP 2025** · `2025-02-16`
  - Embedding models play a crucial role in representing and retrieving information across various NLP applications. Recent advances in large language models (LLMs) have further enhanced the performance of embedding models. While these models are often benchmarked on general-purpose…


### Other / arXiv

- **[PixelProof: Visual Question Generation through Forward-Inverse Agreement](https://arxiv.org/abs/2612.04657)**
  - *Mohammad Reza Taesiri, Brandon Collins, Logan Bolton et al.*
  - 🤗 Featured · `2026-12-02`
  - From pre-training on human-written tokens to reinforcement learning on verifiable rewards (RLVR), obtaining cheaply verifiable data is the fuel for current large language models. RLVR often works in mathematics and similar domains because the labels are verifiable by construction…

- **[DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://arxiv.org/abs/2612.02821)**
  - *Zijian Chen, Gonçalo Faria, Jingming Zhuo et al.*
  - 🤗 Featured · `2026-12-01`
  - Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environm…

- **[Curriculum Learning-Based Agent for Approximate Quantum State Preparation](https://arxiv.org/abs/2612.05973v1)**
  - *Marco Mordacci, Michele Amoretti*
  - `2026-12-03`
  - In this work, a quantum architecture search framework for approximate quantum state preparation (QSP) is proposed. QSP is a challenging task, since the search space grows exponentially with the number of qubits, making the identification of the optimal circuit non-trivial. To add…

- **[Large Language Models for Computational Social Science](https://arxiv.org/abs/2612.05848v1)**
  - *Fengli Xu, Chenyang Shao, Lin Chen et al.*
  - `2026-12-03`
  - Large language models (LLMs) are transforming computational social science. This review examines how LLMs now serve four distinct research roles: subjects that simulate human behaviour, assistants that automate analysis, collaborators that generate hypotheses, and evaluators that…

- **[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657v1)**
  - *Melissa Z. Pan, Shuo Yang, Negar Arabzadeh et al.*
  - `2026-12-03`
  - Every coding agent runs a model inside a $\mathit{harness}$, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the first systematic study of how production coding-agent harnesses and their individual components affect c…

- **[Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement](https://arxiv.org/abs/2612.05648v1)**
  - *Sida He, Lingxi Xie, Yunning Cao et al.*
  - `2026-12-03`
  - Improving a robot harness requires understanding not just whether an execution failed, but exactly what happened and why. We introduce a four-stage trajectory diagnosis workflow that (1) describes the full execution chronologically, (2) organizes physical events alongside task pr…

- **[PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI](https://arxiv.org/abs/2612.05593v1)**
  - *Max de Leeuw, Cristoffer Leite, Indika Kumara*
  - `2026-12-03`
  - Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retrieve information and executing tasks to achieve user-defined goals. While bringing unprecedented automation, they also introduce ne…

- **[SpikeRSI: Recursive Self-Improvement for Spiking Neural Network Design](https://arxiv.org/abs/2612.05516v1)**
  - *Wangcheng Tao, Zhanglu Yan, Kaiwen Tang et al.*
  - `2026-12-03`
  - In recursive self-improvement (RSI), AI systems design better AI systems and improve how they design them. Spiking neural networks (SNNs) are ideal targets for RSI, because they respond quickly, serve diverse scenarios, offer a large design space, and train at low cost. Architect…

- **[Generation of Cryptography Algorithms Using AI Agents](https://arxiv.org/abs/2612.05468v1)**
  - *Ashish Kundu, Ramana Kompella*
  - `2026-12-03`
  - Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \emph{generative cryptography}: the automatic, or semi-automati…

- **[KACoBench: Kernel-Algorithm Co-Optimization for Neural Network Inference](https://arxiv.org/abs/2612.05286v1)**
  - *Heshen Zhan, Ziwei Zhu, Jiahao Li et al.*
  - `2026-12-03`
  - Neural network inference can be accelerated through kernel--algorithm co-optimization. Algorithms determine what to compute, while kernel implementations determine how efficiently the computation runs. Evaluating LLM agents on this task requires specifying what they can optimize,…

- **[PandaProbe: Agents That Learn from Mistakes by Revising Their Own Rules](https://arxiv.org/abs/2612.05227v1)**
  - *Sina Tayebati*
  - `2026-12-03`
  - As frontier models grow more capable, AI agents carry out longer workflows, use a wider range of tools, and read or modify critical data. In settings such as health care, defense, and finance, a single wrong action can be costly, and interactions across steps can produce failures…

- **[When the Price Matches but the Order Changes: How Purchase Agents Use Buyer Approval](https://arxiv.org/abs/2612.05226v1)**
  - *Shengwei You, Aditya Joshi, Andrey Kuehlkamp et al.*
  - `2026-12-03`
  - We study a checkout interface that lets a purchase assistant retrieve buyer approval before requesting payment. For synthetic checkouts, we log retrieval before a fixed-rule guard permits or blocks payment. Two equally likely buyer histories can share an abbreviated display yet r…

- **[MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures](https://arxiv.org/abs/2612.05121v1)**
  - *Xiaohan Yu, Liyan Liu, Xiangnan Chen et al.*
  - `2026-12-03`
  - Multimodal deep research agents extend internal knowledge with diverse external information sources. Their effectiveness depends on three core capabilities: visual grounding, cross-modal evidence seeking, and evidence organization and presentation. These capabilities underpin a b…

- **[PsyCogSim: Creating and Evaluating Psychiatry Interview Transcript Generation using Cognitive Model based Synthetic Patient Simulation](https://arxiv.org/abs/2612.04775v1)**
  - *Akshaj Sachdeva, Jeffrey LeDue, Federico Bolanos et al.*
  - `2026-12-03`
  - Large Language Model (LLM) based simulated patients can scale psychiatric interview research and training, but many lack stable psychological mechanisms across turns. We present PsyCogSim, a multi-agent synthetic psychiatric interview system that uses a cognitive behavioral thera…

- **[E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries](https://arxiv.org/abs/2612.05645v1)**
  - *Haoyue Zhang, Zeyu Liu, Jinghe Zhao et al.*
  - `2026-12-03`
  - Memory-augmented LLM agents leverage historical experiences and contextual knowledge to support robust long-horizon reasoning and interactions. However, existing RL-based memory agents face critical bottlenecks: memory construction often operates on pre-defined structures and iso…

- **[Beyond Artifact Fidelity: Measuring Epistemic Drift in LLM-Assisted Digital Forensics](https://arxiv.org/abs/2612.04853v1)**
  - *Damodar Dhital, Himal Aryal, Abishek Pokhrel et al.*
  - `2026-12-03`
  - Large language models (LLMs) can reproduce digital-forensic artifacts while generating conclusions that exceed their evidentiary support. We characterize such changes in evidentiary status as \emph{epistemic drift}, including turning a planned action into a completed action, an u…

- **[HyFi-Flow: Dependency-Preserving Latent Generation for Hybrid Financial Data Synthesis](https://arxiv.org/abs/2612.05829v1)**
  - *Yayun Xu, Yongqing Zheng, Chunyan Miao et al.*
  - `2026-12-03`
  - Modeling personal financial risk often relies on both customer profile and temporal financial records, which together constitute hybrid financial data. Though highly valuable, access to such data is often restricted by privacy regulations and institutional data silos, creating a…

- **[Breaking the Rubric Ceiling: BiLevel Solution-Rubric Co-Evolution for Non-Verifiable Tasks](https://arxiv.org/abs/2612.05418v1)**
  - *Jingcheng Liang, Seungyeon Jwa, Zhecheng Sheng et al.*
  - `2026-12-03`
  - LLM-driven evolutionary search has achieved substantial progress on open-ended tasks with computable objectives. For non-verifiable open-ended tasks, however, solution quality cannot be measured directly, motivating the use of natural-language rubrics for evaluation. Defining an…

- **[UADT: Uplift-Aware Decision Transformer for Budget-Constrained Sequential Marketing Incentive Allocation](https://arxiv.org/abs/2612.05359v1)**
  - *Zixing Shi, Yilei Zhao, Hua Wei et al.*
  - `2026-12-03`
  - Budget-constrained marketing incentive allocation on financial platforms requires repeated decisions under limited resources while accurately distinguishing users' inherent value from intervention-induced incremental gains. Existing causal marketing methods typically treat each m…

- **[Mean-Reverting Neural Controlled Stochastic Differential Equations for Financial Volatility Forecasting](https://arxiv.org/abs/2612.05357v1)**
  - *Sayan Dhan, Aryan Bhambu, Selvaraju Natarajan*
  - `2026-12-03`
  - Financial volatility forecasting remains challenging due to volatility persistence, nonstationarity, and abrupt market fluctuations. Existing structured neural stochastic differential equations (SDEs) incorporate observations through learned transformations rather than directly u…

- **[Symbolic Knowledge Distillation for Auditable Credit Scoring at GXS Bank](https://arxiv.org/abs/2612.05081v1)**
  - *Yihang Zhang, Arif Nurhidayat, Tianhui Tan et al.*
  - `2026-12-03`
  - Financial institutions face a trade-off between predictive performance and transparency in credit scoring. Black-box models can learn complex patterns from diverse underwriting data, but banks also need scoring logic that can be inspected, reproduced, and integrated into existing…

- **[Financial Versus Industry Comparables: Evidence from Deep Learning and AI](https://arxiv.org/abs/2612.05014v1)**
  - *Jiannan Jiang, Travis L. Johnson, Donal O'Cofaigh*
  - `2026-12-03`
  - Identifying comparable firms for relative valuation using financial similarity rather than industry similarity increases out-of-sample $R^2$ for valuation multiples from below 33% to 69%. We devise a transformer-based deep learning model, Forma-Comps, and train it to predict simi…

- **[Trading Width for Depth: Exact and Approximate Serialization of Shallow Neural Networks into Deep Narrow Networks, with an Extension to Convolutional Architectures](https://arxiv.org/abs/2612.05557v1)**
  - *Julian Stier*
  - `2026-12-03`
  - We study how a trained shallow and wide neural network can be transformed into a deeper and narrower network that computes the same function, either exactly or up to a prescribed uniform error~$\varepsilon$. The construction partitions the $N$ hidden units of the shallow network…

- **[Similar yet Better Apart: Learning Routable and Specialized CLIP Experts for General Continual Learning](https://arxiv.org/abs/2612.05488v1)**
  - *Qi Cheng, Kanglei Zhou, Hongwei Yan et al.*
  - `2026-12-03`
  - Pretrained vision-language models have shown strong continual adaptation under well-defined task sessions, yet real-world data often arrive as evolving online streams. In general continual learning, blurry task boundaries and unavailable task identities make the organization and…

- **[Do Large Language Models Chase Trends? Evidence from Look-Ahead-Free Daily Forecasts of the Nasdaq-100](https://arxiv.org/abs/2612.04972v1)**
  - *Yujing Liu*
  - `2026-12-03`
  - Large language models (LLMs) are increasingly asked to read and forecast markets, but most evaluations score them on history the models may have memorized. We run a prospective test instead. Five LLMs, all released before the test period, forecast the Nasdaq-100 index every tradi…

- **[TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models](https://arxiv.org/abs/2612.04835v1)**
  - *Vaibhav Achar, Jathin Shettigar Nagabhushan, Abhishek Bhardwaj et al.*
  - `2026-12-03`
  - Time-series foundation models (TSFMs) report strong zero-shot forecasting performance, but where they store factual associations internally that drive a particular forecast, and whether the association can be corrected after a malicious attack are open questions. While these mode…

- **[The Consensus Trap: LLM-Driven Algorithmic Trading, Crowding, and Fragility in Digital Asset Markets](https://arxiv.org/abs/2612.05866v1)**
  - *Yiyao Yang*
  - `2026-12-03`
  - Institutional traders increasingly deploy foundation large language models (LLMs) to parse real-time news and execute low-latency algorithmic strategies, yet shared model architectures risk synchronizing order flows across the market. Exploiting the public launch of GPT4 as an ex…

- **[From Static Portfolios to Online Switching: Robust MaxSAT Stochastic Local Search with Trajectory-Aware Selection](https://arxiv.org/abs/2612.05946v1)**
  - *Furong Ye, Jianqiang Wang, Chuan Luo et al.*
  - `2026-12-03`
  - Stochastic Local Search (SLS) solvers are among the most popular and effective approaches for MaxSAT. However, their performance can vary substantially across problem instances or throughout an entire search process, such that it is challenging to obtain a single solver to achiev…

- **[Agentic Aerospace Engineering Design Case Study Using GenAI Workbench](https://arxiv.org/abs/2612.04639v1)**
  - *H. Sinan Bank, Daniel R. Herber*
  - `2026-12-02`
  - Large language model (LLM) agents that revise engineering designs are evaluated against simulators, yet scores rarely state the task demand measured or the budget spent. This paper presents the GenAI Workbench (GAIW), in which planner, generator, critic, and runner roles carry ou…

- **[TagOut: Safely Restricting Agent Tools Without Over-Refusal or False Promises](https://arxiv.org/abs/2612.04470v1)**
  - *Sudhanshu Jaiswal*
  - `2026-12-02`
  - AI agents often run in restricted sessions where some tools must stay off, like a temporary chat without memory or a read-only mode. Banning an attached tool in the prompt often causes models to refuse harmless requests or call it anyway. Silently hiding the tool leaves the model…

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

- **[SKILLTIDE: Managing the Tencent Machine Learning Platform Agent with Evolving Skills](https://arxiv.org/abs/2612.04441v1)**
  - *Xiaokai Zhou, Qihang He, Keyao Ding et al.*
  - `2026-12-02`
  - At Tencent, a large language model (LLM) agent automates training, evaluation, and deployment workflows on an enterprise machine learning (ML) platform. Its skills encode reusable task procedures, which must continually adapt to evolving tools, resources, and user requirements in…

- **[RACE: Rule-evolving Agentic Context Engineering](https://arxiv.org/abs/2612.03366v1)**
  - *Zihao Chen, Xiangyue Zhao, Peilin Zhao*
  - `2026-12-02`
  - Large language model agents can solve increasingly complex tool-using tasks, yet adapting them to specialized domains remains difficult when model weights are fixed and task-specific supervision is limited. Recent context optimization methods improve agents by updating external p…

- **[Thinking Needs Forgetting: A Quantum Language Model Cannot Afford To](https://arxiv.org/abs/2612.03170v1)**
  - *Zijian Zhang, Varinia Bernales, Alán Aspuru-Guzik*
  - `2026-12-02`
  - Everett's many-worlds interpretation describes observers with definite measurement records within a globally coherent quantum state. Wigner's friend asks what it would take for an outside observer to reveal interference between such branches. We make the question concrete by taki…

- **[Reinforcement Learning of Active Weights for Portfolio Optimization](https://arxiv.org/abs/2612.04137v1)**
  - *Joshua Rosaler, Keiko Kimura, Hanyi Chen et al.*
  - `2026-12-02`
  - While most work on reinforcement learning for portfolio optimization assumes an action space of next-timestep portfolio weights, this study explores a novel approach in which the action space consists of recommended active weights with respect to a given benchmark. By asking the…

- **[Agent Workflows: Architecture, Frameworks, and Optimization](https://arxiv.org/abs/2612.03811v1)**
  - *Yuyang Cheng, Yijin Wang, Changwei Peng et al.*
  - `2026-12-02`
  - As large language model agents tackle increasingly complex tasks, reliable execution depends on workflow design. This survey examines predefined and adaptive workflows involving one or more agents. A layered analytical model distinguishes agent execution, workflow orchestration,…

- **[Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts](https://arxiv.org/abs/2612.03504v1)**
  - *Xuanwei Hu, Ziyin Qiu, Hanjun Wang et al.*
  - `2026-12-02`
  - Solving complex tasks with multiple agents requires orchestration that explicitly specifies how agents interact and can be revised in response to execution feedback. Predefined workflows organize agent collaboration through explicit but fixed coordination rules, while runtime del…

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

- **[TRACE: An Auditable LLM-Guided Composition Design System for Ultrahigh-Temperature Alloys](https://arxiv.org/abs/2612.04440v1)**
  - *Xinyu Yan, Mohan Liu, Kyosuke Yoshimi*
  - `2026-12-02`
  - Composition design for ultrahigh-temperature alloys still relies largely on trial and error within vast composition spaces. Differences in test conditions, material states, and characterization methods across studies hinder the translation of published findings into practical des…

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

- **[Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context](https://arxiv.org/abs/2612.02844v1)**
  - *Roya Pakzad, Daniel Nissani, Lauren Mushro et al.*
  - `2026-12-01`
  - LLMs are regularly evaluated on static benchmarks or within evaluation harnesses that give them agentic capabilities. However, these evaluation methodologies try to be as context agnostic as possible. Due to this, the results of those benchmarks do not necessarily transfer over t…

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

- **[PARSEC: An Agentic Harness for Air Traffic Control](https://arxiv.org/abs/2612.00879v1)**
  - *Arsyi Aziz, Seokbin Yoon, Alex Zongo et al.*
  - `2026-12-01`
  - We envision automated air traffic control as a system of complementary components that together enable aircraft to safely navigate and coordinate through shared airspace. In this submission to the 2026 BlueSky Gym competition, we present a preliminary design for such a system and…

- **[Complexity as Change Cost: A Unified Software Complexity Model and the Solvability Boundary of AI Coding Agents](https://arxiv.org/abs/2612.00752v1)**
  - *Yun Wang*
  - `2026-12-01`
  - Software complexity research speaks four incommensurable languages: complexity of code, of problem and state space (Brooks, Moseley and Marks), of working memory (Sweller, Ousterhout), or of the dependency graph. Practice picked the most computable, which fails where gates need i…

- **[New Product Forecasting in CPG & Retail](https://arxiv.org/abs/2612.00936v1)**
  - *Ankur Verma, Ankit Raj*
  - `2026-12-01`
  - New products have no past, yet planners must commit stock before their first season. Our system routes every item by lifestage and gives it a credible history. Items with no sales borrow a frequency-aware 90-day history from lifestage cohorts (first 60 days, first 90 days, existi…

- **[A Language for Composing Multi-Agent Protocols](https://arxiv.org/abs/2612.00741v1)**
  - *Hugo O'Connor*
  - `2026-12-01`
  - CBCL (from "The Common Business Communication Language" (McCarthy 1982)) is a language for agents to define, teach, and create distributed stateful objects at runtime within open, adversarial networks, without the requirement of a central authority or agreement upon the global or…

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

- **[Augmenting LSTM performance on financial time series forecasting via architecture search](https://arxiv.org/abs/2612.01811v2)**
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


---
*Generated 2026-12-04 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
