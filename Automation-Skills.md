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
