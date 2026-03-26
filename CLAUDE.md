# CLAUDE.md - HCT GMA

## 1. 프로젝트 개요

HCT GMA(Global Marketing & Certification) 관리 시스템 - 인증, 규격, 리스크, 프로젝트, 거래처 등을 통합 관리하는 기업용 웹 애플리케이션

| 항목 | 내용 |
|------|------|
| 기술스택 | Java 17, Spring Boot 2.7.5, Oracle DB, JPA + MyBatis + QueryDSL |
| 프론트 | JSP (WEB-INF/views), CKEditor, JavaScript, Bootstrap |
| 인프라 | WAR 배포 (외부 Tomcat), 프로파일 기반 환경 분리 (local/dev/prd) |
| 포트 | 8084 (전 환경 공통) |

### 디렉토리 구조
```
/
├── src/main/java/kr/co/dmonster/
│   ├── GmaApplication.java             # Spring Boot 진입점
│   ├── config/                         # Security, QueryDSL, MyBatis, Swagger 설정
│   │   └── security/                   # JWT, Permission, XSS 필터
│   ├── controller/
│   │   ├── api/                        # REST API 컨트롤러 (/gma/api/*)
│   │   └── view/                       # JSP 뷰 컨트롤러
│   ├── service/                        # 비즈니스 로직
│   ├── entity/                         # JPA 엔티티
│   ├── repository/                     # JPA Repository + QueryDSL QueryRepository
│   ├── mapper/                         # MapStruct DTO 매퍼
│   ├── model/                          # DTO / 요청·응답 객체
│   └── common/                         # 공통 유틸, 예외 처리, 에러코드
├── src/main/resources/
│   ├── application.yml                 # 프로파일별 설정
│   ├── logback-spring.xml              # 로그 설정
│   └── mapper/                         # MyBatis XML 매퍼
├── src/main/webapp/WEB-INF/views/      # JSP 뷰 (132개)
│   ├── inc/                            # 공통 레이아웃/헤더/푸터
│   ├── mng/                            # 관리자 페이지
│   └── client/                         # 클라이언트 페이지
└── build.gradle
```

---

## 2. 명령어

### 환경 실행
```bash
# 빌드 (WAR 생성)
./gradlew bootWar

# 로컬 실행 (Spring Boot 내장 서버)
./gradlew bootRun --args='--spring.profiles.active=local'

# 로그 확인
tail -f logs/gma.log
```

### 빌드 / 테스트
```bash
# 빌드
./gradlew bootWar
# 결과물: build/libs/gma.war

# 테스트
./gradlew test

# 린트 / 컴파일 체크
./gradlew compileJava

# QueryDSL Q클래스 생성
./gradlew compileQuerydsl
```

### DB 접속
```bash
# Oracle DB 접속 정보는 application.yml의 ENC(...)로 암호화되어 있음
# Jasypt 복호화 키는 환경변수 또는 실행 인자로 전달
./gradlew bootRun --args='--spring.profiles.active=local --jasypt.encryptor.password=<key>'
```

---

## 3. 개발 규칙

### 파일 명명 규칙
- `*Controller.java` : REST API 또는 뷰 컨트롤러
- `*Service.java` : 비즈니스 로직
- `*Entity.java` : JPA 엔티티 (테이블 매핑)
- `*Repository.java` : Spring Data JPA 기본 CRUD
- `*QueryRepository.java` : QueryDSL 복잡 쿼리
- `*Model.java` : DTO (내부 중첩 클래스로 Req/Res 구분)
- `*EntityMapper.java` : MapStruct 매퍼 (Entity ↔ DTO)
- `*Mapper.xml` : MyBatis XML 매퍼 (`/resources/mapper/`)

### Include / Import 패턴
```jsp
<%-- JSP 공통 include --%>
<%@ include file="/WEB-INF/views/inc/header.jsp" %>
<%@ include file="/WEB-INF/views/inc/footer.jsp" %>
```
```java
// 서비스 계층 의존성 주입 (생성자 주입 권장)
@RequiredArgsConstructor
@Service
public class UserService {
    private final UserRepository userRepository;
    private final UserQueryRepository userQueryRepository;
}
```

### DB 접근 패턴
```java
// 테이블명: *_tb (예: user_tb, project_tb)
// PK: *_id (UUID 40자, 예: user_id, project_id)
// 공통 감사 필드: created_date, updated_date (@EntityListeners(AuditingEntityListener))

// 1. 단순 CRUD → JpaRepository
userRepository.findById(userId);
userRepository.save(userEntity);

// 2. 복잡 조회 → QueryDSL (QueryRepository)
userQueryRepository.findByCondition(searchDto);

// 3. 통계/복잡 SQL → MyBatis XML 매퍼
userMapper.selectUserStatistics(params);
```

### 응답 패턴
```java
// 성공 응답
return ResponseEntity.ok(RestResponse.success(data));

// 생성 응답
return ResponseEntity.status(HttpStatus.CREATED).body(RestResponse.success(data));

// 에러 응답 (GlobalExceptionHandler에서 처리)
throw new CustomException(ErrorCode.USER_NOT_FOUND);
```
```json
// 응답 형식 (RestResponse<T>)
{
  "isSuccess": true,
  "code": "200",
  "message": "성공",
  "count": 1,
  "data": {}
}
```

---

## 4. 보안 규칙 (필수)

### 4-1. SQL Injection 방지
- JPA / QueryDSL 파라미터 바인딩 필수. 문자열 직접 삽입 금지
- MyBatis XML에서 `${}` 대신 `#{}` 사용

```java
// 금지
String query = "SELECT * FROM user_tb WHERE login_id = '" + loginId + "'";

// 필수 - JPA
userRepository.findByLoginId(loginId);

// 필수 - QueryDSL
queryFactory.selectFrom(user).where(user.loginId.eq(loginId));

// 필수 - MyBatis
// #{loginId} 사용 (${loginId} 금지)
```

### 4-2. XSS 방지
- `XssEscapeServletFilter` (lucy-xss-servlet)가 모든 요청 파라미터 자동 이스케이프 처리
- JSP 출력 시 JSTL `<c:out>` 또는 `fn:escapeXml()` 사용
- `HtmlCharacterEscapes`를 통한 JSON 응답 이스케이프

```jsp
<%-- 금지 --%>
${param.name}

<%-- 필수 --%>
<c:out value="${param.name}"/>
${fn:escapeXml(param.name)}
```

### 4-3. CSRF 방지
- Spring Security CSRF 비활성화 (Stateless JWT 방식 사용)
- API 요청 시 Authorization 헤더에 JWT 토큰 필수

```javascript
// API 요청 시 토큰 포함 필수
fetch('/gma/api/...', {
  headers: { 'Authorization': 'Bearer ' + accessToken }
});
```

### 4-4. 인증 & 인가
- 모든 API 엔드포인트는 JWT 필터에서 서버 측 인증 처리
- Spring Security `@antMatchers`로 역할 기반 접근 제어

```java
// 역할 체계
ROLE_ADMIN  → 관리자 (전체 접근)
ROLE_USER   → HCT 직원 (일반 접근)
ROLE_CLIENT → 고객사 담당자 (제한적 접근)

// 보호된 엔드포인트
/gma/api/admin/**  → ROLE_ADMIN
/gma/api/user/**   → ROLE_USER or ROLE_ADMIN
/gma/api/clients/** → ROLE_CLIENT or ROLE_ADMIN
```

### 4-5. 파일 업로드
- 업로드 파일은 랜덤 파일명으로 저장 (`FileUtils.java` 사용)
- 허용 확장자 화이트리스트 적용 필수
- 업로드 경로는 `application.yml`에서 환경별로 관리

```java
// FileUtils 사용
String savedPath = fileUtils.saveFile(multipartFile, uploadDir);

// 허용 확장자 예시
['jpg', 'jpeg', 'png', 'gif', 'pdf', 'xlsx', 'xls', 'zip']
```

### 4-6. 비밀번호
- BCryptPasswordEncoder 사용, 평문 저장/비교 금지

```java
// 금지
user.getPassword().equals(inputPassword)

// 필수
passwordEncoder.matches(inputPassword, user.getPassword())
passwordEncoder.encode(rawPassword)
```

### 4-7. 시크릿 관리
- 모든 민감 정보는 `application.yml`에서 Jasypt `ENC(...)` 암호화 처리
- 코드에 하드코딩 금지, `.env` 또는 `application-secret.yml` 사용
- JWT secret key는 환경별 변수로 관리

### 4-8. 에러 처리
- `GlobalExceptionHandler`가 모든 예외를 처리 (스택트레이스 노출 금지)
- 운영(prd) 프로파일에서 로그 레벨 ERROR로 제한
- 에러 코드는 `ErrorCode` Enum으로 중앙 관리

---

## 5. 금지 사항 체크리스트

- [ ] 사용자 입력을 SQL 문자열에 직접 삽입
- [ ] `${}` MyBatis 바인딩으로 사용자 입력 처리
- [ ] JSP에서 `${param.*}` 직접 출력 (XSS)
- [ ] 인증 체크 없는 처리 엔드포인트
- [ ] 평문 비밀번호 저장
- [ ] `application.yml` 비밀번호/API키 하드코딩
- [ ] `.env` / 시크릿 파일 Git 커밋
- [ ] 운영 환경 상세 에러(스택트레이스) 노출
- [ ] 파일 업로드 시 원본 파일명 그대로 저장
- [ ] `dangerouslySetInnerHTML` / `v-html` 무분별 사용

---

## 6. 코드 패턴 (프로젝트별)

### REST API 컨트롤러
```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/gma/api/users")
public class UserController {

    private final UserService userService;

    @GetMapping("/{userId}")
    public ResponseEntity<RestResponse<UserModel.Res>> getUser(
            @PathVariable String userId) {
        return ResponseEntity.ok(RestResponse.success(userService.getUser(userId)));
    }

    @PostMapping
    public ResponseEntity<RestResponse<UserModel.Res>> createUser(
            @RequestBody @Valid UserModel.CreateReq req) {
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(RestResponse.success(userService.createUser(req)));
    }
}
```

### 서비스 레이어
```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class UserService {

    private final UserRepository userRepository;
    private final UserQueryRepository userQueryRepository;
    private final UserEntityMapper userEntityMapper;

    public UserModel.Res getUser(String userId) {
        UserEntity user = userRepository.findById(userId)
                .orElseThrow(() -> new CustomException(ErrorCode.USER_NOT_FOUND));
        return userEntityMapper.toRes(user);
    }

    @Transactional
    public UserModel.Res createUser(UserModel.CreateReq req) {
        UserEntity user = userEntityMapper.toEntity(req);
        return userEntityMapper.toRes(userRepository.save(user));
    }
}
```

### 엔티티 패턴
```java
@Entity
@Table(name = "example_tb")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@EntityListeners(AuditingEntityListener.class)
public class ExampleEntity {

    @Id
    @Column(name = "example_id", length = 40)
    private String exampleId;

    @Column(name = "name", length = 100)
    private String name;

    @CreatedDate
    @Column(name = "created_date", updatable = false)
    private LocalDateTime createdDate;

    @LastModifiedDate
    @Column(name = "updated_date")
    private LocalDateTime updatedDate;
}
```

### QueryDSL 패턴
```java
@Repository
@RequiredArgsConstructor
public class UserQueryRepository {

    private final JPAQueryFactory queryFactory;

    public List<UserEntity> findByCondition(UserModel.SearchReq req) {
        return queryFactory
                .selectFrom(user)
                .where(
                    eqType(req.getType()),
                    containsName(req.getName())
                )
                .offset(req.getOffset())
                .limit(req.getLimit())
                .fetch();
    }

    private BooleanExpression eqType(Integer type) {
        return type != null ? user.type.eq(type) : null;
    }
}
```

---

## 7. 참조 문서

| 파일 | 내용 |
|------|------|
| `src/main/resources/application.yml` | 프로파일별 전체 설정 (DB, JWT, 파일경로, 메일 등) |
| `src/main/java/.../config/SecurityConfig.java` | Spring Security 설정, 엔드포인트 권한 매핑 |
| `src/main/java/.../common/ErrorCode.java` | 전체 에러 코드 목록 |
| `src/main/java/.../model/response/RestResponse.java` | API 응답 공통 래퍼 클래스 |
| `src/main/resources/mapper/` | MyBatis XML 매퍼 모음 |
