## 1. Overview

dotdot 프로젝트는 CVAT 오픈소스를 기반으로 SaaS 형태로 운영되며 다음 3가지 축으로 브랜치를 관리함.

* **Upstream Sync 브랜치(upstream-release)** — CVAT 공식 레포 업데이트 추종
* **Development 브랜치(develop)** — dotdot 기능 개발 및 통합
* **Production 브랜치(main)** — 운영 환경에 배포되는 안정 버전

develop 브랜치는 개발 중 기능이 포함될 수 있으므로 SaaS 안정성을 위해 release tag 기반으로 upstream을 추종한다.
목표는 **업스트림 변경과 커스텀 개발을 명확히 분리하면서** 안정적인 배포 흐름(CI/CD)을 유지하는 것

<br><br>

## 2. Branch List & Roles

### 🔵 `upstream-release`

* CVAT 공식 레포의 release tag를 기준으로 `fetch + reset` 방식으로 동기화되는 **미러 브랜치**
* 항상 reset 기반으로 upstream과 tag 기준 동기화(merge/pull 사용이나 commit 금지)
* reset으로 로컬 브랜치 히스토리가 upstream tag 기준으로 변경되므로 origin/upstream-release와 히스토리를 맞추기 위해 force push가 필요함.
* 가장 최신 태그 확인하고
  ```bash
  git fetch upstream --tags  # tag 목록 가져오기
  git tag --sort=-v:refname | head  # 최신 버전을 확인
  ```
  upstream-release 브랜치 동기화
  ```bash
  git switch upstream-release  # 혹은 checkout
  git reset --hard <tag>  # 예시 git reset --hard v2.58.0
  git push origin upstream-release --force
  ```

### 🟡 `develop`

* dotdot의 **주 개발 브랜치**. 모든 기능 개발(feature)은 이 브랜치에서 파생
* upstream-release의 변경사항을 주기적으로 merge하여 upstream 변경과 dotdot 커스터마이징을 통합함.
* CI/CD 자동화
  - EC2 single 서버(single.2dot.ai)에 자동 배포 연동되어 있음(`.github/workflows/deploy-single.yml`)
  - 사내 서버(172.16.0.172)에 연동된 자동 배포도 있으나 잠시 중단중(`.github/workflows-old/deploy-dev.yml`)
  - `docker-compose.yml`, `docker-compose.single.yml`을 사용하여 배포함
* 사용 방법
  ```bash
  git switch develop # 혹은 checkout
  git merge upstream-release
  ```

### 🔴 `main`

* **운영 서버(main) 배포 전용**
* 오직 stable한 develop 변경사항만 merge됨. 직접 commit 금지. 오직 develop에서 검증된 변경사항만 merge 가능.
* CI/CD 자동화
  - EC2 main 서버(2dot.ai)에 자동 배포 연동되어 있음.(`.github/workflows/deploy-main.yml`)
  - `docker-compose.yml`, `docker-compose.main.yml`을 사용하여 배포함
* 사용 방법
  ```
  upstream tag (<v2.xx.x>)← 원본
        ↓ (reset)
  origin/upstream-release ← 순수 미러(절대 수정 금지)
        ↓ (merge)
  origin/develop          ← 여기서 충돌 해결(이후 태그 찍기 권장)
        ↓ (merge)
  origin/main             ← 운영
  ```

<br><br>

## 3. Feature Development Flow

### 기능 개발 절차

1. 이슈 생성

2. `develop`에서 브랜치 생성

   ```bash
   git switch develop
   git pull origin develop
   git switch -c feature/xxxx
   ```

3. 개발 후 PR 생성(이슈 연동)

4. merge → GitHub Action(single 자동 배포 수행)

<br><br>

## 4. Upstream Sync Flow (CVAT 공식 레포 반영)

CVAT의 새로운 release tag가 나오면 해당 tag 기준으로 upstream을 동기화한다.

```bash
git switch upstream-release
git fetch upstream --tags
git reset --hard v2.58.0(예시버전)
git push origin upstream-release --force

git switch develop
git merge upstream-release
```

develop에서 충돌 해결 후 안정화 → main으로 전달.

**※ upstream-release에서는 절대 충돌을 해결하거나 commit하지 않는다. 충돌 해결은 항상 develop에서만 수행한다. (실수할 경우 reset 및 위 과정 다시 실행하면 ok)**

<br><br>

## 5. Naming Rules

* 기능: `feature/xxx`
* 버그 수정: `fix/xxx`
* 배포 스크립트 등 인프라: `infra/xxx`

<br><br>

## 6. dotdot Tag 관리

* develop 충돌 해결 및 안정화 후 dotdot baseline tag 생성해둘 것
  ```
  git tag dotdot-base-v2.58.0
  git push origin dotdot-base-v2.58.0
  ```
* 즉, cvat release 주기와 동일하게 dotdot baseline tag를 찍어두고 필요할 경우 다음 명령어를 사용해 upstream merge를 분석
* dotdot 커스터마이징 확인
  ```bash
  git diff dotdot-base-v2.58.0
  ```
* upstream 변경 확인
  ```bash
  git diff dotdot-base-v2.58.0 upstream-release
  ```
* merge 충돌 분석
  ```bash
  git log dotdot-base-v2.58.0..develop
  ```