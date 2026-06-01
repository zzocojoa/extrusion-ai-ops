# extrusion-ai-ops

GitHub Flow를 기반으로 안전하게 기능 개발, 리뷰, 병합을 진행하기 위한 초기 프로젝트 저장소입니다.

## Branch Strategy

- 기본 브랜치: `main`
- `main`에는 직접 커밋하지 않습니다.
- 모든 변경은 목적이 드러나는 작업 브랜치에서 진행합니다.

브랜치 이름 예시:

- `feature/login`
- `fix/api-error`
- `chore/project-setup`
- `docs/readme-update`

## Development Flow

1. 최신 `main`에서 작업 브랜치를 생성합니다.

   ```bash
   git checkout main
   git pull origin main
   git checkout -b chore/example-task
   ```

2. 변경 사항을 작게 커밋합니다.

   ```bash
   git add .
   git commit -m "chore: describe the setup change"
   ```

3. 원격 브랜치를 푸시하고 Pull Request를 생성합니다.

   ```bash
   git push -u origin chore/example-task
   ```

4. 리뷰와 CI가 통과한 뒤 `main`에 병합합니다.
5. 병합 후 작업 브랜치를 삭제합니다.

   ```bash
   git branch -d chore/example-task
   git push origin --delete chore/example-task
   ```

## Pull Request Requirements

- PR은 하나의 목적에 집중합니다.
- 변경 목적, 주요 변경 사항, 검증 방법을 작성합니다.
- CI 통과 후 병합합니다.
- 리뷰 코멘트는 병합 전에 반영하거나 명확히 답변합니다.

## Repository Setup Notes

원격 GitHub 저장소를 연결한 뒤 다음 설정을 권장합니다.

- default branch를 `main`으로 설정
- branch protection rule for `main`
  - Require a pull request before merging
  - Require status checks to pass before merging
  - Require conversation resolution before merging
  - Do not allow force pushes
  - Do not allow deletions
