# Could Dart JNI replace MethodChannel?

- **컨퍼런스**: Flutter
- **출처**: https://www.youtube.com/watch?v=FzKb8kB_Zvo
- **요약 일시**: 2026-12-09 09:03:45

---

## 🔑 핵심 요약
- `MethodChannel`을 바로 **JNI**로 교체하기보다는 먼저 **Pigeon**으로 마이그레이션하는 것을 권장
- **Pigeon FFI**가 필요할 정도의 성능 향상이 실제로 필요한지 먼저 평가할 것
- 대다수 사용자에게는 **Pigeon + Pigeon FFI** 조합이 최선의 선택

---

## 📣 주요 발표 내용
- 질문: "Dart JNI가 `MethodChannel`을 대체할 수 있는가?"
- 답변: 1차 권장안은 `MethodChannel` 코드를 **Pigeon**으로 옮기는 것
- Pigeon으로 옮겨 두면, 이후 성능이 필요해질 때 **Pigeon FFI**로 전환해 네이티브 API를 직접 쓸 수 있는 선택지가 생김
- 매우 높은 성능이 요구되는 경우에 한해 **JNI** 또는 **FFI** 직접 사용을 고려

---

## 💡 개발자 포인트
- 기존 `MethodChannel` 기반 플랫폼 연동 코드는 **Pigeon**으로 옮겨 타입 안전성과 유지보수성을 확보하는 것이 우선
- 성능 최적화는 실제 측정 후 결정 — **필요하지 않을 가능성도 높음**
- Pigeon 도입은 향후 **Pigeon FFI** 전환을 위한 중간 단계 역할을 함
> 주의: JNI/FFI 직접 사용은 고성능이 꼭 필요한 특수 케이스에 한정해 검토할 것

---

## 📅 버전 / 출시 일정
해당 없음
