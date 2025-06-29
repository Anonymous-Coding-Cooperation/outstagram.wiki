### 1. 커밋 메시지 구조

```
<타입>: <간결한 제목>

<본문>
- 변경 사항 1
- 변경 사항 2
```

- `<타입>`: 어떤 종류의 변경인지 나타냅니다. (아래 "커밋 타입" 참조)
- `<간결한 제목>`: 변경 사항을 50자 이내로 요약합니다.
  - 명령형 동사를 사용합니다. (예: `Add`, `Fix`, `Refactor` 등)
  - 마침표를 찍지 않습니다.
  - 대문자로 시작합니다.
  - 한글 가능
- `<본문>`: 변경 사항에 대한 자세한 설명을 작성합니다.
  - 왜 이 변경을 했는지 (배경, 문제점 등)
  - 무엇을 변경했는지 (구체적인 내용)
  - 어떤 영향을 미치는지 (사이드 이펙트, 해결된 이슈 등)
  - 항목별로 `-` 나 `*`를 사용하여 목록으로 작성하면 가독성이 좋습니다.

### 2. 커밋 타입 (Type)
커밋 메시지의 시작은 다음과 같은 타입 중 하나를 선택합니다.

- `feat`: **새로운 기능**을 추가할 때 사용합니다. (e.g., `feat: Add user login feature`)
- `fix`: **버그를 수정**할 때 사용합니다. (e.g., `fix: Resolve crash on profile screen`)
- `docs`: **문서 관련 변경 사항** (README, 주석, 위키 등)에 사용합니다. (e.g., `docs: Update README with setup instructions`)
- `style`: 코드의 **스타일 변경** (포매팅, 세미콜론, 공백 등)에 사용하며, 코드 동작에는 영향을 주지 않습니다. (e.g., `style: Format code according to Kotlin style guide`)
- `refactor`: **코드 리팩토링** (코드 구조 개선, 가독성 향상 등)에 사용하며, 기능 변경 없이 내부 구현만 바뀔 때 사용합니다. (e.g., `refactor: Optimize image loading logic`)
- `test`: **테스트 코드**를 추가하거나 수정할 때 사용합니다. (e.g., `test: Add unit tests for data repository`)
- `build`: 빌드 시스템, 외부 의존성(라이브러리 버전), 스크립트 등 **빌드 관련 변경 사항**에 사용합니다. (e.g., `build: Update Gradle dependency for Retrofit`)
- `ci`: CI (Continuous Integration) 설정 파일 및 스크립트 변경에 사용합니다. (e.g., `ci: Configure GitHub Actions for build automation`)
- `perf`: **성능 개선** 관련 변경 사항에 사용합니다. (e.g., `perf: Improve RecyclerView scrolling performance`)
- `chore`: 빌드 프로세스나 보조 도구 변경 등 **기타 잡다한 변경 사항**에 사용합니다. (e.g., `chore: Add .gitignore for Android Studio files`)

### 3. 좋은 커밋 메시지 예시

```
feat: Implement user authentication flow

- Add login and registration screens.
- Integrate Firebase Authentication for user management.
- Handle success and error states for authentication requests.
```
```
fix: Resolve NullPointerException on app startup

- Identified the root cause: uninitialized viewModel in MainActivity.
- Added null check and lazy initialization for the viewModel.
- Tested on Android 11 and 12 emulators.
```
```
refactor: Restructure data layer to use MVVM

- Move data fetching logic from Activity to ViewModel.
- Introduce Repository pattern for data abstraction.
- Update UI to observe LiveData from ViewModel.
```

### 4. 추가 사항
- **작게 자주 커밋하기**: 한 번에 너무 많은 변경을 커밋하지 마세요. 기능 하나, 버그 하나 등 논리적인 단위로 커밋하는 것이 좋습니다.
- **브랜치 전략**: `main` 브랜치는 항상 안정적인 상태를 유지하고, 각 기능 개발은 별도의 브랜치에서 진행하세요.
  - `feature/기능-이름` (예: `feature/user-profile`, `feature/payment-gateway`)
  - `fix/이슈-번호-또는-내용` (예: `fix/issue-123-crash-on-login`)
- **풀 리퀘스트(PR) 사용**: 변경 사항을 `main` 브랜치에 병합하기 전에 풀 리퀘스트를 통해 서로 코드를 검토하는 과정을 거치세요. PR 메시지에도 커밋 컨벤션과 유사하게 변경 내용을 요약하는 것이 좋습니다.
- 리뷰어가 main 브랜치에 merge 하기!!

