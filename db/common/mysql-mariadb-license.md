# mysql, mariadb license

## GPL 라이선스

- GPL(GNU General Public License)
- 자유 소프트웨어 재단(FSF) 가 만든 오픈소스 라이선스
- 핵심 규칙
    - 자유롭게 쓰고, 고치고, 팔아도 된다. 대신 남에게 넘겨줄 때에는 소스코드도 같이 넘겨주고, 받는 사람에게도 같은 자유를 줘야 한다.
- 특징
    - 무료 사용 가능, 개인이든 회사든 비용없이 사용 가능
    - 수정한 버전을 개인이 사용하는 경우 소스 공개 의무없음 (수정한 버전의 소스를 외부에 배포할 때에는 공개 필요)
    - 제한없이 돈 받고 판매 가능
    - 단, 배포시 GPL 코드와 하나의 프로그램으로 결합된 경우 내 소스코드도 넘겨줘야 함
    - GPL은 내 프로그램을 다른 사람에게 넘길 때에만 해당되므로 SaaS에는 해당되지 않음 (SaaS는 AGPL 라이선스 확인 필요)
- 내 소스코드가 GPL 에 묶이는 범위
    - 같은 프로그램으로 합쳐질 때 내 소스코드도 GPL 라이선스에 묶여서 공개 대상이 된다.
    - java 로 예를들면 GPL 라이선스의 jar를 내 classpath 에 넣고 직접 호출하는 경우 이에 해당한다.
    - GPL 라이선스의 mysql 을 동일 서버든, 다른 서버에든 띄어놓고 내 was 가 통신하는 경우 mysql GPL 에 우리 서비스는 묶이지 않는다.
    - 즉, GPL 라이선스의 프로그램과 파이프, 소켓 등으로 통신하는 경우 GPL에 묶이지 않고 같은 메모리 공간을 공유하거나 하나의 실행 파일로 합쳐지는 경우 하나의 프로그램으로 취급되어 GPL 라이선스에 묶인다.

## LGPL 라이선스

- LGPL (GNU Lesser General Public License)
- 자유 소프트웨어 재단(FSF) 가 만든 오픈소스 라이선스
- 라이브러리를 상용(소스 비공개) 프로그램에서도 사용할 수 있게 하기 위함
- 핵심 규칙
    - 라이브러리를 가져다 쓰는 내 코드는 공개하지 않다도 된다. 대신 라이브러리 자체를 고치면 고친 라이브러리는 공개 해야 한다.
- GPL 과의 차이
    - java 로 예를 들면 GPL 의 경우 내 classpath 에 GPL jar 를 넣어 호출하는 경우 내 소스코드도 GPL 로 묶임
    - LGPL jar 를 포함시켜 호출하는 경우 내 소스 자체가 LGPL이 되지 않음
- LGPL 라이브러리를 직접 수정하여 포함시킨 경우 내 소스코드는 공개대상이 되지 않지만, 수정한 LGPL 라이브러리를 공개되어야 함
- GPL 과 LGPL도 동일하게 사내 용도, SaaS 에는 생기는 의무 없고, 고객사에 납품 또는 다운로드 제공 등 시에만 의무가 생김
- spring 측에서 보게 되는 LGPL 라이브러리
    - org.mariadb.jdbc:mariadb-java-client
    - hibernate-core 6.x 이하 (7.0부터는 Apache 2.0)

## mysql license

- mysql 은 듀얼 라이선스
    - GPLv2, 상용 라이선스 두 개 라이선스 제공
- mysql과 자사 소프트웨어를 함께 배포하면서 자사 소스코드를 GPLv2 로 공개하고 싶지 않은 경우 상용 라이선스 사용 필요
    - 상용 라이선스 사용시 GPL 소스공개 의무 없이 자사 소프트웨어 배포 가능

## mariadb license

- GPLv2 라이선스만 제공

## 커넥터 라이선스

- DB 서버는 일반적으로 was와 소켓으로 통신하는 별개 프로그램이므로 내 코드가 mysql/mariadb 라이선스에 묶이지 않음
- 커넥터는 내 코드에서 import 하여 호출하는 라이브러리이므로 was와 하나의 프로그램으로 결합됨 (커넥터 GPL/LGPL 영향받음)

### mysql 커넥터

- Connector/J 등 mysql 커넥터의 기본 라이선스는 GPLv2 이고 GPLv2 와 별개로 Universal FOSS Exception 1.0 이 추가 적용
- Universal FOSS Exception?
    - 오픈소스의 경우 GPL 라이선스가 아니어도 mysql 커넥터 사용 가능
- SaaS의 경우 해당없음

### mariadb 커넥터

- Connector/J 등 mariadb 커넥터의 기본 라이선스는 LGPL 2.1+
- 커넥터 라이브러리를 임의 수정하지 않는 경우 소스코드 공개의무 없음
- SaaS의 경우 해당없음

## Reference

- claude
- https://www.gnu.org/licenses/gpl-faq.html
- https://oss.oracle.com/licenses/universal-foss-exception/
- https://www.mysql.com/about/legal/licensing/oem/
- https://mariadb.com/docs/general-resources/community/community/faq/licensing-questions/licensing-faq