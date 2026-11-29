# Office English Quest 3D

사무실과 화장품 연구실(DLS, SEM, DSC, 레오미터 등)에서 마주치는 영어 상황을 1인칭 3D 공간과 대화 배틀로 연습하는 독립 실행 웹 게임입니다.

- **AI 판정**: 브라우저에서 Google Gemini API를 직접 호출합니다. API 키는 기기의 `localStorage`에만 저장되며 저장소 코드에는 포함되지 않습니다.
- **음성(TTS / STT)**: 기기 내장 음성과 브라우저 음성 인식(또는 iPhone 키보드 받아쓰기)을 사용합니다.
- **복습 카드**: 내가 말한 답변과 AI 교정 표현을 만화 카드로 저장하고 망각 곡선 주기로 복습합니다.

## 파일 구성

- `index.html`: GitHub Pages 배포용 메인 파일 (`office-english-quest-3d.html`과 동일)
- `office-english-quest-3d.html`: 원본 백업 / 편집용 파일
- `manifest.webmanifest`, `icon.svg`, `icon-180.png`, `icon-512.png`: 홈 화면 추가(PWA)용 아이콘 및 매니페스트
- `.nojekyll`: GitHub Pages 정적 파일 서빙 최적화

## GitHub Pages 배포 방법

마이크(음성 인식)와 iPhone 홈 화면 전체 화면 추가는 `https://` 주소에서 동작합니다.

1. GitHub에서 새 **Public** 저장소(예: `office-english-quest`)를 만듭니다.
2. 이 폴더의 파일을 저장소의 `main` 브랜치에 올립니다.
   ```bash
   git remote add origin https://github.com/<내-아이디>/<저장소-이름>.git
   git push -u origin main
   ```
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment → Source**를 **Deploy from a branch**로 두고, 브랜치를 `main` / 폴더를 `/ (root)`로 저장합니다.
5. 1~2분 뒤 표시되는 `https://<내-아이디>.github.io/<저장소-이름>/` 주소로 접속합니다.

## 시작하기 (iPhone Safari 권장)

1. [Google AI Studio](https://aistudio.google.com/)에서 Gemini API 키를 발급받습니다. (결제 정보를 등록하지 않으면 무료 등급으로 유지됩니다.)
2. Safari로 배포된 주소를 열고 **소리 테스트**를 눌러 음성을 확인합니다.
3. **AI 설정 (Gemini API)**에 키를 입력하고 **저장하고 연결 테스트**를 누릅니다.
   - 연결이 실패하면 **모델 목록 불러오기**를 눌러 목록 상단의 `flash` 모델을 선택한 뒤 다시 테스트하세요.
   - 출근 후에도 상단 바의 **AI 설정** 버튼으로 언제든 키와 모델을 바꿀 수 있습니다.
4. Safari 하단 **공유 버튼 → 홈 화면에 추가**를 누르면 앱처럼 전체 화면으로 열립니다.
