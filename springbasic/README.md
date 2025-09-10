# Spring Basic - Spring Legacy 6 프로젝트

Spring Framework 6 기반의 레거시 웹 애플리케이션 프로젝트입니다.

## 🚀 기술 스택

### Backend
- **Java**: 17 (LTS)
- **Spring Framework**: 6.1.0
- **Spring MVC**: 6.1.0
- **Maven**: 3.6+ (빌드 도구)

### Frontend
- **JSP**: 3.1.1
- **JSTL**: 3.0.0

### Server
- **Tomcat**: 10+ (서블릿 컨테이너)
- **Jakarta Servlet**: 6.0.0
- **Jakarta Servlet JSP**: 3.1.1

## 📁 프로젝트 구조

```
springbasic/
├── pom.xml                                    # Maven 설정
├── README.md                                  # 프로젝트 문서
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/springbasic/
│   │   │       └── controller/                # Spring MVC 컨트롤러
│   │   │           └── HomeController.java    # 홈 컨트롤러
│   │   └── webapp/
│   │       ├── WEB-INF/
│   │       │   ├── web.xml                    # 웹 애플리케이션 설정
│   │       │   ├── spring/
│   │       │   │   ├── application-context.xml # 루트 컨텍스트 (데이터베이스, 시큐리티 등)
│   │       │   │   └── servlet-context.xml    # 서블릿 컨텍스트 (컨트롤러, 뷰)
│   │       │   └── views/                     # JSP 뷰 파일
│   │       │       └── home.jsp              # 홈 페이지
│   │       └── index.jsp                      # 메인 페이지
│   └── test/                                  # 테스트 코드
└── target/                                    # 빌드 결과물
```

## 🛠️ 사용 방법

### 1. 프로젝트 클론
```bash
git clone <repository-url>
cd springbasic
```

### 2. IDE에서 실행

#### IntelliJ IDEA (Ultimate Edition 권장)

#### Tomcat Server 설정 (권장)**
1. **File → Open** → `springbasic` 폴더 선택
2. **Import Maven Project** 체크 후 OK
3. **Run → Edit Configurations**
4. **+ → Tomcat Server → Local** 선택
5. **Application server**: Tomcat 10+ 설치 경로 지정
6. **Deployment** 탭에서 **+ → Artifact** 선택
7. **springbasic:war exploded** 선택
8. **Run** 버튼 클릭
9. **URL**: http://localhost:8080/

#### Eclipse
1. **File → Import → Maven → Existing Maven Projects**
2. `springbasic` 폴더 선택 후 **Finish**
3. **Servers** 탭에서 **Tomcat 10** 서버 추가
5. 서버 **Start** 후 브라우저에서 접속

## 🔧 설정 파일

### web.xml
- **DispatcherServlet**: Spring MVC 핵심 서블릿
- **ContextLoaderListener**: 루트 컨텍스트 로드
- **CharacterEncodingFilter**: UTF-8 인코딩 설정

### servlet-context.xml
- **컴포넌트 스캔**: `com.example.springbasic` 패키지
- **어노테이션 드리븐**: `@Controller`, `@RequestMapping` 등
- **뷰 리졸버**: JSP 파일을 `/WEB-INF/views/`에서 찾음
- **정적 리소스**: `/resources/**` 경로 지원

### application-context.xml
- **루트 컨텍스트**: 데이터베이스 연결, 시큐리티 설정 등
- **비즈니스 로직**: Service, Repository 빈들 관리

## 📋 주요 페이지
- **홈페이지** (`/`) - 메인 페이지

