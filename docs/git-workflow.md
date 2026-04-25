# Git Workflow

이 프로젝트는 `main`, `develop`, `<type>/<branch-name>` 흐름을 사용한다.

## Branches

- `main`: 배포 가능한 안정 브랜치
- `develop`: 다음 배포를 준비하는 통합 브랜치
- `<type>/<branch-name>`: 실제 작업 브랜치

작업 브랜치 예시:

```text
feat/blog-home
fix/mdx-rendering
docs/git-workflow
design/post-card
```

브랜치명은 소문자 영어 kebab-case를 기본으로 한다.

## Types

허용 타입은 아래 목록만 사용한다.

- `feat`: 새로운 기능
- `fix`: 버그 수정
- `docs`: 문서 변경
- `style`: 코드 의미 변경 없는 스타일 변경
- `design`: UI/UX 디자인 변경
- `refactor`: 기능 변경 없는 구조 개선
- `perf`: 성능 개선
- `test`: 테스트 추가 또는 수정
- `chore`: 빌드, 설정, 잡무성 변경
- `ci`: CI 설정 변경
- `release`: 릴리스 작업
- `rename`: 파일 또는 이름 변경
- `remove`: 파일, 코드, 기능 제거

## Commit Message

커밋 제목은 아래 형식을 따른다.

```text
type : 한글 제목
```

규칙:

- type은 영어 허용 타입 중 하나를 사용한다.
- 커밋 제목은 한글을 기본으로 작성한다.
- 제목과 본문은 한 줄을 띄어 구분한다.
- 제목은 50자 이내로 작성한다.
- 제목 첫 글자가 영문이면 대문자로 작성한다. type은 이 규칙에서 제외한다.
- 제목 끝에는 마침표를 사용하지 않는다.
- 제목은 명령문으로, 과거형을 사용하지 않고 간결하게 작성한다.
- 본문의 각 행은 72자 이내로 작성한다.
- 본문은 어떻게보다 무엇을, 왜 변경했는지 설명한다.

좋은 예:

```text
docs : Git 작업 규칙을 문서화

브랜치 흐름과 커밋 메시지 규칙을 프로젝트 문서에 추가한다.
작업 기준을 저장소 안에 남겨 다음 작업에서도 같은 규칙을 따른다.
```

나쁜 예:

```text
docs : git rules updated.
```

