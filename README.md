# HCT GMA

> **HCT GMA(Global Marketing & Certification)** 통합 관리 시스템
> 인증, 규격, 리스크, 프로젝트, 거래처 정보를 통합 관리하는 기업용 웹 애플리케이션

---

## 기술 스택

| 구분 | 기술 |
|------|------|
| Language | Java 17 |
| Framework | Spring Boot 2.7.5 |
| Security | Spring Security + JWT (JJWT 0.9.1) |
| ORM | JPA (Hibernate 5.4) + MyBatis 2.1.4 + QueryDSL 5.0.0 |
| Database | Oracle DB |
| View | JSP + JSTL |
| Build | Gradle |
| 기타 | Apache POI (Excel), MapStruct, Jasypt (설정 암호화) |

---

## 시스템 요구사항

- Java 17+
- Gradle 7+
- Oracle Database
- Tomcat (WAR 배포 시)

---

## 빠른 시작

### 1. 저장소 클론

```bash
git clone https://github.com/sooo0o0o/GMA.git
cd GMA
```

### 2. 환경 설정

`src/main/resources/application.yml`에서 프로파일별 설정을 확인합니다.
Jasypt 암호화 키가 필요하며, 실행 시 인자로 전달합니다.

```bash
# 로컬 개발 환경
./gradlew bootRun --args='--spring.profiles.active=local --jasypt.encryptor.password=<암호화키>'
```

### 3. 빌드

```bash
# WAR 파일 생성
./gradlew bootWar

# 결과물 위치
# build/libs/gma.war
```

### 4. 접속

```
http://localhost:8084/gma
```

---

## 프로젝트 구조

```
src/
├── main/
│   ├── java/kr/co/dmonster/
│   │   ├── GmaApplication.java       # 메인 클래스
│   │   ├── config/                   # 설정 (Security, QueryDSL, MyBatis 등)
│   │   ├── controller/
│   │   │   ├── api/                  # REST API (/gma/api/*)
│   │   │   └── view/                 # JSP 뷰 컨트롤러
│   │   ├── service/                  # 비즈니스 로직
│   │   ├── entity/                   # JPA 엔티티
│   │   ├── repository/               # 데이터 접근 레이어
│   │   ├── mapper/                   # DTO 매퍼 (MapStruct)
│   │   ├── model/                    # DTO / 요청·응답 객체
│   │   └── common/                   # 공통 유틸, 예외 처리
│   └── resources/
│       ├── application.yml           # 애플리케이션 설정
│       ├── mapper/                   # MyBatis XML 매퍼
│       └── static/                   # 정적 리소스 (CSS, JS, 이미지)
└── main/webapp/WEB-INF/views/        # JSP 뷰 템플릿
```

---

## 주요 기능

| 모듈 | 설명 |
|------|------|
| 사용자 관리 | HCT 직원 / 고객사 담당자 / 관리자 계정 관리 |
| 거래처 관리 | 고객사, 대리점, 국내 대리점, 담당자 관리 |
| 프로젝트 관리 | 프로젝트 생성 및 진행 현황 추적 |
| GMA DB | 인증, 규격, 규정 데이터베이스 |
| 리스크 관리 | 리스크 등록 및 모니터링 |
| 통계 | 프로젝트·인증 현황 통계 |
| 공지사항 | 시스템 공지 및 알림 |

---

## API

- Swagger UI: `http://localhost:8084/gma/swagger-ui.html`
- API 문서: `http://localhost:8084/gma/v3/api-docs`

### 인증 방식

JWT Bearer Token 방식

```http
Authorization: Bearer <accessToken>
```

| 토큰 | 유효기간 |
|------|----------|
| AccessToken | 24시간 (dev), 3시간 (prd) |
| RefreshToken | 4주 |

### 응답 형식

```json
{
  "isSuccess": true,
  "code": "200",
  "message": "성공",
  "count": 1,
  "data": {}
}
```

---

## 환경 프로파일

| 프로파일 | 용도 |
|----------|------|
| `local` | 로컬 개발 (Windows 경로 기반) |
| `dev` | 개발 서버 |
| `prd` | 운영 서버 (https://www.hctdb.com/gma) |

---

## 역할 체계

| 역할 | 대상 | 접근 범위 |
|------|------|----------|
| `ROLE_ADMIN` | 시스템 관리자 | 전체 |
| `ROLE_USER` | HCT 직원 | 업무 전반 |
| `ROLE_CLIENT` | 고객사 담당자 | 제한적 |
