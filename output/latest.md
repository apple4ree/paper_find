# Daily Paper Digest — 2026-12-09 (Wednesday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**400 unique papers** (512 topic-entries — cross-topic papers counted once per category)

---

## Agent  (252)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…


### NeurIPS

- **[Locomo-Plus: Beyond-Factual Cognitive Memory Evaluation Framework for LLM Agents](https://openreview.net/forum?id=QGJrLaES6h)**
  - *{'fullname': 'Yifei Li', 'username': ''}, {'fullname': 'Weidong Guo', 'username': ''}, {'fullname': 'Lingling Zhang', 'username': ''} et al.*
  - **NeurIPS 2026** · OpenReview · `2026-01-01`
  - Long-term conversational memory is a core capability for LLM-baseddialogue systems, yet existing benchmarks and evaluation protocolsprimarily focus on surface-level factual recall.In realistic interactions, appropriate responses often depend onimplicit constraints such as user st…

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


### ICLR

- **[HER-Bench: Can Agents Build and Evolve a Research Agent Harness?](https://arxiv.org/abs/2612.09903v1)**
  - *Haolun Li, Peixuan Han, Jiaxuan You*
  - **ICLR** · `2026-12-06`
  - We introduce HER-Bench (Harness Evolution for Research), a benchmark evaluating the ability of LLM agents to build and evolve the harness that drives another LLM agent through research tasks. A builder, i.e., an LLM working inside an agent harness, writes an executor harness from…

- **[M2-Miner: Multi-Agent Enhanced MCTS for Mobile GUI Agent Data Mining](https://arxiv.org/abs/2602.05429)**
  - *Rui Lv, Juncheng Mo, Tian-Yi Chu et al.*
  - **ICLR 2026** · `2026-02-05`
  - Graphical User Interface (GUI) agent is pivotal to advancing intelligent human-computer interaction paradigms. Constructing powerful GUI agents necessitates the large-scale annotation of high-quality user-behavior trajectory data (i.e., intent-trajectory pairs) for training. Howe…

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


### KDD

- **[Passing the Turing Test on Screen: A Benchmark for Mobile GUI Agent Humanization](https://doi.org/10.1145/3770855.3817471)**
  - *Jiachen Zhu, Ling-Yu Yang, Shan Rong et al.*
  - **KDD 2026** · `2026-08-08`
  - The rise of autonomous GUI agents has triggered adversarial countermeasures from digital platforms, yet existing research prioritizes utility and robustness over the critical dimension of anti-detection. We argue that for agents to survive in human-centric ecosystems, they must e…

- **[GUI-Robust: A Comprehensive Dataset for Testing GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2506.14477)**
  - *Jingqin Yang, Zhi-Gang Song, Jia-Wei Chen et al.*
  - **KDD 2025** · `2025-06-17`
  - The development of high-quality datasets is crucial for benchmarking and advancing research in Graphical User Interface (GUI) agents. Despite their importance, existing datasets are often constructed under idealized conditions, overlooking the diverse anomalies frequently encount…


### ACL

- **[Ermis Voice: Listening and Turn-Boundary Control for CPU-Based Telephone Voice Agents](https://arxiv.org/abs/2612.12906v1)**
  - *Lucas Rafael Stefanel Gris, Frederico Santos De Oliveira, Daniel Casanova et al.*
  - **ACL** · `2026-12-08`
  - Running telephone voice agents on commodity CPUs requires resolving most turns locally without a cloud LLM. Because Ermis Voice handles 99.3% of caller turns in its local voice and decision layers -- cutting voice-layer compute cost to US$ 0.0002-0.0014/min on 16-vCPU AMD EPYC Tu…

- **[MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding](https://arxiv.org/abs/2612.11687v1)**
  - *Amir Aghdam, Shawn Bonk, Mahdi Alizadeh*
  - **ACL** · `2026-12-07`
  - Procedure coding turns each operative note into Current Procedural Terminology (CPT) codes that determine reimbursement and compliance, so every code must follow from documented facts and obey interacting billing rules that change every year. We present MedNav, which grounds larg…

- **[Distributed Natural Policy Gradient Primal-Dual Methods for Constrained Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.10422v1)**
  - *Chenhua Fan, Xuanyu Cao, Honghao Wei*
  - **ACL** · `2026-12-07`
  - Multi-agent systems arise in many real-world applications, including connected vehicles, robot teams, and wireless networks. Distributed reinforcement learning enables agents in these systems to learn coordinated policies using local observations and communication with their neig…

- **[Playground Platform: Exploring Verification Stacks for Agentic Science in the Wild](https://arxiv.org/abs/2612.10165v1)**
  - *Shigang Ou, Mingjun Xu, Linfeng Zhang et al.*
  - **ACL** · `2026-12-07`
  - Building systems that can carry out scientific research is a central goal of AI. While frontier agents are approaching saturation on many benchmarks, scientific workflows often require open access to tools, data, compute, and human collaboration before expensive verification, mak…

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
  - GUI agents predict click coordinates as digit-token sequences, while click correctness depends on whether the resulting coordinates fall within the target bounding box. This creates place-value asymmetry: uncertainty in higher-place digits often has a greater effect on click corr…

- **[AgentCompass: A Unified Evaluation Infrastructure for Agent Capabilities](https://arxiv.org/abs/2607.13705)**
  - *Kai Chen, Zichen Ding, Jia-Ye Ge et al.*
  - **EMNLP 2026** · `2026-07-15`
  - As Large Language Models (LLMs) evolve into autonomous agents, the need for unified evaluation infrastructure becomes critical. However, current evaluation pipelines remain highly fragmented and tightly coupled, hindering reproducibility and causing redundant engineering. To addr…

- **[The Interplay of Harness Design and Post-Training in LLM Agents](https://arxiv.org/abs/2606.25447)**
  - *Kyungmin Kim, Youngbin Choi, Seoyeon Lee et al.*
  - **EMNLP 2026** · `2026-06-24`
  - Tool-integrated LLM agents are often wrapped within a harness: the scaffolding that determines which tools are exposed, how they are described, and what auxiliary information accompanies each per-step observation. While agents are routinely post-trained, this scaffolding is typic…

- **[SkillHone: A Harness for Continual Agent Skill Evolution Through Persistent Decision History](https://arxiv.org/abs/2606.08671)**
  - *Zhiwei Li, Yong Hu*
  - **EMNLP 2026** · `2026-06-07`
  - Agent skills extend language-model agents with task-specific procedures, scripts, and references, but the tasks and environments they target continually change. Existing methods improve skills in bounded runs and retain only the final artifact, discarding the decision history tha…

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

- **[Your Harness is Not Secure: Benchmarking Real-world Threat of Command Line Interface Agent](https://arxiv.org/abs/2510.06607)**
  - *Weidi Luo, Qiming Zhang, Tianyu Lu et al.*
  - **EMNLP 2025** · `2025-10-08`
  - Command-line interface (CLI) agents powered by large language models (LLMs) can interpret natural-language requests, plan multi-step tasks, execute shell commands, and modify files and system state. As these agents are increasingly used for operating-system (OS) workflows, it is…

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

- **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838)**
  - *Xinyu Ye, Kaiwen Xiong, Haoqin Tu et al.*
  - 🤗 Featured · `2026-12-08`
  - Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observ…

- **[OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](https://arxiv.org/abs/2612.13675)**
  - *Yaoyin Zhang, Chongjun Tu, Zhibo Wang et al.*
  - 🤗 Featured · `2026-12-08`

- **[AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://arxiv.org/abs/2612.13684)**
  - *Jiaqi Li, Yutong Bian, Yanglin Zhang et al.*
  - 🤗 Featured · `2026-12-08`
  - We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direc…

- **[Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving](https://arxiv.org/abs/2612.12957)**
  - *Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk et al.*
  - 🤗 Featured · `2026-12-08`
  - Quantization reduces the memory, bandwidth, and compute requirements of LLM inference, but its end-to-end benefits are highly deployment-dependent. Typically, human experts propose a single quantization method and attempt to demonstrate its superiority across all model-hardware c…

- **[FireAnt: Frugal Inference and Resource-Efficient Agent for On-device Phone Control](https://arxiv.org/abs/2612.06285)**
  - *Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps et al.*
  - 🤗 Featured · `2026-12-07`

- **[StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation](https://arxiv.org/abs/2612.11333)**
  - *Hongbo Liu, Peixian Chen, Kai Zou et al.*
  - 🤗 Featured · `2026-12-07`

- **[VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments](https://arxiv.org/abs/2612.11416)**
  - *Tiancheng Zhao, Peng Liu, Yibo Ma et al.*
  - 🤗 Featured · `2026-12-07`
  - Multimodal agents operating in digital and physical environments must repeatedly choose among alternatives grounded in the current observation, from interface elements on a screen to feasible robot trajectories. We introduce VLX-Decide, a System 1 decision model that maps an inst…

- **[AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents](https://arxiv.org/abs/2612.10395)**
  - *Jianbiao He, Dawei Wang, Ruofeng Yang et al.*
  - 🤗 Featured · `2026-12-07`

- **[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657)**
  - *Melissa Z. Pan, Shuo Yang, Negar Arabzadeh et al.*
  - 🤗 Featured · `2026-12-03`

- **[TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images](https://arxiv.org/abs/2612.13699)**
  - *Xiaoyu Liu, Yongdong Luo, Yuhao Chen et al.*
  - 🤗 · `2026-12-08`

- **[AI4Sci-Bench: End-To-End Science Tasks for AI Agents](https://arxiv.org/abs/2612.13502)**
  - *Guangze Luo, Weijun Luo, Ying Wang et al.*
  - 🤗 · `2026-12-08`

- **[Evidence-State-Guided LLM Agent for Planetary Gear Fault Diagnosis](https://arxiv.org/abs/2612.13230)**
  - *Shunan Luo, Wanqiang Liu, Yinbo Wang et al.*
  - 🤗 · `2026-12-08`

- **[vEM-Bench: An End-to-End Agent Benchmark for Cellular Ultrastructure Analysis from Voxels to Conclusions](https://arxiv.org/abs/2612.12808)**
  - *Jinyue Guo, Yanchao Zhang, Hao Zhai et al.*
  - 🤗 · `2026-12-08`

- **[MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory](https://arxiv.org/abs/2612.12621)**
  - *Jianhao Chen, Shiqin Wang, Haoyang Chen et al.*
  - 🤗 · `2026-12-08`

- **[Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing for AI Agents](https://arxiv.org/abs/2612.12523)**
  - *Hemanth HM*
  - 🤗 · `2026-12-08`

- **[Recoverable Context Compression for Long-Horizon LLM Agents](https://arxiv.org/abs/2612.12493)**
  - *Sungyeon Kim, Kevin Cheang, Murali Krishna Ramanathan et al.*
  - 🤗 · `2026-12-08`
  - Long-horizon LLM agents accumulate message histories that repeatedly exceed context windows. Compression-based methods manage this growth by shrinking the working context. These methods are fast and low-overhead, but the original messages are permanently lost. Memory-augmented me…

- **[SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents](https://arxiv.org/abs/2612.12436)**
  - *Qiang Yu, Chuanyi Liu*
  - 🤗 · `2026-12-08`
  - Indirect prompt injection (IPI) embeds malicious instructions in tool responses and induces large language model (LLM) agents to issue unauthorized tool calls. Existing defenses either leave a high attack success rate (ASR) or block most attacks at the cost of a marked drop in ta…

- **[Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue](https://arxiv.org/abs/2612.13673v1)**
  - *Laurentiu-Georgian Vasilescu, Ritvik Gupta, Pavlos Andreadis*
  - `2026-12-08`
  - AI systems increasingly act as social actors in people's decisions: they persuade, negotiate, and take actions on a person's behalf. Measuring how such a system bears on a decision is a precondition for studying whether it supports a person's agency or exploits them. Large langua…

- **[Reference-Free Skill-Based Self-Evolution for Professional Work](https://arxiv.org/abs/2612.13587v1)**
  - *Ziru Chen, Ramya Sree Boppana, Linfeng Song et al.*
  - `2026-12-08`
  - Skill-based self-evolution offers a promising way for agents to learn from their experience, but existing methods largely rely on external verifiers to identify successful and failed trajectories. This assumption breaks down for many real-world professional tasks, where success i…

- **[Training Language Models to Orchestrate Their Own Exploration](https://arxiv.org/abs/2612.13552v1)**
  - *Ian Wu, Yuxiao Qu, Amrith Setlur et al.*
  - `2026-12-08`
  - LLMs have become increasingly capable of solving difficult problems, with much of this progress driven by scaling test-time compute through chain-of-thought (CoT) reasoning. However, we find that as generated CoT grows longer, an increasing fraction of computation is spent develo…

- **[OfficeRL: Training Office-Editing Agents via Verified Task Synthesis](https://arxiv.org/abs/2612.13448v1)**
  - *Mingxuan Li, Jingbo Zhou, Le Zhang et al.*
  - `2026-12-08`
  - Large language model (LLM) agents show promise for improving productivity in knowledge work, where editing documents, spreadsheets, and presentations is a routine activity. Prior work has focused largely on application-specific tasks such as generating slides and performing sprea…

- **[AgentBlackBox: Learning Counterfactual World Models for Debugging and Repairing Language Agents](https://arxiv.org/abs/2612.13437v1)**
  - *Guoshenghui Zhao, Jinting Liu, Tan Yu et al.*
  - `2026-12-08`
  - Language agents often fail when intermediate errors derail execution. We introduce AgentBlackBox, which converts failed executions into replay-verified counterfactual supervision. It diagnoses failures, proposes executable repairs, and evaluates them through verified replay from…

- **[What Do Extra LLM Calls Buy? A Break-Even Analysis of Voting, Discussion, and Cascades in Financial Numerical QA](https://arxiv.org/abs/2612.13402v1)**
  - *Haoxuan Zhu, Guofeng He, Ruolin Peng et al.*
  - `2026-12-08`
  - Voting, multi-agent discussion, and cheap-first cascades trade API cost for accuracy in large language model (LLM) applications. Prior comparisons count calls or tokens, or price errors only for model and cascade choice, yet a deployment pays both for API calls and for fixing rem…

- **[Scaling Looped Language Models: Regularization and Efficiency in Depth](https://arxiv.org/abs/2612.13385v1)**
  - *Boyi Zeng, Jianyu Wei, Bo Yang et al.*
  - `2026-12-08`
  - Looped language models execute a block of layers more than once with shared weights, which adds computational depth without adding parameters. Controlled studies have so far stopped at tens of billions of parameters. We scale looping to a 700B-parameter mixture-of-experts (MoE) l…

- **[Ambient Scribing as a Contrast Agent for Clinical Documentation](https://arxiv.org/abs/2612.13360v1)**
  - *Naren Akash, Ratna Kumar Natta, Shriti Raj et al.*
  - `2026-12-08`
  - AI ambient scribes transcribe the conversation between physician and patient and generate a clinical note from it. Most studies of these systems come from the United States and Europe and focus on the generated note. We investigate how an ambient scribe becomes part of the clinic…

- **[EvoSkillQA: Failure-Driven, Regression-Gated Evolution of Web Question Answering Skill Libraries](https://arxiv.org/abs/2612.13341v1)**
  - *Wei Yuan, Luoxuan Weng, Qianghuai Jia et al.*
  - `2026-12-08`
  - Skill libraries let web question-answering agents reuse routing, retrieval, and answer behavior, but an accepted edit becomes shared state, risking historical regression and cross-skill interference. We therefore formulate persistent skill evolution as failure-to-change control:…

- **[Execution-Verified Multiagent Pipelines for Natural Language Visualization Code Generation](https://arxiv.org/abs/2612.13330v1)**
  - *Arian Yavari, Christian Gagné, Jiayi Hong*
  - `2026-12-08`
  - Natural language visualization (NL2Vis) systems increasingly answer a request by generating chart code, yet generated code does not always run, and code that runs can still draw the wrong chart. We present a multiagent NL2Vis framework that treats execution as a delivery contract…

- **[Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization](https://arxiv.org/abs/2612.13150v1)**
  - *Yicheng Tao, Jun Araki, Lukas Lange*
  - `2026-12-08`
  - Software issue localization is essential to bug repair, and coding agents are increasingly capable of performing it through iterative repository search and code inspection. Traditional code retrieval-augmented generation (RAG) must build an index for each repository and update it…

- **[OpticsLab: Can LLM Agents Run Laboratory Experiments?](https://arxiv.org/abs/2612.13082v1)**
  - *Hongjin Qian, Jingsong Gao, Lei Xiong et al.*
  - `2026-12-08`
  - Rapid advances in reasoning and agentic capabilities are pushing large language models (LLMs) across the frontiers of science, even prompting claims of AI-assisted solutions to Millennium Prize Problems such as Navier-Stokes and the Riemann Hypothesis. Yet in experimental science…

- **[ForeAct: Training Autoregressive LLM Agents to Look Ahead, Not by Searching](https://arxiv.org/abs/2612.12987v1)**
  - *Taoran Fu, Ziqian Wang, Shugong Xu*
  - `2026-12-08`
  - Autoregressive LLM agents decode one action at a time, yet their next-token objective never asks the representation to encode whether future actions remain feasible. The result is action myopia: agents walk into irreversible dead ends on tasks that demand lookahead. Diffusion lan…

- **[MariBench: Benchmarking LLM Agents for Maritime Operational Judgment over Raw AIS Data](https://arxiv.org/abs/2612.12986v1)**
  - *He Lu, Zhiren Gong, Fuyao Zhang et al.*
  - `2026-12-08`
  - Large language model agents are moving from conversation into operational monitoring, where their judgments trigger real actions. In maritime monitoring, operators make that judgment, screening the Automatic Identification System (AIS), the position stream that large vessels broa…

- **[HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control](https://arxiv.org/abs/2612.12582v1)**
  - *ZiYi Dong, Hao Li, Weijian Deng et al.*
  - `2026-12-08`
  - An LLM agent is shaped not only by its language model, but also by the harness that runs it: the control logic that decides what context the model sees, which proposed commands are executed, when to call the model again, and when to stop. These decisions are central to long-horiz…

- **[SELAS: Self-Evolving Legal Agent System](https://arxiv.org/abs/2612.12551v1)**
  - *Mengbing Wang, Lei Lu, Qihao Qin et al.*
  - `2026-12-08`
  - Legal agents with lawyer-authored skills, typically is static, requiring substantial manual effort to design and update, limiting their ability to adapt to new queries. To address this limitation, we propose SELAS (Self-Evolving Legal Agent System) that iteratively refine main ag…

- **[VideoFS: Agentic Long-Form Video Understanding via File-System Workspaces](https://arxiv.org/abs/2612.12509v1)**
  - *Zetong Zhao, Pengyu Wang, Benfeng Xu et al.*
  - `2026-12-08`
  - Long-form video understanding remains challenging for multimodal large language models. Videos often exceed practical context windows, while question-relevant evidence is sparse, temporally dispersed, and may depend on fine-grained visual details. We find that a file-system works…

- **[GuardMem: A Risk-Aware Gated Long-Term Memory System for IoT Edge Agents](https://arxiv.org/abs/2612.12439v1)**
  - *Pengfeng Song, Yanan Gao*
  - `2026-12-08`
  - Constrained by memory, Internet of Things (IoT) edge hubs and smart home gateways typically host a single 2B-4B small language model (SLM) process for both interactive queries and background memory maintenance. This setting faces three bottlenecks: compact models drop details and…

- **[Coding Agents (Don't) Adhere to Process Requirements](https://arxiv.org/abs/2612.12229v1)**
  - *Zipeng Ling, Dayi Lin, Prachi Patel et al.*
  - `2026-12-08`
  - Software development builds on shared processes that turn past experience into guidance for everyday work. For example, reproducing a bug before editing and checking it again after a repair helps developers establish what failed and whether their changes addressed it. As coding a…

- **[Distributed Control Barrier Functions with Feasibility-Preserving Adaptive Allocation](https://arxiv.org/abs/2612.13203v1)**
  - *Ming Li, Nicola De Carli, Dimos V. Dimarogonas*
  - `2026-12-08`
  - Distributed implementations of control barrier function (CBF)-based quadratic programs (QPs) for multi-agent systems allocate each coupling constraint among the agents involved. Every agent then enforces its own share through a local QP. Recent methods negotiate this allocation o…

- **[Encode Alone, Compose Together: Private Depth and the Composition Gap in Latent Multi-Agent Communication](https://arxiv.org/abs/2612.13022v1)**
  - *Luís Brito, Carlos Baquero*
  - `2026-12-08`
  - When language-model agents encode documents independently, a reader can retrieve every fact it needs and still combine those facts incorrectly. We study this failure by varying how many layers three workers compute on their own before a reader processes their documents jointly. O…

- **[Learning to Cooperate with Emergent Reputation and Consequence Reasoning](https://arxiv.org/abs/2612.12999v1)**
  - *Tianyu Ren, Xuan Yao, Yujie He et al.*
  - `2026-12-08`
  - Indirect reciprocity provides a theoretical foundation for cooperation, wherein individuals build reputations that shape future interactions. Recent work combines reinforcement learning with reputation systems to study cooperation dynamics, but assumes predetermined norms for ass…

- **[Distributed Local Guidance for High-Performance MAPF](https://arxiv.org/abs/2612.12689v1)**
  - *Haruki Watanabe, Keisuke Okumura*
  - `2026-12-08`
  - In both one-shot and lifelong multi-agent pathfinding (MAPF), leading methods for finding highly efficient solutions in densely populated environments include configuration-based algorithms derived from PIBT and enhanced with congestion-mitigation guidance. Among various forms of…

- **[LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring](https://arxiv.org/abs/2612.12681v1)**
  - *Baicheng Chen, Anirudh Satheesh, Lingzhi Yuan et al.*
  - `2026-12-08`
  - Latent communication lets language-model agents exchange continuous representations directly, but removes the textual handoffs inspected by conventional text-based monitors. We introduce LatentShield, which combines a two-scale communication architecture with safety monitoring at…

- **[Beyond Correctness: Learning from Evolving Analyses for Multi-Agent Failure Attribution](https://arxiv.org/abs/2612.12514v1)**
  - *Hongan Li, Guoqing Xia, Lipeng Ma et al.*
  - `2026-12-08`
  - In multi-agent systems using large language models (LLMs), errors can propagate between agents, making the responsible agent and decisive error step harder to identify. Existing approaches include direct LLM analysis and agentic investigation. Direct analysis may overlook executi…

- **[Witnessing Discrepant Multi-Agent Behavior in Wargaming Simulations](https://arxiv.org/abs/2612.12278v1)**
  - *Anastasia S. Georgiou, Zachary J. Grey, Dimitris G. Giovanis*
  - `2026-12-08`
  - In multi-agent settings such as wargaming, movement can provide clues about the hidden policies and tactical roles guiding a group's behavior. The challenge is to tell whether differences among the observed trajectories signal distinct behaviors or simply reflect natural variatio…

- **[Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning](https://arxiv.org/abs/2612.13060v1)**
  - *Bastien Dussard, Guillaume Sarthou*
  - `2026-12-08`
  - For autonomous robots to operate effectively in dynamic and social environments, they must possess an understanding of their physical capabilities and the objects they can interact with, to determine which action possibilities they afford (affordances). While ontologies provide a…

- **[ASGM: Agent System Gödel Machine](https://arxiv.org/abs/2612.12732v1)**
  - *Minxi Yan, Changzhi Liu, Yilun Liu et al.*
  - `2026-12-08`
  - Recursive self-improvement (RSI) enables agents to improve their own capabilities, yet how agents organize and collaborate in existing multi-agent systems (MAS) remains largely determined by external manual or query-specific designs. We introduce the Agent System Gödel Machine (A…

- **[MaxSail: Navigating the Sea of Web Information with Agentic Search](https://arxiv.org/abs/2612.12367v1)**
  - *Mone Marina, Yuepeng Sheng, Yibo Liu et al.*
  - `2026-12-08`
  - We present MaxSail, an agentic search system for sustained, evidence-grounded open-web research. MaxSail combines capability-oriented mid-training with post-training on challenging, verifiable tasks built through answer-first knowledge-graph construction and question auditing. Su…

- **[Inferential Theory of Learning as a Framework for Test-Time Computation in Foundation Models](https://arxiv.org/abs/2612.12325v1)**
  - *Mohit Prabhushankar, Ghassan AlRegib*
  - `2026-12-08`
  - Foundation models are billion-parameter neural networks that are trained under statistical learning principles to reason inductively regarding multifarious tasks at inference. However, foundation models are increasingly deployed in settings where the statistical principles that t…

- **[Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds](https://arxiv.org/abs/2612.13520v1)**
  - *Ali Saeizadeh, Pedram Johari, Tommaso Melodia*
  - `2026-12-08`
  - Artificial intelligence (AI) agents can write code and run engineering experiments; we propose a framework that trains them to carry lessons from past wireless experiments forward, so they improve on tasks they have not seen. Wireless network digital twins (DTs) give the agent a…

- **[Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation](https://arxiv.org/abs/2612.12633v1)**
  - *Huacong Xu, Guang Qi, Haobo Tan et al.*
  - `2026-12-08`
  - Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, we introduce a stateful agentic execution harness that coordinates geometric tools and a local vision-language-action (VLA) polic…

- **[Kinex: One Self-Improving Agent for Every Robot](https://arxiv.org/abs/2612.12448v1)**
  - *Chenxiao Gao, Rushi Qiang, Haitong Ma et al.*
  - `2026-12-08`
  - Coding agents now excel at software engineering, yet controlling physical robots remains difficult without a general embodied harness. Existing harnesses rely on rigid task-specific wrappers, suffer from timing mismatches between simulation and hardware, and expose static tools t…

- **[Noesis: Enterprise Knowledge Retrieval Without Confabulation -- Conversations, Cross-Domain Synthesis, and Numerical Reasoning at Any Model Scale](https://arxiv.org/abs/2612.13449v1)**
  - *Nicola Cogotti*
  - `2026-12-08`
  - We evaluate Noesis, a production deterministic-first retrieval system, on the four regimes where enterprise RAG actually runs: multi-turn conversations, cross-domain synthesis across separately maintained knowledge bases, numerical reasoning over financial documents, and grounded…

- **[SP-OPD: Safety-Preserving On-Policy Distillation via Gradient-Guided Token Masking](https://arxiv.org/abs/2612.12969v1)**
  - *Yichen Sun, Qirui Liu, Yan Wang et al.*
  - `2026-12-08`
  - On-policy distillation (OPD) has emerged as an effective paradigm for large language model fine-tuning, delivering substantial gains on Web-oriented tasks such as knowledge-intensive question answering and agentic Web interaction. However, we find that OPD can cause safety degrad…

- **[Adaptive Traffic Signal Control at the Pingit Intersection: A Comparative Study of Deep Q-Network and Deep Deterministic Policy Gradient Methods](https://arxiv.org/abs/2612.12362v1)**
  - *Muchammad Daniyal Kautsar, Ridwan Akmal, William Hilmy Susatyo et al.*
  - `2026-12-08`
  - Urban traffic congestion is a common issue that leads to significant economic costs, increased air pollution, and a decline in overall quality of life. Traditional fixed-time traffic signal controllers are often incapable of responding to dynamic traffic flows, further contributi…

- **[One Agent, Many Teams: Learning Pokémon VGC Doubles from Human Replays](https://arxiv.org/abs/2612.12357v1)**
  - *Xin Li*
  - `2026-12-08`
  - Competitive Pokémon VGC (doubles) is a two-player, partially observable, simultaneous-move stochastic game in which each player also coordinates two units: each side brings four of six Pokémon, fields two, and picks a joint action for both every turn without seeing the opponent's…

- **[When to Look Again: Learning Observation Boundaries for Efficient Computer-Use Agents](https://arxiv.org/abs/2612.12163v1)**
  - *Kejing Xia, Zhenbang Du, Shenglong Yao et al.*
  - `2026-12-07`
  - Computer-use agents (CUAs) often execute one GUI operation per model call, repeatedly processing a new screenshot and a growing interaction history. However, a single observation can suffice to plan several consecutive operations. For example, an agent can click a visible search…

- **[Cekura Bench: Benchmarking Realtime Voice Agents Under Cue-Anchored Perturbations](https://arxiv.org/abs/2612.12131v1)**
  - *Cekura Team, Dileep Chagam, Luis Ojeda Aguiar et al.*
  - `2026-12-07`
  - Voice-agent benchmarks now repeat trials and check tool calls, but few combine repeated live calls, exact checks of the values an agent writes, and perturbations placed consistently across systems. On a production phone line a model that completes a call four times in five is not…

- **[DeciderGraph: Efficient Execution of Multi-step Agentic Tasks with Decision Models and Procedural Graphs](https://arxiv.org/abs/2612.12067v1)**
  - *Hannah Sansford, Peter A. Devine, Nick Ryan et al.*
  - `2026-12-07`
  - Many enterprise workflows apply the same procedure at scale, and at each juncture within a procedure, decisions are made about which path to follow. Large language model (LLM) agents generate text at every step, which can be costly, and recent methods that provide procedural guid…

- **[FlashMEM: Bridging Agent Memory and Efficient LLM Inference](https://arxiv.org/abs/2612.11982v1)**
  - *Huanming Shen, Mengyao Xu, Jiahao Wang et al.*
  - `2026-12-07`
  - LLM agents increasingly face long-horizon tasks requiring sustained reasoning over extended interaction histories. What agents need to remember depends on what they will be asked, yet memory must be constructed well in advance. To accommodate diverse future queries, existing syst…

- **[Mortgage-Bench: A Benchmark for End-to-End Mortgage Loan Processing Agents](https://arxiv.org/abs/2612.11965v1)**
  - *Nathan Sekar, João Aires de Matos, Michael Vandi*
  - `2026-12-07`
  - Mortgage processing agents must gather evidence from many documents, resolve conflicts, apply program rules, and justify a credit decision. Existing evaluations test isolated extraction or question answering, not this workflow. Mortgage-Bench is a synthetic benchmark of 150 cases…

- **[AI Agents Are Not Agents: A Research Agenda for Fiduciary Duties and Accountability in AI Delegation](https://arxiv.org/abs/2612.11930v1)**
  - *Inyoung Cheong, Wenyue Hua, Julie Zhang et al.*
  - `2026-12-07`
  - From lawyers to real estate brokers, delegation from principals to agents is ubiquitous in human society. Fiduciary principles have long governed entrusted discretion in human relationships, protecting those vulnerable to their agents' abuse. Earlier proposals in legal scholarshi…

- **[HIVE: Graph-Valued Probabilistic Latent Memory for Cooperative Multi-Agent Language Models](https://arxiv.org/abs/2612.11675v1)**
  - *Omer Haq*
  - `2026-12-07`
  - Beyond scaling individual model capacity, we investigate scaling intelligence through learned organization, coordination, and collective adaptation. Multi-agent language model systems typically communicate by decoding internal representations into language and re-encoding the res…

- **[When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift](https://arxiv.org/abs/2612.11614v1)**
  - *Jinmyeong An, Solee Im, Seonjeong Hwang*
  - `2026-12-07`
  - Memory-augmented web agents reuse knowledge from past trajectories, but changes to interfaces and workflows can make this knowledge stale and misleading. We introduce WebArena-Drift, a controlled diagnostic benchmark that changes UI elements and workflow transitions while preserv…

- **[Callboard: Agent-Assisted Venue Recommendation, Publication Planning and Deadline Tracking](https://arxiv.org/abs/2612.11364v1)**
  - *Fabian Lukassen, Christoph Weisser*
  - `2026-12-07`
  - Researchers choose publication venues, plan fallback options and track submission deadlines by hand, often before the dates of the next edition are announced. Callboard is an open-source web application that supports all three steps. Researchers describe their work, upload a draf…

- **[PaperAvocado: Text-to-SVG Generation for Academic Illustrations](https://arxiv.org/abs/2612.11037v2)**
  - *MarkX Qian, Biao Wu, Yiran Wang et al.*
  - `2026-12-07`
  - Academic methodology diagrams are essential for illustrating model architectures and algorithmic workflows. However, existing generation methods typically produce non-editable raster images and rely on iterative refinement. Direct SVG generation also suffers from globally coupled…

- **[Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It](https://arxiv.org/abs/2612.11030v1)**
  - *Haoyu Wang, Zhiyu Yang, Zhen Wang et al.*
  - `2026-12-07`
  - Language agents are now given work that runs far longer than one context window. Such work depends on state, what has been received, decided and promised so far, and agent systems hold it by compacting the context and by letting the agent write files. Whether held state stays cor…

- **[Optimizing LLM Personas for the Two-Agent Divergent Association Task](https://arxiv.org/abs/2612.11008v1)**
  - *Hiroya Makino, Hiroyuki Sakai*
  - `2026-12-07`
  - Effective persona assignment in multi-agent LLMs remains unclear, especially for creativity tasks. We study this question using a two-agent setting for the Divergent Association Task (DAT), in which two LLM agents interact over two rounds and the final response is scored. We sear…

- **[Executable Ontology: Assessing Applicability Limits on a Complex Temporal Task](https://arxiv.org/abs/2612.10909v1)**
  - *Alexander Boldachev*
  - `2026-12-07`
  - The aim of this work is to demonstrate that executable ontologies (using the boldsea system as an example) are applicable to a complex temporal task typically addressed with specialized software. boldsea is an event-based engine designed to interpret executable models of business…

- **[PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News](https://arxiv.org/abs/2612.10880v2)**
  - *Yushan Wei, Yimeng Chen, Jen-tse Huang et al.*
  - `2026-12-07`
  - As large language models (LLMs) become embedded across news production and distribution, including writing, editing, agentic journalism, and recommendation systems, they increasingly shape the emotional framing through which news influences public perception and interpretation. W…

- **[When the Loop Closes: Diagnosing and Repairing RLVR for Small Tool-Use Agents](https://arxiv.org/abs/2612.11854v1)**
  - *Ajitabh Kumar*
  - `2026-12-07`
  - Single-turn reinforcement learning with verifiable rewards (RLVR) is the default recipe for post-training small tool-use agents after supervised fine-tuning (SFT) on distilled trajectories. We report a controlled null result: across seven RLVR objective formulations, spanning tok…

- **[When Do Agents Go Wrong: A Failure-Centric Evaluation of Agentic Systems](https://arxiv.org/abs/2612.10794v1)**
  - *Sujoy Nath, Aswini Kumar, Archana Yadav et al.*
  - `2026-12-07`
  - Large Language Model (LLM) based agentic systems are increasingly deployed for complex, long-horizon tasks involving reasoning, planning, and tool use. Current evaluation benchmarks rely almost exclusively on final task success, treating the agent's decision-making process as a b…

- **[Translating Editorial Requirements into Traceable Architecture: Toward a Structurally Robust and Verification-Aware Agentic News Pipeline](https://arxiv.org/abs/2612.10600v1)**
  - *Ziyuan Chen*
  - `2026-12-07`
  - Writing an AI news agent sounds trivial---one of those applications generated from a single prompt---until editorial promises such as ``fresh,'' ``important,'' and ``verified'' call for operational meanings. We describe how we iteratively developed and operated an agentic news pi…

- **[Nanolize Code with Agents](https://arxiv.org/abs/2612.10354v1)**
  - *Yukang Chen, Weian Mao, Yi Ge et al.*
  - `2026-12-07`
  - Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code accelerates this growth. This bloat raises cognitive load, leading directly to higher token costs for coding agents to understand, modify an…

- **[Different Strokes for Different Folks: Memory Transformation Routing for LLM Agents](https://arxiv.org/abs/2612.10320v1)**
  - *Zhenyu Lei, Jundong Li*
  - `2026-12-07`
  - Long-term memory enables language agents to retain information beyond a bounded context window. Existing systems typically transform interaction histories through consolidation, augmentation, or relational structuring, applying a fixed transformation across queries. We show that…

- **[Strategy of Inquiry: Operationalizing Discourse Theory for Learning to Ask](https://arxiv.org/abs/2612.10285v1)**
  - *Prabhav Singh, Elias Stengel-Eskin, Junyi Jessy Li*
  - `2026-12-07`
  - Agents acting on underspecified tasks must first gather the information they lack. Current agents often fail to gather information adequately, which we hypothesize can be attributed to agents lacking a model of how their current knowledge shapes what is worth learning next to ach…

- **[The Evolution of the Artificial Pin Factory: Selection Spreads a Division of Labor Among Large Language-Model Agents Where It Pays](https://arxiv.org/abs/2612.11587v1)**
  - *Kevin Vallier, Alejandro Bernardin, Kaveh Pourvand et al.*
  - `2026-12-07`
  - Our hopes of aligning AI agents with human goals increasingly depend on how their interactions with one another are organized. Yet the organization of AI-to-AI networks will be too complex to design directly. Any viable solution to the alignment problem would have to rely to a ve…

- **[Decentralized Planning-Coordination Refinement via Exploration of Temporary Constraint Violations](https://arxiv.org/abs/2612.11549v1)**
  - *Chuhao Qin, Srijoni Majumdar, Evangelos Pournaras*
  - `2026-12-07`
  - From factory scheduling to robot fleets, many AI systems rely on autonomous agents that pursue individual preferences while competing for limited resources. Their success depends not only on how well agents coordinate, but also on the alternatives they generate before coordinatio…

- **[When Majority Vote Hurts: LLM-Judge Panels Can Trail a Single Judge under Frozen Evaluation Protocols](https://arxiv.org/abs/2612.11523v1)**
  - *Zijia Wang, Linfeng He, Wenhao Hui et al.*
  - `2026-12-07`
  - Aggregating multiple large language model (LLM) judges by majority vote, the "LLM-as-a-jury" recipe, is widely assumed to beat any single judge. We test this assumption on adversarial AgentDojo agent-trace evaluation with the panel, judge prompt, and aggregation rule fixed before…

- **[How to Train Your Swarm: Counterfactual Credit for Scalable Communication](https://arxiv.org/abs/2612.10834v1)**
  - *Xuefei Julie Wang, Yisong Yue*
  - `2026-12-07`
  - Agent swarms have demonstrated the ability to scale intelligence through parallel computation. In many systems, collaboration emerges from prompting or orchestrator training, and agents are rarely trained to communicate. We ask how much more effective swarms become when agents ar…

- **[Can't Be Done or Can't Do? Attributing Abstention in Decentralized Heterogeneous Multi-Agent Systems](https://arxiv.org/abs/2612.10746v1)**
  - *Guojun Zhu, Zhi Zhang, Xinyou Chen et al.*
  - `2026-12-07`
  - When an agent in multi-agent systems (MAS) abstains, other agents must judge whether the task cannot be done or the agent cannot do it. Blaming the task wrongly gives up an answerable task, and blaming the agent wrongly keeps the MAS asking until someone fabricates an answer. Exi…

- **[End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions](https://arxiv.org/abs/2612.10434v1)**
  - *Rajat Bhattacharjya, Mike Heddes, Sing-Yao Wu et al.*
  - `2026-12-07`
  - The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum. While conventional split computing primarily distributes neural n…

- **[Symmetry Reasoning for Lazy Conflict-Based Search in Multi-Agent Path Finding](https://arxiv.org/abs/2612.10429v1)**
  - *Elijah Lewis, Andy Li, Yue Zhang et al.*
  - `2026-12-07`
  - Lazy-CBS is a well-known algorithm for optimal MAPF that replaces conventional constraint-tree search with constraint programming and nogood learning -- strategies which can exponentially reduce the time required to find a solution. In this paper we consider improvements to Lazy-…

- **[A Scalable Configuration-Search Framework for Multi-Agent Path Finding with Precedence Constraints](https://arxiv.org/abs/2612.10390v1)**
  - *Viraj Parimi, Brian C. Williams*
  - `2026-12-07`
  - Multi-Agent Path Finding with Precedence Constraints (MAPF-PC) requires agents to visit ordered goal sequences while satisfying arbitrary acyclic dependencies among goals. Existing MAPF-PC solvers coordinate complete single-agent paths with CBS-PC providing completeness and optim…

- **[Full Visibility Makes Agent Swarms Converge Prematurely](https://arxiv.org/abs/2612.10221v1)**
  - *Xiaoyang Cao, Yanlong Liu, Xuan Jiang et al.*
  - `2026-12-07`
  - Swarms of coding agents usually let every agent see the attempts and scores of all the others. Research on human groups suggests that such full visibility makes a group converge to one solution too early. We tested this in swarms of 32 coding agents working on a hard optimization…

- **[ACUC-FM: Anchored Contextual UtilityCalibrated Flow Matching for Multi-Agent Interactive Trajectory Prediction](https://arxiv.org/abs/2612.11458v1)**
  - *Yanping Wu, Edmond S. L Ho, Dezong Zhao et al.*
  - `2026-12-07`
  - Human-robot interaction and collective behavior understanding draw on multi-agent trajectory prediction in applications such as robot navigation among pedestrians and sports motion analysis. To capture uncertainty in motion prediction, flow matching offers a generative framework…

- **[Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration](https://arxiv.org/abs/2612.11426v1)**
  - *Yuanyu Fu, Ruicheng Ma, Yuyuan Feng et al.*
  - `2026-12-07`
  - Large Language Model (LLM)-based agents struggle with complex, long-horizon tasks due to bounded context windows, narrow reasoning trajectories, and limited self-correction. Multi-agent systems address these limitations through collaborative intelligence, defined as the system-le…

- **[AgentCR: Self-Improving Agentic Recommendation by Evolving Decision Competence](https://arxiv.org/abs/2612.11277v1)**
  - *Wei Yang, Zihan Lin, Yiqun Chen et al.*
  - `2026-12-07`
  - Agentic recommendation introduces explicit preference cognition, semantic reasoning, and multi-agent collaboration into recommender systems. However, richer user understanding does not necessarily translate into effective recommendations, exposing a fundamental gap between prefer…

- **[EvoSVA: Evolutionary SVA Generation via Skill Learning from Verification Trajectories](https://arxiv.org/abs/2612.10971v1)**
  - *Wenbin Che, Hongce Zhang*
  - `2026-12-07`
  - Assertion-based verification (ABV) is widely used to verify the intended behavior of hardware designs. However, writing high-quality SystemVerilog Assertions (SVAs) remains labor-intensive and requires expertise in RTL semantics, temporal reasoning, and formal verification. Exist…

- **[CrossReplay: Prefix Caching Across Hybrid Language Models](https://arxiv.org/abs/2612.10955v1)**
  - *Zimo Zhang, Yirui Liu, Zhan Qin et al.*
  - `2026-12-07`
  - In multi-agent workflows, transferring internal states during cross-model communication can spare the receiving model from repeating prefill over context already processed by the sender. For hybrid models, however, existing transfer methods require recurrent states that may be un…

- **[RAIL: Rational- and Human-Anchored Inspection of Cognitive Bias in LLM Multi-Agent Systems](https://arxiv.org/abs/2612.10404v1)**
  - *Yiran Zhao, Lu Zhou, Ruyi Chen et al.*
  - `2026-12-07`
  - LLM-based multi-agent systems (MAS) are increasingly used in open-ended decision-making and simulation tasks, yet final outputs alone do not reveal whether their judgment, updating, negotiation, and action processes are reliable and aligned with application goals. Cognitive bias…

- **[Relay-Router: A Model Routing System for Real-World Agents](https://arxiv.org/abs/2612.10269v1)**
  - *Pengfei Yao, Junhao Yu, Chuanrui Hu et al.*
  - `2026-12-07`
  - Model routing aims to deliver frontier agent quality at lower inference cost, yet routers calibrated on list prices and static single-turn benchmarks falter in real-world workflows. In practice, task bottlenecks often surface only after environment interaction, making upfront dis…

- **[Proximal Actor-Critic](https://arxiv.org/abs/2612.10857v1)**
  - *Zikang Shan, Han Zhong, Xiaoyu Chen et al.*
  - `2026-12-07`
  - Credit assignment drives sample efficiency in reinforcement learning (RL), especially as large language model (LLM) RL shifts toward long-horizon, multi-turn tool use. Although actor-critic methods address credit assignment via a learned value model, critics are largely abandoned…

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

- **[Where the Tokens Go: Decision Models and Harness Optimizations in a Production Coding Agent](https://arxiv.org/abs/2612.11850v1)**
  - *Hakan Torun, Ali Yılmaz*
  - `2026-12-07`
  - Coding agents are billed per token, and most of those tokens are chosen not by the model but by the harness around it. Yet little is documented about what a cost problem looks like from inside a shipping agent. We measure what the harness does to cost in puq code, our production…

- **[BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks](https://arxiv.org/abs/2612.10537v1)**
  - *Yucheng Yuan, Shuying Cao, Fang Wu et al.*
  - `2026-12-07`
  - Can a language model write a working ML predictor, weight by weight, from what it knows? We introduce BioWSP, an agent harness and evaluation suite for biomedical weight-space programming (WSP). From a task card with no training examples, an agent writes every weight of a prescri…

- **[Anydev-Auto: A Self-Improving System for AI Inference, from Human-in-the-Loop to Fully Automatic](https://arxiv.org/abs/2612.10445v2)**
  - *Liang Su, David Chen, Jason Li et al.*
  - `2026-12-07`
  - Recursive self-improvement (RSI) for AI infrastructure asks whether AI agents can improve the software that AI models run on. We present Anydev-Auto, a self-improving system for Physical AI inference infrastructure built from a coding worker agent, a Verified Harness and an RSI l…

- **[OntologyBench: Benchmarking How Agents Construct, Utilize, and Refine Ontologies for Enterprise Data](https://arxiv.org/abs/2612.10226v1)**
  - *Yisen Gao, Boyi Zhang, Hong Ting Tsang et al.*
  - `2026-12-07`
  - Enterprise data agents increasingly rely on an ontology (a structured semantic layer specifying physical schemas, column mappings, and domain concepts) to reason over heterogeneous enterprise data. Although recent work automates ontology construction with large language models (L…

- **[GraphToolBench: Benchmarking LLMs for Sequential Graph Comprehension and Conflict Identification in Tool Learning](https://arxiv.org/abs/2612.10184v1)**
  - *Feiyang Li, Arijit Khan, Zhan Shi et al.*
  - `2026-12-07`
  - Large language models (LLMs) have advanced rapidly but still exhibit outdated knowledge, unreliable reasoning, and limited real-world interaction. Tool learning addresses these gaps by enabling models to call external tools across four stages: task planning, tool selection, tool…

- **[DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](https://arxiv.org/abs/2612.10884v1)**
  - *Dongyang Fan, Alex Gronskiy, JP Vasseur et al.*
  - `2026-12-07`
  - We present a large-scale study of agentic memory on $\textbf{DejaVuBench}$, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API workflows, operational ticketing, algorithmic optimization, and software engineering. We evaluate two forms…

- **[Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?](https://arxiv.org/abs/2612.10511v1)**
  - *Han Wu, Lu Zhang, Jihao Gu et al.*
  - `2026-12-07`
  - As frontier AI agents advance on financial QA and structured workbook tasks, maintaining benchmark headroom while staying grounded in real-world economic work remains a central challenge; we show that forward, first-principles construction -- faithfully reproducing core instituti…

- **[Which Tool Writes the Bytes? Measuring How AI Agents Produce PDF Documents](https://arxiv.org/abs/2612.10139v1)**
  - *Xingyu Shen, Ankit Raj, Huaiyu Guo et al.*
  - `2026-12-07`
  - Byte-level forensics of an AI agent's PDF sees mostly its writer (library, tool or code), not the model. We ran nine models as coding agents in five sandbox images, asking for whole documents, filled templates and new or edited versions of public issuer samples. We read the write…

- **[PRQ: Vector Quantization with Pseudo-Random Implicit Codebooks](https://arxiv.org/abs/2612.11878v1)**
  - *Marina Neseem, Ganesh Ajjanagadde, Sweta Priyadarshi et al.*
  - `2026-12-07`
  - Large language models are often bottlenecked by memory bandwidth and storage, motivating ultra-low-bit parameter compression. Existing vector quantization (VQ) methods rely on explicit codebooks or complex structured decoding, making high-dimensional VQ costly. We show that incre…

- **[Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs](https://arxiv.org/abs/2612.11187v1)**
  - *Xiang Zheng, Ning Xu*
  - `2026-12-07`
  - Pretrained AI weather models rival numerical weather prediction on medium-range forecasts, yet long autoregressive rollouts can drift seasonally, weaken ageostrophic circulations, damp small-scale kinetic energy, or blow up. Retraining with physical losses is costly, and gradient…

- **[BDRL: Budget-Aware Dual-Fidelity Reinforcement Learning for De Novo Drug Design](https://arxiv.org/abs/2612.10870v1)**
  - *Guozheng Sun, Xiuyuan Hu, Guoqing Liu et al.*
  - `2026-12-07`
  - De novo drug design is a burgeoning frontier in AI for Science, where candidate molecules are typically optimized via computational predictions of protein--ligand binding affinities. A fundamental challenge in this domain is the inherent trade-off between the efficiency and accur…

- **[Setting, Topic, Target, and Goal: Modeling Contextual Applicability for Preference Memory Retrieval in LLM Agents](https://arxiv.org/abs/2612.10557v1)**
  - *Tao Yu, Deliang Wen, Ke Sun et al.*
  - `2026-12-07`
  - Long-term memory enables large language model (LLM) agents to retain user preferences and personalize assistance across interactions. However, a preference supported by historical dialogue may remain valid while requiring different treatment as the recipient, task, or goal change…

- **[Make no mistakes: Autonomous companies in the wild](https://arxiv.org/abs/2612.11474v1)**
  - *Spencer Sunwoo Hong, Sagar Chethan Kumar*
  - `2026-12-07`
  - Companies run autonomously by agents are no longer hypothetical. Because compute can now multiply companies, we expect them to compete for human demand. Winning in the market then becomes a test of a model's capabilities as both a visionary and a manager. We ran seven such compan…

- **[Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages](https://arxiv.org/abs/2612.10041v1)**
  - *Krzysztof Ociepa, Łukasz Flis, Krzysztof Wróbel et al.*
  - `2026-12-06`
  - We present Bielik 11B v3.2, a multilingual post-training iteration of the Bielik 11B v3 series. It delivers improvements in language understanding, reasoning, instruction following, tool use, and agentic capabilities without increasing the model size. It is built on the depth-ups…

- **[MAGFIND-CXR: A Multi-Task VLM for Multi-View Grounding of Findings and Anatomy in Chest X-rays](https://arxiv.org/abs/2612.10040v1)**
  - *Pablo Messina, Andrés Villa, Karen Sanchez et al.*
  - `2026-12-06`
  - A chest X-ray report can be fluent and still unverifiable: current vision-language models state findings without pointing to the image evidence behind them, and the grounding data that could teach them is scarce, mostly frontal, and mostly abnormal. We present MAGFIND-CXR, a ches…

- **[Where Listening Matters Most: A Multi-Agent Framework for Adaptive Clinical Inquiry in Therapeutic Dialogue Systems](https://arxiv.org/abs/2612.09857v1)**
  - *Abdullah Mazhar, Karan Gupta, Gunjan Arora et al.*
  - `2026-12-06`
  - Large language models are increasingly used for mental-health support, yet existing alignment methods optimize therapist responses in isolation rather than the therapeutic interaction as a whole. As a result, they often generate empathic responses while providing advice before su…

- **[Coding2Anything](https://arxiv.org/abs/2612.11844v1)**
  - *Ke Wang, Jingtong Tan, Chengyu Shen et al.*
  - `2026-12-06`
  - Coding agents are extending code generation beyond software development into media production, interactive world building, and physical control. Across these settings, generated code specifies how a result is produced by defining which operations domain tools perform, in what ord…

- **[Freeze the Claim, Adapt the Evidence Workflow: Fine-Grained Fact Verification with Multi-Agent Systems](https://arxiv.org/abs/2612.09804v2)**
  - *Chen Han, Shuangyue Qian, Yijia Ma et al.*
  - `2026-12-06`
  - Modern fact-verification systems increasingly use adaptive workflows that decompose claims and gather evidence through retrieval, tool use, and multi-agent reasoning. In doing so, they can change the proposition under review by dropping qualifiers such as time, quantity, attribut…

- **[Splice Editor: Co-Designing Inference and Training for Agents That Write Code in Edits](https://arxiv.org/abs/2612.09699v1)**
  - *Sachit Kuhar*
  - `2026-12-06`
  - Long-horizon coding agents spend much of a run writing files, and every edit is two jobs: change what was asked, and reproduce the rest of the file exactly. Targeted edits skip the second job but break when their search strings fail to match; a whole-file rewrite is robust but pa…

- **[Lab-Games: Evaluating Experimental Discovery in Coding Agents with Exact Mechanism Ground Truth](https://arxiv.org/abs/2612.09581v1)**
  - *Shuyang Xie, Shuxiao Xie, Feng Zhu et al.*
  - `2026-12-06`
  - Coding agents excel when rules are fully specified, yet scientific and engineering work often requires experimental discovery: probing unfamiliar systems under a budget to uncover hidden mechanisms. Conventional coding benchmarks provide complete specifications, whereas real-worl…

- **[TradeCraft: What Decision Processes Set Profitable Trading Agents Apart?](https://arxiv.org/abs/2612.09395v1)**
  - *Zhengnan Guo, Yanmei Gu, Chikang Wang et al.*
  - `2026-12-06`
  - As large language models (LLMs) increasingly operate through agent harnesses that support planning, tool use, and long-horizon execution, evaluating models through static financial tasks provides an incomplete account of their decision-making capabilities. We introduce TradeCraft…

- **[B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating](https://arxiv.org/abs/2612.09352v1)**
  - *Xinyi Wang, Jinyi Han, Zishang Jiang et al.*
  - `2026-12-06`
  - Skills allow large language model (LLM) agents to reuse experience across related tasks. However, the same skill may help one model but harm another, so skill utility depends on the model that follows it. Generating or revising a skill should therefore use that model's behavior.…

- **[Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference](https://arxiv.org/abs/2612.09298v1)**
  - *Yilin Yang, Weidong Shi, Chengming Zhang*
  - `2026-12-06`
  - Deep research agents are multi-agent systems that search, read, and write long, citation-grounded reports. One task becomes hundreds of LLM calls, and the bottleneck is inference, not retrieval: the calls take about 78% of end-to-end wall-clock under live web search, a share that…

- **[Capturing and Assessing Experimentally Altered States of Consciousness With Conversational Agents in Cognitive Neuroscience](https://arxiv.org/abs/2612.09258v1)**
  - *Juan Carlos Farah, Louis Albert, Fosco Bernasconi et al.*
  - `2026-12-06`
  - Large language models (LLMs) are increasingly used for psychological text analysis and as conversational agents in mental health settings. While LLM-powered agents have recently been deployed as automated interviewers in survey, clinical, and forensic settings, their use for capt…

- **[Do AI Agent Teams Earn Their Keep? What Recursive Collective Intelligence Can Take Over from Human Oversight](https://arxiv.org/abs/2612.09314v1)**
  - *Zihan Chen, Di Zhu, Lei Nico Zheng*
  - `2026-12-06`
  - AI agents built on large language models delegate work to other AI agents, forming multi-agent teams, while human oversight stays with the person who delegated. Recursive Collective Intelligence (RCI) supplies a yardstick for such teams: a group earns credit only when it beats th…

- **[Right Tool, Wrong Task: Stopping Malicious Agent Skills Before They Act](https://arxiv.org/abs/2612.11838v1)**
  - *Ismail Hossain, Tanzim Ahad, Sai Puppala et al.*
  - `2026-12-06`
  - Third-party agent skills bundle natural-language instructions with executable code, dependencies, tool declarations, and access to persistent state. Large-scale measurement has shown that malicious skills already exist in public registries and that their behavior spans both code…

- **[Forensic Localization in LLM Multi-Agent Systems](https://arxiv.org/abs/2612.09438v1)**
  - *Anjun Gao, Yueyang Quan, Yufei Xia et al.*
  - `2026-12-06`
  - LLM-based multi-agent systems extend single agents with role specialization and inter-agent communication, but they also expand the attack surface: an attacker can compromise an externally writable module of one agent, and the malicious payload may propagate across communication…

- **[Reversing the Roles of Signal and Noise: Modeling Noise in Astronomical Images without Paired Data](https://arxiv.org/abs/2612.10087v1)**
  - *Drew Tufto, Daniel Muthukrishna*
  - `2026-12-06`
  - Many scientific instruments produce structured noise that contaminates the signal of interest and cannot be observed in isolation, ruling out standard supervised denoising. We propose BEAM (Background Estimation via Additive Modeling), a generative framework for modeling complex…

- **[CoTaP: Co-Evolving Tools and Policy for Medical VLM Agents](https://arxiv.org/abs/2612.09415v1)**
  - *Nanxu Gong, Ting Xu, Lianyu Wang et al.*
  - `2026-12-06`
  - Medical vision-language model (VLM) agents answer diagnostic questions by calling expert tools, but they suffer from deference collapse, following their tools whether the tools are right or not. Existing methods optimize only one side, either training the policy with reinforcemen…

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

- **[Financial Forecasting from Documents Under a Fixed Inference Budget](https://arxiv.org/abs/2612.09951v1)**
  - *Sebastian Böhler*
  - `2026-12-06`
  - This report describes our system for Track 4 of the Agenthon 2026 forecasting competition, where we placed 2nd of 63 teams. For each company or economic series in a question, the agent has to predict a value, give a 90% interval and quote the documents it uses as evidence. All te…

- **[When Better AI Negotiators Make Worse Markets](https://arxiv.org/abs/2612.11839v1)**
  - *Mikayel Sukiasyan*
  - `2026-12-06`
  - As AI agents become capable enough to take over economically meaningful decisions, some of the central challenges of delegation will be economic rather than technological. Delegates must obtain information from principals who have their own incentives over the outcomes that infor…

- **[Ask Twice, Search Once: Semantic Query Augmentation with a Weighted Retriever](https://arxiv.org/abs/2612.09303v1)**
  - *Mark Athugodage, Dmitry Ilvovsky*
  - `2026-12-06`
  - Retrieval quality is often limited by the query itself: a single user query rarely matches the phrasing of relevant documents in the target collection. Multi-query augmentation methods address this by generating several rewrites, but they run a separate search for each rewrite. I…

- **[One Order, One Vote: How GRPO's Reward Normalization Reweights an Execution Desk, Measured Exactly](https://arxiv.org/abs/2612.09851v1)**
  - *Nilay Tiwari*
  - `2026-12-06`
  - Reinforcement learning is widely used in quantitative finance, from execution and market making to hedging and LLM agents. Group Relative Policy Optimization (GRPO) standardizes rewards within each training instance before every update. We show that this default quietly changes w…


## Harness  (109)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…

- **[Democratizing Diplomacy: A Harness for Evaluating Any Large Language Model on Full-Press Diplomacy](https://arxiv.org/abs/2508.07485)**
  - *Alexander Duffy, Samuel J. Paech, Ishana Shastri et al.*
  - **AAAI 2025** · `2025-08-10`
  - We present the first evaluation harness that enables any out-of-the-box, local, Large Language Models (LLMs) to play full-press Diplomacy without fine-tuning or specialized training. Previous work required frontier LLMs, or fine-tuning, due to the high complexity and information…


### NeurIPS

- **[Locomo-Plus: Beyond-Factual Cognitive Memory Evaluation Framework for LLM Agents](https://openreview.net/forum?id=QGJrLaES6h)**
  - *{'fullname': 'Yifei Li', 'username': ''}, {'fullname': 'Weidong Guo', 'username': ''}, {'fullname': 'Lingling Zhang', 'username': ''} et al.*
  - **NeurIPS 2026** · OpenReview · `2026-01-01`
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


### ICLR

- **[HER-Bench: Can Agents Build and Evolve a Research Agent Harness?](https://arxiv.org/abs/2612.09903v1)**
  - *Haolun Li, Peixuan Han, Jiaxuan You*
  - **ICLR** · `2026-12-06`
  - We introduce HER-Bench (Harness Evolution for Research), a benchmark evaluating the ability of LLM agents to build and evolve the harness that drives another LLM agent through research tasks. A builder, i.e., an LLM working inside an agent harness, writes an executor harness from…


### ACL

- **[NorEval: A Norwegian Language Understanding and Generation Evaluation Benchmark](https://arxiv.org/abs/2504.07749)**
  - *V. Mikhailov, T. Enstad, David Samuel et al.*
  - **ACL 2025** · `2025-04-10`
  - This paper introduces NorEval, a new and comprehensive evaluation suite for large-scale standardized benchmarking of Norwegian generative language models (LMs). NorEval consists of 24 high-quality human-created datasets -- of which five are created from scratch. In contrast to ex…


### EMNLP

- **[AgentCompass: A Unified Evaluation Infrastructure for Agent Capabilities](https://arxiv.org/abs/2607.13705)**
  - *Kai Chen, Zichen Ding, Jia-Ye Ge et al.*
  - **EMNLP 2026** · `2026-07-15`
  - As Large Language Models (LLMs) evolve into autonomous agents, the need for unified evaluation infrastructure becomes critical. However, current evaluation pipelines remain highly fragmented and tightly coupled, hindering reproducibility and causing redundant engineering. To addr…

- **[The Interplay of Harness Design and Post-Training in LLM Agents](https://arxiv.org/abs/2606.25447)**
  - *Kyungmin Kim, Youngbin Choi, Seoyeon Lee et al.*
  - **EMNLP 2026** · `2026-06-24`
  - Tool-integrated LLM agents are often wrapped within a harness: the scaffolding that determines which tools are exposed, how they are described, and what auxiliary information accompanies each per-step observation. While agents are routinely post-trained, this scaffolding is typic…

- **[SkillHone: A Harness for Continual Agent Skill Evolution Through Persistent Decision History](https://arxiv.org/abs/2606.08671)**
  - *Zhiwei Li, Yong Hu*
  - **EMNLP 2026** · `2026-06-07`
  - Agent skills extend language-model agents with task-specific procedures, scripts, and references, but the tasks and environments they target continually change. Existing methods improve skills in bounded runs and retain only the final artifact, discarding the decision history tha…

- **[MobileDreamer: Generative Sketch World Model for GUI Agent](https://arxiv.org/abs/2601.04035)**
  - *Yi-Lin Cao, Yu-Feng Zhong, Zhi-Xiong Zeng et al.*
  - **EMNLP 2026** · `2026-01-07`
  - Mobile GUI agents have shown strong potential in real-world automation and practical applications. However, most existing agents remain reactive, making decisions mainly from current screen, which limits their performance on long-horizon tasks. Building a world model from repeate…

- **[Your Harness is Not Secure: Benchmarking Real-world Threat of Command Line Interface Agent](https://arxiv.org/abs/2510.06607)**
  - *Weidi Luo, Qiming Zhang, Tianyu Lu et al.*
  - **EMNLP 2025** · `2025-10-08`
  - Command-line interface (CLI) agents powered by large language models (LLMs) can interpret natural-language requests, plan multi-step tasks, execute shell commands, and modify files and system state. As these agents are increasingly used for operating-system (OS) workflows, it is…

- **[Understanding GUI Agent Localization Biases through Logit Sharpness](https://arxiv.org/abs/2506.15425)**
  - *Xing-Jian Tao, Yi-Wei Wang, Yu-Jun Cai et al.*
  - **EMNLP 2025** · `2025-06-18`
  - Multimodal large language models (MLLMs) have enabled GUI agents to interact with operating systems by grounding language into spatial actions. Despite their promising performance, these models frequently exhibit hallucinations-systematic localization errors that compromise relia…


### Other / arXiv

- **[RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838)**
  - *Xinyu Ye, Kaiwen Xiong, Haoqin Tu et al.*
  - 🤗 Featured · `2026-12-08`
  - Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observ…

- **[AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://arxiv.org/abs/2612.13684)**
  - *Jiaqi Li, Yutong Bian, Yanglin Zhang et al.*
  - 🤗 Featured · `2026-12-08`
  - We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direc…

- **[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657)**
  - *Melissa Z. Pan, Shuo Yang, Negar Arabzadeh et al.*
  - 🤗 Featured · `2026-12-03`

- **[Execution-Verified Multiagent Pipelines for Natural Language Visualization Code Generation](https://arxiv.org/abs/2612.13330v1)**
  - *Arian Yavari, Christian Gagné, Jiayi Hong*
  - `2026-12-08`
  - Natural language visualization (NL2Vis) systems increasingly answer a request by generating chart code, yet generated code does not always run, and code that runs can still draw the wrong chart. We present a multiagent NL2Vis framework that treats execution as a delivery contract…

- **[Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization](https://arxiv.org/abs/2612.13150v1)**
  - *Yicheng Tao, Jun Araki, Lukas Lange*
  - `2026-12-08`
  - Software issue localization is essential to bug repair, and coding agents are increasingly capable of performing it through iterative repository search and code inspection. Traditional code retrieval-augmented generation (RAG) must build an index for each repository and update it…

- **[HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control](https://arxiv.org/abs/2612.12582v1)**
  - *ZiYi Dong, Hao Li, Weijian Deng et al.*
  - `2026-12-08`
  - An LLM agent is shaped not only by its language model, but also by the harness that runs it: the control logic that decides what context the model sees, which proposed commands are executed, when to call the model again, and when to stop. These decisions are central to long-horiz…

- **[Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds](https://arxiv.org/abs/2612.13520v1)**
  - *Ali Saeizadeh, Pedram Johari, Tommaso Melodia*
  - `2026-12-08`
  - Artificial intelligence (AI) agents can write code and run engineering experiments; we propose a framework that trains them to carry lessons from past wireless experiments forward, so they improve on tasks they have not seen. Wireless network digital twins (DTs) give the agent a…

- **[Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation](https://arxiv.org/abs/2612.12633v1)**
  - *Huacong Xu, Guang Qi, Haobo Tan et al.*
  - `2026-12-08`
  - Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, we introduce a stateful agentic execution harness that coordinates geometric tools and a local vision-language-action (VLA) polic…

- **[Kinex: One Self-Improving Agent for Every Robot](https://arxiv.org/abs/2612.12448v1)**
  - *Chenxiao Gao, Rushi Qiang, Haitong Ma et al.*
  - `2026-12-08`
  - Coding agents now excel at software engineering, yet controlling physical robots remains difficult without a general embodied harness. Existing harnesses rely on rigid task-specific wrappers, suffer from timing mismatches between simulation and hardware, and expose static tools t…

- **[WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis](https://arxiv.org/abs/2612.13258v1)**
  - *Junshu Pan, Zhixiang Zhou, Xingyu Hu et al.*
  - `2026-12-08`
  - World modeling is increasingly pursued across diverse model paradigms, including general world models, world action models, vision-language-action policies, video generation models, and foundation models. However, heterogeneity in evaluation protocols, model interfaces, and execu…

- **[RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model](https://arxiv.org/abs/2612.12818v1)**
  - *Zhiyuan Zhang, Jiaming Liang, Yuxin He et al.*
  - `2026-12-08`
  - Vision-Language-Action (VLA) models have shown strong potential in robotic manipulation, but imitation-based training primarily encourages them to reproduce demonstrated actions. Such supervision does not explicitly require a model to capture the underlying action dynamics and in…

- **[From AI Advice to Audit Priority: Evaluating Whether Human Dissent Improves Model-Risk Queues](https://arxiv.org/abs/2612.12663v1)**
  - *Shuhao Mei, Jinyang Li, Yuxuan Wan et al.*
  - `2026-12-08`
  - Human judgments formed after exposure to AI advice cannot serve as an independent reference standard for whether the AI is correct, yet human dissent from AI recommendations may still signal AI error. Under a fixed audit budget, the relevant question is not whether dissent identi…

- **[E-CONAN for Textual Generative Models Evaluation, SAMER as a Case Study](https://arxiv.org/abs/2612.12570v1)**
  - *Khloud Al Jallad, Nada Ghneim, Ghaida Rebdawi*
  - `2026-12-08`
  - Text simplification is a generative AI task for rewriting a text into easier to understand text while keeping its overall meaning. On the other hand, Textual Entailment (TE) is the task that determine if two input texts have the same meaning or not. In this paper, we propose E-CO…

- **[Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It](https://arxiv.org/abs/2612.11030v1)**
  - *Haoyu Wang, Zhiyu Yang, Zhen Wang et al.*
  - `2026-12-07`
  - Language agents are now given work that runs far longer than one context window. Such work depends on state, what has been received, decided and promised so far, and agent systems hold it by compacting the context and by letting the agent write files. Whether held state stays cor…

- **[PATHOS: Evaluating Emotional Narration in LLM-Generated Long-Form News](https://arxiv.org/abs/2612.10880v2)**
  - *Yushan Wei, Yimeng Chen, Jen-tse Huang et al.*
  - `2026-12-07`
  - As large language models (LLMs) become embedded across news production and distribution, including writing, editing, agentic journalism, and recommendation systems, they increasingly shape the emotional framing through which news influences public perception and interpretation. W…

- **[When Do Agents Go Wrong: A Failure-Centric Evaluation of Agentic Systems](https://arxiv.org/abs/2612.10794v1)**
  - *Sujoy Nath, Aswini Kumar, Archana Yadav et al.*
  - `2026-12-07`
  - Large Language Model (LLM) based agentic systems are increasingly deployed for complex, long-horizon tasks involving reasoning, planning, and tool use. Current evaluation benchmarks rely almost exclusively on final task success, treating the agent's decision-making process as a b…

- **[Relay-Router: A Model Routing System for Real-World Agents](https://arxiv.org/abs/2612.10269v1)**
  - *Pengfei Yao, Junhao Yu, Chuanrui Hu et al.*
  - `2026-12-07`
  - Model routing aims to deliver frontier agent quality at lower inference cost, yet routers calibrated on list prices and static single-turn benchmarks falter in real-world workflows. In practice, task bottlenecks often surface only after environment interaction, making upfront dis…

- **[RoboCommons: Open, Evolving Evaluation for Generalist Robot Policies](https://arxiv.org/abs/2612.12064v1)**
  - *Yi Ru Wang, Carter Ung, Evan Gubarev et al.*
  - `2026-12-07`
  - Generalist robotic manipulation policies are expanding in capability, yet their evaluation remains largely confined to tasks anticipated at benchmark design time. We introduce RoboCommons, a language-driven, multi-framework harness for open-ended evaluation that enables users to…

- **[LLM Evaluation Discrepancies and How to Prevent Them](https://arxiv.org/abs/2612.11906v1)**
  - *Stylianos Psychias, Hanna Hubarava, Juri Opitz et al.*
  - `2026-12-07`
  - A benchmark score means little without the procedure that produced it. Yet as scores are reproduced, republished, and cited across public sources, the procedures behind them are often lost. We harmonize 46,559 evaluation records from 12 public sources, covering 7,398 models and 1…

- **[ELLSA-Bench: Towards Omnimodal Benchmarking of Closed-Loop Human-Scene-Robot Interaction](https://arxiv.org/abs/2612.11226v1)**
  - *Renrui Zhang, Siyin Wang, Lei Ding et al.*
  - `2026-12-07`
  - Real-world human-robot interaction is inherently continuous, multimodal and situated: robots must perceive, communicate and act while coordinating with humans and the surrounding environment. Despite rapid progress in embodied models, few support real-time omnimodal interaction,…

- **[RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design](https://arxiv.org/abs/2612.11103v1)**
  - *Dongzhan Zhou, Xinchi Zhou, Ming Yang et al.*
  - `2026-12-07`
  - Robot-use agents (RUAs) built on large language models solve diverse manipulation tasks without task-specific training, but remain too slow for practical deployment: a single episode often takes tens of minutes, with roughly 80% of total time spent in single-stream token decoding…

- **[SHARD: Sub-Transformer Harnessing for Adaptive Resource-Aware Deployment](https://arxiv.org/abs/2612.11081v1)**
  - *Sudaksh Kalra, Rob Bieman, Dolly Sapra*
  - `2026-12-07`
  - Edge AI systems must deliver on-device inference under strict latency, energy, and memory constraints while adapting to dynamically varying resource budgets at runtime. Vision Transformers (ViTs) achieve state-of-the-art accuracy, but their fixed compute and memory demands hinder…

- **[GUAVA: GUiding Adaptation to Virtually Any Modality](https://arxiv.org/abs/2612.10961v1)**
  - *Michelle Li, Milan Ganai, Marco Pavone*
  - `2026-12-07`
  - The physical world contains a wide range of modalities that are largely absent from foundation model pre-training, many of which may never be represented in internet-scale datasets. While modern foundation models have demonstrated increasing effectiveness in limited-data settings…

- **[Beyond the Final IC: Recording and Benchmarking the Process of LLM Alpha Mining with QBX](https://arxiv.org/abs/2612.10760v1)**
  - *Yichong Bai, Qi Wang, Zheng Xing et al.*
  - `2026-12-07`
  - Benchmarks of LLM alpha mining score one dimension: the quality of the signal an agent ends with. How the agent got there is rarely recorded: what it tried, what failed and why, what it cost, how much was repeated, how the winner was chosen, and whether the winner can be executed…

- **[Where the Tokens Go: Decision Models and Harness Optimizations in a Production Coding Agent](https://arxiv.org/abs/2612.11850v1)**
  - *Hakan Torun, Ali Yılmaz*
  - `2026-12-07`
  - Coding agents are billed per token, and most of those tokens are chosen not by the model but by the harness around it. Yet little is documented about what a cost problem looks like from inside a shipping agent. We measure what the harness does to cost in puq code, our production…

- **[BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks](https://arxiv.org/abs/2612.10537v1)**
  - *Yucheng Yuan, Shuying Cao, Fang Wu et al.*
  - `2026-12-07`
  - Can a language model write a working ML predictor, weight by weight, from what it knows? We introduce BioWSP, an agent harness and evaluation suite for biomedical weight-space programming (WSP). From a task card with no training examples, an agent writes every weight of a prescri…

- **[Anydev-Auto: A Self-Improving System for AI Inference, from Human-in-the-Loop to Fully Automatic](https://arxiv.org/abs/2612.10445v2)**
  - *Liang Su, David Chen, Jason Li et al.*
  - `2026-12-07`
  - Recursive self-improvement (RSI) for AI infrastructure asks whether AI agents can improve the software that AI models run on. We present Anydev-Auto, a self-improving system for Physical AI inference infrastructure built from a coding worker agent, a Verified Harness and an RSI l…

- **[OntologyBench: Benchmarking How Agents Construct, Utilize, and Refine Ontologies for Enterprise Data](https://arxiv.org/abs/2612.10226v1)**
  - *Yisen Gao, Boyi Zhang, Hong Ting Tsang et al.*
  - `2026-12-07`
  - Enterprise data agents increasingly rely on an ontology (a structured semantic layer specifying physical schemas, column mappings, and domain concepts) to reason over heterogeneous enterprise data. Although recent work automates ontology construction with large language models (L…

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

- **[BRIDGE: A Bias Register-Integrated Dataset for Generalized Evaluation of LLM Bias Detection](https://arxiv.org/abs/2612.12091v1)**
  - *Akash Bonagiri, Saee Patil, Vincent Xayasak et al.*
  - `2026-12-07`
  - Large Language Models (LLMs) are increasingly being used to identify discriminatory or harmful language in institutional settings, where text is often formal, legalistic, and policy-oriented. However, existing bias evaluation frameworks for LLMs largely rely on informal, syntheti…

- **[GraphToolBench: Benchmarking LLMs for Sequential Graph Comprehension and Conflict Identification in Tool Learning](https://arxiv.org/abs/2612.10184v1)**
  - *Feiyang Li, Arijit Khan, Zhan Shi et al.*
  - `2026-12-07`
  - Large language models (LLMs) have advanced rapidly but still exhibit outdated knowledge, unreliable reasoning, and limited real-world interaction. Tool learning addresses these gaps by enabling models to call external tools across four stages: task planning, tool selection, tool…

- **[Text-Residual Visual Token Pruning for Efficient Vision-Language Models via Reinforcement Learning](https://arxiv.org/abs/2612.10406v1)**
  - *Huawei Ji, Junran Zhang, Baixi Chen et al.*
  - `2026-12-07`
  - Visual token pruning is an important approach to accelerating vision--language models (VLMs). Most existing training-free methods use fixed heuristics to estimate token importance, but their effectiveness varies substantially across architectures and compression budgets. To addre…

- **[TradeCraft: What Decision Processes Set Profitable Trading Agents Apart?](https://arxiv.org/abs/2612.09395v1)**
  - *Zhengnan Guo, Yanmei Gu, Chikang Wang et al.*
  - `2026-12-06`
  - As large language models (LLMs) increasingly operate through agent harnesses that support planning, tool use, and long-horizon execution, evaluating models through static financial tasks provides an incomplete account of their decision-making capabilities. We introduce TradeCraft…

- **[RELAY: A Benchmark for Evaluating the Remediation Value of AI-Generated Security Reports](https://arxiv.org/abs/2612.09971v1)**
  - *Sihab Howlader, Md Shohel Arman*
  - `2026-12-06`
  - AI tools now find security bugs faster than they can be fixed, and the report a finder writes is often the only information the engineer or model repairing the bug receives. Whether such reports actually enable repair is largely unmeasured. We introduce RELAY, a benchmark that sc…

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

- **[Persona Lives in the Window: Activation Forgets, Text Remembers](https://arxiv.org/abs/2612.09642v1)**
  - *Changshen Han*
  - `2026-12-06`
  - When a conversational persona slides, where does the slide live: in a hidden state the model carries forward, or in the text of the window itself? We answer by intervention, and the answer is the window. Force applied to the activations leaves no vector-specific trace and is forg…

- **[Grounding the Translation of Instruction Data in a Term Bank: 1.5 Million Icelandic Conversations](https://arxiv.org/abs/2612.09840v1)**
  - *Hafsteinn Einarsson*
  - `2026-12-06`
  - Of the English conversations in Dolci-Instruct-SFT, the supervised fine-tuning data of OLMo 3, we translate the 1.5 million whose first prompt is not repeated into Icelandic with an open-weight model, and release the result. Icelandic coins its own technical terms rather than bor…


## Finance  (151)

### AAAI

- **[D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies](https://arxiv.org/abs/2511.16590)**
  - *Sen Chen, Tong Zhao, Yi Bin et al.*
  - **AAAI 2025** · `2025-11-20`
  - Developing intelligent agents capable of operating a wide range of Graphical User Interfaces (GUIs) with human-level proficiency is a key milestone on the path toward Artificial General Intelligence. While most existing datasets and benchmarks for training and evaluating GUI agen…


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

- **[Verifiable CryptoNets: Proving Neural-Network Inference on Encrypted Data](https://arxiv.org/abs/2612.12546v1)**
  - *Ignacio Cascudo, Anamaria Costache, Daniele Cozzo et al.*
  - **ICML** · `2026-12-08`
  - Machine Learning as a Service (MLaaS) is increasingly used in sensitive domains such as medical diagnosis and financial decisions. In such settings, a client needs two guarantees from an untrusted provider: confidentiality of its inputs and integrity of the outputs, i.e., assuran…


### KDD

- **[Passing the Turing Test on Screen: A Benchmark for Mobile GUI Agent Humanization](https://doi.org/10.1145/3770855.3817471)**
  - *Jiachen Zhu, Ling-Yu Yang, Shan Rong et al.*
  - **KDD 2026** · `2026-08-08`
  - The rise of autonomous GUI agents has triggered adversarial countermeasures from digital platforms, yet existing research prioritizes utility and robustness over the critical dimension of anti-detection. We argue that for agents to survive in human-centric ecosystems, they must e…


### ACL

- **[Availability-Adaptive Scheduling for Collaborative Edge Domain Adaptation under Intermittent Participation](https://arxiv.org/abs/2612.13278v1)**
  - *Stefan Behfar*
  - **ACL** · `2026-12-08`
  - Language models at the edge must learn new knowledge, such as a bank's internal code, that appears in some branches at different times. We study three problems that block this learning. (1) Knowledge exists only in local records: public-prior methods such as CrossLM transfer publ…

- **[Distributed Natural Policy Gradient Primal-Dual Methods for Constrained Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.10422v1)**
  - *Chenhua Fan, Xuanyu Cao, Honghao Wei*
  - **ACL** · `2026-12-07`
  - Multi-agent systems arise in many real-world applications, including connected vehicles, robot teams, and wireless networks. Distributed reinforcement learning enables agents in these systems to learn coordinated policies using local observations and communication with their neig…

- **[A3: Android Agent Arena for Mobile GUI Agents with Essential-State Procedural Evaluation](https://arxiv.org/abs/2501.01149)**
  - *Yuxiang Chai, Shun-Ye Tang, Han Xiao et al.*
  - **ACL 2025** · `2025-01-02`
  - The advancement of Large Language Models (LLMs) and Multimodal Large Language Models (MLLMs) has catalyzed the development of mobile graphic user interface (GUI) AI agents, which is designed to autonomously perform tasks on mobile devices. However, a significant gap persists in m…


### EMNLP

- **[MobileGym: A Verifiable and Highly Parallel Simulation Platform for Mobile GUI Agent Research](https://arxiv.org/abs/2605.26114)**
  - *Di Wu, Ruitao Hao, Hai-Yang Wang et al.*
  - **EMNLP 2026** · `2026-05-25`
  - We present MobileGym, a browser-hosted, lightweight, fully controllable environment for everyday mobile use, targeting interaction fidelity without replicating proprietary backends. It enables two capabilities previously out of reach for everyday apps: verifiable outcome signals…


### Other / arXiv

- **[DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer](https://arxiv.org/abs/2612.12225)**
  - *Haoxiang Rao, Kailai Feng, Yuxiang Wei et al.*
  - 🤗 Featured · `2026-12-08`

- **[What Do Extra LLM Calls Buy? A Break-Even Analysis of Voting, Discussion, and Cascades in Financial Numerical QA](https://arxiv.org/abs/2612.13402v1)**
  - *Haoxuan Zhu, Guofeng He, Ruolin Peng et al.*
  - `2026-12-08`
  - Voting, multi-agent discussion, and cheap-first cascades trade API cost for accuracy in large language model (LLM) applications. Prior comparisons count calls or tokens, or price errors only for model and cascade choice, yet a deployment pays both for API calls and for fixing rem…

- **[Learning to Cooperate with Emergent Reputation and Consequence Reasoning](https://arxiv.org/abs/2612.12999v1)**
  - *Tianyu Ren, Xuan Yao, Yujie He et al.*
  - `2026-12-08`
  - Indirect reciprocity provides a theoretical foundation for cooperation, wherein individuals build reputations that shape future interactions. Recent work combines reinforcement learning with reputation systems to study cooperation dynamics, but assumes predetermined norms for ass…

- **[Noesis: Enterprise Knowledge Retrieval Without Confabulation -- Conversations, Cross-Domain Synthesis, and Numerical Reasoning at Any Model Scale](https://arxiv.org/abs/2612.13449v1)**
  - *Nicola Cogotti*
  - `2026-12-08`
  - We evaluate Noesis, a production deterministic-first retrieval system, on the four regimes where enterprise RAG actually runs: multi-turn conversations, cross-domain synthesis across separately maintained knowledge bases, numerical reasoning over financial documents, and grounded…

- **[Recovery, Transfer and Forgetting with On-Policy Distillation](https://arxiv.org/abs/2612.13544v1)**
  - *Ashutosh Adhikari, Florian Strub, Tom Hosking*
  - `2026-12-08`
  - On-policy distillation (OPD) is a crucial part of modern language model post-training, allowing practitioners to combine multiple experts into a single model and to train performant small models by distilling from larger teachers.   Yet little is known about what a student actual…

- **[Match While Alive: A Survival View of On-Policy Trajectory Distillation](https://arxiv.org/abs/2612.12553v1)**
  - *Xinyang Liu, Tiansheng Wen, Zhengyuan Yang et al.*
  - `2026-12-08`
  - On-policy distillation (OPD) brings teacher supervision to student-generated prefixes, but its continued availability does not ensure that it remains equally relevant along each trajectory. Our analysis reveals differences in teacher recoverability across trajectories, while vani…

- **[Variance-Restored Associative Right-Whitening for Continual Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2612.12461v1)**
  - *YongShun Wang, Yong Ma*
  - `2026-12-08`
  - Rehearsal-free continual low-rank adaptation (LoRA) of large language models (LLMs) with static backbone merging must curb forgetting without eroding foundational skills such as mathematical reasoning. Parameter-space heuristics ignore historical input geometry, whereas dense inp…

- **[Graph-Aware Subspace Clustering for Near-Infrared Spectrometer Analysis](https://arxiv.org/abs/2612.12687v1)**
  - *David Biun, Bryn King, Kieran Brown et al.*
  - `2026-12-08`
  - Near-infrared imaging spectrometers are critical instruments for planetary and Earth-observing missions, generating high-dimensional data with complex, nonlinear spectra. Extracting physical meaning, like mineralogy, from these data remains an operational challenge for aerospace…

- **[Performance as a Path: Function-on-Scalar and Scalar-on-Function Regression for Comparing Trading-Strategy Backtest Paths](https://arxiv.org/abs/2612.13072v1)**
  - *Krzysztof Ozimek*
  - `2026-12-08`
  - Standard - or more modern, probabilistic - strategy evaluation compresses an entire backtest into a handful of scalar statistics (performance measures), or random variables built around them, discarding information about a strategy's own performance trajectory, and about how two…

- **[Parallel Constraint Solvers in Practice: Non-Linear Scaling and Prediction Barriers](https://arxiv.org/abs/2612.12967v1)**
  - *Alessio Pellegrino, Jacopo Mauro*
  - `2026-12-08`
  - Modern constraint solvers increasingly exploit multi-core architectures through internal parallel search and diversification. However, additional cores do not necessarily improve performance, and it remains unclear whether the instances that benefit from parallel execution can be…

- **[Learning tilt intensity and direction in end-to-end portfolio optimization with dual-space governance](https://arxiv.org/abs/2612.12578v1)**
  - *Huijia Wang, Angelos Stefanidis, Zhengyong Jiang et al.*
  - `2026-12-08`
  - End-to-end portfolio optimization trains on a decision loss, so training should decide a portfolio's tilt intensity and direction. The former is how far it tilts from reference weights; the latter, which stocks it overweights. However, if the network outputs only a return signal,…

- **[The Fundamental Matrix: Diversification, the Square-Root Formula, and Manifolds of Constant Risk](https://arxiv.org/abs/2612.13479v1)**
  - *Christiane Scholl, Joachim Paulusch*
  - `2026-12-08`
  - Aggregating risk capital with the square-root formula and a matrix of tail correlations is standard in insurance regulation and banking, but the formula is exact only in special cases such as elliptical risks. We describe the diversification structure of a portfolio by its manifo…

- **[Laplacian Moment Features for Graph Neural Networks with Applications to Telecommunications Fraud Detection](https://arxiv.org/abs/2612.12686v1)**
  - *Satoshi Kanno, Hiroki Goto, Yoshi-aki Shimada et al.*
  - `2026-12-08`
  - Graph neural networks (GNNs) have achieved strong performance on graph-structured data, but standard message-passing architectures can struggle to distinguish structures with similar local neighborhoods. We introduce finite-power Laplacian moments derived from the Hodge Laplacian…

- **[AI Agents Are Not Agents: A Research Agenda for Fiduciary Duties and Accountability in AI Delegation](https://arxiv.org/abs/2612.11930v1)**
  - *Inyoung Cheong, Wenyue Hua, Julie Zhang et al.*
  - `2026-12-07`
  - From lawyers to real estate brokers, delegation from principals to agents is ubiquitous in human society. Fiduciary principles have long governed entrusted discretion in human relationships, protecting those vulnerable to their agents' abuse. Earlier proposals in legal scholarshi…

- **[The Evolution of the Artificial Pin Factory: Selection Spreads a Division of Labor Among Large Language-Model Agents Where It Pays](https://arxiv.org/abs/2612.11587v1)**
  - *Kevin Vallier, Alejandro Bernardin, Kaveh Pourvand et al.*
  - `2026-12-07`
  - Our hopes of aligning AI agents with human goals increasingly depend on how their interactions with one another are organized. Yet the organization of AI-to-AI networks will be too complex to design directly. Any viable solution to the alignment problem would have to rely to a ve…

- **[Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration](https://arxiv.org/abs/2612.11426v1)**
  - *Yuanyu Fu, Ruicheng Ma, Yuyuan Feng et al.*
  - `2026-12-07`
  - Large Language Model (LLM)-based agents struggle with complex, long-horizon tasks due to bounded context windows, narrow reasoning trajectories, and limited self-correction. Multi-agent systems address these limitations through collaborative intelligence, defined as the system-le…

- **[Beyond the Final IC: Recording and Benchmarking the Process of LLM Alpha Mining with QBX](https://arxiv.org/abs/2612.10760v1)**
  - *Yichong Bai, Qi Wang, Zheng Xing et al.*
  - `2026-12-07`
  - Benchmarks of LLM alpha mining score one dimension: the quality of the signal an agent ends with. How the agent got there is rarely recorded: what it tried, what failed and why, what it cost, how much was repeated, how the winner was chosen, and whether the winner can be executed…

- **[CADS-Eval: A Quality Evaluation Framework for Chinese Ambient Digital Scribing](https://arxiv.org/abs/2612.10545v1)**
  - *Jichao Xiong, Shuqing Luo, Feng Zheng et al.*
  - `2026-12-07`
  - Considering Chinese linguistic features and clinical documentation standards, this study proposes a novel multidimensional evaluation framework for Ambient Digital Scribing (ADS) in real-world Chinese clinical settings. It establishes a clinical text-oriented indicator system and…

- **[DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](https://arxiv.org/abs/2612.10884v1)**
  - *Dongyang Fan, Alex Gronskiy, JP Vasseur et al.*
  - `2026-12-07`
  - We present a large-scale study of agentic memory on $\textbf{DejaVuBench}$, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API workflows, operational ticketing, algorithmic optimization, and software engineering. We evaluate two forms…

- **[Finance Last Exam: Can Frontier Agents Survive Senior Review on Practitioner-Built Financial Work?](https://arxiv.org/abs/2612.10511v1)**
  - *Han Wu, Lu Zhang, Jihao Gu et al.*
  - `2026-12-07`
  - As frontier AI agents advance on financial QA and structured workbook tasks, maintaining benchmark headroom while staying grounded in real-world economic work remains a central challenge; we show that forward, first-principles construction -- faithfully reproducing core instituti…

- **[Which Tool Writes the Bytes? Measuring How AI Agents Produce PDF Documents](https://arxiv.org/abs/2612.10139v1)**
  - *Xingyu Shen, Ankit Raj, Huaiyu Guo et al.*
  - `2026-12-07`
  - Byte-level forensics of an AI agent's PDF sees mostly its writer (library, tool or code), not the model. We ran nine models as coding agents in five sandbox images, asking for whole documents, filled templates and new or edited versions of public issuer samples. We read the write…

- **[Two-Stage Classification of Bank Transaction with Decision Trees and MLP-Mixer](https://arxiv.org/abs/2612.10174v1)**
  - *Risako Oh, Hanhua Zhu, Hiroyuki Tanaka et al.*
  - `2026-12-07`
  - Automatic classification of bank transactions is essential for understanding customer behavior and enabling fraud prevention, risk reduction, and tailored financial services. However, this task faces significant challenges including numerous categories and varying vocabularies ac…

- **[Fractional distributions and polynomially tilted stable law](https://arxiv.org/abs/2612.12082v1)**
  - *Stephen H. Lihn*
  - `2026-12-07`
  - Fractional distribution families can be organized around the polynomially tilted positive stable variable. We give an explicit parameter mapping for fractional gamma and fractional chi variables, relating degrees of freedom to the polynomial tilt exponent. A reciprocal transforma…

- **[Asymmetric Temporal Modulation Distillation for Streaming Multi-Frame Infrared Small Target Detection](https://arxiv.org/abs/2612.10663v2)**
  - *Xiang Zhou, Ruojing Li, Yingqian Wang et al.*
  - `2026-12-07`
  - Multi-frame infrared small target (MIRST) detection requires both effective use of temporal evidence to distinguish dim targets from dynamic clutter and efficient frame-wise inference for practical deployment. Temporal-window methods preserve fine-grained evidence but require mul…

- **[Pointwise Resilient Learning](https://arxiv.org/abs/2612.12196v1)**
  - *Amanda Igwe, Ignacio Boero, Alejandro Ribeiro*
  - `2026-12-07`
  - Standard learning approaches grounded in Statistical Risk Minimization (SRM) optimize overall expected performance, but provide limited safeguards against worst-case or per-sample losses, especially under label noise or input corruption. We propose Pointwise Resilient Learning (P…

- **[Cost-aware inventory control in RFQ markets](https://arxiv.org/abs/2612.10372v1)**
  - *Nalin Dhiman, Kritika Thakur*
  - `2026-12-07`
  - Inventory intervention links a dealer's current exposure to future quoting opportunities and trading costs. We develop a self-financing framework that treats inventory as a controlled walker and evaluates partial exchange resets through continuation values. We then isolate the co…

- **[Bounds on Trading Exposure in Event Contracts: Position Limits, Accountability Levels, and Incentives to Influence Outcomes](https://arxiv.org/abs/2612.10349v1)**
  - *Maksym Nechepurenko*
  - `2026-12-07`
  - A trader's expected settlement gain from influencing the outcome of a binary event contract depends on the number of contracts held. An exchange may instead express its position controls in dollars at risk. We compare published controls and derive the quantities permitted by stak…

- **[HybridSR: Efficiently Guiding Search-based Symbolic Regression](https://arxiv.org/abs/2612.12051v1)**
  - *Henrik Voigt, Maurice Wenig, Michael Habeck et al.*
  - `2026-12-07`
  - Symbolic regression aims to discover mathematical equations from data. While numerous search strategies exist, none is best on every task. Prior attempts to combine strategies rely on rigid, statically configured pipelines. Conversely, recent LLM approaches predominantly generate…

- **[Data-Aware Inductive Miner (Extended Version)](https://arxiv.org/abs/2612.11704v1)**
  - *Margarida Ferreira, Inês Lynce, Ruben Martins et al.*
  - `2026-12-07`
  - Modeling and analyzing data-dependent dynamic systems is a fundamental problem in AI, with applications spanning planning, verification, business process management, and process mining. A central task in this setting is process discovery, which aims at automatically synthesizing…

- **[Make no mistakes: Autonomous companies in the wild](https://arxiv.org/abs/2612.11474v1)**
  - *Spencer Sunwoo Hong, Sagar Chethan Kumar*
  - `2026-12-07`
  - Companies run autonomously by agents are no longer hypothetical. Because compute can now multiply companies, we expect them to compete for human demand. Winning in the market then becomes a test of a model's capabilities as both a visionary and a manager. We ran seven such compan…

- **[Can Area and Delay Feedback Improve Four-Run Logic Synthesis?](https://arxiv.org/abs/2612.11467v1)**
  - *Zixin Jia, Chengzhu Zhang*
  - `2026-12-07`
  - A designer with four synthesis attempts can commit to four recipes in advance or use the first two outcomes to choose the last two. We tested both strategies on mapped area-delay product (ADP). We fitted the policies on 19 OpenABC-D circuits and evaluated them on 23 circuits from…

- **[JudgeFolio: Weighting LLM Judges Like a Portfolio with Training Priors Across Labeling Budgets](https://arxiv.org/abs/2612.10937v1)**
  - *Chao Li, Yong Guan, Yingying Yu et al.*
  - `2026-12-07`
  - LLM judges that label items in place of human annotators are usually weighted equally, or by their accuracy on a few hand-labeled items. We cast judge weighting as a portfolio problem. Each judge is an asset whose return on an item is its correctness (1 or 0) minus the chance lev…

- **[Coding2Anything](https://arxiv.org/abs/2612.11844v1)**
  - *Ke Wang, Jingtong Tan, Chengyu Shen et al.*
  - `2026-12-06`
  - Coding agents are extending code generation beyond software development into media production, interactive world building, and physical control. Across these settings, generated code specifies how a result is produced by defining which operations domain tools perform, in what ord…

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

- **[Financial Forecasting from Documents Under a Fixed Inference Budget](https://arxiv.org/abs/2612.09951v1)**
  - *Sebastian Böhler*
  - `2026-12-06`
  - This report describes our system for Track 4 of the Agenthon 2026 forecasting competition, where we placed 2nd of 63 teams. For each company or economic series in a question, the agent has to predict a value, give a 90% interval and quote the documents it uses as evidence. All te…

- **[Environmental, Social, and Governance-aware portfolio investing in the presence of the risk-free asset and cardinality constraint](https://arxiv.org/abs/2612.09652v1)**
  - *Przemysław Juszczuk, Ignacy Kaliszewski, Janusz Miroforidis*
  - `2026-12-06`
  - In the financial research community, the need to consider more aspects than return and risk, such as dividends, liquidity, and social responsibility, was noticed early. In particular, the popularity of environmental, social, and governance responsible investment has considerably…

- **[Now, Not Next: Current-Correctness Supervision for Adaptive Computation](https://arxiv.org/abs/2612.09641v1)**
  - *Yan Mu, Weixin Guan, Fuchun Lin*
  - `2026-12-06`
  - Language models operating with fixed network depths or predefined reasoning budgets may expend additional computation even after obtaining correct answers. Adaptive stopping aims to improve the accuracy-latency trade-off, yet a fundamental question remains: does effective stoppin…

- **[When Better AI Negotiators Make Worse Markets](https://arxiv.org/abs/2612.11839v1)**
  - *Mikayel Sukiasyan*
  - `2026-12-06`
  - As AI agents become capable enough to take over economically meaningful decisions, some of the central challenges of delegation will be economic rather than technological. Delegates must obtain information from principals who have their own incentives over the outcomes that infor…

- **[One Order, One Vote: How GRPO's Reward Normalization Reweights an Execution Desk, Measured Exactly](https://arxiv.org/abs/2612.09851v1)**
  - *Nilay Tiwari*
  - `2026-12-06`
  - Reinforcement learning is widely used in quantitative finance, from execution and market making to hedging and LLM agents. Group Relative Policy Optimization (GRPO) standardizes rewards within each training instance before every update. We show that this default quietly changes w…

- **[SHIBA: Benchmarking In-Database ML Inference over Images and Relational Data](https://arxiv.org/abs/2612.09408v1)**
  - *Douglass Oscarson, Jaykumar Tandel, Lulu Xie et al.*
  - `2026-12-06`
  - Emerging applications such as identity-document fraud detection require SQL queries that invoke machine learning inference over image data and tabular metadata together, nesting predictions in SELECT, WHERE, HAVING, and ORDER BY clauses. Modern database systems support such workl…


---
*Generated 2026-12-09 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
