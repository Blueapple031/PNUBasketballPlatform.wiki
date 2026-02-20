# 1. API 설명

`Google ID Token으로 로그인/회원가입 처리 후 JWT 토큰을 발급받는 API`

---

# 2. Reqeust

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | N |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Request Body

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| idToken | Google ID Token | String | 필수 |

```json
POST /api/auth/google
Content-Type: application/json

{
  "idToken": "google-id-token"
}
```

---

# 3. Response

### 📌 Response Fields

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| success | 요청 성공 여부 | Boolean |  |
| data.accessToken | JWT Access Token | String |  |
| data.refreshToken | JWT Refresh Token | String |  |
| data.tokenType | 토큰 타입 | String | `Bearer` |
| data.expiresIn | 만료 시간(초) | Number | `3600` |
| data.user.userId | 사용자 ID | Number |  |
| data.user.email | 이메일 | String |  |
| data.user.nickname | 닉네임 | String |  |
| data.user.profileImageUrl | 프로필 이미지 URL | String/Null |  |
| data.user.loginType | 로그인 타입 | String | `GOOGLE` |
| data.user.isNewUser | 신규 여부 | Boolean | 신규 생성 시 `true` |
| message | 응답 메시지 | String |  |

### 📌 Response

```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "data": {
    "accessToken": "xxx",
    "refreshToken": "xxx",
    "tokenType": "Bearer",
    "expiresIn": 3600,
    "user": {
      "userId": 10,
      "email": "googleuser@example.com",
      "nickname": "googleuser",
      "profileImageUrl": "https://...",
      "loginType": "GOOGLE",
      "isNewUser": true
    }
  },
  "message": "구글 로그인 성공"
}
```

### ⚠️  예외 상황

| 상황 | 응답코드 | 메시지 |
| --- | --- | --- |
| ID Token 누락/형식 오류 | 400 Bad Request | 입력값 검증에 실패했습니다. |
| 유효하지 않은 Google 토큰 | 401 Unauthorized | 구글 토큰 검증에 실패했습니다. |
| Google API 처리 실패 | 500 Internal Server Error | 구글 API 통신 중 오류가 발생했습니다. |

---