# Fit Dining — 문장으로 찾는 장소 추천과 모임 장소 정하기

> SSAFY 15기 자율 프로젝트 · 6인 · 2026.10.12–2026.11.18(서비스 종료)

"조용하고 분위기 좋은 카페"처럼 원하는 장소를 문장으로 검색하면, 취향에 맞는 곳을 추천 이유와 함께 보여 주는 웹 서비스(PWA)입니다.

- **추천 검색** — 문장을 해석해 강남, 역삼 일대 장소 300곳 중 취향에 맞는 곳을 점수와 이유와 함께 추천합니다.
- **리뷰** — 장소 리뷰를 사진과 함께 작성, 수정, 삭제하고 신고합니다.
- **모임 추천** — 친구들이 링크로 남긴 취향을 모아 모두에게 맞는 장소 후보를 추천하고, 투표로 정합니다.

## 화면

| 문장으로 검색한 결과 | 모임 추천 결과 |
| --- | --- |
| <img src="docs/screenshots/01-search.png" width="260" alt="문장으로 검색한 결과 화면"> | <img src="docs/screenshots/02-meetup.png" width="260" alt="모임 추천 결과 화면"> |

## 1. 왜 만들었나

원하는 장소의 분위기와 조건은 키워드보다 문장으로 떠오릅니다. 친구 모임의 장소는 보통 한 사람이 혼자 후보를 찾아 단톡방에 올리고, 친구들의 조건은 기억에 의존합니다.

Fit Dining에서는 **문장으로 찾고 → 리뷰로 확인하고 → 모임은 모두의 취향으로 정합니다.**

1. 원하는 장소를 문장으로 검색하면 AI가 문장을 해석해 후보를 고르고 점수와 이유를 붙입니다.
2. 장소 상세에서 다른 사람의 리뷰와 사진을 보고 내 리뷰를 남깁니다.
3. 모임장이 링크를 만들면 친구들이 로그인 없이 각자 취향을 남기고, 추천된 후보에 투표해 장소를 확정합니다.

## 2. Key Features

| 영역 | 기능 |
| --- | --- |
| 추천 검색 | 문장 해석, 후보 선별, 점수와 추천 이유, 장소 정보와 영업 상태 |
| 장소 | 장소 카탈로그와 상세, 북마크, 최근 검색 기록 |
| 리뷰 | 작성, 목록, 수정, 삭제, 신고, 사진 첨부(presigned URL), 장소당 중복 리뷰 방지 |
| 모임 추천 | 링크로 참여(비회원 가능), 취향 수집, 비동기 추천 계산, 투표와 확정, 링크 미리보기 |
| 계정 | 세션 로그인, 온보딩 취향 설정, 회원 탈퇴 |

## 3. Tech Stack

| 계층 | 기술 |
| --- | --- |
| 웹 | ![Next.js 16](https://img.shields.io/badge/Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React 19](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=20232A) ![TanStack Query](https://img.shields.io/badge/TanStack%20Query%205-FF4154?style=flat-square&logo=reactquery&logoColor=white) ![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white) |
| 백엔드 | ![Java 21](https://img.shields.io/badge/Java%2021-A55718?style=flat-square) ![Spring Boot 4.1](https://img.shields.io/badge/Spring%20Boot%204.1-427B19?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-427B19?style=flat-square&logo=springsecurity&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-B52325?style=flat-square&logo=flyway&logoColor=white) |
| AI | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-007F73?style=flat-square&logo=fastapi&logoColor=white) ![Modal](https://img.shields.io/badge/Modal%20(임베딩%20GPU)-3FA535?style=flat-square) ![LLM](https://img.shields.io/badge/LLM-463488?style=flat-square) |
| 데이터 | ![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL%2016-4169A1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Garage](https://img.shields.io/badge/Garage%20(S3%20호환)-59666C?style=flat-square) |
| 인프라 / CI | ![Docker Compose](https://img.shields.io/badge/Docker%20Compose-1866B5?style=flat-square&logo=docker&logoColor=white) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white) ![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white) |
| 테스트 | ![JUnit 5](https://img.shields.io/badge/JUnit%205-A22C39?style=flat-square&logo=junit5&logoColor=white) ![Mockito](https://img.shields.io/badge/Mockito-59666C?style=flat-square) ![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=flat-square) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) |

## 4. Architecture

```mermaid
flowchart LR
    User["브라우저(PWA)"] --> Proxy["Caddy"]
    Proxy -->|"웹 화면"| FE["Next.js"]
    Proxy -->|"/api"| BE["Spring Boot"]
    Proxy -->|"사진 업로드"| S3[("사진 저장소 · Garage")]
    BE --> DB[("PostgreSQL")]
    BE --> Redis[("Redis")]
    BE -->|"사진 복사, 삭제"| S3
    BE -->|"추천 검색, 모임 추천"| AI["FastAPI"]
    AI --> GPU["Modal · 임베딩"]
    AI --> LLM["LLM"]
    AI --> DB
```

- **Spring Boot**가 세션 인증과 CSRF, 리뷰와 모임 같은 사용자 데이터를 맡습니다. 추천이 필요한 요청은 내부 AI API로 전달합니다.
- **FastAPI**는 문장 해석, 후보 선별, 점수와 추천 이유를 처리합니다. 모임 추천은 참여자의 취향을 모아 같은 검색 로직으로 계산합니다.
- **사진**은 브라우저가 presigned URL로 저장소에 직접 올리고, 서버는 리뷰를 등록할 때 크기와 형식을 확인해 옮깁니다.

[기능별 설계 문서와 결정 기록](docs/specs) · [인프라 구성](docs/infra)

## 이민재(minjae5024) 담당

리뷰 기능(1차 MVP)을 맡았고, 모임 추천(2차 MVP)을 PRD 초안부터 배포까지 맡았습니다. 모임 추천의 AI 검색(해석, 후보, 점수)은 팀원 코드를 썼습니다.

| 영역 | 경로 |
|---|---|
| 서버 | `be/src/main/java/kr/co/fitdining/api/review`, `be/src/main/java/kr/co/fitdining/api/meetup`과 각 테스트 |
| 화면 | `fe/src/domains/review`, `fe/src/domains/meetup` |
| 설계 문서와 결정 기록 | `docs/specs/review`, `docs/specs/meetup` |

| 커밋 | 내용 |
|---|---|
| `b6e69a4` | 리뷰 사진 수정, 삭제의 저장소 호출을 트랜잭션 밖으로 이동 |
| `dc3c509` | 화면이 받은 사진 목록(`basePhotos`)으로 낡은 수정 화면을 409로 막음 |
| `fb339b0` | 리뷰 영속성 테스트 속도 개선과 중복 테스트 삭제 |
| `b930bc3` | 모임 계산의 임베딩 호출 수정(배포 다음 날 검토로 찾음) |
