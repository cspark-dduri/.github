# `cspark-dduri/.github` — 공통 GitHub Actions 워크플로우

여러 레포지토리에서 공통으로 재사용(Reusable Workflow)하는 중앙 GitHub Actions 모음입니다.

## 🔎 Gemini PR 자동 코드 리뷰 (`gemini-review.yml`)

`google-github-actions/run-gemini-cli`와 GitHub MCP 서버를 이용해 PR 변경 사항을 한국어로 리뷰하고, 심각도(`🔴 Critical` / `🟠 High` / `🟡 Medium` / `🟢 Low`) 및 코드 수정 제안(`suggestion`)을 인라인 코멘트와 요약으로 등록합니다.

### 새 레포지토리에 1분 만에 적용하기

1. **호출 워크플로우 파일 복사**
   대상 레포지토리에 `.github/workflows/gemini-review.yml` 파일을 추가합니다 ([`examples/gemini-review.yml`](./examples/gemini-review.yml) 참고).

2. **`GEMINI_API_KEY` 시크릿 등록**
   Google AI Studio에서 발급받은 API 키를 대상 레포지토리의 Actions Secret으로 등록합니다.
   ```bash
   gh secret set GEMINI_API_KEY --repo cspark-dduri/<레포지토리명>
   ```
   *(시크릿을 등록하기 전에도 워크플로우는 실패하지 않고 안내 메시지만 남긴 뒤 통과합니다.)*

### 실행 트리거

- **자동 실행**: PR 생성(`opened`), 재오픈(`reopened`), 초안 해제(`ready_for_review`), 새 커밋 푸시(`synchronize`)
- **댓글로 수동 요청 / 집중 리뷰 지시**: PR 댓글에 아래와 같이 입력
  - `@gemini-cli /review`
  - `@gemini-cli /review 보안 취약점과 엣지 케이스 위주로 봐줘`
- **수동 실행**: GitHub Actions 탭 → `Gemini PR Review` → `Run workflow`에서 PR 번호 입력

### 선택 옵션 (`with:`)

| 입력값 | 기본값 | 설명 |
| --- | --- | --- |
| `review_language` | `'ko'` | 리뷰 언어 (`'ko'` 한국어, `'en'` 영어) |
| `gemini_model` | `''` | 특정 Gemini 모델 지정 시 사용 (비워두면 CLI 기본 모델) |
| `additional_context` | `''` | 해당 레포지토리 전용 리뷰 규칙/컨텍스트 |
| `fail_on_error` | `false` | API 오류 시 CI 실패 처리 여부 (기본: PR 병합을 막지 않음) |
