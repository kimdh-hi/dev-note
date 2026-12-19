# BOM

## BOM (Bill of Materials)
- `spring-boot-starter-webmvc` 의존성 하나를 추가하는 경우 실제는 n개 라이브러리가 내려받아짐
  - spring-webmvc
  - jackson-databind
  - tomcat-embed-core
  - ...
- 내가 명시한 의존성(직접 의존성) 외에 딸려 오는 것을 전이 의존성이라 함
- 여러 의존성을 요구하는 경우 각 의존성의 전이 의존성이 동일 라이브러리에 대한 다른 버전을 요구할 수 있음
  - A의존성은 jackson-databind 2.17를 B의존성은 jackson-databind 2.19를 요구
- 빌드 도구는 둘 중 하나만 골라야 하고, 고른 버전이 다른 라이브러리와 맞지 않으면 런타임에 에러 발생
  - maven: 의존성 트리에서 가까운 쪽이 우선
  - gradle: 높은 버전이 우선 (전이 의존성에 한하여)
  - maven + bom, gradle dependency-management 플로그인: BOM 버전이 우선 (전이 의존성에 한하여)
- springboot 사용시 springboot 버전에 따라 테스트 된 의존성 버전들이 명시된 BOM이 기준이 됨
  - maven: https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.0/spring-boot-dependencies-4.2.0.pom
  - gradle: https://docs.spring.io/spring-boot/gradle-plugin/managing-dependencies.html

## gradle springboot bom 적용 방식
- springboot 는 두 개 방식 모두 지원
  - platform 방식이 빌드속도에 이점이 있다고 함.
  - 빌드 속도 외에 순수 gradle 기본 기능만으로 사용된다는 점 등 장점이 있음
  - 단, 아직도 spring initializer 통해 프로젝트 생성시 플러그인 방식으로 생성되고 딱히 더 권장된다는 말은 없는걸로 보아 플러그인 방식 유지하면 될 듯
- dependency-management 플러그인
  - `id("io.spring.dependency-management") version "1.1.7"`
  - boot 플러그인이 BOM을 자동 등록, 모든 configuration(implementation, kapt, testImplementation, developmentOnly...)에 BOM 버전 강제 적용
  - 직접 configuration 에 버전 명시하는 경우 해당 configuration 안에서는 명시한 버전이 사용됨(bom 무시)
  - BOM 버전 강제 적용은 다른 라이브러리가 전이 의존성을 요구할 때에 해당
  - 특정 라이브러리 버전 올릴 때 같은 BOM으로 묶인 같은 계열의 다른 라이브러리는 버전이 안올라갈 수 있으니 extra["xxx"] = "x.x.x" 권장
- platform() 
  - springboot 
  - 직접 등록
  - 선언한 configuration 과 그것을 상속하는 configuration에 적용
  - BOM 버전은 권장값으로만 사용 (강제x)
  - 각 전이의존성이 갖고있는 버전과 BOM 버전까지 참고하여 가장 높은 버전이 우선
  - 단, enforcedPlatform() 의 경우 BOM 버전 강제

```
// dependency-management 플러그인 방식
plugins {
    id("org.springframework.boot") version "3.5.4"
    id("io.spring.dependency-management") version "1.1.7"
}
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    kapt("org.springframework.boot:spring-boot-configuration-processor")
}

// platform() 방식
dependencies {
    val springBootBom = platform(SpringBootPlugin.BOM_COORDINATES)
    implementation(springBootBom)
    kapt(springBootBom)
    developmentOnly(springBootBom)

    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    kapt("org.springframework.boot:spring-boot-configuration-processor")
    developmentOnly("org.springframework.boot:spring-boot-devtools")
}
```

```
// 플러그인 방식 버전 변경 방법
extra["jackson-bom.version"] = "3.2.0"

<properties>
  <jackson-bom.version>3.1.8</jackson-bom.version>
</properties>
...
<dependency>
  <groupId>tools.jackson</groupId>
  <artifactId>jackson-bom</artifactId>
  <version>${jackson-bom.version}</version>
  <type>pom</type>
  <scope>import</scope>
</dependency>

// platform() 방식 (기본적으로 더 높은 버전이 우선되므로 그냥 높은버전으로 선언하면 됨)
dependencies {
    constraints { // constraints {} 는 의존성은 추가하지 않고 해당 라이브러리는 이 버전 이상이라는 조건만 설정
        implementation("tools.jackson.core:jackson-databind:3.2.0")
    }
}

dependencies {
    implementation(platform("tools.jackson:jackson-bom:3.2.0"))
}
```