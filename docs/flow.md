# 거래 CDC 워크플로우 흐름

거래 테이블의 변경 한 건이 Debezium과 Kafka를 거쳐 Temporal 워크플로우로 실행되기까지의 순서입니다. 단계마다 그 일을 하는 코드를 함께 실었습니다.

## 전체 흐름

```mermaid
sequenceDiagram
    autonumber
    participant M as MySQL<br/>finance_app DB
    participant D as Debezium<br/>kafka-connect
    participant K as Kafka<br/>transactions 토픽
    participant C as Consumer (이 앱)<br/>KafkaEventConsumer
    participant T as Temporal Server<br/>상태 기록 · 작업 큐
    participant W as Worker (이 앱)<br/>워크플로우 · 액티비티

    M->>D: binlog 읽기
    D->>K: 변경 이벤트 발행
    K->>C: 메시지 전달
    C->>T: 워크플로우 시작
    C->>K: ack (오프셋 커밋)
    T->>W: 워크플로우 작업
    W->>T: 액티비티 요청
    T->>W: 액티비티 작업
    W->>T: 액티비티 완료
    T->>W: 워크플로우 재개
    W->>T: 결과 COMPLETED
```

Consumer와 Worker는 같은 앱(같은 JVM)이지만 서로 직접 호출하지 않고, 항상 Temporal Server를 거쳐 주고받습니다.

## 변경 수집 (1–2)

### 1. 테이블 변경 감지

`finance_app.transactions`에 행이 생기거나 바뀌면 Debezium이 MySQL binlog에서 그 변경을 읽습니다. 앱 코드가 아니라 인프라(kafka-connect 컨테이너)가 하는 일입니다.

`docker-compose.yml:85`

```yaml
kafka-connect:
  image: debezium/connect:2.4
  container_name: kafka-connect
  depends_on:
    - kafka
    - mysql
  environment:
    BOOTSTRAP_SERVERS: kafka:29092
```

- 테이블을 변경시키는 코드는 이 저장소에 없습니다. 직접 실행한 INSERT든 다른 앱의 저장이든, 커밋된 변경이면 모두 흐름의 시작점이 됩니다.
- `finance_app` DB와 테이블 생성, Debezium 커넥터 등록(`POST localhost:8083/connectors`)도 저장소에 없어서 따로 해줘야 합니다.

### 2. Kafka에 이벤트 발행

Debezium이 테이블 컬럼 구조를 읽어 JSON 메시지를 자동으로 만들고, 테이블별 토픽에 넣습니다. 앱은 이 토픽 이름을 설정에 적어 두고 구독합니다.

`application.yaml:36`

```yaml
app:
  kafka:
    topics:
      customers: financial.finance_app.customers
      accounts: financial.finance_app.accounts
      transactions: financial.finance_app.transactions
```

보내는 쪽에는 직접 정의한 모델이 없습니다. 받는 쪽 모델인 `Transaction.kt`가 테이블 컬럼에 맞춰 손으로 작성한 클래스입니다.

## 소비와 시작 요청 (3–5)

### 3. 컨슈머가 메시지 수신

`@KafkaListener`가 transactions 토픽을 구독합니다. 메시지(JSON 문자열)가 오면 `Transaction` 객체로 변환합니다.

`KafkaEventConsumer.kt:49`

```kotlin
@KafkaListener(topics = ["\${app.kafka.topics.transactions}"])
fun consumerTransactionEvents(
    @Payload message: String,
    // ... topic, partition, offset
    ack: Acknowledgment
) {
    logger.info("message: $message")

    val value = objectMapper.readValue(message, Transaction::class.java)
```

### 4. 워크플로우 시작 요청

`Transaction`을 `TransactionRequest`로 바꿔 서비스에 넘기면, 서비스가 Temporal Server에 워크플로우 시작을 요청합니다. `WorkflowClient.start`는 비동기라 실행이 끝나길 기다리지 않고 바로 돌아옵니다.

`KafkaEventConsumer.kt:66`

```kotlin
private fun startWorkflow(e: Transaction) {
    val transactionRequest = TransactionRequest(
        transactionId = e.transactionId,
        fromAccountId = e.fromAccountId,
        toAccountId = e.toAccountId,
        transactionType = e.transactionType.toString(),
        description = e.description,
        amount = decodeAmount(e.amount)
    )
    temporalWorkflowService.startTransactionWorkflow(transactionRequest)
}
```

`TemporalWorkflowService.kt:41` — 태스크 큐 이름이 워커가 듣는 큐와 같아야 6번으로 이어집니다.

```kotlin
val opts = WorkflowOptions.newBuilder()
    .setTaskQueue(TemporalConfig.FINANCE_TASK_QUEUE)
    .setWorkflowId("transaction-${request.transactionId}")
    .setWorkflowExecutionTimeout(Duration.ofMinutes(10))
    .build()
val workflow = workflowClient.newWorkflowStub(FinancialTransactionWorkFlow::class.java, opts)

WorkflowClient.start(workflow::processTransaction, request)
```

### 5. 오프셋 커밋

시작 요청이 예외 없이 끝나면 오프셋을 수동 커밋합니다. 컨슈머의 일은 여기까지이고, 이후는 워커 쪽에서 따로 진행됩니다.

`KafkaEventConsumer.kt:62`

```kotlin
    startWorkflow(value)
    ack.acknowledge()
}
```

`KafkaConfig.kt:52` — 수동 커밋이 되도록 리스너 컨테이너를 설정한 곳입니다.

```kotlin
containerProperties.ackMode = ContainerProperties.AckMode.MANUAL_IMMEDIATE
```

## 워크플로우 실행 (6–11)

### 6. 워커가 워크플로우 작업 수신

앱이 뜰 때 워커가 워크플로우와 액티비티를 등록하고 `FINANCE_TASK_QUEUE`를 듣기 시작합니다. 서버가 큐에 넣은 작업을 이 워커가 가져가 `processTransaction`을 실행합니다.

`TemporalWorkflowService.kt:26`

```kotlin
@PostConstruct
fun registerWorkflowAndActivities() {
    financialWorker.registerWorkflowImplementationTypes(FinancialTransactionWorkFlowImpl::class.java)
    financialWorker.registerActivitiesImplementations(financialTransactionActivityImpl)

    runCatching {
        workerFactory.start()
```

`FinancialTransactionWorkFlowImpl.kt:23`

```kotlin
override fun processTransaction(request: TransactionRequest): TransactionResult {
    try {
        logger.info("processing transaction ${request.transactionId}")
```

### 7. 액티비티 실행 요청

`activities`는 실제 구현체가 아니라 스텁입니다. 메서드를 호출하면 바로 실행되지 않고, 서버에 액티비티 예약으로 전달됩니다.

`FinancialTransactionWorkFlowImpl.kt:21`

```kotlin
private val activities = Workflow.newActivityStub(FinancialTransactionActivity::class.java, opts)
```

`FinancialTransactionWorkFlowImpl.kt:26`

```kotlin
activities.executeTransaction(request)
```

### 8. 워커가 액티비티 작업 수신

서버가 큐에 넣은 액티비티 작업을 워커가 가져가 실제 구현체를 실행합니다. 지금은 로그만 찍고, 실제 거래 로직이 들어갈 자리입니다.

`FinancialTransactionActivityImpl.kt:7`

```kotlin
@Component
class FinancialTransactionActivityImpl: FinancialTransactionActivity {
    private val logger = LoggerFactory.getLogger(FinancialTransactionActivityImpl::class.java)
    override fun executeTransaction(request: TransactionRequest) {
        logger.info("executing transaction ${request.transactionId}")
    }
}
```

### 9. 액티비티 완료 보고

메서드가 정상 반환되면 워커가 완료를 서버에 보고합니다. 예외가 나면 아래 옵션에 따라 서버가 최대 3번까지 다시 시도시킵니다.

`FinancialTransactionWorkFlowImpl.kt:12`

```kotlin
private val opts = ActivityOptions.newBuilder()
    .setStartToCloseTimeout(Duration.ofMinutes(5))
    .setRetryOptions(
        RetryOptions.newBuilder()
            .setMaximumAttempts(3)
            .build()
    )
    .build()
```

### 10. 워크플로우 재개

서버가 액티비티 완료를 알리면 워크플로우가 호출 다음 줄부터 이어서 실행됩니다.

`FinancialTransactionWorkFlowImpl.kt:26`

```kotlin
activities.executeTransaction(request)
logger.info("finished transaction ${request.transactionId}")   // 여기부터 재개
```

### 11. 결과 기록

워크플로우가 결과를 반환하면 서버가 이력과 함께 저장합니다. Temporal UI(`localhost:8080`)에서 볼 수 있습니다.

`FinancialTransactionWorkFlowImpl.kt:28`

```kotlin
return TransactionResult(
    transactionId = request.transactionId,
    status = TransactionStatus.COMPLETED,
    message = "거래 성공"
)
```

## 알아둘 점

- **이 앱은 역할이 두 개입니다.** 워크플로우를 시작시키는 클라이언트(4번)이면서, 그것을 실행하는 워커(6~11번)입니다.
- **Temporal Server는 코드를 실행하지 않습니다.** 진행 상황을 기록하고 작업을 큐에 넣어줄 뿐이고, 워크플로우와 액티비티 코드는 모두 이 앱에서 돕니다.
- **워커는 앱이 뜰 때 준비됩니다.** `TemporalWorkflowService.kt:26`의 `@PostConstruct`에서 워크플로우와 액티비티를 등록하고 `FINANCE_TASK_QUEUE`를 poll하기 시작합니다.
- **`customers`, `accounts` 토픽**은 로그만 찍고 ack 합니다. 워크플로우로 이어지는 것은 `transactions` 토픽뿐입니다.
