# Grounding autonomous agents with real time web intelligence

- **컨퍼런스**: Google Cloud Next
- **출처**: https://www.youtube.com/watch?v=kCpdz74kKTA
- **요약 일시**: 2026-12-09 09:04:30

---

## 🔑 핵심 요약
- **Parallel**은 AI를 위한 웹 인프라(웹 검색·다단계 조사 API)를 제공하며, **Gemini**와 결합해 최신 웹 근거 기반 응답을 생성
- 데모 앱 'Catch Me Up'은 `Parallel Search` 호출 → 발췌문·출처를 Gemini 프롬프트에 주입 → 구조화된 카드 생성의 **2단계 고정 파이프라인**
- Gemini가 검색 시점을 스스로 판단하게 하려면 Gen AI SDK에서 **Parallel Web Search를 grounding 도구**로 등록해 사용

---

## 📣 주요 발표 내용
- **역할 분리**: Gemini는 추론·글쓰기 담당, Parallel은 웹 검색 후 관련 발췌문과 출처를 반환해 최신 근거 제공
- **데모 앱 'Catch Me Up'**: `Gemini API`, `BigQuery`, `Firebase` 등 제품을 선택하면 최신 릴리스 요약(무엇이 바뀌었고 왜 중요한지)을 카드로 표시
- 각 카드에 **원본 공지 링크**가 첨부되어 바로 사실 확인 가능
- **Google Gemini 플랫폼 네이티브 grounding**: Gen AI SDK에서 `Parallel AI Search`를 grounding 도구로 추가하면 Gemini가 필요할 때 Parallel로 검색하고 **인용과 함께** 답변
- **Parallel Task API**: 더 긴 **다단계 조사(deep research)**를 처리하고 인용이 포함된 구조화된 결과 반환
- Parallel API는 Gemini 외 다른 모델과도 호환되며, 전체 제품군이 **Google Cloud Marketplace**에 별도 등록됨

---

## 💡 개발자 포인트
- 필요한 정보가 미리 정해져 있으면 **에이전트 루프 없이** "검색 → 요약" 고정 시퀀스로 구현하는 것이 단순하고 예측 가능함
- 검색 여부·시점을 모델이 판단해야 하는 경우에만 grounding 도구 방식(Gen AI SDK + Parallel Web Search)을 선택
- 검색 결과의 **출처(source) 정보를 프롬프트와 함께 전달**하고, 앱 측에서 출처 링크를 붙여 응답의 검증 가능성 확보
- 단발성 검색은 `Parallel Search`, 긴 조사 작업은 `Task API`로 용도를 나눠 사용
- 통합 가이드: `docs.parallel.ai`의 Gemini 통합 문서 참고

> 모델 자체는 최신 릴리스 정보를 알지 못하므로, 최신성이 중요한 기능에는 반드시 외부 검색 근거(grounding)를 연결해야 함

---

## 📅 버전 / 출시 일정
해당 없음
