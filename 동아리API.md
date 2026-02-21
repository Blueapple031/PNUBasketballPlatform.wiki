# Club API 명세서

---

## 1. 동아리 목록 조회

`등록된 모든 동아리 목록을 조회하는 API`

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | Y |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Query Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Request Body

없음

```http
GET /api/clubs/list
Authorization: Bearer {ACCESS_TOKEN}
```

### 📌 Response Fields

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| success | 요청 성공 여부 | Boolean | `true/false` |
| data | 동아리 목록 배열 | Array | |
| data[].id | 동아리 ID | Number | |
| data[].name | 동아리 이름 | String | |
| data[].captain | 주장 정보 | Object | |
| data[].captain.userId | 주장 사용자 ID | Number | |
| data[].captain.email | 주장 이메일 | String | |
| data[].captain.nickname | 주장 닉네임 | String | |
| data[].captain.profileImageUrl | 주장 프로필 이미지 URL | String/Null | |
| data[].captain.loginType | 주장 로그인 타입 | String | `EMAIL` / `GOOGLE` |
| data[].logoUrl | 로고 이미지 URL | String/Null | |
| data[].description | 동아리 설명 | String/Null | |
| data[].createdAt | 생성일시 | String | ISO 8601 형식 |
| data[].updatedAt | 수정일시 | String | ISO 8601 형식 |
| message | 응답 메시지 | String | 예: `"동아리 목록 조회 성공"` |

### 📌 Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "PNU 농구동아리",
      "captain": {
        "userId": 1,
        "email": "captain@example.com",
        "nickname": "농구왕",
        "profileImageUrl": null,
        "loginType": "EMAIL"
      },
      "logoUrl": "https://example.com/logo.png",
      "description": "부산대 농구 동아리입니다.",
      "createdAt": "2026-01-15T10:00:00",
      "updatedAt": "2026-01-15T10:00:00"
    }
  ],
  "message": "동아리 목록 조회 성공"
}
```

### ⚠️ 예외 상황

| 상황 | 응답코드 | 메시지 |
| --- | --- | --- |
| 인증 실패 | 401 Unauthorized | 인증이 필요합니다. |
| 토큰 만료 | 401 Unauthorized | 토큰이 만료되었습니다. |

---

## 2. 동아리 검색

`동아리 이름 키워드로 동아리를 검색하는 API`

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | Y |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Query Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| keyword | 검색 키워드 (동아리 이름) | String | 필수 |

### 📌 Request Body

없음

```http
GET /api/clubs/search?keyword=농구
Authorization: Bearer {ACCESS_TOKEN}
```

### 📌 Response Fields

동아리 목록 조회와 동일 (data가 검색 결과 배열)

### 📌 Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "PNU 농구동아리",
      "captain": { "userId": 1, "email": "...", "nickname": "농구왕", "profileImageUrl": null, "loginType": "EMAIL" },
      "logoUrl": null,
      "description": null,
      "createdAt": "2026-01-15T10:00:00",
      "updatedAt": "2026-01-15T10:00:00"
    }
  ],
  "message": "동아리 검색 성공"
}
```

### ⚠️ 예외 상황

| 상황 | 응답코드 | 메시지 |
| --- | --- | --- |
| 인증 실패 | 401 Unauthorized | 인증이 필요합니다. |

---

## 3. 동아리 정보 수정

`동아리 주장이 동아리 기본 정보(이름, 로고, 설명)를 수정하는 API`

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | Y |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| id | 동아리 ID | Number | 필수 |

### 📌 Query Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Request Body

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| name | 동아리 이름 | String | 선택, 100자 이내 |
| logoUrl | 로고 이미지 URL | String | 선택, 500자 이내 |
| description | 동아리 설명 | String | 선택 |

```http
PATCH /api/clubs/1/info
Content-Type: application/json
Authorization: Bearer {ACCESS_TOKEN}

{
  "name": "PNU 농구동아리",
  "logoUrl": "https://example.com/new-logo.png",
  "description": "부산대학교 농구 동아리입니다."
}
```

### 📌 Response Fields

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| success | 요청 성공 여부 | Boolean | |
| data | 수정된 동아리 정보 | Object | 동아리 목록 조회의 data[0] 구조와 동일 |
| message | 응답 메시지 | String | 예: `"동아리 정보가 성공적으로 수정되었습니다."` |

### 📌 Response

```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "PNU 농구동아리",
    "captain": { "userId": 1, "email": "...", "nickname": "농구왕", "profileImageUrl": null, "loginType": "EMAIL" },
    "logoUrl": "https://example.com/new-logo.png",
    "description": "부산대학교 농구 동아리입니다.",
    "createdAt": "2026-01-15T10:00:00",
    "updatedAt": "2026-02-21T15:30:00"
  },
  "message": "동아리 정보가 성공적으로 수정되었습니다."
}
```

### ⚠️ 예외 상황

| 상황 | 응답코드 | 메시지 |
| --- | --- | --- |
| 인증 실패 | 401 Unauthorized | 인증이 필요합니다. |
| 주장 권한 없음 | 403 Forbidden | 동아리 주장만 접근할 수 있습니다. |
| 동아리 없음 | 404 Not Found | 동아리를 찾을 수 없습니다. |
| 입력값 오류 | 400 Bad Request | 유효하지 않은 입력값입니다. |

---

## 4. 가입 신청 목록 조회

`동아리 주장이 가입을 신청한 유저 목록을 조회하는 API`

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | Y |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| id | 동아리 ID | Number | 필수 |

### 📌 Query Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Request Body

없음

```http
GET /api/clubs/1/join-requests
Authorization: Bearer {ACCESS_TOKEN}
```

### 📌 Response Fields

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| success | 요청 성공 여부 | Boolean | |
| data | 가입 신청 목록 배열 | Array | 대기(PENDING) 상태 신청만 포함 |
| data[].applicationId | 신청 ID | Number | |
| data[].user | 신청자 정보 | Object | |
| data[].user.userId | 사용자 ID | Number | |
| data[].user.email | 이메일 | String | |
| data[].user.nickname | 닉네임 | String | |
| data[].user.profileImageUrl | 프로필 이미지 URL | String/Null | |
| data[].user.loginType | 로그인 타입 | String | |
| data[].status | 신청 상태 | String | `PENDING` / `APPROVED` / `REJECTED` |
| data[].createdAt | 신청일시 | String | ISO 8601 형식 |
| data[].updatedAt | 수정일시 | String | ISO 8601 형식 |
| message | 응답 메시지 | String | 예: `"신청 현황 조회 성공"` |

### 📌 Response

```json
{
  "success": true,
  "data": [
    {
      "applicationId": 5,
      "user": {
        "userId": 3,
        "email": "applicant@example.com",
        "nickname": "농구맨",
        "profileImageUrl": null,
        "loginType": "EMAIL"
      },
      "status": "PENDING",
      "createdAt": "2026-02-20T14:00:00",
      "updatedAt": "2026-02-20T14:00:00"
    }
  ],
  "message": "신청 현황 조회 성공"
}
```

### ⚠️ 예외 상황

| 상황 | 응답코드 | 메시지 |
| --- | --- | --- |
| 인증 실패 | 401 Unauthorized | 인증이 필요합니다. |
| 주장 권한 없음 | 403 Forbidden | 동아리 주장만 접근할 수 있습니다. |
| 동아리 없음 | 404 Not Found | 동아리를 찾을 수 없습니다. |

---

## 5. 가입 신청 승인

`동아리 주장이 특정 유저의 가입 신청을 승인하는 API`

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | Y |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| id | 동아리 ID | Number | 필수 |
| userId | 가입 신청한 유저 ID | Number | 필수 |

### 📌 Query Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Request Body

없음

```http
POST /api/clubs/1/join-requests/3/approve
Authorization: Bearer {ACCESS_TOKEN}
```

### 📌 Response Fields

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| success | 요청 성공 여부 | Boolean | |
| data | null | Null | |
| message | 응답 메시지 | String | `"가입 신청이 승인되었습니다."` |

### 📌 Response

```json
{
  "success": true,
  "data": null,
  "message": "가입 신청이 승인되었습니다."
}
```

### ⚠️ 예외 상황

| 상황 | 응답코드 | 메시지 |
| --- | --- | --- |
| 인증 실패 | 401 Unauthorized | 인증이 필요합니다. |
| 주장 권한 없음 | 403 Forbidden | 동아리 주장만 접근할 수 있습니다. |
| 동아리 없음 | 404 Not Found | 동아리를 찾을 수 없습니다. |
| 사용자 없음 | 404 Not Found | 사용자를 찾을 수 없습니다. |
| 신청 없음 | 404 Not Found | 동아리 멤버를 찾을 수 없습니다. |

---

## 6. 가입 신청 거절

`동아리 주장이 특정 유저의 가입 신청을 거절하는 API`

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | Y |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| id | 동아리 ID | Number | 필수 |
| userId | 가입 신청한 유저 ID | Number | 필수 |

### 📌 Query Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Request Body

없음

```http
POST /api/clubs/1/join-requests/3/reject
Authorization: Bearer {ACCESS_TOKEN}
```

### 📌 Response Fields

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| success | 요청 성공 여부 | Boolean | |
| data | null | Null | |
| message | 응답 메시지 | String | `"가입 신청이 거절되었습니다."` |

### 📌 Response

```json
{
  "success": true,
  "data": null,
  "message": "가입 신청이 거절되었습니다."
}
```

### ⚠️ 예외 상황

가입 신청 승인과 동일

---

## 7. 주장 권한 위임

`현재 주장이 해당 동아리 멤버에게 주장 권한을 위임하는 API`

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | Y |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| id | 동아리 ID | Number | 필수 |

### 📌 Query Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Request Body

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| userId | 위임받을 사용자 ID | Number | 필수, 해당 동아리 승인된 멤버여야 함 |

```http
POST /api/clubs/1/transfer-captain
Content-Type: application/json
Authorization: Bearer {ACCESS_TOKEN}

{
  "userId": 2
}
```

### 📌 Response Fields

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| success | 요청 성공 여부 | Boolean | |
| data | null | Null | |
| message | 응답 메시지 | String | `"주장 권한이 성공적으로 위임되었습니다."` |

### 📌 Response

```json
{
  "success": true,
  "data": null,
  "message": "주장 권한이 성공적으로 위임되었습니다."
}
```

### ⚠️ 예외 상황

| 상황 | 응답코드 | 메시지 |
| --- | --- | --- |
| 인증 실패 | 401 Unauthorized | 인증이 필요합니다. |
| 주장 권한 없음 | 403 Forbidden | 동아리 주장만 접근할 수 있습니다. |
| 동아리 없음 | 404 Not Found | 동아리를 찾을 수 없습니다. |
| 사용자 없음 | 404 Not Found | 사용자를 찾을 수 없습니다. |
| 대상이 멤버 아님 | 404 Not Found | 동아리 멤버를 찾을 수 없습니다. |
| userId 미제공 | 400 Bad Request | 위임받을 사용자 ID는 필수입니다. |

---

## 8. 동아리 탈퇴

`로그인한 사용자가 해당 동아리에서 자진 탈퇴하는 API`

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | Y |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| id | 동아리 ID | Number | 필수 |

### 📌 Query Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Request Body

없음

```http
POST /api/clubs/1/leave
Authorization: Bearer {ACCESS_TOKEN}
```

### 📌 Response Fields

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| success | 요청 성공 여부 | Boolean | |
| data | null | Null | |
| message | 응답 메시지 | String | `"동아리에서 탈퇴했습니다."` |

### 📌 Response

```json
{
  "success": true,
  "data": null,
  "message": "동아리에서 탈퇴했습니다."
}
```

### ⚠️ 예외 상황

| 상황 | 응답코드 | 메시지 |
| --- | --- | --- |
| 인증 실패 | 401 Unauthorized | 인증이 필요합니다. |
| 동아리 없음 | 404 Not Found | 동아리를 찾을 수 없습니다. |
| 멤버 아님 | 404 Not Found | 동아리 멤버를 찾을 수 없습니다. |
| 주장 탈퇴 시도 | 403 Forbidden | 주장은 권한을 위임하기 전까지 탈퇴할 수 없습니다. |

---

## 9. 멤버 추방

`동아리 주장이 특정 멤버를 강제 추방하는 API`

### 📌 Request Header

| 이름 | 설명 | 필수 |
| --- | --- | --- |
| Content-Type | 요청 바디 타입 (`application/json`) | Y |
| Authorization | 액세스 토큰 기반 인증 (Bearer {ACCESS_TOKEN}) | Y |

### 📌 Path Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| id | 동아리 ID | Number | 필수 |
| userId | 추방할 멤버의 사용자 ID | Number | 필수 |

### 📌 Query Parameter

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| - | - | - | - |

### 📌 Request Body

없음

```http
DELETE /api/clubs/1/members/3
Authorization: Bearer {ACCESS_TOKEN}
```

### 📌 Response Fields

| 이름 | 설명 | Type | 기타 |
| --- | --- | --- | --- |
| success | 요청 성공 여부 | Boolean | |
| data | null | Null | |
| message | 응답 메시지 | String | `"멤버를 추방했습니다."` |

### 📌 Response

```json
{
  "success": true,
  "data": null,
  "message": "멤버를 추방했습니다."
}
```

### ⚠️ 예외 상황

| 상황 | 응답코드 | 메시지 |
| --- | --- | --- |
| 인증 실패 | 401 Unauthorized | 인증이 필요합니다. |
| 주장 권한 없음 | 403 Forbidden | 동아리 주장만 접근할 수 있습니다. |
| 동아리 없음 | 404 Not Found | 동아리를 찾을 수 없습니다. |
| 대상 멤버 없음 | 404 Not Found | 동아리 멤버를 찾을 수 없습니다. |
| 주장 추방 시도 | 403 Forbidden | 주장은 권한을 위임하기 전까지 탈퇴할 수 없습니다. |
