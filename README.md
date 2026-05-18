# 정보 교과 선택 상담 챗봇 게시 방법

이 폴더의 `index.html`은 로그인 없는 무료 정적 챗봇입니다. 서버나 AI API 키가 필요 없고, 학생은 QR을 찍어 접속하면 바로 사용할 수 있습니다.

## 가장 쉬운 게시 방법: GitHub Pages

1. GitHub에 로그인합니다.
2. 새 저장소를 만듭니다.
   - 예: `info-subject-chatbot`
   - 무료 계정이면 Public 저장소가 가장 간단합니다.
3. 이 폴더의 `index.html` 파일을 저장소에 업로드합니다.
4. 저장소 화면에서 `Settings` → `Pages`로 이동합니다.
5. `Build and deployment`에서 `Deploy from a branch`를 선택합니다.
6. Branch를 `main`, 폴더를 `/root`로 선택하고 저장합니다.
7. 잠시 뒤 아래 형태의 주소가 생깁니다.
   - `https://계정명.github.io/info-subject-chatbot/`

## Cloudflare Pages로 게시하는 방법

1. Cloudflare Pages에 로그인합니다.
2. `Create a project` → GitHub 저장소 연결을 선택합니다.
3. `index.html`이 들어 있는 저장소를 선택합니다.
4. 프레임워크 preset은 `None` 또는 정적 사이트로 둡니다.
5. Build command는 비워 둡니다.
6. Output directory는 `/` 또는 비워 둡니다.
7. 배포 후 생성되는 `pages.dev` 주소를 사용합니다.

## QR 코드 만들기

게시 URL이 생기면 QR 코드 생성 사이트나 학교에서 사용하는 QR 도구에 URL을 넣어 QR 이미지를 만듭니다.

권장 확인 항목:

- 휴대폰에서 QR을 찍었을 때 바로 열리는지
- 학교 와이파이와 LTE/5G에서 모두 접속되는지
- 첫 화면에서 입력창과 빠른 질문 버튼이 잘 보이는지
- 개인정보를 입력하지 말라는 안내가 필요한지

## 운영상 주의

- 이 챗봇은 생성형 AI API를 호출하지 않습니다.
- 학생 질문은 서버로 전송되거나 저장되지 않습니다.
- 답변은 `index.html` 안에 들어 있는 규칙과 교육과정 안내 내용을 바탕으로 표시됩니다.
- 실제 선택 가능 여부, 시간표 충돌, 개설 여부는 담임 선생님과 정보 교과 선생님의 안내를 우선해야 합니다.
