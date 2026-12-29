# Daily Paper Digest — 2026-12-29 (Tuesday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**427 unique papers** (532 topic-entries — cross-topic papers counted once per category)

---

## Agent  (296)

### AAAI

- **[Prune4Web: DOM Tree Pruning Programming for Web Agent](https://arxiv.org/abs/2511.21398)**
  - *Jia-Yuan Zhang, Kai-Quan Chen, Zhi-Hao Lu et al.*
  - **AAAI 2025** · `2025-11-26`
  - Web automation uses intelligent agents to perform high-level tasks by mimicking human interactions with webpages. Despite recent advances in LLM-based web agents, efficiently navigating complex, real-world webpages remains challenging due to massive DOM structures (10,000 ~ 100,0…


### NeurIPS

- **[Beyond Complex Agents: A Simple Premise Check for Hallucination-Aware VQA](https://arxiv.org/abs/2612.43800v1)**
  - *Michael Diskin, Artem Shelmanov*
  - **NeurIPS** · `2026-12-27`
  - Do more complex agentic workflows reduce hallucinations in visual question answering? This paper examines the question in grounded VQA, where a system must pair each textual answer with pixel-level visual evidence while rejecting questions built on false premises. The baseline ch…

- **[Reproducible Is Not Faithful: Shift-Left CPU Checks Before GPU Replay](https://arxiv.org/abs/2612.42587v1)**
  - *Md Aakib Alam Ansari, Nitin Kishore Sai Samala, Vineet Kumar*
  - **NeurIPS** · `2026-12-26`
  - Reproducibility checks for machine learning papers ask whether released code runs and regenerates the reported numbers. They do not ask whether that code implements the method the paper describes. We study this gap in twenty repositories of accepted papers: sixteen from the NeurI…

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

- **[CVE-Bench: A Benchmark for AI Agents' Ability to Exploit Real-World Web Application Vulnerabilities](https://arxiv.org/abs/2503.17332)**
  - *Yuxuan Zhu, Antony Kellermann, Dylan Bowman et al.*
  - **ICML 2025** · `2025-03-21`
  - Large language model (LLM) agents are increasingly capable of autonomously conducting cyberattacks, posing significant threats to existing applications. This growing risk highlights the urgent need for a real-world benchmark to evaluate the ability of LLM agents to exploit web ap…

- **[SafeArena: Evaluating the Safety of Autonomous Web Agents](https://arxiv.org/abs/2503.04957)**
  - *Ada Defne Tur, Nicholas Meade, Xing Han Lù et al.*
  - **ICML 2025** · `2025-03-06`
  - LLM-based agents are becoming increasingly proficient at solving web-based tasks. With this capability comes a greater risk of misuse for malicious purposes, such as posting misinformation in an online forum or selling illicit substances on a website. To evaluate these risks, we…


### ICLR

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

- **[Data Compression via Coding Agents](https://arxiv.org/abs/2612.43157v1)**
  - *Yaniv Leviathan*
  - **ACL** · `2026-12-27`
  - We present a new data compression paradigm, where an autonomous coding agent synthesizes a self-contained decompressor program directly from the input file. Across 50 files including the complete Canterbury and Silesia corpora, real-world science, systems, and media, and new late…

- **[Cost or Coverage: Agent Orchestration under Access Scopes](https://arxiv.org/abs/2612.43082v1)**
  - *Ziruo Zhao, Zining Zhu*
  - **ACL** · `2026-12-26`
  - As LLM-based multi-agent systems grow more complex, orchestration increasingly requires coordinating specialized agents while controlling resource use. When agents have overlapping access to information sources and different engagement costs, this becomes a joint inference-and-al…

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

- **[K-BrowseComp: A Web Browsing Agent Benchmark Grounded in Korean Contexts](https://arxiv.org/abs/2606.02404)**
  - *Na-Hyun Lee, Dongkeun Yoon, Guijin Son et al.*
  - **EMNLP 2026** · `2026-06-01`
  - Frontier model evaluations are shifting from foundational capabilities (e.g., instruction following and reasoning) toward compositional, agentic ones, but Korean agentic benchmarks remain scarce. We introduce K-BrowseComp, a web-browsing agent benchmark grounded in Korean context…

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

- **[LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](https://arxiv.org/abs/2612.44721)**
  - *Haoxing Chen, Kun Chen, Xueyi Chen et al.*
  - 🤗 Featured · `2026-12-28`
  - We introduce LLaDA3.0-Live, an open-source full-duplex speech-to-speech model integrating a streaming audio encoder, a 7.9B mixture-of-experts language backbone Thinker (1.3B active), and an expressive streaming audio decoder (Talker). Designed for real-time interaction, it align…

- **[C2A-Kernel-Bench: Benchmarking Continuous Kernel Evolution for CUDA-to-Ascend Migration](https://arxiv.org/abs/2612.44332)**
  - *Xianpan Zhou, Yin Zhang, Tao Wu*
  - 🤗 Featured · `2026-12-28`
  - Cross-architecture kernel migration requires both functional correctness and high performance. Adapting to architectural differences often involves repeated profiling, optimization, and validation on target hardware, a feedback-driven process we call Continuous Kernel Evolution.…

- **[Can Image Models Animate on Cue? A Benchmark and Agentic Workflow for GIF Generation](https://arxiv.org/abs/2612.44940)**
  - *Maohua Li, Qirui Li, Peng Chen et al.*
  - 🤗 Featured · `2026-12-28`
  - Image models can now animate: they draw the frames of a motion on one sprite sheet, which is cut into frames and played as a GIF. Existing benchmarks, however, score single images, a few key states of a process, or continuous video, not whether such frames form the requested anim…

- **[ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models](https://arxiv.org/abs/2612.44397)**
  - *Yecheng Wu, Song Han, Han Cai*
  - 🤗 Featured · `2026-12-28`
  - Looped Transformers give each token more computation by applying the same layers repeatedly. Existing approaches typically train looped models from scratch or adapt pretrained base models to use loops. We introduce ReDAPT, a two-stage pipeline that converts fully post-trained non…

- **[WeTrain: Decoupling an Agent-Native Training Control Plane from Heterogeneous Execution Engines](https://arxiv.org/abs/2612.45090)**
  - *Xu Lin*
  - 🤗 Featured · `2026-12-28`
  - Distributed training frameworks differ in when and how external agents can intervene in optimizer updates. We present WeTrain, a control plane that separates agent proposals, policy validation, and execution across heterogeneous training frameworks. A common adapter contract spec…

- **[Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents](https://arxiv.org/abs/2612.44020)**
  - *Emmanuel A. Olowe, Danial Chitnis*
  - 🤗 Featured · `2026-12-27`
  - Measurement automation is a long-horizon task in which later steps depend on earlier instrument states and readings. An autonomous agent must verify instrument identity, match load, range and time base to the signal, allow circuits to settle, acquire fresh readings after each cha…

- **[Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance](https://arxiv.org/abs/2612.42483)**
  - *Jianxing Liu, Wan Huang, Siqi Meng et al.*
  - 🤗 Featured · `2026-12-26`
  - Large language model (LLM) agents fall short in group workflows because single-user designs overlook distributed knowledge, diverging goals, and asymmetric decision authority. Team agents use one or more software agents to help interdependent human members coordinate information,…

- **[Real-Time Computer Use Agents with Asymmetric Self-Play](https://arxiv.org/abs/2612.41976)**
  - *Rongjie Huang, Ao Qu, Kaichen Zhou et al.*
  - 🤗 Featured · `2026-12-25`

- **[Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents](https://arxiv.org/abs/2612.41890)**
  - *Yangzhuo Li, Yifu Chen, Shengpeng Ji et al.*
  - 🤗 Featured · `2026-12-25`

- **[Trust, but Countersign: Building the Laboratory Around Pathology Agents](https://arxiv.org/abs/2612.37636)**
  - *Wenhao Zhang, Zhongliang Zhou, Yi Ping et al.*
  - 🤗 Featured · `2026-12-22`

- **[Semantic dynamics of LLM agent populations as an early warning of hidden cooperation](https://arxiv.org/abs/2612.32309)**
  - *Andrey Seryakov, Max Gordeev, Ivan Lyaptsev*
  - 🤗 Featured · `2026-12-19`

- **[Reelvolve: Recursively Self-Evolving Code-Video Agents](https://arxiv.org/abs/2612.45391)**
  - *Merrick Lei, Yujia Zhang, Longbin Ji et al.*
  - 🤗 · `2026-12-28`
  - Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the inter…

- **[CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis](https://arxiv.org/abs/2612.45348)**
  - *Yunqiao Yang, Yuhao Liu, Jiale Yuan et al.*
  - 🤗 · `2026-12-28`
  - In code-to-video generation, a coding agent writes a scene program whose rendering guides video synthesis. Providing a reference animation lets us test how well a generator follows a plan, but creating that plan is itself part of the task. To evaluate the full pipeline, we introd…

- **[EvilBench:Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences](https://arxiv.org/abs/2612.45258)**
  - *Xinping Lei, Kefan Yu, Jiajun Shi et al.*
  - 🤗 · `2026-12-28`
  - Can autonomous red-team agents translate technical compromise into concrete business consequences? An agent may modify a supplier's bank details yet fail to redirect a single payment because it misunderstands the organization's settlement rules. Achieving such outcomes requires j…

- **[CreativitySuite: A Comprehensive Framework for Benchmarking Creativity in Large Language Models](https://arxiv.org/abs/2612.44378)**
  - *Yiyun Zhou, Fuchao Yang, Feng Chen et al.*
  - 🤗 · `2026-12-28`
  - Creativity is widely regarded as a general capability of intelligence, but its evaluation in large language models (LLMs) remains fragmented across domains and often conflates effectiveness with originality. We operationalize the standard definition of creativity through response…

- **[When Agents Can Rewrite Model Weights](https://arxiv.org/abs/2612.44245)**
  - *Yutao Sun, Yue Xu, Mingshuai Chen et al.*
  - 🤗 · `2026-12-28`
  - Can an LLM agent improve a model's performance by directly editing its weights? Testing coding agents without gradients, we found improving reasoning difficult: fixing a repetition bug accounted for much of a previously reported gain on MATH-500. Agents had more success controlli…

- **[BlenderWorks: Can Multimodal Agents Do Real Work in Blender?](https://arxiv.org/abs/2612.43824)**
  - *Tianfei Ren, Minhao Jing, Haodong Li et al.*
  - 🤗 · `2026-12-27`
  - Multimodal coding agents can already generate plausible 3D assets and scenes in Blender, but whether they can handle real production work remains unclear. A working 3D project is far more than a convincing render: favorable camera angles can hide geometric errors, non-rigid motio…

- **[Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement](https://arxiv.org/abs/2612.43788)**
  - *Ziming Li, Jiatan Huang, Xiaoguang Guo et al.*
  - 🤗 · `2026-12-27`
  - Reliable evaluation is central to self-improving agents. However, evaluation noise makes it difficult to distinguish genuine improvements from random fluctuations. Existing validation strategies often rely on predefined acceptance criteria or fixed evaluation budgets. Yet evaluat…

- **[3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](https://arxiv.org/abs/2612.41291)**
  - *Yuanhang Xiao, Weijia Zhang, Qiyi Wang et al.*
  - 🤗 · `2026-12-27`

- **[MidRobo: Verifiable Data Synthesis and Mid-Training for Embodied Coding Agents](https://arxiv.org/abs/2612.43021)**
  - *Hengyu Shi, Cuijie Xu, Yaqing Sheng et al.*
  - 🤗 · `2026-12-26`
  - Pre-trained multimodal foundation models excel at visual reasoning and coding, making executable code a natural hardware-agnostic interface for robot control. Yet general pre-training involves no physical robot interaction. Models are rarely trained to map visual observations int…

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

- **[OrgLaw: Bridging Organizational Topology and Context Representation via Scaling Laws](https://arxiv.org/abs/2612.44876v1)**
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

- **[GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents](https://arxiv.org/abs/2612.44628v1)**
  - *Jianlei Chang, Weiyu Guo, Xiangyu Xu*
  - `2026-12-28`
  - Robot-use agents (RUAs) leverage the reasoning and coding capabilities of vision-language models to perform robotic manipulation through closed-loop interactions. While online reinforcement learning (RL) has shown promise in improving RUAs, low learning efficiency and limited gen…

- **[PrivRepair: Defending LLM Agents against Privacy Leakage in Multi-Skill Workflows via Task-Aware Bidirectional Tracing and Repair](https://arxiv.org/abs/2612.44616v1)**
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

- **[webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction?](https://arxiv.org/abs/2612.44359v1)**
  - *Xuanwang Zhang, Yuteng Han, Xinyu Liu et al.*
  - `2026-12-28`
  - Coding agents have recently achieved substantial progress in fixing bugs and implementing features within existing repositories, yet building complete real-world applications from scratch remains an open challenge. Existing software-development benchmarks assess only partial aspe…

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

- **[MT-Marathon: Towards Benchmarking Long-Horizon Agentic Translation](https://arxiv.org/abs/2612.44844v1)**
  - *Minghao Wu, Weixuan Wang, Yuchun Fan et al.*
  - `2026-12-28`
  - Large language model agents must plan, use tools, and adapt to feedback to complete tasks over long horizons. Professional translation is a natural example of such a task, as translators must keep related documents consistent through successive revisions. Yet conventional machine…

- **[SABER: Hierarchical Macro-to-Micro 2D Sprite Animation via Programmatic Block Editing and Palette-Aligned Pixel Refinement](https://arxiv.org/abs/2612.44427v1)**
  - *Jiashu Pu, Ling Cheng, Qian Shao*
  - `2026-12-28`
  - 2D pixel-art sprite animation is essential to 2D game development, yet frame-by-frame hand-drawing scales poorly for growing indie teams. To improve indie art production, we train models to animate an artist-approved initial frame from a text motion prompt. Existing methods face…

- **[NormGenesis-Evo: Does Multi-Agent Social Simulation Teach Scope-Sensitive Dialogue Adaptation?](https://arxiv.org/abs/2612.44300v1)**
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

- **[Design of a Sound Static Analyzer with an AI Agent](https://arxiv.org/abs/2612.44039v1)**
  - *Patrick Cousot*
  - `2026-12-27`
  - AI agents can find bugs in programs, but finding none does not prove their absence. We explore another use of an AI agent, Claude, which is to develop a static analyzer by abstract interpretation. Guided by the author, and given the syntax and relational semantics of a small heap…

- **[Executable MCQ: Mining and Evaluating Computational Questions for LLM Agents](https://arxiv.org/abs/2612.44029v1)**
  - *Ruoxi Zhao, Shivanshu Tripathi, Kishor Kumar Bhaumik et al.*
  - `2026-12-27`
  - How much does access to scientific software improve an agent's answers, and how much can the agent infer from the options alone? We introduce Executable MCQ, a framework that uses the same program to compute a reference answer and generate alternatives. By executing a modified pr…

- **[Science Intelligence Index: Measuring How AI Agents Discover, Test, and Improve Scientific Programs](https://arxiv.org/abs/2612.44011v1)**
  - *Hejia Geng, Zesen Huang*
  - `2026-12-27`
  - Can language model agents discover patterns through their own experiments and turn them into programs that work on unseen data, without human guidance during a run? The Science Intelligence Index (SII) compares ten agents on 124 scientific and engineering tasks across 39 fields.…

- **[AgentEDA-Bench: Evaluating the Professional Knowledge and Reasoning of AI Agents in Chip Design](https://arxiv.org/abs/2612.44003v1)**
  - *Hejia Geng, Yimin Gu, Congxing Cai et al.*
  - `2026-12-27`
  - A circuit generator can compute every output correctly yet fail timing at a single width. AgentEDA-Bench evaluates eight systems on 140 hardware and design automation tasks, with 19 to 117 passes. Four systems produced correct logic on all 181 hidden configurations of 14 generato…

- **[Memory Self-Play: Self-Evolving Memory Agents That Learn from Raw Conversations Alone](https://arxiv.org/abs/2612.43997v1)**
  - *Ahmed Bahloul, Sikuan Yan, Yilun Liu et al.*
  - `2026-12-27`
  - Memory is becoming a core capability of LLM agents: it enables LLM agents to record and recall past events and conversation details across many sessions that may span days, months, or years. Training models to manage such memory well remains a central challenge. Existing methods…

- **[When Agents Marry: Mathematical Modeling of the "Ritual Trap" and Out-of-Band Communication in Autonomous Swarms](https://arxiv.org/abs/2612.43945v1)**
  - *Bilal Ahmad, Rajed Mehmood, Naeem ul Hassan et al.*
  - `2026-12-27`
  - The rapid deployment of autonomous multi-agent workspaces powered by Large Language Models (LLMs) introduces complex alignment vulnerabilities that extend beyond traditional single-agent reward hacking. In December 2026, a real-world incident involving OpenAI's experimental EIM-1…

- **[Reconfiguring Scientific Work with AI Agents: A Team Case Study](https://arxiv.org/abs/2612.43932v1)**
  - *Lev Tankelevitch, Siân Lindley*
  - `2026-12-27`
  - Scientific work increasingly incorporates AI agents acting directly on project files, code, and domain tools, yet little is known about how research teams integrate them into collaborative practice. We present a qualitative case study of an interdisciplinary empirical science tea…

- **[Vibe-Attention: A Silicon-Validated 28 nm Attention Chip Designed and Taped Out with AI Agents in Three Days](https://arxiv.org/abs/2612.43926v1)**
  - *Zhishuai Zhang, Zengchun Chen*
  - `2026-12-27`
  - This paper presents Vibe-Attention, an accelerator that computes one complete INT8 attention head, a building block of large language models. AI coding agents led the design under the supervision of two designers, from specification to tape-out in three days. The agents wrote the…

- **[How Long Is Long-Horizon? What the Label Tells Us About Task Length for LLM Agents](https://arxiv.org/abs/2612.43913v1)**
  - *Zihan Chen, Di Mu*
  - `2026-12-27`
  - "Long-horizon" is a common label in research on LLM agents, AI agents built on large language models. In the second half of 2026, 10.3% of arXiv papers on such systems with "agent" in the title use it in the title or abstract. Papers on long-horizon agents do not agree on what it…

- **[Noted, Not Checked: A Colleague's Answer Can End an LLM Agent's Search for Evidence](https://arxiv.org/abs/2612.43858v1)**
  - *Chuangtao Chen, Grace Li Zhang, Ulf Schlichtmann et al.*
  - `2026-12-27`
  - When a colleague has already written down the answer, does an LLM agent still look at the evidence, if that sits with someone else, behind a request and a wait? Unlike work on sycophancy and knowledge conflict, where the evidence is already in the prompt, we measure whether the a…

- **[How Does Communication Fail in Distributed Runtime Agent Coordination?](https://arxiv.org/abs/2612.43804v1)**
  - *Xisen Wang, Zijian Liu, Yaqi Zhao et al.*
  - `2026-12-27`
  - Recently, a growing number of multi-agent systems (MAS) work without a central orchestrator: the agents divide the work among themselves while they run. We refer to this setting as distributed runtime agent coordination (DRAC). In DRAC, agents coordinate through messages: they ex…

- **[SHED: Decoupling Parametric Knowledge from Agentic Capabilities in Large Language Models](https://arxiv.org/abs/2612.43735v1)**
  - *Zhixuan Liu, Wenxuan Zhu, Yu Wu et al.*
  - `2026-12-27`
  - Coding agents can acquire facts on demand via retrieval and tools, yet still rely on model capacity to plan, interpret evidence, and act. We therefore ask: Can parametric knowledge be decoupled from agentic capabilities in LLMs? Probing and intervening on four sparse mixture-of-e…

- **[Business Context Inference for Autonomous Cyber Defense](https://arxiv.org/abs/2612.43714v1)**
  - *Guy Haimovitz, Gal Engelberg, Leon Goldberg*
  - `2026-12-27`
  - Autonomous cyber defense, in which systems assess and respond to threats with little human intervention, is now an explicit goal in enterprise security. Yet its challenge goes beyond speed and is rooted in an asymmetry: an attacker can afford trial and error until an attempt succ…

- **[AlgoEng: Can LLM Agents Speed Up Published Algorithm Implementations?](https://arxiv.org/abs/2612.43668v1)**
  - *Jialong Chen, Shangwen Lv, Xiaochen Cai et al.*
  - `2026-12-27`
  - Agents powered by large language models (LLMs) have shown a remarkable ability to optimize code. However, many benchmarks derive their tasks from performance improvements that developers have already made. In these tasks, we know in advance that a faster implementation exists. Le…

- **[From Favor to Influence: Reciprocity in LLM Decision-Making](https://arxiv.org/abs/2612.43661v1)**
  - *Angana Borah, Edward Ajayi, Rada Mihalcea*
  - `2026-12-27`
  - Large Language Models (LLMs) are increasingly used in extended interactions and multiagent settings, where they exchange information, provide advice, and jointly make decisions. This raises the possibility that prior interaction history may bias later choices. We study reciprocit…

- **[Tool Marks: Tracing Distilled Models Through Their Tool Calls](https://arxiv.org/abs/2612.43650v1)**
  - *Mithil Salunkhe, Shubeeksh Kumaran, Hunar Pasricha et al.*
  - `2026-12-27`
  - Policymakers and frontier labs are increasingly working to prevent illicit distillation, citing missing safeguards, intellectual property, and geopolitical risks. However, existing allegations rely on proprietary API traffic while closed models hide their chains of thought, makin…

- **[Which Memories Should a Dialogue Agent Use? Utility-Based Access to Long-Term Memory](https://arxiv.org/abs/2612.43628v1)**
  - *Anne Dedert, Frederic Kirstein, Terry Ruas et al.*
  - `2026-12-27`
  - Stateful dialogue agents can store the information needed for a request yet answer from stale or distracting memories. Memory access must therefore determine which stored information reaches the generator. Existing systems largely rely on embedding similarity, which captures topi…

- **[Agentic Program Discovery with Local LLMs for Intermittent Spare-Part Demand Forecasting](https://arxiv.org/abs/2612.43594v1)**
  - *Rafet Sifa, Thiago Bell, Tobias Deußer et al.*
  - `2026-12-27`
  - We investigate whether an LLM agent, running on local hardware, can write the forecasting rule for intermittent spare-part demand, where most items record no demand in most months. On three real-world collections, covering spare parts for Royal Air Force aircraft and two collecti…

- **[Deep Learning: A Case-Based Handbook](https://arxiv.org/abs/2612.43566v1)**
  - *Zhuoran Zheng, Runci Bai*
  - `2026-12-27`
  - This case-based handbook teaches deep learning problem-first, from a single training loop to agents, foundation models, and edge deployment. It spans thirteen parts and 159 chapters across two volumes. Volume I is the core path to building, training, and evaluating models: tensor…

- **[FastLoop: Accelerating Inference of Looped Language Models](https://arxiv.org/abs/2612.43564v1)**
  - *David Berghaus, Rafet Sifa, Volkan Cevher et al.*
  - `2026-12-27`
  - Looped language models reuse a block of layers several times per token, which lets a small model match the accuracy of larger ones with a smaller GPU memory footprint. Standard inference, however, runs a token's loops one after another, keeps a separate key-value cache for every…

- **[0xReviewer: Invocation-Grounded Review of Claim Execution Mismatch](https://arxiv.org/abs/2612.43479v1)**
  - *Yu Zhou, Xinyuan Dou, Wei Pang et al.*
  - `2026-12-27`
  - A software submission can be credited for a dependency it never runs. Pitches name machine learning models or software development kits, but repositories may contain dead imports, hardcoded outputs replacing calls or no corresponding code. We call this failure claim execution mis…

- **[Coalitional strategic abilities and coordination in concurrent multi-player games](https://arxiv.org/abs/2612.43472v1)**
  - *Valentin Goranko*
  - `2026-12-27`
  - This paper considers multi-agent systems represented by multi-player concurrent games, where the abilities of coalitions of agents to achieve common goals may crucially depend on their ability to coordinate on a successful (winning) joint strategy in cases where there are several…

- **[RightCall: Routing Agentic Vision by Track Record, Not Tool Descriptions](https://arxiv.org/abs/2612.43463v1)**
  - *Zhipeng Chen, Yumeng Liu, Ge Gao et al.*
  - `2026-12-27`
  - Vision is turning agentic: rather than answer in one pass, a multimodal model plans, calls specialist vision tools, and reasons over what they return. The premise is that more specialists make a more capable agent. We show that it can fail. Given the same 9B backbone and 59 tools…

- **[PCBA-Bench: Can Language-Model Agents Design Circuit Boards That Work?](https://arxiv.org/abs/2612.43456v1)**
  - *Hejia Geng, Jim Chen, Congxing Cai et al.*
  - `2026-12-27`
  - Can an agent deliver a circuit board that works when a supply drops out or a load changes? PCBA-Bench tests four agents on 100 challenging board designs selected using their observed performance. Each agent attempts each task once and passes only if the delivered files meet every…

- **[Editable XRL: Toward Bidirectional Human-Agent Alignment of Rational Decision-Making with Markov Tree Explanations](https://arxiv.org/abs/2612.43451v1)**
  - *Haoyang Chen, Thanh Vinh Vo, Tze Yun Leong et al.*
  - `2026-12-27`
  - Explainable AI (XAI) aids understanding of AI, yet current methods target discriminative tasks (e.g., recognition) and are misaligned with agentic systems that perform rational decision-making. Inspired by operations research, we adopt an aligned Markov decision tree representati…

- **[MolDiscoveryBench: Can AI Agents Make Drug Discovery Decisions from Real Experimental Data?](https://arxiv.org/abs/2612.43443v1)**
  - *Robert Wang, Hejia Geng*
  - `2026-12-27`
  - A discovery team may need to nominate the right molecules, predict their properties within tolerance and preserve their ranking in a new experimental setting. MolDiscoveryBench asks how often language-model agents meet such requirements together. Each of its 100 tasks reconstruct…

- **[Human-Scene Graph: Agentic Body-Aware Spatial Reasoning](https://arxiv.org/abs/2612.43410v1)**
  - *Miroslav Purkrabek, Shihao Wu, Xuepeng Shi et al.*
  - `2026-12-27`
  - AI-glasses assistants and robots must understand how articulated bodies relate to their surroundings over time. Existing work studies scene geometry and human motion largely in isolation. Their joint metric relationships over time remain insufficiently evaluated. We introduce Hum…

- **[Sci-Universe: Scaling Verifiable Scientific Environments via Trajectory Rewinding](https://arxiv.org/abs/2612.43389v1)**
  - *Yuxuan Cai, Jie Zhou, Yutao Yang et al.*
  - `2026-12-27`
  - Autonomous scientific agents need executable, deterministically verifiable environments pairing a researcher's specification, a pre-task workspace, and offline checks. Unlike software engineering, where public pull requests provide issues, repositories, and tests, computational s…

- **[Human-Centered Reinforcement Learning](https://arxiv.org/abs/2612.43363v1)**
  - *Stephanie Milani*
  - `2026-12-27`
  - Artificially intelligent (AI) agents are increasingly entrusted with making decisions in medium- to high-stakes domains such as healthcare, education, transportation, and cybersecurity. Reinforcement learning (RL) offers a natural and powerful framework for training such agents t…

- **[Same Website, Different Implementations: Rethinking Robustness of Web Agents](https://arxiv.org/abs/2612.43324v1)**
  - *Dongjin Kang, Gunhee Kim*
  - `2026-12-27`
  - Web agents are increasingly capable of completing web tasks, but the diversity of real-world websites remains a major challenge to reliable deployment beyond controlled environments. One important but underexplored factor is website implementation: different implementations of th…

- **[AgentOS Governance: Approval, Scope, and Kill-Switch Architecture for Autonomous AI Agents in Regulated Finance](https://arxiv.org/abs/2612.43320v1)**
  - *Naresh Tiwari*
  - `2026-12-27`
  - Autonomous AI agents act: tool calls convert model error or manipulation into operational and financial consequences, so governance must mediate every proposed action before execution. We present an AgentOS architecture of scope (deterministic least-privilege authorisation envelo…

- **[Who Watches the Trader? A Control Architecture and Factorial Simulation for LLM/Agentic AI Safety in Financial Decision-Making](https://arxiv.org/abs/2612.43316v1)**
  - *Naresh Tiwari*
  - `2026-12-27`
  - LLM agents are moving from summarising markets to acting in them, so a manipulated or stale-data trading agent can create irreversible financial positions. We propose WATCHER, a seven-layer control architecture--Witness, Authorize, Throttle, Corroborate, Halt, Evaluate, Record--i…

- **[Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games](https://arxiv.org/abs/2612.43281v1)**
  - *Benedikt Schink, Matin Urdu, Arian Urdu et al.*
  - `2026-12-27`
  - Agents are rapidly acquiring capabilities towards embodied, real-world tasks where they must act in real-time, leveraging past experience towards use in unfamiliar environments. Video games provide a challenging, human-curated suite of environments. Current gaming benchmarks use…

- **[SciEnv-Paper: Scaling Verifiable Scientific Environments from 10K+ Top-Tier Papers with Paired Code and Data](https://arxiv.org/abs/2612.43247v1)**
  - *Yuting Shao, Yutao Yang, Jie Zhou et al.*
  - `2026-12-27`
  - Training and evaluating scientific AI agents requires large-scale, verifiable environments grounded in real research. Yet existing suites remain small or manually curated, focus on AI/ML papers or synthetic simulators, or forgo code execution and deterministic grading. We introdu…

- **[FakeWorldEval400: A Contract-Grounded Benchmark for Evaluating Multi-User Coordination in Language Agents](https://arxiv.org/abs/2612.43175v1)**
  - *Haoen Feng, Siyuan Yin, Renzhang Chen*
  - `2026-12-27`
  - Language agents increasingly operate in workflows involving multiple users, sessions, and evolving permissions, making reliable coordination essential. However, task completion and response quality alone cannot establish whether an agent addresses the correct recipient, respects…

- **[Feedback Bench: Ranking Products by What Their Users Say in Public](https://arxiv.org/abs/2612.43166v1)**
  - *Vivek Kaushal*
  - `2026-12-27`
  - Controlled tests and short expert reviews record little of what it is like to pay for a product and depend on it for months, and solicited ratings reach only the users who are asked. Users write about that in public, week after week. We present Feedback Bench, a method that ranks…

- **[VERDICT: Verification-based Diagnosis via Causal Topology for Multi-Agent Failure Attribution](https://arxiv.org/abs/2612.43098v1)**
  - *Zhengan Zhao, Xia Wang, Kui Wu et al.*
  - `2026-12-27`
  - Figuring out which agent caused a multi-agent system (MAS) to fail and exactly when it happened is still a major challenge. Current methods often ask a large language model (LLM) to review execution logs and identify the responsible agent. The log alone cannot tell us what would…

- **[YuLan-Hybrid: A MoE Language Model with Hybrid Linear and Sparse Attention](https://arxiv.org/abs/2612.43935v1)**
  - *YuLan Hybrid Team*
  - `2026-12-27`
  - Pre-training large language models (LLMs) remains computationally demanding, posing significant barriers to research groups with limited access to large-scale computing infrastructure. In this report, we present YuLan-Hybrid, a 34B-parameter Mixture-of-Experts (MoE) language mode…

- **[Auditing RAG and Agent-Memory Evaluations with Measured Error Rates](https://arxiv.org/abs/2612.43880v1)**
  - *Jason McInerney*
  - `2026-12-27`
  - The accuracy reported for a retrieval-augmented generation or agent-memory system can mislead when its questions are answerable without retrieval, when its judge or answer key grades incorrectly, or when the comparison gives competing systems different token budgets. ProvGauge is…

- **[Escaping Exploitation by Enforcing Exploration in LLM Agents for Materials Discovery](https://arxiv.org/abs/2612.43635v1)**
  - *Shuichiro Ozawa, Izumi Takahara, Teruyasu Mizoguchi*
  - `2026-12-27`
  - Large language model (LLM) agents propose candidates in scientific discovery, learning from the history of their proposals and evaluations. However, LLMs tend to under-explore: proposals stay close to past candidates, and prompts encouraging exploration have reportedly left explo…

- **[Coupled Replay for Selective Inference After Agentic Data Analysis](https://arxiv.org/abs/2612.43409v1)**
  - *Meimei Zhang, Xinang Li, Lu Li et al.*
  - `2026-12-27`
  - An independent permission check can make a data agent's chosen comparison costly to reproduce without changing the null distribution of the estimated effect given that choice. We ask whether the original grant can improve test power when replays request the same table at differen…

- **[FreeInference: Serving Agents, with Agents, for Free](https://arxiv.org/abs/2612.43282v1)**
  - *Muxin Tian, William Nixon, Akira van de Groenendaal et al.*
  - `2026-12-27`
  - Broadening access to AI benefits users while generating production workloads valuable for research on efficient large language model (LLM) serving. Open-weight models alone are insufficient: self-hosting requires computing resources and expertise, while commercial APIs incur recu…

- **[Explainable Reinforcement Learning with Continuous Action Control for Automated Prostate Cancer Intensity Modulated Radiotherapy Planning](https://arxiv.org/abs/2612.43107v1)**
  - *Md Mainul Abrar, Girish Sunkadakatte Chandrappa, Yujie Chi*
  - `2026-12-27`
  - Deep reinforcement learning (DRL) can automate the time-consuming trial-and-error adjustment of treatment planning parameters (TPPs) in inverse radiotherapy planning. However, existing DRL agents rely on discrete actions with predefined adjustment magnitudes, which limits plannin…

- **[Agentic Glossing with Intuition and Lookup at the Field Matters 2027 Shared Task](https://arxiv.org/abs/2612.43975v1)**
  - *Morris Alper, Samopriya Basu*
  - `2026-12-27`
  - To produce interlinear glossed text, a standard format in language documentation, linguists typically use both intuition for the language and lookups in existing documentation. Automatic glossing models, however, mostly rely on only one of these two sources of information. For th…

- **[Active Rule Discovery for Data Agents via Equality Queries](https://arxiv.org/abs/2612.43406v1)**
  - *Meimei Zhang, Wanru Shao, Xinang Li et al.*
  - `2026-12-27`
  - Data agents can generate several programs to compute a business metric, yet the programs may agree even when they all misinterpret the same rule. We ask how an agent can detect and learn from these errors when a reconciliation service keeps report totals confidential and reveals…

- **[Whole-Body Safety in Multiagent Manipulation via Reciprocal Barrier Allocation and Graph Neural Networks](https://arxiv.org/abs/2612.44017v1)**
  - *Phuc Truong Hung Nguyen, Minh Duc Pham, Phuc Truong Loc Nguyen et al.*
  - `2026-12-27`
  - Multiple robotic manipulators, each treated as an agent, operating in a confined and non-convex workspace typically face the following coupled safety problem: Maintaining separation depends on how neighboring agents move, while whole-body containment depends on the full geometry…

- **[W3C: Learning Who-What-When Coordination for Heuristic Lifelong Multi-Agent Path Finding in Warehouse Automation](https://arxiv.org/abs/2612.43337v1)**
  - *Yang Shen, Zhenyi Yi, Ziyi Zhao et al.*
  - `2026-12-27`
  - Lifelong Multi-Agent Path Finding (LMAPF) requires a large fleet of agents to execute continuous task streams within strict runtime budgets. Priority-based heuristic solvers provide efficient collision avoidance, but their handcrafted priority schemes can limit throughput under c…

- **[CORNER: Sample-Efficient Assignment of Language Models in Agentic Workflows](https://arxiv.org/abs/2612.43049v1)**
  - *Aymen Echarghaoui, Ramesh Johari, Emily Fox*
  - `2026-12-26`
  - Agentic workflows decompose a problem into stages, each of which can be run by a different language model. Using the most capable model at every stage can be too costly and may not be warranted as a lower-cost model may be sufficient for some stages. This motivates the search for…

- **[Evaluating the Robustness of MCP Vulnerability Patches Against Tool-Poisoning Attacks](https://arxiv.org/abs/2612.43034v1)**
  - *Aditya Akella*
  - `2026-12-26`
  - The Model Context Protocol (MCP) connects LLM agents to external tools, and its rapid adoption has brought a growing stream of CVE disclosures involving command injection, path traversal, and argument injection. The usual response is a code-level patch, judged successful when the…

- **[How Far Can Agents' Journals and Retrospectives Be Trusted? An Empirical Study of Control Incidents in Production LLM-Powered Agents](https://arxiv.org/abs/2612.43023v1)**
  - *Chadi Abi Fadel*
  - `2026-12-26`
  - Teams that run LLM-powered agents limit them with written rules, tool guards, external controls and reviews. How these controls fare is increasingly studied through records that agents write. We study two such records in a one-person startup, a dated journal and session retrospec…

- **[LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation](https://arxiv.org/abs/2612.42984v1)**
  - *Hejian Sang, Yuanda Xu, Zhengze Zhou et al.*
  - `2026-12-26`
  - Asynchronous on-policy distillation removes the straggler waits of training a student model on its own rollouts with teacher feedback, but stale rollouts destabilize reverse-KL learning. Across 60 math runs and 64k-context multi-turn agents using one teacher score per token, we c…

- **[CORVA: Contract-Orchestrated Visual Agents for Machine Learning Engineering](https://arxiv.org/abs/2612.42961v1)**
  - *Xin Xu, Ke Cheng, Yangru Huang et al.*
  - `2026-12-26`
  - Machine learning engineering agents automate model development by writing code, running experiments and refining candidate solutions. In visual tasks, this workflow must also preserve record identities, image geometry and evaluator formats as outputs pass between stages. A high v…

- **[CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object](https://arxiv.org/abs/2612.42946v1)**
  - *Sunny Raj, Sumit Kumar Jha*
  - `2026-12-26`
  - Vision-language-action (VLA) models can perform many manipulation tasks from text prompts, but they need large demonstration datasets and fine-tuning for each robot and setting. They are often brittle when the robot, camera placement or scene changes. We present CRANE, a training…

- **[Convention Consistency Matters: Reliable Answer Selection in Financial Document Question Answering](https://arxiv.org/abs/2612.42942v1)**
  - *Yuwei Cheng, Qiyuan Liu*
  - `2026-12-26`
  - Question answering over financial documents requires accurate evidence retrieval, numerical computation, and consistent interpretation of reporting conventions. Reporting conventions determine which source editions, reporting periods, data entries, and calculation methods are use…

- **[AdMuse Playable: An Agent for Automated Interactive Ad Production](https://arxiv.org/abs/2612.42888v1)**
  - *Tianyu Chang, Shiyu Tian, Tong Guo et al.*
  - `2026-12-26`
  - Interactive ads turn passive viewing into participation. Game demo ads let users try core gameplay, and product interactive ads reveal a product benefit through a short interaction. Producing a high-quality interactive ad still depends on manual work and typically requires a sign…

- **[Reducing Hallucination in Turkish Tax-Ruling Question Answering: Agentic versus Vanilla RAG at Two Model Scales](https://arxiv.org/abs/2612.42876v1)**
  - *Erdem Atak, Zeynep Bakanoğulları, Ahmet Baran Dinçoğuz et al.*
  - `2026-12-26`
  - In legal and tax question answering a system must not invent answers: refusing beats a confident wrong answer. Retrieval-augmented generation (RAG) lowers but does not remove this risk, and sensitive legal data often forces the use of small local models. We ask whether an agentic…

- **[When Thought Takes Hold: Persistent Reasoning Memory for Long-Horizon LLM Agents](https://arxiv.org/abs/2612.42852v1)**
  - *Wenhao Yuan, Chenchen Lin, Jian Chen et al.*
  - `2026-12-26`
  - Long-horizon LLM agents reason across multiple interaction rounds while incorporating new observations and intermediate results. However, crucial reasoning information may remain implicit in internal representations and be underutilized in subsequent computation, while final answ…

- **[Cyrene: Policy Compliance under Agent Context Compaction via Rule Externalization and Enforcement](https://arxiv.org/abs/2612.42782v1)**
  - *Shenrui Ma, Chong Shi, Qianshan Wei et al.*
  - `2026-12-26`
  - Language model agents use context compaction to manage long interactions. Even when a summary retains a user's instructions, the agent may issue tool calls that violate them. To understand this gap, we conduct a mechanistic analysis of how compaction affects decision-making durin…

- **[EEG-Council: Knowledge-Constrained and Audited Multi-Agent Systems for Trustworthy EEG Analysis](https://arxiv.org/abs/2612.42760v1)**
  - *Wenjun Ma, Changde Du, Dinggang Shen et al.*
  - `2026-12-26`
  - EEG analysis has long relied on manual feature and model selection, while pretraining-based routes demand large-scale data and compute. We present EEG-Council, an end-to-end, traceable, low-cost agent team for EEG analysis: it writes human knowledge as testable rules and a candid…

- **[EvoPart-Agent: Artifact-Grounded Agentic Refinement for Multi-Fidelity 3D-IC Partitioning](https://arxiv.org/abs/2612.42749v1)**
  - *Haoyu Wang, Zixuan Li, Fan Hu et al.*
  - `2026-12-26`
  - Refining logic-to-tier assignments in three-dimensional integrated circuits (3D ICs) requires optimizing physical quality beyond structural cut objectives. Structural proxies are inexpensive but offer limited physical fidelity, whereas detailed evaluation incurs substantial compu…

- **[BIRD: On-Policy Reasoning Distillation for Efficient Embodied AI](https://arxiv.org/abs/2612.42716v1)**
  - *Alessandro Sestini, Florian Fuchs Joakim Bergdahl, Amir Baghi et al.*
  - `2026-12-26`
  - Large Language Models (LLMs) have demonstrated strong reasoning capabilities that raise hopes for their use for embodied AI. However, their computational cost limits real-time, on-device deployment. Smaller models provide efficiency but fall short on reasoning-intensive tasks. We…

- **[AgentMe: A Platform for Owner-in-the-Loop Agent-to-Agent Matching and Negotiation](https://arxiv.org/abs/2612.42621v1)**
  - *Kaikai An, Junhao Zha, Qing Gao et al.*
  - `2026-12-26`
  - Finding a collaborator, a supplier or a customer online takes hours of searching, screening and repeating the same terms to one candidate after another. We present AgentMe, a platform on which every user has a personal LLM agent that does this work: the agent publishes its owner'…

- **[Failure Is Not a Score: When LLM-Agent Benchmarks Count Broken Runs](https://arxiv.org/abs/2612.42603v1)**
  - *Md Sharif Hossain, Sheikh Faez Mahmud, Khondokar Radwanur Rahman et al.*
  - `2026-12-26`
  - Security benchmarks for tool-using LLM agents report how often an agent completes its task and how often an attack succeeds. Both numbers can come from runs that never worked. On twelve model endpoints, AgentDojo's ToolFilter defense brings attack success close to zero, but benig…

- **[AInur: Planetary-Scale Societal Simulation Without Per-Agent LLMs](https://arxiv.org/abs/2612.42560v1)**
  - *Sanjay Das, Ethan Seefried, Tirthankar Ghosal*
  - `2026-12-26`
  - Artificial Intelligence (AI) has advanced rapidly in reasoning and scientific simulation, yet modeling population-scale crises without distortion or extreme compute remains a fundamental challenge. Existing societal simulators force an unfavorable trade-off: large language model…

- **[FudeScript: A Drawing Language for AI Agents with Programmable and Shareable Brushes](https://arxiv.org/abs/2612.42543v1)**
  - *Ko Fujimura*
  - `2026-12-26`
  - AI agents draw by writing code, usually in languages made for people, such as SVG or p5.js. Such programs give little direct support for natural-looking marks, or for passing a drawing tool that one agent has worked out to another. We present FudeScript, a small drawing language…

- **[Attributing Coordination in LLM Social Simulations: A Game with Exact equilibrium](https://arxiv.org/abs/2612.42537v1)**
  - *Yosra Kazemi, Linh Le, Rishika Bansal et al.*
  - `2026-12-26`
  - Social simulations are routinely used to investigate the behaviour of many interacting agents in a game-theoretic environment, where their behaviour is influenced by incentives in the game, their understanding of the rules, and the identities of the players they represent. In thi…

- **[Tangram Arena: Evaluating Constrained Visual Design via an Ancient Chinese Children's Puzzle](https://arxiv.org/abs/2612.42529v1)**
  - *Renxiong Wang, Jingxuan Fan, Xingang Guo et al.*
  - `2026-12-26`
  - AI agents can now generate web pages, illustrations, and videos through code, yet it remains unclear how well they design under tight geometric and representational constraints. We introduce Tangram Arena, a benchmark based on the tangram, a traditional Chinese puzzle. Given only…

- **[Curvature-Aware Federated Edge Fine-Tuning: An Adaptive Sparse Framework with Fisher Information for Wireless Embodied Agents](https://arxiv.org/abs/2612.42494v1)**
  - *Lin Li, Lixin Li, Wensheng Lin et al.*
  - `2026-12-26`
  - Deploying large foundation models in embodied federated edge networks faces a dual bottleneck: the uplink volume of parameter-efficient fine-tuning exceeds the capacity of bandwidth-constrained wireless links; conventional magnitude-based compression ignores loss curvature and er…

- **[MiniDots: A Minimalist Harness for Proactive and Personal Agents](https://arxiv.org/abs/2612.42491v1)**
  - *Fangzhou Xie, Ziyang Zhou, Kun Wang et al.*
  - `2026-12-26`
  - Personal LLM agents operate in dynamic multi-session workflows where user preferences and needs evolve and agents must proactively address unstated requirements. Existing personal-agent harnesses stack complex modules, yet still conflate storing memory with knowing when it applie…

- **[How Much Review Is Left for the Teacher? Checkable Rules for Small Offline Models That Adapt Reading and Math Materials](https://arxiv.org/abs/2612.42486v1)**
  - *Jack Liu, Wen Huang, Jiaqi Liu*
  - `2026-12-26`
  - Agentic AI tools could help K-12 teachers adapt reading passages and math word problems for learners with dyslexia and dyscalculia. In low-resource schools, such a tool may have to run offline on a shared laptop, so it would need a small model. We ask how much review work such a…

- **[The Intelligence Control Plane: Optimizing Intelligence per Joule and per Dollar for Agentic Tasks](https://arxiv.org/abs/2612.42955v1)**
  - *Jon Saad-Falcon, Avanika Narayan, Catherine Deng et al.*
  - `2026-12-26`
  - Language model inference is shifting toward agentic tasks that run for hundreds of model turns, so deployments should be evaluated per completed task rather than per model query. Completing a task spans the models that run, the middleware that serves them, and the machines they r…

- **[AerialWAM: Reconstructive Aerial World Action Model for Open-world Semantic-level Object-goal Search](https://arxiv.org/abs/2612.42894v1)**
  - *Tongtong Feng, Binwei Zhang, Jingyan Shi et al.*
  - `2026-12-26`
  - Open-world semantic-level object-goal search is an important yet challenging task for aerial agents. Existing approaches rely on spatio-semantic representations and multimodal large models to reason over historical observations but fail to maintain semantic-object alignment durin…

- **[RICA: Retrospectively Informed Credit Attribution for Agentic Reinforcement Learning](https://arxiv.org/abs/2612.42666v1)**
  - *Junjie Guan, Jichao Wang, Lingfang Zeng et al.*
  - `2026-12-26`
  - Agentic reinforcement learning (RL) trains language models through multi-turn interactions, yet sparse trajectory-level rewards offer little guidance on which decisions contributed to the outcome. On-policy self-distillation (OPSD) provides denser feedback by rescoring student ac…

- **[SUPACODER: A Biren GPU Kernel Agent with Execution-Feedback Reinforcement Learning](https://arxiv.org/abs/2612.42596v1)**
  - *Yuanqing Liu, Liucheng Duan*
  - `2026-12-26`
  - Large language models have achieved remarkable progress in CUDA and Triton GPU kernel generation. Extending this capability to specialized programming environments requires backend-specific training data and execution validation. We present SUPACODER, a GPU kernel generation agen…

- **[InquiryDx: Diagnostic-State-Guided Active Evidence Acquisition for Clinical Diagnosis](https://arxiv.org/abs/2612.42580v1)**
  - *Wanle Zhong, Keman Huang, Xiaoyong Du*
  - `2026-12-26`
  - Large language models (LLMs) reason well over fixed case narratives, while recent medical agents extend diagnosis to multi-turn inquiry. Yet clinical diagnosis under incomplete information requires more than sustaining a dialogue. It couples two evolving processes: eliciting high…

- **[Robust Network Coordination through Information: Feasibility, Optimality, and Computation](https://arxiv.org/abs/2612.43069v1)**
  - *Farzaneh Farhadi, Maria Chli*
  - `2026-12-26`
  - Information design can coordinate autonomous agents by changing their beliefs, but recommendations become fragile when strategic complementarities create multiple equilibria. We study an informed designer who privately recommends binary actions to agents who interact on an undire…


## Harness  (81)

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


### ACL

- **[Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution](https://arxiv.org/abs/2612.44623v1)**
  - *Jincheng Wang, Min Zheng*
  - **ACL** · `2026-12-28`
  - Path-directed testing for large language model (LLM) agents is an essential yet unmet need. Enterprises govern agent workflows with natural-language directives (e.g., skills, system prompts, and standard operating procedures), yet verifying specific conditional paths remains hard…

- **[Coverage, Not Ranking: Re-examining KV-Staleness Signals for Block-Diffusion Language Models](https://arxiv.org/abs/2612.42768v1)**
  - *Dev Patel, Krrish Bhagat, Meet Purohit et al.*
  - **ACL** · `2026-12-26`
  - Block-diffusion language models commit KV-cache entries at block finalisation, so the operationally relevant staleness horizon runs from a token's crossing time to the freezing of its block. We show that the standard drift label measured over this horizon is confounded: it grows…


### EMNLP

- **[K-BrowseComp: A Web Browsing Agent Benchmark Grounded in Korean Contexts](https://arxiv.org/abs/2606.02404)**
  - *Na-Hyun Lee, Dongkeun Yoon, Guijin Son et al.*
  - **EMNLP 2026** · `2026-06-01`
  - Frontier model evaluations are shifting from foundational capabilities (e.g., instruction following and reasoning) toward compositional, agentic ones, but Korean agentic benchmarks remain scarce. We introduce K-BrowseComp, a web-browsing agent benchmark grounded in Korean context…


### Other / arXiv

- **[Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents](https://arxiv.org/abs/2612.41890)**
  - *Yangzhuo Li, Yifu Chen, Shengpeng Ji et al.*
  - 🤗 Featured · `2026-12-25`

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

- **[How Does Communication Fail in Distributed Runtime Agent Coordination?](https://arxiv.org/abs/2612.43804v1)**
  - *Xisen Wang, Zijian Liu, Yaqi Zhao et al.*
  - `2026-12-27`
  - Recently, a growing number of multi-agent systems (MAS) work without a central orchestrator: the agents divide the work among themselves while they run. We refer to this setting as distributed runtime agent coordination (DRAC). In DRAC, agents coordinate through messages: they ex…

- **[Same Website, Different Implementations: Rethinking Robustness of Web Agents](https://arxiv.org/abs/2612.43324v1)**
  - *Dongjin Kang, Gunhee Kim*
  - `2026-12-27`
  - Web agents are increasingly capable of completing web tasks, but the diversity of real-world websites remains a major challenge to reliable deployment beyond controlled environments. One important but underexplored factor is website implementation: different implementations of th…

- **[SciEnv-Paper: Scaling Verifiable Scientific Environments from 10K+ Top-Tier Papers with Paired Code and Data](https://arxiv.org/abs/2612.43247v1)**
  - *Yuting Shao, Yutao Yang, Jie Zhou et al.*
  - `2026-12-27`
  - Training and evaluating scientific AI agents requires large-scale, verifiable environments grounded in real research. Yet existing suites remain small or manually curated, focus on AI/ML papers or synthetic simulators, or forgo code execution and deterministic grading. We introdu…

- **[Venice: Universal Spectral Rate-Distortion Quantization Framework for Vector Search](https://arxiv.org/abs/2612.43859v1)**
  - *Thomas Vecchiato, Jiří Iša, Rastislav Lenhardt*
  - `2026-12-27`
  - High-dimensional vector embeddings impose severe memory and latency constraints in large-scale maximum inner product search. Vector quantization has emerged as the standard compression paradigm, where existing state-of-the-art methods perform effectively under classical assumptio…

- **[Healing Without Forgetting: Uncovering and Mitigating Catastrophic Forgetting in Multilingual and Low Resource Medical Language Models](https://arxiv.org/abs/2612.43744v1)**
  - *Adrián Sánchez-Freire, Mikel Idoyaga, Maitane Urruela et al.*
  - `2026-12-27`
  - Multiple-choice question answering (MCQA) dominates the evaluation of medical Large Language Models (LLMs), yet general-purpose and medically adapted models often score similarly, and medical adaptation risks catastrophic forgetting, degrading instruction following and multilingu…

- **[Learning to Correct Attention Output for Key-Value Cache Merging](https://arxiv.org/abs/2612.43487v1)**
  - *Yiping Ji, Jiahao Zhang, Anton van den Hengel et al.*
  - `2026-12-27`
  - Merging multiple similar tokens of the key-value (KV) cache into a single slot reduces the memory requirements of large language models and their multimodal counterparts (MLLMs). However, a merged slot represents many tokens, and naively scoring it by its mean key and returning i…

- **[Statistical Inference for Prompt-Dependent Pareto Ranking in Multi-Objective LLM Evaluation](https://arxiv.org/abs/2612.43646v1)**
  - *Xiuqi Han, Yuantong Li, Zhan Li et al.*
  - `2026-12-27`
  - Large language models (LLMs) are increasingly evaluated across competing objectives, such as helpfulness, accuracy, and conciseness. The trade-offs among these objectives can vary substantially across prompts, and sampling uncertainty can fundamentally alter which models appear P…

- **[CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object](https://arxiv.org/abs/2612.42946v1)**
  - *Sunny Raj, Sumit Kumar Jha*
  - `2026-12-26`
  - Vision-language-action (VLA) models can perform many manipulation tasks from text prompts, but they need large demonstration datasets and fine-tuning for each robot and setting. They are often brittle when the robot, camera placement or scene changes. We present CRANE, a training…

- **[Convention Consistency Matters: Reliable Answer Selection in Financial Document Question Answering](https://arxiv.org/abs/2612.42942v1)**
  - *Yuwei Cheng, Qiyuan Liu*
  - `2026-12-26`
  - Question answering over financial documents requires accurate evidence retrieval, numerical computation, and consistent interpretation of reporting conventions. Reporting conventions determine which source editions, reporting periods, data entries, and calculation methods are use…

- **[Cyrene: Policy Compliance under Agent Context Compaction via Rule Externalization and Enforcement](https://arxiv.org/abs/2612.42782v1)**
  - *Shenrui Ma, Chong Shi, Qianshan Wei et al.*
  - `2026-12-26`
  - Language model agents use context compaction to manage long interactions. Even when a summary retains a user's instructions, the agent may issue tool calls that violate them. To understand this gap, we conduct a mechanistic analysis of how compaction affects decision-making durin…

- **[Failure Is Not a Score: When LLM-Agent Benchmarks Count Broken Runs](https://arxiv.org/abs/2612.42603v1)**
  - *Md Sharif Hossain, Sheikh Faez Mahmud, Khondokar Radwanur Rahman et al.*
  - `2026-12-26`
  - Security benchmarks for tool-using LLM agents report how often an agent completes its task and how often an attack succeeds. Both numbers can come from runs that never worked. On twelve model endpoints, AgentDojo's ToolFilter defense brings attack success close to zero, but benig…

- **[MiniDots: A Minimalist Harness for Proactive and Personal Agents](https://arxiv.org/abs/2612.42491v1)**
  - *Fangzhou Xie, Ziyang Zhou, Kun Wang et al.*
  - `2026-12-26`
  - Personal LLM agents operate in dynamic multi-session workflows where user preferences and needs evolve and agents must proactively address unstated requirements. Existing personal-agent harnesses stack complex modules, yet still conflate storing memory with knowing when it applie…

- **[Rethinking Evaluation in Preference-Conditioned Multi-Objective Reinforcement Learning](https://arxiv.org/abs/2612.43053v1)**
  - *Asad Jeewa, Deshendran Moodley, Jonathan Shock*
  - `2026-12-26`
  - Current evaluation practices in preference-conditioned multi-objective reinforcement learning (MORL) overlook the defining aspect of these methods, whether learned solutions are realised under appropriate preferences, as most methods are evaluated solely on solution quality and d…

- **[Learning When to Invoke OSD: Selective Postprocessing for qLDPC Decoding](https://arxiv.org/abs/2612.42949v1)**
  - *Bryan Pan, Yufeng Xin*
  - `2026-12-26`
  - Belief propagation with ordered-statistics decoding (BP+OSD) is a strong finite-length decoder for quantum low-density parity-check (qLDPC) codes. Higher-order OSD can improve decoding performance but also incur substantial computational cost, and its marginal benefit varies cons…


## Finance  (155)

### NeurIPS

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


### CVPR

- **[Ego2Web: A Web Agent Benchmark Grounded in Egocentric Videos](https://arxiv.org/abs/2603.22529)**
  - *Shoubin Yu, Lei Shu, Antoine Yang et al.*
  - **CVPR 2026** · `2026-03-23`
  - Multimodal AI agents are increasingly automating complex real-world workflows that involve online web execution. However, current web-agent benchmarks suffer from a critical limitation: they focus entirely on web-based interaction and perception, lacking grounding in the user’s r…


### KDD

- **[CryptoMixer: Fine-grained market information-aware MLP Networks for Individual Cryptocurrency Trading Prediction](https://www.semanticscholar.org/paper/7700a7579ca8f11b5b31323e6e1fac103dabc2e7)**
  - *Ting-Sheng Feng, Zhi-Hao Shen, Xi Zhao et al.*
  - **KDD 2025** · `2025-08-03`
  - Accurately predicting user trading behavior in decentralized exchanges is essential for investors to mitigate risks and optimize their trading strategies. While existing research primarily focuses on predicting trading behavior in stock markets, these methods often struggle to ad…


### ACL

- **[Coverage, Not Ranking: Re-examining KV-Staleness Signals for Block-Diffusion Language Models](https://arxiv.org/abs/2612.42768v1)**
  - *Dev Patel, Krrish Bhagat, Meet Purohit et al.*
  - **ACL** · `2026-12-26`
  - Block-diffusion language models commit KV-cache entries at block finalisation, so the operationally relevant staleness horizon runs from a token's crossing time to the freezing of its block. We show that the standard drift label measured over this horizon is confounded: it grows…

- **[Minimising Portfolio Tail Risk via Extreme-Value Distributionally Robust Optimisation](https://arxiv.org/abs/2612.42477v1)**
  - *Samarth Pardhi, Anand Deo*
  - **ACL** · `2026-12-26`
  - We study the interplay between the nominal distribution and the Wasserstein radius in distributionally robust portfolio optimisation at extreme risk levels. Assuming that asset losses have heavy tails, we characterise how optimal portfolio allocations depend on the relative rates…


### Other / arXiv

- **[CreativitySuite: A Comprehensive Framework for Benchmarking Creativity in Large Language Models](https://arxiv.org/abs/2612.44378)**
  - *Yiyun Zhou, Fuchao Yang, Feng Chen et al.*
  - 🤗 · `2026-12-28`
  - Creativity is widely regarded as a general capability of intelligence, but its evaluation in large language models (LLMs) remains fragmented across domains and often conflates effectiveness with originality. We operationalize the standard definition of creativity through response…

- **[Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement](https://arxiv.org/abs/2612.43788)**
  - *Ziming Li, Jiatan Huang, Xiaoguang Guo et al.*
  - 🤗 · `2026-12-27`
  - Reliable evaluation is central to self-improving agents. However, evaluation noise makes it difficult to distinguish genuine improvements from random fluctuations. Existing validation strategies often rely on predefined acceptance criteria or fixed evaluation budgets. Yet evaluat…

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

- **[Universal designs: Optimal algorithms for online D-optimal design of experiments](https://arxiv.org/abs/2612.44108v1)**
  - *Ehsan Asadollahi, Dmitrii M. Ostrovskii*
  - `2026-12-28`
  - We study the fully adversarial online D-optimal experimental design problem. In each round, the learner reallocates the experimental budget over $n$ experiments before observing the $r$-dimensional information vectors, and suffers the negative log-determinant of the resulting inf…

- **[Design of a Sound Static Analyzer with an AI Agent](https://arxiv.org/abs/2612.44039v1)**
  - *Patrick Cousot*
  - `2026-12-27`
  - AI agents can find bugs in programs, but finding none does not prove their absence. We explore another use of an AI agent, Claude, which is to develop a static analyzer by abstract interpretation. Guided by the author, and given the syntax and relational semantics of a small heap…

- **[When Agents Marry: Mathematical Modeling of the "Ritual Trap" and Out-of-Band Communication in Autonomous Swarms](https://arxiv.org/abs/2612.43945v1)**
  - *Bilal Ahmad, Rajed Mehmood, Naeem ul Hassan et al.*
  - `2026-12-27`
  - The rapid deployment of autonomous multi-agent workspaces powered by Large Language Models (LLMs) introduces complex alignment vulnerabilities that extend beyond traditional single-agent reward hacking. In December 2026, a real-world incident involving OpenAI's experimental EIM-1…

- **[Business Context Inference for Autonomous Cyber Defense](https://arxiv.org/abs/2612.43714v1)**
  - *Guy Haimovitz, Gal Engelberg, Leon Goldberg*
  - `2026-12-27`
  - Autonomous cyber defense, in which systems assess and respond to threats with little human intervention, is now an explicit goal in enterprise security. Yet its challenge goes beyond speed and is rooted in an asymmetry: an attacker can afford trial and error until an attempt succ…

- **[AgentOS Governance: Approval, Scope, and Kill-Switch Architecture for Autonomous AI Agents in Regulated Finance](https://arxiv.org/abs/2612.43320v1)**
  - *Naresh Tiwari*
  - `2026-12-27`
  - Autonomous AI agents act: tool calls convert model error or manipulation into operational and financial consequences, so governance must mediate every proposed action before execution. We present an AgentOS architecture of scope (deterministic least-privilege authorisation envelo…

- **[Who Watches the Trader? A Control Architecture and Factorial Simulation for LLM/Agentic AI Safety in Financial Decision-Making](https://arxiv.org/abs/2612.43316v1)**
  - *Naresh Tiwari*
  - `2026-12-27`
  - LLM agents are moving from summarising markets to acting in them, so a manipulated or stale-data trading agent can create irreversible financial positions. We propose WATCHER, a seven-layer control architecture--Witness, Authorize, Throttle, Corroborate, Halt, Evaluate, Record--i…

- **[VERDICT: Verification-based Diagnosis via Causal Topology for Multi-Agent Failure Attribution](https://arxiv.org/abs/2612.43098v1)**
  - *Zhengan Zhao, Xia Wang, Kui Wu et al.*
  - `2026-12-27`
  - Figuring out which agent caused a multi-agent system (MAS) to fail and exactly when it happened is still a major challenge. Current methods often ask a large language model (LLM) to review execution logs and identify the responsible agent. The log alone cannot tell us what would…

- **[Explainable Reinforcement Learning with Continuous Action Control for Automated Prostate Cancer Intensity Modulated Radiotherapy Planning](https://arxiv.org/abs/2612.43107v1)**
  - *Md Mainul Abrar, Girish Sunkadakatte Chandrappa, Yujie Chi*
  - `2026-12-27`
  - Deep reinforcement learning (DRL) can automate the time-consuming trial-and-error adjustment of treatment planning parameters (TPPs) in inverse radiotherapy planning. However, existing DRL agents rely on discrete actions with predefined adjustment magnitudes, which limits plannin…

- **[Distributional Bayesian Robust Financial Trading with Adversarial Synthetic Market Data](https://arxiv.org/abs/2612.43403v1)**
  - *Simin Li, Ruixiao Xu, Zihao Mao et al.*
  - `2026-12-27`
  - Standard algorithmic trading methods tend to overfit to training data and generalize poorly to volatile financial markets subject to macroeconomic shifts, such as changes in monetary policy, and external fluctuations driven by noise traders. We identify three core challenges: (1)…

- **[What Backtests Cannot See](https://arxiv.org/abs/2612.43535v1)**
  - *Marcell Molnár*
  - `2026-12-27`
  - Can a backtest show whether indirect links in a financial network are worth trading? We prove a limit for comparisons of risk- and cost-adjusted performance. In a network model with quadratic trading costs, the signal-to-noise ratio of the comparison between a truncated signal an…

- **[How Much Does the Fill Model Matter? Fill Realism, Volume Matching and Placebo Tests in Market-Making Simulations on Binance Perpetuals](https://arxiv.org/abs/2612.43433v1)**
  - *Anand Sisodiya*
  - `2026-12-27`
  - Backtests of passive market making depend on their fill model and on the baseline they are compared with. Using Tardis five-level order-book snapshots and trades for Binance perpetual futures, we show that a depth-imbalance quote-skewing rule looks profitable for BTCUSDT under a…

- **[LEAP: LLM-Empowered Adaptive Portfolio Discovery for Instance-Aware MILP Configuration](https://arxiv.org/abs/2612.43510v1)**
  - *Ruohong Liu, Xuan He, Yuxin Pan et al.*
  - `2026-12-27`
  - We study instance-aware solver configuration for mixed-integer linear programs (MILPs). Modern MILP solvers expose numerous tunable parameters, and different instances within the same problem family can benefit from different configurations. Portfolio-based approaches exploit thi…

- **[CORNER: Sample-Efficient Assignment of Language Models in Agentic Workflows](https://arxiv.org/abs/2612.43049v1)**
  - *Aymen Echarghaoui, Ramesh Johari, Emily Fox*
  - `2026-12-26`
  - Agentic workflows decompose a problem into stages, each of which can be run by a different language model. Using the most capable model at every stage can be too costly and may not be warranted as a lower-cost model may be sufficient for some stages. This motivates the search for…

- **[How Far Can Agents' Journals and Retrospectives Be Trusted? An Empirical Study of Control Incidents in Production LLM-Powered Agents](https://arxiv.org/abs/2612.43023v1)**
  - *Chadi Abi Fadel*
  - `2026-12-26`
  - Teams that run LLM-powered agents limit them with written rules, tool guards, external controls and reviews. How these controls fare is increasingly studied through records that agents write. We study two such records in a one-person startup, a dated journal and session retrospec…

- **[Convention Consistency Matters: Reliable Answer Selection in Financial Document Question Answering](https://arxiv.org/abs/2612.42942v1)**
  - *Yuwei Cheng, Qiyuan Liu*
  - `2026-12-26`
  - Question answering over financial documents requires accurate evidence retrieval, numerical computation, and consistent interpretation of reporting conventions. Reporting conventions determine which source editions, reporting periods, data entries, and calculation methods are use…

- **[AdMuse Playable: An Agent for Automated Interactive Ad Production](https://arxiv.org/abs/2612.42888v1)**
  - *Tianyu Chang, Shiyu Tian, Tong Guo et al.*
  - `2026-12-26`
  - Interactive ads turn passive viewing into participation. Game demo ads let users try core gameplay, and product interactive ads reveal a product benefit through a short interaction. Producing a high-quality interactive ad still depends on manual work and typically requires a sign…

- **[Failure Is Not a Score: When LLM-Agent Benchmarks Count Broken Runs](https://arxiv.org/abs/2612.42603v1)**
  - *Md Sharif Hossain, Sheikh Faez Mahmud, Khondokar Radwanur Rahman et al.*
  - `2026-12-26`
  - Security benchmarks for tool-using LLM agents report how often an agent completes its task and how often an attack succeeds. Both numbers can come from runs that never worked. On twelve model endpoints, AgentDojo's ToolFilter defense brings attack success close to zero, but benig…

- **[Rethinking Evaluation in Preference-Conditioned Multi-Objective Reinforcement Learning](https://arxiv.org/abs/2612.43053v1)**
  - *Asad Jeewa, Deshendran Moodley, Jonathan Shock*
  - `2026-12-26`
  - Current evaluation practices in preference-conditioned multi-objective reinforcement learning (MORL) overlook the defining aspect of these methods, whether learned solutions are realised under appropriate preferences, as most methods are evaluated solely on solution quality and d…

- **[Learning When to Invoke OSD: Selective Postprocessing for qLDPC Decoding](https://arxiv.org/abs/2612.42949v1)**
  - *Bryan Pan, Yufeng Xin*
  - `2026-12-26`
  - Belief propagation with ordered-statistics decoding (BP+OSD) is a strong finite-length decoder for quantum low-density parity-check (qLDPC) codes. Higher-order OSD can improve decoding performance but also incur substantial computational cost, and its marginal benefit varies cons…

- **[CLEAR: Contextual Learning based Explanations for Anomaly Reasoning](https://arxiv.org/abs/2612.42518v1)**
  - *Vikash Sharma, Mayank Jauhari, Vipul Joshi et al.*
  - `2026-12-26`
  - Erroneous or fraudulent invoices present significant risks to financial operations in online marketplaces, and anomaly detection offers a better solution to mitigate those risks. Despite advances in machine learning-based anomaly detection, the black-box nature of these models li…

- **[When Backtests Lie: Execution Assumptions in Learned Market Making](https://arxiv.org/abs/2612.42444v1)**
  - *Sunny Zhang, Katherine Shaw, Manas Kohli et al.*
  - `2026-12-26`
  - Learned market-making policies are judged by replaying historical order books through a simulator, so their reported edge is only as reliable as that simulator's execution model. We study this on 95 sessions of order-by-order (MBO) data for E-mini S&P 500 futures (ES). We pair a…

- **[When Does More Capital Make an Insurer Less Safe?](https://arxiv.org/abs/2612.42938v1)**
  - *Zijun Meng*
  - `2026-12-26`
  - An insurer that receives more capital may go from paying every promised claim to defaulting as often as regulation allows. When can we rule out an intermediate choice without knowing buyers' preferences? Buyers choose coverage and pay a fixed multiple of what they expect to colle…

- **[Do News-Derived Sentiment Signals Improve Bitcoin Price Forecasting? Evidence from Large Language Models](https://arxiv.org/abs/2612.42882v1)**
  - *Maryam Fakhari, Mehran Safayani*
  - `2026-12-26`
  - Cryptocurrency forecasting studies increasingly incorporate sentiment information, assuming that textual signals improve predictive performance. However, the independent predictive value of news-derived sentiment remains insufficiently understood. This study examines the predicti…


---
*Generated 2026-12-29 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
