# actuator 관련 보안 이슈

## 이슈1 - haproxy 에서 actuator 접근 제한했으나 경로 파라미터 통해 우회하여 actuator endpoint 호출

- 기존 /actuator 이하 전부 노출되어 있었으나 haproxy 에서 노출 방어(아래 haproxy 설정 참조)

```
 acl path_env path -m end /actuator/env
 http-request redirect location https://xxx.com/error/404 if path_env
```

### 노출 원인
- `/actuator/env` 경로를 차단했으나 경로 우회
- `/actuator;/env;` 로 우회
- haproxy 는 문자열 그대로 판단에 사용하므로 `-m end /actuator/env` 에 걸리지 않고 통과
- tomcat 은 `;` 뒤 내용을 경로 파라미터로 보고 제거한 뒤 라우팅. 즉, `/actuator/env` 로 처리

```
; URI 표준에서 경로 파라미터 구분자로 사용
- https://www.rfc-editor.org/info/rfc3986/#section-3.3
- `/path1;key1=value1/path2;key2=value2`
- 위와 같은 경우의 경우 `/` 를 기준으로 잘라 경로 세그먼트로 취급
  - `path1;key1=value1`
  - `path2;key2=value2`
- 경로 세그먼트에서 파라미터 구분자로 `;` 가 사용되고 `=` 를 통해 key-value 사용 가능
```

- tomcat 은 경로 파라미터를 파싱하여 URI 로부터 제거하여 그 결과를 라우팅에 사용함

```
위 경로 파라미터로 조작하는 것외에 인코딩하는 것 등 haproxy 가 문자열을 그대로 판단 기준으로 사용하게 되면 이슈 발생 가능
- /%61ctuator/env => a를 %61로 인코딩 하면 haproxy는 문자열 그대로 비교해 통과

```

### haproxy 수정 방안
- `url_dec`: 인코딩 형태를 디코딩
  - 단, `;` 과 같은 것들은 잔존
- `-m sub`: 문자열 포함 여부로 비교 
  - 기존 `-m end /actuator/env` 는 끝나는지 검사하는 경우 `/actuator;/env;` 는 `;`로 끝나므로 조건 매칭안됨
  - 포함여부로 검사시 매칭 가능

```
 acl path_actuator path,url_dec -m sub -i /actuator
 http-request redirect location https://xxx.com/error/404 if path_env
```

### springboot3 actuator endpoint masking
- show-values: never (default)
- env, configprops, quartz 값 마스킹 (****)
- 단, metrics 등 마스킹 안 됨
- api url 노출 가능 (/actuator/metrics/http.server.requests)