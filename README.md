# 이현수 · Hyunsoo Lee

한경국립대학교 컴퓨터공학전공 · 소프트웨어공학 연구실(SELAB) 학부연구생

AI가 만든 코드와 추천 결과가 실제로 맞는지 재는 일을 합니다. 연구에서는 LLM이 생성한 패치를 컴파일과 테스트로 검증하고, 서비스에서는 평가를 통과해야 배포되도록 연결했습니다.

## 연구

자동 프로그램 정정과 코딩 에이전트 평가를 연구합니다. 아래 네 편은 제1저자 학술대회 논문입니다(공저자 양근석).

| 학회 | 논문 | 코드 |
|---|---|---|
| KCC 2026 | 소형 코드 LLM 기반 반복적 자동 프로그램 정정에서 테스트 인지 피드백의 탐색적 평가 | [KCC2026_IterativeRepair](https://github.com/lhs9275/KCC2026_IterativeRepair) |
| KCSE 2026 · 우수논문상 | 증거 생성과 구조적 제약을 결합한 자동 프로그램 정정 기법 | [KCSE2026_DiffusionRepair](https://github.com/lhs9275/KCSE2026_DiffusionRepair) |
| KSC 2025 | CodeDiffusion: 디퓨전 모델을 활용한 확률적 디버깅 기반 최소 변경 프로그램 정정 기법 | [KSC2025_CodeDiffusion](https://github.com/lhs9275/KSC2025_CodeDiffusion) |
| IEEE DSA 2025 | AgentRepair: Multi-Agent, AST-Anchored, Retrieval-Augmented Program Repair for Cold-Start Environments | [DSA2025_AgentReapir](https://github.com/lhs9275/DSA2025_AgentReapir) |

공개한 기술 보고서

- [coding-agent-evidence-audit](https://github.com/lhs9275/coding-agent-evidence-audit): 코딩 에이전트 비교 연구 4건의 비교 결정 20건이 공개 기록만으로 어떤 실행에서 나왔는지 추적되는지 감사
- [AgentSupplyGuard-Technical-Report](https://github.com/lhs9275/AgentSupplyGuard-Technical-Report): 테스트를 통과한 생성 코드의 패키지 의존성 위험을 따로 평가

## 프로젝트

- **안성한끼** (2026.10 – 현재, 비공개 저장소): 지역 농산물 거래 서비스. AI 기능 6개에 평가 세트와 통과 기준을 두고, 지시문이나 모델을 고치면 다시 재야 병합·배포되게 했습니다. 메뉴 한 줄 요청의 정답 적중은 규칙만 쓸 때 31.2%, 평가로 고른 모델에서 71.4%입니다(500건). 2026 모두의 AI 라운지(수도권) 마이 AI 랩 최우수상.
- **Talelean** (2026, 비공개 저장소): 다문화 가정 어린이를 위한 다국어 그림책 앱. 번역을 GPU가 한가할 때 미리 해 두어 언어 전환 대기를 3–5초에서 0.5초로 줄였습니다. 한경국립대학교 캡스톤디자인 경진대회 대상.

## 기술

Python · PyTorch · Transformers · Node.js · PostgreSQL · React Native · Flutter · GitHub Actions
