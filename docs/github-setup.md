# GitHub 공통 설정 가이드

이 문서는 NuGuUnGa 프로젝트의 권장 설정입니다. 실제 적용 상태는 대상 저장소의 GitHub **Settings**,
**Issues**, **Actions**에서 확인합니다. 작업 순서와 브랜치·커밋 규칙은 [기여 가이드](../CONTRIBUTING.md)를
따릅니다.

## 로컬 Git

저장소마다 사용할 작성자 이름과 이메일을 설정합니다. 이메일 공개를 원하지 않으면 GitHub 계정에 표시된 noreply 주소를 사용합니다.

```sh
git config --local user.name "YOUR_NAME"
git config --local user.email "YOUR_GITHUB_EMAIL"
git config --local pull.ff only
git config --local fetch.prune true
git remote -v
git status -sb
```

- 루트 `.gitignore`에 빌드 출력, 의존성 캐시, 편집기 파일 및 로컬 비밀 설정을 추가합니다. 공유할 잠금 파일과 값이 비어 있는
  설정 예시는 추적합니다. 이미 추적 중인 파일과 과거 커밋은 따로 확인합니다.
- 루트 `.gitattributes`에 프로젝트의 줄바꿈과 바이너리 규칙을 정합니다. 일반 텍스트는 `* text=auto`, LF가 필요한
  셸 스크립트는 `*.sh text eol=lf`를 권장합니다. 기존 파일을 정규화할 때는 영향 범위를 확인한 뒤 전용 변경으로 검토합니다.

## 기본 브랜치와 병합

1. **Settings → General**에서 기본 브랜치가 `main`인지 확인하고 **Pull Requests**에서
   **Allow squash merging**을 켭니다. Squash 전용 운영을 정했다면 나머지 병합 방식을 끕니다. 자동 병합은
   기본적으로 끕니다.
2. **Settings → Rules → Rulesets**에서 기본 브랜치에 PR을 요구하고 삭제 및 강제 푸시를 막습니다. 리뷰어를
   안정적으로 지정할 수 있다면 필수 승인 1명 이상을 권장합니다. 저장소 권한과 플랜에 맞춰 검토하고 우회 권한은 필요한 담당자에게만
   부여합니다.
3. CI가 실제 PR에서 성공한 후 **Require status checks to pass**에 필요한 검사만 등록합니다. 기존 브랜치
   보호와 Ruleset이 함께 적용될 수 있으므로 적용 대상과 조건을 같이 확인합니다. [Ruleset 만들기][rules]

## Issue와 PR 운영

- Issue에는 작업 목적, 완료 조건, 담당자 및 검증 방법을 남깁니다. PR에는 관련 Issue와 실제 테스트 결과를 기록하고, 기본
  브랜치 병합으로 Issue를 닫으려면 `Closes #123`을 사용합니다.
- 저장소가 자체 양식을 두면 GitHub는 해당 양식을 우선합니다. 자체 `.github/ISSUE_TEMPLATE`에 유효한 양식 또는
  설정이 있으면 조직 기본 Issue 양식 세트 전체가 대체됩니다. 자체 양식이 없는 저장소는 Issue 선택 화면과 PR 작성 화면에서 기본
  양식이 표시되는지 확인합니다. [GitHub 기본 커뮤니티 파일][community]
- 마일스톤은 릴리스나 공동 완료 목표 단위로 열고, 목표와 필요 시 기한을 지정합니다. 관련 Issue와 PR을 연결하고 완료·이월 항목을
  정리한 뒤 닫습니다.

### 권장 라벨

저장소의 **Issues → Labels**에서 이름과 색상을 확인하고 필요한 라벨을 추가합니다. 작업 유형과 우선순위는 각각 하나를
권장합니다. GitHub Projects를 사용하면 상태는 해당 프로젝트의 `Status` 필드를 기준으로 관리합니다. 라벨로 관리할 때는 현재
상태 하나만 사용합니다.

| 용도 | 이름 | 색상 | 의미 |
| --- | --- | --- | --- |
| 유형 | `feature` | `#1D76DB` | 새 기능 |
| 유형 | `bug` | `#D73A4A` | 오류 |
| 유형 | `enhancement` | `#A2EEEF` | 기존 기능 개선 |
| 유형 | `task` | `#5319E7` | 일반 작업 |
| 유형 | `documentation` | `#0075CA` | 문서 |
| 유형 | `refactor` | `#C5DEF5` | 코드 구조 개선 |
| 우선순위 | `priority: p0` | `#B60205` | 즉시 대응 |
| 우선순위 | `priority: p1` | `#D93F0B` | 높은 우선순위 |
| 우선순위 | `priority: p2` | `#FBCA04` | 일반 우선순위 |
| 상태 | `status: todo` | `#EDEDED` | 작업 예정 |
| 상태 | `status: in progress` | `#1D76DB` | 작업 중 |
| 상태 | `status: in review` | `#5319E7` | 리뷰 중 |
| 상태 | `status: blocked` | `#B60205` | 차단됨 |
| 상태 | `status: done` | `#0E8A16` | 완료 |

## CI 설치와 필수 검사

대상 저장소의 **Actions → New workflow**에서 조직 템플릿을 선택한 뒤 `.github/workflows/` 아래에
저장합니다. 수동 복사 시 `$default-branch`를 대상 브랜치명으로 바꿉니다. 복사한 템플릿의 변경은 각 저장소에서 관리합니다.
`workflow_call`을 쓰는 경우에도 호출자의 워크플로와 접근 설정을 명시해야 합니다. [템플릿 설치][install] ·
[재사용 워크플로][reuse]

| 템플릿 | 검사 작업 | 프로젝트에서 확인할 항목 |
| --- | --- | --- |
| [Markdown](../workflow-templates/markdown.yml) | `Markdown lint` | Markdown 스타일 규칙, 검사 범위와 제외 경로. 링크 대상의 유효성은 별도로 확인합니다. |
| [Swift](../workflow-templates/swift.yml) | `SwiftPM build and test` | 루트의 `Package.swift`, Swift 도구 버전 및 macOS 호환성. Xcode 프로젝트의 경우 빌드 명령과 대상 기기를 프로젝트에 맞게 조정합니다. |
| [Node.js / TypeScript](../workflow-templates/node.yml) | `Node.js build and test` | 루트의 `package-lock.json`과 `build`, `test` 스크립트. TypeScript 프로젝트는 `build`에서 컴파일 또는 타입 검사를 수행하도록 구성합니다. |

템플릿은 표준 GitHub 호스팅 러너의 `ubuntu-24.04`와 `macos-15`를 사용합니다. SwiftPM은 macOS 이미지에
포함된 기본 Xcode의 Swift를 사용하며, 버전에 민감하면 대상 저장소에서 설치된 Xcode 버전을 선택합니다. Node.js는 24
LTS를 사용합니다. 비공개 저장소에서는 호스팅 러너 사용량과 과금 한도를 확인하고 유료 사용은 승인 후 진행합니다.
[지원 러너][runners] · [macOS 15 이미지][macos] · [Node.js 릴리스][nodejs]

검사 이름이 저장소 내에서 고유한지 확인합니다. 필수 검사로 등록할 워크플로는 모든 `main` 대상 PR에서 결과를 보고하도록 구성합니다.
경로 필터로 워크플로를 건너뛰면 필수 검사가 대기 상태에 남을 수 있습니다. Merge Queue를 사용할 경우 필요한 워크플로에
`merge_group` 트리거를 추가합니다. [필수 상태 검사 문제 해결][checks]

## 보안 및 민감정보

- 토큰, 키, 고객 데이터와 민감한 로그를 Git, Issue, PR, 빌드 출력 또는 아티팩트에 포함하지 않습니다. 노출된 자격 증명은 즉시
  폐기·교체하고 저장소 담당자에게 알립니다.
- CI는 `GITHUB_TOKEN` 권한을 필요한 범위로만 열어 둡니다. 공통 템플릿은 `contents: read`만 요청하고
  checkout 자격 증명을 남기지 않습니다. 외부 Action은 검토한 릴리스의 전체 커밋 SHA를 사용합니다.
- 필요한 비밀은 GitHub의 **Secrets and variables** 또는 승인된 저장소에 보관합니다. 외부 PR 코드를 실행하는
  작업에는 배포 자격 증명을 제공하지 않습니다. 취약점은 저장소의 비공개 신고 채널이나 관리자에게 비공개로 보고합니다.
- 각 저장소에서 Actions 허용 목록, 비밀 스캔과 푸시 보호 지원 여부, 비공개 취약점 보고 설정을 확인합니다.
  [GitHub Actions 보안][security]

[checks]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks
[community]: https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file
[install]: https://docs.github.com/en/actions/how-tos/write-workflows/use-workflow-templates
[macos]: https://github.com/actions/runner-images/blob/main/images/macos/macos-15-arm64-Readme.md
[nodejs]: https://nodejs.org/en/about/previous-releases
[reuse]: https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows
[rules]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository
[runners]: https://docs.github.com/en/actions/reference/runners/github-hosted-runners
[security]: https://docs.github.com/en/actions/reference/security/secure-use
