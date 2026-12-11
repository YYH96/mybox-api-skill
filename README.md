# mybox-api (Claude Code skill)

네이버 MYBOX Open API로 파일·폴더를 조회, 검색, 업로드, 다운로드, 정리하는 Claude Code 스킬입니다.

> 네이버 공식 도구가 아닌 개인 프로젝트입니다. API 내용은 [공식 문서](https://developers.mybox.naver.com/getting-started)를 기준으로 하세요.

## 설치

```bash
git clone https://github.com/YYH96/mybox-api-skill.git ~/.claude/skills/mybox-api
```

## 토큰 설정

1. MYBOX 웹 **설정 > 계정 및 개인 액세스 토큰 관리**에서 토큰을 발급합니다.
2. 작업 폴더에 `.env`를 만들고 토큰을 넣습니다.

   ```dotenv
   MYBOX_PAT=mbx_pat_여기에_본인_토큰
   ```

3. `.env`는 절대 커밋하거나 공유하지 마세요.

## 사용 예

- "MYBOX 용량 확인해줘"
- "MYBOX에서 회의록 pdf 찾아줘"
- "이 파일 MYBOX 백업 폴더에 올려줘"

## 파일

- `SKILL.md`: Claude가 읽는 핵심 사용법과 안전 규칙
- `reference.md`: API 20개 상세 정리
