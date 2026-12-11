---
name: mybox-api
description: Use the Naver MYBOX Open API (네이버 MYBOX 클라우드) to list, search, upload, download, copy, move, rename, favorite, delete and restore files and folders, check storage usage, or manage the trash. Trigger when the user mentions MYBOX / 마이박스 / 네이버 클라우드 드라이브, or asks to put a file in, get a file from, or organize their MYBOX storage.
---

# MYBOX Open API

네이버 MYBOX에 있는 파일과 폴더를 REST API로 다룹니다. 모든 엔드포인트의 파라미터와 응답 형식은 [reference.md](reference.md)에 있습니다. 아래 핵심만으로 부족할 때 해당 섹션만 찾아 읽으세요.

## 토큰

- 토큰은 작업 폴더의 `.env`에 `MYBOX_PAT=mbx_pat_...` 형태로 있습니다. 없으면 사용자에게 `.env`를 만들어 달라고 안내하세요. 발급 방법은 reference.md의 "1.1 개인 액세스 토큰(PAT) 발급"을 참고하세요.
- 토큰 값을 화면에 출력하거나, 로그로 남기거나, 파일에 복사하지 마세요. 사용자가 채팅에 붙여 넣으면 `.env`에 넣으라고 안내하세요.
- 호출 전 불러오기:
  - bash: `set -a; source .env; set +a`
  - PowerShell: `Get-Content .env | ForEach-Object { if ($_ -match '^\s*([^#=]+)=(.*)$') { Set-Item "env:$($matches[1].Trim())" $matches[2].Trim() } }`

## 공통

- Base URL: `https://open-api.mybox.naver.com`
- 헤더: `Authorization: Bearer $MYBOX_PAT`, 바디가 있으면 `Content-Type: application/json`
- 파일/폴더는 이름이 아닌 `resourceId`로 다룹니다. 이름만 알면 먼저 목록 조회나 검색으로 ID를 찾으세요.
- 목록·검색은 페이지 단위입니다. 응답의 `responseMetaData.nextCursor`를 다음 요청의 `cursor`로 넣고, 없을 때까지 반복합니다.
- 아래 예시는 JSON을 `jq`로 읽습니다. `jq`가 없으면 `python -c "import sys,json;print(json.load(sys.stdin)['uploadUrl'])"`처럼 바꿔 쓰세요.
- 에러는 `{"code":"PLAT-4xx","message":...}` 형식입니다. 401은 토큰 문제, 403은 암호 폴더·공유 받은 폴더처럼 API로 접근할 수 없는 곳, 429는 한도 초과입니다.

## 자주 쓰는 엔드포인트

| 작업 | 요청 |
|---|---|
| 용량 조회 | `GET /v1/drive/storage` |
| 루트 목록 | `GET /v1/drive/resources?count=100` |
| 폴더 안 목록 | `GET /v1/drive/folders/{folderId}/resources` |
| 속성 조회 | `GET /v1/drive/resources/{resourceId}` |
| 폴더 생성 | `POST /v1/drive/folders` `{"folderName","parentId"?}` |
| 업로드 URL | `POST /v1/drive/files` `{"fileName","fileSize","parentId"?,"isOverwrite"?}` |
| 다운로드 URL | `GET /v1/drive/files/{fileId}/download` |
| 복사 / 이동 / 이름 변경 | `POST /v1/drive/resources/{id}/copy` · `/move` `{"parentId"}` · `/rename` `{"name"}` |
| 휴지통으로 삭제 | `DELETE /v1/drive/resources/{id}` |
| 파일 / 폴더 검색 | `GET /v1/search/resources/files?q=...` · `/folders?q=...` |
| 휴지통 목록 / 복원 | `GET /v1/drive/trash` · `POST /v1/drive/trash/{id}/restore` |

## 업로드 (2단계)

```bash
FILE=report.pdf; SIZE=$(stat -c %s "$FILE")
UPLOAD_URL=$(curl -s -X POST -H "Authorization: Bearer $MYBOX_PAT" -H "Content-Type: application/json" \
  -d "{\"fileName\":\"$FILE\",\"fileSize\":$SIZE}" \
  https://open-api.mybox.naver.com/v1/drive/files | jq -r .uploadUrl)
curl -X POST -F "Filedata=@$FILE" "$UPLOAD_URL"
```

- `fileName`에는 확장자까지 넣습니다. `fileSize`는 빠뜨리면 안 됩니다.
- 업로드 필드 이름은 반드시 `Filedata`입니다. `uploadUrl`은 48시간 유효하고 한 번만 쓸 수 있습니다.

## 다운로드

```bash
URL=$(curl -s -H "Authorization: Bearer $MYBOX_PAT" \
  https://open-api.mybox.naver.com/v1/drive/files/{fileId}/download | jq -r .downloadUrl)
curl -L -o "<저장할 이름>" "$URL"
```

`downloadUrl`은 1회용이고 10분 뒤 만료됩니다. 받자마자 바로 내려받으세요.

## 한도

- 검색: 분당 30회. 반복 검색 대신 폴더 목록 조회를 우선 쓰세요.
- 다운로드: 하루 50,000회. 그 외 API: API마다 분당 240회.
- 429가 오면 다음 분까지 기다렸다가 다시 시도합니다. 짧은 시간에 대량으로 호출하면 계정 이용이 제한될 수 있습니다.

## 안전 규칙

- **되돌릴 수 없는 작업은 실행 전에 반드시 사용자에게 확인받으세요.** 대상 이름과 개수를 보여 주고 답을 기다립니다.
  - `DELETE /v1/drive/trash/{id}`: 휴지통 항목 영구 삭제
  - `DELETE /v1/drive/trash`: 휴지통 전체 비우기
  - `isOverwrite: true`로 기존 파일 덮어쓰기
- 일반 삭제(`DELETE /v1/drive/resources/{id}`)는 휴지통으로 옮기는 것이라 복원할 수 있습니다. 그래도 여러 개를 지울 때는 목록을 먼저 보여 주세요.
- 사용자가 "지워 줘"라고 하면 휴지통으로 옮기는 일반 삭제를 쓰고, 영구 삭제는 명시적으로 요청할 때만 하세요.
