# 로그인 화면에 소셜 로그인 버튼 추가하기

사이트 관리자와 레이아웃·스킨 제작자 모두를 위한 안내입니다.

**라이믹스 기본 회원 스킨(`default`)이나 소셜 로그인을 지원하지 않는 레이아웃에서는 서비스를 켜도 버튼이 자동으로 나타나지 않습니다.** 이때는 스킨이나 레이아웃 파일에 코드 3줄을 직접 추가해야 합니다. 개발 경험이 없어도 방법 1을 따라 붙여넣으면 됩니다.

| 방법 | 추천하는 경우 |
| --- | --- |
| [방법 1. 기본 버튼 넣기](#방법-1-기본-버튼-넣기) | **사이트 관리자**가 기존 스킨·레이아웃에 코드 3줄만 붙여넣어 빠르게 버튼을 띄울 때 |
| [방법 2. 직접 디자인하기](#방법-2-직접-디자인하기) | **레이아웃·스킨 제작자**가 디자인에 어울리는 버튼을 직접 만들 때 |

> 지금 쓰는 스킨이나 레이아웃이 `.html` 파일이라면 이 문서의 XE 템플릿(`.html`) 코드를 그대로 사용해도 괜찮습니다. 스킨이나 레이아웃을 **새로 만들 때만** Blade 템플릿(`.blade.php`)을 사용하세요. XE 템플릿은 새로 만드는 파일에는 권장하지 않는(deprecated) 방식입니다.

어떤 방법이든 로그인하지 않은 방문자에게만 버튼을 표시하세요. 이미 로그인한 회원이 누르면 오류가 표시됩니다.

예제의 `class_exists()`는 소셜 로그인 모듈이 없는 사이트에서 오류가 나지 않게 하므로 지우지 마세요.

> `SocialLogin` 클래스가 없는 이전 버전의 모듈에서는 `class_exists()` 조건 때문에 버튼이 표시되지 않습니다. 모듈을 최신 버전으로 업데이트하세요.

## 방법 1. 기본 버튼 넣기

### 어느 파일에 넣나요?

버튼이 보이지 않는 화면의 파일을 수정합니다. 화면마다 파일이 다르므로, 여러 곳에 표시하려면 각각 넣어야 합니다.

- **회원 로그인 화면**: `modules/member/skins/{사용 중인 스킨}/login_form.blade.php` 또는 `login_form.html` (모바일은 `modules/member/m.skins/...`)
- **레이아웃의 로그인 팝업·위젯**: `layouts/{사용 중인 레이아웃}/...` (모바일은 `m.layouts/...`)
- **로그인 정보 위젯**: 레이아웃이 라이믹스의 로그인 정보 위젯을 사용한다면 `widgets/login_info/skins/{사용 중인 스킨}/login_form.html`

레이아웃은 제작자마다 파일 이름이 다릅니다. 레이아웃 폴더에서 `procMemberLogin`을 검색하면 로그인 폼이 있는 파일을 찾을 수 있습니다.

보통 로그인 폼(`<form>`)의 로그인 버튼 아래나 `</form>` 바로 아래에 붙여넣습니다.

> 수정하기 전에 원본 파일을 백업하세요. 라이믹스에 포함된 기본 스킨은 업데이트할 때 수정한 내용이 사라질 수 있으니, 스킨 폴더를 다른 이름으로 복사해 수정한 뒤 그 스킨을 선택하는 것이 안전합니다.

### 파일 확장자로 문법 고르기

수정할 파일 이름의 끝부분을 보고 아래 두 코드 중 **하나만** 붙여넣으세요.

- **`.blade.php`** 로 끝나면 → **Blade 템플릿** 코드
- **`.html`** 로 끝나면 → **XE 템플릿 (`.html`)** 코드 (기존 스킨·레이아웃 수정용)

**Blade 템플릿 (`.blade.php`)**

```blade
@if (!$this->user->isMember() && class_exists('Rhymix\Modules\Sociallogin\Api\SocialLogin'))
    {!! \Rhymix\Modules\Sociallogin\Api\SocialLogin::getButtons() !!}
@endif
```

**Deprecated: XE 템플릿 (`.html`)**

```html
<!--@if(!$this->user->isMember() && class_exists('Rhymix\Modules\Sociallogin\Api\SocialLogin'))-->
    {\Rhymix\Modules\Sociallogin\Api\SocialLogin::getButtons()|noescape}
<!--@endif-->
```

> `.html` 파일에 Blade 코드를 붙여넣으면 화면에 오류가 나거나 빈 화면이 표시될 수 있습니다. 붙여넣기 전에 파일 확장자를 먼저 확인하세요. 문제가 생기면 백업한 파일로 되돌리거나 XE 템플릿(`.html`) 코드로 바꾸면 됩니다.

저장한 뒤에는 시크릿 창처럼 로그아웃된 상태에서 버튼이 나오는지 확인하세요. 나오지 않으면 [버튼이 보이지 않을 때](#버튼이-보이지-않을-때)를 참고하세요.

- 관리자가 켠 서비스만 표시됩니다. 소셜 로그인이 꺼져 있으면 아무것도 출력되지 않습니다.
- 버튼 모양은 소셜 로그인 모듈에서 선택한 스킨을 따릅니다.
- 회원가입 화면에는 `getButtons('signup')`을 사용하세요. 스킨에 따라 버튼 문구가 가입용으로 바뀝니다.
- 구 버전에서 사용한 `Models\User::getSocialloginButtons()`도 계속 동작하지만 신규 구현에서 사용을 권장하지 않습니다(deprecated). 새로 만드는 레이아웃에는 `getButtons()`를 사용하세요.

## 방법 2. 직접 디자인하기

`SocialLogin` 클래스로 사용 여부를 확인하고, 로그인 주소를 받아 링크를 만듭니다. 링크를 클릭하면 해당 서비스의 로그인 화면으로 이동합니다.

### 원하는 서비스만 배치하기

**Blade 템플릿 (`.blade.php`)**

```blade
@use('Rhymix\Modules\Sociallogin\Api\SocialLogin', 'SocialLogin')

@if (!$this->user->isMember() && class_exists(SocialLogin::class) && SocialLogin::isEnabled())
    @php
        $last_service = SocialLogin::getLastLoginService();
    @endphp
    <div class="my-social">
        @if (SocialLogin::isServiceEnabled('kakao'))
            <a href="{{ SocialLogin::getLoginUrl('kakao') }}" class="my-social-kakao" rel="nofollow">
                <span>카카오 로그인</span>
                @if ($last_service === 'kakao')
                    <span class="my-social-last">최근 로그인</span>
                @endif
            </a>
        @endif
        @if (SocialLogin::isServiceEnabled('naver'))
            <a href="{{ SocialLogin::getLoginUrl('naver') }}" class="my-social-naver" rel="nofollow">
                <span>네이버 로그인</span>
                @if ($last_service === 'naver')
                    <span class="my-social-last">최근 로그인</span>
                @endif
            </a>
        @endif
    </div>
@endif
```

`@use`는 템플릿에 있는 `SocialLogin`이라는 단어를 모두 클래스 이름으로 바꿉니다. 같은 파일에서 `SocialLogin`을 화면 문구나 CSS 클래스 이름으로 쓰지 마세요.

**Deprecated: XE 템플릿 (`.html`)**

```html
<!--@if(!$this->user->isMember() && class_exists('Rhymix\Modules\Sociallogin\Api\SocialLogin') && \Rhymix\Modules\Sociallogin\Api\SocialLogin::isEnabled())-->
    {@ $last_service = \Rhymix\Modules\Sociallogin\Api\SocialLogin::getLastLoginService()}
    <div class="my-social">
        <!--@if(\Rhymix\Modules\Sociallogin\Api\SocialLogin::isServiceEnabled('kakao'))-->
            <a href="{\Rhymix\Modules\Sociallogin\Api\SocialLogin::getLoginUrl('kakao')|escape}" class="my-social-kakao" rel="nofollow">
                <span>카카오 로그인</span>
                <!--@if($last_service === 'kakao')-->
                    <span class="my-social-last">최근 로그인</span>
                <!--@endif-->
            </a>
        <!--@endif-->
        <!--@if(\Rhymix\Modules\Sociallogin\Api\SocialLogin::isServiceEnabled('naver'))-->
            <a href="{\Rhymix\Modules\Sociallogin\Api\SocialLogin::getLoginUrl('naver')|escape}" class="my-social-naver" rel="nofollow">
                <span>네이버 로그인</span>
                <!--@if($last_service === 'naver')-->
                    <span class="my-social-last">최근 로그인</span>
                <!--@endif-->
            </a>
        <!--@endif-->
    </div>
<!--@endif-->
```

### 켜진 서비스를 모두 표시하기

관리자가 나중에 켠 서비스와 OpenID Connect도 자동으로 표시됩니다.

**Blade 템플릿 (`.blade.php`)**

```blade
@use('Rhymix\Modules\Sociallogin\Api\SocialLogin', 'SocialLogin')

@if (!$this->user->isMember() && class_exists(SocialLogin::class) && SocialLogin::isEnabled())
    @php
        $last_service = SocialLogin::getLastLoginService();
    @endphp
    <div class="my-social">
        @foreach (SocialLogin::getServices() as $sns)
            <a href="{{ $sns->login_url }}" class="my-social-{{ $sns->service }}" rel="nofollow">
                @if ($sns->icon_url)
                    <img src="{{ $sns->icon_url }}" alt="" referrerpolicy="no-referrer">
                @endif
                <span>{{ $sns->title }} 로그인</span>
                @if ($sns->service === $last_service)
                    <span class="my-social-last">최근 로그인</span>
                @endif
            </a>
        @endforeach
    </div>
@endif
```

**Deprecated: XE 템플릿 (`.html`)**

```html
<!--@if(!$this->user->isMember() && class_exists('Rhymix\Modules\Sociallogin\Api\SocialLogin') && \Rhymix\Modules\Sociallogin\Api\SocialLogin::isEnabled())-->
    {@ $last_service = \Rhymix\Modules\Sociallogin\Api\SocialLogin::getLastLoginService()}
    <div class="my-social">
        {@ $sns_list = \Rhymix\Modules\Sociallogin\Api\SocialLogin::getServices()}
        <!--@foreach($sns_list as $sns)-->
            <a href="{$sns->login_url|escape}" class="my-social-{$sns->service}" rel="nofollow">
                <!--@if($sns->icon_url)-->
                    <img src="{$sns->icon_url|escape}" alt="" referrerpolicy="no-referrer" />
                <!--@endif-->
                <span>{$sns->title|escape} 로그인</span>
                <!--@if($sns->service === $last_service)-->
                    <span class="my-social-last">최근 로그인</span>
                <!--@endif-->
            </a>
        <!--@endforeach-->
    </div>
<!--@endif-->
```

`title`은 관리자가 입력한 이름일 수 있고, `login_url`은 이스케이프하지 않은 주소입니다. XE 템플릿에서는 `|escape`를 빠뜨리지 마세요. Blade의 `{{ }}`는 자동으로 이스케이프합니다.

### 최근 로그인한 서비스 표시하기

위 예제에는 마지막으로 로그인한 서비스의 버튼에 "최근 로그인"을 표시하는 코드가 들어 있습니다. `getLastLoginService()`로 받은 서비스 이름을 `$last_service`에 담아 두고, 각 버튼의 서비스 이름과 비교합니다. 표시 모양은 `my-social-last` 클래스로 꾸미세요.

- `getButtons()`로 출력한 기본 버튼에는 자동으로 표시되므로 따로 추가하지 않아도 됩니다.
- 로그인한 기록이 없거나, 관리자가 **최근 로그인 기록**을 껐거나, 비밀번호로 로그인했으면 빈 문자열을 반환하므로 아무 버튼에도 표시되지 않습니다.
- 방문자가 바꿀 수 있는 쿠키 값이므로 화면 표시에만 사용하세요.

### 메소드

아래 메소드의 이름과 반환값의 의미는 모듈을 업데이트해도 유지됩니다.

| 메소드 | 자료형 | 반환값 |
| --- | --- | --- |
| `SocialLogin::isEnabled()` | `bool` | 소셜 로그인을 화면에 표시해도 되면 `true` |
| `SocialLogin::isServiceEnabled('kakao')` | `bool` | 해당 서비스의 버튼을 표시해도 되면 `true`. 지원하지 않는 이름이면 `false` |
| `SocialLogin::getLoginUrl('kakao')` | `string` | 로그인을 시작하는 주소. 사용할 수 없는 서비스면 빈 문자열 |
| `SocialLogin::getServices()` | `object[]` | 버튼을 표시할 서비스 목록. 없으면 빈 배열 |
| `SocialLogin::getLastLoginService()` | `string` | 이 브라우저에서 마지막으로 로그인한 서비스 이름. 기록이 없거나, 관리자가 **최근 로그인 기록**을 껐거나, 비밀번호로 로그인했으면 빈 문자열 |
| `SocialLogin::getButtons()` | `string` | 기본 버튼의 HTML. 표시할 수 없으면 빈 문자열 |

`isServiceEnabled()`는 소셜 로그인 전체의 사용 여부도 함께 확인합니다. 방문자가 로그인했는지는 확인하지 않으므로 `$this->user->isMember()`로 따로 확인하세요.

`getServices()`의 각 항목에는 다음 값이 있습니다.

| 이름 | 내용 |
| --- | --- |
| `service` | 서비스 이름. CSS 클래스에 사용할 수 있음 |
| `title` | 화면에 표시할 이름 |
| `login_url` | 로그인을 시작하는 주소 |
| `icon_url` | OpenID Connect의 아이콘 주소. 다른 서비스는 빈 문자열이므로 아이콘을 직접 준비 |

예를 들어 Google과 OpenID Connect 서비스 하나를 켜고 `board` 게시판에서 호출하면 `SocialLogin::getServices()`는 다음과 같은 값을 반환합니다.

```php
[
    (object)[
        'service' => 'google',
        'title' => 'Google',
        'login_url' => 'https://example.com/board/dispSocialloginConnectSns?service=google&type=login&redirect=mid%3Dboard',
        'icon_url' => '',
    ],
    (object)[
        'service' => 'oidc_0123456789ab',
        'title' => '사내 계정',
        'login_url' => 'https://example.com/board/dispSocialloginConnectSns?service=oidc_0123456789ab&type=login&redirect=mid%3Dboard',
        'icon_url' => '/files/social/oidc/0123456789abcdef0123456789abcdef.png',
    ],
]
```

각 항목은 배열이 아니라 객체이므로 `$sns->title`처럼 사용합니다. `login_url`과 `getLoginUrl()`의 값은 이스케이프하지 않은 주소이므로 PHP의 리다이렉트나 JSON 응답에도 그대로 쓸 수 있습니다. 주소의 형태는 사이트 설정에 따라 다를 수 있습니다.

주소에는 호출한 시점의 메뉴(`mid`)와 쿼리 문자열(`redirect`)이 들어갑니다. AJAX나 API 요청에서 호출하면 방문자가 보던 화면이 아니라 그 요청의 값이 들어가므로 주의하세요.

### 서비스 이름

| 서비스 | 이름 |
| --- | --- |
| Google | `google` |
| Naver | `naver` |
| Kakao | `kakao` |
| X | `twitter` |
| Apple | `apple` |
| OpenID Connect | 추가할 때마다 다르게 만들어지므로 `getServices()` 사용 |

X의 이름은 `x`가 아니라 `twitter`입니다.

## 주의할 점

- 로그인 주소를 직접 만들거나 저장해 두지 말고, `getLoginUrl()` 또는 `login_url`의 값을 그대로 사용하세요.
- 모듈의 설정값이나 이 문서에 없는 메소드로 사용 여부를 판단하지 마세요. 예고 없이 바뀔 수 있습니다.
- 로그인한 후에는 회원 설정의 **로그인 후 이동할 주소(URL)** 로 이동합니다. 비어 있으면 로그인을 시작한 메뉴의 첫 화면으로 이동합니다.
- 로고와 색상은 각 서비스의 브랜드 가이드를 따르세요.

## 버튼이 보이지 않을 때

다음 순서대로 확인하세요.

1. **이미 로그인한 상태에서 확인하고 있나요?** 버튼은 로그인하지 않은 방문자에게만 표시됩니다. 관리자 계정으로 로그인한 창에서는 보이지 않으니, **시크릿/프라이빗 창**을 열거나 로그아웃한 뒤 확인하세요.
2. **레이아웃 설정에서 버튼을 꺼 두지 않았나요?** 소셜 로그인을 지원하는 레이아웃 중에는 버튼 표시 여부를 정하는 설정이 따로 있는 것도 있습니다. 코드를 추가하기 전에 **관리자 > 설치된 레이아웃**에서 사용 중인 레이아웃의 설정을 열어 소셜 로그인 버튼 표시 옵션이 꺼져 있지 않은지 먼저 확인하세요.
3. **스킨이나 레이아웃에 버튼 코드가 있나요?** 라이믹스 기본 회원 스킨(`default`)이나 구형 레이아웃은 버튼을 자동으로 넣지 않습니다. PC 회원 스킨, 모바일 회원 스킨, 레이아웃의 로그인 팝업은 서로 다른 파일이므로, 버튼이 안 보이는 화면의 파일에 [방법 1](#방법-1-기본-버튼-넣기)의 코드를 추가하세요.
4. **템플릿 문법이 파일 확장자와 맞나요?** `.html` 파일에 Blade 코드를 넣으면 오류가 나거나 빈 화면이 표시될 수 있습니다. [파일 확장자로 문법 고르기](#파일-확장자로-문법-고르기)를 참고해 확장자에 맞는 코드를 사용하세요.
5. **모듈과 서비스의 스위치가 켜져 있나요?** **소셜 로그인 > 모듈 설정**의 **소셜 로그인 사용**과 **로그인 서비스 관리**의 서비스 스위치를 모두 켜고 **저장**했는지 확인하세요.

버튼을 눌렀을 때 API 키가 없다는 오류가 표시되면 **로그인 서비스 관리**에서 키를 입력하세요. 관리자가 설정 누락을 알 수 있도록, 켜 둔 서비스는 키가 없어도 버튼이 표시됩니다.
