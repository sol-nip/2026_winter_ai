# 메일 답변 도우미 (AI 점검 버전)

## 폴더 구성
- `public/index.html` : 화면. 요청 추출과 판정은 `/api/check`를 불러서 받습니다.
- `netlify/functions/check.mjs` : 서버 함수. Claude API를 부르고 결과 형식과 판정값을 검사합니다.
- `netlify.toml` : Netlify 설정.

## 배포 순서
1. Claude Console(platform.claude.com)에서 API 키를 만듭니다.
2. 이 폴더를 GitHub 저장소에 올리고 Netlify에서 그 저장소를 연결합니다. (또는 `npx netlify deploy --prod`)
3. Netlify 사이트 설정의 환경변수에 `ANTHROPIC_API_KEY`를 추가하고 다시 배포합니다.
4. 배포 주소에서 화면 아래 "테스트 5개 실행하기"를 눌러 실제 판정을 확인합니다.

## 선택 설정
- `CLAUDE_MODEL` 환경변수로 모델을 바꿀 수 있습니다. 기본값은 `claude-haiku-5-5`입니다.

## 주의
- API 키를 HTML이나 저장소에 적지 마세요.
- 내 컴퓨터에서 `index.html`만 열면 서버 함수가 없어 "점검 실패"가 나옵니다. 로컬에서는 `npx netlify dev`로 실행하세요.
- 공개 주소는 누구나 호출할 수 있으니 Console에서 지출 한도를 걸어 두세요.
