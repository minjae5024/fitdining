# 핏다이닝(FitDining) 외부 서비스 정보

## 1. 한눈에 보기

| 서비스 | 용도 | 쓰는 곳 | 비용 | 없으면 |
|---|---|---|---|---|
| Google OAuth | 소셜 로그인 | BE | 무료 | 구글 로그인 버튼만 꺼짐 |
| Kakao Login | 소셜 로그인 | BE | 무료 | 카카오 로그인만 꺼짐 |
| NAVER Cloud Platform Maps | 지도 표시 | FE(브라우저) | 무료 한도 내 | 지도 영역만 빔 |
| GMS (SSAFY LLM API) | 검색어 해석, 결과 정렬·추천 이유, 리뷰 추출, 장소 페르소나 | BE, AI | SSAFY 제공 | 규칙·유사도 검색으로 대체 |
| Modal | 임베딩 GPU 서버 | AI | 사용량 과금(크레딧) | AI 검색 503, BE는 키워드 검색으로 대체 |
| Hugging Face | 임베딩 모델 가중치 다운로드 | AI(Modal 이미지 빌드) | 무료(공개 모델) | 이미지 빌드 실패 |
| Gmail SMTP | 가입 인증번호 메일 | BE | 무료 | prod는 BE 기동 거부, dev·local은 로그로 대체 |
| 가비아 | 도메인·DNS | 인프라 | 도메인 연 단위 결제 | 서비스 접속 불가 |
| Let's Encrypt / ZeroSSL | HTTPS 인증서 | Caddy(엣지) | 무료 | HTTPS 불가 |

## 2. 소셜 로그인

두 제공자 모두 같은 규칙을 따른다.

- 키는 제공자마다 `CLIENT_ID`와 `CLIENT_SECRET` 한 쌍이다. 둘 다 있으면 켜지고, 둘 다 없으면 꺼진다. **하나만 있으면 BE가 기동을 거부한다.**
- 콜백 URL은 `https://<호스트>/api/auth/oauth/<제공자>/callback`이다. 호스트는 `AUTH_FRONTEND_ORIGIN`과 같다.
- 등록할 호스트: prod `fitdining.co.kr`, dev `dev.fitdining.co.kr`, 로컬 개발 시 `localhost:3000`.
- 값은 서버 `prod.env` / `dev.env`에 넣는다. 예제 파일에는 넣지 않으며, `REPLACE_ME`가 있으면 배포 preflight가 막는다.

### 2.1 Google

| 항목 | 내용 |
|---|---|
| 가입처 | [Google Cloud Console](https://console.cloud.google.com/) → API 및 서비스 → 사용자 인증 정보 |
| 만들 것 | OAuth 2.0 클라이언트 ID(유형: 웹 애플리케이션), OAuth 동의 화면 |
| 콘솔 설정 | 승인된 리디렉션 URI에 `https://<호스트>/api/auth/oauth/google/callback` |
| 요청 scope | `openid` `email` |
| 환경변수 | `AUTH_GOOGLE_CLIENT_ID` `AUTH_GOOGLE_CLIENT_SECRET` |

### 2.2 Kakao

| 항목 | 내용 |
|---|---|
| 가입처 | [Kakao Developers](https://developers.kakao.com/) → 내 애플리케이션 |
| 만들 것 | 애플리케이션, 카카오 로그인 활성화, 클라이언트 시크릿 |
| 콘솔 설정 | Redirect URI에 `https://<호스트>/api/auth/oauth/kakao/callback`. 클라이언트 시크릿 **사용함(ON)** |
| 동의 항목 | **카카오계정(이메일) 선택 동의를 반드시 켠다.** BE가 항상 `account_email`을 요청하므로 꺼져 있으면 KOE205로 카카오 로그인 전체가 실패한다 |
| 환경변수 | `AUTH_KAKAO_CLIENT_ID`(REST API 키) `AUTH_KAKAO_CLIENT_SECRET` |

## 3. 지도: NAVER Cloud Platform Maps

| 항목 | 내용 |
|---|---|
| 가입처 | [NAVER Cloud Platform 콘솔](https://console.ncloud.com/) → Services → Application Services → Maps |
| 만들 것 | Application 등록(Dynamic Map 선택) → 인증 정보의 Client ID |
| 콘솔 설정 | Web 서비스 URL에 그 환경의 호스트(`https://fitdining.co.kr`, `https://dev.fitdining.co.kr`, 로컬 `http://localhost:3000`) |
| 환경변수 | `NAVER_MAP_CLIENT_ID` (FE `fe-<환경>.env`) |
| 참고 | 브라우저가 쓰는 **공개 값**이라 비밀이 아니다. FE가 `/config.json`의 `naverMapClientId`로 내보낸다. 결제 수단 등록이 필요하며 무료 한도를 넘으면 과금된다 |
| CSP | 지도 출처(`oapi.map.naver.com`, `*.pstatic.net` 등)는 [Caddyfile](../infra/edge/conf/Caddyfile) 허용 목록에 있다. 새 출처를 쓰면 함께 고친다 |

## 4. AI

### 4.1 GMS (SSAFY LLM API)

| 항목 | 내용 |
|---|---|
| 가입처 | SSAFY 제공. 교육생 계정으로 GMS에서 API 키를 발급한다 |
| 쓰는 모델 | `gpt-6-luna`(검색어 해석, 리뷰 추출, 장소 페르소나), `gpt-4o-mini`(그 밖의 공유 기본값) |
| 환경변수 | `GMS_BASE_URL` `GMS_API_KEY` `GMS_ENABLED`(킬스위치) `GMS_DAILY_CALL_BUDGET` `GMS_TIMEOUT_SECONDS` |
| 주의 | AI 쪽 `GMS_BASE_URL`은 공급자 경로까지 적는다: `https://gms.ssafy.io/gmsapi/api.openai.com/v1`. `.../gmsapi`까지만 쓰면 403이 나고 규칙·유사도로 대체된다. `infra/app/ai-env-init.sh`가 BE 값에서 이 형식을 만든다 |

### 4.2 Modal (임베딩 GPU)

| 항목 | 내용 |
|---|---|
| 가입처 | [modal.com](https://modal.com/) (GitHub 계정으로 가입) |
| 만들 것 | Workspace, Environment 3개(`fit-test` `fit-dev` `fit-prod`), 프록시 인증 토큰(Settings → Proxy Auth Tokens) |
| 앱 | `fit-embed`(`ai/server/embed.py`, `POST /embed`), `ai/server/warm.py`(10분마다 실행해 한국 09~21시에만 상시 가동, 2026-11-20까지) |
| GPU | T4 우선, 없으면 L4·A10. 최대 컨테이너 2개, 유휴 600초 후 내려감 |
| 배포 | `uv run modal token new`(최초 1회) → `uv run modal deploy --env fit-dev -m server.embed` (prod는 `--env fit-prod`). 한국어 Windows는 앞에 `PYTHONUTF8=1` |
| 인증 | `requires_proxy_auth=True`. 호출 측은 `Modal-Key`·`Modal-Secret` 헤더로 프록시 토큰을 보낸다 |
| 환경변수 | `EMBED_BASE_URL` `EMBED_KEY` `EMBED_SECRET` (AI `ai-<환경>.env`). 하나라도 비면 AI API `/healthz`와 검색이 503 |
| 비용 | GPU 사용 시간만큼 크레딧이 차감된다. 상시 가동 시간을 늘리면 비용이 늘어난다 |

> `MODAL_BASE_URL` `MODAL_KEY` `MODAL_SECRET`(BE)은 이름만 Modal이다. 실제로는 서버 A 안의 AI API(`http://ai-prod:8000`, `http://ai-dev:8000`)를 가리키고 `MODAL_KEY` `MODAL_SECRET`은 비운다.

### 4.3 Hugging Face

| 항목 | 내용 |
|---|---|
| 용도 | 임베딩 모델 `dragonkue/snowflake-arctic-embed-l-v2.0-ko`를 고정 리비전으로 내려받는다(Modal 이미지 빌드 시) |
| 가입 | 공개 모델이라 계정·토큰 없이 받는다 |

## 5. 메일: Gmail SMTP

| 항목 | 내용 |
|---|---|
| 가입처 | 팀 공용 Google 계정 |
| 준비 | 계정 보안에서 **2단계 인증을 켜고 앱 비밀번호를 발급**한다. 일반 비밀번호로는 로그인되지 않는다 |
| 환경변수 | `SPRING_MAIL_HOST`(`smtp.gmail.com`) `SPRING_MAIL_PORT`(`587`, STARTTLS) `SPRING_MAIL_USERNAME` `SPRING_MAIL_PASSWORD`(앱 비밀번호) `AUTH_MAIL_FROM`(USERNAME과 같은 주소). 보내는 사람 이름은 `핏다이닝` |
| 규칙 | prod는 필수이며 없으면 BE가 기동을 거부한다. `SPRING_MAIL_HOST`를 넣으면 나머지 셋도 모두 있어야 한다. dev·local은 비워 두면 인증번호를 BE 로그에 남긴다 |
| 한도 | Gmail 일일 발송 한도가 있다(일반 계정 약 500통) |


## 6. 도메인·인증서·인프라

| 서비스 | 내용 |
|---|---|
| 가비아 | 도메인 `fitdining.co.kr` 구매·DNS 관리. `fitdining.co.kr`, `dev.fitdining.co.kr`의 A 레코드(TTL 600초) → 서버 A |
| Let's Encrypt / ZeroSSL | Caddy가 자동 발급·갱신한다. 환경변수 `ACME_EMAIL`(알림 메일), `ACME_MODE`(`staging` 또는 `production`) — `edge.env` |

## 7. 환경변수 위치 요약

| 서버 파일(`/etc/fit/`) | 외부 서비스 키 |
|---|---|
| `prod.env`, `dev.env` (BE) | `AUTH_{GOOGLE,KAKAO}_CLIENT_{ID,SECRET}` `SPRING_MAIL_*` `AUTH_MAIL_FROM` `GMS_*` `MODAL_*` |
| `fe-<환경>.env` (FE) | `NAVER_MAP_CLIENT_ID` `POSTHOG_KEY` `POSTHOG_HOST` |
| `ai-<환경>.env` (AI) | `GMS_*` `EMBED_BASE_URL` `EMBED_KEY` `EMBED_SECRET` |
| `edge.env` | `ACME_EMAIL` `ACME_MODE` |
