# ECC For Codex

이 폴더는 `affaan-m/everything-claude-code`에서 선별한 Codex용 프로젝트 로컬 설정을 담는다.

## 사용 범위

- 루트 `AGENTS.md`가 이 프로젝트의 최우선 지침이다.
- 이 파일은 Codex/ECC 보조 지침이다.
- 전역 `~/.codex` 또는 `~/.claude` 설정을 전제로 하지 않는다.

## 선별 기준

이 블로그 프로젝트에 직접 필요한 항목만 유지한다.

- TypeScript/JavaScript 규칙
- Web/Frontend 규칙
- Next.js 관련 작업 스킬
- 콘텐츠 작성과 검증에 필요한 스킬
- 탐색, 리뷰, 문서 확인용 에이전트 역할

## 로컬 스킬

`.agents/skills/`에 다음 스킬을 선별해 둔다.

- `coding-standards`
- `frontend-patterns`
- `frontend-design`
- `nextjs-turbopack`
- `tdd-workflow`
- `verification-loop`
- `e2e-testing`
- `security-review`
- `article-writing`
- `content-engine`
- `documentation-lookup`

## 로컬 규칙

`.codex/rules/`에 다음 규칙 레이어를 둔다.

- `common`
- `typescript`
- `web`

TypeScript/Web 규칙이 common 규칙보다 구체적이면 TypeScript/Web 규칙을 우선한다.

