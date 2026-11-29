# [시스템 설계] 처리율 제한기 (Rate Limiter · Token Bucket · Redis)

- 작성일: 2026-11-29
- 키워드: System Design, Rate Limiter, Throttling, Token Bucket, Leaky Bucket, Fixed Window, Sliding Window Log, Sliding Window Counter, GCRA, Redis, Lua Script, EVAL, Redis Functions, Redis Cell, CL.THROTTLE, Atomicity, Lost Update, Clock Skew, Fail-Open, Fail-Close, Hot Key, Lease, HTTP 429, Retry-After, RateLimit Header, RFC 6585, Nginx limit_req, Envoy, Bucket4j, Cost-Weighted Quota

## 1. 핵심 요약 (What & Why)

앞의 네 편은 더 많은 요청을 받는 이야기였다. 인스턴스를 늘리고, 캐시로 읽기를 덜어내고, 데이터를 나누고, 큐로 시간을 벌었다. 이번 편은 방향이 반대다. **받지 않을 요청을 어떻게 거절할 것인가.**

이 질문이 어색하게 느껴지는 이유는, 거절을 실패로 배웠기 때문이다. 하지만 자원이 유한한 이상 거절은 피할 수 없다. 문제는 거절이 **일어나느냐**가 아니라 **어디서, 누구에게, 어떤 모양으로 일어나느냐**다. 아무 데서도 거절하지 않는 시스템은 결국 가장 안쪽(가장 비싼 곳)에서, 모든 사용자에게, 타임아웃과 500으로 거절한다. 처리율 제한기는 그 거절을 **바깥으로, 국소적으로, 설명 가능한 형태로** 옮기는 장치다.

**왜 API 게이트웨이나 서비스 경계에 두는가.** 요청 하나는 안쪽에서 여러 개의 비싼 일로 증폭된다.

- **비용**: API 요청 1건이 DB 쿼리 수 건, 외부 API 호출, 모델 토큰, 이미지 변환으로 번진다. 경계에서 1건을 막으면 안쪽에서 열 건을 아낀다. 요청을 받은 뒤에 거절하는 것은 이미 돈을 쓴 뒤의 거절이다.
- **공정성**: 한 사용자의 버스트가 다른 사용자의 지연이 된다(noisy neighbor). 다중 테넌트 시스템에서는 이것이 기능 장애로 보인다. 특정 사용자만 느려지는 것이 아니라 **모두가** 느려지기 때문이다.
- **연쇄 장애 방지**: 과부하 상태의 서비스는 처리량이 오히려 떨어진다. 스레드 풀이 마르고, 큐가 차고, 타임아웃이 재시도를 부르고, 재시도가 부하를 두 배로 만든다(retry storm). 제한기는 요청이 큐에 들어가기 **전에** 자른다. 큐 안에서 자르는 것은 이미 늦다.
- **남용과 봇**: 스크래핑, 자격 증명 대입(credential stuffing), 카드 빈징(card testing). 인증 **앞단**에서 IP나 키 단위로 걸러야 하는데, 그 위치에는 아직 사용자 신원이 없다.

**처리율 제한은 한 가지가 아니다.** 네 가지를 섞으면 정책이 무너진다.

| 구분 | 세는 것 | 언제 효과가 큰가 | 대표 구현 |
| --- | --- | --- | --- |
| Rate limit | 단위 시간당 요청 수 | 짧고 잦은 호출, 봇 | token bucket, window 계열 |
| Concurrency limit | **지금 처리 중인** 요청 수 | 오래 걸리는 요청, 무거운 쿼리 | 세마포어, bulkhead, `limit_conn` |
| Quota | 긴 기간의 총량(일/월) | 플랜, 과금, 남용 누적 | 기간 카운터, 청구 시스템 |
| Load shedding | 서버 자신의 여유 | 이미 과부하일 때 | 503 + `Retry-After`, 우선순위 큐 |

초당 100건으로 제한해도, 한 건이 10초 걸리는 요청 100개가 동시에 들어오면 시스템은 죽는다. 반대로 동시성만 제한하면, 1ms짜리 요청 100만 건이 초당으로는 문제없이 통과한다. **속도와 동시성은 다른 축이고, 둘 다 필요하다.**

네 문장으로 정리한다.

1. **처리율 제한은 자원을 지키는 일이 아니라, 거절의 위치와 단위를 정하는 일이다.** 어디서 자르고, 무엇을 키로 삼고, 무엇을 세는지가 어떤 알고리즘을 쓰는지보다 결과를 더 크게 바꾼다.
2. **버스트 허용과 평균 처리율은 다른 손잡이다.** token bucket의 `b`(버킷 크기)와 `r`(초당 보충량)처럼 분리하면 "평소엔 조용하고 가끔 몰리는" 실제 트래픽을 하나의 정책으로 표현할 수 있다. `r`만으로는 버스트를 표현할 수 없고, `b`만으로는 속도가 없다.
3. **분산 환경에서 어려운 것은 알고리즘이 아니라 읽기-수정-쓰기의 원자성과 시계다.** 원자성을 잃으면 제한기는 오류 없이 조용히 느슨해지고, 시계가 갈라지면 창이 겹쳐 같은 구간을 두 번 센다.
4. **제한기가 죽었을 때 무엇을 할지 정하지 않은 제한기는, 장애 시 보호도 가용성도 반쯤 잃는다.** fail-open과 fail-close는 취향이 아니라 엔드포인트마다 답이 다른 정책 결정이다.

## 2. 내부 메커니즘과 구조 (How it works)

### 2.1 무엇을 키로, 무엇을 셀 것인가

알고리즘보다 먼저 정할 것이 있다.

- **키**: 누구의 요청을 세는가. IP, 사용자 ID, API 키, 테넌트, 라우트, 또는 그 조합. IP는 인증 전에 쓸 수 있지만 NAT 뒤의 수천 명이 하나의 버킷을 공유하고, 사용자 ID는 공정하지만 인증을 통과한 뒤에야 알 수 있다(그래서 인증 엔드포인트는 IP로만 막을 수 있다). 키 설계는 6.4에서 따로 다룬다.
- **비용(cost)**: 요청마다 무게가 같은가. 같은 1건이라도 조회와 보고서 생성은 다른 양의 자원을 쓴다. 비용 가중치는 `limit = 요청 수`가 아니라 `limit = 비용 단위`가 되게 하고, 판정은 `tokens >= cost`로 한다. 이 한 줄이 "비싼 엔드포인트만 먼저 막히는" 정책을 만든다.
- **범위**: 전역(전체 트래픽 보호), 키별(사용자별 공정성), 라우트별(비싼 기능 보호). 실무에서는 **전역 + 키별 + 라우트별**을 동시에 걸고, 가장 먼저 걸리는 것이 답이 된다.

> [!NOTE]
> 여러 제한이 동시에 적용될 때는 **모두 통과해야 허용**이다. 그런데 모든 제한기에 대해 토큰을 미리 빼 두면, 거절된 요청이 다른 제한기의 토큰까지 소모해 불공정해진다. 그래서 구현은 "판정만 하고, 마지막에 모두 통과했을 때 차감"이 이상적이지만, 그 사이에 다른 요청이 끼어들 수 있어 원자적으로 만들기 어렵다. 실무의 타협은 **가장 싼 제한을 먼저** 두고(거절 가능성이 높은 것), 통과한 요청만 다음 제한에서 차감하는 순서다.

### 2.2 Token Bucket: 채우는 양과 담기는 양을 분리한다

가장 널리 쓰이는 알고리즘이다. 버킷에 토큰이 담기고, 요청은 토큰을 소비한다.

```text
capacity b        버킷에 담기는 최대 토큰 수 = 허용하는 버스트 크기
refill rate r     초당 보충되는 토큰 수 = 허용하는 평균 처리율
cost c            요청 하나가 소비하는 토큰 수

요청 시각 t 의 판정 (지연 리필, lazy refill)
  tokens = min(b, tokens + r * (t - last))     # 마지막 계산 이후 흐른 만큼만 보충
  last = t
  if tokens >= c:  tokens -= c;  허용
  else:            거절, retry_after = ceil((c - tokens) / r)
```

핵심 성질 네 가지.

1. **장기 평균은 `r`을 넘지 않는다.** 길이 `T`인 구간에서 허용량은 `r * T + b`를 넘지 않고, `T`가 커질수록 `b`의 몫은 0에 가까워진다. 초기 버스트는 한 번뿐인 크레딧이지 영구적인 속도 상향이 아니다.
2. **짧은 구간의 최대치는 `b + r * T`다.** 길이 `T`인 구간에서 최대 `b + r * T`건이 통과할 수 있다. 이것이 "버스트를 허용한다"의 정확한 의미다. `b`를 1로 두면 버스트가 사실상 없는 속도 제한이 되고, `r`을 작게 `b`를 크게 하면 "가끔 몰아 쓰는" 클라이언트에 친화적이 된다.
3. **지연 리필이라 배경 작업이 없다.** 상태는 `(tokens, last)` 두 수뿐이고, 시간이 흐른 만큼을 곱셈 한 번으로 계산한다. 타이머도, 별도 스레드도, 틱도 없다. 이 성질이 분산 구현을 단순하게 만든다 — 상태가 작아 한 키에 다 담기고, 한 번의 원자적 연산으로 갱신할 수 있다.
4. **완전 충전 시간이 지나면 상태가 초기값과 같다.** 빈 버킷에서 가득 차기까지 `b / r`초가 걸리므로, 그보다 오래 유휴인 키는 지워도 결과가 같다. 이것이 TTL 산정의 근거다(2.7).

```text
가상 계산 예 (실측이 아니라 수식 확인용)
  b = 100, r = 10/s, 버킷이 가득 찬 상태에서 시작
  0.0s  요청 80건  -> tokens 100 - 80 = 20
  3.0s  요청 30건  -> tokens 20 + 30 = 50, 50 >= 30 이므로 허용, tokens 20
  4.0s  요청 40건  -> tokens 20 + 10 = 30 < 40,  거절
                       retry_after = ceil((40 - 30) / 10) = 1초
```

### 2.3 Leaky Bucket: 버스트를 큐로 받고 일정 속도로 내보낸다

반대 발상이다. 입력은 그대로 받되, **출력 속도를 고정**한다. 큐가 가득 차면 그때 거절한다.

```text
도착 -> [ 큐 (길이 q) ] -> 일정 속도 r 로 유출
  큐에 자리가 있으면 대기, 없으면 거절
  출력 간격은 항상 1/r (평탄화)
```

두 가지 형태가 있고, 실무에서 섞여 쓰인다.

- **미터(meter)형**: 큐를 만들지 않고 "지금 이 속도로 내보낼 수 있는가"만 센다. 대기 시간이 생기지 않는다.
- **큐(queue)형**: 실제로 요청을 지연시켜 내보낸다. 지연이 생기는 대신 출력이 완전히 평탄하다.

Nginx의 `limit_req`가 두 번째 계열이다. `burst`는 큐 길이이고, 초과분은 기본적으로 **지연**되며, `nodelay`를 주면 지연 없이 통과시키되 버스트 슬롯을 소비한다. `delay=number`로 일부만 지연시킬 수도 있다.

**token bucket과의 관계.** 둘은 같은 가족이다. token bucket은 "출력 쪽에 버스트를 허용"하고, leaky bucket은 "출력은 평탄하게 두고 입력 쪽에 큐를 둔다". GCRA(Generic Cell Rate Algorithm)는 이 둘을 하나의 수식으로 표현한다 — 아래 2.7에서 다시 나온다.

**대가는 지연이다.** 큐에 넣는 순간 p99가 늘어나고, 사용자(또는 클라이언트)의 타임아웃이 먼저 터지면 그 재시도가 **새 트래픽**으로 돌아온다. 그래서 API 앞단에서는 leaky bucket을 "기다리게 하는 장치"보다 "거절하는 장치"로 쓰는 편이 낫다. 지연은 사용자에게 가장 비싼 자원이다.

### 2.4 Fixed Window Counter: 가장 싸고, 가장 거칠다

```text
key = rl:{id}:{floor(t / W)}
count = INCR key
if count == 1: EXPIRE key W
허용 if count <= limit
```

- **장점**: 키당 정수 하나. `INCR`이 원자적이다. 구현이 몇 줄이고, 어떤 저장소에도 붙는다. 초당 수만 건을 처리해야 하는 앞단에서는 이 단순함이 실제 성능 차이를 만든다.
- **단점 1, 경계 스파이크**: 창의 끝과 다음 창의 시작이 맞닿아 있다. 60초 창에 100건 제한이면, `00:59`에 100건, `01:00`에 100건이 통과해 **2초 안에 200건**이 지나간다. 어느 시점에서도 "최근 60초"의 실제 건수는 200이다.
- **단점 2, 계단식 리셋**: 창이 한꺼번에 비워지므로, 클라이언트가 `Retry-After`를 따라 창이 바뀌는 순간에 몰리면 그 순간이 다시 피크가 된다(thundering herd). 창의 시작이 모두에게 같기 때문이다.
- **단점 3, TTL 관리**: `INCR`과 `EXPIRE`가 두 명령이면 그 사이에 죽었을 때 TTL 없는 키가 영원히 남는다(메모리 누수). `SET ... EX NX`와 `INCR`의 조합이나, Lua로 묶어야 한다.

> [!NOTE]
> 고정 창은 "분당 1000건" 같은 **대략적 상한**에는 충분하고, "초당 100건" 같은 **SLA**에는 부족하다. 경계 스파이크가 허용 오차 안이면 가장 싼 선택이 정답이다. 문제는 대개 알고리즘이 아니라, 고정 창을 골라 놓고 정확한 초당 제한을 기대하는 것이다.

### 2.5 Sliding Window Log: 정확하지만 무겁다

요청마다 타임스탬프를 남기고, 매번 "최근 W초 안의 개수"를 센다.

```text
ZREMRANGEBYSCORE key 0 (now - W)      # 창 밖 기록 제거
count = ZCARD key
if count < limit:
    ZADD key now <unique-member>
    허용
PEXPIRE key W
```

- **정확하다.** 어느 순간에 재도 "최근 W초"의 건수가 정확히 limit 이하이고, 경계 스파이크가 없다. GCRA가 이 성질(롤링 윈도)을 O(1)로 흉내 내는 것과 달리, 로그는 정말로 모든 시각을 기억한다.
- **메모리가 limit에 비례한다.** `limit = 10,000`이면 키 하나에 최대 1만 개 엔트리다. 활성 키가 10만이면 수억 개 노드가 필요하다. 정수 몇 개를 쓰는 다른 알고리즘과 비교할 수 없는 비용이다.
- **동시성 함정**: `now`를 여러 요청이 같은 값으로 쓰고 member를 `now`로 두면, 같은 밀리초의 두 요청이 **하나의 member로 합쳐져** 덜 세어진다. member는 유일해야 한다(요청 ID 등). 그리고 `now`는 서버가 아니라 **한 곳의 시계**에서 와야 한다.

### 2.6 Sliding Window Counter: 두 카운터로 경계를 봉합한다

고정 창의 값싼 성질을 유지하면서 경계를 부드럽게 만든다.

```text
cur  = 이번 창의 카운트,  prev = 지난 창의 카운트
e    = 이번 창에서 흐른 시간,  W = 창 길이

est = cur + prev * (1 - e / W)
허용 if est + cost <= limit
```

이번 창의 카운트는 그대로 세고, 지난 창의 카운트는 **아직 창 안에 남아 있는 비율**만큼만 더한다. 경계 직후에는 지난 창이 거의 전부 계상되고, 창 끝에 가까워지면 거의 0이 된다.

- **비용**: 키당 카운터 두 개. 고정 창과 사실상 같다.
- **정확도**: 지난 창의 도착이 균등하다고 가정한다. 실제 도착이 창의 앞쪽에 몰렸다면 실제로는 창 밖인 요청을 더 세어 **엄격해지고**, 뒤쪽에 몰렸다면 실제로는 안인 요청을 빼고 세어 **느슨해진다**. 오차는 지난 창 카운트에 비례하며, 최악의 경우 고정 창처럼 순간 초과가 생길 수 있다. 다만 경계의 모양이 절벽에서 완만한 곡선이 되므로, 체감과 클라이언트의 재시도 패턴이 훨씬 안정적이다.

> [!WARNING]
> "슬라이딩 윈도 카운터는 근사다"라는 말은 **계약이 근사**라는 뜻이지 **안전하지 않다**는 뜻이 아니다. 결제 한도나 쿼터처럼 정확성이 계약인 곳에는 로그나 GCRA를 쓴다. 반대로 "초당 100건쯤" 같은 운영 보호에는 근사로 충분하고, 그 근사가 저장 비용을 수십 배 줄인다.

### 2.7 분산 환경: Redis에서 원자성을 얻는 방법

앞의 다섯 알고리즘은 모두 "읽고, 계산하고, 쓰는" 세 단계다. 단일 프로세스 안에서는 락 한 줄로 끝나지만, 인스턴스가 10대면 이야기가 달라진다.

**(1) 왜 중앙 저장소가 필요한가.** 각 인스턴스가 자기 메모리에 버킷을 들면, 제한은 **인스턴스 수만큼 곱해진다.** 버킷 크기 100을 10대로 나누면 각자 100이 되어 실제로는 1,000이 된다. 로드밸런서가 고르게 분배하지 않으면 어떤 인스턴스는 먼저 걸리고 어떤 인스턴스는 남는데, 사용자는 그 불균형을 "가끔 통과되는 제한"으로 경험한다. Envoy의 로컬 rate limit 필터가 기본적으로 **프로세스 단위**라는 점도 같은 성질이다 — 전역 제한이 필요하면 별도의 전역 서비스를 붙여야 한다.

**(2) 원자성 없이 세는 것의 실패.** 두 인스턴스가 같은 키를 동시에 읽는다.

```text
limit = 10, 현재 카운터 = 9
  POD A: GET -> 9        POD B: GET -> 9
  POD A: 9 + 1 <= 10, 허용      POD B: 9 + 1 <= 10, 허용
  POD A: SET 10          POD B: SET 10
결과: 요청 2건이 허용되었지만 카운터는 10. 잃어버린 갱신(lost update).
```

이 실패는 **오류를 내지 않는다.** 로그도, 지표도, 알람도 없다. 그저 제한이 조금씩 느슨해지고, 부하가 높을수록 더 느슨해진다. 낙관적 락(`WATCH`/`MULTI`)으로 막을 수는 있지만, 경합이 심하면 재시도가 폭증하고 그 재시도가 다시 경합을 만든다. 제한기가 트래픽을 줄이려고 만든 재시도가 트래픽이 되는 셈이다.

**(3) 해법 1, 원자적 명령으로 표현하기.** `INCR`은 읽기-더하기-쓰기를 한 명령으로 처리한다. 그래서 고정 창 카운터는 Lua 없이도 원자적이다. 문제는 그 이상의 계산(리필, 가중치, 다중 키)이 필요할 때다.

**(4) 해법 2, Lua 스크립트.** Redis는 명령을 **한 번에 하나씩** 실행하므로, 스크립트 하나는 통째로 원자적이다. 스크립트 중간에 다른 클라이언트의 명령이 끼어들 수 없다. `EVALSHA`로 스크립트 본문 전송을 생략하고(처음 한 번 `SCRIPT LOAD`), `NOSCRIPT` 오류가 나면 `EVAL`로 되돌아가는 것이 표준 패턴이다. 7.0부터는 **Redis Functions**(`FUNCTION LOAD`, `FCALL`)로 스크립트를 서버에 라이브러리로 등록해 캐시 관리 부담을 없앨 수 있다.

**(5) 해법 3, 알고리즘을 한 개의 수로 바꾸기 — GCRA.** GCRA는 이론적 도착 시각(TAT, theoretical arrival time) 하나로 token bucket과 같은 판정을 한다.

```text
T  = period / count          # 방출 간격 (예: 60초에 30건이면 2초)
tau = (max_burst - 1) * T    # 버스트 허용 폭 (시간 단위)

요청 시각 t:
  if TAT - tau <= t:  허용,  TAT = max(TAT, t) + T
  else:               거절,  retry_after = (TAT - tau) - t
  (TAT 이 비어 있으면 TAT = t 로 시작)
```

상태가 **숫자 하나**다. 버킷 잔량도, 마지막 리필 시각도, 창의 경계도 없다. 그래서 명령 하나로 판정이 끝나고, Lua도 필요 없다. redis-cell 모듈의 `CL.THROTTLE key max_burst count period [quantity]`가 이 방식이며, 응답은 정수 다섯 개다.

```text
CL.THROTTLE user123 15 30 60 1
  1) 제한 여부 (0 허용, 1 거절)
  2) 총 한도 (max_burst + 1)
  3) 남은 양
  4) 재시도까지 초 (허용이면 -1)
  5) 한도가 완전히 회복되는 시각까지 초
```

> [!WARNING]
> redis-cell은 **모듈**이다. 표준 Redis에 내장되어 있지 않으므로 관리형 서비스에서 쓸 수 없을 수 있고, 저장소 README는 유지보수가 "best effort"라고 밝히고 있다. 의존 여부는 "명령 하나로 끝난다"는 장점과 "플랫폼에 종속된다"는 비용을 함께 보고 정한다. 같은 GCRA를 Lua 스무 줄로 직접 구현하는 것도 흔한 선택이다.

**(6) 시계 문제.** 시계는 세 층에서 갈라진다.

- **인스턴스 사이**: 앱 서버의 NTP가 몇백 ms 어긋나면 같은 요청이 서로 다른 창에 속한다. 창 경계 근처에서 같은 구간을 두 번 세거나, 두 번 빼고 센다.
- **앱과 Redis 사이**: 앱이 계산한 `now`를 넘기면 Redis가 아무리 정확해도 앱의 오차를 그대로 받는다.
- **Redis 노드 사이**: 장애 조치(failover) 후 새 마스터의 시계가 이전과 다를 수 있다.

정답은 하나다. **판정에 쓰는 시계를 한 곳으로 모은다.** 스크립트 안에서 `redis.call('TIME')`으로 시각을 읽으면 모든 인스턴스가 같은 시계를 쓴다. NTP가 뒤로 점프해 `delta`가 음수가 되는 경우도 있으므로 `max(0, delta)`로 막는다. 클라이언트에게는 절대 시각(타임스탬프)보다 **남은 초**(`Retry-After`)를 주는 편이 안전하다 — 클라이언트의 시계를 믿지 않는 계약이기 때문이다.

**(7) TTL과 메모리.** 제한기 키는 트래픽만큼 늘어난다. 사용자 100만 명이면 키 100만 개다.

- TTL은 **완전 충전 시간 이상**으로 잡는다. token bucket은 `ceil(b / r)`초, 고정 창은 창 길이, GCRA는 `tau` 이상. 그보다 짧으면 상태가 초기화되어 제한이 느슨해지고, 그보다 길면 메모리만 쓴다.
- `maxmemory-policy`가 제한기 키를 쫓아내면(eviction) 제한이 느슨해진다. 제한기 전용 인스턴스를 두거나, 최소한 정책이 `allkeys-lru`일 때 이 위험을 인지해야 한다. `noeviction`이면 쓰기가 실패하고, 그 실패가 곧 fail-open/close 결정이 된다.

**(8) 지연과 가용성.** 제한기가 요청 경로에 들어오면, 요청마다 Redis 왕복이 한 번 붙는다. p50에는 보이지 않아도 p99에는 보인다. 같은 가용 영역에 두고, 커넥션 풀을 재사용하고, 가능하면 파이프라이닝한다. 그리고 **제한기의 SLO가 곧 API의 SLO**가 된다는 사실을 받아들여야 한다. 제한기가 5ms에 응답하지 못하면, 그 요청은 제한되지 않은 것이 아니라 **지연된 것**이다.

**(9) 계층적 제한과 핫 키.** 키 하나는 Redis 클러스터의 슬롯 하나에 산다. 그래서 그 키의 처리량 상한은 **단일 노드의 처리량**이다. 100만 사용자에게 각자 키를 주면 문제가 없지만, "전역" 키 하나를 두면 모든 요청이 한 노드로 몰린다. 해법은 계층화다.

```text
[ 요청 ] -> 로컬 버킷 (인스턴스별 b/N)  --고갈-->  중앙 버킷에서 한 덩어리 임대
                                                      (예: 50 토큰씩)
```

로컬 버킷이 대부분의 판정을 처리하고, 중앙은 **임대(lease)** 단위로만 호출된다. Redis 호출이 `1/덩어리`로 줄고, 대신 정확도가 덩어리 크기만큼 손해를 본다(인스턴스마다 최대 덩어리 하나만큼 초과 허용). Envoy가 로컬 필터로 큰 버스트를 흡수하고 전역 서비스로 정밀 제한을 하는 2단 구조가 같은 발상이다.

> [!NOTE]
> 핫 키 문제는 "전역 제한"이라는 요구에서 나온다. 전역 제한이 정말 필요한가? 대개는 **테넌트별 제한**으로 충분하고, 그것도 아니라면 **샤딩된 카운터의 합**(키를 N개로 나눠 병렬 증가시키고 나중에 합산)으로 근사할 수 있다. 단, 합산은 증가 연산에는 되지만 버킷의 `min(b, ...)`에는 되지 않는다. 샤딩은 알고리즘을 바꾸는 일이다.

### 2.8 Fail-Open과 Fail-Close

제한기가 판정을 못 할 때(Redis 타임아웃, 연결 실패, 예외) 두 가지 답이 있다.

| 정책 | 동작 | 지키는 것 | 잃는 것 |
| --- | --- | --- | --- |
| Fail-open | 통과시킨다 | 가용성 | 보호. 제한기를 죽이는 것이 우회 수단이 된다 |
| Fail-close | 거절한다 | 보호 | 가용성. 제한기가 단일 장애점이 된다 |

둘 다 순수하게 옳지 않다. 실무의 답은 **세 번째**다.

```text
fail-open + 로컬 상한
  중앙 판정 불가 -> 인스턴스별 로컬 버킷으로 낮은 속도만 허용
  (예: 전역 한도의 1/N, 또는 절대값으로 초당 5건)
```

이것이 "보호를 포기하는 것"이 아니라 "다른 보호로 갈아타는 것"이다. 그리고 어느 엔드포인트에 어느 정책을 쓸지는 **비용과 대체 가능성**으로 정한다.

- **싼 조회**: fail-open + 로컬 상한. 잠깐 느슨해져도 손실이 작다.
- **비용이 큰 호출**(모델, 외부 과금 API): fail-close. 잠깐의 429가 청구서 폭주보다 낫다.
- **인증/로그인**: fail-close + 낮은 상한. 여기서 느슨해지면 자격 증명 대입이 그대로 통과한다.

> [!WARNING]
> **타임아웃을 정하지 않은 fail 정책은 정책이 아니다.** Redis 클라이언트의 기본 타임아웃(수 초)을 그대로 두면, Redis가 느려질 때 모든 요청이 그 시간만큼 기다린다. 제한기 호출에는 짧고 명시적인 타임아웃(수십 ms 수준)을 걸고, 그 시간을 넘으면 위 표의 정책으로 넘어가야 한다. 이 숫자 하나가 장애의 모양을 바꾼다.

## 3. 구조 도식 (Architecture Diagram)

![처리율 제한기의 알고리즘과 분산 카운터 구조](./images/rate-limiter-token-bucket-redis.png)

- **A 거절은 어디서 일어나는가 (왼쪽 위)**: 요청은 CLIENT에서 EDGE, GATEWAY, SERVICE, DOWNSTREAM으로 내려간다. 아래로 갈수록 요청 하나가 더 많은 자원을 쓴다. 그래서 같은 1건이라도 **바깥에서 자르면 비용이 0에 가깝고, 안쪽에서 자르면 이미 돈을 쓴 뒤**다. 아래 네 줄이 경계에 두는 이유다 — 남용, 비용 증폭, 공정성, 연쇄 장애. 마지막 줄이 실무의 기준이다. 가장 바깥이 좋지만, **키를 볼 수 있는 가장 바깥**이어야 한다. IP만 볼 수 있는 위치에서는 사용자별 공정성을 만들 수 없다.
- **B 토큰 버킷 (가운데 위)**: 버킷에 담긴 토큰과 위에서 떨어지는 보충(`r tokens/s`)이 보인다. 오른쪽 점선이 용량 `b`, 곧 허용하는 최대 버스트다. 식은 지연 리필 한 줄이며, 배경 타이머가 없다는 것이 이 그림의 요점이다. 아래 두 줄이 두 손잡이다. 평균은 `r`이 정하고, 순간은 `b`가 정한다. 마지막 줄은 TTL의 근거 — 버킷이 다시 가득 차면 상태가 초기값과 같으므로 키를 버려도 결과가 같다.
- **C 리크 버킷 (오른쪽 위)**: 요청이 큐로 들어가고, 아래로 **일정 속도**로 빠져나간다. 큐가 차면 거절하거나 기다리게 한다. 기다리게 하는 선택의 대가가 아래 빨간 두 줄이다 — p99가 오르고, 클라이언트 타임아웃이 먼저 터지면 재시도가 새 트래픽이 된다. 마지막 절이 두 알고리즘의 관계다. 같은 가족이고, 버스트를 **지금 내보내느냐 기다리게 하느냐**만 다르다.
- **D 창을 자르는 네 가지 방법 (왼쪽 아래)**: 첫 줄이 고정 창이다. 두 칸이 맞닿은 경계에서 앞 창의 100건과 뒤 창의 100건이 이어져 **2초에 200건**이 지나간다. 둘째 줄이 슬라이딩 로그 — 점 하나가 요청 하나이고, 최근 W초만 세므로 정확하지만 기억이 limit에 비례한다. 셋째 줄이 슬라이딩 카운터 — 지난 창을 남은 비율만큼만 더해 경계를 봉합한다. 마지막 줄이 선택 기준이다.
- **E 잃어버린 갱신 (가운데 아래)**: 두 인스턴스가 같은 카운터 9를 읽고, 둘 다 "9 + 1 <= 10"이라 판단해 둘 다 통과한다. 카운터는 10으로 끝나고 11번째 요청은 기록되지 않는다. **오류도 로그도 없이** 제한이 새는 것이 이 실패의 성질이다. 아래 초록 상자가 해법 — 읽기, 리필, 판정, 쓰기를 한 스크립트로 묶으면 그 사이에 아무도 끼어들 수 없다. 시계를 스크립트 안에서 읽어야 하는 이유도 여기 있다.
- **F 두 계층과 하나의 실패 (오른쪽 아래)**: 로컬 버킷을 인스턴스마다 두면 전체 한도가 인스턴스 수만큼 곱해진다. 그래서 로컬은 빠르게, 중앙은 정확하게 — 중앙이 토큰 덩어리를 임대하는 구조다. 아래 표가 장애 시의 답이다. 싼 조회는 허용하되 로컬 상한을 걸고, 비용이 큰 호출은 거절한다. 마지막 두 줄이 균형이다. fail-open은 구멍이 되기 쉽고, fail-close는 제한기를 모든 요청의 의존성으로 만든다.

## 4. 비교 표 (Comparison)

### 4.1 다섯 알고리즘

| 알고리즘 | 키당 상태 | 메모리 | 판정 비용 | 버스트 | 경계 스파이크 | 정확도 | 분산 구현 부담 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Token Bucket | 잔량, 마지막 시각 | 2 수 | O(1) | 허용 (`b`) | 없음 (연속 시간) | 정확 | Lua 1회 (원자적 읽기-수정-쓰기) |
| Leaky Bucket | 큐 상태 | 큐 길이에 비례 (미터형은 1 수) | O(1) | 큐 길이만큼, 지연 | 없음 | 정확 | 큐를 공유하면 원자성 + 순서 필요 |
| Fixed Window | 정수 1개 | 1 수 | O(1) | 창 경계에서 최대 2배 | **있음** | 거침 | `INCR` 한 번이면 원자적 |
| Sliding Window Log | 타임스탬프 목록 | O(limit) | O(log N) (정렬 구조) | 정확히 제한 | 없음 | 정확 | Lua + 정렬 집합, limit이 크면 비쌈 |
| Sliding Window Counter | 정수 2개 | 2 수 | O(1) | 경계에서 완만한 초과 | 약함 | 근사 | Lua 1회 |

정리하면 선택은 세 갈래다. **정확도가 계약**이면 로그나 GCRA(토큰 버킷 계열), **비용이 계약**이면 토큰 버킷, **단순함이 계약**이면 고정 창이다. 슬라이딩 카운터는 그 사이의 실용적 타협이다.

### 4.2 로컬 인메모리 vs Redis 중앙집중 vs 게이트웨이

| 항목 | 프로세스 로컬 | Redis 중앙집중 | 게이트웨이 (Nginx / Envoy) |
| --- | --- | --- | --- |
| 정확도 (다중 인스턴스) | 인스턴스 수만큼 곱해짐 | 정확 (원자적일 때) | Envoy 로컬 필터는 프로세스 단위, 전역은 별도 서비스 |
| 판정 지연 | 나노초 | 네트워크 왕복 1회 | 요청 경로 내, 수 µs ~ 수 ms |
| 새 의존성 | 없음 | Redis (가용성·용량) | 게이트웨이 설정, 전역이면 rate limit 서비스 |
| 장애 영향 | 없음 | 제한기 장애가 전 요청에 영향 | 게이트웨이 장애면 전면 |
| 정책 변경 | 재배포 | 즉시 (설정/스크립트) | 게이트웨이 설정 재적용 |
| 다중 서비스 공유 | 불가 | 가능 (공통 키) | 가능 (도메인/디스크립터) |
| 비용 가중치 | 구현 자유 | 구현 자유 | 게이트웨이 기능에 의존 |
| 적합 | 단일 인스턴스, 내부 배치 | 사용자·테넌트 단위 정책 | 익명 트래픽, DDoS 1차 방어 |

실무의 구성은 대개 셋을 **함께** 쓴다. 게이트웨이가 거친 IP 제한으로 큰 홍수를 자르고, 서비스가 Redis로 사용자·테넌트 단위의 정밀한 제한을 한다. 로컬은 그 사이에서 Redis 부하를 줄이는 완충재다.

### 4.3 응답 헤더와 429

| 헤더 | 의미 | 상태 |
| --- | --- | --- |
| `429 Too Many Requests` | 클라이언트가 너무 빠르게 보냈다 | RFC 6585 §4 |
| `Retry-After: 12` | 몇 초 뒤에 다시 보내라 (초 또는 HTTP-date) | RFC 9110 §10.2.3, 429와 함께 쓰라고 6585가 명시 |
| `RateLimit-Limit` / `-Remaining` / `-Reset` | 한도, 남은 양, 회복 시각 | 사실상 표준(de facto). 구현마다 `-Reset`의 의미가 다르다(초/ms/유닉스 시각/날짜) |
| `RateLimit` / `RateLimit-Policy` | 정책과 현재 가용량을 구조화 필드로 | IETF 드래프트(`draft-ietf-httpapi-ratelimit-headers`) |
| `Stripe-Rate-Limited-Reason` | 어떤 한도에 걸렸는지 | 벤더 확장(예: `global-rate`, `endpoint-concurrency`) |

`Retry-After`가 없으면 클라이언트는 **즉시** 재시도하고, 그것이 제한을 우회하는 가장 흔한 방법이 된다. 제한을 걸면서 재시도 시점을 알려주지 않는 것은, 줄을 세워 놓고 언제 들어갈지 말해주지 않는 것과 같다.

### 4.4 키 설계

| 키 | 보호 대상 | 잘 동작하는 경우 | 실패 모드 |
| --- | --- | --- | --- |
| IP | 익명 트래픽, 봇, DDoS | 인증 전 경로 | NAT·프록시 뒤의 다수 사용자가 한 버킷 공유, 프록시 환경에서 `X-Forwarded-For` 위조 |
| 사용자 ID | 계정별 공정성 | 로그인 이후 모든 경로 | 인증 전에는 존재하지 않음, 계정 다중 생성으로 우회 |
| API 키 | 클라이언트별 과금·계약 | B2B API, 파트너 | 키 공유 시 남용자 특정 불가 |
| 테넌트 | 전체 청구서 보호 | 멀티테넌트 SaaS | 너무 거칠어 한 사용자가 조직 전체 몫을 먹음 |
| 라우트 + 키 | 비싼 기능 보호 | 검색·보고서·내보내기 | 키 조합이 늘어나 관리 부담, 캐시 적중률 저하 |

### 4.5 429, 503, 500

| 상태 | 의미 | 누가 책임인가 | 클라이언트의 올바른 반응 |
| --- | --- | --- | --- |
| 429 | 너무 빠르다 (제한에 걸림) | 클라이언트 | `Retry-After`만큼 기다린 뒤 지수 백오프 + 지터 |
| 503 | 서버가 지금 처리할 수 없다 | 서버 | 재시도 가능하지만, 즉시 재시도는 금지 |
| 500 | 요청 처리 중 오류 | 서버 | 재시도 정책은 멱등성에 따름 |

제한에 걸린 요청에 503을 돌려주는 구현이 흔한데(예: Nginx `limit_req_status` 기본값이 503이다), 그러면 클라이언트와 운영자는 **과부하**와 **제한**을 구분할 수 없다. 제한은 429, 과부하는 503이다. Nginx에서는 `limit_req_status 429;`를 명시해야 한다.

## 5. 내가 깨달은 점 (My Insight)

- **제한기의 어려움은 알고리즘이 아니라 "한 걸음"에 있다.** 처음에는 다섯 알고리즘을 외우는 것이 공부라고 생각했다. 그런데 실제 장애는 알고리즘 선택에서 오지 않았다. `GET`하고 `SET`하는 사이에 다른 인스턴스가 끼어드는 **한 순간**에서 왔다. 그 한 걸음을 원자적으로 만들고 나면, 나머지는 수식 몇 줄이다. 그래서 "어떤 알고리즘을 쓸까"보다 "이 판정이 한 번의 원자적 연산으로 표현되는가"를 먼저 물어야 한다. GCRA가 아름다운 이유도 정확도가 아니라, **판정이 한 개의 수에 대한 한 번의 갱신**이기 때문이다.

- **원자성을 잃은 제한기는 시끄럽게 실패하지 않는다.** 락이 없으면 오류가 나고, 캐시가 틀리면 값이 이상해 보인다. 반면 카운터의 lost update는 **아무 일도 일어나지 않은 것처럼** 보인다. 10건 제한에 11건이 지나가고, 부하가 높을수록 더 많이 지나간다. 이 실패를 감지하려면 "제한에 걸린 비율"과 "통과한 비율"을 함께 봐야 하고, 그것도 정상 트래픽 변동과 구분해야 한다. 조용한 실패는 지표로만 보인다.

- **버스트 허용과 평균 처리율은 같은 다이얼이 아니다.** 처음에는 "초당 10건"이면 충분하다고 생각했다. 그런데 실제 사용자는 1분에 600건을 **한 번에 500건, 그다음 100건**으로 보낸다. 같은 평균인데 앞의 사용자는 거절되고 뒤의 사용자는 통과한다. `b`와 `r`을 분리하면 두 사용자를 모두 담을 수 있다. 정책을 쓸 때 "평균이 얼마인가"만 묻고 "몰아서 보내도 되는가"를 묻지 않으면, 사용자에게는 **설명할 수 없는 거절**이 된다.

- **창을 고정하는 순간 경계가 생기고, 경계는 반드시 샌다.** 고정 창의 2배 스파이크는 구현 실수가 아니라 "구간을 고정한다"는 정의의 필연적 결과다. 경계를 없애려면 창을 움직이거나(로그, 카운터) 시간을 연속으로 다뤄야 한다(토큰 버킷). 이 사실을 알고 나면 "왜 분당 1000건인데 2초에 1000건이 지나갔나"라는 질문이 버그가 아니라 **설계의 성질**로 보인다. 그리고 그 성질을 감당할 수 있는지가 알고리즘 선택의 기준이 된다.

- **fail-open은 보호를 포기하는 것이 아니라, 다른 보호로 갈아타는 것이다.** "Redis가 죽으면 통과시킨다"는 결정은 가용성을 지키지만, 동시에 **제한기를 죽이는 것이 곧 우회**가 된다. 반대로 무조건 거절하면 제한기가 모든 요청의 의존성이 된다. 답은 그 사이에 있었다. 로컬 버킷으로 낮은 상한을 유지하면, 장애 시에도 "느슨하지만 존재하는" 보호가 남는다. 정책을 정할 때 "장애 시 허용할 속도"를 **숫자로** 답할 수 있어야 한다. "무제한"도 "0"도 답이 아니다.

- **제한은 사용자에게 설명되어야 한다.** 429를 받은 클라이언트가 언제 다시 보내야 하는지 모르면, 그 클라이언트는 즉시 재시도하고 제한은 더 세게 걸린다. 결국 "왜 느려졌지"라는 문의로 돌아온다. 헤더 몇 개(`Retry-After`, 남은 양, 회복 시각)를 붙이는 일은 부가 기능이 아니라 **알고리즘의 출력**이다. 제한기를 설계할 때 응답 형식을 함께 정하지 않으면, 그 제한은 절반만 구현된 것이다.

## 6. 실무 관점 및 트레이드오프 (Trade-offs & Best Practices)

### 6.1 Redis Lua로 토큰 버킷 구현하기

시계를 스크립트 안에서 읽고, 판정과 갱신을 한 번에 한다. `capacity`, `rate`는 0보다 커야 한다.

```lua
-- KEYS[1] = rl:{scope}:{id}
-- ARGV[1] = capacity, ARGV[2] = refill per second, ARGV[3] = cost
local cap  = tonumber(ARGV[1])
local rate = tonumber(ARGV[2])
local cost = tonumber(ARGV[3])

-- 한 시계만 쓴다. 앱 서버의 now를 넘기지 않는다.
local t = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

local s = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(s[1])
local ts     = tonumber(s[2])
if tokens == nil then
  tokens = cap
  ts = now
end

local delta = now - ts
if delta < 0 then delta = 0 end          -- 시계가 뒤로 갔을 때
tokens = math.min(cap, tokens + delta * rate / 1000)

local allowed = 0
local retry_after = 0
if tokens >= cost then
  tokens = tokens - cost
  allowed = 1
else
  retry_after = math.ceil((cost - tokens) / rate)
end

redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
-- 완전 충전 시간 + 여유. 그 뒤에는 초기 상태와 같으므로 버려도 된다.
redis.call('PEXPIRE', KEYS[1], math.ceil(cap / rate * 1000) + 1000)

return { allowed, math.floor(tokens), retry_after }
```

`SCRIPT LOAD`로 한 번 올리고 `EVALSHA`로 부르는 것이 기본이다. `NOSCRIPT`가 오면 `EVAL`로 한 번 더 시도하면 된다. 다중 키를 쓰는 스크립트는 Redis Cluster에서 같은 슬롯에 있어야 하므로, 해시 태그(`{user:123}`)로 슬롯을 맞춘다.

> [!WARNING]
> 스크립트 안에서 **절대 하지 말 것**: 현재 시각을 인자로 받기, `KEYS`에 동적 키 이름 넣기(클러스터에서 슬롯 불일치), 오래 걸리는 루프(Redis는 단일 스레드이므로 스크립트 하나가 전체를 세운다). 스크립트는 짧고 결정적이어야 한다.

### 6.2 Spring Boot에서의 구성

```java
public record RateLimitDecision(boolean allowed, long remaining, long retryAfterSeconds) {}

@Component
public class RedisRateLimiter {

    private final StringRedisTemplate redis;
    private final DefaultRedisScript<List> script;
    private final LocalRateLimiter fallback;   // 인스턴스별 낮은 상한

    public RateLimitDecision tryAcquire(String key, int capacity, int refillPerSecond, int cost) {
        try {
            List<?> r = redis.execute(script, List.of(key),
                    String.valueOf(capacity),
                    String.valueOf(refillPerSecond),
                    String.valueOf(cost));
            return new RateLimitDecision(
                    ((Long) r.get(0)) == 1L,
                    (Long) r.get(1),
                    (Long) r.get(2));
        } catch (RedisConnectionFailureException | QueryTimeoutException e) {
            // fail-open + 로컬 상한. 무제한 통과가 아니다.
            return fallback.tryAcquire(key, cost);
        }
    }
}
```

판정은 필터나 인터셉터에서 하고, 거절은 예외로 던져 한 곳에서 응답을 만든다.

```java
@Component
@RequiredArgsConstructor
public class RateLimitFilter extends OncePerRequestFilter {

    private final RedisRateLimiter limiter;
    private final RateLimitPolicy policy;   // 라우트별 한도, 키 추출 규칙

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                    FilterChain chain) throws IOException, ServletException {
        RateLimitRule rule = policy.resolve(req);
        if (rule == null) {                       // 제한 대상이 아닌 경로
            chain.doFilter(req, res);
            return;
        }
        RateLimitDecision d = limiter.tryAcquire(
                rule.key(), rule.capacity(), rule.refillPerSecond(), rule.cost());

        res.setHeader("RateLimit-Limit", String.valueOf(rule.capacity()));
        res.setHeader("RateLimit-Remaining", String.valueOf(Math.max(0, d.remaining())));
        if (d.allowed()) {
            chain.doFilter(req, res);
        } else {
            res.setHeader("RateLimit-Reset", String.valueOf(d.retryAfterSeconds()));
            res.setHeader("Retry-After", String.valueOf(d.retryAfterSeconds()));
            res.setStatus(429);
            res.setContentType("application/json");
            res.getWriter().write("{\"error\":\"rate_limited\",\"retry_after\":"
                    + d.retryAfterSeconds() + "}");
        }
    }
}
```

라이브러리를 쓰는 편이 나으면 Bucket4j가 표준 선택이다. 로컬 구현은 `Bucket.builder().addLimit(...)`으로 몇 줄이고, Redis 연동 모듈은 Lua 기반의 분산 버킷을 제공한다. 다만 메이저 버전에 따라 아티팩트 이름과 API(`getProxy` / `builder().build`)가 바뀌므로, 쓰려는 버전의 문서를 먼저 확인한다.

```java
// 로컬: 초당 20개 보충, 최대 50개까지 몰아서 허용
Bucket bucket = Bucket.builder()
        .addLimit(l -> l.capacity(50).refillGreedy(20, Duration.ofSeconds(1)))
        .build();

if (!bucket.tryConsume(1)) {
    throw new TooManyRequestsException(1);
}
```

### 6.3 헤더 규약 정하기

```text
성공 응답에도 남은 양을 실어 보낸다. 클라이언트가 스스로 속도를 조절할 수 있어야 한다.
  200 / 201: RateLimit-Limit, RateLimit-Remaining
  429      : 위 + RateLimit-Reset, Retry-After

- Reset 은 "회복까지 남은 초"로 통일한다. 절대 시각은 클라이언트 시계에 의존한다.
- Retry-After 는 창이 아니라 "다음 토큰까지"를 가리킨다. 창 기반이면 창 끝이 아니라
  실제로 통과 가능한 시점을 계산해 넣는다. 모두를 창 끝으로 몰면 재시도가 몰린다.
- 여러 정책이 걸리면 가장 빡빡한 것의 값을 준다.
```

> [!NOTE]
> `Retry-After`에 지터를 넣고 싶어도 서버는 클라이언트별로 다른 값을 주기 어렵다. 대신 클라이언트가 백오프에 지터를 더하는 것이 표준이고, 서버는 **정확한 최소 대기 시간**만 제공하면 된다. 문서에 "주어진 값을 그대로 기다리되, 동시에 재시도하지 않도록 무작위 지연을 더하라"고 적어 두는 것이 실무에서 효과가 크다.

### 6.4 키 설계와 프록시 경계

- **IP를 쓸 때**: 리버스 프록시 뒤에서는 `$remote_addr`이 프록시 주소다. Nginx의 `$binary_remote_addr`(4바이트/16바이트)를 쓰고, 앞단이 신뢰할 수 있는 프록시라면 `real_ip` 모듈로 실제 주소를 복원한다. 애플리케이션에서 `X-Forwarded-For`의 첫 값을 그대로 믿으면 헤더 위조로 무제한 우회가 가능하다. **신뢰 경계를 코드에 명시**해야 한다.
- **사용자 ID를 쓸 때**: 인증 이후에만 가능하므로, 로그인·토큰 발급 엔드포인트는 IP나 자격 증명 단위로 따로 막는다.
- **테넌트를 쓸 때**: 조직 전체 한도와 사용자별 한도를 함께 둔다. 그래야 한 사용자가 조직 몫을 다 먹는 일이 줄어든다.
- **비용 가중치**: 같은 라우트라도 파라미터에 따라 비용이 다르면(예: `size` 파라미터) 비용을 계산해 넘긴다. `limit`을 낮추는 것보다 비용을 정확히 매기는 편이 사용자에게 공정하다.

### 6.5 게이트웨이 설정

```nginx
# Nginx: leaky bucket. rate 는 평균, burst 는 큐 길이
limit_req_zone $binary_remote_addr zone=api:10m rate=20r/s;

server {
    location /api/ {
        limit_req zone=api burst=40 nodelay;
        limit_req_status 429;         # 기본값은 503 이다
        # limit_req 는 Retry-After 를 만들지 않는다. 필요하면 별도 처리.
    }
}
```

Nginx의 상태는 키당 64바이트(32비트) 또는 128바이트(64비트)이고, 1MB 존에 약 1만 6천(또는 8천) 개가 들어간다. 존이 차면 **가장 오래 안 쓴 상태가 밀려나므로**, 키가 많은 환경에서는 제한이 조용히 느슨해진다. 존 크기는 예상 활성 키 수의 몇 배로 잡는다.

Envoy는 두 층을 제공한다. 로컬 rate limit 필터는 **프로세스 단위** 토큰 버킷이고, 전역 제한은 gRPC rate limit 서비스(참조 구현이 Redis 백엔드를 쓴다)에 위임한다. 문서가 권하는 구성은 두 단계다 — 로컬 버킷으로 큰 버스트를 흡수해 전역 서비스의 부하를 줄이고, 전역 서비스가 정밀한 판정을 한다.

### 6.6 점검 순서

처리율 제한을 설계하거나, 이미 있는 제한이 이상하게 동작할 때 확인할 순서다.

1. **무엇을 막으려는 것인가.** 남용, 비용, 공정성, 연쇄 장애 중 어느 것인가. 답에 따라 키와 위치가 달라진다.
2. **키는 무엇이고, 그 키를 볼 수 있는 가장 바깥 지점은 어디인가.** 인증 전이면 IP, 이후면 사용자·테넌트.
3. **속도와 동시성을 모두 다뤘는가.** 오래 걸리는 요청은 rate limit으로 막히지 않는다. 동시성 제한이 따로 필요하다.
4. **버스트 정책이 명시되어 있는가.** `b`(또는 burst)가 얼마인지, 그것이 제품적으로 설명 가능한지.
5. **판정이 원자적인가.** 읽기-수정-쓰기가 한 명령이나 한 스크립트 안에 있는가. 아니면 lost update를 전제해야 한다.
6. **시계는 한 곳인가.** 서버 시각을 각자 쓰는가, 저장소의 시각을 쓰는가.
7. **TTL과 메모리 상한이 있는가.** 키가 무한히 쌓이지 않는가, eviction 정책이 제한을 느슨하게 만들지 않는가.
8. **제한기가 느려지거나 죽으면 어떻게 되는가.** 타임아웃 값과 fail 정책이 코드에 있는가. "장애 시 허용 속도"를 숫자로 답할 수 있는가.
9. **거절의 응답이 계약을 지키는가.** 429인가, `Retry-After`가 있는가, 남은 양을 알려주는가.
10. **다중 인스턴스에서 한도가 곱해지지 않는가.** 로컬 버킷만 있으면 인스턴스 수만큼 늘어난다. 의도한 것인지 확인한다.

```text
# 처리율 제한 점검 체크리스트
1. 목적            : 남용 / 비용 / 공정성 / 연쇄 장애
2. 키와 위치       : ip, user, api key, tenant / 가장 바깥 지점
3. 두 축           : rate (속도) + concurrency (동시성)
4. 버스트          : b 또는 burst 값, 허용 근거
5. 원자성          : INCR / Lua / GCRA / 로컬 락
6. 시계            : 한 곳(TIME), 음수 delta 클램프
7. 메모리          : TTL = 완전 충전 시간 이상, eviction 정책
8. 실패 정책       : 타임아웃 값, fail-open + 로컬 상한 / fail-close
9. 응답            : 429, Retry-After, RateLimit-*
10. 다중 인스턴스  : 한도가 인스턴스 수만큼 곱해지지 않는가
```

## 7. 참고 자료 (References)

- RFC 6585, *Additional HTTP Status Codes*, Section 4 (429 Too Many Requests) - 상태 코드의 정의와 `Retry-After` 사용
- RFC 9110, *HTTP Semantics*, Section 10.2.3 (Retry-After, delay-seconds) - 재시도 시간 표기 규칙
- IETF HTTPAPI Working Group, *RateLimit header fields for HTTP* (draft-ietf-httpapi-ratelimit-headers) - `RateLimit`, `RateLimit-Policy` 구조화 필드, 쿼터 단위(requests, content-bytes, concurrent-requests), 그리고 배포 중인 `X-RateLimit-*` 헤더의 의미 불일치 정리
- Redis Documentation, *INCR*, *EXPIRE*, *PEXPIRE* - 원자적 카운터와 만료
- Redis Documentation, *Scripting with Lua* (EVAL, EVALSHA, SCRIPT LOAD, NOSCRIPT) - 스크립트의 원자성과 캐시
- Redis Documentation, *Redis Functions* (FUNCTION LOAD, FCALL) - 서버에 등록하는 스크립트 라이브러리
- Redis Documentation, *Key eviction* - maxmemory 정책이 카운터 키에 미치는 영향
- Redis Documentation, *TIME* - 서버 시각을 판정 기준으로 쓰는 이유
- Redis Blog, "redis-cell: a Rate Limiting Redis Module" - GCRA 기반 단일 명령 제한기와 그 동기
- redis-cell README (brandur/redis-cell) - `CL.THROTTLE` 인자와 응답 다섯 값, 모듈 유지보수 상태
- Nginx Documentation, *ngx_http_limit_req_module* - leaky bucket, `rate`/`burst`/`nodelay`/`delay`, 상태 크기(키당 64/128바이트), 존 고갈 시 LRU 제거, `limit_req_status` 기본값 503
- Envoy Documentation, *HTTP local rate limit filter* - 프로세스 단위 토큰 버킷, 429와 `x-envoy-ratelimited`
- Envoy Documentation, *Global rate limiting* - gRPC rate limit 서비스, Redis 백엔드 참조 구현, 로컬 + 전역 2단 구성
- Stripe Documentation, *Rate limits* - 계정 단위 전역 한도와 엔드포인트별 한도, 동시성 한도(concurrency)의 분리, 429와 `Stripe-Rate-Limited-Reason`, 지수 백오프 + 지터, 클라이언트 측 토큰 버킷 권장
- Bucket4j Documentation - Java 토큰 버킷, 분산 버킷(Redis/Lettuce/Jedis 연동), 버전별 API 차이
- J. Turner, "New Directions in Communications (or Which Way to the Information Age?)", IEEE Communications Magazine, 1986 - token bucket과 leaky bucket의 통신 네트워크 기원
- ITU-T Recommendation I.371, *Traffic control and congestion control in B-ISDN* - GCRA(Generic Cell Rate Algorithm)의 정의
- B. Leach, "Service Limits", brandur.org (2016) - API 서비스에서의 제한 설계와 GCRA 실무 적용
- Figma Engineering, "An alternative approach to rate limiting" (2017) - Redis 기반 슬라이딩 윈도 카운터의 실무 구현과 근사 오차 논의
- Cloudflare Blog, "How we built rate limiting capable of scaling to millions of domains" (2017) - 대규모 분산 환경에서의 근사 카운팅과 정확도 트레이드오프
- Google SRE Book, *Handling Overload* 및 *Addressing Cascading Failures* - 과부하 시 클라이언트 측 스로틀링, 재시도 예산, 연쇄 장애 방지
- M. Kleppmann, *Designing Data-Intensive Applications* (O'Reilly, 2017) - 8장 분산 시스템의 시계와 시간(clock skew가 창 계산에 미치는 영향)
- G. Hohpe, B. Woolf, *Enterprise Integration Patterns* (Addison-Wesley, 2003) - Throttler, Rate Limiter 패턴의 어휘
