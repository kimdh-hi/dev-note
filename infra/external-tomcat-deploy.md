# 외장톰캣 war 배포

## tomcat 버전 확인
- war가 javax 용인지, jakarta 용인지에 맞춰 tomcat 버전 결정
- tomcat 9 이하 javax.servlet.* 패키지 사용
- Tomcat 10.1 이상 jakarta.servlet.* 패키지 사용

## war 패키징
- `./mvnw clean package`
- 내장톰캣 배포 용도 war 도 외장 톰캣에 배포 가능
  - 외장 톰캣용도로 별도 war 를 빌드할 필요 없음
  - 내장/외장 톰캣 모두 사용 가능한 한 개 war 패키징 가능
- 단, 아래 사항 점검 필요
- 메인 클래스가 SpringBootServletInitializer 를 상속해야 함
  - 외장 톰캣은 main() 을 실행하지 않음
  - 내장톰캣 통해 실행(java -jar) 로 실행하는 경우 springboot 런처 통해 main()가 호출되지만 외장 톰캣은 서블릿 표준에 따라 WebApplicationInitializer 구현체를 찾아 실행
- `spring-boot-starter-tomcat` 을 provided 로 지정
  - 내장톰캣 jar가 WEB-INF/lib-provided로 빠져 외장 톰캣과 충돌 방지
  - `spring-boot-starter-web` 은 내장톰캣이 기본 포함
  - 그대로 빌드시 내장톰캣 jar가 `WEB-INF/lib`에 포함되어 외장 톰캣이 이 jar 를 로드해서 외장 톰캠 자체 라이브러리와 충돌
  - provided 로 지정시 springboot 플러그인이 내장톰캣 jar 를 `WEB-INF/lib-provided`로 분리

```xml
<packaging>war</packaging>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-tomcat</artifactId>
    <scope>provided</scope>
</dependency>
```

## 외장 톰캣에 배포

### war -> 외장톰캣 webapps 이하로 복사
- war 지정: webapps 이하 WAR
- context-path 지정: war 파일 이름
- war 파일이름이 곧 context path 인 것에 주의
  - myapp.war // http://{서버}:8080/myapp
  - `ROOT.war` 는 특수하게 경로없음으로 서비스 (http://{서버}:8080/) 
  - https://tomcat.apache.org/tomcat-10.1-doc/config/context.html
- 톰캣이 이미 구동중인 경우 `autoDeploy=true` 가 default 이므로 새 war 를 감지해서 자동 배포됨
- webapps 경로는 `server.xml` 의 appBase 에 절대경로로 지정 가능
  - default: `{catalina.base}/webapps`
- tomcat 이 배포된 war 실행시 war 동일 경로에 war 파일명으로된 폴더 이하로 war 압축 해제
  - `unpackWARs="true"` (default)

### Context XML 파일 통한 배포
- war 는 webapps 밖 폴더에 두고, 해당 war를 어떤 경로로 띄울지에 대한 xml 파일을 톰캣 설정 폴더에 위치
  - /opt/tomcat/latest/conf/Catalina/localhost/{경로이름}.xml 
- war 파일 이름은 자유 (war 파일이름이 context-path로 되지 않음)
  - Context xml 파일명이 context-path 가 됨.
- 장점 
  - 여러 버전의 war 파일을 두고 context xml 통해 배포 대상 지정 가능
  - war 별 설정을 war 밖에서 관리 가능 (Environment) 

```xml
<Context docBase="/opt/deploy/myapp-1.2.0.war">
    <Environment name="spring.profiles.active" value="prod" type="java.lang.String" />
</Context>
```

### Manager web or Manager API 사용하여 war 업로드
- 결과적으로 webapps 이하에 war 두고 배포하는 것과 동일
- 톰캣 기본 기능인 manager 관리(webapps/manager/) 를 통하거나 manager api 를 통해 war 를 webapps 로 업로드
  - http://{서버}:8080/manager/html
  - manager는 tomcat 에 직접 배포 지시하므로 autoDeploy=false 여도 톰캣 재시작 없이 바로 배포 가능
  - api 는 path 파라미터로 context-path 지정가능하므로 war 파일 이름과 다른 경로로 배포 가능
- web, api 방식 모두 `conf/tomcat-users.xml` 에 계정 생성 선행 필요
  - conf/tomcat-users.xml 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<tomcat-users xmlns="http://tomcat.apache.org/xml"
              xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xsi:schemaLocation="http://tomcat.apache.org/xml tomcat-users.xsd"
              version="1.0">

  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>

  <!-- 웹 콘솔용 (사람이 브라우저로 사용) → http://{서버}:8080/manager/html -->
  <user username="admin" password="강한비밀번호1" roles="manager-gui"/>

  <!-- API용 (curl, CI 도구가 사용) → http://{서버}:8080/manager/text/... -->
  <user username="deployer" password="강한비밀번호2" roles="manager-script"/>

</tomcat-users>
```

### server.xml 에 직접 정의 (비권장)
- `conf/server.xml` 은 tomcat 서버 전체에 대한 설정 파일
  - 한 개 war 에 대한 설정이 아님 (한 개 톰캣에 여러 war 를 서비스하는게 일반적이진 않지만.)
- server.xml은 톰캣 시작시 한 번만 읽히므로 재시작 없이 설정을 반영할 수 없음
  - myapp war 만 수정 필요한 경우 tomcat 자체를 재시작해야 함
  - webapps, context xml 모두 수정된 war 만 tomcat 이 인지해서 재배포 함 (autoDeploy="true" 인 경우)

```xml
<Host name="localhost" appBase="webapps" ...>
    <Context path="/myapp"  docBase="/opt/deploy/myapp-1.2.0.war" />
    <Context path="/admin"  docBase="/opt/deploy/admin-3.0.war" />
</Host>
```

## Reference
- claude
- https://docs.spring.io/spring-boot/how-to/deployment/traditional-deployment.html
- https://tomcat.apache.org/tomcat-10.1-doc/deployer-howto.html

