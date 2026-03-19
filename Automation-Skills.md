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
