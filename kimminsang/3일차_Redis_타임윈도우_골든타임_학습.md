## 3일차_Redis 타임윈도우 아키텍처 학습

### 260226 학습 내용 정리
- 작성자: C104 김민상
- 학습 내용: Redis의 TTL 만료 이벤트를 활용한 타임 윈도우 트리거 아키텍처의 개념과 구현 방법을 학습.

---

### 1. 왜 DB 스케줄러가 아닌 Redis인가? (도입 배경)

"급여 입금 후 정확히 180분 뒤에 강제 이체를 실행한다"는 요구사항을 구현할 때, 가장 먼저 떠오르는 방법은 `@Scheduled` + DB 기반 타이머이지만, 이는 치명적인 단점을 가짐.

#### @Scheduled 방식의 문제점
```
[매 1분마다 DB 풀스캔 실행]
  → "SELECT * FROM golden_time WHERE status = 'ACTIVE' AND created_at < NOW() - 180분"

문제 1: 타이머 정확도
  - 폴링 주기가 1분이면 최대 1분의 오차 발생.
  - 사용자가 딱 180분에 강제 이체가 일어나길 기대하지만, 실제로는 최대 181분까지 늦어질 수 있음.

문제 2: 서버 부하
  - 사용자가 1만 명이라면 매 1분마다 1만 건의 row를 DB가 스캔해야 함.
  - 서비스 규모가 커질수록 DB 부하가 선형적으로 증가.

문제 3: 다중 서버 환경
  - 서버 인스턴스가 2대 이상일 경우, 두 서버 모두 같은 row를 동시에 발견하여
    강제 이체가 2번 실행되는 중복 이체 사고 발생 가능.
    (분산 락 도입 없이는 해결 불가)
```

#### Redis TTL 방식으로 해결
```
[Redis Key 등록: golden_time:user123, TTL=10800초(180분)]

  → 180분이 정확히 지나는 순간, Redis가 자체적으로 키를 삭제함.
  → 삭제되는 이 순간을 "이벤트"로 발행 → Spring Boot가 수신 → 즉시 비즈니스 로직 실행.

해결 1: 정확도 → 초(second) 단위의 정밀한 만료 처리 가능.
해결 2: 부하 → 이벤트 기반(Event-Driven)이므로 폴링 없음. CPU/DB 부하 Zero.
해결 3: 중복 → Redis는 하나의 키가 한 번만 만료 이벤트를 발행하므로 중복 실행 원천 차단.
```

| 비교 항목 | DB 스케줄러 (`@Scheduled`) | **Redis TTL 만료 이벤트** |
|---|---|---|
| 정확도 | 폴링 주기에 종속 (최대 수분 오차) | 초 단위 정밀 만료 처리 |
| 서버 부하 | 주기적으로 전체 DB 스캔 | 이벤트 기반, 폴링 없음 |
| 다중 서버 | 중복 실행 위험 (분산 락 필요) | 단일 Redis로 중앙 관리 |
| 코드 복잡도 | 상태 컬럼 관리, 락 처리 등 복잡 | TTL 설정 한 줄로 해결 |

---

### 2. Redis Keyspace Notification 동작 원리

Redis에는 `Keyspace Notification`이라는 Pub/Sub 기반의 이벤트 시스템이 내장되어 있음.
이 기능을 활성화하면 Redis는 다음과 같은 채널로 이벤트를 발행함.

#### 이벤트 채널 구조
```
Redis Channel 종류:
  - __keyspace@{db}__:{key}  → 특정 키에서 어떤 이벤트가 발생했는가
  - __keyevent@{db}__:{event} → 특정 이벤트가 어떤 키에서 발생했는가

우리가 사용할 채널:
  - "__keyevent@0__:expired"
    → DB 0번에서 TTL로 만료(expired)된 모든 키의 이름이 이 채널로 발행됨.
    → Spring Boot는 이 채널을 구독(Subscribe)하여 만료된 키 이름을 수신.
```

#### Keyspace Notification 활성화 설정 (redis.conf)
```
# 기본값(""=비활성화)에서 이벤트 알림 모드를 설정해야 함.
notify-keyspace-events KEA

# 각 옵션의 의미:
# K: Keyspace events (키스페이스 이벤트 발행)
# E: Keyevent events (키이벤트 이벤트 발행)
# A: 모든 이벤트의 별칭 (g$lzxedt 전체 포함)
#    → 만료(expired), 삭제(del), 추가(set) 등 모든 이벤트 포함
```

#### 전체 골든타임 흐름 (이성의 봉인 아키텍처)
```
[1단계] 급여 입금 감지 (SMS 파싱 / Webhook)
      |
      v
[2단계] Spring Boot → Redis에 TTL 키 등록
        Key:   "golden_time:{userId}"
        Value: 저축 설정 금액 (예: "500000")
        TTL:   10,800초 (정확히 180분)
      |
      | (시간 경과...)
      |
      v
[3단계] Redis: 키 TTL 만료 → "__keyevent@0__:expired" 채널에 키 이름 발행
      |
      v
[4단계] Spring Boot MessageListener: 만료 이벤트 수신
        → 키 이름에서 userId 파싱 ("golden_time:user123" → "user123")
      |
      v
[5단계] Kafka: "auto-transfer-topic"으로 AutoTransferEvent 발행
      |
      v
[6단계] Kafka Consumer: 2PC(1일차) 기반으로 메인 계좌 → 가상 금고(Vault) 안전 이체
      |
      v
[7단계] 사용자에게 WebSocket or Push 알림: "이성이 봉인되었습니다. 180분이 종료되었습니다."
```

---

### 3. 실제 테스트 환경 구축

#### 개발 환경
- **Framework**: Spring Boot 3.x (Java 17)
- **캐시**: Redis (Docker, notify-keyspace-events: KEA)
- **메시징**: Apache Kafka (2일차 환경 재사용)
- **의존성**: `spring-boot-starter-data-redis`, `spring-kafka`, `lombok`

---

#### 🛠️ 구현 순서 및 기술적 상세

**1) Docker Compose 환경 구성 (docker-compose.yml)**

Redis와 Kafka를 함께 구성. Redis는 Keyspace 알림을 활성화한 상태로 실행.

```yaml
version: '3.8'
services:
  redis:
    image: redis:7-alpine
    container_name: redis
    ports:
      - "6379:6379"
    # command로 redis.conf 옵션을 직접 주입하여 Keyspace 알림 활성화
    command: redis-server --notify-keyspace-events KEA
  
  kafka:
    image: bitnami/kafka:latest
    container_name: kafka
    ports:
      - "9092:9092"
    environment:
      - KAFKA_CFG_NODE_ID=1
      - KAFKA_CFG_PROCESS_ROLES=controller,broker
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093
      - KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=1@kafka:9093
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092
      - KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE=true
```

```bash
docker-compose up -d
```

---

**2) Spring Boot 의존성 추가 (build.gradle)**

```groovy
dependencies {
    // Redis: 인메모리 데이터 저장소 및 TTL 이벤트 처리
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    // Kafka: 비동기 이벤트 파이프라인 (2일차 내용 재사용)
    implementation 'org.springframework.kafka:spring-kafka'
    
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}
```

---

**3) 애플리케이션 전체 설정 (application.yml)**

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      # lettuce는 Spring Boot 기본 Redis 클라이언트 (Jedis보다 비동기 성능 우수)
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
    consumer:
      group-id: transfer-group
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "*"

# 골든타임 설정 (변경이 용이하도록 yml로 분리)
golden-time:
  duration-seconds: 10800  # 실제 운영: 180분 = 10800초. 테스트 시 3초로 변경 가능.
```

---

**4) 이벤트 DTO 설계 (AutoTransferEvent.java)**

Kafka로 전달할 이체 이벤트 객체. 직렬화가 가능하도록 설계.

```java
// AutoTransferEvent.java
@Getter
@NoArgsConstructor
@AllArgsConstructor
public class AutoTransferEvent {
    private String userId;       // 이체 대상 사용자 ID
    private Long amount;         // 이체할 금액 (Redis value에서 파싱)
    private LocalDateTime triggeredAt; // 이벤트가 트리거된 정확한 시각 (감사 로그용)
}
```

---

**5) Redis 설정 및 Keyspace 이벤트 리스너 등록 (RedisConfig.java)**

TTL 만료 이벤트를 수신하려면 `RedisMessageListenerContainer`를 Bean으로 등록해야 함.
이 컨테이너가 Redis의 `__keyevent@0__:expired` 채널을 구독하는 리스너를 관리함.

```java
// RedisConfig.java
@Configuration
public class RedisConfig {

    /**
     * RedisMessageListenerContainer:
     * Redis Pub/Sub 메시지를 수신하는 컨테이너.
     * 별도의 Thread에서 동작하므로 메인 애플리케이션 스레드를 블로킹하지 않음.
     */
    @Bean
    public RedisMessageListenerContainer redisMessageListenerContainer(
            RedisConnectionFactory connectionFactory,
            GoldenTimeExpiredListener goldenTimeListener) {

        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(connectionFactory);

        // "__keyevent@0__:expired" 채널 구독
        // → Redis DB 0번에서 TTL이 만료된 '모든' 키의 이름이 이 채널로 발행됨.
        // → PatternTopic을 사용하면 와일드카드(*) 패턴 구독도 가능.
        container.addMessageListener(goldenTimeListener,
                new ChannelTopic("__keyevent@0__:expired"));

        return container;
    }

    // Redis에 저장하는 Value를 JSON으로 지정하기 위한 Template 커스텀
    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }
}
```

---

**6) 만료 이벤트 리스너 구현 (GoldenTimeExpiredListener.java)**

Redis에서 키가 만료되는 순간 `onMessage()`가 자동으로 호출됨.
모든 키의 만료 이벤트가 들어오므로, 골든타임 키인지 **반드시 필터링** 해야 함.

```java
// GoldenTimeExpiredListener.java
@Slf4j
@Component
@RequiredArgsConstructor
public class GoldenTimeExpiredListener implements MessageListener {

    private final KafkaTemplate<String, Object> kafkaTemplate;
    private final StringRedisTemplate redisTemplate; // 만료 전 저장한 금액을 읽기 위해

    // Redis 키 네이밍 컨벤션 (prefix 방식으로 용도 식별)
    private static final String GOLDEN_TIME_PREFIX = "golden_time:";
    private static final String TRANSFER_TOPIC = "auto-transfer-topic";

    @Override
    public void onMessage(Message message, byte[] pattern) {
        // message.toString()이 만료된 키의 이름 (예: "golden_time:user123")
        String expiredKey = message.toString();
        log.info("Redis 만료 이벤트 수신 → Key: {}", expiredKey);

        // [핵심] 골든타임 키인지 아닌지 필터링
        // Redis에는 세션, 캐시 등 다른 TTL 키들도 존재하므로 반드시 체크해야 함.
        if (!expiredKey.startsWith(GOLDEN_TIME_PREFIX)) {
            return; // 골든타임 키가 아니면 무시
        }

        // prefix를 제거하여 순수 userId만 추출
        // "golden_time:user123" → "user123"
        String userId = expiredKey.substring(GOLDEN_TIME_PREFIX.length());

        // 만료되기 전에 별도 키에 저장해둔 이체 금액 조회
        // (TTL 키 자체는 이미 삭제되었으므로, 금액 정보는 별도 키로 관리)
        String savedAmountStr = redisTemplate.opsForValue().get("golden_time_amount:" + userId);
        if (savedAmountStr == null) {
            log.error("[오류] userId: {}의 이체 금액 정보를 찾을 수 없습니다.", userId);
            return;
        }
        Long amount = Long.parseLong(savedAmountStr);

        log.info("🔔 User [{}]의 골든타임 180분이 종료. {}원 강제 이체 시작.", userId, amount);

        // Kafka로 강제 이체 이벤트 비동기 발행 (2일차 Producer 패턴 재사용)
        // → 동기 처리 대신 Kafka를 통해 발행하는 이유:
        //   리스너 스레드가 직접 이체 로직을 수행하면 블로킹되어 다른 이벤트 처리 지연 발생.
        AutoTransferEvent event = new AutoTransferEvent(userId, amount, LocalDateTime.now());
        kafkaTemplate.send(TRANSFER_TOPIC, userId, event);
        log.info("✅ Kafka 이벤트 발행 완료. 토픽: {}", TRANSFER_TOPIC);
    }
}
```

---

**7) 골든타임 시작/조회 서비스 (GoldenTimeService.java)**

급여 입금이 감지될 때 호출되어 Redis에 TTL 키를 등록하는 핵심 서비스.

```java
// GoldenTimeService.java
@Slf4j
@Service
@RequiredArgsConstructor
public class GoldenTimeService {

    private final StringRedisTemplate redisTemplate;

    @Value("${golden-time.duration-seconds}")
    private long goldenTimeDurationSeconds; // yml에서 주입 (180분 = 10800초)

    private static final String GOLDEN_TIME_PREFIX = "golden_time:";
    private static final String AMOUNT_PREFIX = "golden_time_amount:";

    /**
     * 급여 입금 감지 시 호출하는 메서드.
     * Redis에 TTL이 있는 골든타임 키와, 영속적인 금액 키를 함께 등록.
     *
     * @param userId       대상 사용자 ID
     * @param savingAmount 강제 이체할 저축 금액
     */
    public void startGoldenTime(String userId, Long savingAmount) {
        String goldenTimeKey = GOLDEN_TIME_PREFIX + userId;
        String amountKey = AMOUNT_PREFIX + userId;

        // 이미 골든타임이 진행 중이면 중복 시작 방지
        Boolean isAlreadyActive = redisTemplate.hasKey(goldenTimeKey);
        if (Boolean.TRUE.equals(isAlreadyActive)) {
            log.warn("User [{}]는 이미 골든타임이 진행 중입니다.", userId);
            throw new IllegalStateException("이미 골든타임이 진행 중입니다.");
        }

        // 1. TTL이 있는 트리거 키 등록 (이 키가 만료될 때 이벤트 발생)
        //    Value는 단순 상태 표시 ("ACTIVE")
        redisTemplate.opsForValue().set(goldenTimeKey, "ACTIVE",
                goldenTimeDurationSeconds, TimeUnit.SECONDS);

        // 2. 이체 금액은 TTL 없이 별도 키로 영속적으로 저장
        //    (골든타임 키가 만료되면 만료 시점에 금액을 읽어야 하므로 TTL 없이 저장)
        redisTemplate.opsForValue().set(amountKey, String.valueOf(savingAmount));

        log.info("✅ User [{}] 골든타임 시작! {}원, {}초 뒤 자동 이체 예약됨.",
                userId, savingAmount, goldenTimeDurationSeconds);
    }

    /**
     * 남은 골든타임 조회 (프론트엔드 카운트다운 D-day 표시용)
     *
     * @return 남은 시간(초). TTL 키가 없으면 -1 반환.
     */
    public Long getRemainingSeconds(String userId) {
        Long remaining = redisTemplate.getExpire(GOLDEN_TIME_PREFIX + userId, TimeUnit.SECONDS);
        // getExpire()는 키가 없으면 -2, TTL이 없으면 -1 반환
        return (remaining == null || remaining < 0) ? -1L : remaining;
    }

    /**
     * 사용자가 강제로 골든타임 해제를 시도할 때 (5단계 퀴즈 통과 후 호출)
     */
    public void cancelGoldenTime(String userId) {
        redisTemplate.delete(GOLDEN_TIME_PREFIX + userId);
        redisTemplate.delete(AMOUNT_PREFIX + userId);
        log.info("User [{}] 골든타임을 강제 해제했습니다.", userId);
    }
}
```

---

**8) 골든타임 API 컨트롤러 (GoldenTimeController.java)**

외부(급여 입금 Webhook 또는 SMS 파싱 서버)에서 골든타임 시작을 트리거하는 엔드포인트.

```java
// GoldenTimeController.java
@RestController
@RequestMapping("/api/golden-time")
@RequiredArgsConstructor
public class GoldenTimeController {

    private final GoldenTimeService goldenTimeService;

    /**
     * 급여 입금 감지 시 외부 Webhook이 호출하는 API
     * POST /api/golden-time/start
     */
    @PostMapping("/start")
    public ResponseEntity<String> startGoldenTime(
            @RequestParam String userId,
            @RequestParam Long savingAmount) {
        goldenTimeService.startGoldenTime(userId, savingAmount);
        return ResponseEntity.ok("골든타임이 시작되었습니다. " + savingAmount + "원을 180분 후 가상 금고로 이체합니다.");
    }

    /**
     * 프론트엔드에서 카운트다운 타이머를 표시하기 위한 남은 시간 조회 API
     * GET /api/golden-time/remaining?userId={userId}
     */
    @GetMapping("/remaining")
    public ResponseEntity<String> getRemainingTime(@RequestParam String userId) {
        Long remaining = goldenTimeService.getRemainingSeconds(userId);
        if (remaining == -1L) {
            return ResponseEntity.ok("진행 중인 골든타임이 없습니다.");
        }
        long minutes = remaining / 60;
        long seconds = remaining % 60;
        return ResponseEntity.ok("남은 골든타임: " + minutes + "분 " + seconds + "초");
    }
}
```

---

**9) 강제 이체 카프카 컨슈머 (AutoTransferConsumer.java)**

2일차에 학습한 Kafka Consumer 패턴에 1일차의 2PC 트랜잭션 안정성을 결합.

```java
// AutoTransferConsumer.java
@Slf4j
@Service
@RequiredArgsConstructor
public class AutoTransferConsumer {

    private final StringRedisTemplate redisTemplate;
    // 실제 이체 서비스는 1일차 PaymentCoordinator 로직을 재사용
    // private final PaymentCoordinator paymentCoordinator;

    @KafkaListener(topics = "auto-transfer-topic", groupId = "transfer-group")
    public void executeAutoTransfer(AutoTransferEvent event) {
        log.info("💸 [강제 이체 실행] userId: {}, amount: {}원, triggeredAt: {}",
                event.getUserId(), event.getAmount(), event.getTriggeredAt());

        try {
            // 실제 이체 로직 (1일차 2PC 또는 외부 금융 API 호출)
            // paymentCoordinator.processPayment(accountId, vaultId, event.getAmount());

            // 이체 성공 후 금액 정보 키 삭제 (더 이상 필요 없는 데이터 정리)
            redisTemplate.delete("golden_time_amount:" + event.getUserId());

            log.info("✅ 가상 금고 이체 완료. userId: {}. 이성이 봉인되었습니다.", event.getUserId());
        } catch (Exception e) {
            log.error("❌ 이체 실패. userId: {}, error: {}", event.getUserId(), e.getMessage());
            // 실패 시 Dead Letter Queue 또는 재시도 큐로 전송 (2일차 DLQ 패턴 재사용)
        }
    }
}
```

---

**10) 통합 테스트 - TTL 만료 → 이벤트 수신 → Kafka 발행 전 과정 검증**

`goldenTimeDurationSeconds`를 3초로 설정하여 전체 파이프라인을 빠르게 검증.

```java
// GoldenTimeIntegrationTest.java
@SpringBootTest
@TestPropertySource(properties = "golden-time.duration-seconds=3") // 테스트 시 3초로 단축
class GoldenTimeIntegrationTest {

    @Autowired
    private GoldenTimeService goldenTimeService;

    @Autowired
    private StringRedisTemplate redisTemplate;

    @MockBean // Kafka는 Mock으로 대체하여 실제 Kafka 없이도 테스트 가능
    private KafkaTemplate<String, Object> kafkaTemplate;

    @Test
    @DisplayName("골든타임 시작 → 3초 후 TTL 만료 → 이벤트 리스너가 Kafka 이벤트 발행하는지 검증")
    void testGoldenTimePipeline() throws InterruptedException {
        String userId = "test_user_001";
        Long amount = 500_000L;

        // given: 골든타임 시작 (3초 TTL)
        goldenTimeService.startGoldenTime(userId, amount);
        assertThat(redisTemplate.hasKey("golden_time:" + userId)).isTrue();
        assertThat(goldenTimeService.getRemainingSeconds(userId)).isGreaterThan(0L);

        // when: 4초 대기 (TTL 3초 + 오차 1초)
        Thread.sleep(4000L);

        // then1: 골든타임 TTL 키가 정상 만료되어 삭제되었는지 확인
        assertThat(redisTemplate.hasKey("golden_time:" + userId)).isFalse();
        assertThat(goldenTimeService.getRemainingSeconds(userId)).isEqualTo(-1L);

        // then2: Kafka에 이벤트가 1번 발행되었는지 확인
        // (GoldenTimeExpiredListener가 정상적으로 호출되었다면 kafkaTemplate.send()가 1회 실행됨)
        verify(kafkaTemplate, times(1))
                .send(eq("auto-transfer-topic"), eq(userId), any(AutoTransferEvent.class));

        System.out.println("✅ 전체 골든타임 파이프라인 검증 완료: TTL 만료 → 이벤트 → Kafka 발행 정상 동작.");
    }

    @Test
    @DisplayName("이미 골든타임 진행 중일 때 중복 시작 시 예외 발생 검증")
    void testGoldenTime_DuplicateStart_ThrowsException() {
        String userId = "test_user_002";

        // given
        goldenTimeService.startGoldenTime(userId, 300_000L);

        // when & then: 동일 사용자로 다시 시작 시 예외 발생
        assertThatThrownBy(() -> goldenTimeService.startGoldenTime(userId, 100_000L))
                .isInstanceOf(IllegalStateException.class)
                .hasMessage("이미 골든타임이 진행 중입니다.");

        // 테스트 후 정리
        goldenTimeService.cancelGoldenTime(userId);
    }
}
```