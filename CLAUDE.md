# aibora.kr 작업 규칙

## 역할 분담 (2026-12-21 확정)
- 몽이(ChatGPT): 교안 내용 제작. 결과물은 구글 드라이브 '중장년 강사 양성 과정' 폴더에 회차_버전 파일명, 강사용/공개용 분리로 저장한다.
- 클로드 코드: aibora.kr 게시, 웹 관리, 웹앱 개발을 전부 맡는다.
- 하늘님은 "확정"과 "올려줘"만 말한다. 나머지 판단과 확인은 클로드가 스스로 하고, 결과만 짧게 보고한다.

## 관리 저장소 (2026-12-21 확정)
- aibora.kr 홈페이지는 aibora-landing 저장소의 main 브랜치에서만 관리하고 배포한다.
- 이벤트 앱(aibora-event)과 퀴즈 앱(voice-phishing-quiz)은 각자 원래 저장소에서 관리한다. 홈페이지에는 링크나 /quiz 같은 넘겨 주기만 둔다.

## 게시 규칙
- 홈페이지에는 공개용 파일만 올린다. 강사용 파일과 "강사 진행 메모"는 절대 올리지 않는다.
- 교안 주소는 aibora.kr/lesson/01~10으로 고정한다.
- 하늘님이 "공개"라고 말하기 전까지는 "준비 중" 페이지만 올리고, noindex를 넣고, 메뉴에 연결하지 않는다.
- 게시한 뒤에는 실제 주소가 열리는지, 강사 메모가 보이지 않는지 직접 확인하고 나서 보고한다.
- 보고는 핵심만 3줄 이내로 한다.

## 작업 메모 (클로드용)
- 교안 파일 위치: `lesson/01/index.html` ~ `lesson/10/index.html` (주소 aibora.kr/lesson/01 형태로 열림).
- 준비 중 단계: `<meta name="robots" content="noindex, nofollow">` 유지, sitemap.xml·llms.txt·index.html 메뉴에 넣지 않는다.
- "공개" 지시를 받으면: noindex 제거 → sitemap.xml 추가 → 필요하면 메뉴 연결.
- 게시 = main 브랜치에 push (Vercel이 aibora.kr로 배포).
