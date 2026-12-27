# Apple 로그인

- 발급받는 곳: [Apple Developer > Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/identifiers/list)
- 필요한 값: **Services ID**, **App ID**, **Team ID**, **Key ID**, **키 파일(.p8)**

Apple Developer Program에 가입한 계정이 필요합니다. 가입은 유료이며, 가입하지 않은 계정으로는 발급 화면을 열 수 없습니다.

- 사이트에 HTTPS가 적용되어 있어야 합니다. `http://` 주소, `localhost`, IP 주소는 Return URL로 사용할 수 없습니다.
- Apple Developer 계정에 **Account Holder** 또는 **Admin** 역할이 필요합니다.

먼저 라이믹스 관리자 페이지의 **소셜 로그인 > 로그인 서비스 관리**에서 **서비스 추가**를 누르고 **Apple**을 선택하세요. 첫 단계인 **앱 등록**에 표시되는 주소를 아래 과정에서 복사해 사용합니다.

## 1. App ID 만들기

이미 Sign in with Apple을 켠 App ID가 있다면 새로 만들지 않고, 아래의 **계정 변경 알림 주소 등록하기**만 진행합니다.

1. **Identifiers** 메뉴에서 **+** 버튼을 누릅니다.
2. **App IDs**를 선택하고, 유형은 **App**으로 둔 채 계속합니다.
3. **Description**에 이름을 입력하고, **Bundle ID**는 **Explicit**을 선택해 `org.rhymix.app`처럼 입력합니다.
4. **Capabilities**에서 **Sign in with Apple**을 체크하고 **Continue**, **Register**를 차례로 누릅니다.

### 계정 변경 알림 주소 등록하기

사용자가 Apple 계정을 삭제하거나 사이트 연결을 해제하면 Apple이 이 주소로 알려 줍니다. 알림마다 라이믹스가 하는 일은 [Apple 계정 변경 알림](apple-notification.md)에서 확인하세요. 한국에 있는 개발자는 2026년 1월 1일부터 Services ID를 새로 등록하거나 수정할 때 이 주소를 [반드시 제공해야 합니다](https://developer.apple.com/news/?id=j9zukcr6).

1. **Identifiers** 목록에서 App ID를 열고 **Sign in with Apple** 옆의 **Configure**를 누릅니다.
2. **Server-to-Server Notification Endpoint**에 라이믹스의 **앱 등록** 단계에 표시된 주소를 붙여넣습니다. 예: `https://rhymix.org/sociallogin/notification/apple`
3. **Done**, **Save**를 차례로 누릅니다.

주소는 Primary App ID에만 등록할 수 있고, 하나만 입력할 수 있습니다.

## 2. Services ID 만들기

1. **Identifiers** 메뉴에서 다시 **+** 버튼을 누르고 **Services IDs**를 선택합니다.
2. **Description**에 사이트 이름을, **Identifier**에 `org.rhymix.login`처럼 App ID와 다른 값을 입력하고 등록합니다. 이 Identifier가 라이믹스의 **Client ID**입니다.
3. 목록에서 방금 만든 Services ID를 열고 **Sign in with Apple**을 체크한 뒤 **Configure**를 누릅니다.
4. 다음과 같이 입력합니다.

   | 항목 | 입력할 값 |
   | --- | --- |
   | Primary App ID | 1단계에서 만든 App ID |
   | Domains and Subdomains | `rhymix.org` (`https://` 없이) |
   | Return URLs | `https://rhymix.org/sociallogin/callback/apple` |

   주소가 여러 개면 쉼표로 구분합니다. 개인 계정은 10개, 조직 계정은 100개까지 등록할 수 있습니다.

5. **Done**, **Continue**, **Save**를 차례로 눌러 저장합니다. **Save**까지 눌러야 적용됩니다.

## 3. 키 파일 만들기

1. **Keys** 메뉴에서 **+** 버튼을 누릅니다.
2. **Key Name**을 입력하고 **Sign in with Apple**을 체크합니다.
3. 옆의 **Configure**를 눌러 1단계의 App ID를 선택하고 저장합니다.
4. 등록을 마치고 **Download**를 눌러 `.p8` 파일을 받습니다.
5. 키 이름 아래에 표시된 **Key ID**를 복사합니다.

`.p8` 파일은 한 번만 내려받을 수 있습니다. 안전한 곳에 보관하세요. 키는 Primary App ID마다 2개까지 만들 수 있습니다. 키가 유출되었다면 새 키를 만들어 라이믹스에 등록한 뒤 기존 키를 폐기(Revoke)하세요.

## 4. Team ID 확인하기

[Apple Developer 계정](https://developer.apple.com/account/) 화면의 멤버십 정보에서 10자리 **Team ID**를 복사합니다.

## 5. 라이믹스에 입력하기

**소셜 로그인 > 로그인 서비스 관리**의 Apple 추가 화면에서 **다음**을 눌러 단계별로 입력합니다.

| 단계 | Apple | 라이믹스 |
| --- | --- | --- |
| API 키 입력 | Services ID의 Identifier | Client ID (Services ID) |
| API 키 입력 | App ID의 Bundle ID | App ID (Bundle ID) |
| API 키 입력 | Team ID | Team ID |
| 키 파일 등록 | Key ID | File key (Key ID) |
| 키 파일 등록 | `.p8` 파일 | 키 파일 (.p8) |

**App ID**는 계정 변경 알림을 확인할 때 사용합니다. 비워 두어도 로그인은 되지만, 알림이 처리되지 않을 수 있으므로 입력하는 것이 좋습니다.

**저장하고 테스트하기**를 누르면 연결 테스트 화면으로 이동합니다. **로그인 테스트**로 정상 연결을 확인한 뒤 **서비스 켜기**를 누르면 로그인 화면에 버튼이 표시됩니다. 나중에 **로그인 서비스 관리** 화면에서 스위치를 바꾸고 **저장**을 누르면 언제든지 켜고 끌 수 있습니다.

## 받아오는 정보

모듈이 회원가입에 자동으로 적용하는 정보와 적용하지 않는 정보입니다. 예시는 실제로 저장되는 형식에 맞춰 만든 가상의 값입니다.

| 정보 | 자동 적용 | 저장되는 값 예시 | 처리 방식 |
| --- | --- | --- | --- |
| 고유 ID | O | `001234.0123456789abcdef0123456789abcdef.0123` | 회원과 SNS 계정을 연결하는 데 사용합니다. |
| 이름 | O | `홍길동`, `John Smith` | 이름과 닉네임으로 사용합니다. 추가 정보 입력 화면이 나오면 닉네임은 고칠 수 있습니다. 한글 이름은 `홍길동`처럼 성을 앞에 붙이고, 다른 이름은 `John Smith`처럼 이름, 성 순서로 붙입니다. 닉네임에서는 띄어쓰기를 뺍니다. Apple은 처음 승인할 때만 이름을 보내므로, 받지 못하면 `Apple User`로 적용합니다. |
| 이메일 | O | `rhymix@example.com`, `abcde12345@privaterelay.appleid.com` | 이메일 주소로 사용합니다. 회원이 이메일을 가리면 Apple이 만든 전달용 주소가 적용됩니다. |
| 프로필 사진, 생일, 성별, 전화번호 | X | - | 요청하지 않습니다. |

필요한 정보는 모듈이 로그인할 때 자동으로 요청하므로 따로 설정할 것은 없습니다.

## 이메일을 가린 회원에게 메일 보내기

사용자가 **나의 이메일 가리기**를 선택하면 `@privaterelay.appleid.com`으로 끝나는 주소가 전달됩니다. 이 주소로 메일을 보내려면 발신 주소를 Apple에 등록해야 합니다.

1. **Services** 메뉴에서 **Sign in with Apple for Email Communication**의 **Configure**를 누릅니다.
2. **Email Sources** 옆의 **+** 버튼을 누르고, 라이믹스가 메일을 보낼 때 쓰는 도메인이나 이메일 주소를 입력합니다.
3. **Next**, **Register**를 차례로 누르고 목록에서 SPF 확인을 통과했는지 봅니다.

발신 도메인에 SPF가 설정되어 있어야 하며, DKIM도 함께 설정하는 것이 좋습니다.

## 이름이 Apple User로 표시될 때

Apple은 사용자가 처음 동의할 때만 이름을 전달합니다. **로그인 테스트**에 사용한 계정으로 나중에 가입하면 이름을 받지 못해 `Apple User`로 표시될 수 있습니다. Apple 계정 설정에서 이 사이트의 연결을 해제한 뒤 다시 로그인하면 이름이 다시 전달됩니다.

## 로그인이 안 될 때

- `invalid_client` 오류: Client ID에 App ID가 아니라 **Services ID**를 입력했는지 확인합니다. Team ID, Key ID, 키 파일이 서로 맞는지도 확인합니다.
- `invalid_redirect_uri` 오류: **Return URLs**가 라이믹스의 **앱 등록** 단계에 표시된 주소와 똑같은지 확인합니다.
