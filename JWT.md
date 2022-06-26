# JWT

## 1. JWT란 무엇인가?

- JSON 포맷을 이용해 정보를 가볍고 안전하게 전송하기 위한 Claim 기반의 **Web Token.**

1.1 Jwt 특징이란?

- json자체에 유저정보를 담긴 해쉬값을 HTTP 헤더에 전달되기 때문에 세션을 유지할 필요가 없다.

1.2 왜 필요한가?

1.  Session의 한계

→ Session은 정보를 서버측에 저장한다. 따라서 유저의 수가 너무 많으면 서버가 과부하되는 문제가 있다.

1. 프론트엔드와 백엔드 간의 갭

서버 확장 시 세션 정보 동기화 문제가 발생함.

**발행 시 xxxxx.yyyyyy.zzzz 형식의 String 타입의 모양이 나온다.** 

[[제목 없음](https://www.notion.so/49b975fccf904c6a97d2f0c8581af24d)](https://www.notion.so/49b975fccf904c6a97d2f0c8581af24d)

## 2. 구조

**HEADER.PAYLOAD.SIGNATURE**

일반적으로 헤더, 페이로드, 서명 세 부분을 점으로 구분하는 구조로 되어있다.

1. 헤더 → 토큰 타입과 해싱 알고리즘을 저장
- base64Url : 인코딩 & 디코딩이 가능한 알고리즘 (일종의 암호화)
- HMACSHA256 : HMAC + SHA256
- HMAC : 암호화된 해시값(SHA256)과 암호화 키를 가지는 메시지 인증 코드
- SHA256 : 복호화 불가능한 해시값

1. 페이로드 → 실제로 전달하는 정보

서명 → 위변조를 방지하기위한 값이 들어감. → 시크릿 코드는 사용자 임의로 만들 코드를 뜻함.(발행자와 코드는 민간함 정보이므로, properties에 두자. @Value{} 어노테이션으로 끌어다가 쓰는 방식을 취하자. 이것과 앞의 해더, 페이로드를 조합하여 시그니처를 만듬.

 이곳에 담기는 정보의 한 '조각'을 Claim 이라고 한다. 대개 유저 ID값을 넣는다고 한다.

**Header와 Payload는 암호화 되어있지 않기 때문에 Payload에는 절대 민감한 개인정보를 추가하면 안된다.**

## 3. 장점

JWT는 더이상 SessionDB가 필요없다. 유저한테 받은 Signature를 검증만 해주면된다.

## 4. 한계

토큰이 유출되어버리면 만료시킬 방법이 없다!! 그리고 서버는 토큰을 저장하지 않음으로, 현재 몇개의 기기에 로그인 되어있는지는 알 방도가 없다. 

## 5. 더 나아가

**보안이 취약하기 때문에 민감한 세션 데이터를 브라우저 저장소에 저장해서는 안된다고 한다.**

클라이언트가 보호된 경로 또는 리소스에 접근하려고 할 때마다, 클라이언트는 **일반적으로 Bearer 스키마**를 사용하여 **Authorization** 헤더 에서 JWT값을 넣어서 보내야 한다고 함.

```
Authorization: Bearer <token> //해더값

```

서버의 보호된 경로는 Authorization헤더에 유효한 JWT가 있는지 확인하고 JWT가 있는 경우 사용자는 보호된 리소스에 액세스할 수 있도록 해줌.

토큰이 Authorization헤더 로 전송되면 CORS(Cross-Origin Resource Sharing)는 쿠키를 사용하지 않으므로 문제가 되지 않는다고 한다.

## 6. Refresh Token을 발행하자

하나의 Access Token만 사용하면 크게 두 가지 문제점이 생길 수 있다.

1. 유효기간이 긴 경우, 한 번 탈취당한 토큰은 해커가 긴 시간동안 악용할 수 있어 위험하다.
2. 유효기간이 짧은 경우, 토큰이 만료될 때마다 사용자는 다시 로그인을 해야 하기 때문에 UX에 치명적이다.

이러한 문제점을 해결하기 위해, 유효기간이 짧은 Access Token과 유효기간이 긴 Refresh Token 두 가지를 함께 사용한다.

Refresh Token은 Access Token **재발행을 위한 인증 토큰**이라고 할 수 있다.

최초 로그인 시 **서버는 Refresh Token과 Access Token을 모두 클라이언트에 발급**해준다. 그리고 Access Token은 DB에 저장하지 않으며, Refresh Token은 DB에 저장한다. → 즉, User Entity에 RefreshToken필드를 생성해 주어야 함.

 토큰을 받은 클라이언트는 **로컬 안전한 곳에 Refresh Token을 저장하고, 통신에는 Access Token을 사용**한다.

**Access Token 유효기간이 만료되었다는 응답을 서버로부터 받은 클라이언트는 Refresh Token을 꺼내어 같이 재전송하고,** 서버는 DB에 있는 Refresh Token과 받은 Refresh Token을 **대조하여 Access Token 재발행 여부를 결정**한다. Refresh Token도 만료된 경우에는 재로그인을 해야 한다.

보통 유효기간은 Access Token 1시간, Refresh Token 2주 정도로 잡는다고 한다.