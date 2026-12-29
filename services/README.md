# 로그인 서비스 연결 안내

소셜 로그인을 사용하려면 각 서비스에서 API 키를 발급받아 라이믹스에 입력해야 합니다. 서비스 이름을 누르면 화면별 발급 방법을 볼 수 있습니다.

모듈 설정, 레이아웃 등 다른 안내는 [사용 설명서 첫 화면](../README.md)에서 찾을 수 있습니다.

| 서비스 | 발급받는 곳 | 라이믹스에 입력할 값 |
| --- | --- | --- |
| [Google](google.md) | [Google Cloud 콘솔](https://console.cloud.google.com/auth/clients) | Client ID, Client Secret |
| [Naver](naver.md) | [네이버 개발자센터](https://developers.naver.com/) | Client ID, Client Secret |
| [Kakao](kakao.md) | [카카오디벨로퍼스](https://developers.kakao.com/console/app) | REST API Key, Client Secret |
| [X](x.md) | [X Developer Console](https://console.x.com/) | Client ID, Client Secret |
| [Apple](apple.md) | [Apple Developer](https://developer.apple.com/account/) | Client ID, App ID, Team ID, File key, 키 파일 |
| [OpenID Connect](openid-connect.md) | 연결할 인증 서버 | 발급자 URL, Client ID, Client Secret |

## 공통 순서

1. 라이믹스 관리자 페이지에서 **소셜 로그인 > 로그인 서비스 관리**를 엽니다.
2. **서비스 추가**를 누르고 사용할 서비스를 선택합니다.
3. 첫 단계에 표시된 주소를 복사합니다.
4. 서비스의 개발자 사이트에서 앱을 만들고, 복사한 주소를 등록합니다.
5. 라이믹스에서 **다음**을 눌러 발급받은 키를 입력하고 저장합니다.
6. 이어지는 **연결 테스트** 화면에서 **로그인 테스트**를 눌러 정보가 넘어오는지 확인합니다. 회원으로 가입되거나 계정이 연결되지는 않습니다.
7. **서비스 켜기**를 누릅니다.
8. 시크릿 창이나 로그아웃한 상태에서 로그인 화면에 버튼이 표시되는지 확인합니다. 버튼이 없다면 **소셜 로그인 > 모듈 설정**의 **소셜 로그인 사용**이 켜져 있는지 확인하세요. 켜져 있는데도 보이지 않으면 레이아웃이나 스킨이 버튼을 자동으로 표시하지 않는 것이니, [로그인 화면에 버튼 추가하기](../design/layout.md#방법-1-기본-버튼-넣기)를 참고하세요.

Google, Naver, Kakao, X, Apple은 한 번씩만 추가할 수 있고, OpenID Connect는 여러 개를 추가할 수 있습니다.

## 추가한 서비스 관리하기

**로그인 서비스 관리** 목록에서 바로 관리할 수 있습니다.

- **스위치**: 서비스를 켜거나 끕니다. 바꾼 뒤 **저장**을 눌러야 적용됩니다.
- **테스트**: 키를 점검하고 실제로 로그인되는지 확인합니다. 꺼 둔 서비스도 테스트할 수 있습니다.
- **수정**: 입력한 키를 바꿉니다.
- **삭제**: 입력한 키를 모두 지웁니다. 복구할 수 없으며, 연결된 회원은 그 서비스로 로그인할 수 없게 됩니다. 잠시 멈추려면 삭제하지 말고 스위치를 끈 뒤 저장하세요.

## 받아오는 정보

모듈이 회원가입에 자동으로 적용하는 정보입니다. 자세한 조건은 각 서비스 문서의 **받아오는 정보**를 참고하세요.

| 서비스 | 이름·닉네임 | 이메일 | 프로필 사진 | 생일 | 성별 | 연령대 | 홈페이지 | 전화번호 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Google](google.md#받아오는-정보) | O | O | O | X | X | X | X | X |
| [Naver](naver.md#받아오는-정보) | O | O | O | O | O | O | X | 입력란만 |
| [Kakao](kakao.md#받아오는-정보) | O | O | O | O | O | O | X | 입력란만 |
| [X](x.md#받아오는-정보) | O | O | O | X | X | X | O | X |
| [Apple](apple.md#받아오는-정보) | O | O | X | X | X | X | X | X |
| [OpenID Connect](openid-connect.md#받아오는-정보) | O | O | O | O | O | X | O | X |

- **O**: 회원이 제공에 동의하면 자동으로 적용합니다. 생일, 성별, 연령대, 홈페이지는 회원 가입 설정에서 해당 항목을 사용할 때만 저장합니다.
- **성별, 연령대**: 회원 가입 설정에 입력항목 ID가 `gender`, `age`인 항목을 직접 추가해야 저장됩니다. [추가하는 방법](../settings.md#성별과-연령대-항목-추가하기)을 참고하세요.
- **입력란만**: 추가 정보 입력 화면이 표시될 때만 입력란에 채웁니다. 문자 인증이 필요한지, 회원이 번호를 고칠 수 있는지는 [SNS에서 받은 전화번호](../settings.md#sns에서-받은-전화번호)를 참고하세요.
- **X**: 사용하지 않습니다. 개발자 사이트에서 이 정보의 제공 권한을 켜지 마세요.

## 콜백 주소

문서의 예시는 사이트 주소가 `https://rhymix.org`인 경우입니다. 실제로 등록할 때는 본인의 사이트 주소로 바꾸세요.

| 서비스 | 콜백 주소 |
| --- | --- |
| Google | `https://rhymix.org/sociallogin/callback/google` |
| Naver | `https://rhymix.org/sociallogin/callback/naver` |
| Kakao | `https://rhymix.org/sociallogin/callback/kakao` |
| X | `https://rhymix.org/sociallogin/callback/twitter` |
| Apple | `https://rhymix.org/sociallogin/callback/apple` |
| OpenID Connect | `https://rhymix.org/sociallogin/callback/oidc_임의의문자열` (추가 화면에 표시된 주소를 복사) |

X의 콜백 주소는 `x`가 아니라 `twitter`로 끝납니다.

Apple은 콜백 주소 외에 [계정 변경 알림](apple-notification.md) 주소 `https://rhymix.org/sociallogin/notification/apple`도 등록합니다.

## 주의할 점

- 콜백 주소는 `https://`, `www` 유무, 마지막 `/`까지 라이믹스에 표시된 주소와 똑같아야 합니다. 직접 입력하지 말고 복사해서 붙여넣으세요.
- Client Secret과 키 파일은 비밀번호와 같습니다. 게시판이나 공개 저장소에 올리지 마세요.
- 문서의 스크린샷에 나온 키는 예시용 값입니다.
