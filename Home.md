# Skills 카탈로그

Claude Code에서 사용할 수 있는 user-scope 스킬 63개의 가이드입니다.
**"지금 나한테 필요한 스킬이 뭐지?"** 를 빠르게 찾기 위한 문서입니다.

---

## 상황별 추천

| 이런 상황일 때 | 추천 스킬 | 한줄 설명 |
|---|---|---|
| 아이디어가 막연할 때 | `/ideation` | 발산-수렴 구조로 아이디어를 구체화 |
| 막연한 아이디어를 빠르게 구체화할 때 | `/clarify-vague` | 1-2 라운드 질문으로 actionable brief 생성 |
| 요구사항이 모호할 때 | `/interview` | 역질문으로 요구사항을 체계적으로 추출 |
| 같이 생각을 정리하고 싶을 때 | `/discuss` | 소크라테스식 대화로 생각 정리 |
| 모호성을 0에 가깝게 줄이고 싶을 때 | `/deep-interview` | 0.2 이하 달성까지 멈추지 않는 구조적 인터뷰 |
| 기획서를 처음부터 만들어야 할 때 | `/spec-pipeline` | 인터뷰 → 기획서 생성 → 검증 3단계 자동화 |
| 요구사항을 인터뷰로 뽑아야 할 때 | `/spec-interview` | 비즈니스 언어로 기획자와 요구사항 인터뷰 |
| 정리된 요구사항을 기획서로 변환할 때 | `/spec-generator` | 8섹션 기획서 자동 생성 |
| 기획서가 개발 가능한지 검증할 때 | `/spec-reviewer` | 14항목 체크리스트로 PASS/FAIL 판정 |
| 깊은 조사가 필요할 때 | `/deep-research` | 병렬 에이전트 + 브라우저 + Gemini로 심층 조사 |
| 구글 검색이 필요할 때 | `/google-search` | Chrome 브라우저로 구글 검색 + 본문 추출 |
| 구현 참고할 레퍼런스가 필요할 때 | `/reference-seek` | 내부 패턴 + GitHub + 공식 문서 병렬 탐색 |
| 기술 A vs B 선택이 고민될 때 | `/tech-decision` | 가중 점수화 기반 체계적 비교 분석 |
| PR 코드 리뷰를 해야 할 때 | `/pr-reviewer` | 5가지 관점 체크리스트 기반 체계적 리뷰 |
| PR 리뷰 코멘트를 처리해야 할 때 | `/pr-review-handler` | 리뷰 코멘트 분류 → 수정 → 커밋 → 답글 자동화 |
| Draft PR을 만들어야 할 때 | `/gh-pr-create` | 브랜치 push + Draft PR 자동 생성 |
| 아티클 링크를 노션에 정리할 때 | `/notion-article-curation` | 링크 분석 + 카테고리 분류 + 노션 DB 추가 |
| 노션에 태스크를 만들어야 할 때 | `/notion-task-creator` | 노션 태스크 DB에 태스크 자동 생성 |
| 에이전트 팀을 설계할 때 | `/agent-team` | 단일/서브/팀 판단 + 실행 프롬프트 생성 |
| 작업 중 방향 점검이 필요할 때 | `/stepback` | 10줄 이내 방향 점검 (scope drift, side effects) |
| 내가 뭘 원하는지 확인받고 싶을 때 | `/mirror` | 이해한 내용을 구조화해서 되돌려줌 |
| 코드 동작 원리를 이해하고 싶을 때 | `/explaining-code` | 데이터 추적, 다이어그램, 비유로 코드 설명 |
| 발표 스크립트가 필요할 때 | `/presentation-script-coach` | 슬라이드 분석 + 스크립트 + 발표 코칭 |
| PPT 아웃라인을 만들어야 할 때 | `/genspark-presentation` | GenSpark 최적화 프레젠테이션 아웃라인 |
| URL/아티클을 깊이 이해하고 싶을 때 | `/digest` | 링크를 읽고 교수님 스타일 설명 제공 |
| YouTube 영상을 정리하고 싶을 때 | `/youtube-notion-digest` | 트랜스크립트 추출 + 구조화 요약 + 노션 페이지 |
| PDF를 깔끔하게 읽고 싶을 때 | `/pdf-to-llm` | PDF → 마크다운/JSON 변환 (OCR 포함) |
| 입력을 지식 그래프로 만들고 싶을 때 | `/graphify` | 코드/문서/논문 → 지식 그래프 + HTML 시각화 |
| 노션 페이지를 Jira 서브태스크로 옮길 때 | `/notion-jira-subtask-migrator` | Notion → Jira 서브태스크 자동 마이그레이션 |
| 팀에 작업 내용을 공유해야 할 때 | `/work-share` | 5가지 유형(완료/진행중/의견요청/해결/회고) 메시지 생성 |
| Figma 디자인을 분석해야 할 때 | `/figma-analyzer` | 디자인에서 도메인/제품 이해 추출 |
| 새 스킬을 만들고 싶을 때 | `/skill-creator` | 스킬 생성 6단계 가이드 |
| 어떤 스킬을 써야 할지 모를 때 | `/skill-guide` | 상황에 맞는 스킬 추천 |
| 스킬을 TDD로 테스트하고 싶을 때 | `/writing-skills` | TDD 기반 스킬 작성 및 검증 |
| 이력서를 체계적으로 분석하고 싶을 때 | `/resume-review` | PARIS 프레임워크 기반 이력서 A-Z 분석 |
| 버그를 근본 원인부터 잡고 싶을 때 | `/bugfix` | 진단 → spec.json → 자동 수정 원샷 파이프라인 |
| push 전 변경사항을 검증하고 싶을 때 | `/check` | 프로젝트 룰 체크리스트 기반 검증 |
| PR 후 배운 것을 기록하고 싶을 때 | `/compound` | PR 컨텍스트에서 러닝 문서 추출 |
| 중요한 결정에 다중 관점이 필요할 때 | `/council` | 동적 패널 + 적대적 토론 위원회 |
| spec.json을 실행하고 싶을 때 | `/execute` | spec.json 기반 자동 실행 오케스트레이터 |
| GitHub 이슈를 만들어야 할 때 | `/issue` | 코드베이스 영향 분석 + 구조화된 이슈 생성 |
| 작업이 확실히 끝날 때까지 반복하고 싶을 때 | `/ralph` | DoD 기반 반복 완료 루프 |
| 산출물 품질을 루브릭으로 개선하고 싶을 때 | `/rulph` | 멀티 모델 채점 + 자율 개선 루프 |
| 변경의 영향 범위를 빠르게 파악하고 싶을 때 | `/scope` | 병렬 에이전트로 변경 범위 분석 (~90초) |
| 빠른 Go/No-Go 판단이 필요할 때 | `/tribunal` | Risk/Value/Feasibility 3관점 적대적 리뷰 |
| Jira 티켓을 분석/정리하고 싶을 때 | `/jira:recon` | Jira 티켓 A-Z 리서치 리포트 생성 |
| 티켓의 코드 영향도를 파악하고 싶을 때 | `/jira:assess` | 6에이전트 병렬 코드베이스 영향 분석 |
| Jira 서브태스크를 일괄 생성하고 싶을 때 | `/jira:dispatch` | 스코프 리포트 기반 서브태스크 배치 생성 |
| 티켓 분석부터 서브태스크까지 한 번에 | `/jira:ops` | recon → assess → interview → dispatch 파이프라인 |
| 로그인 필요한 페이지를 조사해야 할 때 | `/logged-in-browser-research` | 인증된 Chrome 세션으로 콘텐츠 추출 |
| 비즈니스 가치를 검증하고 싶을 때 | `/plan-ceo-review` | 10개 질문으로 BUILD/PIVOT/KILL 판정 |
| 엔지니어링 계획을 검증하고 싶을 때 | `/plan-eng-review` | 20개 질문으로 READY/NOT_READY 판정 |
| PR 변경점을 빠르게 요약하고 싶을 때 | `/pr-diff-summary` | 3줄 요약 + 파일별 리스크 히트맵 |
| 작업 전 환경이 안전한지 확인하고 싶을 때 | `/pre-flight` | CLAUDE.md 기반 환경 CLEAR/WARNING/BLOCKED 판정 |
| 세션 시작 시 컨텍스트를 고정하고 싶을 때 | `/session-init` | 브랜치/PR/스코프 자동 감지 + 고정 |
| 디자인대로 구현되었는지 확인하고 싶을 때 | `/visual-verdict` | 레퍼런스 vs 스크린샷 5축 비교 + 점수 판정 |
| 고품질 스킬을 체계적으로 만들고 싶을 때 | `/skill-forge` | 멀티 모델 test-score-improve 루프 |
| 광고 없는 진짜 맛집을 찾고 싶을 때 | `/honest-matjip` | 리뷰어 프로필 분석 기반 신뢰 맛집 추천 |
| SiS 앱 배포를 자동 검증하고 싶을 때 | `/sis-verifier` | CDP로 cross-origin iframe 8개 체크포인트 검증 |
| 해커톤 제품을 평가/개선하고 싶을 때 | `/hackathon-judge` | 60점 루브릭 채점 + 자동 개선 루프 |
| 마크다운에 인터랙티브 피드백을 남기고 싶을 때 | `/plannotator-annotate` | 마크다운 파일 어노테이션 UI |
| 마지막 응답에 피드백을 남기고 싶을 때 | `/plannotator-last` | 마지막 어시스턴트 응답 어노테이션 |

---

## 카테고리별 스킬 목록

### [[Planning-Skills|기획/설계]] (9개)

| 스킬 | 설명 |
|---|---|
| `clarify-vague` | 막연한 아이디어를 1-2 라운드로 actionable brief로 수렴 |
| `interview` | 역질문으로 요구사항을 체계적으로 추출 |
| `ideation` | 막연한 아이디어를 구체적인 계획으로 발전 |
| `discuss` | 소크라테스식 대화로 생각 정리 |
| `deep-interview` | 모호성 0.2 이하까지 멈추지 않는 구조적 인터뷰 |
| `spec-interview` | 비즈니스 언어로 요구사항 인터뷰 |
| `spec-generator` | 정리된 요구사항을 8섹션 기획서로 변환 |
| `spec-pipeline` | interview → generator → reviewer 3단계 파이프라인 |
| `spec-reviewer` | 기획서의 개발 준비 상태 검증 (PASS/FAIL) |

### [[Research-Skills|조사/탐색]] (5개)

| 스킬 | 설명 |
|---|---|
| `deep-research` | 병렬 서브에이전트 + 브라우저 + Gemini로 심층 조사 |
| `google-search` | Chrome 브라우저로 구글 검색 및 콘텐츠 추출 |
| `reference-seek` | 내부 패턴 + GitHub + 공식 문서에서 참고 코드 탐색 |
| `tech-decision` | 기술 A vs B 체계적 비교 분석 및 점수화 |
| `logged-in-browser-research` | 인증된 Chrome 세션으로 로그인 필요 페이지 콘텐츠 추출 |

### [[Review-Skills|리뷰/검증]] (12개)

| 스킬 | 설명 |
|---|---|
| `pr-reviewer` | 5가지 관점 체크리스트 기반 PR 코드 리뷰 |
| `pr-review-handler` | PR 리뷰 코멘트 분류 및 일괄 처리 + 자동 답글 |
| `check` | push 전 프로젝트 룰 체크리스트 기반 변경사항 검증 |
| `tribunal` | Risk/Value/Feasibility 3관점 적대적 리뷰 (Go/No-Go) |
| `council` | 동적 패널 다중 관점 토론 위원회 + step-back 심판 |
| `plan-ceo-review` | 비즈니스 가치 관점 10개 질문 BUILD/PIVOT/KILL 판정 |
| `plan-eng-review` | 엔지니어링 계획 20개 질문 READY/NOT_READY 판정 |
| `pr-diff-summary` | PR diff 3줄 요약 + 파일별 리스크 히트맵 |
| `pre-flight` | CLAUDE.md 기반 작업 전 환경 안전 체크 (CLEAR/WARNING/BLOCKED) |
| `visual-verdict` | 레퍼런스 vs 구현 스크린샷 5축 비교 시각적 QA |
| `hackathon-judge` | Snowflake 해커톤 60점 루브릭 채점 + 자동 개선 루프 |
| `sis-verifier` | SiS 앱 배포 후 CDP 기반 8개 체크포인트 자동 검증 |

### [[Automation-Skills|자동화]] (15개)

| 스킬 | 설명 |
|---|---|
| `gh-pr-create` | GitHub Draft PR 자동 생성 |
| `notion-article-curation` | 아티클 링크를 노션 DB에 자동 추가 |
| `notion-task-creator` | 노션 태스크 DB에 태스크 자동 생성 |
| `notion-jira-subtask-migrator` | Notion 페이지/하위 페이지를 Jira 서브태스크로 마이그레이션 |
| `agent-team` | 에이전트 팀 구조 설계 및 실행 프롬프트 생성 |
| `issue` | 코드베이스 영향 분석 + 구조화된 GitHub 이슈 생성 |
| `compound` | PR 컨텍스트에서 러닝 문서 추출 및 저장 |
| `ralph` | DoD 기반 반복 완료 루프 (Stop hook + 독립 검증) |
| `jira-recon` | Jira 티켓 A-Z 리서치 리포트 생성 |
| `jira-assess` | 6에이전트 병렬 코드베이스 영향도 분석 |
| `jira-dispatch` | 스코프 리포트 기반 Jira 서브태스크 배치 생성 |
| `jira-ops` | Jira 티켓 → 서브태스크 4단계 파이프라인 |
| `session-init` | 세션 시작 시 브랜치/PR/스코프 컨텍스트 고정 |

### [[Thinking-Skills|사고 도구]] (5개)

| 스킬 | 설명 |
|---|---|
| `stepback` | 한 발 물러서 방향 점검 (10줄 이내) |
| `mirror` | 이해한 내용을 구조화해서 확인 |
| `plannotator-annotate` | 마크다운 파일 인터랙티브 어노테이션 UI |
| `plannotator-last` | 마지막 어시스턴트 응답 어노테이션 |
| `plannotator-review` | 코드 변경/PR 인터랙티브 리뷰 UI |

### [[Coding-Skills|코딩/실행]] (4개)

| 스킬 | 설명 |
|---|---|
| `explaining-code` | 코드 동작 원리를 데이터 추적, 다이어그램, 비유로 설명 |
| `bugfix` | 근본 원인 진단 → spec.json → 자동 수정 원샷 파이프라인 |
| `execute` | spec.json 기반 자동 실행 오케스트레이터 |
| `scope` | 병렬 에이전트로 변경 범위/영향 분석 (~90초) |

### [[Content-Skills|콘텐츠]] (10개)

| 스킬 | 설명 |
|---|---|
| `presentation-script-coach` | 슬라이드 분석 + 발표 스크립트 + 코칭 |
| `genspark-presentation` | GenSpark PPT 생성용 아웃라인 작성 |
| `figma-analyzer` | Figma 디자인에서 도메인/제품 이해 추출 |
| `digest` | URL/링크를 읽고 교수님 스타일 설명 제공 |
| `youtube-notion-digest` | YouTube 트랜스크립트 추출 + 구조화 요약 + 노션 페이지 |
| `pdf-to-llm` | PDF → 마크다운/JSON 변환 (OCR/스캔 PDF 포함) |
| `graphify` | 코드/문서/논문/이미지 → 지식 그래프 + 클러스터링 + HTML 시각화 |
| `work-share` | 팀 작업 공유 메시지 생성 (5가지 유형: 완료/진행중/의견요청/해결/회고) |
| `resume-review` | PARIS 프레임워크 기반 이력서 A-Z 분석 + 멘토링 코칭 전략 |
| `honest-matjip` | 리뷰어 프로필 분석 기반 광고 없는 진짜 맛집 추천 (서울) |

### [[Meta-Skills|메타]] (5개)

| 스킬 | 설명 |
|---|---|
| `skill-creator` | 새 스킬 생성 가이드 (init → edit → package) |
| `skill-guide` | 상황에 맞는 스킬 추천 |
| `writing-skills` | TDD 기반 스킬 작성 및 테스트 |
| `rulph` | 멀티 모델 루브릭 채점 + 자율 개선 루프 |
| `skill-forge` | 멀티 모델 test-score-improve 루프 고품질 스킬 생성 파이프라인 |
