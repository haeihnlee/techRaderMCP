# Designing your Apache Iceberg lakehouse on Google Cloud

- **컨퍼런스**: Google Cloud Next
- **출처**: https://www.youtube.com/watch?v=f_lDkeNOxIQ
- **요약 일시**: 2026-12-03 09:04:01

---

## 🔑 핵심 요약
- Google Cloud에서 **Apache Iceberg 레이크하우스**를 설계할 때 필요한 4가지 축(**스토리지·카탈로그·컴퓨팅·보안**)을 정리한 가이드
- 데이터/메타데이터는 **GCS**에 저장하고, **Lakehouse Runtime Catalog**(Iceberg REST 카탈로그)로 단일 정보 소스를 구성
- **BigQuery**와 **Managed Apache Spark**가 같은 테이블을 **ACID 일관성**을 지키며 동시에 읽고 쓸 수 있음
- **BigLake IAM 역할**과 **GCS 권한**을 조합해 엔진에 관계없이 같은 접근 제어를 적용

---

## 📣 주요 발표 내용
- **스토리지(GCS)**
  - 모든 Iceberg 데이터·메타데이터 파일은 **Google Cloud Storage**에 저장
  - 비즈니스 핵심 워크로드에는 **Regional** 또는 **Dual-region** 버킷 권장
  - 실수로 삭제하는 일을 막도록 **Soft delete** 활성화를 강하게 권장
  - 초기 QPS가 높거나 **원자적 폴더 이름 변경**이 필요하면 **Hierarchical Namespace(HNS) 버킷** 고려
- **메타데이터 카탈로그**
  - **Lakehouse Runtime Catalog**가 표준 **Apache Iceberg REST Catalog** 엔드포인트를 제공
  - Spark·BigQuery 등 쿼리 엔진이 수동 동기화 없이 테이블을 찾고 접근할 수 있음
  - **자동 테이블 관리**로 백그라운드 **컴팩션**과 **가비지 컬렉션** 지원
  - 세밀한 권한 부여를 위한 **Credential vending** 지원
- **컴퓨팅 엔진**
  - **BigQuery**: 최적화된 Iceberg **벡터화**, **스마트 파티셔닝·클러스터링** 등 고급 런타임 지원
  - **BigQuery**: 네이티브 **SQL DDL**로 Iceberg 테이블 생성 및 쿼리
  - **Managed Apache Spark**: 여러 단계의 ETL 파이프라인 구축
  - 두 엔진 모두 **쓰기 상호운용성**과 **ACID 일관성** 보장, 같은 데이터셋에서 동시에 작업 가능
- **보안(IAM)**
  - 역할 기반 접근 제어를 모든 컴퓨팅 엔진에 같은 방식으로 적용

---

## 💡 개발자 포인트
- 사용자 유형별 권장 IAM 역할 조합:

| 사용자 유형 | BigLake 역할 | GCS 권한 |
|---|---|---|
| 데이터 관리자 | `BigLake Admin` | `Storage Admin` |
| 데이터 읽기 | `BigLake Viewer` | `Storage Object Viewer` (Credential vending을 쓰면 `Storage Object User`) |
| 데이터 쓰기 | `BigLake Editor` | `Storage Object User` |

- 엔진별 카탈로그를 따로 두지 말고 **Iceberg REST 카탈로그 하나**로 통일하면 메타데이터 동기화 부담이 없어짐
- 컴팩션·GC를 직접 운영하지 않으려면 카탈로그의 **자동 테이블 관리** 기능을 켜 두는 것이 좋음
- 배치 ETL은 Spark, 분석 SQL은 BigQuery처럼 **워크로드에 따라 엔진을 나눠 써도** 같은 테이블을 공유할 수 있음

> ⚠️ 운영 환경 버킷은 처음부터 **Soft delete**를 켜고 **위치 유형(Regional/Dual-region)**을 신중하게 고를 것. HNS 같은 버킷 설정은 생성 후 바꾸기 어려우므로 설계 단계에서 정해야 함.

- 시작 순서: GCS 버킷 생성 → Lakehouse Runtime Catalog 구성 → Spark/BigQuery 연결 → IAM 역할 설정 (자세한 내용은 영상 설명란의 'Lakehouse Apache Iceberg 테이블 사용자 가이드' 참고)

---

## 📅 버전 / 출시 일정
해당 없음

