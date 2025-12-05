## 1. Overview

dotdot 프로젝트는 CVAT 오픈소스를 기반으로 SaaS 형태로 운영되며 다음 3가지 축으로 브랜치를 관리함.

* **Upstream Sync 브랜치(upstream-develop)** — CVAT 공식 레포 업데이트 추종
* **Development 브랜치(develop)** — dotdot 기능 개발 및 통합
* **Production 브랜치(main)** — 운영 환경에 배포되는 안정 버전

목표는 **업스트림 변경과 커스텀 개발을 명확히 분리하면서** 안정적인 배포 흐름(CI/CD)을 유지하는 것

<br><br>

## 2. Branch List & Roles

### 🔵 `upstream-develop`

* CVAT 공식 레포의 `develop` 브랜치를 주기적으로 pull 받아 동기화
* 우리 코드와 충돌을 최소화하기 위해 **순수하게 upstream 추종 전용** 브랜치
* 여기에 직접 commit 절대 금지
* 업데이트 방법
```bash
git switch upstream-develop
git pull upstream develop
```

### 🟡 `develop`

* dotdot의 **주 개발 브랜치**
* 모든 기능 개발(feature)은 이 브랜치에서 파생
* CI/CD 자동화: 사내 서버(172.16.0.172)에 자동 배포 연동되어 있음
* upstream과 동일하게 DB·게이트웨이·리버스 프록시(Traefik)를 포함한 전체 docker compose 환경을 사용함
* upstream-develop의 변화를 주기적으로 merge

```bash
git switch develop
git merge upstream-develop
```

### 🔴 `main`

* **운영 서버(prod) 배포 전용**
* 오직 stable한 develop 변경사항만 merge됨
* CI 자동화: 이미지 빌드 및 AWS ECR 푸시 연동되어 있음(현재 CD는 EC2 서버 접속 후 compose파일 기반 수동 배포)
* DB는 RDS, Reverse Proxy는 ALB, FE는 nginx 포함된 프론트 이미지, BE 등 주요 서비스만 docker로 운영
* 직접 개발 금지

<br><br>

## 3. Workflow Summary (CI/CD)

### ✔ develop push 시

* dev 서버로 자동 배포
* `react_nginx.conf` 사용
* 이미지 태그: `:dev`
* 프로젝트 내 `.github/workflows/deploy-dev` 참고

### ✔ main push 시

* prod 빌드 후 AWS ECR에 push
* `react_nginx.prod.conf` 사용
* 이미지 태그: `:prod`
* 프로젝트 내 `.github/workflows/deploy-prod` 참고

<br><br>

## 4. Feature Development Flow

### 기능 개발 절차

1. `develop`에서 브랜치 생성

   ```bash
   git switch develop
   git pull
   git switch -c feature/xxxx
   ```

2. 개발 후 PR 생성

3. merge → GitHub Action(dev 자동 배포 수행)

<br><br>

## 5. Upstream Sync Flow (CVAT 공식 레포 반영)

업스트림 변경을 가져오고 싶을 때

```bash
git switch upstream-develop
git pull upstream develop

git switch develop
git merge upstream-develop
```

충돌 해결 후 develop에서 안정화 → main으로 전달.

**※ upstream-develop에는 직접 commit 금지 (오직 upstream pull만 허용)**

<br><br>

## 6. Naming Rules

* 기능: `feature/xxx`
* 버그 수정: `fix/xxx`
* 배포 스크립트 등 인프라: `infra/xxx`
* 업스트림 merge: commit에 `_merge_upstream_YYYYMMDD` 포함

<br><br>

## 7. Why this strategy?

이 구조를 채택한 이유 참고

* 업스트림과 dotdot 고유 코드가 섞이는 문제 방지
* 개발/운영 환경 설정 분리 (nginx.conf dev/prod)
* CI/CD 분기 명확화 — 버전별 다른 이미지 빌드 가능
* 불필요한 workflow가 실행되는 혼란 제거
* Fork 기반 SaaS 프로젝트에서 장기 유지보수를 용이하게 함