# 부모사랑재가센터 사이트 + NestJS API

GitHub 저장소 하나에 방문요양 안내 사이트와 NestJS 백엔드를 각각 두는 준비용 구조입니다.

```text
web/   사이트 정적 파일
api/   NestJS API
```

## 먼저 확인할 점

- `web/public`은 센터 개설 준비 안내 사이트입니다. 전화번호·운영시간·개설일은 확정 전이라 표시하지 않았습니다.
- 현재 NestJS API에는 상태 확인용 `GET /api/health`만 있습니다.
- 온라인 상담 접수와 개인정보 저장은 아직 구현되어 있지 않습니다.

## GitHub에 저장

GitHub에서 빈 저장소를 만든 뒤 이 폴더에서 아래 명령을 실행합니다.

```bash
git init
git add .
git commit -m "부모사랑재가센터 사이트와 NestJS API 시작"
git branch -M main
git remote add origin https://github.com/<계정명>/<저장소명>.git
git push -u origin main
```

## Vercel 배포

같은 GitHub 저장소를 Vercel에서 두 개의 프로젝트로 연결합니다.

### 1. 안내 사이트

- Root Directory: `web`
- Framework Preset: `Other`
- Build Command: 비워 둠
- Output Directory: `public`
- Install Command: 비워 둠

### 2. NestJS API

- Root Directory: `api`
- Framework Preset: `NestJS` 또는 자동 감지
- 프로젝트의 표준 `src/main.ts` 진입점을 유지합니다.
- 배포 후 API 기본 주소의 `/api/health`에서 상태 응답을 확인합니다.
- 나중에 웹사이트에서 API를 호출할 때 `FRONTEND_ORIGIN` 환경변수에 웹사이트의 정확한 Origin을 설정합니다.

Vercel은 GitHub 저장소의 프로젝트별 Root Directory 설정을 지원하고, NestJS 앱을 Vercel Function으로 배포할 수 있습니다. 배포 시점의 Vercel 프로젝트 설정과 Node.js 런타임을 확인하세요.

## 로컬 실행

안내 사이트는 `web/public/index.html`을 정적 호스팅으로 열어 확인합니다. API는 Node.js 설치 후 `api` 폴더에서 `npm install`, `npm run start:dev`를 실행합니다.

## 다음 개발 단계

온라인 문의 기능을 추가하기 전에 문의 항목, 개인정보 수집·이용 동의, 보유기간·파기 기준, 관리자 인증과 권한을 먼저 확정합니다. 문의 API 예시 경로는 `POST /api/inquiries`이며, 구현 전까지 프런트엔드에는 제출 폼을 연결하지 않습니다.
