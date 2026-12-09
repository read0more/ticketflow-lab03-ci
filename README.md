# L03 모노레포 CI: PR마다 전부 검사 vs 영향 범위만 검사

상태: 프라이머와 뼈대 작성, AI가 실제 CI에서 실행 확인(2026-12-08). 사용자는 아직 진행하지 않았다.

확인한 범위: 2단계, 3단계, 4단계 a는 2026-12-08에 임시 비공개 GitHub 저장소에서 이 README의 명령 그대로 PR을 만들어 GitHub Actions로 돌려 확인했다(Node 22, pnpm 11.7.0, turbo 2.11.13). 아래 예상 결과의 시간과 출력은 그 실행에서 나온 것이다. 4단계 b는 절반만 확인했다. 무료 플랜의 비공개 저장소에서는 필수 체크를 걸 수 없어서, 체크가 "Pending"으로 남아 머지를 막는 장면은 보지 못했다. GitHub 웹 화면도 보지 않았다. "문서 확인"은 GitHub 공식 문서에서 읽은 것이다.

## 1. 프라이머

### 푸는 문제

앱 둘과 공통 패키지가 한 저장소에 있다. PR이 올라올 때마다 CI가 셋 모두를 lint하고 빌드하면 절대 놓치지 않지만, 문서 한 줄을 고쳐도 전부 돈다. 바뀐 것과 그 영향을 받는 것만 돌리면 빠르지만, "영향을 받는 것"을 잘못 계산하면 깨진 코드가 초록불로 통과한다.

이 실습은 같은 PR 네 개를 두 방식의 CI에 올려, 줄어드는 것(작업 수, 시간)과 잃는 것(놓친 실패)을 나란히 잰다. 결정할 것은 통합 때 PR 검사를 어느 방식으로 할지다.

어떤 검사를 커밋 훅에 두고 어떤 검사를 CI에 둘지는 이 실습에서 정하지 않는다. CI가 돌리는 검사는 lint와 build 둘로 고정하고, 그 둘을 PR마다 전부 돌릴지 영향 범위만 돌릴지만 비교한다. lint와 build를 모든 PR에서 돌리는 것은 루프팩 10주 노트 「1. CICD 큰 흐름」의 품질 게이트 표를 참고했다.

### 핵심 개념

1. **영향 범위**: 바뀐 패키지와, 그 패키지에 의존하는 패키지다. `packages/ui`를 고치면 ui와 두 앱 모두가 범위에 든다. `apps/admin`만 고치면 admin만 든다. 다만 admin의 `build`는 `^build` 때문에 ui의 `build`를 먼저 돌리므로 실행되는 작업은 admin의 것보다 많다.
2. **`--affected`가 범위를 계산하는 순서**: ① git에서 기준 브랜치(base)와 지금 커밋(head) 사이에 바뀐 파일 목록을 뽑는다. ② 파일마다 그 파일이 들어 있는 패키지 폴더를 찾는다. ③ 그 패키지에서 의존 관계를 거꾸로 따라가 의존하는 패키지를 더한다. 어느 패키지 폴더에도 들어 있지 않은 파일은 ②에서 아무 패키지도 고르지 못한다. 예외로 `turbo.json`이 바뀌면 전부 고른다(내 컴퓨터에서 확인).
3. **CI 컴퓨터에는 main이 없다**: 2번의 ①은 base 브랜치(main)와 지금 커밋을 비교하므로 둘 다 CI 컴퓨터에 있어야 한다. CI 컴퓨터는 매번 빈 상태로 시작하고, `actions/checkout`이 기본값으로 내려받는 것은 지금 커밋 하나다(`fetch-depth` 기본값 1, 문서 확인). main은 내려받지 않는다. 그래서 ①에서 비교할 상대가 없다. PR에서 "지금 커밋"은 PR 브랜치를 main에 합쳐 본 결과라서 파일은 전부 들어 있고 빌드와 검사는 된다. 안 되는 것은 ①뿐이다. `fetch-depth: 0`으로 main을 포함한 전체 이력을 받고, 기준 브랜치를 `TURBO_SCM_BASE`에 직접 적어 준다.
4. **기준을 못 찾을 때 turbo의 두 가지 반응**: 기준을 적어 주지 않았는데 스스로도 못 찾으면 `WARNING  unable to detect git range, assuming all files have changed`를 내고 전부 실행한다. 종료 코드는 0이다. 기준을 적어 줬는데 그 이름이 없으면 `x Unable to query SCM`으로 실패한다.
5. **필수 체크와 건너뛰기**: main에 "이 체크가 성공해야 머지할 수 있다"고 걸어 둔 것이 필수 체크(required status check)다. 워크플로가 경로 필터(`paths`, `paths-ignore`) 때문에 아예 시작되지 않으면 그 체크는 성공도 실패도 보고되지 않고 "Pending"으로 남아 머지를 막는다(문서 확인). job이 시작돼서 그 안에서 작업 0개를 돌리고 끝나면 성공으로 보고된다.
6. **고정비**: 체크아웃, Node 준비, `pnpm install`, 뒷정리는 어느 방식에서도 매번 든다. 범위를 줄여서 아낄 수 있는 것은 그 사이의 작업 시간뿐이다. 이 뼈대에서는 고정비가 약 14~17초, 작업 5개가 약 13초였다.

### 최소 예시

두 방식의 차이는 워크플로에서 세 군데다.

```yaml
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0                                   # ← 전체 이력을 받는다
      # … pnpm, Node, install은 같다 …
      - run: pnpm turbo run lint build --affected          # ← 영향 범위만
        env:
          TURBO_SCM_BASE: origin/${{ github.base_ref }}    # ← 기준은 PR이 향하는 브랜치
```

### 흔한 선택지와 기본값

| 고를 것 | 선택지 | 이 실습의 기본값 |
|---|---|---|
| PR 검사 범위 | 전부 / 영향 범위만(`--affected`) / 워크플로 경로 필터 | 2단계 전부, 3단계 `--affected`. 경로 필터는 4단계에서 깨뜨릴 때만 쓴다 |
| 원격 캐시 | 쓴다 / 안 쓴다 | 안 쓴다. CI가 매번 캐시 없이 시작해야 두 방식의 차이가 그대로 보인다 |
| git 저장소 | 포트폴리오 루트 / 이 폴더만 따로 | 이 폴더만 따로, 전용 GitHub 저장소로. 일부러 깨뜨리는 PR과 설정 변경이 포트폴리오 저장소에 섞이지 않는다 |
| 액션 버전 | | `actions/checkout@v7`, `actions/setup-node@v6`(Node 22), `pnpm/action-setup` v6.0.9(커밋 해시로 고정). 루프팩 10주 노트 「1. CICD 큰 흐름」의 워크플로를 참고했다 |
| 느린 빌드 | | L01과 같이 `build`마다 `sleep 5`. 실제 크기에서는 작업 시간이 1초 안팎이라 차이가 고정비에 묻힌다 |

### 이 실습의 뼈대

```text
labs/03-ci/
  apps/customer, apps/admin   L01의 앱 둘. lint(oxlint)와 build가 있다
  packages/ui                 Button. build만 있다
  config/site.ts              두 앱이 상대 경로(../../../config/site)로 읽는 사이트 이름.
                              패키지로 만들지 않고 루트에 둔 공통 파일이다
  docs/notes.md               문서만 바꾸는 PR용
  turbo.json                  build, lint
  .github/workflows/ci.yml    PR마다 pnpm turbo run lint build (전부)
```

`pnpm turbo run lint build`는 작업 5개를 돌린다(build 3, lint 2). 내 컴퓨터와 CI 모두 약 12~14초다.

## 2. 선택지 A: PR마다 전부

모든 명령은 `labs/03-ci`에서 실행한다. 커밋할 때 파일 경로를 붙이는 것은 이 README에 적던 기록이 PR에 딸려 들어가지 않게 하려는 것이다.

1. 저장소를 만들어 올린다. 저장소 이름은 바꿔도 된다. `--public`으로 두면 Actions가 무료이고(문서 확인) 4단계 b의 필수 체크를 걸 수 있다. `--private`으로 바꿔도 4단계 a까지는 똑같이 되지만, 무료 플랜이면 필수 체크 설정이 `Upgrade to GitHub Pro or make this repository public to enable this feature.`로 거부된다(확인).
   ```bash
   git init -b main
   git add -A
   git commit -m "L03 뼈대"
   gh repo create ticketflow-lab03-ci --public --source . --push
   ```
2. PR 네 개를 만든다. 한 줄씩 차례로 실행한다.
   ```bash
   git switch -c docs main && echo "한 줄" >> docs/notes.md && git commit -m "docs" docs/notes.md && git push -u origin docs && gh pr create --fill
   ```
   ```bash
   git switch -c admin main && echo "// 한 줄" >> apps/admin/src/App.tsx && git commit -m "admin" apps/admin/src/App.tsx && git push -u origin admin && gh pr create --fill
   ```
   ```bash
   git switch -c ui main && echo "// 한 줄" >> packages/ui/src/index.tsx && git commit -m "ui" packages/ui/src/index.tsx && git push -u origin ui && gh pr create --fill
   ```
   ```bash
   git switch -c config main && sed -i '' 's/siteName/title/' config/site.ts && git commit -m "config" config/site.ts && git push -u origin config && gh pr create --fill
   ```
   마지막 `config`는 내보내는 이름을 바꿔서 두 앱의 빌드를 깨뜨리는 변경이다.
3. PR마다 `check` job이 끝나면 세 가지를 "기록"에 적는다. 성공인지 실패인지, job에 걸린 시간, turbo의 `Tasks:` 줄이다. 브랜치 이름만 바꿔 아래 두 명령으로 본다.
   ```bash
   gh pr checks docs
   ```
   ```bash
   gh run view $(gh run list --branch docs --limit 1 --json databaseId -q '.[0].databaseId') --log | grep -E "Tasks:|Time:|Failed:"
   ```
   첫 명령은 `check  pass  33s  https://…` 한 줄을 낸다. 둘째 칸이 결과, 셋째 칸이 job 시간이다. job이 아직 돌고 있으면 `pending`이 나오니 끝난 뒤 다시 본다. 둘째 명령은 로그에서 turbo의 요약 줄만 고른다.

확인한 예상 결과: `docs`, `admin`, `ui`는 모두 `pass`, 27~33초, `Tasks:    5 successful, 5 total`. `config`는 `fail`, 27초, `Tasks:    3 successful, 5 total`과 `Failed:    customer#build`. 로그에는 `error TS2305: Module '"../../../config/site"' has no exported member 'siteName'.`가 있다.

## 3. 선택지 B: 영향 범위만

1. `main`으로 돌아와(`git switch main`) `.github/workflows/ci.yml`을 프라이머의 "최소 예시"대로 세 군데 고친다. `Checkout` 단계의 `with:`에 `fetch-depth: 0`을 더하고, 마지막 단계의 명령에 `--affected`를 붙이고, 그 단계에 `env:`로 `TURBO_SCM_BASE`를 준다.
2. main에 올린다.
   ```bash
   git commit -m "CI를 --affected로" .github/workflows/ci.yml && git push
   ```
3. PR 브랜치 넷에 main을 합쳐 다시 올린다. PR마다 CI가 새 워크플로로 다시 돈다.
   ```bash
   for b in docs admin ui config; do git switch $b && git merge --no-edit main && git push; done; git switch main
   ```
4. 2단계와 같은 세 가지를 다시 적는다.

확인한 예상 결과:

| PR | 결과, job 시간 | `Tasks:` 줄 |
|---|---|---|
| `docs` | `pass`, 17초 | `0 successful, 0 total`. 로그에 `WARNING  No tasks were executed as part of this run.` |
| `admin` | `pass`, 25초 | `3 successful, 3 total` (ui build, admin build, admin lint) |
| `ui` | `pass`, 30초 | `5 successful, 5 total` |
| `config` | **`pass`**, 14초 | `0 successful, 0 total`. 2단계에서 실패하던 PR이다 |

`admin`은 작업이 5개에서 3개로 줄었지만 turbo의 `Time:`은 약 12초로 전부 돌릴 때(약 13초)와 거의 같았다. ui build(5초) 뒤에 admin build(5초)가 차례로 돌기 때문이고, 전부 돌릴 때는 customer build가 admin build와 동시에 돈다. `config`가 왜 0개인지는 핵심 개념 2로 설명해 "기록"에 적는다.

## 4. 깨뜨려 보기

### a. `fetch-depth: 0`을 지운다

```bash
git switch -c shallow main
```

`.github/workflows/ci.yml`에서 `fetch-depth: 0` 줄을 지우고 올린다. PR의 CI는 그 PR에 들어 있는 워크플로 파일로 돈다.

```bash
git commit -m "fetch-depth 제거" .github/workflows/ci.yml && git push -u origin shallow && gh pr create --fill
```

확인한 예상 결과: `fail`, 13초. 로그에 `x Unable to query SCM: Git error: fatal: ambiguous argument 'origin/main'`이 있다. 이어서 `TURBO_SCM_BASE` 두 줄(`env:`와 그 아래)도 지워 올리면(`git commit -m "기준 제거" .github/workflows/ci.yml && git push`) `pass`, 31초가 된다. 로그에 `WARNING  unable to detect git range, assuming all files have changed`가 있고 `Tasks:    5 successful, 5 total`이다. `--affected`를 붙였는데 전부 도는 상태다. 로그에서 이 줄들을 보려면 2단계 3번의 둘째 명령에서 브랜치를 `shallow`로, `grep -E` 뒤를 `"Unable|WARNING|Tasks:"`로 바꾼다. 확인이 끝나면 이 PR은 닫는다(`gh pr close shallow`).

### b. 경로 필터와 필수 체크를 함께 건다

공개 저장소이거나 유료 플랜이어야 할 수 있다. 무료 플랜의 비공개 저장소에서는 2번이 거부된다(확인). 2번의 GitHub 화면은 AI가 보지 않아 메뉴 이름이 다를 수 있다.

1. `main`에서 `.github/workflows/ci.yml`의 `pull_request:` 아래에 문서 변경을 건너뛰는 필터를 넣고 올린다.
   ```yaml
   "on":
     pull_request:
       paths-ignore:
         - "**/*.md"
   ```
2. GitHub 저장소의 Settings에서 main 브랜치에 필수 체크로 `check`를 건다.
3. `docs` 브랜치에 main을 합쳐 올린다(`git switch docs && git merge --no-edit main && git push`).
4. `docs` PR 화면에서 `check`의 상태와 머지 버튼을 본다.

확인한 예상 결과: 3번 뒤에 워크플로가 시작되지 않는다. `gh pr checks docs`가 `no checks reported on the 'docs' branch`를 낸다. 필수 체크가 걸려 있으면 `check`가 "Pending"으로 남고 머지가 막힌다(문서 확인, 실행으로는 보지 못함). 3단계에서는 같은 `docs` PR이 작업 0개로 성공했다. 두 경우가 왜 다른지 핵심 개념 5로 설명해 적은 뒤 필터와 필수 체크를 되돌린다.

## 5. 선택

4단계까지 마친 뒤 묻는다.

## 질문과 답

실습 중에 사용자가 물은 것과 답의 핵심. AI가 답한 직후 덧붙인다.

**2단계 1번에서 저장소를 새로 만들지 않고, AI가 확인하느라 만든 `tmp-l03-ci-check`를 쓰면 안 되나?**
그 저장소는 실습을 끝까지 돌린 뒤의 상태라 2단계의 출발점과 다르다. `main`의 워크플로가 이미 `--affected`로 바뀌어 있고, `docs`·`admin`·`ui`·`config` 브랜치와 PR이 이미 있어 2번의 `git push`가 거부되며, 비공개라 4단계 b의 필수 체크를 걸 수 없다. 새로 만드는 것이 되돌리는 것보다 빠르다.

### 안내 정정

## 기록

사용자가 적는다. 예상 결과와 다르면 그대로 적는다.

| PR | A 전부: 결과 / job 시간 / Tasks | B 영향 범위만: 결과 / job 시간 / Tasks |
|---|---|---|
| `docs` | | |
| `admin` | | |
| `ui` | | |
| `config` | | |

- 고정비(체크아웃부터 install까지 걸린 시간):
- `config`가 B에서 작업 0개인 이유:
- 4단계 a에서 본 것:
- 4단계 b에서 `docs` PR이 3단계와 다르게 된 이유:
- 겪은 문제:
