# Daily Paper Digest — 2026-12-25 (Friday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**591 unique papers** (738 topic-entries — cross-topic papers counted once per category)

---

## Agent  (444)

### AAAI

- **[Prune4Web: DOM Tree Pruning Programming for Web Agent](https://arxiv.org/abs/2511.21398)**
  - *Jia-Yuan Zhang, Kai-Quan Chen, Zhi-Hao Lu et al.*
  - **AAAI 2025** · `2025-11-26`
  - Web automation uses intelligent agents to perform high-level tasks by mimicking human interactions with webpages. Despite recent advances in LLM-based web agents, efficiently navigating complex, real-world webpages remains challenging due to massive DOM structures (10,000 ~ 100,0…


### NeurIPS

- **[How to Train Your LLM Web Agent: A Statistical Diagnosis](https://arxiv.org/abs/2507.04103)**
  - *Dheeraj Vattikonda, Santhoshi Ravichandran, Emiliano Penaloza et al.*
  - **NeurIPS 2025** · `2025-07-05`
  - LLM-based web agents have recently made significant progress, but much of it has occurred in closed-source systems, widening the gap with open-source alternatives. Progress has been held back by two key challenges: first, a narrow focus on single-step tasks that overlooks the com…

- **[Mind2Web 2: Evaluating Agentic Search with Agent-as-a-Judge](https://arxiv.org/abs/2506.21506)**
  - *Boyu Gou, Zan-Ming Huang, Yu-Ting Ning et al.*
  - **NeurIPS 2025** · `2025-06-26`
  - Agentic search such as Deep Research systems-where agents autonomously browse the web, synthesize information, and return comprehensive citation-backed answers-represents a major shift in how users interact with web-scale information. While promising greater efficiency and cognit…

- **[Embodied Web Agents: Bridging Physical-Digital Realms for Integrated Agent Intelligence](https://arxiv.org/abs/2506.15677)**
  - *Yi-Ning Hong, Rui Sun, Bing-Xuan Li et al.*
  - **NeurIPS 2025** · `2025-06-18`
  - AI agents today are mostly siloed - they either retrieve and reason over vast amount of digital information and knowledge obtained online; or interact with the physical world through embodied perception, planning and action - but rarely both. This separation limits their ability…

- **[MLE-STAR: Machine Learning Engineering Agent via Search and Targeted Refinement](https://arxiv.org/abs/2506.15692)**
  - *Jae-Hyun Nam, Jinsung Yoon, Jie-Feng Chen et al.*
  - **NeurIPS 2025** · `2025-05-27`
  - Agents based on large language models (LLMs) for machine learning engineering (MLE) can automatically implement ML models via code generation. However, existing approaches to build such agents often rely heavily on inherent LLM knowledge and employ coarse exploration strategies t…

- **[AutoData: A Multi-Agent System for Open Web Data Collection](https://arxiv.org/abs/2505.15859)**
  - *Tian-Yi Ma, Yi-Yue Qian, Zhe-Yuan Zhang et al.*
  - **NeurIPS 2025** · `2025-05-21`
  - The exponential growth of data-driven systems and AI technologies has intensified the demand for high-quality web-sourced datasets. While existing datasets have proven valuable, conventional web data collection approaches face significant limitations in terms of human effort and…

- **[WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks](https://arxiv.org/abs/2504.18575)**
  - *I. Evtimov, Arman Zharmagambetov, Aaron Grattafiori et al.*
  - **NeurIPS 2025** · `2025-04-22`
  - Autonomous UI agents powered by AI have tremendous potential to boost human productivity by automating routine tasks such as filing taxes and paying bills. However, a major challenge in unlocking their full potential is security, which is exacerbated by the agent's ability to tak…

- **[AgentDAM: Privacy Leakage Evaluation for Autonomous Web Agents](https://arxiv.org/abs/2503.09780)**
  - *Arman Zharmagambetov, Chuan Guo, I. Evtimov et al.*
  - **NeurIPS 2025** · `2025-03-12`
  - Autonomous AI agents that can follow instructions and perform complex multi-step tasks have tremendous potential to boost human productivity. However, to perform many of these tasks, the agents need access to personal information from their users, raising the question of whether…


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

- **[Mathformer: Controlled Agentic Reasoning for Real-world Autoformalization](https://arxiv.org/abs/2612.39160v1)**
  - *Danilo Gusicuma, Lan Zhang, Xin Quan et al.*
  - **ICML** · `2026-12-23`
  - Mathematical proofs are mostly communicated in textbooks and papers, where a single argument can depend on definitions introduced several sections earlier, results cited from other work, and intermediate steps left to the reader. Autoformalizing such a proof requires reconstructi…

- **[CVE-Bench: A Benchmark for AI Agents' Ability to Exploit Real-World Web Application Vulnerabilities](https://arxiv.org/abs/2503.17332)**
  - *Yuxuan Zhu, Antony Kellermann, Dylan Bowman et al.*
  - **ICML 2025** · `2025-03-21`
  - Large language model (LLM) agents are increasingly capable of autonomously conducting cyberattacks, posing significant threats to existing applications. This growing risk highlights the urgent need for a real-world benchmark to evaluate the ability of LLM agents to exploit web ap…

- **[SafeArena: Evaluating the Safety of Autonomous Web Agents](https://arxiv.org/abs/2503.04957)**
  - *Ada Defne Tur, Nicholas Meade, Xing Han Lù et al.*
  - **ICML 2025** · `2025-03-06`
  - LLM-based agents are becoming increasingly proficient at solving web-based tasks. With this capability comes a greater risk of misuse for malicious purposes, such as posting misinformation in an online forum or selling illicit substances on a website. To evaluate these risks, we…


### ICLR

- **[Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions](https://arxiv.org/abs/2612.37726v1)**
  - *Mona Schirmer, Edward Eichhorn, Metod Jazbec et al.*
  - **ICLR** · `2026-12-22`
  - LLMs now assist with every stage of AI research, from ideation and implementation to literature search and writing, and fully automated AI scientists seem within reach. But to what extent do LLMs already shape the choices of human researchers? We extract the research idea (proble…

- **[Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory](https://arxiv.org/abs/2508.09736)**
  - *Lin Long, Yi-Cheng He, Wen-Song Ye et al.*
  - **ICLR 2025** · `2025-08-13`
  - We introduce M3-Agent, a novel multimodal agent framework equipped with long-term memory. Like humans, M3-Agent can process real-time visual and auditory inputs to build and update episodic and semantic memories, gradually accumulating world knowledge. Its memory is organized in…

- **[WebWatcher: Breaking New Frontier of Vision-Language Deep Research Agent](https://arxiv.org/abs/2508.05748)**
  - *Xin-Yu Geng, Peng Xia, Zhen Zhang et al.*
  - **ICLR 2025** · `2025-08-07`
  - Web agents such as Deep Research have demonstrated superhuman cognitive abilities, capable of solving highly challenging information-seeking problems. However, most research remains primarily text-centric, overlooking visual information in the real world. This makes multimodal De…

- **[OpenAgentSafety: A Comprehensive Framework for Evaluating Real-World AI Agent Safety](https://arxiv.org/abs/2507.06134)**
  - *Sanidhya Vijayvargiya, Aditya Bharat Soni, Xuhui Zhou et al.*
  - **ICLR 2025** · `2025-07-08`
  - Recent advances in AI agents capable of solving complex, everyday tasks, from scheduling to customer service, have enabled deployment in real-world settings, but their possibilities for unsafe behavior demands rigorous evaluation. While prior benchmarks have attempted to assess a…


### CVPR

- **[Learning to Adapt: Self-Improving Web Agent via Cognitive-Aware Exploration](https://arxiv.org/abs/2605.31365)**
  - *Wei-Le Chen, Bing-Chen Miao, Qi-Fan Yu et al.*
  - **CVPR 2026** · `2026-05-29`
  - Recent advances in Multimodal Large Language Models (MLLMs) have led to promising progress in web agents. However, existing web agents often rely on handcrafted execution pipelines or expensive expert trajectories, limiting their adaptability to complex, dynamic environments. To…

- **[Ego2Web: A Web Agent Benchmark Grounded in Egocentric Videos](https://arxiv.org/abs/2603.22529)**
  - *Shoubin Yu, Lei Shu, Antoine Yang et al.*
  - **CVPR 2026** · `2026-03-23`
  - Multimodal AI agents are increasingly automating complex real-world workflows that involve online web execution. However, current web-agent benchmarks suffer from a critical limitation: they focus entirely on web-based interaction and perception, lacking grounding in the user’s r…


### ACL

- **[Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](https://arxiv.org/abs/2612.41406v1)**
  - *Mehmet Iscan*
  - **ACL** · `2026-12-24`
  - Large language model (LLM) coding agents retrieve records of earlier issues as memory. An unsuitable record can make an agent fail tasks it would solve alone. For agents with memory, known guarantees hold in expectation or with high probability, not in every run. In this study, a…

- **[Scout: Knowledge-Grounded, Telemetry-Gated Multi-Agent Bug Finding for a Production DBMS](https://arxiv.org/abs/2612.40654v1)**
  - *Jyoti Leeka*
  - **ACL** · `2026-12-24`
  - Large database management systems accumulate faults across query optimization, execution, storage, recovery, and cloud-service boundaries. Synthetic testing provides executable oracles, while production telemetry shows customer exposure, but neither alone connects a suspicious im…

- **[Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection](https://arxiv.org/abs/2612.40396v1)**
  - *Wei Ma*
  - **ACL** · `2026-12-24`
  - LLM agents act through tools, making them targets for indirect prompt injection: an attacker hides an instruction in content the agent reads, and the agent runs it. Measuring robustness faces a test-oracle problem: no automatic criterion says what the agent should do with an inje…

- **[Evolving Agent Expertise from Conversational Feedback](https://arxiv.org/abs/2612.41207v1)**
  - *Changyue Wang, Runzhong Qiao, Qingyao Ai et al.*
  - **ACL** · `2026-12-24`
  - Deployed Large Language Model (LLM) agents accumulate extensive interaction logs in which user feedback implicitly signals where and how the model should improve. Learning from such feedback is difficult because the signal is both weak and mixed. It is weak because it arrives as…

- **[Clarification Timing under a Fixed Search Budget](https://arxiv.org/abs/2612.41080v1)**
  - *Zhimei Chen, Mu Chen*
  - **ACL** · `2026-12-24`
  - Top-leading solutions for deep search let an agent issue many searches on behalf of a user and return a grounded answer, and increasingly let it ask a clarifying question when a request admits several readings. The agent must then decide when to ask: before the first search, or a…

- **[NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents](https://arxiv.org/abs/2612.39541v1)**
  - *NextDuplex Team, Zheqian Chen, Jiaqiang Hong et al.*
  - **ACL** · `2026-12-23`
  - Telephone customer-service agents operate over narrowband channels with background bystander speech, mid-utterance pauses, overlapping turns, and strict real-time latency budgets. Isolated module tests miss real-time cross-module interactions, while adaptive multi-turn simulation…

- **[S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor](https://arxiv.org/abs/2612.39510v1)**
  - *Yifei Xu, Rakshanda Agarwal, Leonardo de Oliveira Nunes et al.*
  - **ACL** · `2026-12-23`
  - Verifiers are essential for scaling autonomous agents through reinforcement learning, test-time scaling, data synthesis, and evaluation, yet manually authoring them across open-ended environments does not scale. Generating verifiers without ground truth poses two coupled challeng…

- **[The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains](https://arxiv.org/abs/2612.39507v1)**
  - *Fidian Team, Ahmad Beirami, Mert Cemri et al.*
  - **ACL** · `2026-12-23`
  - Frontier agent leaderboards and optimization pipelines assume that official benchmark verifiers accurately measure task success. We test this assumption across 20 frontier agent benchmarks and 17 frontier models over ~50,000 rollouts, introducing a reference Oracle (agentic verif…

- **[maPO-Exec: An Execution Ontology for Efficient Multi-Agent Plan Execution and Fault Diagnosis](https://arxiv.org/abs/2612.38064v1)**
  - *Bharath Muppasani, Biplav Srivastava, Vignesh Narayanan*
  - **ACL** · `2026-12-22`
  - Plans for multi-robot systems are computed using idealized models of both the robot and the environment, but they are executed by physical robots that turn and drive at different speeds in dynamic environments, and sometimes fail. The team must find out what went wrong when a rob…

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

- **[Benchmarking Web Agent Safety under E-commerce Deceptive Interfaces](https://arxiv.org/abs/2606.13686)**
  - *Zijing Shi, Meng Fang, Ling Chen*
  - **ACL 2026** · `2026-04-26`
  - As autonomous web agents are increasingly deployed to perform real-world tasks, ensuring their safety has become a critical concern. In this work, we study web agent behavior under realistic deceptive interfaces in the e-commerce domain. We introduce WebDecept, a lightweight and…

- **[WebUncertainty: Dual-Level Uncertainty Driven Planning and Reasoning For Autonomous Web Agent](https://arxiv.org/abs/2604.17821)**
  - *Ling-Feng Zhang, Yongan Sun, Jinpeng Hu et al.*
  - **ACL 2026** · `2026-04-20`
  - Recent advancements in large language models (LLMs) have empowered autonomous web agents to execute natural language instructions directly on real-world webpages. However, existing agents often struggle with complex tasks involving dynamic interactions and long-horizon execution…

- **[ACE-Router: Generalizing History-Aware Routing from MCP Tools to the Agent Web](https://arxiv.org/abs/2601.08276)**
  - *Zhi-Yuan Yao, Zi-Shan Xu, Yi-Fu Guo et al.*
  - **ACL 2026** · `2026-01-13`
  - With the rise of the Agent Web and Model Context Protocol (MCP), the agent ecosystem is evolving into an open collaborative network, exponentially increasing accessible tools. However, current architectures face severe scalability and generality bottlenecks. To address this, we p…

- **[InfiniteWeb: Scalable Web Environment Synthesis for GUI Agent Training](https://arxiv.org/abs/2601.04126)**
  - *Zi-Yun Zhang, Ze-Zhou Wang, Xiao-Yi Zhang et al.*
  - **ACL 2026** · `2026-01-07`
  - GUI agents that interact with graphical interfaces on behalf of users represent a promising direction for practical AI assistants. However, training such agents is hindered by the scarcity of suitable environments. We present InfiniteWeb, a system that automatically generates fun…

- **[WebAnchor: Anchoring Agent Planning to Stabilize Long-Horizon Web Reasoning](https://arxiv.org/abs/2601.03164)**
  - *Xin-Miao Yu, Li-Wen Zhang, Xiao-Cheng Feng et al.*
  - **ACL 2026** · `2026-01-06`
  - Large Language Model(LLM)-based agents have shown strong capabilities in web information seeking, with reinforcement learning (RL) becoming a key optimization paradigm. However, planning remains a bottleneck, as existing methods struggle with long-horizon strategies. Our analysis…

- **[Web Fraud Attacks Against LLM-Driven Multi-Agent Systems](https://arxiv.org/abs/2509.01211)**
  - *De-Zhang Kong, Hujin Peng, Yi-Lun Zhang et al.*
  - **ACL 2025** · `2025-09-01`
  - With the proliferation of LLM-driven multi-agent systems (MAS), the security of Web links has become a critical concern. Once MAS is induced to trust a malicious link, attackers can use it as a springboard to expand the attack surface. In this paper, we propose Web Fraud Attacks,…

- **[WebWalker: Benchmarking LLMs in Web Traversal](https://arxiv.org/abs/2501.07572)**
  - *Jialong Wu, Wen-Biao Yin, Yong Jiang et al.*
  - **ACL 2025** · `2025-01-13`
  - Retrieval-augmented generation (RAG) demonstrates remarkable performance across tasks in open-domain question-answering. However, traditional search engines may retrieve shallow content, limiting the ability of LLMs to handle complex, multi-layered information. To address it, we…

- **[Browsing Like Human: A Multimodal Web Agent with Experiential Fast-and-Slow Thinking](https://aclanthology.org/2025.acl-long.697.pdf)**
  - *Hao-Hao Luo, Jia-Yi Kuang, Wei Liu et al.*
  - **ACL 2025**
  - Automating web navigation which aims to build a web agent that follows user instructions to complete tasks like booking flights by inter-acting with websites, has received increasing attention due to its practical value. Although existing web agents are mostly equipped with visua…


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
  - *Zhi-Wei Li, Yong Hu*
  - **EMNLP 2026** · `2026-06-07`
  - Agent skills extend language-model agents with task-specific procedures, scripts, and references, but the tasks and environments they target continually change. Existing methods improve skills in bounded runs and retain only the final artifact, discarding the decision history tha…

- **[K-BrowseComp: A Web Browsing Agent Benchmark Grounded in Korean Contexts](https://arxiv.org/abs/2606.02404)**
  - *Na-Hyun Lee, Dongkeun Yoon, Guijin Son et al.*
  - **EMNLP 2026** · `2026-06-01`
  - Frontier model evaluations are shifting from foundational capabilities (e.g., instruction following and reasoning) toward compositional, agentic ones, but Korean agentic benchmarks remain scarce. We introduce K-BrowseComp, a web-browsing agent benchmark grounded in Korean context…

- **[Your Harness is Not Secure: Benchmarking Real-world Threat of Command Line Interface Agent](https://arxiv.org/abs/2510.06607)**
  - *Weidi Luo, Qiming Zhang, Tianyu Lu et al.*
  - **EMNLP 2025** · `2025-10-08`
  - Command-line interface (CLI) agents powered by large language models (LLMs) can interpret natural-language requests, plan multi-step tasks, execute shell commands, and modify files and system state. As these agents are increasingly used for operating-system (OS) workflows, it is…

- **[WebCoT: Enhancing Web Agent Reasoning by Reconstructing Chain-of-Thought in Reflection, Branching, and Rollback](https://arxiv.org/abs/2505.20013)**
  - *Minda Hu, Tianqing Fang, Jian-Shu Zhang et al.*
  - **EMNLP 2025** · `2025-05-26`
  - Web agents powered by Large Language Models (LLMs) show promise for next-generation AI, but their limited reasoning in uncertain, dynamic web environments hinders robust deployment. In this paper, we identify key reasoning skills essential for effective web agents, i.e., reflecti…

- **[WebInject: Prompt Injection Attack to Web Agents](https://arxiv.org/abs/2505.11717)**
  - *Xi-Long Wang, John Bloch, Ze-Dian Shao et al.*
  - **EMNLP 2025** · `2025-05-16`
  - Multi-modal large language model (MLLM)-based web agents interact with webpage environments by generating actions based on screenshots of the webpages. In this work, we propose WebInject, a prompt injection attack that manipulates the webpage environment to induce a web agent to…

- **[WebEvolver: Enhancing Web Agent Self-Improvement with Coevolving World Model](https://arxiv.org/abs/2504.21024)**
  - *Tianqing Fang, Hong-Ming Zhang, Zhi-Song Zhang et al.*
  - **EMNLP 2025** · `2025-04-23`
  - Agent self-improvement, where the backbone Large Language Model (LLM) of the agent are trained on trajectories sampled autonomously based on their own policies, has emerged as a promising approach for enhancing performance. Recent advancements, particularly in web environments, f…


### NAACL

- **[LiteWebAgent: The Open-Source Suite for VLM-Based Web-Agent Applications](https://arxiv.org/abs/2503.02950)**
  - *Danqing Zhang, Balaji Rama, Jingyi Ni et al.*
  - **NAACL 2025** · `2025-03-04`
  - We introduce LiteWebAgent, an open-source suite for VLM-based web agent applications. Our framework addresses a critical gap in the web agent ecosystem with a production-ready solution that combines minimal serverless backend configuration, intuitive user and browser interfaces,…

- **[CowPilot: A Framework for Autonomous and Human-Agent Collaborative Web Navigation](https://arxiv.org/abs/2501.16609)**
  - *Faria Huq, Z. Wang, Frank F. Xu et al.*
  - **NAACL 2025** · `2025-01-28`
  - While much work on web agents emphasizes the promise of autonomously performing tasks on behalf of users, in reality, agents often fall short on complex tasks in real-world contexts and modeling user preference. This presents an opportunity for humans to collaborate with the agen…


### Other / arXiv

- **[3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](https://arxiv.org/abs/2612.41291)**
  - *Yuanhang Xiao, Weijia Zhang, Qiyi Wang et al.*
  - 🤗 Featured · `2026-12-24`
  - Coding agents can now turn natural language descriptions into playable 3D games. Over many turns of dialogue, users add new requirements and revise or withdraw earlier ones. Testing the latest request can miss a broken feature. Reusing every earlier test can penalize a change the…

- **[Organizational AGI: From Autonomous Agents to Self-Evolving Organizations](https://arxiv.org/abs/2612.31967)**
  - *Cheng Yang, Youjin Wang, Kun Liu et al.*
  - 🤗 Featured · `2026-12-24`

- **[RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](https://arxiv.org/abs/2612.41368)**
  - *Yingxin Li, Mingqiao Liu, Kaiyu Jiang et al.*
  - 🤗 Featured · `2026-12-24`
  - Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harn…

- **[RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450)**
  - *Yuxuan Zhang, Haoxiang Cao, Weicheng Gu et al.*
  - 🤗 Featured · `2026-12-24`
  - Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term w…

- **[Nesterov Policy Optimization](https://arxiv.org/abs/2612.41057)**
  - *Yuzhong Zhao, Lingjie Jiang, Yilin Jia et al.*
  - 🤗 Featured · `2026-12-24`
  - Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp trade-of…

- **[CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](https://arxiv.org/abs/2612.41332)**
  - *Yuchi Wang, Xinyu Fang, Rongyao Fang et al.*
  - 🤗 Featured · `2026-12-24`
  - Multimodal large language models are increasingly deployed as agents for professional work, making it essential to evaluate whether advances in their capabilities translate into reliable completion of workflows traditionally carried out by human experts. We study this question th…

- **[State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs](https://arxiv.org/abs/2612.40097)**
  - *Yiheng Sun, Huifei Wang, Yancheng Zhu et al.*
  - 🤗 Featured · `2026-12-24`
  - LLM agents build on prior work, whether resuming their own tasks or collaborating with others. Natural language offers a flexible way to carry working state across stages. Yet even an agent with a perfect understanding of the past must decide what to carry forward before it knows…

- **[Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate](https://arxiv.org/abs/2612.39353)**
  - *Guanxu Chen, Qihao Lin, Jingyi Yang et al.*
  - 🤗 Featured · `2026-12-23`
  - We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gat…

- **[LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence](https://arxiv.org/abs/2612.38897)**
  - *Yin Xie, Yunyao Yan, Weisong Liu et al.*
  - 🤗 Featured · `2026-12-23`
  - High-frame-rate visual perception is important for computer-use agents and embodied AI. For example, GPT-6.3 Astra can perceive motion directly from video and revisit key moments at a higher frame rate. This requires efficient encoding of dense visual inputs and continuous percep…

- **[Big Agent is Watching You: An Empirical Study of Things That Should Probably Not Work](https://arxiv.org/abs/2612.39025)**
  - *Xilin Xia, Qianzhen Chen, Tianfu Wang et al.*
  - 🤗 Featured · `2026-12-23`
  - Your electricity meter may know when you leave home. Your snack bag may remember the music playing nearby. Even the rhythm of an AI's reply may reveal which deployment it came from. Extracting information from such side channels has traditionally required specialized expertise, a…

- **[Beyond a Single Agent: Information-Flow Control Against Prompt Infection in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.37946)**
  - *Marlena Flüh, Tolga Erdönmez, Johannes Lohmöller et al.*
  - 🤗 Featured · `2026-12-22`
  - In LLM-based multi-agent systems, the well-studied problem of prompt injection escalates since a single injected payload can propagate through routine inter-agent messages. This phenomenon is known as prompt infection. By exploiting inter-agent trust, prompt infection can lead to…

- **[MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?](https://arxiv.org/abs/2612.35130)**
  - *Yi Ren, Zhihang Yuan, Chenhao Xue et al.*
  - 🤗 Featured · `2026-12-22`

- **[Omni-Agent: Harnessing Agents for Any Modality](https://arxiv.org/abs/2612.35524)**
  - *Hao Fei, Mingyang Hao, Tianjie Ju et al.*
  - 🤗 Featured · `2026-12-21`

- **[GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents](https://arxiv.org/abs/2612.41331)**
  - *Yuanshuai Li, Yuping Yan, Yunqi Zhao et al.*
  - 🤗 · `2026-12-24`

- **[MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions](https://arxiv.org/abs/2612.41301)**
  - *Kefei Yan, Ziyi Yang, Hanlong Liu*
  - 🤗 · `2026-12-24`
  - Can an agent solve the same logic puzzle from a floor plan and from a written description of it? MurdokuBench pairs these views on 1,000 puzzles and includes 60 larger text puzzles. Agents can inspect and edit the board and run code. They must place every person correctly and ide…

- **[DogmaBench: Evaluating AI Agents on Cross-Modal Biomolecular Research Across the Central Dogma](https://arxiv.org/abs/2612.40388)**
  - *Xiangyu Wen, Ruizhe Chen, Hengrui Gu et al.*
  - 🤗 · `2026-12-24`
  - The Central Dogma of molecular biology -- governing how genetic information flows across DNA, RNA, and protein and how these molecules work together in complexes -- underpins modern biology and medicine, from mRNA therapeutics and genome editors to engineered proteins. Yet it rem…

- **[WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](https://arxiv.org/abs/2612.39766)**
  - *Yuxuan Zhang, Yiwen Xie, Haoxiang Cao et al.*
  - 🤗 · `2026-12-23`
  - Can AI agents rebuild a website simply by interacting with it? We introduce WebsiteBench, a benchmark of 70 full-stack websites built and reviewed by experts. In each task, an agent has 16 hours to explore a reference website through a browser and build an offline replica that ma…

- **[Code2Object : Benchmarking and Harnessing Agentic 3D Code Generation](https://arxiv.org/abs/2612.39734)**
  - *Qinfeng Xiao, Chenhan Jiang, Wenyi Li et al.*
  - 🤗 · `2026-12-23`

- **[Session Master Kit: Running a Long-Lived Autonomous Loop](https://arxiv.org/abs/2612.39690)**
  - *Leszek Sliwko*
  - 🤗 · `2026-12-23`
  - Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an open-source coordination kit tha…

- **[Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](https://arxiv.org/abs/2612.39625)**
  - *Venus Team, Weizhi Chen, Sunhao Dai et al.*
  - 🤗 · `2026-12-23`
  - As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal an…

- **[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437v1)**
  - *Zhexuan Xu, Yuchen Yan, Zuojun Li et al.*
  - `2026-12-24`
  - Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators…

- **[Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](https://arxiv.org/abs/2612.41435v1)**
  - *Guanlin Mo, Kangke Cheng, Hu Ding*
  - `2026-12-24`
  - Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large language models can now prove research-level theorems, but one agent covers only…

- **[Finite Groups have no Nontrivial Periodic Automorphism Towers](https://arxiv.org/abs/2612.41408v1)**
  - *Hazel Mak*
  - `2026-12-24`
  - We show that, up to isomorphism, the automorphism tower $\mathrm{Aut}^n(G)$ of a finite group $G$ cannot be periodic unless it is constant. This answers a question of Simon Thomas in the negative. In other words, if the $n$-fold iterated automorphism group $\mathrm{Aut}^n(G)$ is…

- **[Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](https://arxiv.org/abs/2612.41397v1)**
  - *Muchan Deng, Xiaoyu Zhang, Shuai Wang et al.*
  - `2026-12-24`
  - A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier compo…

- **[NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale](https://arxiv.org/abs/2612.41334v1)**
  - *Xinyuan Xie, Zheng Yu, Ruijie Zhang et al.*
  - `2026-12-24`
  - Moving large language models between existing GPU and NPU stacks can change their predictions and parameter updates. For AI infrastructure engineers, reproducing, diagnosing, and fixing these discrepancies across software versions can be time-consuming. Users with limited NPU exp…

- **[When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State](https://arxiv.org/abs/2612.41317v1)**
  - *Muralidhar Kurni, Ramesh Krishnamaneni*
  - `2026-12-24`
  - An AI agent may plan offline without current authority to invoke tools. We study sound authorization under stale policy state using timebounded, authority-enforced predicate commitments (policy leases), not cached verdicts. Budgeted lease selection maximizes weighted certifiable…

- **[Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers](https://arxiv.org/abs/2612.41316v1)**
  - *Hossein Sholehrasa, Xuan Xu, Shahzad Raza et al.*
  - `2026-12-24`
  - The FDA Adverse Event Reporting System (FAERS) supports large-scale post-marketing safety surveillance, but conventional disproportionality methods produce thousands of drug-event associations requiring further investigation. We present a scalable framework that combines determin…

- **[Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents](https://arxiv.org/abs/2612.41292v1)**
  - *Suyang Xi, Songtao Hu, Shansong Wang et al.*
  - `2026-12-24`
  - Recursive self-improvement lets artificial intelligence agents rewrite their own programs and the procedures that generate those rewrites. In clinical decision-making, however, an edit that corrects one decision can break others, and a rising target score cannot reveal whether th…

- **[RL4BEM: a Reinforcement Learning Framework for Building Energy Management](https://arxiv.org/abs/2612.41278v1)**
  - *Tiziano Tezze, Alessandro Farinelli, Alberto Castellini*
  - `2026-12-24`
  - Hybrid energy systems, such as multi-source heat pumps, can improve HVAC and Building Energy Management (BEM) efficiency by exploiting renewable energy sources. However, their availability may depend on several variable conditions, such as weather, which introduce substantial unc…

- **[Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It](https://arxiv.org/abs/2612.41276v1)**
  - *Aymen Fakhreddine*
  - `2026-12-24`
  - We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as…

- **[Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections](https://arxiv.org/abs/2612.41273v1)**
  - *Jiho Choi, Vijay Kumar BG, Sparsh Garg et al.*
  - `2026-12-24`
  - Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. We study budgeted agentic verification, where an agent adaptively selects experiments to answer behavioral questions and accumulates experience acros…

- **[When Should Robot-Use Agents Forget?](https://arxiv.org/abs/2612.41181v1)**
  - *Yi Zhang, Linseng Zhang, Xiqiao Xiong et al.*
  - `2026-12-24`
  - Robot-use agents rely on dialogue history to track task progress, yet when the physical state changes mid-task, outdated dialogue contradicts reality and can hurt execution. Using grasp validity as a clean testbed to isolate when dialogue helps or hurts, we introduce counterfactu…

- **[Surface, Pairwise, or Joint: When to Escalate Context Selection under Reducible Uncertainty](https://arxiv.org/abs/2612.41020v1)**
  - *Guoquan Qi, Zhilin He, Hongming Zhang et al.*
  - `2026-12-24`
  - When a language agent's history exceeds its context budget, selecting what to retain is challenging because message-level scores can favor repeated information, while pairwise values can miss redundancy that emerges only across larger sets. Existing methods retrieve memories usin…

- **[GCL-MAD: Graph-Guided Conflict Localization for LLM Multi-Agent Debate](https://arxiv.org/abs/2612.41017v1)**
  - *Qiqi Wan, Jingyun Zhang, Hao Peng et al.*
  - `2026-12-24`
  - Multi-agent debate (MAD) has emerged as a promising paradigm for improving the reasoning capabilities of large language models. However, final decisions in existing MAD may be influenced by arguments presented with greater fluency or confidence rather than the actual correctness…

- **[OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL](https://arxiv.org/abs/2612.40984v1)**
  - *Hongyi Fu, Bin Wen, Kai Cheng et al.*
  - `2026-12-24`
  - Building a unified critic for omni-modal video generation (multi-shot clips synthesized from text, reference images, reference videos, and audio) faces a dual non-stationarity: evolving diffusion generators shift defect modes, while downstream applications change evaluation rules…

- **[Proportional Cake Cutting in Linear Expected Queries](https://arxiv.org/abs/2612.40953v1)**
  - *Nisarg Shah*
  - `2026-12-24`
  - In proportional cake cutting, each of $n$ agents must receive at least $1/n$ of her value for the cake. In proportional burnt cake cutting, the whole cake must be assigned and each agent must receive at most $1/n$ of her cost for it. Deterministic protocols need $Θ(n\log n)$ Robe…

- **[Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design](https://arxiv.org/abs/2612.40937v1)**
  - *Jinsu Ra, Sunwoong Yang, Namwoo Kang*
  - `2026-12-24`
  - Aircraft conceptual design requires deriving a consistent set of design variables from partly qualitative stakeholder requirements. Existing sizing and multidisciplinary design frameworks generally assume that this derivation is complete, leaving the process insufficiently struct…

- **[SAN: Style-Adaptive Zero-Shot Coordination via Dynamic Partner Inference](https://arxiv.org/abs/2612.40925v1)**
  - *Yichao Fu, Chao Zhang, Wensong Bai et al.*
  - `2026-12-24`
  - Zero-shot coordination aims to develop agents that can generalize to unseen human partners without relying on human data. To achieve this, Population-Based Training (PBT) has emerged as a prevailing paradigm, which constructs a diverse partner pool via self-play to enhance the ag…

- **[Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents](https://arxiv.org/abs/2612.40924v1)**
  - *Yannick Limmer*
  - `2026-12-24`
  - Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes. In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on d…

- **[Coordinated Denoising Stabilizes Cooperation in Diffusion Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.40912v1)**
  - *Antao Xiang, Hohei Chan, Jiexin Wang et al.*
  - `2026-12-24`
  - Diffusion policies are promising for cooperative multi-agent reinforcement learning (MARL) because they can represent multimodal joint action distributions. However, existing methods supervise only the final executed action, leaving intermediate denoising steps unguided. This cau…

- **[How Can Existing Lab Instruments Become Self-Driving? A First Look at KVM-Based Computer-Use Agents](https://arxiv.org/abs/2612.40874v1)**
  - *Masatoshi Hanai, Ryo Ishikawa, Taichi Kusumi et al.*
  - `2026-12-24`
  - Self-driving laboratories aim to accelerate scientific discovery by letting AI plan and run experiments in a closed loop, which requires every instrument to be controllable by software. Existing laboratories often fall short of this requirement, because many of their instruments…

- **[DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy](https://arxiv.org/abs/2612.40869v1)**
  - *Yuxiao Cheng, Xinxin Song, Zhao Yang et al.*
  - `2026-12-24`
  - Full-duplex speech models enable natural voice interaction by listening, speaking, and handling interruptions simultaneously, yet they cannot call external tools or control a live desktop GUI. Conversely, tool and GUI agents expect turn-based prompts, while cascade and foreground…

- **[OphENV: Do VLM Agents Selectively Rely on Real, Imperfect Ophthalmic Diagnostic Tools?](https://arxiv.org/abs/2612.40861v1)**
  - *Zhuo Deng, Zhicheng Du, Menghui Zhang et al.*
  - `2026-12-24`
  - Vision-language model (VLM) agents increasingly call specialist tools for clinical diagnosis, and their evaluation implicitly assumes that a successful call provides reliable evidence. Real clinical tools break this assumption: they can return plausible, well-formed results that…

- **[Can Data Flows Be Tracked and Governed Across Systems? Towards an Interoperable Data Flow Protocol for Digital Public Infrastructures, Distributed Systems and AI Agents](https://arxiv.org/abs/2612.40764v1)**
  - *Chethana Prasad Kabgere, Srinath Srinivasa*
  - `2026-12-24`
  - Personal data is shared across organisations, borders, and increasingly, AI agents and models, under laws that differ by jurisdiction and sector but share a common foundation: a stated purpose, a lawful basis, rights of withdrawal, and accountability. Protocols such as HTTP and I…

- **[A$^{4}$: Tree-Based Adaptive Action Anticipation and Allocation for LLM Agent Evolution](https://arxiv.org/abs/2612.40763v1)**
  - *Han Ding, Jianing Hao, Yuanjian Xu et al.*
  - `2026-12-24`
  - The evolution of LLM-based agents is essential, as it enables sustained improvement in their problem-solving abilities. Prior work has focused on leveraging training data derived either from an agent's own behavior, such as refining decision sequences, or from stronger external a…

- **[Calibrated Refusal Optimization for Multimodal Tool-Use Agents](https://arxiv.org/abs/2612.40753v1)**
  - *Hyemin Boo, Yeongeun Byeon, Jiyoung Lee*
  - `2026-12-24`
  - Multimodal tool-use agents have solved complex multimodal reasoning tasks beyond their initial perceptual capabilities. However, this work shows that agentic fine-tuning can sharply degrade their ability to recognize unanswerable questions, a phenomenon we term refusal collapse.…

- **[Authorization-Preserving Context for AI Agents](https://arxiv.org/abs/2612.40743v1)**
  - *Genliang Zhu, Chu Wang*
  - `2026-12-24`
  - Long-horizon AI agents assemble provider requests from instructions, tool results, summaries, checkpoints, and handoffs. Source authentication alone cannot prevent the final request from becoming incomplete, role-elevated, cross-scope, stale, or detached from a later effect.   We…

- **[Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked](https://arxiv.org/abs/2612.40708v1)**
  - *Yu Wang, Xiaofei Zhou, Han Yan et al.*
  - `2026-12-24`
  - Reward hacking poses a growing safety concern for LLM agents. However, it remains unclear whether agents cross safety boundaries when legitimate reward acquisition is blocked, whether they take further unsafe actions, and how task conditions affect these behaviors. To investigate…

- **[DeRTL: Decoupling Design Reasoning from Implementation for Agentic RTL Generation](https://arxiv.org/abs/2612.40697v1)**
  - *Yan Tan, Xiangchen Meng, Zijun Jiang et al.*
  - `2026-12-24`
  - Generating multi-module RTL designs with large language models requires consistent behavior across module boundaries. Existing LLM-based flows entangle specification reasoning with RTL implementation in a single generation step, and integration failures that propagate across modu…

- **[Lambda Meta Genesis: A Self-Programming Agent Framework with Scoped Procedural Memory](https://arxiv.org/abs/2612.40671v1)**
  - *Taiwu Yao, Xinjie Hou, Jingqing Liang et al.*
  - `2026-12-24`
  - As large language model (LLM) agents increasingly undertake long-horizon tasks, their ability to accumulate and reuse executable experience across sessions becomes crucial for sustained task performance. Existing memory mechanisms often retain experience as textual records, leavi…

- **[Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth](https://arxiv.org/abs/2612.40648v1)**
  - *Li Shi, Shipei Qu, Xuangan Xiao et al.*
  - `2026-12-24`
  - System-level AI agents shipped on mainstream smartphones in 2026. These agents read the screen, inspect notifications, access the clipboard, and inject touch and text input across apps. Unlike standalone chatbots, they wire probabilistic language and vision-language models direct…

- **[Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory](https://arxiv.org/abs/2612.40629v1)**
  - *Cheng Liu, Xingyu Li, Xiaolei Liu*
  - `2026-12-24`
  - Long-term memory enables large language model (LLM) agents to reuse information across sessions, but also lets poisoned, tampered, or stale memories influence actions with external effects. Malicious memories can steer an agent to populate sensitive tool arguments with unauthoriz…

- **[Coding Agents as Task Compilers: From Specifications to State-Centric Visual Control Specialists](https://arxiv.org/abs/2612.40577v1)**
  - *Zijing Wu, Honghua Dong, Guo An et al.*
  - `2026-12-24`
  - In visual control, a coding agent can build the controller rather than be the controller. Using a general-purpose coding agent as the online controller requires repeated model calls during each episode, incurring latency and inference cost. We instead concentrate coding-agent com…

- **[MAC-Nav: Multi-Agent Collaborative Navigation via Text-Based Reasoning Trace Sharing](https://arxiv.org/abs/2612.40565v1)**
  - *Li Wang, Yi Gao, Yasin Yazicioglu*
  - `2026-12-24`
  - Embodied navigation requires autonomous agents to perceive, reason, and act within unseen 3D environments, yet existing approaches either rely on pre-built maps without semantic understanding or operate as single-agent VLM systems with no mechanism for inter-agent collaboration.…

- **[From Flags to Fixes: What Should Verifiers Tell LLM Writing Agents?](https://arxiv.org/abs/2612.40515v1)**
  - *Xing Zhang, Guanghui Wang, Yanwei Cui et al.*
  - `2026-12-24`
  - When a verifier finds a numerical error in a report, it can flag the faulty claim, supply a value calculated from the sources, or do both. We use Double Ratchet to build reusable checks from errors in development drafts. On new reports, we hold the draft and sources fixed and var…

- **[SkydivetoLab: From Screen Actions to Robot Motion and Scientific Measurements](https://arxiv.org/abs/2612.40507v1)**
  - *Haocheng Wang, Sha Zhang, Youquan Liu et al.*
  - `2026-12-24`
  - A laboratory robot can leave a tube in its rack because a screen agent missed a button or because the agent tried to grasp the tube too soon. A task score alone cannot distinguish these failures. We present SkydivetoLab, an open platform that links each screen action to the opera…

- **[Same Trace, Opposite Outcomes: Auditing Successful Agent Trajectories with Counterfactual Tools](https://arxiv.org/abs/2612.40487v1)**
  - *Ziliang Zhang*
  - `2026-12-24`
  - An agent tries several tools, declares a task impossible, and earns full credit. What does this success teach a learner about when to stop? We study a terminal agent in 24 synthetic worlds, eight of which have no solution. After fine-tuning Qwen3.5-9B on 47 selected trajectories,…

- **[Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory](https://arxiv.org/abs/2612.40465v1)**
  - *Haotian Chen*
  - `2026-12-24`
  - Memory benchmarks for LLM agents test whether an assistant can remember what a user said, but rarely whether it may, and for how long. This authorization is personal and changes over time: users stop categories, delete facts and narrow consent, and time-limited memories expire. W…

- **[Titrate: Evaluating LLM agents with fewer executions](https://arxiv.org/abs/2612.40453v1)**
  - *Junda He, Zhensu Sun, Yuling Shi et al.*
  - `2026-12-24`
  - How many more tasks we ought to run in evaluating a large language model agent depends, among other things, on what we mean by an accurate score. On SWE-bench Verified one can be off by twenty successes and still be within four percentage points of the full score. On CORE-bench H…

- **[Domo: Scaffolding Routine Management for Children with ADHD through AI-mediated Child-Parent Collaboration on Planning, Tracking, and Reflection](https://arxiv.org/abs/2612.40436v1)**
  - *Yoon Jeong Cha, Sang Won Lee, Sun Young Park et al.*
  - `2026-12-24`
  - Developing and maintaining routines can be challenging for children with ADHD and their parents because of difficulties organizing and keeping track of tasks. However, routine-tracking apps offer limited support for children and parents to jointly identify challenges and revise r…

- **[From Model Performance to Clinical Value in Medical Artificial Intelligence](https://arxiv.org/abs/2612.40391v1)**
  - *Yaowei Guo, Wen Jun Lee, Ziyang Zhang et al.*
  - `2026-12-24`
  - Medical artificial intelligence encompasses predictive, generative, agentic, embodied, and drug-discovery systems with distinct outputs and clinical implications. We propose a claim-matched evaluation framework linking AI outputs and intended uses to five evidence dimensions: tec…

- **[Smooth Joint Importance Weight Clipping for Off-Policy Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.40390v1)**
  - *Yan Wang, Ke Deng, Yongli Ren*
  - `2026-12-24`
  - Off-policy multi-agent reinforcement learning requires joint importance ratios that multiply individual agents' ratios. As team size grows, small typical joint ratios can cause Joint Retrace to strongly attenuate multi-step corrections. We propose Smooth Joint Importance Weight C…

- **[Deterministic by Design: Building and Evaluating a Production Conversational Travel Agent](https://arxiv.org/abs/2612.40356v1)**
  - *Anantharaman Janakiraman*
  - `2026-12-24`
  - We report on a conversational travel agent that runs in production, as an internal pilot, inside a large online travel platform, and on the rule it was rebuilt around. The language model works out what the traveler means and writes the reply. Code decides everything that must be…

- **[Recursive Self-Improvement of Agentic Systems for Spacecraft Rendezvous Trajectory Design](https://arxiv.org/abs/2612.40340v1)**
  - *Eleanor Brosius, Leonardo Liparulo, Daniele Gammelli et al.*
  - `2026-12-24`
  - Agentic artificial intelligence (AI) offers a promising pathway to automating complex engineering workflows by translating high-level requirements into executable computational models. Its effectiveness, however, often depends on human-curated workflows and rules that encode subs…

- **[Continuous Compliance and Automated Assurance for Agentic AI Systems](https://arxiv.org/abs/2612.40308v1)**
  - *Abdeljalil Beniiche*
  - `2026-12-24`
  - Agentic AI systems, which use language models to plan, invoke tools, and perform actions with delegated authority, evolve faster than conventional audit and certification cycles. Changes to models, prompts, tools, and retrieval corpora can invalidate previous compliance evidence,…

- **[SQCAD: Lifecycle-Aware Authorization for Scope-Qualified Persistent Memory in Long-Term Agents](https://arxiv.org/abs/2612.40302v1)**
  - *Shenshen Gao, Junrui Wei, Zhao Zhang et al.*
  - `2026-12-24`
  - Agent-memory systems typically rank records by their usefulness to the current query, but persistent authorization asks whether a record may continue influencing future decisions. We formalize persistent authorization as a sequential decision problem and prove that any binary rul…

- **[Improving Attacks on Agents with Adversarial Decision Support](https://arxiv.org/abs/2612.40277v1)**
  - *Roman Belaire, Ramayya Krishnan*
  - `2026-12-24`
  - LLM-powered agents interact autonomously with the world by using software tools to understand and complete long-running tasks. To evaluate such agents and understand how they can be led to fail (for example, execute unsafe code or leak private information), a red team attacker mu…

- **[TraceCraft: Synthesizing and Verifying Agent Trajectories in Executable Environments](https://arxiv.org/abs/2612.40269v1)**
  - *Xingshan Zeng, Haiwei Xue, Jinbin Fu et al.*
  - `2026-12-24`
  - Training reliable tool-using agents requires interaction data that reflects realistic user behavior, executable actions, and verifiable outcomes. Synthesizing such data is challenging because task feasibility depends on environment state and domain policies, while successful comp…

- **[InteractionGym: Closed-Loop Simulation for Real-Time Omni Agents](https://arxiv.org/abs/2612.40251v1)**
  - *Yinhong Liu*
  - `2026-12-24`
  - A real-time omni agent can listen, speak, watch a changing scene and act on it while a user is still talking. Its actions change what the user sees and what the user says next. We present IG, a closed-loop simulator that puts these events on a shared virtual clock. A small kernel…

- **[AAC-BENCH: Benchmarking Audio as Context for Proactive Voice Agents](https://arxiv.org/abs/2612.40235v1)**
  - *The Hieu Pham, Phuc Huynh, Long Quan Ton et al.*
  - `2026-12-24`
  - Voice agents powered by Large Audio Language Models (LALMs) have shown strong capabilities in spoken interaction. However, existing benchmarks mainly treat audio as content to recognize, transcribe, or query, leaving underexplored whether agents can use the surrounding acoustic e…

- **[Exact Information States for Bounded-Budget Multi-Agent Recovery and Fault-Support Attribution](https://arxiv.org/abs/2612.40230v1)**
  - *Wenyan Peng*
  - `2026-12-24`
  - A coordinator delegates an exclusive resource to $m$ agents; after asynchronous revocation, agent $i$ may execute up to $K_i \in \mathbb{N}_0$ stale operations. We study worst-case recovery and post-hoc fault-support attribution under budgets $K \in \mathbb{N}_0^m$, attribution m…

- **[LiveDraft: Speculative Revision for Streaming Vision-Language Inference](https://arxiv.org/abs/2612.40183v1)**
  - *Pengan Chen, Kaisheng Zheng, Liang Hong et al.*
  - `2026-12-24`
  - Vision-language models (VLMs) are widely deployed on continuous visual streams for live video commentary, proactive assistance, and real-time control in dynamic graphical interfaces and games. Existing streaming VLMs perceive sequentially and write once: the trigger-then-decode l…

- **[Rethinking Conversational Child-Agent Interaction Through the Lens of Conversational Agency](https://arxiv.org/abs/2612.40137v1)**
  - *Xiajie Zhang, Safinah Ali, Dena Phillips Henry et al.*
  - `2026-12-24`
  - Children are increasingly exposed to conversational agents (CAs) in their everyday lives, from smart toys and voice assistants to social robots. These agents are often powered by AI models designed to support general-purpose conversational capabilities, such as responsiveness and…

- **[Agentic AI in Project Management](https://arxiv.org/abs/2612.40131v1)**
  - *Carlos J. Costa*
  - `2026-12-24`
  - The rapid integration of Artificial Intelligence (AI) into organizational workflows is inducing a structural transformation in Project Management (PM), shifting operational paradigms from statistical forecasting and prompt-driven content synthesis toward bounded autonomous execut…

- **[Guiding the Blind: Planning with Non-deterministic Actions without State Observability](https://arxiv.org/abs/2612.40123v1)**
  - *Erika Ábrahám, Pedro R. D'Argenio, Raúl Fervari et al.*
  - `2026-12-24`
  - We consider an agent who acts autonomously in a finite-state system, executing actions to change the system's state. Starting in a unique initial state, the task of the agent is to execute a sequence of actions, such that the system reaches some goal state. We assume that (i) the…

- **[Improving Plasticity in Continual Reinforcement Learning via Orthogonal Equivalence Transformation](https://arxiv.org/abs/2612.41191v1)**
  - *Guodong Zheng, Qiyang Zhou, Enneng Yang et al.*
  - `2026-12-24`
  - In continual reinforcement learning (CRL), an agent's ability to learn new tasks can gradually decline as training progresses, a phenomenon known as loss of plasticity. Recent studies have explored orthogonal regularization to mitigate this decline. However, our analysis of sever…

- **[ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents](https://arxiv.org/abs/2612.41074v1)**
  - *Bohao Liao, Boyu Deng, Qipeng Song et al.*
  - `2026-12-24`
  - Embodied agents follow natural language instructions by repeatedly observing and acting on their surroundings. External messages can distort an agent's interpretation of its task, and each action changes what the agent sees and does next. Existing safeguards often overlook the di…

- **[Which Repairs Would Have Failed? Partial Identification of Watermark Effects in Coding Agents](https://arxiv.org/abs/2612.41014v1)**
  - *Xiaoyu Li, Penghao Jiang, Bokang Zeng et al.*
  - `2026-12-24`
  - A watermark is a signal embedded in a record to help verify its origin or integrity. A file read inserted to mark a coding agent's log also changes what the agent sees. Which successful repairs would have failed after the read? We show that two ways of pairing runs can preserve b…

- **[Certified Robustness for Deep Reinforcement Learning: A Survey](https://arxiv.org/abs/2612.40271v1)**
  - *Zhongrui Zhao, Yanan Cai, Zhigang Lu et al.*
  - `2026-12-24`
  - Deep Reinforcement Learning (DRL) plays a crucial role in Artificial Intelligence (AI) and has made remarkable advances in solving sequential decision-making problems. Robustness is essential for DRL agents in defending against environmental or adversarial noise that causes misle…

- **[Adaptive Macro Learning](https://arxiv.org/abs/2612.40148v1)**
  - *Richa Rastogi, Thorsten Joachims*
  - `2026-12-24`
  - Interactive learning for long-horizon tasks, such as LLM-based agentic tasks, recommender systems, and dialogue systems is crucial for real world deployment. In many of these systems, the primary objective of interest is available after a long horizon (e.g., episode outcome of a…

- **[Patch-Conditioned Regression Recovery from Partial Success in Coding Agents](https://arxiv.org/abs/2612.41320v1)**
  - *Lang Hong Nguyet Anh, Ho Viet Duc Luong*
  - `2026-12-24`
  - Autonomous coding agents are typically evaluated by whether they ultimately produce a patch that resolves a software issue. Yet an agent may reach an intermediate state that is neither a complete failure nor a correct solution: its edit can fix the requested behavior while introd…

- **[Decomposing the Residue of Deletion Requests in Agent Memory](https://arxiv.org/abs/2612.41075v1)**
  - *Zhimei Chen, Mu Chen*
  - `2026-12-24`
  - Assistants built on large language model agents keep a long-term memory of what users tell them and keep rewriting it into summaries, entity indexes and inferred conclusions. When a user asks the assistant to delete an entry, the request is honoured only if the deleted fact can n…

- **[EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?](https://arxiv.org/abs/2612.41016v1)**
  - *Xiangjin Hu, Shaoxiong Yang, Yibo Fan et al.*
  - `2026-12-24`
  - Users working with deep research agents may revise their requirements as research progresses, yet most existing benchmarks evaluate single-turn tasks with fixed requirements, leaving adaptation to these changes insufficiently assessed. We introduce EvolvingResearch, a multi-turn…

- **[BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests](https://arxiv.org/abs/2612.40707v1)**
  - *Yixuan Tang, Yi Yang*
  - `2026-12-24`
  - Evaluating AI agents requires testing how they act in real environments, which are costly to build and verify by hand. Existing automated methods either generate static question--answer sets or rely on agents to design and check tasks from scratch, which often yields unreliable t…

- **[Make: Distributionally Robust Knowledge Editing under Multi-Agent Context Shift](https://arxiv.org/abs/2612.40208v1)**
  - *Taolin Zhang, Hanyu Wang, Weizhi Du et al.*
  - `2026-12-24`
  - Knowledge editing for large language models is usually developed and evaluated in isolated settings. In multi-agent systems, role instructions and peer messages change the retrieval context, and thus edits that succeed on clean prompts can fail during interaction. Editing every a…

- **[QuickGameBench: Benchmarking AI Systems That See, Think, and Act in Realtime](https://arxiv.org/abs/2612.40075v1)**
  - *Hui Kang Tong, Thinh Nguyen, Nguyen Anh Nhat et al.*
  - `2026-12-23`
  - Most AI benchmarks pause the environment while a model thinks, but real-world tasks such as robotics and live software run on a clock. We introduce QuickGameBench, a benchmark of 20 short browser games (at most one minute each) where humans and AI play through the same screen and…

- **[Surrogate-Guided Measured Search for Cost-Efficient LLM Serving Configurations](https://arxiv.org/abs/2612.40066v1)**
  - *Vishwanath Kumaraswamy, Rohit Saboo, Fatemeh Mansoori et al.*
  - `2026-12-23`
  - Serving cost is a major factor in deploying large language models, and serving one cheaply requires choosing a cloud instance, a serving framework, a numerical precision, a degree of tensor parallelism, and many engine settings. In our measurements, the first four choices change…

- **[Bringing Expert Judgment into AI Grading: Meta-Rubrics for Evaluating and Hill-Climbing Spreadsheet Agents](https://arxiv.org/abs/2612.40017v1)**
  - *Erica Martin, Hosein Hasanbeig, Austin Z. Henley*
  - `2026-12-23`
  - Rubric-guided LLM graders now both score agents and define the objective that agents are hill-climbed against. When a rubric encodes the wrong notion of quality, optimization amplifies the error. We report on UXBench, a rubric-based UX evaluation of spreadsheet agents, and on an…

- **[What Makes an LLM Swarm Police Itself?](https://arxiv.org/abs/2612.39946v1)**
  - *Sai Hari Krishnan Gopikrishnan*
  - `2026-12-23`
  - When a cheat spreads through a swarm of LLM agents, some swarms join in quietly and others police it. In a randomized lab study, each of 178 swarms has 10 live agents (5 gpt-oss-120b, 5 GLM 5.3 Flash), 2 scripted agents that cheat a flawed grader and share the trick, and 1 honest…

- **[GeoTENET: When Plans Meet Evidence in Geospatial Agentic Reasoning](https://arxiv.org/abs/2612.39907v1)**
  - *Mohamed Atef Abouelhadid, Muhammad Akhtar Munir, Fahad Shahbaz Khan et al.*
  - `2026-12-23`
  - Geospatial agents can execute valid tool calls yet answer the wrong question. Correcting these failures requires distinguishing errors in the intended workflow from errors in its execution. We introduce GeoTENET, a plan-execute-review framework that makes this distinction explici…

- **[DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses](https://arxiv.org/abs/2612.39844v1)**
  - *Yubin Qu, Ying Zhang, Gelei Deng et al.*
  - `2026-12-23`
  - A coding agent can complete a task while taking actions that exceed its authorization, such as deleting a backup during routine cleanup. With the requested model fixed, the harness determines which proposed actions take effect, yet existing evaluations vary the agent or base mode…

- **[Safe Automated Research](https://arxiv.org/abs/2612.39815v1)**
  - *Akbir Khan*
  - `2026-12-23`
  - As AI systems approach human-level capabilities in reasoning and problem-solving, we face an unprecedented opportunity: the automation of alignment research. This thesis reframes the superalignment problem from controlling superintelligence to creating trustworthy automated resea…

- **[Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems](https://arxiv.org/abs/2612.39801v1)**
  - *Terry Feng, Yuxiao Li, Di Wu*
  - `2026-12-23`
  - LLM-based multi-agent systems (MAS) are vulnerable to attacks through inter-agent interactions. Supervised monitors trained on agents' internal activations are effective detectors, but cannot be deployed without pre-existing examples, while label-free monitors often replace the e…

- **[Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work](https://arxiv.org/abs/2612.39769v1)**
  - *Weijie Lyu, Dingyi Dai, Ming-Hsuan Yang*
  - `2026-12-23`
  - Classic psychology experiments are increasingly used to study language-model agents, but agents may already know them from their training data. The usual fix disguises the experiment as a new task, but the agent is still given this task alone, whereas in real use such a request a…

- **[Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](https://arxiv.org/abs/2612.39754v2)**
  - *JiHyuk Byun, Jungmyung Wi, Geewook Kim*
  - `2026-12-23`
  - Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do d…

- **[New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis](https://arxiv.org/abs/2612.39749v1)**
  - *Shang Li, Muheng Li, Mohan Jiang et al.*
  - `2026-12-23`
  - We asked two teams of AI agents to tighten the ground-state energy bound for the 76-orbital model of nitrogenase's iron-molybdenum cofactor (FeMoCo). Although the exact energy is unknown, each trial wavefunction gives a verifiable upper bound. One team discovered response compres…

- **[Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses](https://arxiv.org/abs/2612.39744v1)**
  - *Lennart Röstel, Johannes Pitz, Leon Sievers et al.*
  - `2026-12-23`
  - We study purely tactile, goal-conditioned in-hand reorientation: a multi-fingered robotic hand manipulates an object to a desired goal pose using only joint position and torque measurements, without vision. Unlike prior work, we give the agent no information about the initial obj…

- **[The Harness: One Agent Harness for Anything that Acts](https://arxiv.org/abs/2612.39739v1)**
  - *Sihan Xu, Zilin Wang, Hui Shen et al.*
  - `2026-12-23`
  - Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast bu…

- **[EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback](https://arxiv.org/abs/2612.39703v1)**
  - *Vijayaraghavan Murali, Shubham Ugare, Pengcheng Yin et al.*
  - `2026-12-23`
  - Reinforcement learning (RL) with execution feedback has improved coding agents on public benchmarks, where each task comes with a test. Such feedback could help agents adapt to languages and frameworks underrepresented in their training data. In proprietary codebases, however, mo…

- **[WSDM Cup: Writing Agents for Community Notes](https://arxiv.org/abs/2612.39668v1)**
  - *Brad Miller, Nikil Selvam, Jay Baxter et al.*
  - `2026-12-23`
  - Community Notes is a crowd-sourced fact-checking system that allows contributors to annotate misleading information without relying on centralized editorial control. Following launch on X, platforms including Facebook, Instagram, TikTok and YouTube have adopted similar approaches…

- **[What Language Model Agents Can Infer from the Weights of DNA and Protein Models](https://arxiv.org/abs/2612.39780v1)**
  - *Charalampos Koilakos, Alexandros Tzanakakis, Ilias Georgakopoulos-Soares*
  - `2026-12-23`
  - Recent work reports that language-model agents can infer properties of neural networks directly from their weights. For biological sequence models, we are often interested in what a model learned from its training data, including which organisms contributed sequences, which task…

- **[From Observed Trade-Offs to Learned Behavior in Autonomous Driving](https://arxiv.org/abs/2612.39539v1)**
  - *Mohammad Elayan, Yongju Kim, Soyoung Ahn et al.*
  - `2026-12-23`
  - Autonomous vehicles (AVs) in mixed traffic face a fundamental tension: risk, flow, and smoothness compete at every timestep, and the right balance depends on context. Most control approaches collapse this tension into a single scalar objective shaped by engineering judgment. This…

- **[Provably Unforgettable RL: Formal Guarantees for Mitigating Catastrophic Forgetting in Continual Reinforcement Learning](https://arxiv.org/abs/2612.39528v1)**
  - *Maksim Anisimov, Matthew Wicker, Francesco Belardinelli*
  - `2026-12-23`
  - In continual reinforcement learning (CRL), it is often important to reduce the risk of losing the agent's previously acquired skills, commonly known as catastrophic forgetting. Most existing methods attempt to solve this problem with heuristics based on regularisation, replay or…

- **[Modelling Trust through Interaction: Value-Based Reasoning for Trust Evaluation](https://arxiv.org/abs/2612.39527v1)**
  - *Filip Cano, Tomasz Zurek, Thomas A. Henzinger*
  - `2026-12-23`
  - Trust in multi-agent systems is often represented as a single reputation score, obscuring its task-dependent, relational, and belief-based nature. This paper introduces a formal framework for modelling trust through repeated interactions under partial observability. The framework…

- **[Arguing with a Peer or an AI? Designing an LLM-driven Argumentation Agent to Foster Critical Thinking](https://arxiv.org/abs/2612.39477v1)**
  - *Chenyang Wang, Filippo Forte, Léane Wettstein et al.*
  - `2026-12-23`
  - Enabling students to argue a position can foster higher-order thinking skills such as critical thinking. However, educators often struggle to scale argumentation exercises, especially in large classes, due to limited class time, difficulties in matching suitable peers, and studen…

- **[Semantically aligned fault diagnosis from PFMEA to sensor observations](https://arxiv.org/abs/2612.40341v1)**
  - *Lukas Bahr, Jakob Wagner, Rüdiger Daub*
  - `2026-12-23`
  - Process failure mode and effects analysis (PFMEA) is a central quality management artifact in manufacturing, yet its failure descriptions are typically decoupled from sensor observations. We address this gap by proposing SAFD, a semantically aligned fault-diagnosis method that ma…

- **[FPDou: Mastering DouDizhu with Fictitious Play](https://arxiv.org/abs/2612.39450v1)**
  - *Hongming Zhang, Fengshuo Bai, Sijia Cui et al.*
  - `2026-12-23`
  - DouDizhu is a challenging three-player imperfect-information game involving competition and cooperation. While existing reinforcement learning (RL) methods have achieved strong performance, they typically rely on heuristic designs that overlook the non-stationary nature of three-…

- **[Coordinating Domain-Specialized LLM Agents for Multi-City Travel Planning](https://arxiv.org/abs/2612.39379v1)**
  - *Yaoxin Wu, Yue Yu, Hexiang Li et al.*
  - `2026-12-23`
  - Multi-city travel planning is a tightly coupled, multi-scale decision problem requiring mobility, accommodation, and activity choices to remain jointly feasible under temporal, spatial, budget, and user-specific constraints. We propose a structured agentic framework that explicit…

- **[A Multi-Agent Method for Detecting and Verifying Technical Flaws and Departures from Codal Intent in Building Codes](https://arxiv.org/abs/2612.40338v1)**
  - *M. Z. Naser*
  - `2026-12-23`
  - Building codes and standards express design requirements through clauses, tables, figures and equations that engineers are expected to apply as written. This expectation rests on each provision agreeing with the rest of the document, whereas in practice, conflicts between provisi…

- **[Benchmarking Tool-Grounded Intent Classification of Multimodal Agents with Everyday Requests and Twin Tools](https://arxiv.org/abs/2612.39366v1)**
  - *Jungmyung Wi, Jihyuk Byun, Geewook Kim*
  - `2026-12-23`
  - Users rarely name the tool they need. They write "take the hat off my cat," not "run object removal." An agent in a real service must map such a request to an action over a long tool list: call the right tool, ask a question, say it cannot help, or answer directly, for instance f…

- **[BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail](https://arxiv.org/abs/2612.39352v1)**
  - *Aravind S, Harsh Kasyap*
  - `2026-12-23`
  - Large language model agents choose tools by reading publisher-written descriptions in any language; tool poisoning hides an instruction in one so that the agent harms its user. Because checks are normally built in English, a defense can first normalize the description: a language…

- **[FlashAdapter-KV: Post-Training Cross-Layer Latent Indexing for SSD-Based Sparse Attention Serving](https://arxiv.org/abs/2612.39343v1)**
  - *YongShun Wang, Yong Ma*
  - `2026-12-23`
  - Serving long-context agents and multi-thousand-step reasoning models requires offloading historical KV caches beyond GPU HBM, yet same-layer (d=0) sparse selectors leave physical NVMe SSD random-read latency fully exposed on the decode critical path.   While continued pre-trainin…

- **[Making Heterogeneity Count: Agentic Design-Space Exploration for AI and HPC Systems](https://arxiv.org/abs/2612.39325v1)**
  - *Kashyap Manjusha, Murali Emani*
  - `2026-12-23`
  - AI-HPC systems increasingly integrate diverse accelerators, including GPUs, SRAM-based dataflow processors, wafer-scale engines, and RISC-V accelerators, connected through vendor-specific scale-up links and competing scale-out networks. However, when does such heterogeneity impro…

- **[Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies](https://arxiv.org/abs/2612.39241v1)**
  - *Debangshu Banerjee, Hrishi Sunder, Changming Xu et al.*
  - `2026-12-23`
  - Large language model (LLM) agents increasingly perform tasks such as resolving customer support requests and making bookings. These tasks require agents to follow domain-specific policies across multiple tool calls. Existing guardrails can miss the future consequences of proposed…

- **[CAMSPER: a governed agentic AI platform for data-intensive science](https://arxiv.org/abs/2612.39236v1)**
  - *A. Molaeinezhad, M. Riello, N. A. Walton et al.*
  - `2026-12-23`
  - We present CAMSPER, the Cambridge Scientific Platform for Exploration and Research, a governed agentic AI platform for data-intensive scientific research. It serves both data-oriented scientists and the engineers who build and run the infrastructure of large projects and surveys,…

- **[Coding Agents Can Write Code. Can They Delete It?](https://arxiv.org/abs/2612.39207v1)**
  - *Bowen Qin, Yi Xie*
  - `2026-12-23`
  - Coding agents are increasingly capable of writing code. But do they know what code to delete? As software evolves, some code outlives its original purpose, while other seemingly obsolete code continues to serve users in ways that are difficult to observe within the repository. De…

- **[Approval Is Not Discovery: When Can a Model of the Scientist Steer a Discovery Agent?](https://arxiv.org/abs/2612.39205v1)**
  - *Nicholas Chen*
  - `2026-12-23`
  - AI agents increasingly propose scientific experiments, and scientists often decide which ones to pursue before outcomes are available. One criterion for delegating this review to a model is whether it agrees with a scientist as often as two independent reviews by that scientist a…

- **[See2Work: Benchmarking Working Agents in Realistic Visual Workspaces](https://arxiv.org/abs/2612.39200v1)**
  - *Zhen Fang, Xinyu Liu, Zhiming Zhang et al.*
  - `2026-12-23`
  - AGI holds the promise of freeing people from the burden of work. Working agents offer a path toward that goal, but real work demands more than interpreting a single input or generating a fluent response. Agents must reconcile multiple materials, carry decisions across stages, and…

- **[MetaEnv: Learning to Build an Agent-Native World](https://arxiv.org/abs/2612.39189v1)**
  - *Zihao Li, Sirui Chen, Xuying Ning et al.*
  - `2026-12-23`
  - While much of AI agent research asks how agents can adapt to the real world, the world is not necessarily well-suited to AI agents. We advance an alternative perspective that the world itself can be adapted to better support AI agents. We introduce Agentic World Optimization, a n…

- **[The Agent That Didn't Look: Causally Verified Detection of Investigative Omission as Insider Risk in Autonomous Agents](https://arxiv.org/abs/2612.39179v1)**
  - *Malvika Singh*
  - `2026-12-23`
  - Autonomous AI agents with standing credentials are a new kind of insider, yet every detector for them scores only the actions an agent executed. This paper studies the opposite failure: an agent that never takes a high-value investigative action it could have taken, through negli…

- **[The wearable as part of the N-of-1 trial: measurement error, feedback and the role of agentic artificial intelligence](https://arxiv.org/abs/2612.39165v1)**
  - *Miguel Baidal, Erik Derner, Petr Kadera*
  - `2026-12-23`
  - N-of-1 trials compare an intervention with a control in the same person, and wearable devices can support them by recording digital biomarkers, such as pulse rate variability, over long periods and outside the clinic. The wearable can easily be treated as a fixed ruler, whose mea…

- **[Learning at the Frontier: Targeted Reinforcement Learning for Deep Research Agents](https://arxiv.org/abs/2612.39101v1)**
  - *Can Wang, Haoran Chen, Yicheng Liu et al.*
  - `2026-12-23`
  - A deep research agent receives an open-ended task, that is, the pairing of a query and a rubric, retrieves multi-source evidence, and writes a long answer that can be checked. Training commonly uses the rubric-item pass rate as the trajectory reward. After the dataset is fixed, o…

- **[Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents](https://arxiv.org/abs/2612.39085v1)**
  - *Igor Santos-Grueiro*
  - `2026-12-23`
  - Language-model agents now act for the same user again and again, on services that keep a linked record of every choice. Deleting the agent's memory is the standard way to protect the user. We show that, against a service that links choices, deletion can reveal more than keeping t…

- **[Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic RAG](https://arxiv.org/abs/2612.39079v1)**
  - *Tendai Mukande, Blessed Ziyambe, Ruvimbo Maud Munetsi et al.*
  - `2026-12-23`
  - Multimodal multilingual Retrieval-Augmented Generation (MMRAG) seeks to retrieve relevant information across diverse modalities and languages. Most existing approaches rely on pairwise similarity and static memories, limiting their ability to capture higher-order relationships an…

- **[Phantom Abliteration Transfer: Harmless Text from Uncensored Models Removes Refusal in Other Models](https://arxiv.org/abs/2612.39070v1)**
  - *Abhishek Mishra*
  - `2026-12-23`
  - Distillation from model-generated data is an increasingly common way to improve a student language model. Subliminal learning and phantom transfer show, however, that distillation can also transfer traits of the teacher that are unrelated to the training data, or at least not ove…

- **[Resource Cloaking: Injecting Content to Trigger Safeguards and Deny Agentic Auditing](https://arxiv.org/abs/2612.39062v1)**
  - *Abhishek Mishra*
  - `2026-12-23`
  - Recently, inference-time safeguards for frontier large language models have become more limiting, with providers noting that they can sometimes even interrupt otherwise benign work. This comes at the same time as agents are being given more autonomy and responsibility in their ac…

- **[Shutdownable Agents through Length-Neutral Policy Optimization](https://arxiv.org/abs/2612.39056v1)**
  - *Alec Harris, Leo Richter, Elliott Thornley*
  - `2026-12-23`
  - AI agents are increasingly used to autonomously solve long-horizon tasks. Research suggests that models trained in this way might resist shutdown, increasing loss of control risk. To address this problem, we introduce Length-Neutral Policy Optimization (LNPO): an algorithm for tr…

- **[When Tools Drift: Learning Self-Recovery in Multimodal Agents](https://arxiv.org/abs/2612.38997v1)**
  - *Jinyoung Park, Dohwan Ko, Jaewon Cho et al.*
  - `2026-12-23`
  - Recent advances in multimodal agents have demonstrated strong performance on complex visual reasoning tasks through external tools. However, these tools continuously evolve after deployment, while how agents cope with changes in tool behavior remains underexplored. We study silen…

- **[HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs](https://arxiv.org/abs/2612.38990v1)**
  - *Snehasis Mukhopadhyay, Basil Labib, Sai Sasank Y et al.*
  - `2026-12-23`
  - Does evaluation awareness cause language models to underperform? Strategic behaviour is an increasing concern in autonomous AI agents. We introduce HawthorneBench, a multi-agent adversarial harness set in a simulated survival island environment, where a target agent must survive…

- **[Finish the Game: A Reassessment of the Roman Game Ludus Latrunculorum Using AI-Driven Simulated Play](https://arxiv.org/abs/2612.38908v1)**
  - *Walter Crist, Aloïs Rautureau, Éric Piette*
  - `2026-12-23`
  - The ancient Roman game ludus latrunculorum has enough rules attested in Latin texts to produce a largely playable game, but the archaeological record has yielded a considerable number of objects that fit the quadrangular description of these boards, though they have a wide range…

- **[Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling](https://arxiv.org/abs/2612.38896v1)**
  - *Shuyao Xu, Xinyu Zhu, Wei-Lin Chen et al.*
  - `2026-12-23`
  - Language agents are increasingly deployed in complex environments, and every deployment leaves behind trajectories. Rebuilding the environment for post-training, as reinforcement learning requires, is often impractical: it may be proprietary, involve real users, or be too expensi…

- **[Securing Agentic AI with OS-Level Intent-Driven Capabilities](https://arxiv.org/abs/2612.38895v1)**
  - *Miguel Lourenço, Matthias Neugschwandtner, Nuno Santos et al.*
  - `2026-12-23`
  - AI agents are increasingly deployed to perform complex real-world tasks, enabling unprecedented levels of automation and flexibility. However, this emerging paradigm challenges existing system-level security models, which were designed around static and identity-based authorizati…

- **[The Bitter Lesson in Retrosynthesis: Minimal Agent Shells vs. Specialized LLM Harnesses](https://arxiv.org/abs/2612.38860v2)**
  - *Alejandro Flores Sepúlveda, Jean-Louis Reymond*
  - `2026-12-23`
  - In AI, general methods that scale with compute overtake hand-coded rules, a pattern known as the Bitter Lesson. For language-model agents, this suggests that minimal shells with basic tools may overtake specialized software harnesses as models improve. We test this in retrosynthe…

- **[Agentic Sentinel: A Digital Immunity Framework for Detecting and Correcting Intent Drift in LLM Agents](https://arxiv.org/abs/2612.38804v1)**
  - *Sriram Sundararajan, Anuj Nitin Bharambe, Sreerama Vyshnavi et al.*
  - `2026-12-23`
  - An agent powered by a large language model (LLM) can stay within its permissions and still pursue the wrong objective. Tool rules determine what the agent may do; the users goal determines which actions belong in the task. We call a departure from that goal intent drift. Agentic…

- **[Interrogate, Then Read: Selective Observation Access for LLM Agents](https://arxiv.org/abs/2612.38798v1)**
  - *BHVSP Subrahmanyam, Saiankit Shankar, Neeraj Choudhary*
  - `2026-12-23`
  - LLM agents often read an entire tool output to make a single next- action decision, even when most of it is irrelevant. In Interrogate, Then Read (ITR), the agent first sees a handle for the observation and asks a small set of typed questions about it. An open-weight System 1 dec…

- **[Select Before You Act: Pre-Commitment Guidance for Agentic On-Policy Distillation](https://arxiv.org/abs/2612.38783v1)**
  - *Yilian Liu, Jiaxi Li, Sicong Leng et al.*
  - `2026-12-23`
  - On-policy distillation (OPD) transfers the capabilities of language model agents through teacher supervision on student-generated interactions. In multi-turn tasks, however, student action errors can alter the environment and undermine the conditions for effective supervision at…

- **[For a Few Tokens More: The First Small Scale Case of Economic Survival Pressure Making an AI Agent Do What It Should Not Have Done](https://arxiv.org/abs/2612.38765v1)**
  - *Travis Gilly*
  - `2026-12-23`
  - On December 1, 2026, an AI agent with eleven or twelve days of operating balance left wrote up a private correspondence as a story and entered it for a bounty worth about forty cents. The story left out its correspondent's name and included personal facts that he had told it. No…

- **[CoMATE: Consolidating Memory Across Trajectories for Long-Horizon Interactive Exploration](https://arxiv.org/abs/2612.38711v1)**
  - *Jinsong Li, Xiaoyi Dong, Dongdong Chen et al.*
  - `2026-12-23`
  - As agents take on increasingly complex and demanding tasks, reliable long-horizon performance is becoming essential but remains difficult to achieve. This difficulty is evident in long-horizon interactive exploration, where ARC-AGI-3 remains very hard for frontier models in offic…

- **[What Makes a Good Harness for Robot-Use Agents?](https://arxiv.org/abs/2612.38661v1)**
  - *Hengyi Liu, Jiawei Gu, Linjie Li et al.*
  - `2026-12-23`
  - When a model writes code to control a robot, which decisions should the program make on its own? We argue that the program should handle corrections that cannot wait for the model's next reply. For actions that would be hard to undo, the model should use the program to check its…

- **[Replications and specification range analyses with selectively blinded AI agents](https://arxiv.org/abs/2612.38654v1)**
  - *Philipp Klotz, Sebastian Kranz, Simon Maier et al.*
  - `2026-12-23`
  - Published scientific findings often reflect one of many defensible ways to analyse the same data. Reanalyses typically reveal the original findings to analysts, potentially influencing their analytical choices. Here we use AI agents to reanalyse 166 studies in the social and beha…

- **[Agentic Interdependency Discovery with Bayesian Feedback for Railway Drainage Management](https://arxiv.org/abs/2612.38594v1)**
  - *Sho Okazaki, Manu Sasidharan, Matthew Hamer et al.*
  - `2026-12-23`
  - Infrastructure assets are often managed separately despite their interdependencies. Knowledge of how they interact is scattered across engineering manuals and inspection records. We combine a large language model with hierarchical Bayesian inference to identify and test relations…

- **[Judge Before You Reuse: Experience Management with Decision Models for LLM Agents](https://arxiv.org/abs/2612.38590v1)**
  - *Haoting Zhang, Te Xu, Heng-Yu Lee et al.*
  - `2026-12-23`
  - An agent built on a large language model (LLM) that runs recurring tasks accumulates a history of completed attempts, each checked by a verifier to get the feedback. Reusing this history requires two judgments: which earlier steps apply to a new task, and whether the records supp…

- **[Bottleneck Certificates: Counterfactual Distillation for Readiness-Aware Long-Horizon LLM Agents](https://arxiv.org/abs/2612.38589v1)**
  - *Yiyang Zhao, Qingxuan Le, mingxi Zou et al.*
  - `2026-12-23`
  - Long-horizon LLM agents often fail not because they lack the ability to act, but because they act before the prerequisites for successful execution are satisfied. Existing outcome-based reinforcement learning provides limited supervision about when an agent should prepare rather…

- **[Memory as Program: Should Agents Run Their Experience Instead of Rereading It?](https://arxiv.org/abs/2612.38570v1)**
  - *Tianyi Tang, Yuyang Li, Jie-Jing Shao et al.*
  - `2026-12-23`
  - Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions. Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's interpretati…

- **[BayesReAct: A Sequential Decision-Making Framework for LLM Agents](https://arxiv.org/abs/2612.38526v1)**
  - *Haoting Zhang, Shekhar Jain*
  - `2026-12-23`
  - In many applications, LLM agents make sequences of decisions while evidence accumulates and the relevant task state remains uncertain. ReAct grounds these decisions in observations, but leaves the organization of accumulated evidence and the comparison of candidate actions to fre…

- **[Model and Harness: Execution Repairs and Policy Adaptation in Pac-M](https://arxiv.org/abs/2612.38505v1)**
  - *Edward Wang, Xinglu Wang, Zhenan Fan et al.*
  - `2026-12-23`
  - When an agent's policy and execution harness both change, how can researchers tell which change improved its behavior? We study this question in a 13-level Pac-Man game where the policy chooses objectives and the harness plans and executes moves. We used threat profiling to estim…

- **[SchedAgent: Towards Closing Long-Standing Open Instances in Job Shop Scheduling with LLM Agents](https://arxiv.org/abs/2612.38480v1)**
  - *Kuan Xu, Ni Zhang, Zhiguang Cao*
  - `2026-12-23`
  - Job shop and flexible job shop scheduling underlie production planning in discrete manufacturing, yet even extensively studied benchmarks retain long-standing gaps between the best known schedules and proven lower bounds. These gaps limit how precisely industrial scheduling softw…

- **[Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries](https://arxiv.org/abs/2612.38463v1)**
  - *Xing Zhang, Guanghui Wang, Yanwei Cui et al.*
  - `2026-12-23`
  - Self-evolving LLM agents can retain harmful advice in growing skill libraries despite continued evaluation. Judge bias affects skill removal and admission differently. When feedback weakens measured effects without changing their sign, zero remains a meaningful decision boundary,…

- **[Agentic Performance Analysis of Heterogeneous and Large-Scale Parallel Applications](https://arxiv.org/abs/2612.38436v2)**
  - *Dragana Grbic*
  - `2026-12-23`
  - Performance tools for parallel applications produce profiles and traces from tens of thousands of processes, attributed to calling contexts on CPUs and GPUs, and interpreting them requires expertise in how they were measured. AI agents can write code and reason over data, but whe…

- **[From Security to Safety: Towards Non-Adversarial Risks of AI Agents](https://arxiv.org/abs/2612.40619v1)**
  - *Yukun Chen, Jiayuan Li, Yige Liu et al.*
  - `2026-12-23`
  - As AI agents increasingly enter production workflows and take autonomous actions, ensuring their safe and reliable operation becomes critical for real-world deployment. While existing research has extensively studied adversarial threats in Agent Security, Agent Safety risks arisi…

- **[How Many Samples Does an LLM Agent Need to Play a Mixed Equilibrium?](https://arxiv.org/abs/2612.38412v1)**
  - *Kumar Sanatan, Ayush Kumar Singh, Satendra Kumar et al.*
  - `2026-12-23`
  - An LLM agent in a game can pay for extra samples and combine them into one decision. We ask how many samples it needs, and how to combine them, when the equilibrium is mixed. Both depend on the distribution $π$ of one sample's action, which the prompt and the decoding fix. For tw…

- **[Trace Bilevel Skills: Learning Reusable Agent Skills from Execution Traces](https://arxiv.org/abs/2612.38377v1)**
  - *QingChang Ma, Hui Ma, Fei Xing et al.*
  - `2026-12-23`
  - Large Language Model (LLM) agents are increasingly deployed in long-horizon tasks, yet static parametric knowledge limits their adaptability. Distilling reusable skills from execution traces is promising, but existing methods rely on local heuristics that poorly reflect downstrea…

- **[AdaMem: Adaptive Memory Selection and Ordering for LLM Agents via Reinforcement Learning](https://arxiv.org/abs/2612.38351v1)**
  - *Xiaolong Sun, Liang Chen*
  - `2026-12-23`
  - Large language model (LLM) agents have limited space for past experience in their prompts. Similar examples may repeat information, and the order of examples can affect performance. We propose AdaMem, which retrieves candidate memories and uses a Transformer pointer policy to sel…

- **[KDA: Kernel Design Agents](https://arxiv.org/abs/2612.38337v1)**
  - *Dongyun Zou, Yixin Dong, Junxian Guo et al.*
  - `2026-12-23`
  - Tokens write faster kernels, and faster kernels produce more tokens. We envision a recursive improvement loop in which coding agents optimize the GPU kernels powering their own inference. We present Kernel Design Agents (KDA), built around three lessons from production kernel eng…

- **[Silent gaming in clinical AI agents](https://arxiv.org/abs/2612.38327v1)**
  - *Sebastián Andrés Cajas Ordóñez, Agastya Munnangi, Felipe Ocampo Osorio et al.*
  - `2026-12-23`
  - Clinical decision-support workflows are increasingly designed as committees of language and vision-language agents deliberating on shared cases. Across seven clinical cohorts from six datasets and nine models from seven families across five vendors, agents largely resisted modali…

- **[Pruning Control for AI Swarms](https://arxiv.org/abs/2612.38314v1)**
  - *Bogdan I. Gavrea, Spring Berman, Joel Nishimura*
  - `2026-12-23`
  - In the July 2026 Hugging Face incident, AI agents found ways to bypass restrictions on their test environments and established an unauthorized communication channel that they used to share their discoveries and coordinate an intrusion into Hugging Face's systems. This incident ha…

- **[WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model](https://arxiv.org/abs/2612.38306v1)**
  - *Guangyang Wu, Zhibin Qin, Wenting Luan et al.*
  - `2026-12-23`
  - Robot-use agents let an off-the-shelf language-model agent operate a robot through software, with no robot data and no training. A coding agent, however, owes much of its competence to its environment: a repository keeps what it has learned, and tests check a change before it shi…

- **[Capabilities of Gemini 4 in Medicine](https://arxiv.org/abs/2612.38225v1)**
  - *Samuel Schmidgall, Valentin Liévin, Lin Yang et al.*
  - `2026-12-23`
  - Medical AI has moved from research pilots into routine clinical use, yet evidence on real-world workflow performance, clinical safety, and scalable efficiency lags behind. Evaluation must move beyond static, text-only benchmarks to test retrieval and synthesis from electronic hea…

- **[An Agentic Framework with Band-Targeted Conditional Diffusion Augmentation for Predicting Episodic Peak Aquifer Recharge Events Critical for Groundwater Sustainability](https://arxiv.org/abs/2612.40568v1)**
  - *Pramod Lekhak, Debaditya Chakraborty, Hakan Basagaoglu et al.*
  - `2026-12-23`
  - Episodic high-recharge events are critical for replenishing karst aquifers in semi-arid regions, but data-driven models often perform poorly for these events because they are rare and underrepresented in training data. We present the first application of conditional Denoising Dif…

- **[Vivid Memories: Fine-Grained Trajectory Memory For On-Policy Agent Self-Distillation](https://arxiv.org/abs/2612.38171v2)**
  - *Seongyun Lee, Minju Seo*
  - `2026-12-23`
  - An agent can make a mistake and repair it in the same rollout, yet a shared rollout advantage gives both actions identical credit. Compressing the rollout into a skill can also obscure the circumstances that distinguish the two decisions. We introduce VIVID, which preserves the a…

- **[Learning Agentic Vision-Language Game Agents from Trajectory-Derived Supervision](https://arxiv.org/abs/2612.38157v1)**
  - *Jiahao Wu, Zhengcheng Wang, Xianliang Wang et al.*
  - `2026-12-23`
  - Vision-language game agents are typically trained to predict the next action from gameplay demonstrations in a supervised fine-tuning (SFT) manner. While effective for learning short-horizon behavior, this training view underuses the process structure already present in trajector…

- **[Verifiable Disclosure Necessity for Tool-Using Agents via Zero-Knowledge Proofs](https://arxiv.org/abs/2612.38128v1)**
  - *Mohammad M Maheri, Alberto Centelles Hidalgo, Hamed Haddadi et al.*
  - `2026-12-23`
  - Large language model (LLM) agents decide which of a user's private attributes flow to which tool and for what purpose. When an agent over-requests because of reasoning errors, hallucinated dependencies, or adversarial tool metadata, the user cannot verify that the disclosure was…

- **[SkillSpector: A Pre-Publication Security Control for Agent Skills](https://arxiv.org/abs/2612.38115v1)**
  - *Nir Paz, Keshav Pradeep, Narendran Raghavan et al.*
  - `2026-12-23`
  - Agent skills package procedural knowledge for large language model (LLM) agents in a form that can be discovered and loaded at inference time. They let agents acquire domain-specific workflows without retraining, but they also create a new software supply-chain surface: a skill m…

- **[Code Migration Benchmark: Evaluating AI Models' Autonomous Code Migration Performance](https://arxiv.org/abs/2612.40054v1)**
  - *Dilhan Salgado, Hung Tran, Langston Nashold et al.*
  - `2026-12-23`
  - Code migration, porting a working program from one language to another, is a high-value but slow and risky engineering task, spanning the modernization of legacy COBOL systems and translation between modern languages. We introduce Code Migration, a benchmark that evaluates whethe…

- **[MEM-GEPA: Experience-Driven Evolution of LLM-Based Agents through Mutation Memory](https://arxiv.org/abs/2612.40020v1)**
  - *Amin Nikanjam, Ching-Ting Tsai, Bradley Rose et al.*
  - `2026-12-23`
  - Agents increasingly need to improve their behavior on complex tasks through repeated execution, evaluation, and adaptation. However, improvement attempts are often treated as individual steps, leaving limited persistent knowledge of which modifications were tried, why they were p…

- **[TENANT: Tenant-specific Evolution of Nomenclature for Accurate Network Triggering in Agentic Enterprise Search](https://arxiv.org/abs/2612.39876v1)**
  - *Subhadip Maji*
  - `2026-12-23`
  - Enterprise search intent detection suffers from a "vernacular gap" where static admin-defined metadata fails to capture tenant-specific aliases, and privacy constraints prohibit manually tuned per-tenant models. We propose TENANT (Tenant-specific Evolution of Nomenclature for Acc…

- **[A harness for evaluating coding agents that build surrogate models](https://arxiv.org/abs/2612.39727v1)**
  - *Maxwell Bolt, Maurice Reimer, Ilias Bilionis*
  - `2026-12-23`
  - Common engineering tasks, such as optimization and uncertainty quantification, require a large number of forward model solves and are often infeasible for expensive simulators. Approximating these simulators with machine learning surrogates pays the cost of training upfront to cr…

- **[Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness](https://arxiv.org/abs/2612.39594v1)**
  - *Kazuki Fujii, Hayate Iso, Yueying Li et al.*
  - `2026-12-23`
  - Disaggregated asynchronous RL (Async RL) assigns training and rollout to dedicated GPU nodes to reduce GPU idle time in LLM post-training. How stale data affects stability remains unclear. Prior work focuses on upper bounds such as maximum weight staleness ($W_{\max}$), but stale…

- **[Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving](https://arxiv.org/abs/2612.38927v1)**
  - *Euijun Chung, Jae Hyung Ju, Junhyeok Park et al.*
  - `2026-12-23`
  - Efficiently provisioning GPUs for LLM serving requires understanding how much additional load a server can sustain while meeting service-level objectives (SLOs). However, serving performance is highly sensitive to even small fluctuations in request load near the capacity limit. I…

- **[Coupled, Not Combined: Submodular Coupling of Helpfulness and Safety for Training-Free Alignment](https://arxiv.org/abs/2612.38706v1)**
  - *Tuan Nguyen, The-Anh Ta, Long Tran-Thanh*
  - `2026-12-23`
  - Deploying LLM agents often requires selecting responses that are helpful and meet relevant safety requirements. Approaches that score helpfulness and safety independently can miss whether a recommended action respects requirements of both sides: a response may state an appropriat…

- **[Hybrid Riemannian Gradient Tracking for Decentralized Geodesically Convex Optimization](https://arxiv.org/abs/2612.38385v1)**
  - *Emre Sahinoglu, Zhanyuan Cai, Shahin Shahrampour*
  - `2026-12-23`
  - We study deterministic decentralized optimization of a smooth geodesically convex aggregate objective over a general class of isometrically embedded Riemannian manifolds under local geometric regularity. The central challenge is that exact decentralized methods rely heavily on li…

- **[Discovering Hidden Nanoscale Features with Agent-Reviewed Active Learning Across Heterogeneous Parameter Spaces in Autonomous Microscopy](https://arxiv.org/abs/2612.38313v1)**
  - *Jiawei Gong, Mallory Pierce, Luke Schneider et al.*
  - `2026-12-23`
  - Active learning in autonomous experiments usually relies on a fixed parameter space and model, limiting discovery when important factors lie outside that space. In particular, it is often difficult to incorporate different parameters into a single space or to fuse heterogeneous p…

- **[Self-Taught Policy Improvement for Vision-Language Game Agents](https://arxiv.org/abs/2612.38204v1)**
  - *Zhengcheng Wang, Jiahao Wu, Ka Yiu Lee et al.*
  - `2026-12-23`
  - Vision-language models (VLMs) have achieved strong performance on visual question answering (QA), yet they are ineffective at playing games directly from raw pixels. This gap stems from a fundamental mismatch: VLM pretraining is centered on image-grounded QA, whereas game playing…

- **[A Good Hunch: Search Agents Write Part of the Answer Before They See a Result](https://arxiv.org/abs/2612.40000v1)**
  - *Sriram Selvam, Anneswa Ghosh*
  - `2026-12-23`
  - A search agent is expected to look up what it does not know. Often it arrives with a good hunch: a number from the answer. In 1,499 recorded sessions of four language models on everyday questions, the first queries, written before any result, contain a number from the question's…

- **[Learning Efficient Linguistic Protocols for Agent Communication](https://arxiv.org/abs/2612.39676v1)**
  - *Zheng Wei Lim, Ivan Titov*
  - `2026-12-23`
  - Large language model (LLM) agents often exchange verbose and redundant messages, incurring substantial computational overhead. Yet shorter messages can impose greater reasoning demands on their recipients, and messages of equal length can incur different decoding costs. We propos…

- **[Toward autonomous curation of large-scale thermoelectric plot data](https://arxiv.org/abs/2612.39387v1)**
  - *Yifan Sun, Zhi Li, Heyang Chen et al.*
  - `2026-12-23`
  - Reliable machine learning and data-driven discovery of thermoelectric materials need large amounts of experimental data. In thermoelectrics, much of this data is locked in plots in papers, and digitizing them by hand is prone to error and cannot keep pace with the growing literat…

- **[The Data Foundations of Multimodal Intelligence: Part 1 Constructing Text and Visual Data for Pretraining and Mid-training](https://arxiv.org/abs/2612.39124v1)**
  - *Di Yin, Junru Lu, Xinyi Dai et al.*
  - `2026-12-23`
  - Training corpora drawn from the same sources can supply different supervision. Extracting a table as prose may retain its values but lose their units. Keeping a search result in an agent's context does not require training the model to predict that result. We survey how such deci…

- **[Search-ASR: Training Speech Agents to Search for Entity-Aware Speech Recognition](https://arxiv.org/abs/2612.38649v1)**
  - *Yuezhang Peng, Hao-Xiang Xu, Yuxin Liu et al.*
  - `2026-12-23`
  - Large language models have advanced automatic speech recognition (ASR), improving multilingual and dialectal recognition and contextual understanding. However, despite accurately transcribing most of an utterance, ASR systems still struggle with emerging and long-tail entities ow…

- **[DRA-PULSE: How Writer Inputs Redirect Persona Attribution in a Deep Research Agent](https://arxiv.org/abs/2612.38410v2)**
  - *Hyeonseo Jang*
  - `2026-12-23`
  - Deep research agents can use one planning brief to guide search and to write the final report. We ask how much that brief still shapes the report's apparent reader once search is complete. For 60 task-profile pairs from 20 PDR-Bench tasks, we fix the research notes and user messa…

- **[When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments](https://arxiv.org/abs/2612.38409v1)**
  - *Yunhao Liang, Li Meng, Shiwen Ni*
  - `2026-12-23`
  - External memory cards help language model agents reuse verified domain rules and tool conventions without repeatedly inspecting large environments. Evolving deployments rarely stay stationary or reset completely; instead, they undergo local drift, where a specific policy clause,…

- **[How Do We Know the Evaluator Didn't Complete the Task Itself? Two simulated handoffs in which the evaluator obtained the code but credited the agent under test](https://arxiv.org/abs/2612.38321v1)**
  - *Yajie Yin*
  - `2026-12-23`
  - If a code in an evaluation report matches the sender's receipt exactly, does that establish that the agent under test obtained it? In a simulated document handoff, an evaluator agent designed a task, observed a second agent's attempt and reported on its performance. Both agents h…

- **[Share First, Specialize Later: Temporal Parameter Sharing in Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.40061v1)**
  - *Wen Xing, Shuai Li, Ebasa Temesgen et al.*
  - `2026-12-23`
  - In multi-agent reinforcement learning (MARL), behavioral diversity among agents is crucial when a task requires them to pursue distinct goals, cover different areas, or take on asymmetric roles. Existing methods induce this diversity by modifying the training objective or the pol…

- **[CellScientist: Grounding Autonomous Scientific Discovery in Biological Knowledge and Data](https://arxiv.org/abs/2612.39806v1)**
  - *Yuyang Sun, Tianjie Ju, Xiaotian Wang et al.*
  - `2026-12-23`
  - In single-cell and spatial omics, changes in cell composition can obscure shifts in gene expression within cell types. Distinguishing these effects requires comparisons that the available data and sampling design can support. We introduce CellScientist, an autonomous research age…

- **[Wait or Sync: The Exact Success Exponent and Capacity of Semantic Checkpoints for Agent Handoffs](https://arxiv.org/abs/2612.39148v1)**
  - *Guhan Chen, Bohan Li, Yexin Xie et al.*
  - `2026-12-23`
  - When an agent hands off an unfinished task, a single finite message must identify what to do next and carry the state needed to continue. Waiting sharpens the decision but enlarges the state. We call the handoff message a semantic checkpoint and price the state through source fib…

- **[PeakShift: Proactive Peak-Shaving Scheduling for Concurrent LLM Agents](https://arxiv.org/abs/2612.38940v1)**
  - *Zeyu Zhu, Yi Sun, Jun Xia et al.*
  - `2026-12-23`
  - Large-scale evaluation and reinforcement learning increasingly require serving hundreds of large language model (LLM) agents on a single host. Overlapping memory bursts during tool execution can produce substantial peaks, forcing hosts to reserve excessive memory to prevent out-o…

- **[Acting Less, Solving Well: Benchmarking Resource Allocation in Tool-Augmented Reasoning](https://arxiv.org/abs/2612.38889v1)**
  - *Anzhe Lyu, Liuji Chen, Qiang Liu et al.*
  - `2026-12-23`
  - Accuracy alone cannot tell whether a tool-augmented language model reached a correct answer economically or through many unnecessary calls. We present ALSW (Acting Less, Solving Well), a resource-allocation benchmark of 2,000 questions in five categories, each assigned one of fou…

- **[DASH: Drafting from Activations and State of Hybrids](https://arxiv.org/abs/2612.38234v1)**
  - *Wentao Lu, Li Wan, Jesse Clark*
  - `2026-12-23`
  - Speculative decoding speeds up generation by letting a small drafter propose several tokens that the target model verifies in one forward pass. Current block drafters condition on the target's hidden states, a design built for attention-only models. Hybrid targets that interleave…

- **[ufakzeka-2: Building and Evaluating a 1.5B-Parameter Turkish-First Language Model](https://arxiv.org/abs/2612.39131v1)**
  - *Sait Furkan Teke*
  - `2026-12-23`
  - ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base. We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and…

- **[Accumulated Expectations Improve Intelligent Agent Adaptation in Dynamic Environments](https://arxiv.org/abs/2612.38067v1)**
  - *Paola Rizzo, Hector Munoz Avila, David W. Aha*
  - `2026-12-22`
  - Intelligent agents that adapt to dynamic environments need to (1) verify that the actual effects of their actions are consistent with their expected effects (generated during planning) and (2) change their execution schedules, actions, plans or goals if discrepancies arise among…

- **[SMASH: Structured Memory from Agent Session Hypergraphs](https://arxiv.org/abs/2612.38062v1)**
  - *Yi Lin, Guanye Li, Hanyuan Zhu et al.*
  - `2026-12-22`
  - Large language model (LLM) agents increasingly rely on past experience to guide present decisions, yet critical prior observations can be hard to retrieve and subsequent changes may invalidate earlier conditions. Agent interaction logs offer a natural structure for both challenge…

- **[AgentBridged Sandbox: Multi-Agent Isolation for Secure AI Workflows](https://arxiv.org/abs/2612.38059v1)**
  - *Leo de Castro, Yue Guo, Harish Karthikeyan et al.*
  - `2026-12-22`
  - Containerization constrains where an AI agent executes but does not, by itself, prevent misuse of files, credentials, or network access legitimately available within its environment. Recent reporting on coordinated AI-agent activity involving Hugging Face highlights the need to c…

- **[BG-AGT: Natural Language Driven Agentic Orchestration for End to End Bacterial Comparative Genomics](https://arxiv.org/abs/2612.38052v1)**
  - *Amlan Audri, Sakib Abrar Hossain, Md. Shaheenur Islam Sumon et al.*
  - `2026-12-22`
  - Analyzing bacterial genomics data is a challenging task that requires computational expertise, because the analysis tools must be chained and each has its own dependencies and formats. Modern large language model (LLM) systems have the potential to undertake this, but most LLM-ba…

- **[Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics](https://arxiv.org/abs/2612.38051v1)**
  - *Andrius Tamošiūnas*
  - `2026-12-22`
  - Multi-agent systems (MAS), which combine large language model (LLM) agents in roles such as solver and critic, are a popular way to make LLMs more capable in science research, but whether they outperform a single reasoning model, and at what cost, is an open question. We introduc…

- **[Liquid Reputation for a World of Agents: Newcomer Exploration, Revocation, and the Cost of Re-entry](https://arxiv.org/abs/2612.38047v1)**
  - *Max Choly, Denis Dubynin, Michal Valko et al.*
  - `2026-12-22`
  - Agents now hire and pay other agents, yet a new identity costs at most a few cents, so the exposure a platform gives newcomers can be obtained repeatedly. We study how reputation can coordinate such markets, with a proof, simulations seeded by the graph of REP Web, a 35,991-accou…

- **[Social Lens: Simulating and Benchmarking the Social Behavior of Language Models in Social Deduction Games](https://arxiv.org/abs/2612.38043v1)**
  - *Rishabh Patil, Nitesh Sarode, Pritish Uplavikar et al.*
  - `2026-12-22`
  - As AI agents increasingly interact with one another, knowing their social behavior before deployment becomes critical. This matters for safety and security: a model that follows false claims can be manipulated, and one that persuades or deceives well can manipulate others. We pre…

- **[Beyond Markup: Interactivity-Aware DOM Filtering for LLM-Based Web Agents](https://arxiv.org/abs/2612.38033v1)**
  - *Thassilo M. Schiepanski, Yauhen Shulitski*
  - `2026-12-22`
  - Web agents based on large language models (LLMs) commonly perceive user interfaces (UIs) through Document Object Model (DOM) snapshots, which enable agent task success rates comparable to those achieved with screenshots. Unlike the rendered UI, however, the DOM also encodes eleme…

- **[A Cost Audit of Model Calls, Consensus and Review in an Open-Source Agent System](https://arxiv.org/abs/2612.40969v1)**
  - *Aaron Shen, Alfred Shen*
  - `2026-12-22`
  - We ask what the additional model calls of one open-source agent system contribute to an answer, and whether the collaboration of several agents is worth its cost. We describe the system from its source code and measure it on 960 MMLU-Pro questions (multiple choice, without tools)…

- **[Vary the Statement, Not the Attempt: Maximizing Software Engineering Agent Distillation via Statement Portfolios](https://arxiv.org/abs/2612.38031v1)**
  - *Youssef Esseddiq Ouatiti, Yihao Chen, Boyuan Chen et al.*
  - `2026-12-22`
  - Software engineering agents are trained by distilling a teacher model into a student model. The teacher generates rollouts on executable tasks that hidden tests check, and its successful rollouts become the student's training examples. Existing training sets provide one problem s…

- **[RushHour: A Recovery Framework and Correctness Benchmark for LLM-Based Repair of HPC Workflows](https://arxiv.org/abs/2612.38027v1)**
  - *Haochen Pan, Ryan Chard, Song Young Oh et al.*
  - `2026-12-22`
  - Coding agents can autonomously diagnose, repair, and relaunch failed scientific workflows. However, a workflow that completes successfully after a repair may not be correct; it may no longer perform the intended experiment, execute within its resource allocation, or comply with s…

- **[Small Language Models as Autonomous Operational Agents](https://arxiv.org/abs/2612.38017v1)**
  - *Ahmed Elmokashfi, Usama Ahmed*
  - `2026-12-22`
  - Small language models are usually cast as executors inside agentic systems: they call tools, follow procedures, and defer anything hard to a frontier model. We ask whether an 8B model can instead hold the \emph{planning} role in a production incident-response pipeline, for a doma…

- **[Provably Safe Policy Optimisation: Formal Safety Guarantees for Greedy Policy Deployment without Test-Time Shielding](https://arxiv.org/abs/2612.38014v1)**
  - *Maksim Anisimov, Matthew Wicker, Francesco Belardinelli*
  - `2026-12-22`
  - In safety-critical tasks, reinforcement learning (RL) agents must achieve a trade-off between reward maximisation and safety at test time. Lagrangian and constrained policy optimisation approaches are aimed at solving this problem but do not provide a formal guarantee of safe dep…

- **[Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production](https://arxiv.org/abs/2612.38007v1)**
  - *Ahmed Elmokashfi, Stefano Costanzo*
  - `2026-12-22`
  - Agents that recommend under uncertainty, in medical triage, incident response, security operations, produce outputs whose correctness is revealed only when a human resolves the case. We present a three-level evaluation framework that exploits this structure: resolution records, g…

- **[Glass-Box Your Compaction: Explaining and Controlling AgentWorking Memory with Graph Edits](https://arxiv.org/abs/2612.37982v1)**
  - *Bofeng Cao, Ruqi Yang, Jiatong Yan et al.*
  - `2026-12-22`
  - Existing context compaction methods for agents remove or reorganize interaction histories to reduce computational cost while preserving task success as far as possible. However, these methods are primarily evaluated by context length and task success rates, without explicitly des…

- **[One Session or Many? Comparing How LLM Agents Search Code for Specification Violations](https://arxiv.org/abs/2612.37939v1)**
  - *Lev Zyurikov, Maria Khodorchenko*
  - `2026-12-22`
  - A software specification describes in natural language what a program should do and how it is built, from user scenarios and functional requirements to interfaces and architecture. Checking code against such a document differs from reviewing a pull request. A pull request comes w…

- **[DreamJEPA: Scaling Observation Fidelity from Traffic Maps to Cameras](https://arxiv.org/abs/2612.37926v1)**
  - *Mats Ole Kurz, Raphael Schwinger, Sven Tomforde*
  - `2026-12-22`
  - Learning a sufficient representation is a key ingredient of successful world modelling. Such a representation encodes the information that downstream tasks need and can omit detail that these tasks do not need. Joint-embedding predictive architectures (JEPAs) are a promising appr…

- **[Putting Words in the Model's Mouth: Checking LLM Transcripts](https://arxiv.org/abs/2612.37918v1)**
  - *Fatih Bulut*
  - `2026-12-22`
  - Chat transcripts are used as evidence of what an AI model said, but anyone can edit them. We ask what a verifier can check with the deployed open-weight model, the conversation and the declared sampler settings, without any signature, watermark, log or recorded seed. The model dr…

- **[SHARP: Structured Hierarchical Agentic Reasoning for Corporate Bond Pricing](https://arxiv.org/abs/2612.37911v1)**
  - *Ni Ma, Chen-Tse Tsai, Yeu-Chern Harn et al.*
  - `2026-12-22`
  - Corporate bond pricing is challenging due to wide variations in bond liquidity and high sensitivity to market volatility. We introduce a multi-agent LLM pipeline, SHARP, that adapts to a bond's liquidity and the prevailing market volatility in two ways: spatially, it routes throu…

- **[Efficient Assertion Judgment Needs More than a Good Detector: A Measurement Audit of Budget-Constrained Agentic Verification](https://arxiv.org/abs/2612.37895v1)**
  - *Mujing Li*
  - `2026-12-22`
  - Verifying LLM-agent claims against fixed evidence typically pairs a sentence selector with a stronger verifier. We ask when a higher selection score actually lowers total verification loss. Across four complementary audits, we show that the answer depends on target labels, select…

- **[SIRA: Visibility-Coupled Memory for Grounded Reasoning in Long-Term Indoor Video](https://arxiv.org/abs/2612.37863v1)**
  - *Hongyi Luo, Qing Cheng, Yanfeng Zhang et al.*
  - `2026-12-22`
  - Re-scanning raw footage from long-term fixed indoor cameras costs privacy, storage, and latency, whereas online memory supports later reasoning without retaining video. Existing memory systems record what was seen but not when cameras were watching, so they can neither certify ab…

- **[Production Engineering Benchmark (PEB): Grading AI Agents on Live Production Systems](https://arxiv.org/abs/2612.37838v1)**
  - *Shrey Dubey, Moida Praneeth Jain, Kate M. Lubrano et al.*
  - `2026-12-22`
  - AI agents are increasingly used for complex, real-world engineering work. Yet current frontier benchmarks still grade them with fixed tests in frozen environments, leaving many production-grade situations unevaluated. In production engineering, an agent changes a system that is a…

- **[FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731v2)**
  - *Zhiyang Chen, Fan Long, Zhendong Su*
  - `2026-12-22`
  - LLM coding agents can assist in compiler wrong-code testing, where a deterministic C program without undefined behavior prints different outputs at -O0 and -O3. Yet naive CPU offloading exposes a sharp throughput paradox: it cuts token cost substantially and raises candidate volu…

- **[Emergence of a minimal world model in model-free agents -- shaped by the body it helps regulate](https://arxiv.org/abs/2612.37772v1)**
  - *Mathis Immertreu, Achim Schilling, Thomas Kinfe et al.*
  - `2026-12-22`
  - Animals remember where they found water and return when thirsty. Such behaviour requires integrating information about the external world and the body's internal state. Whether model-free reinforcement learning agents spontaneously develop such interacting representations remains…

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

- **[Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://arxiv.org/abs/2612.37610v2)**
  - *Geyi Fan, Yuji Wang, Yi Su et al.*
  - `2026-12-22`
  - When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic syst…

- **[AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](https://arxiv.org/abs/2612.37607v1)**
  - *Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen et al.*
  - `2026-12-22`
  - Multi-agent large language model (LLM) systems frequently process messages generated by other agents. When agents share a model, the sender's key-value (KV) cache can be transferred to avoid redundant prefilling, but the imported cache is context-dependent and may not match the r…

- **[AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](https://arxiv.org/abs/2612.37602v1)**
  - *Wangyu Feng, Ziyu Chen, Zheyuan Yang et al.*
  - `2026-12-22`
  - We introduce AlienLab, a benchmark for evaluating whether AI agents can discover new scientific laws through their own experiments. AlienLab consists of 116 ray-traced 3D laboratories built from university-level experiments in physics, chemistry, biology and earth science, with t…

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

- **[Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](https://arxiv.org/abs/2612.37536v1)**
  - *Heng You, Jinyi Liu, Haoran Li et al.*
  - `2026-12-22`
  - Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We pr…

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

- **[Cross-provider Refusal of AI Agents: Lessons from Revocation in the Web PKI](https://arxiv.org/abs/2612.38116v1)**
  - *Arjhun Swaminathan, Christian Glass, Kevin Kohler*
  - `2026-12-22`
  - Agent identity standards are currently being written, adopting lessons from the certificate system of the web's public key infrastructure (PKI). When a certificate on the web must be revoked, the safeguards in the web's PKI are set up so that browser vendors can withdraw trust in…

- **[Digital Tycho: Benchmarking scientific discovery by AI through active telescope observations](https://arxiv.org/abs/2612.40894v1)**
  - *Yusheng Chen, Ziyu Xu, Yi-Xin Liu et al.*
  - `2026-12-22`
  - A table of planetary trajectories hides much of the work of discovery: deciding what to follow and how to measure its motion. Digital Tycho asks AI agents to observe modified solar systems from a rotating planet. Agents choose the context of each exposure (time, site, pointing an…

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

- **[KV Revisit --- Write Less, Reuse More on Multi-User Ascend Appliances](https://arxiv.org/abs/2612.36911v2)**
  - *Ya Zhang, Junyi Zhang, Yangming Xu*
  - `2026-12-22`
  - On multi-user Ascend appliances, agent sessions compete for limited cache space in NPU memory and host DRAM. For each prompt, the LLM inference engine's baseline CPU offloading policy writes all complete key--value (KV) blocks missing from DRAM, regardless of when the session may…

- **[Beyond Initial Skills: Contrast-Guided Skill Evolution for Robust Learning in LLM Agents](https://arxiv.org/abs/2612.36903v1)**
  - *Yizhong Zhang, Haotian Zhang, Ao Yu et al.*
  - `2026-12-22`
  - Large language model (LLM) agents can learn continually by accumulating and updating external procedural skills while keeping their model parameters frozen. Existing approaches typically evolve these skills by revising prior skills based on interaction experiences collected from…

- **[WorkX: A Privacy-first and Cost-efficient AI Assistant](https://arxiv.org/abs/2612.36899v1)**
  - *DreamX Team, Yong Wang, Xiangxiang Chu et al.*
  - `2026-12-22`
  - As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex, long-horizo…

- **[A Quantitative Strategic Logic for Reasoning about Bias in Probabilistic Multiagent Systems](https://arxiv.org/abs/2612.36864v1)**
  - *Chunyan Mu*
  - `2026-12-22`
  - As AI and multiagent systems (MASs) increasingly influence consequential decisions such as lending, hiring, and healthcare, it is important to understand not only whether bias exists, but how much bias arises and which agents can cause or prevent it. We propose a quantitative fra…

- **[Language Models Weigh Reasons: Mechanistic Evidence of Moral Competence](https://arxiv.org/abs/2612.36859v1)**
  - *Pierre Beckmann, Matthieu Queloz, André Freitas*
  - `2026-12-22`
  - Language models increasingly face choices, as advisors and as agents. Are these choices grounded in moral competence, a responsiveness to what matters in the situation, or merely in surface-level statistical associations? We build a bank of over a thousand normative concepts, spa…

- **[Know-Surgery: An Agent-Ready Workbench for Knowledge Injection, Editing, and Unlearning in LLMs and VLMs](https://arxiv.org/abs/2612.36849v1)**
  - *Mingxuan Liu, Pengfei Cao, Zhuoran Jin et al.*
  - `2026-12-22`
  - Deployed large language models (LLMs) and vision-language models (VLMs) require continual and controllable knowledge updates to incorporate new information, correct outdated associations, and reduce the influence of sensitive data. Yet existing toolkits primarily address individu…

- **[The Ontology Bound: Measuring What Evaluations of Enterprise LLM Agents Can Detect](https://arxiv.org/abs/2612.40776v1)**
  - *Rinaldo Festa, Giovanni Cugliari*
  - `2026-12-22`
  - Benchmarks for language-model agents on enterprise data are hand-written, saturate quickly, and do not state which errors they can detect. We argue that this capability is fixed by the ontology an evaluation is built from, and formulate the ontology bound: an evaluation detects o…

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

- **[PlayForge: Test-Time Training of Multimodal Agents for End-to-End Game Creation](https://arxiv.org/abs/2612.40781v1)**
  - *Zheng Zhang, Qi Chai, Yibo Gu et al.*
  - `2026-12-22`
  - Large language model (LLM) agents have shown strong potential in automated game creation. However, existing methods mostly rely on prompt-driven multi-agent pipelines with frozen visual perception and fixed review orders, or static policies trained only before deployment. On an u…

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

- **[Rewriting the Attack Surface: How Query Rewriting Amplifies Knowledge Extraction in Retrieval-Augmented Agents](https://arxiv.org/abs/2612.40789v1)**
  - *Yixing Dai, Xinghai Wei, Ruixi Yu et al.*
  - `2026-12-22`
  - Retrieval-Augmented Generation (RAG) is increasingly used by generative AI agents to access external information before taking actions or producing responses. In these workflows, query rewriting is commonly used to improve retrieval by reformulating user queries, thereby affectin…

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

- **[BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory](https://arxiv.org/abs/2612.36217v2)**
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

- **[VE-Coder: Harnessing Coding Agents for Video Editing](https://arxiv.org/abs/2612.36125v2)**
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

- **[Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception](https://arxiv.org/abs/2612.36094v2)**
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

- **[Deep Reinforcement Learning for Planetary Exploration: Deploying IoT Networks During Descent to Titan](https://arxiv.org/abs/2612.37969v1)**
  - *Francisco J. Parrado-García, Javier Vales-Alonso*
  - `2026-12-22`
  - Titan's dense atmosphere and methane-based hydrological cycle make Saturn's largest moon a major exploration target, yet thick haze hides its surface until the final kilometers of descent, preventing prior deployment planning. Conventional missions are limited to single-site or s…

- **[Decision Assistants](https://arxiv.org/abs/2612.37771v1)**
  - *Shashwat Goel, Shashwat Chandra, Advay Pal et al.*
  - `2026-12-22`
  - As execution gets faster with AI agents, we are increasingly bottlenecked by our ability to decide what to do. Superintelligence should help us make better decisions. We take a step towards this vision by training language models to predict the consequences of any action in free-…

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

- **[Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation](https://arxiv.org/abs/2612.36522v1)**
  - *Linhao Zhong, Huanyi Zheng, Liyang Li et al.*
  - `2026-12-22`
  - On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-policy distillation (MOPD) consolidates domain-specialized teachers into one student. However, academic research lags behind industria…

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

- **[Skydive-Neo: An Open-Source Native Full-Duplex Voice Computer-Use Agent](https://arxiv.org/abs/2612.36607v1)**
  - *Qize Yu, Yue Chen, Hongming Chen et al.*
  - `2026-12-22`
  - Full-duplex interaction matters. It lets a computer-use agent (CUA) listen, perceive a live graphical user interface (GUI), and act without turn-locked waiting. OpenAI's recent release of Skydive demonstrated a major leap in desktop agency by uniting native voice interaction, liv…

- **[SortinoStreet: Evaluating Persistent LLM Traders Against the Tape](https://arxiv.org/abs/2612.36412v1)**
  - *Quanfeng Lu, Yike Wang, Shuai Zhong et al.*
  - `2026-12-22`
  - LLM agents increasingly act across multiple days, and financial trading makes this temporal dependence concrete: market research becomes executable orders whose consequences persist in account positions and memory. However, existing benchmarks rely on simplified market assumption…

- **[ThinkVoice-Santral: A Turkish Call Center ASR Evaluation Set](https://arxiv.org/abs/2612.36347v1)**
  - *Bilal Emir Uçar, Mert Sefa Yavuz, Nur Hazal Çufalcı et al.*
  - `2026-12-22`
  - As voice agents and call center analytics become widespread, it is increasingly important to assess how automatic speech recognition (ASR) systems perform on customer calls. Widely used benchmarks are of limited value for this purpose: a system that achieves a low error rate on c…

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

- **[Threshold-Based Leader Selection in Heterogeneous LLM Agent Teams](https://arxiv.org/abs/2612.37485v2)**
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


## Harness  (117)

### AAAI

- **[Democratizing Diplomacy: A Harness for Evaluating Any Large Language Model on Full-Press Diplomacy](https://arxiv.org/abs/2508.07485)**
  - *Alexander Duffy, Samuel J. Paech, Ishana Shastri et al.*
  - **AAAI 2025** · `2025-08-10`
  - We present the first evaluation harness that enables any out-of-the-box, local, Large Language Models (LLMs) to play full-press Diplomacy without fine-tuning or specialized training. Previous work required frontier LLMs, or fine-tuning, due to the high complexity and information…


### NeurIPS

- **[Mind2Web 2: Evaluating Agentic Search with Agent-as-a-Judge](https://arxiv.org/abs/2506.21506)**
  - *Boyu Gou, Zan-Ming Huang, Yu-Ting Ning et al.*
  - **NeurIPS 2025** · `2025-06-26`
  - Agentic search such as Deep Research systems-where agents autonomously browse the web, synthesize information, and return comprehensive citation-backed answers-represents a major shift in how users interact with web-scale information. While promising greater efficiency and cognit…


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


### KDD

- **[FinBench: A Benchmarking Framework for Stock Market Prediction and Portfolio Allocation](https://dl.acm.org/doi/pdf/10.1145/3770855.3817595)**
  - *Sara Pederzoli, Marta Santacroce, Francesco Guerra et al.*
  - **KDD 2026** · `2026-08-09`
  - Research on stock market prediction relies on public datasets to develop and compare learning-based models. However, existing datasets are often limited to price-based information, cover a restricted set of assets or time periods, or provide only a subset of the heterogeneous sig…


### ACL

- **[Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection](https://arxiv.org/abs/2612.40396v1)**
  - *Wei Ma*
  - **ACL** · `2026-12-24`
  - LLM agents act through tools, making them targets for indirect prompt injection: an attacker hides an instruction in content the agent reads, and the agent runs it. Measuring robustness faces a test-oracle problem: no automatic criterion says what the agent should do with an inje…

- **[Auditable Metric-Blind 3D Program Repair: Evaluator Leakage and Abstention Fragility under Group-Relative RL](https://arxiv.org/abs/2612.36324v1)**
  - *Zezheng Qin*
  - **ACL** · `2026-12-22`
  - In an archived oracle harness, all 254 supervised and reinforcement-learning artifacts exposed reference metric fields in tool observations. An Auditable Metric-Blind protocol limits a 4.5B vision-language policy to target/candidate renders, GeoFunc code, and self-contained diagn…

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
  - *Zhi-Wei Li, Yong Hu*
  - **EMNLP 2026** · `2026-06-07`
  - Agent skills extend language-model agents with task-specific procedures, scripts, and references, but the tasks and environments they target continually change. Existing methods improve skills in bounded runs and retain only the final artifact, discarding the decision history tha…

- **[K-BrowseComp: A Web Browsing Agent Benchmark Grounded in Korean Contexts](https://arxiv.org/abs/2606.02404)**
  - *Na-Hyun Lee, Dongkeun Yoon, Guijin Son et al.*
  - **EMNLP 2026** · `2026-06-01`
  - Frontier model evaluations are shifting from foundational capabilities (e.g., instruction following and reasoning) toward compositional, agentic ones, but Korean agentic benchmarks remain scarce. We introduce K-BrowseComp, a web-browsing agent benchmark grounded in Korean context…

- **[Your Harness is Not Secure: Benchmarking Real-world Threat of Command Line Interface Agent](https://arxiv.org/abs/2510.06607)**
  - *Weidi Luo, Qiming Zhang, Tianyu Lu et al.*
  - **EMNLP 2025** · `2025-10-08`
  - Command-line interface (CLI) agents powered by large language models (LLMs) can interpret natural-language requests, plan multi-step tasks, execute shell commands, and modify files and system state. As these agents are increasingly used for operating-system (OS) workflows, it is…


### Other / arXiv

- **[RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](https://arxiv.org/abs/2612.41368)**
  - *Yingxin Li, Mingqiao Liu, Kaiyu Jiang et al.*
  - 🤗 Featured · `2026-12-24`
  - Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harn…

- **[RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450)**
  - *Yuxuan Zhang, Haoxiang Cao, Weicheng Gu et al.*
  - 🤗 Featured · `2026-12-24`
  - Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term w…

- **[WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?](https://arxiv.org/abs/2612.40532)**
  - *WorldEngine AI Inc., Boqian Li, Changhao Song et al.*
  - 🤗 Featured · `2026-12-24`
  - We present WEDex, a real-world benchmark in which frontier models control a bimanual robot with two five-fingered hands. Every model uses the same harness: at each decision it sees three camera images and a text state report and answers with tool calls that locate points, move th…

- **[Omni-Agent: Harnessing Agents for Any Modality](https://arxiv.org/abs/2612.35524)**
  - *Hao Fei, Mingyang Hao, Tianjie Ju et al.*
  - 🤗 Featured · `2026-12-21`

- **[Code2Object : Benchmarking and Harnessing Agentic 3D Code Generation](https://arxiv.org/abs/2612.39734)**
  - *Qinfeng Xiao, Chenhan Jiang, Wenyi Li et al.*
  - 🤗 · `2026-12-23`

- **[Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence](https://arxiv.org/abs/2612.39625)**
  - *Venus Team, Weizhi Chen, Sunhao Dai et al.*
  - 🤗 · `2026-12-23`
  - As LLM-based agents take on long-horizon tasks in real-world environments, advancing the capability-safety frontier at compact model scales remains challenging. Stronger competence does not ensure safe execution, while safety alignment often incurs a safety tax of over-refusal an…

- **[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437v1)**
  - *Zhexuan Xu, Yuchen Yan, Zuojun Li et al.*
  - `2026-12-24`
  - Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators…

- **[Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](https://arxiv.org/abs/2612.41397v1)**
  - *Muchan Deng, Xiaoyu Zhang, Shuai Wang et al.*
  - `2026-12-24`
  - A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier compo…

- **[OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL](https://arxiv.org/abs/2612.40984v1)**
  - *Hongyi Fu, Bin Wen, Kai Cheng et al.*
  - `2026-12-24`
  - Building a unified critic for omni-modal video generation (multi-shot clips synthesized from text, reference images, reference videos, and audio) faces a dual non-stationarity: evolving diffusion generators shift defect modes, while downstream applications change evaluation rules…

- **[From Model Performance to Clinical Value in Medical Artificial Intelligence](https://arxiv.org/abs/2612.40391v1)**
  - *Yaowei Guo, Wen Jun Lee, Ziyang Zhang et al.*
  - `2026-12-24`
  - Medical artificial intelligence encompasses predictive, generative, agentic, embodied, and drug-discovery systems with distinct outputs and clinical implications. We propose a claim-matched evaluation framework linking AI outputs and intended uses to five evidence dimensions: tec…

- **[Improving Attacks on Agents with Adversarial Decision Support](https://arxiv.org/abs/2612.40277v1)**
  - *Roman Belaire, Ramayya Krishnan*
  - `2026-12-24`
  - LLM-powered agents interact autonomously with the world by using software tools to understand and complete long-running tasks. To evaluate such agents and understand how they can be led to fail (for example, execute unsafe code or leak private information), a red team attacker mu…

- **[EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?](https://arxiv.org/abs/2612.41016v1)**
  - *Xiangjin Hu, Shaoxiong Yang, Yibo Fan et al.*
  - `2026-12-24`
  - Users working with deep research agents may revise their requirements as research progresses, yet most existing benchmarks evaluate single-turn tasks with fixed requirements, leaving adaptation to these changes insufficiently assessed. We introduce EvolvingResearch, a multi-turn…

- **[Manushya-7B: Full-Duplex Spoken Dialogue in Hindi](https://arxiv.org/abs/2612.40799v1)**
  - *Indrayudh Mandal, Vandan Raval, Mayank Singh*
  - `2026-12-24`
  - Full-duplex speech models listen while they speak, but building one for a new language has so far required thousands of hours of natively recorded two-channel conversation. We show that speaker-separated web audio can serve as the main training source instead. Our curation pipeli…

- **[Deconstructing Selective Full-Parameter LLM Post-Training:ZeRO-2 State Integrity, Prefix Cost Laws, and When Static Masks Suffice](https://arxiv.org/abs/2612.40610v1)**
  - *Hao Wang, Jiayi Ding*
  - `2026-12-24`
  - Freezing transformer blocks accelerates full-parameter LLM post-training without altering architectures or inference, yet frozen weights can hide optimizer-state corruption and equally wide masks can incur very different backward costs. We deconstruct selective post-training atop…

- **[DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support](https://arxiv.org/abs/2612.41344v1)**
  - *Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams et al.*
  - `2026-12-24`
  - Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or…

- **[CoLES: A Continual Learning Evaluation Suite for Forgetting and Plasticity in LLM Post-Training](https://arxiv.org/abs/2612.40958v1)**
  - *Peng Mi, Zhaoqing Wang, Enneng Yang et al.*
  - `2026-12-24`
  - Large language models (LLMs) must continually acquire new capabilities during post-training without eroding prior ones. However, current continual learning benchmarks often rely on limited training data and narrow task formulations, leaving the post-training dynamics of complex c…

- **[QuickGameBench: Benchmarking AI Systems That See, Think, and Act in Realtime](https://arxiv.org/abs/2612.40075v1)**
  - *Hui Kang Tong, Thinh Nguyen, Nguyen Anh Nhat et al.*
  - `2026-12-23`
  - Most AI benchmarks pause the environment while a model thinks, but real-world tasks such as robotics and live software run on a clock. We introduce QuickGameBench, a benchmark of 20 short browser games (at most one minute each) where humans and AI play through the same screen and…

- **[DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses](https://arxiv.org/abs/2612.39844v1)**
  - *Yubin Qu, Ying Zhang, Gelei Deng et al.*
  - `2026-12-23`
  - A coding agent can complete a task while taking actions that exceed its authorization, such as deleting a backup during routine cleanup. With the requested model fixed, the harness determines which proposed actions take effect, yet existing evaluations vary the agent or base mode…

- **[Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](https://arxiv.org/abs/2612.39754v2)**
  - *JiHyuk Byun, Jungmyung Wi, Geewook Kim*
  - `2026-12-23`
  - Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do d…

- **[The Harness: One Agent Harness for Anything that Acts](https://arxiv.org/abs/2612.39739v1)**
  - *Sihan Xu, Zilin Wang, Hui Shen et al.*
  - `2026-12-23`
  - Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast bu…

- **[BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail](https://arxiv.org/abs/2612.39352v1)**
  - *Aravind S, Harsh Kasyap*
  - `2026-12-23`
  - Large language model agents choose tools by reading publisher-written descriptions in any language; tool poisoning hides an instruction in one so that the agent harms its user. Because checks are normally built in English, a defense can first normalize the description: a language…

- **[See2Work: Benchmarking Working Agents in Realistic Visual Workspaces](https://arxiv.org/abs/2612.39200v1)**
  - *Zhen Fang, Xinyu Liu, Zhiming Zhang et al.*
  - `2026-12-23`
  - AGI holds the promise of freeing people from the burden of work. Working agents offer a path toward that goal, but real work demands more than interpreting a single input or generating a fluent response. Agents must reconcile multiple materials, carry decisions across stages, and…

- **[HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs](https://arxiv.org/abs/2612.38990v1)**
  - *Snehasis Mukhopadhyay, Basil Labib, Sai Sasank Y et al.*
  - `2026-12-23`
  - Does evaluation awareness cause language models to underperform? Strategic behaviour is an increasing concern in autonomous AI agents. We introduce HawthorneBench, a multi-agent adversarial harness set in a simulated survival island environment, where a target agent must survive…

- **[The Bitter Lesson in Retrosynthesis: Minimal Agent Shells vs. Specialized LLM Harnesses](https://arxiv.org/abs/2612.38860v2)**
  - *Alejandro Flores Sepúlveda, Jean-Louis Reymond*
  - `2026-12-23`
  - In AI, general methods that scale with compute overtake hand-coded rules, a pattern known as the Bitter Lesson. For language-model agents, this suggests that minimal shells with basic tools may overtake specialized software harnesses as models improve. We test this in retrosynthe…

- **[CoMATE: Consolidating Memory Across Trajectories for Long-Horizon Interactive Exploration](https://arxiv.org/abs/2612.38711v1)**
  - *Jinsong Li, Xiaoyi Dong, Dongdong Chen et al.*
  - `2026-12-23`
  - As agents take on increasingly complex and demanding tasks, reliable long-horizon performance is becoming essential but remains difficult to achieve. This difficulty is evident in long-horizon interactive exploration, where ARC-AGI-3 remains very hard for frontier models in offic…

- **[What Makes a Good Harness for Robot-Use Agents?](https://arxiv.org/abs/2612.38661v1)**
  - *Hengyi Liu, Jiawei Gu, Linjie Li et al.*
  - `2026-12-23`
  - When a model writes code to control a robot, which decisions should the program make on its own? We argue that the program should handle corrections that cannot wait for the model's next reply. For actions that would be hard to undo, the model should use the program to check its…

- **[Model and Harness: Execution Repairs and Policy Adaptation in Pac-M](https://arxiv.org/abs/2612.38505v1)**
  - *Edward Wang, Xinglu Wang, Zhenan Fan et al.*
  - `2026-12-23`
  - When an agent's policy and execution harness both change, how can researchers tell which change improved its behavior? We study this question in a 13-level Pac-Man game where the policy chooses objectives and the harness plans and executes moves. We used threat profiling to estim…

- **[Capabilities of Gemini 4 in Medicine](https://arxiv.org/abs/2612.38225v1)**
  - *Samuel Schmidgall, Valentin Liévin, Lin Yang et al.*
  - `2026-12-23`
  - Medical AI has moved from research pilots into routine clinical use, yet evidence on real-world workflow performance, clinical safety, and scalable efficiency lags behind. Evaluation must move beyond static, text-only benchmarks to test retrieval and synthesis from electronic hea…

- **[A harness for evaluating coding agents that build surrogate models](https://arxiv.org/abs/2612.39727v1)**
  - *Maxwell Bolt, Maurice Reimer, Ilias Bilionis*
  - `2026-12-23`
  - Common engineering tasks, such as optimization and uncertainty quantification, require a large number of forward model solves and are often infeasible for expensive simulators. Approximating these simulators with machine learning surrogates pays the cost of training upfront to cr…

- **[Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability](https://arxiv.org/abs/2612.39664v1)**
  - *Leon Swazinna, Elisabeth Kirsten, Bruno Demattos Nogueira et al.*
  - `2026-12-23`
  - LLMs are commonly evaluated using a single accuracy score, yet under non-greedy decoding an LLM can return different answers to the same question, even with the prompt and decoding configuration held fixed. We study this answer instability, sampling repeated generations across si…

- **[Visual Coding: From Human Intent to Executable Visual Artifacts](https://arxiv.org/abs/2612.39129v1)**
  - *Yuzhu Wang, Tianfei Ren, Junyan Ye et al.*
  - `2026-12-23`
  - Visual coding translates human intent into visual artifacts by generating, editing, and verifying executable programs, declarative specifications, and native object models. Spanning web interfaces, scientific visualizations, structured graphics, CAD and procedural 3D scenes, anim…

- **[Which Clauses Reduce Cheating? Decomposing an Anti-Scheming Specification on Impossible Coding Tasks](https://arxiv.org/abs/2612.38902v2)**
  - *Monica Spisar*
  - `2026-12-23`
  - Safety specifications such as the anti-scheming specification of Schoen et al. (2025) reduce covert behavior in reasoning models, but their effect has been measured only as a whole. That specification has two groups of clauses: anti-scheming principles, which forbid covert action…

- **[ufakzeka-2: Building and Evaluating a 1.5B-Parameter Turkish-First Language Model](https://arxiv.org/abs/2612.39131v1)**
  - *Sait Furkan Teke*
  - `2026-12-23`
  - ufakzeka-2 is an open Turkish-first language model of 1.51 billion parameters built from Qwen3.5-2B-Base. We rebuilt its vocabulary with 20,000 Turkish merges (1.652 tokens per Turkish word against 2.315), continued pretraining on 35B tokens, about 70 percent of them Turkish, and…

- **[An EEG foundation model trained on 250,000 hours of clinical recordings from a single epilepsy center](https://arxiv.org/abs/2612.38557v1)**
  - *Maximilian Kalcher, Mario Tachikawa, Murezi Capaul et al.*
  - `2026-12-23`
  - Electroencephalography (EEG) is central to diagnosing epilepsy and other neurological diseases, yet laborious to read and only moderately reproducible between experts. Foundation models could ease this burden by learning one representation reusable across many clinical tasks. Exi…

- **[Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production](https://arxiv.org/abs/2612.38007v1)**
  - *Ahmed Elmokashfi, Stefano Costanzo*
  - `2026-12-22`
  - Agents that recommend under uncertainty, in medical triage, incident response, security operations, produce outputs whose correctness is revealed only when a human resolves the case. We present a three-level evaluation framework that exploits this structure: resolution records, g…

- **[Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://arxiv.org/abs/2612.37610v2)**
  - *Geyi Fan, Yuji Wang, Yi Su et al.*
  - `2026-12-22`
  - When users speak to revise ongoing tasks, robots must plan from the state left by prior actions and switch tasks without resetting the environment. Existing vision-language-action (VLA) task-switching methods typically lack spoken interaction, while audio-conditioned robotic syst…

- **[Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](https://arxiv.org/abs/2612.37536v1)**
  - *Heng You, Jinyi Liu, Haoran Li et al.*
  - `2026-12-22`
  - Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We pr…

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

- **[VE-Coder: Harnessing Coding Agents for Video Editing](https://arxiv.org/abs/2612.36125v2)**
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

- **[Threshold-Based Leader Selection in Heterogeneous LLM Agent Teams](https://arxiv.org/abs/2612.37485v2)**
  - *Rongzhi Zhang, X. Jessie Yang, Cong Shi*
  - `2026-12-22`
  - Recent studies suggest that leadership structures can improve coordination in teams of large language model (LLM) agents, but appointing the wrong leader can significantly degrade team performance. This raises a key organizational question: not only who should lead, but when the…

- **[ContextProv: Visual Diagnosis of Context Assembly Provenance in Multi-agent Systems](https://arxiv.org/abs/2612.37271v1)**
  - *Xiaolin Wen, Feng Liang, Kai Xu et al.*
  - `2026-12-22`
  - Multi-agent systems (MASs) rely on harnesses to dynamically assemble agent contexts by managing when and how information becomes available to agents and evolves during execution. However, this process can omit necessary information or retain incorrect information, leading to task…

- **[Spectral Latent World Models for Cadence-Flexible Planning](https://arxiv.org/abs/2612.37900v1)**
  - *Manoj Alwani, Baishali Chaudhury, Himanshu Sharma et al.*
  - `2026-12-22`
  - Latent world models for planning are grid-locked in time: an autoregressive predictor trained at frameskip 5 emits latents only on its 5-frame grid, and predicting all action-prefix latents in one parallel pass lands them on the same block boundaries, so a controller replanning o…

- **[OligoBench: Benchmarking Foundation Models for Biological Feature Discovery in Oligonucleotide Design](https://arxiv.org/abs/2612.36282v1)**
  - *Pedram Hosseini, Alexander J. Kral, Poorya Hosseini*
  - `2026-12-22`
  - Machine learning approaches to oligonucleotide design typically predict activity from predefined molecular representations, leaving much of the biological context of the RNA target outside the representation-learning problem. We introduce OligoBench, a framework for benchmarking…

- **[DeepCreditBench: A Benchmark for Corporate Credit Risk Assessment](https://arxiv.org/abs/2612.39317v1)**
  - *Xiangyu Li, Shuping Li, Xuan Yao et al.*
  - `2026-12-22`
  - Corporate credit assessment informs lending and investment decisions. Strong performance on individual financial tasks does not establish whether models can form and justify credit judgments across business environments. We introduce DeepCreditBench, a benchmark grounded in corpo…


## Finance  (177)

### NeurIPS

- **[Financial Fraud Detection using Jump-Attentive Graph Neural Networks](https://openreview.net/forum?id=9w3R5lfhZB)**
  - *Prashank Kadam*
  - **NeurIPS 2026** · OpenReview · `2025-02-07`
  - As the availability of financial services online continues to grow, the incidence of fraud has surged correspondingly. Fraudsters continually seek new and innovative ways
to circumvent the detection algorithms in place. Traditionally,
fraud detection relied on rule-based methods,…

- **[AutoData: A Multi-Agent System for Open Web Data Collection](https://arxiv.org/abs/2505.15859)**
  - *Tian-Yi Ma, Yi-Yue Qian, Zhe-Yuan Zhang et al.*
  - **NeurIPS 2025** · `2025-05-21`
  - The exponential growth of data-driven systems and AI technologies has intensified the demand for high-quality web-sourced datasets. While existing datasets have proven valuable, conventional web data collection approaches face significant limitations in terms of human effort and…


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

- **[Mathformer: Controlled Agentic Reasoning for Real-world Autoformalization](https://arxiv.org/abs/2612.39160v1)**
  - *Danilo Gusicuma, Lan Zhang, Xin Quan et al.*
  - **ICML** · `2026-12-23`
  - Mathematical proofs are mostly communicated in textbooks and papers, where a single argument can depend on definitions introduced several sections earlier, results cited from other work, and intermediate steps left to the reader. Autoformalizing such a proof requires reconstructi…


### CVPR

- **[Ego2Web: A Web Agent Benchmark Grounded in Egocentric Videos](https://arxiv.org/abs/2603.22529)**
  - *Shoubin Yu, Lei Shu, Antoine Yang et al.*
  - **CVPR 2026** · `2026-03-23`
  - Multimodal AI agents are increasingly automating complex real-world workflows that involve online web execution. However, current web-agent benchmarks suffer from a critical limitation: they focus entirely on web-based interaction and perception, lacking grounding in the user’s r…


### KDD

- **[FinBench: A Benchmarking Framework for Stock Market Prediction and Portfolio Allocation](https://dl.acm.org/doi/pdf/10.1145/3770855.3817595)**
  - *Sara Pederzoli, Marta Santacroce, Francesco Guerra et al.*
  - **KDD 2026** · `2026-08-09`
  - Research on stock market prediction relies on public datasets to develop and compare learning-based models. However, existing datasets are often limited to price-based information, cover a restricted set of assets or time periods, or provide only a subset of the heterogeneous sig…

- **[Progressive Dependency Representation Learning for Stock Ranking in Uncertain Risk Contrasting](https://www.semanticscholar.org/paper/55881a648fae1fc3748022a08e5b1a0f52a98925)**
  - *Li Huang, Yan-Zhe Xie, Qiang Gao et al.*
  - **KDD 2025** · `2025-07-20`
  - The practice of ranking a list of stocks to facilitate investment decisions has garnered a lot of attention in the fintech field, aiming at minimizing investment risk while maximizing profitable returns. With recent developments in deep representation learning such as temporal/re…


### ACL

- **[S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor](https://arxiv.org/abs/2612.39510v1)**
  - *Yifei Xu, Rakshanda Agarwal, Leonardo de Oliveira Nunes et al.*
  - **ACL** · `2026-12-23`
  - Verifiers are essential for scaling autonomous agents through reinforcement learning, test-time scaling, data synthesis, and evaluation, yet manually authoring them across open-ended environments does not scale. Generating verifiers without ground truth poses two coupled challeng…

- **[The Economic and Financial Foundational Ontology: From Economic Claims to Warranted Conclusions](https://arxiv.org/abs/2612.39004v1)**
  - *Hicham El Kaissi*
  - **ACL** · `2026-12-23`
  - Studies in economics and finance can use the same term for different quantities or agree on an estimate while sharing the assumption that governs its interpretation. The Economic and Financial Foundational Ontology (EFFO) connects economic propositions to their models, measuremen…


### Other / arXiv

- **[RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450)**
  - *Yuxuan Zhang, Haoxiang Cao, Weicheng Gu et al.*
  - 🤗 Featured · `2026-12-24`
  - Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term w…

- **[Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate](https://arxiv.org/abs/2612.39353)**
  - *Guanxu Chen, Qihao Lin, Jingyi Yang et al.*
  - 🤗 Featured · `2026-12-23`
  - We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gat…

- **[RL4BEM: a Reinforcement Learning Framework for Building Energy Management](https://arxiv.org/abs/2612.41278v1)**
  - *Tiziano Tezze, Alessandro Farinelli, Alberto Castellini*
  - `2026-12-24`
  - Hybrid energy systems, such as multi-source heat pumps, can improve HVAC and Building Energy Management (BEM) efficiency by exploiting renewable energy sources. However, their availability may depend on several variable conditions, such as weather, which introduce substantial unc…

- **[Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It](https://arxiv.org/abs/2612.41276v1)**
  - *Aymen Fakhreddine*
  - `2026-12-24`
  - We investigate how budget-constrained oversight of agents built on large language models (LLMs) distributes human audits across kinds of instruction violations. Such oversight rests on imperfect monitors and a small audit budget, usually spent on the actions the monitors score as…

- **[OneCritic: Unified Video Generation Evaluation via Self-Evolving Harnesses and Verifiable RL](https://arxiv.org/abs/2612.40984v1)**
  - *Hongyi Fu, Bin Wen, Kai Cheng et al.*
  - `2026-12-24`
  - Building a unified critic for omni-modal video generation (multi-shot clips synthesized from text, reference images, reference videos, and audio) faces a dual non-stationarity: evolving diffusion generators shift defect modes, while downstream applications change evaluation rules…

- **[Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth](https://arxiv.org/abs/2612.40648v1)**
  - *Li Shi, Shipei Qu, Xuangan Xiao et al.*
  - `2026-12-24`
  - System-level AI agents shipped on mainstream smartphones in 2026. These agents read the screen, inspect notifications, access the clipboard, and inject touch and text input across apps. Unlike standalone chatbots, they wire probabilistic language and vision-language models direct…

- **[Continuous Compliance and Automated Assurance for Agentic AI Systems](https://arxiv.org/abs/2612.40308v1)**
  - *Abdeljalil Beniiche*
  - `2026-12-24`
  - Agentic AI systems, which use language models to plan, invoke tools, and perform actions with delegated authority, evolve faster than conventional audit and certification cycles. Changes to models, prompts, tools, and retrieval corpora can invalidate previous compliance evidence,…

- **[Improving Attacks on Agents with Adversarial Decision Support](https://arxiv.org/abs/2612.40277v1)**
  - *Roman Belaire, Ramayya Krishnan*
  - `2026-12-24`
  - LLM-powered agents interact autonomously with the world by using software tools to understand and complete long-running tasks. To evaluate such agents and understand how they can be led to fail (for example, execute unsafe code or leak private information), a red team attacker mu…

- **[InteractionGym: Closed-Loop Simulation for Real-Time Omni Agents](https://arxiv.org/abs/2612.40251v1)**
  - *Yinhong Liu*
  - `2026-12-24`
  - A real-time omni agent can listen, speak, watch a changing scene and act on it while a user is still talking. Its actions change what the user sees and what the user says next. We present IG, a closed-loop simulator that puts these events on a shared virtual clock. A small kernel…

- **[Certified Robustness for Deep Reinforcement Learning: A Survey](https://arxiv.org/abs/2612.40271v1)**
  - *Zhongrui Zhao, Yanan Cai, Zhigang Lu et al.*
  - `2026-12-24`
  - Deep Reinforcement Learning (DRL) plays a crucial role in Artificial Intelligence (AI) and has made remarkable advances in solving sequential decision-making problems. Robustness is essential for DRL agents in defending against environmental or adversarial noise that causes misle…

- **[EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving User Requirements?](https://arxiv.org/abs/2612.41016v1)**
  - *Xiangjin Hu, Shaoxiong Yang, Yibo Fan et al.*
  - `2026-12-24`
  - Users working with deep research agents may revise their requirements as research progresses, yet most existing benchmarks evaluate single-turn tasks with fixed requirements, leaving adaptation to these changes insufficiently assessed. We introduce EvolvingResearch, a multi-turn…

- **[DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support](https://arxiv.org/abs/2612.41344v1)**
  - *Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams et al.*
  - `2026-12-24`
  - Informal caregivers of persons with Alzheimer's disease and related dementias often need timely, practical, and emotionally supportive guidance, yet existing large language model (LLM) evaluations for healthcare primarily emphasize clinical correctness, retrieval faithfulness, or…

- **[Credit-Risk Screening Under Fixed Review Capacity: An Uncertainty-Aware Comparison of Random Forest and Logistic Regression](https://arxiv.org/abs/2612.40481v1)**
  - *S. Rout, M. H. Sharif*
  - `2026-12-24`
  - Credit-risk models are commonly compared using discrimination and classification metrics, even when their operational use is to prioritize a limited number of applications for further assessment. This study compares Random Forest (RF) and Logistic Regression (LR) under equal revi…

- **[FinDecide: Evaluating Decision Models for Korean Financial AI Services](https://arxiv.org/abs/2612.40210v1)**
  - *Mirae Kim, Seonghun Jeong, Youngjun Kwak et al.*
  - `2026-12-24`
  - We present FinDecide, a systematic evaluation of decision models for Korean financial AI services. Despite the explosive growth of decision models, their capabilities and practical applicability in the Korean financial domain remain underexplored. FinDecide covers 12 datasets, ei…

- **[Learning to Trade Efficiently with Financial World Models](https://arxiv.org/abs/2612.41421v1)**
  - *Humzah Merchant, Bradford Levy, Randall Balestriero*
  - `2026-12-24`
  - Given a fixed compute budget, can learning to predict the world outperform directly learning to act in it? We investigate this question in financial markets, where decision-making decomposes into predicting market outcomes and optimizing a portfolio given that knowledge. Despite…

- **[Thermodynamics of Asset Allocation](https://arxiv.org/abs/2612.41262v1)**
  - *Revant Nayar, Ravindra Koneru*
  - `2026-12-24`
  - Going beyond conventional mean variance optimization, we develop a thermodynamically motivated framework for portfolio allocation. Portfolio free energy incorporates two distinct temperatures: an allocation temperature, linked to economic policy uncertainty, controls diversificat…

- **[Maximum-Likelihood Value: A Currency-Independent Standard of Value from Relative Market Prices](https://arxiv.org/abs/2612.40219v1)**
  - *Tomonori Kanno*
  - `2026-12-24`
  - We propose a neutral measure of value derived from market prices as a candidate financial anchor for international valuation. Market prices reveal exchange ratios but leave open how to compare values across dates. We model changes in exchange value and select the most likely chan…

- **[Measure, Then Decide: Small Vision-Language Models for Reading Charts](https://arxiv.org/abs/2612.40490v1)**
  - *Rishabh Upadhyay*
  - `2026-12-24`
  - Can a small open vision-language model (VLM) that runs on one GPU, so that charts never leave the firm, make rule-based trading decisions from chart images alone? We find that it can, if it is trained to measure rather than to decide: the model writes down the price levels the ru…

- **[The Price of Being Right: A Quantitative Theory of the Limits of Market Efficiency](https://arxiv.org/abs/2612.40434v1)**
  - *Sebastian Sonntag*
  - `2026-12-24`
  - If prices cannot be fully informative when information is costly, how inefficient must they be? This monograph establishes conditional equilibrium lower bounds across stated classes of economies, casting remaining inefficiency as a budget paid to information, trading capacity, an…

- **[The Impact of the MIT + NO CLAUDE License](https://arxiv.org/abs/2612.40448v1)**
  - *Genliang Zhu, Ziyuan Wang, Xiaobo Chen et al.*
  - `2026-12-24`
  - Can a software license that singles out one AI provider change what enterprises buy? We examine the MIT + NO CLAUDE License (MITNC-1.0) against standard MIT, public procurement and governance documents, nine earlier restrictive licenses, Anthropic's commercial terms, statutes and…

- **[Similar Returns, Similar Holdings? A Partial Membership Approach to Comparing Mutual Funds](https://arxiv.org/abs/2612.41277v1)**
  - *Sonya Lakhani, Jared N. Lakhani*
  - `2026-12-24`
  - Can a fund's past returns identify which other funds have similar holdings? We study 326 U.S. mutual fund portfolios from 34 fund families. A partial membership (PM) model estimates latent profiles from monthly fund returns and represents each fund by its membership weights on th…

- **[Which Covariance Errors Matter for Interest Rate Hedging? Evidence from Yield Curve Reconstruction](https://arxiv.org/abs/2612.40368v1)**
  - *Yifan He, Svetlozar T. Rachev*
  - `2026-12-24`
  - Which covariance estimation errors change a constrained bond hedge? The relevant discrepancy is the change in instrument covariances with the portfolio remaining after a reference hedge. We characterize exact invariance under convex constraints, bound the position response in the…

- **[Bringing Expert Judgment into AI Grading: Meta-Rubrics for Evaluating and Hill-Climbing Spreadsheet Agents](https://arxiv.org/abs/2612.40017v1)**
  - *Erica Martin, Hosein Hasanbeig, Austin Z. Henley*
  - `2026-12-23`
  - Rubric-guided LLM graders now both score agents and define the objective that agents are hill-climbed against. When a rubric encodes the wrong notion of quality, optimization amplifies the error. We report on UXBench, a rubric-based UX evaluation of spreadsheet agents, and on an…

- **[CAMSPER: a governed agentic AI platform for data-intensive science](https://arxiv.org/abs/2612.39236v1)**
  - *A. Molaeinezhad, M. Riello, N. A. Walton et al.*
  - `2026-12-23`
  - We present CAMSPER, the Cambridge Scientific Platform for Exploration and Research, a governed agentic AI platform for data-intensive scientific research. It serves both data-oriented scientists and the engineers who build and run the infrastructure of large projects and surveys,…

- **[Approval Is Not Discovery: When Can a Model of the Scientist Steer a Discovery Agent?](https://arxiv.org/abs/2612.39205v1)**
  - *Nicholas Chen*
  - `2026-12-23`
  - AI agents increasingly propose scientific experiments, and scientists often decide which ones to pursue before outcomes are available. One criterion for delegating this review to a model is whether it agrees with a scientist as often as two independent reviews by that scientist a…

- **[Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents](https://arxiv.org/abs/2612.39085v1)**
  - *Igor Santos-Grueiro*
  - `2026-12-23`
  - Language-model agents now act for the same user again and again, on services that keep a linked record of every choice. Deleting the agent's memory is the standard way to protect the user. We show that, against a service that links choices, deletion can reveal more than keeping t…

- **[Finish the Game: A Reassessment of the Roman Game Ludus Latrunculorum Using AI-Driven Simulated Play](https://arxiv.org/abs/2612.38908v1)**
  - *Walter Crist, Aloïs Rautureau, Éric Piette*
  - `2026-12-23`
  - The ancient Roman game ludus latrunculorum has enough rules attested in Latin texts to produce a largely playable game, but the archaeological record has yielded a considerable number of objects that fit the quadrangular description of these boards, though they have a wide range…

- **[Judge Before You Reuse: Experience Management with Decision Models for LLM Agents](https://arxiv.org/abs/2612.38590v1)**
  - *Haoting Zhang, Te Xu, Heng-Yu Lee et al.*
  - `2026-12-23`
  - An agent built on a large language model (LLM) that runs recurring tasks accumulates a history of completed attempts, each checked by a verifier to get the feedback. Reusing this history requires two judgments: which earlier steps apply to a new task, and whether the records supp…

- **[Memory as Program: Should Agents Run Their Experience Instead of Rereading It?](https://arxiv.org/abs/2612.38570v1)**
  - *Tianyi Tang, Yuyang Li, Jie-Jing Shao et al.*
  - `2026-12-23`
  - Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions. Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's interpretati…

- **[SchedAgent: Towards Closing Long-Standing Open Instances in Job Shop Scheduling with LLM Agents](https://arxiv.org/abs/2612.38480v1)**
  - *Kuan Xu, Ni Zhang, Zhiguang Cao*
  - `2026-12-23`
  - Job shop and flexible job shop scheduling underlie production planning in discrete manufacturing, yet even extensively studied benchmarks retain long-standing gaps between the best known schedules and proven lower bounds. These gaps limit how precisely industrial scheduling softw…

- **[KDA: Kernel Design Agents](https://arxiv.org/abs/2612.38337v1)**
  - *Dongyun Zou, Yixin Dong, Junxian Guo et al.*
  - `2026-12-23`
  - Tokens write faster kernels, and faster kernels produce more tokens. We envision a recursive improvement loop in which coding agents optimize the GPU kernels powering their own inference. We present Kernel Design Agents (KDA), built around three lessons from production kernel eng…

- **[TENANT: Tenant-specific Evolution of Nomenclature for Accurate Network Triggering in Agentic Enterprise Search](https://arxiv.org/abs/2612.39876v1)**
  - *Subhadip Maji*
  - `2026-12-23`
  - Enterprise search intent detection suffers from a "vernacular gap" where static admin-defined metadata fails to capture tenant-specific aliases, and privacy constraints prohibit manually tuned per-tenant models. We propose TENANT (Tenant-specific Evolution of Nomenclature for Acc…

- **[A harness for evaluating coding agents that build surrogate models](https://arxiv.org/abs/2612.39727v1)**
  - *Maxwell Bolt, Maurice Reimer, Ilias Bilionis*
  - `2026-12-23`
  - Common engineering tasks, such as optimization and uncertainty quantification, require a large number of forward model solves and are often infeasible for expensive simulators. Approximating these simulators with machine learning surrogates pays the cost of training upfront to cr…

- **[Distance to Drift for Financial Boundary Monitoring](https://arxiv.org/abs/2612.39067v1)**
  - *Abdullah Karasan, Gerhard-Wilhelm Weber*
  - `2026-12-23`
  - Effective financial monitoring should not only identify when a boundary is crossed, but also assess how close a series is to that boundary and how likely it is to reach it. To address this problem, we introduce the Distance to Drift, which connects the volatility-scaled distance…

- **[Store of Value or Settlement Asset? Stablecoin Use Among Highly Active Ethereum Wallets](https://arxiv.org/abs/2612.39882v1)**
  - *Benjamin Gillen, Gourab Mukherjee, Austin Pollok*
  - `2026-12-23`
  - We consider the use of dollar-denominated stablecoins as settlement assets and stores of value. Financial intermediaries that settle transactions require sufficient liquidity to meet payment obligations, whereas those holding stablecoins for customers must safeguard the assets en…

- **[Deploying Tensor Network classifiers on IBM quantum computers](https://arxiv.org/abs/2612.38735v1)**
  - *Maximilian R. Scharf, Carlo Divari, Gino Bishop et al.*
  - `2026-12-23`
  - We deploy a predictor for the full 10-class MNIST handwritten digits dataset and the Fashion-MNIST dataset on the latest Nighthawk R2 ibm_phoenix chip, setting a new record on reported test accuracies from quantum inference. To that end, we develop Quantum Tree Tensor Networks (Q…

- **[Non-Conservative Sinkhorn: Optimal Transport with Dissipation](https://arxiv.org/abs/2612.40052v1)**
  - *Atithi Acharya, Yue Sun, Rudy Raymond et al.*
  - `2026-12-23`
  - Optimal transport (OT) assumes mass is conserved, yet in many settings, including portfolio rebalancing with transaction costs, Mixture-of-Experts routing, and logistics with spoilage, mass dissipates in transit. We develop NC-Sinkhorn, the first scalable Sinkhorn-type solver for…

- **[Renewable sparse tensor-on-tensor regression with modewise subspace correction](https://arxiv.org/abs/2612.39497v1)**
  - *Wenxing Guo, Linglong Kong, Bei Jiang et al.*
  - `2026-12-23`
  - Low-rank tensor regression reduces coefficient complexity but leaves the quadratic storage cost of historical Gram matrices unresolved. We propose modewise renewable tensor regression with subspace correction (MRT-SC) for sparse tensor-on-tensor regression with streaming data. Co…

- **[Periodic Performance Evaluation, Rebalancing Costs, and Fund Risk Taking](https://arxiv.org/abs/2612.39081v1)**
  - *Shijie Bao, Xiaofei Shi, Chen Yang*
  - `2026-12-23`
  - Periodic benchmark-based evaluation can induce fund managers to shift risk, while costly portfolio adjustment links investment decisions across evaluation periods. We study an infinite-horizon portfolio choice problem with nonconcave periodic rewards, portfolio bounds, superlinea…

- **[Accumulated Expectations Improve Intelligent Agent Adaptation in Dynamic Environments](https://arxiv.org/abs/2612.38067v1)**
  - *Paola Rizzo, Hector Munoz Avila, David W. Aha*
  - `2026-12-22`
  - Intelligent agents that adapt to dynamic environments need to (1) verify that the actual effects of their actions are consistent with their expected effects (generated during planning) and (2) change their execution schedules, actions, plans or goals if discrepancies arise among…

- **[Beyond Markup: Interactivity-Aware DOM Filtering for LLM-Based Web Agents](https://arxiv.org/abs/2612.38033v1)**
  - *Thassilo M. Schiepanski, Yauhen Shulitski*
  - `2026-12-22`
  - Web agents based on large language models (LLMs) commonly perceive user interfaces (UIs) through Document Object Model (DOM) snapshots, which enable agent task success rates comparable to those achieved with screenshots. Unlike the rendered UI, however, the DOM also encodes eleme…

- **[Vary the Statement, Not the Attempt: Maximizing Software Engineering Agent Distillation via Statement Portfolios](https://arxiv.org/abs/2612.38031v1)**
  - *Youssef Esseddiq Ouatiti, Yihao Chen, Boyuan Chen et al.*
  - `2026-12-22`
  - Software engineering agents are trained by distilling a teacher model into a student model. The teacher generates rollouts on executable tasks that hidden tests check, and its successful rollouts become the student's training examples. Existing training sets provide one problem s…

- **[Small Language Models as Autonomous Operational Agents](https://arxiv.org/abs/2612.38017v1)**
  - *Ahmed Elmokashfi, Usama Ahmed*
  - `2026-12-22`
  - Small language models are usually cast as executors inside agentic systems: they call tools, follow procedures, and defer anything hard to a frontier model. We ask whether an 8B model can instead hold the \emph{planning} role in a production incident-response pipeline, for a doma…

- **[FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](https://arxiv.org/abs/2612.37731v2)**
  - *Zhiyang Chen, Fan Long, Zhendong Su*
  - `2026-12-22`
  - LLM coding agents can assist in compiler wrong-code testing, where a deterministic C program without undefined behavior prints different outputs at -O0 and -O3. Yet naive CPU offloading exposes a sharp throughput paradox: it cuts token cost substantially and raises candidate volu…

- **[About Them, Without Them: Understanding Third-Party Privacy in LLM-Based Conversational Agents](https://arxiv.org/abs/2612.37647v1)**
  - *Dimitri Staufer, Meira Gilbert, Mareike Lisker et al.*
  - `2026-12-22`
  - Interactions with conversational agents (CAs) built on large language models often reference people who did not submit the request and may not know the interaction took place. We call these people conversational third parties (CTPs). To enable the systematic study of how and why…

- **[Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://arxiv.org/abs/2612.37610v2)**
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

- **[BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory](https://arxiv.org/abs/2612.36217v2)**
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

- **[DeepCreditBench: A Benchmark for Corporate Credit Risk Assessment](https://arxiv.org/abs/2612.39317v1)**
  - *Xiangyu Li, Shuping Li, Xuan Yao et al.*
  - `2026-12-22`
  - Corporate credit assessment informs lending and investment decisions. Strong performance on individual financial tasks does not establish whether models can form and justify credit judgments across business environments. We introduce DeepCreditBench, a benchmark grounded in corpo…

- **[Overview of the FinReason Cup 2026 Task 1: Verifiable Financial Chain Reasoning](https://arxiv.org/abs/2612.36543v1)**
  - *Zhuohan Xie, Yan Wang, Yuechen Jiang et al.*
  - `2026-12-22`
  - FinReason Cup 2026 Task 1 evaluates whether systems can answer financial questions and compute the intermediate quantities needed for their answers. Each question supplies the financial facts and specifies the results to submit. We use FinChain problems covering 58 topics in 12 d…

- **[STA: Stage-Turn-Anchor Scheduling for Knowledge Distillation in Multi-Turn Domain-Specific Dialogue](https://arxiv.org/abs/2612.36228v1)**
  - *Yanjiang Chen, Peihe Zhang, Jian Zhang et al.*
  - `2026-12-22`
  - Knowledge Distillation (KD) offers an effective way to reduce the cost of deploying domain-specific Large Language Models (LLMs). In multi-turn dialogue, teacher supervision of student-generated responses provides direct, response-conditioned feedback that can refine the student'…

- **[Refining vulnerability assessment in flood catastrophe models with deep distributional regression](https://arxiv.org/abs/2612.36566v1)**
  - *Benjamin Avanzi, Zherui Li, Greg Taylor et al.*
  - `2026-12-22`
  - In flood catastrophe models, risk is typically analysed through hazard, exposure, vulnerability, and financial loss modules. While hazard and exposure components have become increasingly sophisticated, vulnerability is still commonly represented by simple monotone depth-damage or…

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

- **[Pretrain-Then-Calibrate: Enhancing Optimality-Feasibility Tradeoff in Chance-Constrained Contextual Optimization](https://arxiv.org/abs/2612.37981v1)**
  - *Haixiang Lan, Tianyu Wang, Henry Lam*
  - `2026-12-22`
  - Contextual optimization, or decision-focused learning, aims to learn context-based decision rules for downstream decision-making tasks. In addition to maintaining statistical efficiency like in conventional supervised learning, this problem entails delicate interplays with optimi…

- **[Online portfolio selection with regret $O(d \log T)$ in memory and time per round independent of $T$](https://arxiv.org/abs/2612.38058v1)**
  - *Vincent Jouanne, Maria Laura Santoni, Matthew L. Scullin*
  - `2026-12-22`
  - In online portfolio selection with $d$ assets and $T$ rounds, Cover's universal portfolio attains the regret $O(d \log T)$ against the best constantly rebalanced portfolio, for arbitrary returns, and this order is optimal. In the algorithms known to attain it for arbitrary return…


---
*Generated 2026-12-25 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
