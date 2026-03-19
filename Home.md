# Skills 카탈로그

Claude Code에서 사용할 수 있는 user-scope 스킬 26개의 가이드입니다.
**"지금 나한테 필요한 스킬이 뭐지?"** 를 빠르게 찾기 위한 문서입니다.

---

## 상황별 추천

| 이런 상황일 때 | 추천 스킬 | 한줄 설명 |
|---|---|---|
| 아이디어가 막연할 때 | `/ideation` | 발산-수렴 구조로 아이디어를 구체화 |
| 요구사항이 모호할 때 | `/interview` | 역질문으로 요구사항을 체계적으로 추출 |
| 같이 생각을 정리하고 싶을 때 | `/discuss` | 소크라테스식 대화로 생각 정리 |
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
| Figma 디자인을 분석해야 할 때 | `/figma-analyzer` | 디자인에서 도메인/제품 이해 추출 |
| 새 스킬을 만들고 싶을 때 | `/skill-creator` | 스킬 생성 6단계 가이드 |
| 어떤 스킬을 써야 할지 모를 때 | `/skill-guide` | 상황에 맞는 스킬 추천 |
| 스킬을 TDD로 테스트하고 싶을 때 | `/writing-skills` | TDD 기반 스킬 작성 및 검증 |

---

## 카테고리별 스킬 목록

### [[Planning-Skills|기획/설계]] (7개)

| 스킬 | 설명 |
|---|---|
| `interview` | 역질문으로 요구사항을 체계적으로 추출 |
| `ideation` | 막연한 아이디어를 구체적인 계획으로 발전 |
| `discuss` | 소크라테스식 대화로 생각 정리 |
| `spec-interview` | 비즈니스 언어로 요구사항 인터뷰 |
| `spec-generator` | 정리된 요구사항을 8섹션 기획서로 변환 |
| `spec-pipeline` | interview → generator → reviewer 3단계 파이프라인 |
| `spec-reviewer` | 기획서의 개발 준비 상태 검증 (PASS/FAIL) |

### [[Research-Skills|조사/탐색]] (4개)

| 스킬 | 설명 |
|---|---|
| `deep-research` | 병렬 서브에이전트 + 브라우저 + Gemini로 심층 조사 |
| `google-search` | Chrome 브라우저로 구글 검색 및 콘텐츠 추출 |
| `reference-seek` | 내부 패턴 + GitHub + 공식 문서에서 참고 코드 탐색 |
| `tech-decision` | 기술 A vs B 체계적 비교 분석 및 점수화 |

### [[Review-Skills|리뷰]] (2개)

| 스킬 | 설명 |
|---|---|
| `pr-reviewer` | 5가지 관점 체크리스트 기반 PR 코드 리뷰 |
| `pr-review-handler` | PR 리뷰 코멘트 분류 및 일괄 처리 + 자동 답글 |

### [[Automation-Skills|자동화]] (4개)

| 스킬 | 설명 |
|---|---|
| `gh-pr-create` | GitHub Draft PR 자동 생성 |
| `notion-article-curation` | 아티클 링크를 노션 DB에 자동 추가 |
| `notion-task-creator` | 노션 태스크 DB에 태스크 자동 생성 |
| `agent-team` | 에이전트 팀 구조 설계 및 실행 프롬프트 생성 |

### [[Thinking-Skills|사고 도구]] (2개)

| 스킬 | 설명 |
|---|---|
| `stepback` | 한 발 물러서 방향 점검 (10줄 이내) |
| `mirror` | 이해한 내용을 구조화해서 확인 |

### [[Coding-Skills|코딩]] (1개)

| 스킬 | 설명 |
|---|---|
| `explaining-code` | 코드 동작 원리를 데이터 추적, 다이어그램, 비유로 설명 |

### [[Content-Skills|콘텐츠]] (3개)

| 스킬 | 설명 |
|---|---|
| `presentation-script-coach` | 슬라이드 분석 + 발표 스크립트 + 코칭 |
| `genspark-presentation` | GenSpark PPT 생성용 아웃라인 작성 |
| `figma-analyzer` | Figma 디자인에서 도메인/제품 이해 추출 |

### [[Meta-Skills|메타]] (3개)

| 스킬 | 설명 |
|---|---|
| `skill-creator` | 새 스킬 생성 가이드 (init → edit → package) |
| `skill-guide` | 상황에 맞는 스킬 추천 |
| `writing-skills` | TDD 기반 스킬 작성 및 테스트 |
