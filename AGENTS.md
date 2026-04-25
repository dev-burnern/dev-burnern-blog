# AGENTS.md

이 저장소는 Obsidian으로 작성한 Markdown/MDX 콘텐츠를 Next.js 기술 블로그로 배포하기 위한 프로젝트다. Codex는 이 파일을 최우선 프로젝트 지침으로 따른다.

## 응답 언어

- 사용자에게 설명하거나 질문할 때는 항상 한국어로 말한다.
- 코드, 명령어, 파일명, 패키지명, 에러 메시지는 원문 표기를 유지한다.

## 프로젝트 목표

- 개인 기술 블로그를 만든다.
- 작성 도구는 Obsidian, 저장소는 GitHub, 배포는 Vercel을 기준으로 한다.
- 콘텐츠는 Markdown/MDX로 관리하고 Velite로 파싱한다.
- 블로그 앱은 Next.js, TypeScript, Tailwind CSS 기반으로 구현한다.

## 기술 스택

- Frontend: Next.js
- Language: TypeScript
- Content: Markdown / MDX
- Content Parser: Velite
- Style: Tailwind CSS
- Deploy: Vercel
- Writing Tool: Obsidian
- Storage: GitHub

## 콘텐츠 구조

기본 콘텐츠 루트는 `content/`다.

```text
content/
  posts/      # 기술 글
  projects/   # 프로젝트 기록과 포트폴리오
  notes/      # 짧은 학습 노트, TIL, 메모
  resume/     # 이력서/경력 정보
  about/      # 소개 페이지
```

## 콘텐츠 작성 규칙

- Obsidian에서 편하게 쓰되, 사이트 빌드가 깨지지 않는 frontmatter를 유지한다.
- 날짜는 `YYYY-MM-DD` 형식을 사용한다.
- 내부 링크는 가능하면 사이트 라우팅으로 변환하기 쉬운 slug를 사용한다.
- 이미지와 첨부 파일은 나중에 정할 공개 asset 규칙에 맞춘다. 임시 경로를 코드에 박아 넣지 않는다.
- MDX 컴포넌트가 필요한 글은 일반 Markdown 글과 구분해 검증한다.

권장 frontmatter 예시:

```md
---
title: "글 제목"
description: "짧은 설명"
date: "2026-04-25"
tags: ["nextjs", "typescript"]
draft: true
---
```

## 개발 원칙

- 기존 구조와 스타일을 먼저 읽고 맞춘다.
- 구현은 작게 나누고, 변경 범위를 요청과 관련된 파일로 제한한다.
- TypeScript 타입 안정성을 우선한다. `any`는 필요한 경우에만 근거를 남긴다.
- 사용자 입력, MDX 렌더링, 외부 링크, HTML 삽입은 보안 관점에서 검토한다.
- UI는 실제 블로그 사용 흐름을 먼저 완성한다. 불필요한 랜딩 페이지나 장식 위주 화면을 만들지 않는다.

## Git 작업 규칙

- 브랜치 흐름은 `main` -> `develop` -> `<type>/<branch-name>` 순서를 따른다.
- `main`은 배포 가능한 안정 브랜치로 둔다.
- `develop`은 다음 배포를 준비하는 통합 브랜치로 둔다.
- 작업 브랜치는 `feat/blog-home`처럼 `타입/브랜치명` 형식을 사용한다.
- 브랜치명은 소문자 영어 kebab-case를 기본으로 한다.
- 허용 타입은 `feat`, `fix`, `docs`, `style`, `design`, `refactor`,
  `perf`, `test`, `chore`, `ci`, `release`, `rename`, `remove`다.

커밋 제목은 `type : 한글 제목` 형식을 사용한다.

- type은 영어 허용 타입 중 하나를 사용한다.
- 커밋 제목은 한글을 기본으로 작성한다.
- 제목과 본문은 한 줄을 띄어 구분한다.
- 제목은 50자 이내로 작성한다.
- 제목 첫 글자가 영문이면 대문자로 작성한다. type은 이 규칙에서 제외한다.
- 제목 끝에는 마침표를 사용하지 않는다.
- 제목은 명령문으로, 과거형을 사용하지 않고 간결하게 작성한다.
- 본문의 각 행은 72자 이내로 작성한다.
- 본문은 어떻게보다 무엇을, 왜 변경했는지 설명한다.

예시:

```text
docs : Git 작업 규칙을 문서화

브랜치 흐름과 커밋 메시지 규칙을 프로젝트 문서에 추가한다.
작업 기준을 저장소 안에 남겨 다음 작업에서도 같은 규칙을 따른다.
```

## 검증 규칙

코드나 설정을 변경한 뒤 가능한 검증을 실행한다.

- 패키지 설치 전: `package.json`과 lockfile 상태 확인
- 구현 후: lint, typecheck, build 중 가능한 것 실행
- 콘텐츠 파서 변경 후: Velite 빌드 또는 Next.js 빌드로 검증
- UI 변경 후: 로컬 서버 실행 및 브라우저 확인

검증하지 못한 항목은 최종 응답에서 명확히 말한다.

## ECC 로컬 구성

`everything-claude-code`에서 이 프로젝트에 필요한 Codex용 표면만 선별해 가져왔다.

- `.codex/config.toml`: 프로젝트 로컬 Codex 기준 설정
- `.codex/agents/`: 탐색, 리뷰, 문서 검증 역할 설정
- `.codex/rules/`: common, typescript, web 규칙
- `.agents/skills/`: 블로그 개발에 필요한 일부 워크플로 스킬

전체 ECC를 프로젝트에 복사하지 않는다. 필요한 규칙이나 스킬이 추가로 필요할 때만 선별해서 들여온다.
