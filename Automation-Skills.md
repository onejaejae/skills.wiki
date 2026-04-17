# 자동화 스킬

GitHub PR 생성, 노션 연동, 에이전트 팀 설계 등 반복 작업을 자동화하는 스킬들입니다.

---

## gh-pr-create

### 특징
브랜치 push부터 **GitHub Draft PR 생성**까지 자동으로 처리합니다.
항상 `--draft --assignee @me`로 생성하며, 프로젝트의 PR 템플릿을 자동 감지해서 적용합니다.

### 언제 쓰나
- 작업 완료 후 PR을 올려야 할 때
- 브랜치 push + PR 생성을 한 번에 하고 싶을 때

### 시나리오 예시
> "코드 다 짰으니 PR 올려줘" → `/gh-pr-create` → 브랜치/변경사항 확인 → remote push → `.github/pull_request_template.md` 감지 → Draft PR 생성 → PR URL 반환

### 트리거 키워드
`PR 생성`, `PR 올려줘`, `draft PR`, `gh pr create`, `풀리퀘스트 만들어줘`, `push하고 PR 올려줘`, `코드 올려줘`

### 관련 스킬
- **이전**: 코드 구현 완료
- **이후**: `/pr-reviewer` (리뷰 요청)

### 팁
- PR 제목은 70자 이하로 자동 제한됩니다
- 베이스 브랜치 자동 감지: develop > main > master 순서
- 민감 정보가 커밋에 포함되어 있는지 체크합니다

---

## notion-article-curation

### 특징
아티클 링크들을 **노션 AI Articles Curation DB**에 자동으로 추가합니다.
중복 체크, 콘텐츠 분석, 6개 카테고리 자동 분류, 한국어 Key Insight/Summary 생성까지 처리합니다.

### 언제 쓰나
- 읽은 아티클 링크를 노션에 정리하고 싶을 때
- 여러 링크를 한 번에 분류해서 노션에 추가할 때

### 시나리오 예시
> "이 링크들 노션에 추가해줘: [url1], [url2], [url3]" → `/notion-article-curation` → 중복 체크 → WebFetch로 콘텐츠 분석 → 카테고리 분류(Claude Code/Claude API/MCP/Agent SDK/AI Coding Tools/AI Trends) → Key Insight + Summary 생성 → 노션 DB에 일괄 추가

### 트리거 키워드
`아티클 추가`, `링크 추가`, `article curation`, `큐레이션`, `링크 정리해줘`, `이 링크들 노션에 추가`, `아티클 큐레이션`

### 관련 스킬
- **조사**: `/deep-research` (아티클을 찾는 데)
- **검색**: `/google-search` (관련 아티클 검색)

### 팁
- 30개 이상 링크는 백그라운드 에이전트로 배치 처리됩니다
- notion-search 동시 호출 최대 5개 (429 에러 방지)
- WebFetch 동시 호출 최대 7개

---

## notion-task-creator

### 특징
**노션 태스크 DB**에 태스크를 자동 생성합니다. 전용 셸 스크립트(`create-task.sh`)를 사용하며,
제목/상태/작업분야/작업유형/에픽/DoD/본문을 지원합니다.

### 언제 쓰나
- 노션에 태스크를 빠르게 추가하고 싶을 때
- 여러 태스크를 한 번에 만들어야 할 때

### 시나리오 예시
> "알림 기능 태스크 만들어줘 - 에픽은 v2.0, DoD는 '푸시 알림 발송 확인'" → `/notion-task-creator` → `create-task.sh --title "알림 기능 구현" --epic "v2.0" --dod "푸시 알림 발송 확인"` 실행 → Task ID 반환

### 트리거 키워드
`태스크 생성`, `task 생성`, `notion task`, `노션 태스크`, `할 일 추가`, `create task`, `태스크 만들어줘`, `작업 추가`

### 관련 스킬
- **이전**: `/spec-pipeline` (기획서 완성 후 태스크 분해)
- **이전**: `/interview` (요구사항 추출 후)

### 팁
- 반드시 `create-task.sh` 스크립트를 사용합니다 (직접 API 호출 금지)
- 배치 생성은 스크립트 반복 호출로 처리
- `NOTION_API_KEY` 에러 시 `env.sh` 파일 확인

---

## agent-team

### 특징
태스크에 **단일 에이전트 / 서브에이전트 / 풀 에이전트 팀** 중 무엇이 적합한지 판단하고,
선택된 구조의 실행 프롬프트를 copy-paste 가능한 형태로 생성합니다.

### 언제 쓰나
- 복잡한 작업을 여러 에이전트에게 분배하고 싶을 때
- 단일 에이전트로 할지, 팀으로 할지 판단이 필요할 때
- 에이전트 팀의 토폴로지(Sequential/Parallel/Generator+Critic 등)를 설계할 때

### 시나리오 예시
> "리팩토링을 여러 에이전트에게 나눠서 시키고 싶어" → `/agent-team` → 코드베이스 스캔 → 의사결정 트리(Q1-Q3) → "Parallel Specialists 토폴로지 추천" → 자율성 티어 B 선택 → 에이전트 3개 설계 + 실행 프롬프트 생성

### 트리거 키워드
`agent team`, `team design`, `swarm`, `multi-agent`, `팀 설계`, `에이전트 팀`, `멀티 에이전트`, `팀 구성`, `팀으로 작업`, `알아서 하게`

### 관련 스킬
- **이전**: `/interview` (태스크 요구사항 정리)
- **이전**: `/ideation` (접근 방식 탐색)

### 팁
- 항상 가장 단순한 방법(단일 에이전트)을 먼저 시도합니다
- 멀티 에이전트는 토큰 비용이 ~15배 높습니다
- 에이전트 수는 3-5개를 권장합니다
- 5가지 토폴로지: Sequential Pipeline, Parallel Specialists, Generator+Critic, Map-Reduce, Competing Hypotheses

---

## issue

### 특징
코드베이스 전체를 분석하여 **영향 범위를 파악**한 뒤, 구조화된 GitHub 이슈를 생성합니다.
발견 사항을 3가지 신뢰도(AI 검증 완료 / 판단 필요 / 사람 확인 필요)로 분류합니다.

### 언제 쓰나
- 조사 결과를 추적 가능한 GitHub 이슈로 만들고 싶을 때
- 버그를 직접 고치기보다 이슈로 등록해야 할 때

### 시나리오 예시
> "/issue 로그인 시 간헐적 세션 만료" → 병렬 영향 분석(관련 코드, 의존성, 테스트 커버리지, git 히스토리) → 3단계 신뢰도 분류 → 이슈 미리보기 → 사용자 확인 → `gh issue create` + 자동 라벨

### 트리거 키워드
`/issue`, `이슈 만들어`, `issue 만들자`, `깃헙 이슈`

### 관련 스킬
- **직접 수정**: `/bugfix` (이슈 등록 대신 바로 고칠 때)
- **범위 파악**: `/scope` (이슈 전에 영향 범위만 확인)

### 팁
- 이슈 생성 전 미리보기로 내용을 확인합니다
- 라벨은 자동 매핑됩니다

---

## compound

### 특징
PR 완료 후 **컨텍스트 파일과 PR 코멘트에서 러닝(learning)을 추출**하여 `docs/learnings/`에 구조화된 문서로 저장합니다.
문제 유형을 분류하고 YAML frontmatter를 포함합니다.

### 언제 쓰나
- PR을 마무리한 후 배운 것을 기록하고 싶을 때
- 팀 지식을 축적하고 싶을 때

### 시나리오 예시
> (PR #42 머지 후) "/compound" → PR/브랜치 감지 → 컨텍스트 파일 + PR 코멘트 병렬 수집 → 가치 있는 피드백 필터링 → 문제 유형 분류 → `docs/learnings/session-auth-timeout.md` 생성

### 트리거 키워드
`/compound`, `compound this`, `document learnings`, `save what we learned`

### 관련 스킬
- **이전**: `/pr-review-handler` (리뷰 처리 완료 후)
- **이전**: `/gh-pr-create` (PR 생성 후)

### 팁
- PR 컨텍스트가 있어야 효과적입니다
- 자동으로 문제 유형을 분류합니다

---

## ralph

### 특징
**DoD(Definition of Done) 기반 반복 완료 루프**입니다. Stop hook으로 프롬프트를 재주입하고,
독립 검증 에이전트(ralph-verifier)가 별도 컨텍스트에서 DoD 항목을 검증합니다.
모든 항목이 통과할 때까지 반복합니다.

### 언제 쓰나
- 작업이 "확실히 끝났다"는 보장이 필요할 때
- spec.json 없이 단일 태스크를 완료까지 반복하고 싶을 때

### 시나리오 예시
> "/ralph 로그인 페이지 리팩토링" → DoD 기준 3-7개 제안 → 사용자 확인 → 작업 시작 → Stop hook이 미완료 항목 감지 시 재주입 → ralph-verifier가 독립 검증 → 모든 DoD 통과 → 완료

### 트리거 키워드
`/ralph`, `ralph loop`, `DoD 루프`, `반복 작업`, `완료 검증 루프`, `keep going until done`

### 관련 스킬
- **품질 개선**: `/rulph` (DoD가 아닌 루브릭 기반 반복 개선)
- **실행**: `/execute` (spec.json 기반 실행)

### 팁
- 최대 10 이터레이션 회로 차단기가 있습니다
- 검증은 별도 컨텍스트의 에이전트가 수행하므로 self-confirming bias를 방지합니다

---

## jira-recon

### 특징
Jira 티켓을 받아 **모든 관련 정보를 병렬로 수집**하고 구조화된 **7섹션 리서치 리포트**를 생성합니다. 티켓 본문, 서브태스크, 에픽, 링크된 Notion/GitHub/Google Docs 페이지를 병렬로 가져와 `~/.claude/specs/{KEY}-research.md`에 저장합니다. 후속 스킬(`jira:assess`)이 기계 파싱하므로 섹션 구조가 고정되어 있습니다.

### 언제 쓰나
- Jira 티켓의 전체 컨텍스트를 한눈에 파악하고 싶을 때
- 티켓에 달린 외부 링크(Notion, GitHub 등)를 일괄 수집해야 할 때
- `jira:assess` 전 리서치 단계로 사용할 때

### 시나리오 예시
> "이 티켓 정리해줘 DPHRS-8" → `/jira:recon` → Phase 0: 키 파싱 → Phase 1: 티켓+서브태스크+에픽 fetch → Phase 2: URL 추출+분류 → Phase 3: 병렬 링크 fetch → Phase 4: 7섹션 리서치 리포트 생성

### 트리거 키워드
`/jira:recon`, `지라 리서치`, `지라 분석`, `티켓 분석`, `티켓 리서치`, `이 티켓 정리해줘`, `jira research`

### 관련 스킬
- **이후**: `/jira:assess` (리서치 리포트 기반 코드 영향도 분석)
- **전체 파이프라인**: `/jira:ops` (recon → assess → interview → dispatch)

### 팁
- Jira URL 또는 티켓 키를 인자로 전달합니다
- 리포트는 `~/.claude/specs/{KEY}-research.md`에 저장됩니다
- `jira:assess`의 입력이므로 섹션 구조를 수정하지 마세요

---

## jira-assess

### 특징
리서치 리포트(`specs/{KEY}-research.md`)를 읽고 대상 프로젝트 코드베이스를 **2라운드 6에이전트 병렬 분석**하여 구조화된 스코프 리포트를 생성합니다. Phase 1에서 3개 에이전트가 상태를 파악하고, Phase 2에서 3개 에이전트가 Phase 1 결과를 주입받아 심층 분석합니다. 결과는 `~/.claude/specs/{KEY}-scope.md`에 저장됩니다.

### 언제 쓰나
- Jira 티켓의 코드베이스 영향도를 분석해야 할 때
- 변경할 파일과 범위를 사전에 파악하고 싶을 때
- `jira:recon` 완료 후 다음 단계로 사용할 때

### 시나리오 예시
> "이 티켓 코드베이스에서 뭘 바꿔야 해" → `/jira:assess` → Phase 0: 리포트 로드 → Phase 1: 3에이전트 병렬 상태 탐색 → Phase 2: 3에이전트 심층 분석 → Phase 3: ASIS 상태, 영향 영역, 태스크 후보, 공수 추정 종합 → scope.md 저장

### 트리거 키워드
`/jira:assess`, `지라 스코프`, `지라 영향도`, `코드베이스 분석`, `영향도 분석`, `스코프 분석해줘`, `이 티켓 코드베이스에서 뭘 바꿔야 해`

### 관련 스킬
- **이전**: `/jira:recon` (리서치 리포트 생성)
- **이후**: `/jira:dispatch` (스코프 리포트 기반 서브태스크 생성)
- **전체 파이프라인**: `/jira:ops`

### 팁
- `jira:recon`이 먼저 실행되어야 합니다 (리포트 의존)
- 6개 에이전트가 병렬로 분석하므로 시간이 다소 걸릴 수 있습니다
- 공수 추정에는 HIGH_VARIANCE 플래그와 버퍼가 포함됩니다

---

## jira-dispatch

### 특징
스코프 리포트(`specs/{KEY}-scope.md`)의 Section 6(Task Definition Candidates)을 파싱하여 **Jira REST API로 서브태스크를 일괄 생성**합니다. 중복 체크, 사용자 미리보기 확인, 의존성 링크, Wiki Markup 형식의 description을 지원합니다.

### 언제 쓰나
- 분석된 태스크 후보를 Jira 서브태스크로 등록해야 할 때
- `jira:assess` 완료 후 실제 작업 분배를 할 때
- 여러 서브태스크를 한 번에 생성하고 싶을 때

### 시나리오 예시
> "이 태스크들 지라에 올려줘" → `/jira:dispatch` → Phase 0: scope.md 파싱 + 인증 + 중복 체크 → Phase 1: 서브태스크 미리보기 + 사용자 확인 → Phase 2: REST API로 순차 생성 → Phase 3: 결과 보고(생성 5개, 중복 스킵 1개)

### 트리거 키워드
`/jira:dispatch`, `서브태스크 생성`, `지라 태스크 생성`, `create subtasks`, `태스크 디스패치`, `서브태스크 만들어줘`

### 관련 스킬
- **이전**: `/jira:assess` (스코프 리포트 생성)
- **전체 파이프라인**: `/jira:ops`

### 팁
- 생성 전 반드시 사용자 확인을 받습니다
- 이미 존재하는 서브태스크는 자동으로 중복 스킵됩니다
- Description은 Wiki Markup 형식으로 작성됩니다 (Markdown 아님)

---

## jira-ops

### 특징
Jira 티켓 키를 받아 **4단계 파이프라인을 순차 실행**하는 오케스트레이터입니다. `recon`(리서치) → `assess`(스코프 분석) → `deep-interview`(미해결 질문 해소) → `dispatch`(서브태스크 생성)까지 한 번에 처리합니다. 이미 완료된 단계는 자동 감지하여 건너뜁니다.

### 언제 쓰나
- 티켓 분석부터 서브태스크 생성까지 한 번에 처리하고 싶을 때
- 개별 Jira 스킬을 순서대로 호출하기 번거로울 때

### 시나리오 예시
> "DPHRS-8 리서치부터 디스패치까지 해줘" → `/jira:ops` → Stage 0: 키 파싱 + 진행 상태 감지 → Stage 1: `/jira:recon`(이미 완료 → 스킵) → Stage 2: `/jira:assess` → Stage 3: `/deep-interview`(Open Questions 해소) → Stage 4: `/jira:dispatch` → Jira 코멘트 게시

### 트리거 키워드
`/jira:ops`, `지라 전체 파이프라인`, `지라 오퍼레이션`, `티켓 처리`, `리서치부터 디스패치까지`, `티켓 전체 프로세스`

### 관련 스킬
- **개별 단계**: `/jira:recon`, `/jira:assess`, `/deep-interview`, `/jira:dispatch`

### 팁
- 이미 완료된 단계는 자동 스킵됩니다 (staleness 체크 포함)
- 완료 시 Jira 티켓에 자동으로 코멘트를 게시합니다
- 각 단계에서 문제 발생 시 해당 단계에서 멈추고 사용자에게 알립니다

---

## session-init

### 특징
세션 시작 시 **작업 컨텍스트를 명시적으로 확인하고 고정**합니다. 타겟 브랜치, PR, 스코프, 접근 방식을 자동 감지하여 사용자 확인 후 저장합니다. 고정된 컨텍스트는 세션 내내 참조되어 잘못된 브랜치에 push하거나 스코프 밖 파일을 수정하는 실수를 방지합니다.

### 언제 쓰나
- 새 작업 세션을 시작할 때
- 어제 하던 작업을 이어서 할 때
- 브랜치/PR 컨텍스트를 명확히 고정해야 할 때

### 시나리오 예시
> "어제 하던 거 이어서 할래" → `/session-init` → 이전 state 확인 → 브랜치 자동 감지(feature/auth) → PR #42 연결 → 스코프 확인("로그인 리팩토링") → 컨텍스트 고정 → 세션 내내 참조

### 트리거 키워드
`/session-init`, `세션 시작`, `작업 시작`, `컨텍스트 설정`, `어제 하던 거 이어서`, `이 브랜치에서 작업할게`, `세션 초기화`

### 관련 스킬
- **환경 점검**: `/pre-flight` (환경 안전성 검증)
- **세션 마무리**: `/session-wrap` (세션 종료 시 정리)

### 팁
- 간단한 질문이나 단일 파일 편집에는 불필요합니다
- `/scope`(영향 범위 분석), `/session-wrap`(세션 종료)과 혼동하지 마세요
- 고정된 컨텍스트 밖의 작업을 시도하면 경고합니다

---

## notion-jira-subtask-migrator

### 특징
Notion 페이지 또는 하위 페이지들을 **Jira 서브태스크로 자동 마이그레이션**합니다. Notion 페이지 내용을 Jira 마크다운 형식으로 변환하고, 지정된 Jira 부모 이슈 아래에 서브태스크로 생성합니다.

### 언제 쓰나
- Notion에서 정리한 작업 항목을 Jira로 옮겨야 할 때
- Notion 하위 페이지들을 각각 Jira 서브태스크로 만들어야 할 때
- 기획 문서의 항목들을 티켓으로 변환해야 할 때

### 시나리오 예시
> "이 노션 페이지의 하위 작업들을 PROJ-123 아래 서브태스크로 만들어줘" → `/notion-jira-subtask-migrator` → Notion 페이지 읽기 → 하위 페이지 파싱 → Jira 서브태스크 일괄 생성

### 트리거 키워드
`노션 페이지를 지라 하위작업으로`, `노션 하위 페이지를 서브태스크로`, `notion to jira`, `jira subtask로 이식`, `하위 작업 추가`, `지라로 옮겨`

### 관련 스킬
- **Jira 작업**: `/jira-dispatch` (스코프 리포트 기반 서브태스크 생성)
- **Notion 관련**: `/notion-task-creator` (단일 태스크 생성)

### 팁
- Notion 페이지 URL과 Jira 부모 이슈 키를 함께 제공하면 가장 원활합니다
- 하위 페이지가 없으면 부모 페이지 내용 자체를 하나의 서브태스크로 변환합니다
