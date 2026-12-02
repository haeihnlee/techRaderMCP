# Launch a web-based video game with AI

- **컨퍼런스**: Google Cloud Next
- **출처**: https://www.youtube.com/watch?v=u-YEznj3pBc
- **요약 일시**: 2026-12-02 09:03:47

---

## 🔑 핵심 요약
- **Google AI Studio**의 앱 빌더 에이전트로 멀티플레이어 웹 게임을 몇 분 만에 생성·배포하는 데모
- **Firebase(Firestore + Google 로그인)** 통합을 클릭 한 번으로 자동 프로비저닝
- '게시(Publish)' 버튼으로 컨테이너를 **Google Cloud Run**에 바로 배포하고 공개 URL 발급

---

## 📣 주요 발표 내용
- `aistudio.google.com/apps` → 앱 패널 → **'새 앱(New App)'** 에서 프롬프트 기반으로 앱 생성
- 예시 프롬프트: Google 로그인, 공유 가능한 매치 코드, **미니맥스(minimax) AI 상대**, **Firestore 이벤트 소싱**을 갖춘 턴제 틱택토 게임
- 통합 카드의 **'Firebase 사용 설정(Enable Firebase)'** 클릭 시 이벤트 하위 컬렉션(subcollection)이 포함된 Firestore와 Google 로그인을 자동 구성
- 미리보기 창에서 매치 코드 테스트 및 **턴 되돌리기(이벤트 소싱 기반)** 검증 가능
- 권한 오류 발생 시 **'수정(Fix)'** 버튼으로 에이전트가 자동 복구
- 후속 프롬프트로 UI 테마 변경 가능 (예: 레트로 픽셀 아트)
- 우측 상단 **'게시(Publish)'** → Cloud Run 컨테이너 배포 + 공개 URL

---

## 💡 개발자 포인트
- **이벤트 소싱 패턴**을 Firestore 하위 컬렉션으로 구현 → 상태 대신 이벤트를 저장하므로 턴 되돌리기(undo)·리플레이가 자연스럽게 지원됨
- 프로토타입 단계에서 백엔드(인증·DB)·배포 인프라 설정 비용을 크게 줄일 수 있음
- 반복 개발 흐름: 생성 → 미리보기 테스트 → `Fix`로 오류 자동 수정 → 후속 프롬프트로 개선 → `Publish`
> 자동 생성된 Firestore 보안 규칙(권한)은 데모에서도 오류가 발생했던 부분이므로, 프로덕션 공개 전 반드시 직접 검토할 것
- 시작 URL: `ai.studio` / `aistudio.google.com/apps`

---

## 📅 버전 / 출시 일정
해당 없음

