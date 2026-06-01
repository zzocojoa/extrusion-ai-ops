# Contributing

이 저장소는 GitHub Flow를 기준으로 운영합니다.

## Ground Rules

- `main` 브랜치에 직접 커밋하거나 직접 푸시하지 않습니다.
- 모든 작업은 별도 브랜치에서 진행합니다.
- 브랜치명은 변경 목적이 드러나야 합니다.
- PR은 리뷰와 CI 확인 후 병합합니다.
- 병합된 작업 브랜치는 삭제합니다.

## Branch Naming

권장 형식:

```text
<type>/<short-description>
```

허용하는 type 예시:

- `feature`: 새 기능
- `fix`: 버그 수정
- `chore`: 설정, 빌드, 운영 작업
- `docs`: 문서 변경
- `refactor`: 동작 변경 없는 구조 개선
- `test`: 테스트 추가 또는 수정

예시:

```text
feature/login
fix/api-error
chore/project-setup
docs/contributing-guide
```

## Commit Messages

커밋 메시지는 변경 목적이 보이도록 작성합니다.

권장 형식:

```text
<type>: <summary>
```

예시:

```text
chore: add GitHub Flow project templates
fix: handle API timeout errors
docs: document branch protection policy
```

## Pull Request Checklist

PR을 만들기 전에 다음을 확인합니다.

- 변경 범위가 PR 목적과 일치합니다.
- README 또는 관련 문서가 필요한 경우 업데이트했습니다.
- 로컬에서 가능한 검증을 완료했습니다.
- PR 설명에 변경 목적과 검증 방법을 적었습니다.
- 충돌이 있다면 병합 전에 해결했습니다.

## Main Branch Protection

GitHub 저장소에서 `main`에 대해 다음 보호 규칙을 설정하세요.

- Require a pull request before merging
- Require approvals
- Require status checks to pass before merging
- Require conversation resolution before merging
- Block force pushes
- Block branch deletion
