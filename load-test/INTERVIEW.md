# 부하 테스트 트러블슈팅 — 면접 준비

## 전체 맥락 (첫 마디)

> "1,000명 동시 접속 시나리오로 부하 테스트를 직접 설계해서 돌렸고,
> 실패율 18%가 나온 걸 3단계에 걸쳐 0%로 줄였습니다."

---

## 외울 숫자 4개

| 지표 | 전 | 후 |
|---|---|---|
| 전체 실패율 | 18.3% | **0%** |
| `POST /auth/refresh` p99 | 121초 | **15초** |
| `GET /projects` (검색·목록) p99 | 90~93초 | **18~19초** |
| `GET /dashboard` p99 | 91초 | **22초** |

---

## 날카로운 사실확인 질문 (바로 답할 수 있어야 함)

**Q. 부하 테스트 도구는 무엇을 썼나요?**
> **Locust** (Python 기반). `locustfile.py`에 시나리오를 작성하고, k8s 환경에 맞게 `locust-k8s.sh` 쉘 스크립트로 실행을 자동화했습니다.

---

**Q. 시나리오는 어떻게 구성했나요?**
> 두 가지 모드로 나눴습니다.
>
> - **Atomic** (smoke / baseline용): `AdminScenario`(검토자, weight 3) + `UserScenario`(작성자, weight 7). read 70% / write 30% 분포, 요청 사이 랜덤 대기.
> - **Journey** (peak / stress용): 실제 업무 흐름을 시퀀스로 실행.
>   - `WriterJourney`: login → 상세조회 → 파일업로드×3 → 제출
>   - `ReviewerJourney`: 목록 → 상세 → TODO 확인 → 검토완료/보완요청
>   - `BrowsingLoad`: read-only 브라우징
>
> 시드 데이터는 admin 500명, user 500명, 프로젝트 2,000개로 구성했습니다.
> AI 호출 API(parse/validate/legal/report)는 FastAPI 의존이라 제외했습니다.

---

**Q. p99는 어디서 측정했나요?**
> Locust가 자동 집계하는 내장 통계를 그대로 썼습니다. 테스트 종료 시 `stats.csv`의 `99%` 컬럼에 저장됩니다. 별도 APM이나 외부 도구는 쓰지 않았습니다.

---

**Q. DB 커넥션 풀 크기는 몇에서 몇으로 바꿨나요?**
> **10 → 20**입니다. Spring Boot 기본값이 10인데, `application.yaml`에 hikari 설정 자체가 없었습니다.
>
> 여기서 숨겨진 버그가 하나 더 있었습니다. `LegalDataSourceConfig`가 DataSource bean을 직접 생성하는 구조여서, yaml에 hikari 설정을 추가해도 실제로 binding이 안 되는 상태였습니다. `@ConfigurationProperties`로 명시적 binding을 추가해서 설정이 실제로 적용되도록 고쳤습니다.
>
> legal datasource는 반대로 **10 → 5**로 줄였습니다. 부하 테스트 범위 밖이고 idle 커넥션을 낭비하고 있었기 때문입니다.
>
> 근거: `SHOW max_connections` = 100, 당시 실 사용량 = 26개라 pod 2개 기준으로도 100 한도 내 안전했습니다.

---

**Q. 121초가 실제 API 응답 대기 시간인가요, 타임아웃 포함인가요?**
> **실제 응답 대기 시간**입니다. Locust는 요청 전송부터 응답 수신까지의 wall time을 측정하고, 기본적으로 타임아웃을 두지 않습니다. 121초짜리 응답이 실제로 왔다는 뜻입니다.
>
> 왜 이렇게 길었냐면, login이 DB 커넥션을 bcrypt 연산(50~100ms CPU) 동안에도 붙잡고 있으니 refresh 요청도 같은 커넥션 풀을 기다리면서 큐잉 대기 시간이 누적됐습니다.

---

**Q. 401이 왜 로그인 지연과 연결되나요?**
> 연쇄 구조입니다.
>
> ```
> login 느림
>   → access_token 발급 지연
>   → 토큰 없이 API 호출 → 401
>   → 클라이언트가 /auth/refresh 시도
>   → refresh도 같은 DB 커넥션 풀 대기
>   → refresh 실패 → 또 401
>   → 401 폭증 (4,358건)
> ```
>
> 라운드 1에서 login 트랜잭션 범위를 줄이자 커넥션 점유 시간이 줄고, 이 연쇄가 끊기면서 401이 0으로 떨어졌습니다.

---

## 문제 1 — 인증 병목 (401 연쇄 실패)

### 설명 흐름

```
증상:  로그인이 느리니까 토큰 갱신도 실패
       → 이후 모든 요청이 401로 연달아 떨어짐 (4,358건)

원인:  ① 로그인 트랜잭션 범위가 불필요하게 넓었음
          (DB 커넥션을 길게 잡고 있으니 다른 요청들이 대기)
       ② 커넥션 풀 크기가 작아서 대기 큐가 금방 꽉 참

고침:  트랜잭션 경계를 실제 DB 쓰기 구간으로만 축소
       + HikariCP 풀 크기 조정

결과:  refresh p99 121초 → 15초 (-88%), 401 건수 0건
```

### 꼬리질문

**Q. 트랜잭션 범위를 어떻게 좁혔나요?**
> `@Transactional`이 붙은 메서드 안에 DB 쓰기와 무관한 로직(조회, 토큰 생성 등)이 함께 있었습니다.
> 쓰기가 필요한 구간(refresh token 저장)만 별도 메서드로 분리하고 `@Transactional`을 거기에만 붙였습니다.
> 트랜잭션이 짧을수록 커넥션을 빨리 반납하기 때문에 대기 큐가 줄어듭니다.

**Q. 트랜잭션을 좁히면 정합성 문제가 생기지 않나요?**
> 쓰기 대상이 단일 테이블(refresh_tokens)이었고, 실패 시 재시도하면 되는 구조라 정합성 리스크가 없었습니다.
> 만약 여러 테이블을 함께 써야 한다면 트랜잭션을 좁히기 어렵고, 그 경우엔 풀 크기 조정이 우선입니다.

**Q. 커넥션 풀 크기를 어떻게 결정했나요?**
> HikariCP 공식 권장식은 `(CPU 코어 수 × 2) + 디스크 수`입니다.
> 다만 실제로는 부하 테스트를 돌리면서 대기 큐(pending) 수치를 보고 튜닝하는 게 맞습니다.
> 너무 크게 잡으면 DB 서버가 커넥션 수를 감당 못 해서 역효과가 납니다.

**Q. 401이 연쇄 실패하는 구조를 어떻게 파악했나요?**
> Locust의 `failures.csv`에서 401이 특정 시간대에 몰려 있는 패턴을 봤고,
> `stats_history.csv`의 시간대별 추이와 대조해서 로그인 지연 → refresh 실패 → 401 폭증 순서를 확인했습니다.

---

## 문제 2 — Flyway 마이그레이션 충돌

### 설명 흐름

```
상황:  인덱스 마이그레이션을 배포했는데
       3차 점검 때 성능 수치가 예상만큼 안 좋음

의심:  "인덱스가 실제로 적용됐나?"
       → DB에서 직접 확인 (\d 명령 또는 pg_indexes 조회)
       → 없음

원인:  새 마이그레이션 파일에 이미 존재하는 V15 번호를 그대로 사용
       Flyway는 이미 실행된 버전 번호를 만나면 건너뜀
       배포 로그에선 에러 없이 통과된 것처럼 보여서 늦게 발견

고침:  파일명 V16으로 rename → 재배포
       이후 배포 시 pg_indexes로 인덱스 생성 여부 직접 확인
```

### 꼬리질문

**Q. Flyway가 왜 에러 없이 건너뛰었나요?**
> Flyway는 이미 실행한 버전 기록을 `flyway_schema_history` 테이블에 저장합니다.
> 같은 버전 번호가 이미 기록되어 있으면 "이미 실행했다"고 판단하고 스킵합니다.
> 에러가 나는 케이스는 같은 버전인데 체크섬(파일 내용)이 다를 때인데,
> 이번엔 두 파일이 완전히 별개였기 때문에 조용히 건너뛰었습니다.

**Q. 앞으로 이런 문제를 어떻게 방지하나요?**
> CI 파이프라인에 `flyway:validate`를 넣으면 배포 전에 버전 충돌을 잡을 수 있습니다.
> 팀 단위에선 마이그레이션 파일 번호를 PR 단위로 미리 예약하거나,
> 브랜치 병합 시 번호 충돌 여부를 체크하는 컨벤션을 만드는 게 효과적입니다.

**Q. Flyway 말고 Liquibase를 쓰면 어떻게 달랐을까요?**
> Liquibase는 파일명 버전 대신 changeset ID(author + id 조합)로 추적합니다.
> 숫자 버전 충돌은 없지만 ID 관리가 복잡해지고, 롤백 스크립트를 별도로 작성해야 합니다.
> Flyway가 단순해서 소규모 팀엔 더 맞고, Liquibase는 롤백 자동화가 중요한 환경에 적합합니다.

---

## 문제 3 — `GET /projects` 인덱스 누락 (풀스캔)

### 설명 흐름

```
증상:  프로젝트 목록 조회 p99가 90초

원인:  날짜(construction_start/end_date), 이름(project_name, id) 컬럼에
       인덱스가 없어서 정렬·범위 필터마다 전체 행 스캔 (Seq Scan)

고침:  세 컬럼에 B-tree 인덱스 추가
       EXPLAIN ANALYZE로 Index Scan으로 바뀐 것 확인 후 배포

결과:  p99 90초 → 18초 (-80%)
```

### 꼬리질문

**Q. EXPLAIN ANALYZE를 어떻게 읽었나요?**
> `Seq Scan`이면 풀스캔, `Index Scan` 또는 `Index Only Scan`이면 인덱스를 탄 것입니다.
> `cost=` 옆 숫자가 예상 비용, `actual time=` 이 실제 시간입니다.
> `rows=` 예상치와 실제치가 크게 다르면 통계가 오래됐다는 신호(`ANALYZE` 필요).

**Q. 인덱스를 추가할 때 trade-off는 뭔가요?**
> INSERT/UPDATE/DELETE 시 인덱스도 함께 갱신해야 해서 쓰기 성능이 떨어집니다.
> 저장 공간도 추가로 사용합니다.
> 따라서 쓰기가 많고 읽기가 적은 테이블엔 인덱스를 최소화하는 게 맞습니다.
> 이 프로젝트는 프로젝트 생성보다 조회가 압도적으로 많아서 인덱스 추가가 유리했습니다.

**Q. 복합 인덱스 컬럼 순서를 어떻게 결정했나요?**
> 쿼리의 WHERE 절과 ORDER BY 절에 오는 순서를 따랐습니다.
> B-tree 복합 인덱스는 앞 컬럼부터 순서대로 사용되기 때문에,
> 필터에 자주 쓰이는 컬럼을 앞에, 정렬 기준 컬럼을 뒤에 두는 게 기본 원칙입니다.

**Q. 인덱스가 있어도 Seq Scan을 선택하는 경우가 있나요?**
> 있습니다. 조회 결과 비율이 전체의 20~30% 이상이면 쿼리 플래너가 풀스캔을 선택합니다.
> 인덱스 → 행 조회를 반복하는 것보다 한 번에 쭉 읽는 게 더 빠르기 때문입니다.
> 또한 통계(`pg_statistic`)가 오래됐거나, `random_page_cost` 설정이 맞지 않아도 Seq Scan이 선택됩니다.

---

## 문제 4 — `latest_statement` CTE DISTINCT ON 풀스캔

### 설명 흐름

```
증상:  프로젝트 목록 + 대시보드 둘 다 느림
       공통으로 쓰는 서브쿼리가 병목

원인:  "각 프로젝트의 가장 최신 사용내역서 가져오기" 쿼리에서
       (project_id, report_month DESC, revision_no DESC) 순서의
       복합 인덱스가 없어 전체 행을 읽고 정렬 후 DISTINCT ON 처리

고침:  쿼리 ORDER BY와 동일한 순서로 복합 인덱스 추가
       → DISTINCT ON이 인덱스를 타면서 정렬 단계 생략

결과:  dashboard p99 91초 → 22초 (-76%)
```

### 꼬리질문

**Q. DISTINCT ON이 뭔가요? 일반 DISTINCT와 차이는?**
> `DISTINCT ON (col)`은 PostgreSQL 전용 문법으로,
> 특정 컬럼 기준으로 중복을 제거하되 각 그룹에서 첫 번째 행만 가져옵니다.
> 예: `DISTINCT ON (project_id) ORDER BY project_id, report_month DESC` →
> 프로젝트별로 가장 최근 월의 행 하나씩 반환.
> 일반 `DISTINCT`는 선택된 모든 컬럼 조합 기준 중복 제거입니다.

**Q. 인덱스 순서가 왜 DISTINCT ON 성능에 영향을 주나요?**
> DISTINCT ON은 내부적으로 ORDER BY 순서로 정렬된 다음 앞에서부터 하나씩 픽합니다.
> 인덱스가 동일한 순서로 정렬되어 있으면 별도 정렬 단계(Sort node)가 생략됩니다.
> EXPLAIN에서 Sort 노드가 사라지고 Index Scan으로 바뀐 것으로 확인할 수 있습니다.

**Q. CTE 말고 다른 방식으로 같은 쿼리를 작성할 수 있나요?**
> `ROW_NUMBER() OVER (PARTITION BY project_id ORDER BY report_month DESC, revision_no DESC)`
> 로 번호를 붙인 뒤 `WHERE rn = 1`로 필터하는 방법도 있습니다.
> 최신 PostgreSQL에서는 CTE가 기본적으로 인라인 최적화되지만,
> 복잡한 쿼리에서는 `MATERIALIZED` 여부에 따라 성능 차이가 납니다.

**Q. PostgreSQL CTE가 최적화를 방해한다는 말을 들었는데?**
> PostgreSQL 12 이전에는 CTE가 무조건 물리화(materialize)되어 별도 결과셋을 만들었습니다.
> 그래서 인덱스를 무시하거나 불필요한 연산이 생기는 경우가 있었습니다.
> 12 이후부터는 단순한 CTE는 자동으로 인라인 처리됩니다.
> 명시적으로 제어하려면 `WITH ... AS MATERIALIZED` 또는 `AS NOT MATERIALIZED`로 강제할 수 있습니다.

---

## 문제 5 — N+1 쿼리

### 설명 흐름

```
증상:  목록 조회 시 프로젝트 수만큼 추가 쿼리 발생
       10개 조회 → 담당자·요약 정보 위해 10번 SELECT 추가 실행

원인:  연관 데이터를 루프 안에서 건별로 조회
       JPA 지연 로딩이 의도치 않게 반복 트리거

고침:  프로젝트 ID 목록을 한 번에 넘겨
       WHERE project_id IN (...) 일괄 조회로 전환

한계:  부하 환경에서는 로그인 큐 영향에 묻혀 단독 수치 측정이 어려웠음
       운영 환경에서 replica 증설 후 재측정 필요
```

### 꼬리질문

**Q. N+1 문제를 어떻게 발견했나요?**
> 쿼리 로그(`spring.jpa.show-sql=true` 또는 p6spy)를 켜고 단건 요청을 날려보면
> 예상보다 많은 SELECT가 찍히는 것으로 바로 확인됩니다.
> 부하 테스트 단계에서는 DB 슬로우 쿼리 로그와 함께 RPS 대비 DB 쿼리 수를 비교해서 파악했습니다.

**Q. JPA에서 N+1을 해결하는 방법에는 무엇이 있나요?**
> - **Fetch Join**: `JOIN FETCH`로 연관 엔티티를 한 번에 조회. 페이징과 함께 쓰면 주의 필요.
> - **@EntityGraph**: 어노테이션으로 fetch 전략 지정.
> - **Batch Size**: `@BatchSize` 또는 `hibernate.default_batch_fetch_size`로 IN 쿼리 자동 생성.
> - **직접 IN 쿼리**: 이번처럼 ID 목록을 모아서 `findByIdIn()`으로 일괄 조회.
> 페이징이 있는 목록 조회엔 Fetch Join 대신 Batch Size나 직접 IN 쿼리가 안전합니다.

**Q. Lazy vs Eager loading 차이는?**
> - **Lazy**: 연관 엔티티를 실제로 접근할 때 쿼리 실행. 기본값(컬렉션).
>   트랜잭션 밖에서 접근하면 `LazyInitializationException` 발생.
> - **Eager**: 엔티티 로딩 시 즉시 JOIN. 무조건 가져오기 때문에 불필요한 데이터 로딩이 생길 수 있음.
> 일반적으로 Lazy가 기본이고, 필요한 경우에만 fetch join으로 명시적으로 가져오는 게 권장됩니다.

**Q. IN 절에 ID가 너무 많으면 문제가 되지 않나요?**
> PostgreSQL 자체 IN 절 크기 제한은 없지만, 수천 개 이상이면 쿼리 파싱 비용과
> 플래너 최적화 한계로 오히려 Seq Scan이 선택될 수 있습니다.
> 보통 1,000개 이상이면 배치로 나눠서 처리하거나 임시 테이블을 고려합니다.
> 이 프로젝트에서는 목록 페이지 크기가 최대 10이라 문제가 없었습니다.

---

## 한계 — 반드시 말할 수 있어야 함

**Q. 로그인 자체가 느린 건 못 고쳤나요?**
> 코드 개선 이후에도 로그인 절대 응답시간이 길게 유지되길래 원인을 추적했습니다.
> Kubernetes pod CPU `requests: 200m` 제한이 지배적 병목이었고,
> 이건 백엔드 코드 레벨에서 더 줄일 수 있는 구간이 아니라고 판단했습니다.
> 수치와 함께 인프라 담당에 전달했고, 해결책은 `requests.cpu` 상향 및 replica 증설입니다.

---

---

## 설계 결정 — AI Agent 실행 상태 관리

### 배경 (면접관에게 먼저 설명할 것)

이 시스템은 AI Agent가 여러 단계(parse → validate → legal → report)로 순서대로 실행됩니다.
각 단계는 FastAPI로 비동기 호출하고, 실행에 수십 초~수 분이 걸립니다.
프론트엔드는 버튼(validate / legal / report)을 보여주는데, **각 버튼이 지금 활성화돼야 하는지를 백엔드가 판단**합니다.

### 핵심 설계 문제

> "비동기로 실행 중인 AI Agent 상태를 어떻게 정확하게 추적할 것인가?"

단순하게 보이지만 실제로는 세 가지 문제가 얽혀 있었습니다.

---

### 문제 A — 비동기 Race Condition

```
상황:  프론트가 "legal 실행" 버튼을 누름
       백엔드는 FastAPI에 비동기로 요청 후 즉시 202 반환
       프론트는 바로 button-states 폴링 시작

문제:  FastAPI가 아직 시작도 안 했는데 폴링이 먼저 도착하면?
       → agent_logs에 running 행이 없음
       → "아직 실행 안 됨" = 버튼 활성화
       → 사용자가 legal을 중복 클릭 가능

해결:  FastAPI 호출 전에 동기로 status_code = 'running' 을 DB에 먼저 기록
       (202 응답이 나가기 전에 행이 존재하도록 순서를 보장)
```

코드로 보면:
```java
// 순서 중요: upsertStatementLogRunning 먼저, 그 다음 비동기 fire
agentLogRepository.upsertStatementLogRunning(projectId, sid, AgentTypeCode.LEGAL.getCode());
agentAsyncService.fireLegal(projectId, sid, currentUserId);
```

### 문제 B — Agent 크래시 시 영구 잠금

```
문제:  FastAPI가 실행 도중 죽으면 status_code가 'running'으로 영원히 남음
       → legal 버튼이 영구적으로 비활성
       → 사용자가 재실행 불가

해결:  "stale" 개념 도입
       updated_at 기준 900초 이상 갱신이 없으면 running으로 취급하지 않음

쿼리:  AND COALESCE(updated_at, created_at) >= NOW() - (:thresholdSeconds * INTERVAL '1 second')
```

결과: FastAPI가 죽어도 15분 후 자동으로 버튼 활성화됨.

### 문제 C — 조건부로 실행되는 Agent 처리

```
상황:  validate 실행 시 safety_doc은 항상 실행되지만,
       link / vision 은 증빙 파일이 있을 때만 FastAPI가 실행

문제:  legal 활성화 조건으로 "link와 vision이 통과해야 한다"고 하면
       → 증빙이 없어서 link/vision이 실행 안 된 경우 영원히 조건 미충족

해결:  "로그가 존재하는 경우에만 통과 여부를 검사"
```

코드로 보면:
```java
boolean linkExists = agentLogRepository.existsByUsageStatementIdAndAgentTypeCode(sid, LINK);
boolean linkPassed = !linkExists  // 실행 안 됐으면 통과로 간주
    || agentLogRepository.existsStatementLogWithSuccessOrHil(sid, LINK);
```

### 문제 D — 선기록 범위를 어디까지 할 것인가

```
문제:  safety_doc은 선기록(running 선기록)을 하는데, link/vision은 왜 안 하나?

이유:  FastAPI가 link/vision을 실행할지 여부를 자체 판단함
       만약 백엔드가 link를 미리 'running'으로 기록했는데 FastAPI가 실행 안 하면
       → link가 'running'에 영원히 갇힘 (stale 만료 전까지 legal 차단)
       → 회귀 버그 발생

결정:  "항상 실행되는 agent(safety_doc)만 선기록, 조건부 agent(link/vision)는 선기록 안 함"
```

---

### 전체 구조 한 줄 요약

> `agent_logs` 테이블 하나가 AI 실행 상태의 단일 진실 공급원(Single Source of Truth).
> 프론트 UI 상태(버튼 활성화)와 백엔드 실행 가드(중복 실행 방지)가 동일한 테이블을 참조해서 일관성 유지.

---

### 꼬리질문

**Q. 왜 별도 상태 관리 테이블을 만들지 않고 agent_logs를 그대로 썼나요?**
> 별도 상태 테이블을 만들면 agent_logs와 동기화 문제가 생깁니다.
> FastAPI가 직접 agent_logs를 갱신하는 구조에서, 상태만 따로 관리하면
> 두 테이블 간 불일치가 발생했을 때 어느 쪽이 맞는지 알 수 없습니다.
> agent_logs 자체를 상태 기록으로 쓰면 FastAPI 갱신 → 백엔드 조회가 단일 흐름으로 유지됩니다.

**Q. 900초(stale) 기준은 어떻게 정했나요?**
> FastAPI의 최대 타임아웃이 60초로 설정되어 있고, 가장 오래 걸리는 agent가 수 분 단위였습니다.
> 900초(15분)는 정상 실행 최대 시간보다 충분히 길고, 사용자가 "왜 버튼이 안 되지?" 하고
> 기다리기엔 너무 긴 시간이 아닌 지점으로 설정했습니다.
> 설정값으로 외부화(`@Value`)되어 있어서 환경별로 조정 가능합니다.

**Q. legal 실행 전 가드 조건이 두 종류(requireLegalRan / requireLegalCompleted)인 이유는?**
> 사용내역서 워크플로우에서 두 작업의 성격이 다릅니다.
> `request-supplement`(보완 요청)은 legal 결과가 좋든 나쁘든 "한 번은 봤다"는 사실만 필요합니다.
> `complete-review`(최종 승인)는 legal이 실제로 통과(success 또는 hil)해야만 진행 가능합니다.
> 같은 조건으로 묶으면 legal이 fail 난 상황에서도 승인이 가능해지는 비즈니스 오류가 생깁니다.

**Q. 폴링 방식 대신 WebSocket이나 SSE를 쓰지 않은 이유는?**
> AI Agent 실행이 수십 초~수 분으로 실시간성이 그렇게 높지 않아서
> 폴링으로도 UX 저하가 없는 상황이었습니다.
> WebSocket/SSE는 연결 유지 비용과 k8s 환경에서의 세션 관리 복잡도가 올라가기 때문에,
> 복잡도 대비 이득이 없다고 판단했습니다.

---

*작성일: 2026-07-06*
