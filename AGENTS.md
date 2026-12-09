# AGENTS.md

이 지침은 `NuGuUnGa/.github` 저장소 작업에 적용합니다. 공통 개발 절차는 [기여 가이드](CONTRIBUTING.md),
저장소별 적용 방법은 [GitHub 공통 설정 가이드](docs/github-setup.md)를 따릅니다.

## 작업 시작

1. 공식 원격 `https://github.com/NuGuUnGa/.github.git`, 현재 브랜치와 추적 브랜치, 작업 트리를
   확인합니다. `git fetch origin` 후 최신 `origin/main`과 비교합니다.
2. 관련 Issue와 PR을 먼저 확인합니다. 기존 사용자 변경, 미추적 파일, 브랜치 및 커밋을 보존합니다. 진행 중인 변경과 겹치면 작업
   공간을 분리하거나 충돌 범위를 확인합니다.
3. 변경은 Issue 단위로 관리합니다. 관련 Issue가 없으면 목적과 완료 조건을 적어 생성합니다. 최신 `origin/main`에서
   Issue 번호가 포함된 작업 브랜치를 만듭니다.

## 작업 검증 및 제출

1. 변경 내역과 실제 검증 결과를 기록합니다. Issue Form, PR 양식, 문서 링크, Actions 구문 가운데 변경에 해당하는 항목을
   확인하고 미검증 항목과 이유를 PR에 남깁니다.
2. 작업 범위와 민감정보 포함 여부를 확인하고 Conventional Commits 형식으로 커밋합니다. 변경 사항이 없으면 빈 커밋을 만들지
   않습니다.
3. 작업 브랜치를 푸시한 뒤 원격 SHA를 확인합니다. 관련 Issue를 연결하고 `main`을 대상으로 PR을 생성합니다.
4. 사용자 승인 없이 PR 병합, 자동 병합 설정, 강제 푸시, 기록 재작성 또는 기존 사용자 작업 삭제를 하지 않습니다.

## 프로젝트에서 참조하는 방법

GitHub는 이 파일을 다른 저장소에 자동으로 상속하지 않습니다. 각 프로젝트는 자체 루트 `AGENTS.md`에
[조직 기여 가이드][contributing]와 [GitHub 공통 설정 가이드][setup]를 연결하고 작업 시작 전에 참고하도록 명시합니다.
프로젝트의 빌드, 테스트, 권한과 배포 절차는 해당 저장소의 지침에 기록합니다.

[contributing]: https://github.com/NuGuUnGa/.github/blob/main/CONTRIBUTING.md
[setup]: https://github.com/NuGuUnGa/.github/blob/main/docs/github-setup.md
