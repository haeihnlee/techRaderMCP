# Configure pre-push security hooks for coding agents with CodeMender

- **컨퍼런스**: Google Cloud Next
- **출처**: https://www.youtube.com/watch?v=__wCl1C8ZYs
- **요약 일시**: 2026-12-02 09:04:06

---

## 🔑 핵심 요약
- **CodeMender**의 `cm find` / `cm verify` / `cm fix` 프리미티브를 코딩 에이전트의 **로컬 개발 루프**에 통합하는 방법을 소개
- **Agent Skills**(`.agents/skills`)로 코드 생성 단계에서 보안 가이드를 주고, **pre-push hook**으로 `git push` 전에 보안 이슈를 잡아 수정
- 이슈는 컨텍스트가 살아 있는 **작성 직후**에 고치는 것이 CI/CD 병목과 컨텍스트 스위칭을 줄이는 가장 효율적인 방법

---

## 📣 주요 발표 내용
- `.agents/skills` 폴더에 에이전트 동작을 정의하는 스킬 추가 가능
- 스킬 예시: **위협 모델링(threat modeling)**, **시큐어 코딩 가이드라인**, **TDD(테스트 주도 개발)**
- 훅 설정은 `hooks.json`에 위치
- `PreToolUse` 훅으로 에이전트의 `git push` 명령을 가로채 로컬 셸 스크립트 실행
- 스크립트는 백그라운드에서 CodeMender 명령을 실행한 뒤 **로컬 유닛 테스트 스위트**를 돌려 수정이 기능을 깨지 않았는지 확인
- 후속 영상에서 CodeMender가 자동 개발 사이클에서 조용히 돌다가 **검증된 문제가 있을 때만 에스컬레이션**하는 실제 동작을 시연 예정

---

## 💡 개발자 포인트
- 스킬은 **초기 코드 생성 단계**를 가이드하고, 훅은 **push 직전 안전망** 역할로 역할을 나눠 구성
- TDD 스킬로 **diff를 작게** 유지하면 일상적인 검증은 자동으로 처리되고, CodeMender는 까다로운 엣지 케이스 분석에 집중 가능
- inner loop(로컬)에서는 속도를 위해 `cm verify`를 생략하고 `cm fix`만 실행하는 구성을 권장

> ⚠️ `cm verify`는 **샌드박스를 띄우는 데 시간이 걸리므로** 복잡한 변경이나 대규모 백로그 트리아지에 쓰는 것이 적합. pre-push 훅에서 매번 실행하면 개발 루프가 느려짐

- 권장 훅 흐름: `git push` 가로채기 → `cm fix` → 로컬 유닛 테스트 → push
- 영상 설명란의 **랩(lab)** 에서 직접 실습 가능

---

## 📅 버전 / 출시 일정
해당 없음

