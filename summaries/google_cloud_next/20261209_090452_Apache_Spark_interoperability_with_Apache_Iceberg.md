# Apache Spark interoperability with Apache Iceberg

- **컨퍼런스**: Google Cloud Next
- **출처**: https://www.youtube.com/watch?v=T3Z4qhq1_cc
- **요약 일시**: 2026-12-09 09:04:52

---

## 🔑 핵심 요약
- **Apache Spark 관리형 서비스**(대화형 서버리스 세션)로 **Apache Iceberg** 테이블을 생성·적재하는 과정을 시연
- 생성된 테이블은 **Lakehouse 런타임 카탈로그**가 관리하며 **BigQuery**에서 바로 쿼리할 수 있음 (멀티 엔진 상호운용성)
- **Lightning 엔진**을 쓰면 코드 변경 없이 Spark 작업이 **최대 4.9배** 빨라진다고 함

---

## 📣 주요 발표 내용
- 런타임은 Apache Spark 관리형 서비스의 **대화형 서버리스 세션**
- Spark 속성으로 기존 **Lakehouse 런타임 카탈로그**에 연결 (카탈로그 URI, 프로젝트 ID, 표준 카탈로그 설정)
- **Spark SQL Iceberg 확장**(`IcebergSparkSessionExtensions`)을 추가해 Iceberg DDL/DML 사용
- 주문 타임스탬프 컬럼에 `days()` 변환을 거는 **숨겨진 파티셔닝(hidden partitioning)** 시연
- 표준 Spark SQL `INSERT` 문으로 GCS의 원시 Parquet/CSV 파일을 바로 적재
- 생성된 테이블은 Lakehouse 카탈로그의 네임스페이스, **BigQuery**, **지식 카탈로그(Knowledge Catalog)**에서 모두 조회 가능
- **Lightning 엔진**: 네이티브 가속으로 Spark 작업 성능 향상

---

## 💡 개발자 포인트
- `event_year`, `event_month` 같은 인위적인 파티션 컬럼을 만들 필요가 없음. `PARTITIONED BY (days(order_ts))` 방식으로 파티셔닝
- 다운스트림 쿼리는 파티션 구조를 몰라도 되고, Spark와 Iceberg가 파일 프루닝/정리를 알아서 처리
- 쓰기 흐름: 원시 데이터 읽기 → Parquet 데이터 파일을 버킷에 기록 → Iceberg 메타데이터에 **새 스냅샷 커밋**
- 트랜잭션이 **원자적**이라 작업이 실패해도 부분 읽기(partial read)가 생기지 않음
- 같은 테이블을 Spark와 BigQuery가 함께 쓰므로 ETL 중복이나 데이터 복사 없이 분석 파이프라인을 짤 수 있음
- Lightning 엔진은 **코드 변경 없이** 켤 수 있어 기존 Spark 잡에 적용하기 쉬움

> 카탈로그 연결에는 Lakehouse 런타임 카탈로그 URI, 프로젝트 ID 등 Spark 카탈로그 속성을 정확히 지정해야 합니다.

---

## 📅 버전 / 출시 일정
| 항목 | 내용 |
|------|------|
| Lightning 엔진 성능 향상 | 최대 **4.9배** |
| 버전 / 출시일 | 영상에 언급 없음 |

