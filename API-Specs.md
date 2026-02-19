# 1. API 설명

`이메일/비밀번호로 로그인하여 JWT 토큰(Access/Refresh)을 발급받는 API`

---

# 2. Reqeust

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | N |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Request Body

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| email | 사용자 이메일 | String | 이메일 형식 |
| password | 비밀번호 | String | 8자 이상, 영문/숫자/특수문자 포함 권장 |

```json
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

---

# 3. Response

### 📌 Response Fields

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| success | 요청 성공 여부 | Boolean | `true/false` |
| data.accessToken | JWT Access Token | String | 인증 API 호출 시 사용 |
| data.refreshToken | JWT Refresh Token | String | 토큰 재발급 시 사용 |
| data.tokenType | 토큰 타입 | String | `"Bearer"` |
| data.expiresIn | Access Token 만료(초) | Number | 예: `3600` |
| data.user.userId | 사용자 ID | Number |  |
| data.user.email | 사용자 이메일 | String |  |
| data.user.nickname | 사용자 닉네임 | String |  |
| data.user.profileImageUrl | 프로필 이미지 URL | String/Null |  |
| data.user.loginType | 로그인 타입 | String | `EMAIL` / `GOOGLE` |
| message | 응답 메시지 | String | 예: `"로그인 성공"` |

### 📌 Response

```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "tokenType": "Bearer",
    "expiresIn": 3600,
    "user": {
      "userId": 1,
      "email": "user@example.com",
      "nickname": "농구왕",
      "profileImageUrl": null,
      "loginType": "EMAIL"
    }
  },
  "message": "로그인 성공"
}
```

### ⚠️  예외 상황

| 상황 | 응답코드 | 메시지 |
| --- | --- | --- |
| 이메일/비밀번호 형식 오류 | 400 Bad Request | 유효하지 않은 입력값입니다. |
| 이메일 또는 비밀번호 불일치 | 401 Unauthorized | 이메일 또는 비밀번호가 일치하지 않습니다. |
| 존재하지 않는 사용자 | 404 Not Found | 사용자를 찾을 수 없습니다. |

원하면 같은 양식으로 `회원가입`, `토큰 재발급`, `로그아웃`, `내 정보 조회`도 이어서 바로 작성해드릴게요.

