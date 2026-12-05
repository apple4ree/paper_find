# Daily Paper Digest — 2026-12-05 (Saturday)

| Source | Topics |
|--------|--------|
| AAAI · NeurIPS · ICML · ICLR · CVPR · KDD · HuggingFace | Agent · Harness · Finance |

**26 unique papers** (26 topic-entries)

> ⚠️ CVPR · ICML · NeurIPS에서는 오늘 기준 Agent/Harness/Finance 신규 논문 미확인.

---

## Agent  (4)

### KDD

- **[A Design Space for Data Agents: Insights from KDD Cup 2026](https://arxiv.org/abs/2611.28970)**
  - *Boyan Li, Zhuowen Liang, Yupeng Xie, Xiaotian Lin, Xinyu Liu, Yizhang Zhu, Yuyu Luo et al.*
  - **KDD Cup 2026** · `2026-11`
  - KDD Cup 2026 Data Agents 대회 상위 10개 팀의 코드를 분석해 오케스트레이션 계층·기능 계층의 설계 공간을 정의. 유한 연산 할당, 명시적 표현 연결, 재사용 컴포넌트 보존 등 3가지 반복 패턴 도출.

### HuggingFace Trending

- **Freehand** *(Microsoft Research)*
  - **HuggingFace Trending** · `2026-12-05`
  - 범용 에이전트 하네스. 모델에 셸·메모리·사용량 미터를 제공하며 프리셋 제약을 최소화. 프론티어 모델 여러 개 대상으로 1st-party 하네스 대비 우수한 성과 보고.

- **Lumine 2**
  - **HuggingFace Trending** · `2026-12-05`
  - 풀-레벨 AAA 게임을 대상으로 한 범용 게임 에이전트. 장시간 복잡한 게임 환경에서 연속 의사결정 수행.

- **Seoul World Model 2**
  - **HuggingFace Trending** · `2026-12-05`
  - 자연어 질의로 도시 수준의 의사결정을 수행하는 에이전트 시티 시뮬레이터. 가로수준 ~ 항공 뷰까지 다층 도시 관측 지원.

---

## Harness  (6)

### arXiv

- **[Harness-Bench: Measuring Harness Effects across Models in Realistic Agent Workflows](https://arxiv.org/abs/2605.27922)**
  - **arXiv** · `2026-05`
  - 하네스 설정이 모델 성능에 미치는 영향을 격리·정량화하는 진단 벤치마크. 106개 샌드박스 오프라인 태스크에서 각 하네스의 네이티브 실행 동작을 유지하며 여러 모델 백엔드로 비교.

- **[HarnessOpt-Bench: Evaluating LLMs at Harness Optimization](https://arxiv.org/abs/2608.06301)**
  - **arXiv** · `2026-08`
  - LLM이 하네스 자체를 자동으로 개선하는 능력을 평가. 비용이 많이 들고 확률적인 평가 환경에서 end-to-end 하네스 최적화 측정.

- **[Doc2Harness: Benchmarking LLMs on Long-Horizon Harness Engineering of Coding Agents](https://arxiv.org/pdf/2610.20344)**
  - **arXiv** · `2026-10`
  - 개발 문서로부터 코딩 에이전트 하네스를 구축하는 과제. 모의 모델 + 명시적 assertion으로 행동 준수를 결정론적으로 검증.

- **[Beyond the Model: Demystifying Harness Effects in Software Engineering Agents](https://arxiv.org/pdf/2609.32459)**
  - **arXiv** · `2026-09`
  - 3개 벤치마크에서 하네스 설계 선택이 SE 에이전트 성능에 미치는 영향 분석. 하네스 효과는 모델 역량과 태스크 유형에 따라 달라진다고 결론.

- **[MedicalHarness: A Controlled Evaluation of LLMs and Agent Harnesses on Medical Tasks](https://arxiv.org/pdf/2610.05778)**
  - **arXiv** · `2026-10`
  - 의료 태스크에서 LLM과 에이전트 하네스를 통제된 조건으로 평가. 도메인 특화 하네스 설계의 중요성을 의료 환경에서 실증.

- **[TransHarness: From Benchmark Overfitting to Transferable Harness Evolution](https://arxiv.org/pdf/2611.33757)**
  - **arXiv** · `2026-11`
  - 벤치마크 과적합 문제 해결 및 다양한 도메인·모델에 전이 가능한 하네스 발전 방법론.

---

## Finance  (16)

### ICLR

- **[FinSearchComp: Towards a Realistic, Expert-Level Evaluation of Financial Search and Reasoning](https://arxiv.org/abs/2509.13160)**
  - *Hu et al.*
  - **ICLR 2026** · `2025-09`
  - 금융 검색·추론 에이전트용 현실적 전문가 수준 벤치마크. 70명 금융 전문가가 제작한 635문항(글로벌 + 중화권), 21개 모델 평가. Grok 4(web) 글로벌 1위, 인간 전문가 정확도 75%(글로벌)·88.3%(중화권).

- **[Trade in Minutes! (TiMi): Rationality-Driven Agentic System for Quantitative Financial Trading](https://arxiv.org/abs/2510.04787)**
  - **ICLR 2026** · `2025-10`
  - 분석과 실행을 분리한 멀티에이전트 트레이딩 시스템. 알트코인 시장에서 퀀트·ML/RL·기존 LLM 에이전트 대비 경쟁력 있는 성과.

- **[BlindTrade: Anonymization-First LLM Agent Framework for Stock Trading](https://arxiv.org/abs/2603.17692)**
  - **ICLR 2026 FinAI Workshop** · `2026-03`
  - 티커·기업명을 익명화하는 LLM 에이전트 + GNN + RL 복합 프레임워크. 4개 LLM 에이전트가 주식 견해를 출력하는 앙상블 구조.

- **[Deployed LLM Triage Agent for Customer Fraud Classification](https://arxiv.org/abs/2605.16268)**
  - **ICLR 2026 FinAI Workshop** · `2026-05`
  - 고객 금융 사기 분류를 위한 실제 배포 LLM 트리아지 에이전트. 합성 테스트에서 레거시 베이스라인 대비 최대 30.6% 분류 정확도 향상.

### arXiv (Finance + Harness)

- **[FinHarness: An Inline Lifecycle Safety Harness for Finance LLM Agents](https://arxiv.org/abs/2605.27333)**
  - **arXiv** · `2026-05`
  - 금융 LLM 에이전트를 엔드투엔드로 감싸는 인라인 생명주기 안전 하네스.

- **[FinanceHarness: Autonomous Financial Deep Research Framework](https://arxiv.org/pdf/2607.27853)**
  - **arXiv** · `2026-07`
  - 금융 도구를 오케스트레이션하는 자율 금융 딥리서치 하네스. 포인트-인-타임 벤치마크 함께 제시.

- **[Absorbing Complexity: An Interaction-Native Knowledge Harness for Financial LLM Agents (InKH)](https://arxiv.org/abs/2606.01886)**
  - **arXiv** · `2026-06`
  - 금융 LLM 에이전트용 상호작용 네이티브 지식 하네스(InKH). 위키 워크 베이스라인 대비 지연 82.95%, 토큰 비용 82.29% 절감.

- **[Co-Sight Harness: Externalized Control Assets and Deterministic Enforcement for Long-Horizon Business Agents](https://arxiv.org/pdf/2611.17696)**
  - **arXiv** · `2026-11`
  - 장기 비즈니스 에이전트를 위한 외부화된 제어 자산과 결정론적 집행 메커니즘 하네스.

### arXiv (Finance Agent / Benchmark)

- **[FINCOSMOS: An Open-World Evaluation Paradigm for Agents in Finance](https://arxiv.org/pdf/2611.07464)**
  - **arXiv** · `2026-11`
  - 금융 에이전트를 위한 오픈 월드 평가 패러다임. 현실적 금융 환경에서 에이전트의 범용 능력 측정.

- **[AgenticFinBench: Benchmarking Financial Agents on Diverse Tasks from Real-World Requests](https://arxiv.org/pdf/2611.04813)**
  - **arXiv** · `2026-11`
  - 실제 요청 기반의 다양한 태스크에서 금융 에이전트를 평가하는 벤치마크.

- **[Fin-RSI: A Unified Library of Financial Skills, Checks, and Self-Improvement for LLM Agents](https://arxiv.org/pdf/2611.29716)**
  - **arXiv** · `2026-11`
  - 금융 LLM 에이전트용 기술·검증·자기개선 통합 라이브러리.

- **[FinFIRST: Benchmarking Search Agents for Financial Information Retrieval, Sourcing and Traceability](https://arxiv.org/pdf/2609.25192)**
  - **arXiv** · `2026-09`
  - 금융 정보 검색·소싱·추적 가능성을 위한 검색 에이전트 벤치마크. 에이전트 출력 수치가 올바른 공시 출처와 연결되는지 감사.

- **[Agent-to-Agent Finance: Blockchain Payments and Trust Infrastructure for Autonomous AI Agents](https://arxiv.org/abs/2607.00245)**
  - **arXiv** · `2026-07`
  - 자율 AI 에이전트 간 블록체인 결제·신뢰 인프라. 에이전트가 서비스 비용을 자율 지불하는 에이전트-투-에이전트 금융 패러다임.

- **[NextFund: A Unified Performance Tracking Platform for Agentic Portfolio Management](https://arxiv.org/pdf/2607.11141)**
  - **arXiv** · `2026-07`
  - 에이전트 포트폴리오 관리를 위한 통합 성과 추적 플랫폼.

- **[LLM Agents for Financial Knowledge Graphs: A Survey](https://arxiv.org/pdf/2611.33584)**
  - **arXiv** · `2026-11`
  - 금융 지식 그래프 구축·활용에 LLM 에이전트를 적용한 연구 동향 서베이.

- **[Mint-Agent: Introducing Finance-Native Agentic Foundation Models](https://arxiv.org/pdf/2608.16386)**
  - **arXiv** · `2026-08`
  - 금융 도메인에 특화된 에이전트형 파운데이션 모델. 금융 고유의 시간 의존성·규제 맥락·수치 추론을 처음부터 고려한 설계.
