<div align="center">
  <img src="frontend/public/logo.png" alt="구해줘 멍즈 로고" width="144" />
  <h1>🐾 구해줘 멍즈</h1>
  <p><strong>반려견의 증상과 섭취 정보를 바탕으로 응급도와 초기 대처를 안내하는 서비스</strong></p>
  <p><a href="https://gyuwonlee.github.io/dog-emergency-care/">시연 영상 보기</a></p>
</div>

<h2 align="center">프로젝트 소개</h2>

보호자가 반려견의 증상, 발생 시점, 섭취가 의심되는 음식이나 물질을 입력하면 AI 응급 체크 결과를 확인할 수 있습니다. 체크 결과는 수의사에게 전달할 PDF 리포트로 저장할 수 있습니다. 주변 동물병원 검색, 음식 안전 검색, 응급처치 영상, 사례 공유와 케어 기록도 한곳에서 제공합니다.

<h2 align="center">서비스 화면</h2>

<p align="center">
  <a href="assets/readme/dashboard.jpg"><img src="assets/readme/dashboard.jpg" alt="구해줘 멍즈 메인 화면" width="780" /></a>
</p>

<div align="center">

| AI 응급 체크 | 수의사 전달용 리포트 |
| :---: | :---: |
| <a href="assets/readme/emergency-check.jpg"><img src="assets/readme/emergency-check.jpg" alt="증상 입력과 응급 체크 결과" width="390" /></a> | <a href="assets/readme/vet-report.jpg"><img src="assets/readme/vet-report.jpg" alt="응급 체크 이력과 수의사 전달용 PDF" width="390" /></a> |

</div>

<details>
<summary>화면 더 보기 · 병원 지도, 응급처치 영상, 케어 기록</summary>

<div align="center">

| 주변 동물병원 | 응급처치 영상 |
| :---: | :---: |
| <a href="assets/readme/hospitals.jpg"><img src="assets/readme/hospitals.jpg" alt="주변 동물병원 지도와 검색 결과" width="390" /></a> | <a href="assets/readme/first-aid-videos.jpg"><img src="assets/readme/first-aid-videos.jpg" alt="응급처치 영상 검색과 분류" width="390" /></a> |

</div>

<div align="center">

| 케어 기록 |
| :---: |
| <a href="assets/readme/care-calendar.jpg"><img src="assets/readme/care-calendar.jpg" alt="반려견별 관리 기록 달력" width="390" /></a> |

</div>

</details>

<h2 align="center">주요 기능</h2>

<div align="center">

| 기능 | 제공 내용 |
| :--- | :--- |
| AI 응급 체크 | 증상과 섭취 의심 물질을 바탕으로 응급도와 초기 대처를 안내합니다. |
| 응급 체크 리포트 | 이전 체크 결과를 조회하고 수의사 전달용 PDF를 내려받습니다. |
| 음식 안전 | 식품별 위험도와 급여 방법을 검색합니다. |
| 동물병원 지도 | 가까운 병원을 찾고 야간·응급 필터와 카카오 길찾기를 이용합니다. |
| 응급처치 영상 | 영상 검색, 리뷰, 찜을 지원하며 마이페이지에서 찜한 영상을 모아 봅니다. |
| 응급 사례 게시판 | 사례를 공유하고 댓글·답글·팔로우로 소통합니다. |
| 반려견과 케어 기록 | 여러 반려견의 정보를 등록·수정·삭제하고, 반려견별 기록과 일정을 달력에서 관리합니다. |
| 회원·프로필 | 회원 가입, 로그인, JWT 인증과 프로필 관리를 지원합니다. |

</div>

<h2 align="center">기술 스택</h2>

<div align="center">

| 영역 | 기술 |
| :--- | :--- |
| Frontend | Vue 3, Vue Router, Pinia, Axios, Vite |
| Backend | Java 17, Spring Boot 3.5.0, Spring Security, JWT, MyBatis, Spring AI |
| DB | MySQL, H2(백엔드 테스트) |
| PDF | Openhtmltopdf |

</div>

<h2 align="center">프로젝트 구조</h2>

```text
.
├── src/main/java/com/ssafy/rescuemungz
│   ├── auth
│   ├── user
│   ├── pet
│   ├── emergencycheck
│   ├── emergencyvideo
│   ├── foodsafety
│   ├── hospital
│   └── caseboard
├── src/main/resources
│   ├── application.properties
│   ├── schema.sql
│   ├── data.sql
│   └── static
├── frontend
│   ├── src
│   ├── package.json
│   └── vite.config.js
└── docs
```

<h2 align="center">로컬 실행</h2>

### 환경 변수

로컬 실행 전 `.env.example`을 복사해 프로젝트 루트에 `.env`를 만듭니다.

```powershell
Copy-Item .env.example .env
```

`.env`는 `.gitignore`에 포함되어 있으므로 GitHub에 올라가지 않습니다. 실제 DB 계정, 비밀번호, API 키는 `.env`에만 작성하세요.

즉, MySQL URL, username, password는 코드에 고정하지 않고 `.env` 또는 실행 환경 변수에서만 가져옵니다.

### DB 준비

MySQL에서 사용할 데이터베이스와 사용자를 준비합니다. 사용자명과 비밀번호는 본인 환경에 맞게 바꾸고, 같은 값을 `.env`에 입력합니다.

```sql
CREATE DATABASE IF NOT EXISTS rescue_mungz
DEFAULT CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

CREATE USER IF NOT EXISTS 'your_mysql_username'@'localhost'
IDENTIFIED BY 'your_mysql_password';

GRANT ALL PRIVILEGES ON rescue_mungz.* TO 'your_mysql_username'@'localhost';
FLUSH PRIVILEGES;
```

초기 데이터 입력이 필요하면 `.env`에서 다음 값을 설정한 뒤 백엔드를 실행합니다.

```properties
SQL_INIT_MODE=always
```

초기 데이터 입력 후에는 중복 삽입을 피하기 위해 다시 `never`로 두는 것을 권장합니다.

```properties
SQL_INIT_MODE=never
```

### Backend 실행

```powershell
.\mvnw.cmd spring-boot:run
```

- API 서버: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui.html`

### Frontend 실행

```powershell
cd frontend
npm ci
npm run dev
```

- Vite 개발 서버: `http://localhost:5173`
- 개발 서버는 `/api` 요청을 Spring Boot 서버로 프록시합니다.

### Frontend 빌드

```powershell
cd frontend
npm run build
```

빌드 결과는 `src/main/resources/static`에 생성되어 Spring Boot 단독 실행에서도 최신 화면을 제공합니다.

<h2 align="center">테스트</h2>

### Backend

```powershell
.\mvnw.cmd test
```

테스트 환경은 `src/test/resources/application.properties`의 H2 설정을 사용합니다. 이 설정은 테스트 전용이므로 실제 MySQL 접속 정보와 분리되어 있습니다.

### Frontend

```powershell
cd frontend
npm run build
```

<h2 align="center">주요 API</h2>

<details>
<summary>엔드포인트 목록</summary>

### Auth

- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/me`

### Users

- `POST /api/users`
- `GET /api/users/me`
- `PUT /api/users/me`
- `DELETE /api/users/me`
- `POST /api/users/{targetId}/follow`
- `DELETE /api/users/{targetId}/follow`
- `GET /api/users/me/followers`
- `GET /api/users/me/following`

### Pets

- `GET /api/pets`
- `POST /api/pets`
- `GET /api/pets/{id}`
- `PUT /api/pets/{id}`
- `DELETE /api/pets/{id}`

### Emergency Checks

- `POST /api/emergency-checks`
- `GET /api/emergency-checks`
- `GET /api/emergency-checks/{id}`
- `GET /api/emergency-checks/{id}/vet-report`
- `GET /api/emergency-checks/{id}/vet-report/pdf`

### Food Safety

- `GET /api/food-safety?keyword=`
- `GET /api/food-safety/{id}`

### Hospitals

- `GET /api/hospitals`
- `GET /api/hospitals/{id}`
- `POST /api/hospitals/geocode`
- `POST /api/hospitals/sync-hours`

### Emergency Videos

- `GET /api/emergency-videos`
- `POST /api/emergency-videos`
- `PUT /api/emergency-videos/{id}`
- `DELETE /api/emergency-videos/{id}`
- `GET /api/emergency-videos/bookmarks`
- `POST /api/emergency-videos/{id}/bookmark`
- `DELETE /api/emergency-videos/{id}/bookmark`

### Case Board

- `GET /api/case-posts`
- `POST /api/case-posts`
- `GET /api/case-posts/{id}`
- `PUT /api/case-posts/{id}`
- `DELETE /api/case-posts/{id}`
- `GET /api/case-posts/{id}/comments`
- `POST /api/case-posts/{id}/comments`
- `PUT /api/case-comments/{id}`
- `DELETE /api/case-comments/{id}`

</details>

<h2 align="center">보안 메모</h2>

- `.env`는 Git 추적 대상이 아닙니다.
- 공개 저장소에는 `.env.example`처럼 placeholder 값만 올립니다.
- `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`, 외부 API 키는 실제 값이 노출되지 않도록 `.env` 또는 배포 환경 변수로 관리합니다.
- 운영 환경에서는 충분히 긴 `JWT_SECRET`을 반드시 설정하세요.

<h2 align="center">관련 자료</h2>

- [시연 영상](https://gyuwonlee.github.io/dog-emergency-care/)
- [유스케이스 다이어그램](docs/Use-Case%20diagram.png) · [전체 ERD](docs/ERD/ERD_full.png)
- [데이터셋과 응급 체크 규칙](docs/dataset/)
