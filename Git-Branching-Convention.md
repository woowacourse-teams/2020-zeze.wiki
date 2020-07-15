## Branch

### 직접 Push 불가 (모든 팀원들과 협의 후 merge 진행)

- `main`: Production server 연동된 branch
- `dev`: Test server 연동된 branch
- `release-X.X.X`: `main` merge 이전 최종 확인 branch

### Branch 네이밍 (ex: `feat/#4-markdown-parser`)

#### `<head>/#<issue number>-<pr title>`

- 모두 영어 소문자 및 `-`를 이용해 최대한 직관적으로 작성
- `head` 종류
  - `feat`: 기능 요구사항
  - `fix`: 버그 픽스
  - `build`: Dependency 관련
  - `ci`: CI/CD 설정 관련 (build script, Docker 등)
  - `docs`: Spring REST Docs 관련
  - `style`: CheckStyle, ESLint 관련
  - `refactor`: 코드 리팩토링
  - `perf`: 성능 관련
  - `test`: 테스트 관련
  - `chore`: 장르를 알 수 없는 사소한 변경
- `issue number`, `PR title`은 [Github Issue](https://github.com/woowacourse-teams/2020-zeze/issues) 참고
