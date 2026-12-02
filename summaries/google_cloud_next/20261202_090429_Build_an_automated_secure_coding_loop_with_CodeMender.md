# Build an automated secure coding loop with CodeMender

- **컨퍼런스**: Google Cloud Next
- **출처**: https://www.youtube.com/watch?v=yWZFXxyJ8NI
- **요약 일시**: 2026-12-02 09:04:29

---

## 🔑 핵심 요약
- **CodeMender** 3부작의 마지막 편으로, 코딩 에이전트의 개발 루프 전체(계획 → 테스트 → 구현 → push)에 보안 검사를 자동으로 붙이는 흐름을 처음부터 끝까지 보여줍니다
- push 직전에 **`PreToolUse` hook**이 `cm find` → `cm fix` → 로컬 테스트 순서로 실행되고, 이 단계에서 해결되지 않을 때만 `cm verify` 샌드박스 검증으로 넘어갑니다
- **보안 skill**을 갖춰 두면 대부분의 push는 문제없이 통과합니다. 수정이 어려운 실제 취약점만 **사람의 리뷰(human-in-the-loop)**로 넘어갑니다

---

## 📣 주요 발표 내용
- 에이전트에 spec을 주면 **threat model**을 먼저 세우고, 테스트를 쓴 뒤 그 테스트를 통과하는 코드를 작성하고 push를 시도합니다
- push 시도 시점에 `PreToolUse` hook이 CodeMender로 리뷰를 시작합니다
- `cm find`가 이슈를 찾으면 속도를 위해 `cm verify` 없이 바로 `cm fix`를 실행합니다
- 자동 패치 뒤에는 로컬 테스트를 다시 돌려 기능이 깨지지 않았는지 확인합니다
- **에스컬레이션 단계**:
  - fix가 유닛 테스트에 실패하거나 완전히 고쳐지지 않으면 격리된 샌드박스에서 `cm verify`를 실행해 취약 경로에 실제로 도달할 수 있는지 평가합니다
  - 검증할 수 없는 경로이면 commit에 메모를 붙이고 판단을 엔지니어에게 맡깁니다
  - `cm verify`가 **exploit trace**를 확인했을 때만 push를 거부하고 사람 리뷰로 넘깁니다
- 로컬 hook 다음 단계로 **GitHub Action** 같은 CI/CD 도구가 PR diff를 스캔하고, 부담 없이 받아들일 수 있는 수정 제안을 남기며, 맥락을 담아 이슈를 다시 할당합니다

---

## 💡 개발자 포인트
- 개발자가 CodeMender를 직접 실행할 필요가 없습니다. hook과 skill이 자동으로 실행합니다
- 각 단계에 보안 skill을 적용해 두면 에이전트가 처음부터 CodeMender 검사를 통과하는 코드를 작성합니다
- 비용이 큰 샌드박스 검증(`cm verify`)은 일부 경우에만 실행되도록 단계를 나눠 속도와 정확도의 균형을 맞춥니다
- `git push --no-verify`로 hook을 우회할 수 있습니다. 작업 중인 코드(WIP)를 push하거나 동료 리뷰가 필요할 때 씁니다. 이렇게 해서 로컬 hook을 반드시 통과해야 하는 관문이 아닌 **사전 리뷰 단계**로 다룹니다

> ⚠️ 하드코딩된 API 키처럼 저장소에 절대 들어가면 안 되는 이슈는 hook에서 강하게 차단하는 것이 좋습니다. 나머지 미해결 항목은 머지 단계(CI/CD)에서도 막을 수 있습니다.

- 직접 실습하려면 영상 설명란의 lab을 참고하세요

| 시리즈 | 주제 |
|---|---|
| 1편 | CodeMender CLI 기본 기능 |
| 2편 | 로컬 pre-push hook과 보안 skill 설정 |
| 3편 (본 영상) | 샌드박스 검증과 CI/CD를 포함한 end-to-end 흐름 |

---

## 📅 버전 / 출시 일정
해당 없음

