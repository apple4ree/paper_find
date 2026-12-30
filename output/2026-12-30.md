# Daily Paper Digest — 2026-12-30 (Wednesday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · ACL · EMNLP · NAACL · IJCAI · HuggingFace · OpenReview | Agent · Harness · Finance |

**521 unique papers** (644 topic-entries — cross-topic papers counted once per category)

---

## Agent  (366)

### AAAI

- **[Subsidized Fair Division with Market Values](https://arxiv.org/abs/2612.47109v1)**
  - *Keshav Ranjan, Mohammad Azharuddin Sanpui, Prajakta Nimbhorkar*
  - **AAAI** · `2026-12-29`
  - Simultaneously fair allocations when agents have subjective valuations, as well as each good has a separate market value, identical across all agents, have been studied by Barman, Ebadian, Latifian, and Shah (AAAI 2025). We introduce monetary payments (i.e. subsidies) into their…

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

- **[Beyond Complex Agents: A Simple Premise Check for Hallucination-Aware VQA](https://arxiv.org/abs/2612.43800v1)**
  - *Michael Diskin, Artem Shelmanov*
  - **NeurIPS** · `2026-12-27`
  - Do more complex agentic workflows reduce hallucinations in visual question answering? This paper examines the question in grounded VQA, where a system must pair each textual answer with pixel-level visual evidence while rejecting questions built on false premises. The baseline ch…

- **[BTL-UI: Blink-Think-Link Reasoning Model for GUI Agent](https://arxiv.org/abs/2509.15566)**
  - *Shao-Jie Zhang, Ruo-Ceng Zhang, Pei Fu et al.*
  - **NeurIPS 2025** · `2025-09-19`
  - In the field of AI-driven human-GUI interaction automation, while rapid advances in multimodal large language models and reinforcement fine-tuning techniques have yielded remarkable progress, a fundamental challenge persists: their interaction logic significantly deviates from na…

- **[MobileUse: A Hierarchical Reflection-Driven GUI Agent for Autonomous Mobile Operation](https://proceedings.neurips.cc/paper_files/paper/2025/file/3994410d63ec68ce9a66011a34c9a2c4-Paper-Conference.pdf)**
  - *Ning Li, Xiang-Mou Qu, Jia-Mu Zhou et al.*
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

- **[iSHIFT: Lightweight Slow-Fast GUI Agent with Adaptive Perception](https://arxiv.org/abs/2512.22009)**
  - *Sarthak Mehrotra, Sairam V. C. Rebbapragada, Mani Hemanth Reddy Bonthu et al.*
  - **CVPR 2025** · `2025-12-26`
  - Multimodal Large Language Models (MLLMs) show strong potential for interpreting and interacting with complex, pixel-rich Graphical User Interface (GUI) environments. However, building agents that are both efficient for high-level tasks and precise for fine-grained interactions re…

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

- **[Data Compression via Coding Agents](https://arxiv.org/abs/2612.43157v1)**
  - *Yaniv Leviathan*
  - **ACL** · `2026-12-27`
  - We present a new data compression paradigm, where an autonomous coding agent synthesizes a self-contained decompressor program directly from the input file. Across 50 files including the complete Canterbury and Silesia corpora, real-world science, systems, and media, and new late…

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
  - *Li Zhang, Long-Xi Gao, Meng-Qi Xu*
  - **ACL 2025** · `2025-03-21`
  - Reasoning capabilities have significantly improved the performance of vision-language models (VLMs) in domains such as mathematical problem-solving, coding, and visual question-answering.However, their impact on real-world applications remains unclear.This paper presents a large-…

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
  - *Yi-Qin Wang, Hao-Ji Zhang, Jing-Qi Tian et al.*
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
  - *Zi-Yi Guan, Jason Chun Lok Li, Zhi-Jian Hou et al.*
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

- **[HyperCLOVA X OMNI: Orchestrating Helpful and Reliable Agents for Real-World Services](https://arxiv.org/abs/2612.43893)**
  - *NAVER CLOUD HyperCLOVA X Team*
  - 🤗 Featured · `2026-12-29`

- **[LossSlice: Decoupling Context Access from Token Updates in Shared-KV Transformers](https://arxiv.org/abs/2612.46746)**
  - *Zhiyi Hong, Shilin Li, Shoukun Han et al.*
  - 🤗 Featured · `2026-12-29`
  - In multi-turn agent training, short actions alternate with long tool outputs. Only 9--15% of positions contribute to the loss in two agent corpora, yet later predictions can depend on the entire preceding context. We show that retaining access to this context does not require upd…

- **[MemGist: Towards Autonomous Hybrid Memory for Large Language Models](https://arxiv.org/abs/2612.45943)**
  - *Kaining Liu, Wuqiang Zheng, Xiang Yu et al.*
  - 🤗 Featured · `2026-12-29`
  - The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabl…

- **[Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving](https://arxiv.org/abs/2612.46239)**
  - *Seungjae Lim, Sukmin Cho, Sumin Lee et al.*
  - 🤗 Featured · `2026-12-29`
  - Multi-agent systems repeatedly invoke identifiable agents over growing contexts, creating substantial opportunities for prefix KV reuse. Whether these opportunities become cache hits depends on which agents share a serving instance: their KV traffic determines prefix survival, an…

- **[Hidden in the Picture: Can Agents Secretly Communicate Through Images?](https://arxiv.org/abs/2612.46990)**
  - *Rohit Saxena, Pasquale Minervini*
  - 🤗 Featured · `2026-12-29`
  - Agents built on vision-language models (VLMs) can generate images by writing graphics code and interpret images produced by other agents. We analyse whether such agents can secretly communicate through images without a pre-agreed encoding scheme. Senders hid short natural phrases…

- **[Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation](https://arxiv.org/abs/2612.46308)**
  - *Peiran Wu, Yunze Liu, Jing Wang et al.*
  - 🤗 Featured · `2026-12-29`

- **[Discovering Efficient Formulas from Code World Models](https://arxiv.org/abs/2612.47064)**
  - *Kai Ruan, Hao Sun*
  - 🤗 Featured · `2026-12-29`
  - Frontier coding agents increasingly build interactive three-dimensional worlds, games, and procedural videos as standalone single-file HTML programs in Three.js, WebGL2, and OpenGL Shading Language (GLSL). Without external asset files or precomputed lookup textures, these world m…

- **[When Agents Can Rewrite Model Weights](https://arxiv.org/abs/2612.44245)**
  - *Yutao Sun, Yue Xu, Mingshuai Chen et al.*
  - 🤗 Featured · `2026-12-28`
  - Recent gains on maths benchmarks suggest that agents might improve a model's reasoning by editing its weights without gradients. Yet in our re-evaluation of a published edit on MATH-500, the original model nearly matches the edited model when we retry truncated responses with thi…

- **[CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis](https://arxiv.org/abs/2612.45348)**
  - *Yunqiao Yang, Yuhao Liu, Jiale Yuan et al.*
  - 🤗 Featured · `2026-12-28`
  - In code-to-video generation, a coding agent writes a scene program whose rendering guides video synthesis. Providing a reference animation lets us test how well a generator follows a plan, but creating that plan is itself part of the task. To evaluate the full pipeline, we introd…

- **[SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search](https://arxiv.org/abs/2612.44936)**
  - *Mahir Labib Dihan, Mohammed Eunus Ali, Md Rizwan Parvez*
  - 🤗 Featured · `2026-12-28`
  - Test-time scaling is a promising way to improve LLM-based coding agents. However, giving a coding agent more steps or branches does not always improve its repairs. We present SWE-Xplorer, a tree-search framework that uses additional compute through repeated search iterations. Eac…

- **[PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377)**
  - *Chongyu Fan, Gaowen Liu, Ramana Rao Kompella et al.*
  - 🤗 Featured · `2026-12-28`

- **[Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement](https://arxiv.org/abs/2612.43788)**
  - *Ziming Li, Jiatan Huang, Xiaoguang Guo et al.*
  - 🤗 Featured · `2026-12-27`
  - Reliable evaluation is central to self-improving agents. However, evaluation noise makes it difficult to distinguish genuine improvements from random fluctuations. Existing validation strategies often rely on predefined acceptance criteria or fixed evaluation budgets. Yet evaluat…

- **[Human-Centered Reinforcement Learning](https://arxiv.org/abs/2612.43363)**
  - *Stephanie Milani*
  - 🤗 Featured · `2026-12-27`
  - Artificially intelligent (AI) agents are increasingly entrusted with making decisions in medium- to high-stakes domains such as healthcare, education, transportation, and cybersecurity. Reinforcement learning (RL) offers a natural and powerful framework for training such agents t…

- **[Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](https://arxiv.org/abs/2612.39754)**
  - *JiHyuk Byun, Jungmyung Wi, Geewook Kim*
  - 🤗 Featured · `2026-12-24`

- **[From Lexical Baselines to Agentic Retrieval-Augmented Generation: Structured Skill and Responsibility-Level Extraction with the SFIA Framework](https://arxiv.org/abs/2609.35806)**
  - *Ranuga Disansa, U. S. Samarasinghe, Lasith Gunawardena*
  - 🤗 Featured · `2026-12-24`

- **[Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570)**
  - *Shengda Fan, Zihao Tang, Shengze Huang et al.*
  - 🤗 Featured · `2026-12-22`

- **[EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots](https://arxiv.org/abs/2612.47105)**
  - *Xiangru Jian, Zhiang Wu, Lingwei Gu et al.*
  - 🤗 · `2026-12-29`
  - Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update. Existing CUAs generate repetitive outputs during decoding and rely on fixed post-action delays, making them inefficient and leaving the GPU underutilized…

- **[MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory](https://arxiv.org/abs/2612.46914)**
  - *Aditya Jain, Anmol Pandey, Liang Chen*
  - 🤗 · `2026-12-29`
  - Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real tenant, the agent's downstream recall of the event described by tho…

- **[SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models](https://arxiv.org/abs/2612.46406)**
  - *Zidan Zhu*
  - 🤗 · `2026-12-29`
  - Enterprise risk agents face correlated outages when nominally redundant suppliers share an unobserved upstream component. Most multi-period benchmarks summarize trajectories with a single terminal score and evaluate tool-calling large language models (LLMs) separately from single…

- **[ReKey: Benchmarking and Learning Agentic Keyframe Reflection for Video Generation](https://arxiv.org/abs/2612.45908)**
  - *Xinghua Lou, Junjie Wang, Yitong Hong et al.*
  - 🤗 · `2026-12-29`
  - Recent video generation models have advanced substantially in visual fidelity and motion modeling, yet generated videos still suffer from semantic and temporal inconsistencies. This limitation has motivated Reflective Video Generation (RVG), a paradigm that introduces explicit re…

- **[When Offline Evaluation Picks the Wrong In-Context Agent](https://arxiv.org/abs/2612.45616)**
  - *Bahiskara Ananda Arryanto*
  - 🤗 · `2026-12-28`
  - Agents that learn in context, including AI scientists, are often evaluated offline, where each candidate reads a fixed history collected by someone else and is scored on its next decision. Once deployed, however, it must act in closed loop and read its own trajectories. We ask wh…

- **[FlashMimic: Fast and Precise General Humanoid Motion Tracking with Model-Free RL](https://arxiv.org/abs/2612.45543)**
  - *Zhanxiang Cao, Simiao Wang, Mingrui Yu et al.*
  - 🤗 · `2026-12-28`
  - Generalist humanoid whole-body tracking seeks one onboard controller for hundred-thousand-clip motion libraries. Differentiable world-model reinforcement learning (MBRL) has compressed such training from week-long GPU clusters to a single GPU, but learned dynamics surrogates trad…

- **[MemResidue: Measuring Risk Propagation in Evolving Agent Memory](https://arxiv.org/abs/2612.47006v1)**
  - *Jingxian Shuai, Xiaobin Tan, Qirui Chen et al.*
  - `2026-12-29`
  - Persistent memory reuses experience across tasks, creating a channel for risk to travel across memory updates. A safe current outcome can coexist with memory that retains source-related risk. We call this retained state memory residue. The MemResidue Test follows three tasks in A…

- **[Self-improving AI successfully performs spine interventions](https://arxiv.org/abs/2612.46970v1)**
  - *Blanca Inigo, Michelle Song, Zeli Ma et al.*
  - `2026-12-29`
  - A growing shortage of specialized providers limits patient access to timely interventional treatment. Autonomous surgical systems offer a solution by letting a single provider simultaneously treat multiple patients. A fundamental barrier to autonomy is that contemporary artificia…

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

- **[Agentic IoT Benchmarking Through End-to-End Evaluation of Small-Large Model Collaboration](https://arxiv.org/abs/2612.46468v1)**
  - *Muzammil Behzad*
  - `2026-12-29`
  - AI agents on Internet of Things (IoT) devices increasingly pair an always-on small language model (SLM) with on-demand large language models (LLMs) at the edge or in the cloud. Evaluating these agents requires more than model accuracy because their practical value depends on task…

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

- **[Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding](https://arxiv.org/abs/2612.47059v1)**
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

- **[PREVENT: Preventing Premature Handoff in Service Agents](https://arxiv.org/abs/2612.45922v1)**
  - *Minseong Hwang, Soyoung Yoon, Donghyun Kim et al.*
  - `2026-12-29`
  - Large language model (LLM) agents increasingly handle customer service requests, but they often hand off to a human without checking whether the user's request (plan A) can be revised to plan B, a possible alternative that the agent may discover by asking the user or checking rec…

- **[Deleted Rare Successes: Importance-Ratio Masking and Knowledge Collapse in Agentic RL](https://arxiv.org/abs/2612.45716v1)**
  - *Chuanqi Gao, Liang Li, Yelei Xiao et al.*
  - `2026-12-29`
  - Agentic reinforcement learning (RL) trains language models in real environments (search engines, code interpreters). As real data prevent model collapse, it is often assumed immune to knowledge collapse. Yet the environment only scores answers and never demonstrates one, so low-c…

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

- **[Reelvolve: Recursively Self-Evolving Code-Video Agents](https://arxiv.org/abs/2612.45391v1)**
  - *Merrick Lei, Yujia Zhang, Longbin Ji et al.*
  - `2026-12-28`
  - Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the inter…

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

- **[LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](https://arxiv.org/abs/2612.44721v2)**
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

- **[GATOR: What Makes Conversations Successful in Collaborative Navigation?](https://arxiv.org/abs/2612.45603v1)**
  - *Kourosh T. Baghaei, Dieter Pfoser, Antonis Anastasopoulos*
  - `2026-12-28`
  - When people navigate together, they acquire knowledge from the environment and communicate through language to build a shared mental model of it. How they do so when neither knows where the other is remains understudied, particularly outdoors. To study this setting, we developed…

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

- **[ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models](https://arxiv.org/abs/2612.44397v1)**
  - *Yecheng Wu, Song Han, Han Cai*
  - `2026-12-28`
  - Looped Transformers give each token more computation by applying the same layers repeatedly. Existing approaches typically train looped models from scratch or adapt pretrained base models to use loops. We introduce ReDAPT, a two-stage pipeline that converts fully post-trained non…

- **[Design of a Sound Static Analyzer with an AI Agent](https://arxiv.org/abs/2612.44039v1)**
  - *Patrick Cousot*
  - `2026-12-27`
  - AI agents can find bugs in programs, but finding none does not prove their absence. We explore another use of an AI agent, Claude, which is to develop a static analyzer by abstract interpretation. Guided by the author, and given the syntax and relational semantics of a small heap…

- **[Executable MCQ: Mining and Evaluating Computational Questions for LLM Agents](https://arxiv.org/abs/2612.44029v1)**
  - *Ruoxi Zhao, Shivanshu Tripathi, Kishor Kumar Bhaumik et al.*
  - `2026-12-27`
  - How much does access to scientific software improve an agent's answers, and how much can the agent infer from the options alone? We introduce Executable MCQ, a framework that uses the same program to compute a reference answer and generate alternatives. By executing a modified pr…

- **[Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents](https://arxiv.org/abs/2612.44020v1)**
  - *Emmanuel A. Olowe, Danial Chitnis*
  - `2026-12-27`
  - Measurement automation is a long-horizon task in which later steps depend on earlier instrument states and readings. An autonomous agent must verify instrument identity, match load, range and time base to the signal, allow circuits to settle, acquire fresh readings after each cha…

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

- **[BlenderWorks: Can Multimodal Agents Do Real Work in Blender?](https://arxiv.org/abs/2612.43824v1)**
  - *Tianfei Ren, Minhao Jing, Haodong Li et al.*
  - `2026-12-27`
  - Multimodal coding agents can already generate plausible 3D assets and scenes in Blender, but whether they can handle real production work remains unclear. A working 3D project is far more than a convincing render: favorable camera angles can hide geometric errors, non-rigid motio…

- **[How Does Communication Fail in Distributed Runtime Agent Coordination?](https://arxiv.org/abs/2612.43804v1)**
  - *Xisen Wang, Zijian Liu, Yaqi Zhao et al.*
  - `2026-12-27`
  - Recently, a growing number of multi-agent systems (MAS) work without a central orchestrator: the agents divide the work among themselves while they run. We refer to this setting as distributed runtime agent coordination (DRAC). In DRAC, agents coordinate through messages: they ex…

- **[SHED: Decoupling Parametric Knowledge from Agentic Capabilities in Large Language Models](https://arxiv.org/abs/2612.43735v2)**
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

- **[Beyond Warm Starts: When Does Better Discovery Translate into Better Self-Improvement?](https://arxiv.org/abs/2612.45398v1)**
  - *Hang Diao, Fan Zhang*
  - `2026-12-27`
  - Evaluating self-improving agents by best-so-far candidates hides whether finite feedback can deploy discoveries or select useful parents. Under exact expressivity parity ($\mathcal{F}_{\mathcal{L}}=\mathcal{F}_0$) across ten multifidelity physics tasks, frozen-weight models (qwen…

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


## Harness  (104)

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

- **[Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution](https://arxiv.org/abs/2612.44623v1)**
  - *Jincheng Wang, Min Zheng*
  - **ACL** · `2026-12-28`
  - Path-directed testing for large language model (LLM) agents is an essential yet unmet need. Enterprises govern agent workflows with natural-language directives (e.g., skills, system prompts, and standard operating procedures), yet verifying specific conditional paths remains hard…

- **[WebUIBench: A Comprehensive Benchmark for Evaluating Multimodal Large Language Models in WebUI-to-Code](https://arxiv.org/abs/2506.07818)**
  - *Zhi-Yu Lin, Zheng-Da Zhou, Zhi-Yuan Zhao et al.*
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

- **[Variance Reduction in LLM Evaluation via Unbiased Adaptive Allocation](https://arxiv.org/abs/2612.43785)**
  - *Hao Hu, Xander Xu, Jin Hao et al.*
  - 🤗 Featured · `2026-12-27`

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

- **[Financial Time-Series Generation: A Systematic Survey of Taxonomy, Evaluation, Datasets, and Open Challenges](https://arxiv.org/abs/2612.45402v1)**
  - *Yingxiao Zhang, Jiaxin Duan, Yue Zou et al.*
  - `2026-12-27`
  - The rapid advancement of generative artificial intelligence has catalyzed a paradigm shift in quantitative finance, transitioning from traditional point forecasting toward comprehensive financial time-series generation (FTSG) across extrapolation, imputation, and full-scale data…

- **[Statistical Inference for Prompt-Dependent Pareto Ranking in Multi-Objective LLM Evaluation](https://arxiv.org/abs/2612.43646v1)**
  - *Xiuqi Han, Yuantong Li, Zhan Li et al.*
  - `2026-12-27`
  - Large language models (LLMs) are increasingly evaluated across competing objectives, such as helpfulness, accuracy, and conciseness. The trade-offs among these objectives can vary substantially across prompts, and sampling uncertainty can fundamentally alter which models appear P…


## Finance  (174)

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


### ICLR

- **[MCP-SafetyBench: A Benchmark for Safety Evaluation of Large Language Models with Real-World MCP Servers](https://arxiv.org/abs/2512.15163)**
  - *Xuan Zong, Zhiqi Shen, Lei Wang et al.*
  - **ICLR 2025** · `2025-12-17`
  - Large language models (LLMs) are evolving into agentic systems that reason, plan, and operate external tools. The Model Context Protocol (MCP) is a key enabler of this transition, offering a standardized interface for connecting LLMs with heterogeneous tools and services. Yet MCP…


### CVPR

- **[HoliSafe: Holistic Safety Benchmarking and Modeling for Vision-Language Model](https://arxiv.org/abs/2506.04704)**
  - *Young-Wan Lee, Kangsan Kim, Kwanyong Park et al.*
  - **CVPR 2025** · `2025-06-05`
  - Despite emerging efforts to enhance the safety of VisionLanguage Models (VLMs), current approaches face two main shortcomings. 1) Existing safety-tuning datasets and benchmarks only partially consider how image-text interactions can yield harmful content, often overlooking contex…


### KDD

- **[CryptoMixer: Fine-grained market information-aware MLP Networks for Individual Cryptocurrency Trading Prediction](https://www.semanticscholar.org/paper/7700a7579ca8f11b5b31323e6e1fac103dabc2e7)**
  - *Ting-Sheng Feng, Zhi-Hao Shen, Xi Zhao et al.*
  - **KDD 2025** · `2025-08-03`
  - Accurately predicting user trading behavior in decentralized exchanges is essential for investors to mitigate risks and optimize their trading strategies. While existing research primarily focuses on predicting trading behavior in stock markets, these methods often struggle to ad…


### ACL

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

- **[MemGist: Towards Autonomous Hybrid Memory for Large Language Models](https://arxiv.org/abs/2612.45943)**
  - *Kaining Liu, Wuqiang Zheng, Xiang Yu et al.*
  - 🤗 Featured · `2026-12-29`
  - The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabl…

- **[Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement](https://arxiv.org/abs/2612.43788)**
  - *Ziming Li, Jiatan Huang, Xiaoguang Guo et al.*
  - 🤗 Featured · `2026-12-27`
  - Reliable evaluation is central to self-improving agents. However, evaluation noise makes it difficult to distinguish genuine improvements from random fluctuations. Existing validation strategies often rely on predefined acceptance criteria or fixed evaluation budgets. Yet evaluat…

- **[TickSSM 4: Bounded-Drive Oscillatory State Space Models for Full Limit Order Book Microstructure Forecasting](https://arxiv.org/abs/2612.47039)**
  - *Anubhav Pandey*
  - 🤗 · `2026-12-29`
  - Trade-only continuous-time state space models (SSMs) offer O(1) streaming memory on irregular financial streams but miss multi-level limit order book (LOB) liquidity, oscillatory order-flow dynamics, bounded unseen-asset stability, and spread-crossing execution realism. We introd…

- **[CompanySim: Beyond Industry Taxonomies with Open Embeddings for Comparable-Company Retrieval](https://arxiv.org/abs/2612.46667)**
  - *Sebastian Erhardt*
  - 🤗 · `2026-12-29`
  - Industry codes miss most economically comparable companies: in US SEC filings, 66.5% of board-selected compensation peers and 56.4% of M&A fairness-opinion peers cross four-digit SIC boundaries. We introduce CompanySim, an open-weight 8B embedding model for comparable-company ret…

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

- **[Look Twice: Extending the Reach of Compact Detection Transformers](https://arxiv.org/abs/2612.46568v1)**
  - *Bashar Elnashef, Yoav Shalev, Lior Wolf*
  - `2026-12-29`
  - Compact detection transformers run where computation is scarce, and the accuracy they give up is usually read as the price of their size. We examine a different limit, the reach of a query: a query can sample only the memory its encoder produced, at that memory's resolution, arou…

- **[SLIM-Q: Empirical Analysis of Tied-Embedding Compression, Vocabulary Pruning, and Asymmetric Quantization for Edge SLMs](https://arxiv.org/abs/2612.46551v1)**
  - *Wei Zhang*
  - `2026-12-29`
  - Deploying small language models (0.8B-8B-A1B) on mobile devices is constrained by LPDDR5 bandwidth, RAM/storage budgets, and uneven CPU/GPU kernel coverage. Extreme ternary (TQ2_0) and 1-bit (Q1_0) formats work on 35B-class MoEs but fail on 0.8B-2B dense models and narrow-expert…

- **[Evaluation of post hoc explanations: fusing fidelity, explainability and robustness](https://arxiv.org/abs/2612.46405v1)**
  - *Mehdi Borjkhani, Hadi Borjkhani, Paolo Giudici*
  - `2026-12-29`
  - Post hoc explanation methods are usually compared on a single criterion that needs no ground truth, yet the method that looks best on one criterion is often not the best on another. We propose a multi-criteria evaluation that measures fidelity to the true explanation, explainabil…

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

- **[Financial Time-Series Generation: A Systematic Survey of Taxonomy, Evaluation, Datasets, and Open Challenges](https://arxiv.org/abs/2612.45402v1)**
  - *Yingxiao Zhang, Jiaxin Duan, Yue Zou et al.*
  - `2026-12-27`
  - The rapid advancement of generative artificial intelligence has catalyzed a paradigm shift in quantitative finance, transitioning from traditional point forecasting toward comprehensive financial time-series generation (FTSG) across extrapolation, imputation, and full-scale data…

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


---
*Generated 2026-12-30 · Sources: HuggingFace Daily Papers, OpenReview, Semantic Scholar, arXiv*
