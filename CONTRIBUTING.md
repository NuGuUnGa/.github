# 기여 가이드

## 작업 절차

Issue 생성 → 작업 브랜치 생성 → 구현 → 테스트 → Commit → Push → PR → CI → Review → Merge

1. 기존 Issue와 PR을 확인하고 해당 작업의 Issue를 찾거나 생성합니다. 새 기능, 버그, 기존 기능 개선, 일반 작업, 문서, 코드
   구조 개선 중 맞는 양식을 사용합니다. 작은 메모는 빈 Issue로 남길 수 있습니다.
2. `git fetch origin`으로 최신 상태를 가져온 뒤 최신 `origin/main`에서 작업 브랜치를 만듭니다.
3. Issue의 범위에 맞춰 구현하고 테스트합니다. 수행한 검증과 미검증 범위를 기록합니다.
4. Conventional Commits로 커밋한 후 작업 브랜치를 푸시합니다. `main`에는 작업 브랜치에서 PR을 통해 반영합니다.
5. `main`을 대상으로 PR을 열고 관련 Issue를 연결합니다. PR 병합으로 Issue를 닫을 때는
   [Closing keywords][closing]를 사용합니다.
6. 저장소에서 구성한 CI와 리뷰를 마친 뒤 권한 있는 담당자가 승인하고 병합합니다. Squash Merge를 권장합니다. 승인 없이 자동
   병합하거나 강제 푸시하는 작업은 금지합니다.

## 브랜치 이름

기본 브랜치는 `main`입니다. 작업 브랜치에는 Issue 번호와 작업을 설명하는 짧은 이름을 사용합니다.

- `feat/이슈번호-작업명`
- `fix/이슈번호-작업명`
- `docs/이슈번호-작업명`
- `refactor/이슈번호-작업명`
- `test/이슈번호-작업명`
- `chore/이슈번호-작업명`
- `ci/이슈번호-작업명`

예를 들어 Issue #42의 실행 문서 수정 작업은 `docs/42-update-run-guide`를 사용합니다.

## 커밋 메시지

[Conventional Commits][commits]의 `type(scope): 요약` 형식을 사용합니다. 범위를 생략하면
`type: 요약`으로 작성합니다.

- 기능과 오류 수정은 `feat`, `fix`를 사용합니다.
- 문서와 코드 구조, 테스트는 `docs`, `refactor`, `test`를 사용합니다.
- 유지보수와 CI, 빌드는 `chore`, `ci`, `build`를 사용합니다.
- 성능, 코드 서식, 변경 되돌리기는 `perf`, `style`, `revert`를 사용합니다.

예시 커밋 제목은 `docs: update local setup guide`입니다. 호환성을 깨는 변경은 `!` 또는
`BREAKING CHANGE:` 푸터로 표시합니다. Squash Merge를 사용하는 PR에서는 최종 커밋 제목도 같은 형식으로 작성합니다.

저장소를 처음 구성할 때는 [GitHub 공통 설정 가이드][setup]를 참고합니다.

[closing]: https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue
[commits]: https://www.conventionalcommits.org/en/v1.0.0/
[setup]: https://github.com/NuGuUnGa/.github/blob/main/docs/github-setup.md
