# Kafka: Producer & Consumer
# Producer
- 프로듀서는 메시지를 생산하고 topic에 메시지를 쓴다.
- 프로듀서는 컨슈머의 존재를 알지 못하고 카프카에 메시지를 쓴다.
- 여러 개의 토픽에 여러 개의 파티션으로 나누고 특정 메시지를 분류해 특정 파티션에 저장하고 싶다면 key 값을 통해 분류해 쓸 수 있다.
  * Key 값을 입력하지 않으면 파티션은 라운드 로빈(Round-robin) 방식으로 파티션에 균등하게 분배된다.
  * 각 파티션 내에서는 순서가 보장된다.
    + 메시지가 사용되는 순서와는 무관하다. (From consumer)

<br><br>

### 배치 전송 방식 / 개선 전략
- `배치 전송 방식`: 프로듀서는 카프카에 레코드를 전송하는 비용을 줄이기 위해 사용할 수 있다.
- `지연 시간 최소화`: 목적에 따라 실시간 성이 더 중요한 경우, 프로듀서의 버퍼 메모리에서 메시지가 대기하는 시간을 0으로 설정하거나 배치 사이즈를 작게 설정할 수 있다.

<br><br>

# Consumer
- 만약 컨슈머의 갯수가 파티션의 갯수와 같다면 1대1로 메시지를 읽어올 수 있기 때문에 빠른 속도로 처리할 수 있다.
  * 컨슈머의 갯수가 더 많다면 남는 컨슈머는 파티션을 할당받지 못하고 대기하게 된다.

<br>

## Consumer Group
- Kafka 컨슈머 인스턴스들을 하나로 묶은 논리적 그룹이다.
  * Consumer group의 consumer 정보를 서로 공유한다.
- `Consumer Group` 사용 이점은 다음과 같다.
  * `장애 내성(Fail Over)`
    + 특정 컨슈머에 문제가 발생하면 동일 그룹 내의 다른 컨슈머가 계속해서 파티션에서 데이터를 읽을 수 있다.
  * `Offset 관리`
    + 사용 용도에 따라 그룹으로 분리해 관리 및 수신이 가능하게 된다.
  * Rebalancing
    + 컨슈머 클라이언트 구성에 변화가 생기거나 장애가 발생한 경우, 변경 내용을 반영하기 위해 파티션과 컨슈머를 재할당할 수 있다.

<br><br>

## Consumer Group / Partition
- Partition은 동일 consumer group에 대해 1:1 관계를 가진다.
- Consumer group은 partition과 1:N 관계를 가질 수 있다.
- Partition 수는 늘릴 수는 있지만 줄일 수는 없다.
  + 테스트를 통해 지연이 발생하지 않는 최적의 consumer 수와 partition 수를 찾아내는 것이 중요하다.
  + 줄일 수 없는 이유는 카프카를 이루는 설계 요인이 복합적으로 적용된다고 한다.
    * 궁극적인 이유는 다수 브로커에 분배되어있는 세그먼트를 다시 재배열하는 것에 상당한 리소스가 사용되기 때문이라 한다.
    * 참고: [KIP-694: Support Reducing Partitions for Topics](https://cwiki.apache.org/confluence/display/KAFKA/KIP-694%3A+Support+Reducing+Partitions+for+Topics) 해당 내용과 같이 reducing partition에 대한 관심은 꾸준하다고 한다.

<br>

### # of Consumer = # of Partition
<img width="500" alt="image" src="https://user-images.githubusercontent.com/86760744/205582819-20349fec-59dc-4eaa-9b73-1caff645d936.png">

> Reference: https://www.oreilly.com/library/view/kafka-the-definitive/9781491936153/ch04.html

- Consumer group의 consumer 수는 partiton의 수와 일치시키는 것이 효율적이다.

<br><br>

### # of Consumer < # of Partition
<img width="500" alt="image" src="https://user-images.githubusercontent.com/86760744/205583191-fe6564e0-7b1b-441c-ae07-cb0598ffb161.png">

> Reference: https://www.oreilly.com/library/view/kafka-the-definitive/9781491936153/ch04.html

- Consumer 수보다 partition 수가 많다면 하나의 consumer가 다수의 partition을 처리애햐 하기 때문에 `지연(lag)`이 발생할 수 있다.

<br><br>

### # of Consumer > # of Partiton
<img width="500" alt="image" src="https://user-images.githubusercontent.com/86760744/205583460-30cf0186-1088-43f6-a7ca-c621ee013b13.png">

> Reference: https://www.oreilly.com/library/view/kafka-the-definitive/9781491936153/ch04.html

- Consumer 수가 partiton 수보다 많다면 유휴 consumer가 발생하기 때문에 비용 낭비로 이어진다.

<br><br>

### Consumer Group을 추가한다면?
<img width="642" alt="image" src="https://user-images.githubusercontent.com/86760744/205587529-264943b0-5690-43cf-af43-e8051221eb34.png">

> Reference: https://www.oreilly.com/library/view/kafka-the-definitive/9781491936153/ch04.html

- Consumer group을 추가한다면(`consumer group 2`), `consumer group 1`에서 수신하는 것과는 별개로 partition에서 메시지를 pull해 사용할 수 있다.

<br><br>