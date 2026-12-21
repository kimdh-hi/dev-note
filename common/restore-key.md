# Android Zero-Tap Sign-In 복원 (Restore Key)

```
Google Play 요구사항
- 2027/04 부터  로그인을 지원하는 앱은 Zero-Tap Sign-In 복원 필요
- 사용자가 새 Android 기기로 옮기고 기긱 간 직접 전송(D2D)나 클라우드로 백업했을 때, 로그인 상태가 그대로 이어져야 함
```

## Restore Key
- https://developer.android.com/identity/sign-in/restore-credentials?hl=ko
- 새 기기로 옮겼을 때 사용자 조작 없이 로그인을 이어 주기 위한 credential
- 기기에 저장되고 선택적으로 클라우드에 백업 가능
- 새 기기 설정시 android가 Restore Key를 옮겨 주고, 앱은 이 키로 사용자를 아무 조작 없이 로그인시킴
- Restore Key 는 google play 서비스가 만들고 저장하고 관리
  - Google Play 서비스가 Restore Key 생성 및 관리하며 앱은 Credential Manager 라비르러리 통해 요청 
  - 앱이 받는 것은 WebAuthn assertion 뿐이고, 개인키는 앱으로 넘어오지 않음
- Restore Key 가 passkey 비교
  - WebAuthn 공개키 사용하는 것 동일
  - Restore Key 는 기기, 앱당 1개 passkey는 여러 개 가능
  - Restore Key 는 인증시 본인확인 없음 (UV=false)
- Restore Key 는 한 기기의 앱 당 한 개씩 생성 (createCredential())
  - 동일 기기의 앱에서 createCredential() 중복호출시 기존 키를 덮어씀
  - 한 기기, 동일 앱에서 여러 계정 로그인해서 사용시 계정에도 앱 당 Restore Key 한 개이므로 계정별로 생성되지 않음
  - 주 계정이나 최근에 쓴 계정 하나를 골라 Restore Key 를 만들어야 함

## flow
- app -> 서버 WebAuthn 등록 옵션 요청
  - 기본적인 webauthn 표준 응답
  - challenge, rp.id, user.id, pubKeyCredParams...
  - 요청시 refreshToken, deviceId 등을 포함시킬 수 있음
  - 서버는 challenge 를 userId, deviceId 와 묶어서 관리
- app(Credential Manager) -> Play 서비스 createCredential()
  - play 서비스는 키쌍(Restore Key)을 만들고 개인키를 저장
  - Restore Key 는 앱 패키지명 + 서명 인증서에 묶임
  - 공개키 등이 포함된 json 을 app으로 clientDataJSON 등 응답
  - 여기서 play 서비스에 등록되는 Restore Key는 기기 이전시 이전되는 기기의 play 서비스 저장소로 옮겨짐
- app -> 서버 WebAuthn 등록 요청
  - play 서비스로부터 받은 공개키 포함 json 요청에 포함
  - challenge, origin 등 검증
  - credential ID, 공개키, user_id, source_device_id 등 db에 저장
- 기기 이전
- app -> 서버 restore-key 로그인 옵션 요청
  - 별도 인증 없음. 서버는 아직 어떤 사용자인지 모름
  - challenge, rpId 등 응답
- app -> play 서비스 서명값 요청
  - 이전에 기기 이전시 Restore Key가 이미 이전 대상 기기의 play 서비스로 옮겨졌으므로 play서비스는 앱 패키지 명, 서명인증서로 서명 대상을 찾을 수 있음
  - play 서비스는 clientDataJSON 및 필요 데이터를 개인키로 서명하여 app 으로 응답
- app -> 서버 로그인 요청
  - credential ID로 행 조회 -> user_id, 고객사, 공개키, source_device_id
  - webauthn 검증 (challenge, origin, userHandle, rpIdHash, 저장된 공개키로 서명 검증)
  - source 기기 RT 유효 확인 + 계정 상태 검사
  - 새 deviceId로 AT/RT 발급

```
credential ID 를 refresh token 에 묶는 이유
- refresh token 에 묶지 않는 경우 restore key 통한 별도 로그인 수단이 생기는 것.
- 기기 이전 이후 이전 기기에서 정상적으로 로그아웃 한 경우 새 기기에서는 비로그인 상태가 유지되어야 함.
```

## 구현시 서버측 참고사항

- passkey 등록옵션과 restore key 등록 옵션 구조 동일 (재사용 가능)
  - The creation options JSON follows the same structure as passkey registration:
  - userVerification(discouraged), userVerificationRequired, userPresenceRequired 등의 값만 달라질 수 있음


## Reference
- https://developer.android.com/identity/sign-in/restore-credentials-implementation?hl=ko