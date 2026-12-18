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
- war 파일이름이 곧 contect path 인 것에 주의
  - myapp.war // http://{서버}:8080/myapp
  - `ROOT.war` 는 특수하게 경로없음으로 서비스 (http://{서버}:8080/) 
  - https://tomcat.apache.org/tomcat-10.1-doc/config/context.html
- 톰캣이 이미 구동중인 경우 `autoDeploy=true` 가 default 이므로 새 war 를 감지해서 자동 배포됨

## Reference
- https://docs.spring.io/spring-boot/how-to/deployment/traditional-deployment.html
- https://tomcat.apache.org/tomcat-10.1-doc/deployer-howto.html

