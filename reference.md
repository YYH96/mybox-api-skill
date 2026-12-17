# MYBOX Open API 사용 가이드

네이버 MYBOX Open API 공식 문서(`developers.mybox.naver.com`)를 한 파일로 정리한 문서입니다.
2026-12-11 기준 공식 문서 내용을 요약·재구성했습니다. 최신 내용은 각 API의 공식 문서 링크에서 확인하세요.

> ⚠️ 네이버 공식 문서가 아닌 개인 정리본입니다.

> 예시 명령(`curl`)은 이해를 돕기 위해 정리하면서 덧붙인 것입니다. 원문에는 응답 예시만 있습니다.

---

## 목차

- [0. 빠른 시작 (.env 설정)](#0-빠른-시작-env-설정)
- [1. 시작하기](#1-시작하기)
  - [토큰 발급](#11-개인-액세스-토큰pat-발급) · [토큰 관리](#12-토큰-관리) · [계정 상태](#13-계정-상태) · [사용 한도](#14-api-사용-한도) · [지원 범위](#15-open-api-지원-범위)
- [2. 공통 사항](#2-공통-사항)
  - [기본 URL과 인증](#21-기본-url과-인증) · [페이징](#22-페이징-cursor) · [공통 객체](#23-공통-객체-파일폴더-항목) · [에러](#24-에러)
- [3. API 한눈에 보기](#3-api-한눈에-보기)
- [4. API 상세](#4-api-상세)
  - 저장공간: [내 파일 속성 조회](#41-내-파일-속성-조회) · [휴지통 자동 삭제 주기 설정](#420-휴지통-자동-삭제-주기-설정)
  - 조회: [루트 목록](#42-루트-파일폴더-목록-조회) · [폴더 내 목록](#43-특정-폴더-내-파일폴더-목록-조회) · [개별 속성](#44-개별-파일폴더-속성-조회)
  - 파일/폴더 작업: [폴더 생성](#45-폴더-생성) · [업로드](#46-파일-업로드-url-생성) · [다운로드](#47-파일-다운로드-url-생성) · [복사](#48-파일폴더-복사) · [삭제](#49-파일폴더-삭제) · [이동](#410-파일폴더-이동) · [이름 변경](#411-파일폴더-이름-변경)
  - 즐겨찾기: [표시](#412-파일폴더-즐겨찾기-표시) · [해제](#413-파일폴더-즐겨찾기-표시-해제)
  - 검색: [파일 검색](#414-파일-검색) · [폴더 검색](#415-폴더-검색)
  - 휴지통: [목록](#416-휴지통-파일폴더-목록-조회) · [복원](#417-휴지통-파일폴더-복원) · [개별 영구 삭제](#418-휴지통-파일폴더-삭제) · [전체 비우기](#419-휴지통-전체-삭제)
- [5. 자주 쓰는 흐름](#5-자주-쓰는-흐름)

---

## 0. 빠른 시작 (.env 설정)

1. MYBOX에서 개인 액세스 토큰(PAT)을 발급합니다. → [1.1 토큰 발급](#11-개인-액세스-토큰pat-발급)
2. 작업 폴더에 `.env` 파일을 만들고 토큰을 넣습니다.

   ```dotenv
   # .env
   MYBOX_PAT=mbx_pat_여기에_본인_토큰
   ```

3. `.env`가 저장소에 올라가지 않도록 `.gitignore`에 추가합니다.

   ```gitignore
   .env
   ```

4. 셸에서 불러온 뒤 호출해 봅니다. 아래 문서의 모든 `curl` 예시는 `$MYBOX_PAT` 환경변수를 사용합니다.

   ```bash
   # macOS / Linux / Git Bash
   set -a; source .env; set +a
   curl -H "Authorization: Bearer $MYBOX_PAT" https://open-api.mybox.naver.com/v1/drive/storage
   ```

   ```powershell
   # Windows PowerShell
   Get-Content .env | ForEach-Object { if ($_ -match '^\s*([^#=]+)=(.*)$') { Set-Item "env:$($matches[1].Trim())" $matches[2].Trim() } }
   curl.exe -H "Authorization: Bearer $env:MYBOX_PAT" https://open-api.mybox.naver.com/v1/drive/storage
   ```

> 🔒 토큰은 계정 비밀번호와 같습니다. `.env` 파일이나 토큰 값을 다른 사람에게 보내거나 공개된 곳에 올리지 마세요.

---

## 1. 시작하기

> 📄 공식 문서: <https://developers.mybox.naver.com/getting-started>

### 1.1 개인 액세스 토큰(PAT) 발급

1. MYBOX 웹에 네이버 아이디로 로그인합니다.
2. **설정 > 계정 및 개인 액세스 토큰 관리**에서 **토큰 생성**을 누릅니다.
3. 토큰 **이름**과 **유효기간**을 정합니다.
4. 만들어진 토큰은 **생성할 때 한 번만 보여 주므로** 바로 복사해서 안전한 곳에 보관합니다.

- 계정당 토큰은 **최대 5개**까지 만들 수 있습니다.
- 토큰 형식 예: `mbx_pat_xxxxxxxx`

### 1.2 토큰 관리

- 유효기간은 **30 / 60 / 90 / 180일** 중에서 고릅니다. 만료된 토큰으로는 API를 쓸 수 없으니, 만료 전에 새 토큰을 만드세요.
- 토큰이 유출되면 다른 사람이 계정에 접근할 수 있습니다. 코드 저장소나 공개된 곳에 올리지 마세요.
- 짧은 시간에 대량으로 호출하거나 어뷰징이 감지되면 **사전 경고 없이 이용이 제한**될 수 있습니다.
- 쓰지 않는 토큰은 **설정 > 계정 및 개인 액세스 토큰 관리**에서 삭제하세요.

### 1.3 계정 상태

- 계정이 **용량 초과** 상태이거나 **징계 처리**되었으면, 그 계정의 토큰으로 호출한 API는 실패합니다.
- **휴면 계정**은 휴면 전에 만든 토큰으로 API를 호출하면 로그인한 것으로 간주되어 휴면이 해제됩니다.

### 1.4 API 사용 한도

모든 요금제(30GB · 80GB · 180GB · 330GB · 2TB · 5TB · 10TB · 20TB)에 같은 한도가 적용됩니다.

| API | 한도 |
|---|---|
| 다운로드 | 50,000회 / 일 |
| 검색 | 30회 / 분 |
| 삭제 · 복원 · 그 외 기능 | API 1개당 240회 / 분 |

- 일 한도는 매일, API별 분당 한도는 매분 초기화됩니다.
- **2026-12-31까지** 한시적으로 모든 요금제에 같은 한도를 적용합니다. 그 이후에는 요금제별로 달라질 수 있습니다.
- 한도를 넘으면 `429 PLAT-429 TOO_MANY_REQUESTS`가 옵니다.

### 1.5 Open API 지원 범위

MYBOX에 저장된 모든 폴더와 파일을 다룰 수 있습니다. 다만 다음 두 가지는 Open API로 접근할 수 없고, PC 웹과 모바일 앱에서만 볼 수 있습니다.

- **암호 폴더** (180GB 이상 요금제에서 제공)
- **공유 받은 폴더**

---

## 2. 공통 사항

### 2.1 기본 URL과 인증

```
https://open-api.mybox.naver.com
```

모든 요청에 개인 액세스 토큰을 Bearer 토큰으로 담아 보냅니다.

| 헤더 | 값 |
|---|---|
| `Authorization` | `Bearer {PAT}` (예: `Bearer mbx_pat_xxxxxxxx`) |
| `Content-Type` | 요청 바디가 있는 API는 `application/json` |

```bash
# .env에서 MYBOX_PAT를 불러온 상태 (0. 빠른 시작 참고)
curl -H "Authorization: Bearer $MYBOX_PAT" \
     https://open-api.mybox.naver.com/v1/drive/storage
```

### 2.2 페이징 (cursor)

목록·검색 API는 결과를 페이지 단위로 나눠서 줍니다.

1. 첫 요청은 `cursor` 없이 보냅니다.
2. 응답의 `responseMetaData.nextCursor` 값을 다음 요청의 `cursor` 쿼리 파라미터로 넣습니다.
3. `nextCursor`가 없으면 마지막 페이지입니다.

| API 종류 | `count` 범위 | 기본값 |
|---|---|---|
| 목록 조회 (루트, 폴더, 휴지통) | 최대 1,000 | 100 |
| 검색 (파일, 폴더) | 20 ~ 200 | 20 |

### 2.3 공통 객체: 파일/폴더 항목

목록 조회 API의 `resources[]` 항목(`openapi.resourceItem`)입니다. 개별 속성 조회 응답도 같은 필드를 씁니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `resourceId` | string | 파일/폴더 ID (다른 API에서 쓰는 ID) |
| `parentId` | string | 상위 폴더 ID |
| `name` | string | 파일/폴더 이름 |
| `type` | string | 파일/폴더 타입 (예: `file`) |
| `category` | string | 파일 종류 (선택, 예: `image`) |
| `size` | integer | 파일 크기 (byte) |
| `isFavorite` | boolean | 즐겨찾기 여부 |
| `isHidden` | boolean | 숨김 여부 |
| `createdAt` | string | 생성 일시 |
| `modifiedAt` | string | 최근 수정 일시 |
| `accessedAt` | string | 최근 열람 일시 |
| `lastModifiedBy` | string | 최근 수정한 사용자 |

일시는 `2026-08-11T09:00:00+09:00` 형식(ISO 8601, KST)입니다.

### 2.4 에러

모든 API가 같은 에러 형식을 씁니다.

```json
{
  "code": "PLAT-400",
  "message": "BAD_REQUEST",
  "requestId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "timestamp": "2026-06-18T16:30:00+09:00"
}
```

| HTTP | code | message | 참고 |
|---|---|---|---|
| 400 | PLAT-400 | BAD_REQUEST | 파라미터 오류 |
| 401 | PLAT-401 | UNAUTHORIZED | 토큰 없음·만료·잘못됨 |
| 403 | PLAT-403 | FORBIDDEN | 권한 없음 (암호 폴더, 공유 받은 폴더 등) |
| 404 | PLAT-404 | NOT_FOUND | 파일/폴더 없음 |
| 409 | PLAT-409 | CONFLICT | 같은 이름 충돌 등 |
| 422 | PLAT-422 | UNPROCESSABLE_ENTITY | 처리할 수 없는 요청 |
| 423 | PLAT-423 | LOCKED | 리소스 잠김 |
| 429 | PLAT-429 | TOO_MANY_REQUESTS | 사용 한도 초과 |
| 500 | PLAT-500 | INTERNAL_SERVER_ERROR | 서버 오류 |
| 502 | PLAT-502 | BAD_GATEWAY | 게이트웨이 오류 |
| 503 | PLAT-503 | SERVICE_UNAVAILABLE | 서비스 일시 중단 |
| 507 | PLAT-507 | INSUFFICIENT_STORAGE | 용량 부족 |

> "참고" 열은 정리하면서 덧붙인 일반적인 의미입니다. 원문에는 HTTP · code · message만 있습니다.

---

## 3. API 한눈에 보기

| # | 기능 | Method | Endpoint | 성공 |
|---|---|---|---|---|
| 4.1 | 내 파일 속성 조회 | `GET` | `/v1/drive/storage` | 200 |
| 4.2 | 루트 파일/폴더 목록 조회 | `GET` | `/v1/drive/resources` | 200 |
| 4.3 | 특정 폴더 내 파일/폴더 목록 조회 | `GET` | `/v1/drive/folders/{folderId}/resources` | 200 |
| 4.4 | 개별 파일/폴더 속성 조회 | `GET` | `/v1/drive/resources/{resourceId}` | 200 |
| 4.5 | 폴더 생성 | `POST` | `/v1/drive/folders` | 201 |
| 4.6 | 파일 업로드 URL 생성 | `POST` | `/v1/drive/files` | 201 |
| 4.7 | 파일 다운로드 URL 생성 | `GET` | `/v1/drive/files/{fileId}/download` | 200 |
| 4.8 | 파일/폴더 복사 | `POST` | `/v1/drive/resources/{resourceId}/copy` | 201 |
| 4.9 | 파일/폴더 삭제 (휴지통으로) | `DELETE` | `/v1/drive/resources/{resourceId}` | 204 |
| 4.10 | 파일/폴더 이동 | `POST` | `/v1/drive/resources/{resourceId}/move` | 200 |
| 4.11 | 파일/폴더 이름 변경 | `POST` | `/v1/drive/resources/{resourceId}/rename` | 200 |
| 4.12 | 즐겨찾기 표시 | `POST` | `/v1/drive/resources/{resourceId}/favorite` | 200 |
| 4.13 | 즐겨찾기 표시 해제 | `POST` | `/v1/drive/resources/{resourceId}/unfavorite` | 200 |
| 4.14 | 파일 검색 | `GET` | `/v1/search/resources/files` | 200 |
| 4.15 | 폴더 검색 | `GET` | `/v1/search/resources/folders` | 200 |
| 4.16 | 휴지통 파일/폴더 목록 조회 | `GET` | `/v1/drive/trash` | 200 |
| 4.17 | 휴지통 파일/폴더 복원 | `POST` | `/v1/drive/trash/{resourceId}/restore` | 200 |
| 4.18 | 휴지통 파일/폴더 삭제 (영구) | `DELETE` | `/v1/drive/trash/{resourceId}` | 204 |
| 4.19 | 휴지통 전체 삭제 (영구) | `DELETE` | `/v1/drive/trash` | 204 |
| 4.20 | 휴지통 자동 삭제 주기 설정 | `PATCH` | `/v1/drive/storage` | 200 |

---

## 4. API 상세

> 모든 API는 `Authorization: Bearer {PAT}` 헤더가 필요하고, 에러는 [2.4 에러](#24-에러) 형식을 따릅니다. 아래에서는 반복하지 않습니다.

### 4.1 내 파일 속성 조회

`GET /v1/drive/storage`

총 이용 가능 용량, 사용한 용량, 파일 종류별 개수, 업로드할 수 있는 파일 최대 크기, 휴지통 자동 삭제 주기를 조회합니다.
`quotaBytes`는 나눠쓰기/메일로 분배한 용량까지, `usedBytes`는 나눠쓰기한 용량까지 합산한 값입니다.

**응답 200**

| 필드 | 타입 | 설명 |
|---|---|---|
| `quotaBytes` | integer | 총 이용 가능 용량 |
| `usedBytes` | integer | 사용한 용량 |
| `maxFileBytes` | integer | 업로드할 수 있는 파일 최대 크기 |
| `trashAutoDeleteDays` | integer | 휴지통 자동 삭제 주기(일) |
| `fileCounts` | object | 파일 종류별 개수: `total`, `image`, `video`, `audio`, `document`, `archive`, `executable`(.exe, .app 등), `etc` |

```json
{
  "fileCounts": { "archive": 5, "audio": 8, "document": 30, "etc": 23,
                  "executable": 2, "image": 40, "total": 120, "video": 12 },
  "maxFileBytes": 53687091200,
  "quotaBytes": 32212254720,
  "trashAutoDeleteDays": 5,
  "usedBytes": 5368709120
}
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/dms_storage>

---

### 4.2 루트 파일/폴더 목록 조회

`GET /v1/drive/resources`

루트에 있는 파일/폴더를 페이지 단위로 조회합니다.

**쿼리 파라미터**

| 이름 | 필수 | 설명 |
|---|---|---|
| `sort` | 선택 | `기준,순서` 형식. 기준: `name`, `createdAt`, `modifiedAt`, `accessedAt` / 순서: `asc`, `desc` (예: `name,asc`). 정렬과 관계없이 항상 **폴더 → 파일** 순서로 나옵니다. |
| `count` | 선택 | 페이지 크기, 최대 1,000 (기본 100) |
| `cursor` | 선택 | 이전 응답의 `nextCursor` |

**응답 200**

| 필드 | 타입 | 설명 |
|---|---|---|
| `fileCount` | integer | 루트 바로 안의 파일 수 (하위 폴더 제외) |
| `subFolderCount` | integer | 루트 바로 아래의 폴더 수 (하위 폴더 제외) |
| `resources` | object[] | [파일/폴더 항목](#23-공통-객체-파일폴더-항목) 목록 |
| `responseMetaData.nextCursor` | string | 다음 페이지 cursor (선택) |

```json
{
  "fileCount": 12,
  "resources": [
    {
      "accessedAt": "2026-08-11T09:00:00+09:00",
      "category": "image",
      "createdAt": "2026-08-11T09:00:00+09:00",
      "isFavorite": false,
      "isHidden": false,
      "lastModifiedBy": "mybox_user",
      "modifiedAt": "2026-08-11T09:00:00+09:00",
      "name": "회의록.pdf",
      "parentId": "Kd7ZmR2vT9xQ4nB6wL1yHc3pJ8sF5gA0uE",
      "resourceId": "hV3sQ9pLzR2mT7kXwB5nDcF8gJ4yA6uE0o",
      "size": 1048576,
      "type": "file"
    }
  ],
  "responseMetaData": { "nextCursor": "MjA" },
  "subFolderCount": 3
}
```

```bash
curl -H "Authorization: Bearer $MYBOX_PAT" \
  "https://open-api.mybox.naver.com/v1/drive/resources?sort=name,asc&count=100"
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/dms_root>

---

### 4.3 특정 폴더 내 파일/폴더 목록 조회

`GET /v1/drive/folders/{folderId}/resources`

특정 폴더 안의 파일/폴더를 페이지 단위로 조회합니다.

| 경로 파라미터 | 설명 |
|---|---|
| `folderId` | 폴더 ID. 루트 목록 조회 응답에서 받은 `resourceId`를 그대로 씁니다. |

- 쿼리 파라미터(`sort`, `count`, `cursor`)와 응답 형식은 [4.2 루트 목록 조회](#42-루트-파일폴더-목록-조회)와 같습니다.
- `fileCount`와 `subFolderCount`는 **이 폴더 바로 안**의 개수입니다.

```bash
curl -H "Authorization: Bearer $MYBOX_PAT" \
  "https://open-api.mybox.naver.com/v1/drive/folders/{folderId}/resources?count=100"
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/dms_list>

---

### 4.4 개별 파일/폴더 속성 조회

`GET /v1/drive/resources/{resourceId}`

파일 또는 폴더 하나의 속성을 조회합니다.

**응답 200**: [공통 항목](#23-공통-객체-파일폴더-항목) 필드에 아래 두 필드가 더해집니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `fileCount` | integer | 이 폴더 바로 안의 파일 수. **파일을 조회하면 없음** |
| `subFolderCount` | integer | 이 폴더 바로 아래의 폴더 수. **파일을 조회하면 없음** |

```json
{
  "accessedAt": "2026-08-11T09:00:00+09:00",
  "category": "image",
  "createdAt": "2026-08-11T09:00:00+09:00",
  "fileCount": 12,
  "isFavorite": false,
  "isHidden": false,
  "lastModifiedBy": "mybox_user",
  "modifiedAt": "2026-08-11T09:00:00+09:00",
  "name": "회의록.pdf",
  "parentId": "Kd7ZmR2vT9xQ4nB6wL1yHc3pJ8sF5gA0uE",
  "resourceId": "hV3sQ9pLzR2mT7kXwB5nDcF8gJ4yA6uE0o",
  "size": 1048576,
  "subFolderCount": 3,
  "type": "file"
}
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/dms_resourceId>

---

### 4.5 폴더 생성

`POST /v1/drive/folders`

**요청 바디**

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `folderName` | string | 필수 | 만들 폴더 이름 |
| `parentId` | string | 선택 | 상위 폴더 ID (생략하면 루트에 생성) |

**응답 201**

```json
{ "name": "업무자료", "resourceId": "Kd7ZmR2vT9xQ4nB6wL1yHc3pJ8sF5gA0uE" }
```

```bash
curl -X POST -H "Authorization: Bearer $MYBOX_PAT" -H "Content-Type: application/json" \
  -d '{"folderName":"업무자료"}' \
  https://open-api.mybox.naver.com/v1/drive/folders
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/files_create_folder>

---

### 4.6 파일 업로드 URL 생성

`POST /v1/drive/files`

파일을 올릴 수 있는 URL을 받습니다. 업로드는 **두 단계**입니다.
① 이 API로 `uploadUrl` 받기 → ② 그 URL로 파일 본문을 `multipart/form-data`로 POST

**요청 바디**

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `fileName` | string | 필수 | 업로드할 파일 이름. 확장자를 유지하려면 **확장자까지** 넣으세요. |
| `fileSize` | integer | 필수 | 파일 크기(byte), 0 이상. 빠뜨리면 오류가 날 수 있습니다. |
| `parentId` | string | 선택 | 업로드할 폴더 ID (생략하면 루트) |
| `isOverwrite` | boolean | 선택 | 같은 이름이 있으면 덮어쓸지 여부 |
| `resume` | boolean | 선택 | 이어 올리기. 중단된 업로드를 이어서 올리려면 `true`와 함께 `modifiedTime`을 보냅니다. |
| `modifiedTime` | string | 선택 | 파일 수정 일시. `resume`과 함께 보냅니다. |

**응답 201**

| 필드 | 타입 | 설명 |
|---|---|---|
| `uploadUrl` | string | 업로드용 URL. **48시간 유효**, 한 번 업로드하면 다시 쓸 수 없습니다. `multipart/form-data`의 **`Filedata`** 항목으로 POST 합니다. |
| `offset` | integer | 이어 올리기 시작 지점 (이어 올리기가 아니면 0) |

```json
{ "offset": 0, "uploadUrl": "https://{storage-domain}/v1/storage/upload?auth=4&stoken=..." }
```

```bash
# ① 업로드 URL 받기
FILE=./report.pdf
NAME=$(basename "$FILE")
SIZE=$(wc -c < "$FILE" | tr -d ' ')   # Linux·macOS 모두 동작 (stat -c는 Linux 전용)
BODY=$(jq -n --arg n "$NAME" --argjson s "$SIZE" '{fileName: $n, fileSize: $s}')
RESP=$(curl -s -X POST -H "Authorization: Bearer $MYBOX_PAT" -H "Content-Type: application/json" \
  -d "$BODY" https://open-api.mybox.naver.com/v1/drive/files)
UPLOAD_URL=$(printf '%s' "$RESP" | jq -r '.uploadUrl // empty')

# ② 파일 올리기 (필드 이름은 Filedata). ①이 실패했으면 에러를 보여 주고 멈춥니다.
if [ -z "$UPLOAD_URL" ]; then
  printf '%s' "$RESP" | jq '{code, message}'
else
  curl -s -X POST -F "Filedata=@$FILE" "$UPLOAD_URL"
fi
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/files_upload>

---

### 4.7 파일 다운로드 URL 생성

`GET /v1/drive/files/{fileId}/download`

파일을 받을 수 있는 1회용 URL을 만듭니다.

**응답 200**

| 필드 | 타입 | 설명 |
|---|---|---|
| `downloadUrl` | string | 1회용 다운로드 URL (**10분 유효**) |
| `expiresIn` | integer | URL 만료까지 남은 시간(초) |

```json
{ "downloadUrl": "https://{storage-domain}/v1/storage/download?auth=3&resourceKey=...&atoken=...", "expiresIn": 600 }
```

```bash
URL=$(curl -s -H "Authorization: Bearer $MYBOX_PAT" \
  https://open-api.mybox.naver.com/v1/drive/files/{fileId}/download | jq -r '.downloadUrl // empty')
[ -n "$URL" ] && curl -sL -o downloaded.pdf "$URL"
```

> 다운로드는 하루 **50,000회** 한도가 있습니다.

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/files_download>

---

### 4.8 파일/폴더 복사

`POST /v1/drive/resources/{resourceId}/copy`

**요청 바디** (모두 선택)

| 이름 | 타입 | 설명 |
|---|---|---|
| `parentId` | string | 복사본을 둘 폴더 ID (생략하면 루트) |
| `name` | string | 복사본 이름 (생략하면 원본 이름). 확장자를 유지하려면 확장자까지 넣으세요. |
| `isOverwrite` | boolean | 같은 이름이 있으면 덮어쓸지 여부 (기본 `false`) |

**응답 201**

```json
{ "name": "회의록.pdf", "resourceId": "hV3sQ9pLzR2mT7kXwB5nDcF8gJ4yA6uE0o" }
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/files_copy>

---

### 4.9 파일/폴더 삭제

`DELETE /v1/drive/resources/{resourceId}`

파일/폴더를 **휴지통으로 옮깁니다**. 영구 삭제가 아니라서 [4.17 복원](#417-휴지통-파일폴더-복원)으로 되살릴 수 있습니다.

**응답 204** (본문 없음)

```bash
curl -X DELETE -H "Authorization: Bearer $MYBOX_PAT" \
  https://open-api.mybox.naver.com/v1/drive/resources/{resourceId}
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/files_delete>

---

### 4.10 파일/폴더 이동

`POST /v1/drive/resources/{resourceId}/move`

**요청 바디**

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `parentId` | string | 필수 | 옮길 위치의 폴더 ID |
| `isOverwrite` | boolean | 선택 | 같은 이름이 있으면 덮어쓸지 여부 (기본 `false`) |

**응답 200**

```bash
curl -X POST -H "Authorization: Bearer $MYBOX_PAT" -H "Content-Type: application/json" \
  -d '{"parentId":"{folderId}"}' \
  https://open-api.mybox.naver.com/v1/drive/resources/{resourceId}/move
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/files_move>

---

### 4.11 파일/폴더 이름 변경

`POST /v1/drive/resources/{resourceId}/rename`

이름을 바꿔도 **ID(`resourceId`)는 그대로**입니다.

**요청 바디**

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `name` | string | 필수 | 새 이름. 확장자를 유지하려면 확장자까지 넣으세요. |

**응답 200**

```json
{ "name": "회의록.pdf" }
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/files_rename>

---

### 4.12 파일/폴더 즐겨찾기 표시

`POST /v1/drive/resources/{resourceId}/favorite`

이미 즐겨찾기한 항목에 호출해도 200으로 응답합니다.

**응답 200**

```json
{ "isFavorite": true, "resourceId": "hV3sQ9pLzR2mT7kXwB5nDcF8gJ4yA6uE0o" }
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/dms_favorite>

---

### 4.13 파일/폴더 즐겨찾기 표시 해제

`POST /v1/drive/resources/{resourceId}/unfavorite`

이미 해제한 항목에 호출해도 200으로 응답합니다.

**응답 200**

```json
{ "isFavorite": false, "resourceId": "hV3sQ9pLzR2mT7kXwB5nDcF8gJ4yA6uE0o" }
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/dms_unfavorite>

---

### 4.14 파일 검색

`GET /v1/search/resources/files`

`q`, `category`, `startDate`/`endDate` 중 **최소 하나**는 넣어야 합니다.

**쿼리 파라미터** (모두 선택)

| 이름 | 설명 |
|---|---|
| `q` | 검색어. 공백과 확장자는 AND 조건으로 처리합니다. (예: `1월 회의록 pdf`) |
| `category` | 파일 종류: `image`, `video`, `audio`, `document`, `archive`, `executable`, `etc` |
| `startDate` / `endDate` | 검색 기간 (예: `2026-01-01T00:00:00+09:00`) |
| `dateField` | 기간 기준: `created`(기본) 또는 `modified` |
| `parentPath` | 이 폴더 아래에서만 검색 |
| `count` | 페이지 크기 20 ~ 200 (기본 20) |
| `cursor` | 이전 응답의 `nextCursor` |

**응답 200**: `resources[]` 항목

| 필드 | 설명 |
|---|---|
| `resourceId` | 파일 ID |
| `name` | 파일 이름 |
| `category` | 파일 종류 |
| `size` | 파일 크기 |
| `path` | 파일 전체 경로 (예: `/문서/사진.jpg`) |
| `parentId` / `parentPath` | 상위 폴더 ID / 경로 |
| `createdAt` / `modifiedAt` | 생성 / 수정 일시 |

```json
{
  "resources": [
    {
      "category": "image",
      "createdAt": "2026-06-26T15:04:05+09:00",
      "modifiedAt": "2026-06-26T15:04:05+09:00",
      "name": "사진.jpg",
      "parentId": "bnZfZHJpdmUwNDN8MjU1Nzg1MzIxMjU0NTJ8RHww",
      "parentPath": "/문서/",
      "path": "/문서/사진.jpg",
      "resourceId": "bnZfZHJpdmUwNDN8Mjk5MTIzNDU2Nzg5MDF8Rnww",
      "size": 1048576
    }
  ],
  "responseMetaData": { "nextCursor": "Mjk5MTIzNDU2Nzg5MDE" }
}
```

```bash
curl -G -H "Authorization: Bearer $MYBOX_PAT" \
  --data-urlencode "q=회의록 pdf" --data-urlencode "count=50" \
  https://open-api.mybox.naver.com/v1/search/resources/files
```

> 검색은 **분당 30회** 한도가 있습니다.

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/search_files_resources>

---

### 4.15 폴더 검색

`GET /v1/search/resources/folders`

`q`, `path`, `startDate`/`endDate` 중 **최소 하나**는 넣어야 합니다.

**쿼리 파라미터** (모두 선택)

| 이름 | 설명 |
|---|---|
| `q` | 검색어. 공백은 AND 조건으로 처리합니다. (예: `1월 프로젝트`) |
| `path` | 지정한 폴더에서만 검색합니다. **넣으면 다른 조건은 모두 무시됩니다.** |
| `startDate` / `endDate` | 검색 기간 |
| `dateField` | 기간 기준: `created`(기본) 또는 `modified` |
| `parentPath` | 이 폴더 아래에서만 검색 |
| `count` | 페이지 크기 20 ~ 200 (기본 20) |
| `cursor` | 이전 응답의 `nextCursor` |

**응답 200**: `resources[]` 항목은 `resourceId`, `name`, `path`, `parentId`, `parentPath`, `createdAt`, `modifiedAt`입니다.

```json
{
  "resources": [
    {
      "createdAt": "2026-06-26T15:04:05+09:00",
      "modifiedAt": "2026-06-26T15:04:05+09:00",
      "name": "사진",
      "parentId": "bnZfZHJpdmUwNDN8MjU1Nzg1MzIxMjU0NTJ8RHww",
      "parentPath": "/문서/",
      "path": "/문서/사진/",
      "resourceId": "bnZfZHJpdmUwNDN8MjU1Nzg1MzIxMjY3ODl8RHww"
    }
  ],
  "responseMetaData": { "nextCursor": "Mjk5MTIzNDU2Nzg5MDE" }
}
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/search_folders_resources>

---

### 4.16 휴지통 파일/폴더 목록 조회

`GET /v1/drive/trash`

**쿼리 파라미터**

| 이름 | 설명 |
|---|---|
| `sort` | `기준,순서`. 기준: `deletedAt`, `name`, `type`, `location`, `size` / 순서: `asc`, `desc` (기본 `deletedAt,desc`) |
| `count` | 페이지 크기, 최대 1,000 (기본 100) |
| `cursor` | 이전 응답의 `nextCursor` |

**응답 200**: 형식은 [4.2 루트 목록 조회](#42-루트-파일폴더-목록-조회)와 같습니다. 항목에는 `deletedAt`(휴지통으로 옮긴 일시)이 더해지고, `isFavorite`와 `isHidden`은 없습니다.

```json
{
  "fileCount": 12,
  "resources": [
    {
      "accessedAt": "2026-08-11T09:00:00+09:00",
      "category": "image",
      "createdAt": "2026-08-11T09:00:00+09:00",
      "deletedAt": "2026-08-11T10:00:00+09:00",
      "lastModifiedBy": "mybox_user",
      "modifiedAt": "2026-08-11T09:00:00+09:00",
      "name": "회의록.pdf",
      "parentId": "Kd7ZmR2vT9xQ4nB6wL1yHc3pJ8sF5gA0uE",
      "resourceId": "hV3sQ9pLzR2mT7kXwB5nDcF8gJ4yA6uE0o",
      "size": 1048576,
      "type": "file"
    }
  ],
  "responseMetaData": { "nextCursor": "MjA" },
  "subFolderCount": 3
}
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/dms_trash_list>

---

### 4.17 휴지통 파일/폴더 복원

`POST /v1/drive/trash/{resourceId}/restore`

휴지통의 파일/폴더를 **원래 위치로** 되돌립니다.

**요청 바디**

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `isOverwrite` | boolean | 선택 | 원래 위치에 같은 이름이 있으면 덮어쓸지 여부 (기본 `false`) |

**응답 200**

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/files_trash_restore>

---

### 4.18 휴지통 파일/폴더 삭제

`DELETE /v1/drive/trash/{resourceId}`

휴지통에 있는 파일/폴더 하나를 **영구 삭제**합니다. 되돌릴 수 없습니다.

**응답 204** (본문 없음)

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/files_trash_clean_resourceId>

---

### 4.19 휴지통 전체 삭제

`DELETE /v1/drive/trash`

휴지통을 비웁니다. 휴지통의 모든 파일/폴더가 **영구 삭제**되고 되돌릴 수 없습니다.

**응답 204** (본문 없음)

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/files_trash_clean>

---

### 4.20 휴지통 자동 삭제 주기 설정

`PATCH /v1/drive/storage`

**요청 바디**

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `trashAutoDeleteDays` | integer | 필수 | `0`(끄기), `5`, `15`, `30`, `50` 중 하나 (일 단위) |

**응답 200**

```json
{ "trashAutoDeleteDays": 5 }
```

```bash
curl -X PATCH -H "Authorization: Bearer $MYBOX_PAT" -H "Content-Type: application/json" \
  -d '{"trashAutoDeleteDays":30}' \
  https://open-api.mybox.naver.com/v1/drive/storage
```

> 📄 공식 문서: <https://developers.mybox.naver.com/docs/dms_trash_routine>

---

## 5. 자주 쓰는 흐름

### 폴더를 찾아 들어가기

```
GET /v1/drive/resources                         → 루트 목록에서 폴더의 resourceId 확인
GET /v1/drive/folders/{folderId}/resources      → 그 폴더 안 목록
(nextCursor가 있으면 cursor로 다음 페이지 반복)
```

경로를 알고 있으면 `GET /v1/search/resources/folders?path=/문서/사진/`로 바로 찾을 수도 있습니다.

### 새 폴더를 만들고 파일 올리기

```
POST /v1/drive/folders        {"folderName":"백업"}                  → resourceId
POST /v1/drive/files          {"fileName":"a.zip","fileSize":N,"parentId":"<resourceId>"} → uploadUrl
POST {uploadUrl}              multipart/form-data, Filedata=@a.zip
```

### 파일 내려받기

```
GET  /v1/drive/files/{fileId}/download   → downloadUrl (10분 유효, 1회용)
GET  {downloadUrl}
```

### 지우기와 되살리기

```
DELETE /v1/drive/resources/{id}          → 휴지통으로 이동 (되살릴 수 있음)
POST   /v1/drive/trash/{id}/restore      → 원래 위치로 복원
DELETE /v1/drive/trash/{id}              → 영구 삭제 (되돌릴 수 없음)
```

---

## 참고

- 공식 문서: <https://developers.mybox.naver.com/getting-started>
- 이 문서는 개인이 정리한 요약본입니다. 사용 한도·약관 등은 바뀔 수 있으니 공식 문서를 기준으로 하세요.
- `curl` 예시, 에러 표의 "참고" 열, 자주 쓰는 흐름은 정리하면서 덧붙인 내용입니다.
