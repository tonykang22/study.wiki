# About Kafka
## 기존 메시징 시스템과의 차이점
<img width="1300" alt="image" src="https://user-images.githubusercontent.com/86760744/205552502-29c024a7-49c2-46f2-8ef4-f4e48df12dc2.png">

> 확실히 성능적 이점이 있는 것을 확인할 수 있다.

> Reference: [Kafka: a Distributed Messaging System for Log Processing](https://pages.cs.wisc.edu/~akella/CS744/F17/838-CloudPapers/Kafka.pdf)

<br>

- `분산, 복제 구성`
  * 분산 시스템을 기본으로 설계했기 때문에 기존 메시징 시스템에 비해 분산 및 복제 구성을 손쉽게 할 수 있다.
- `Batch 형태로 전달`
  * Producer가 broker에게 다수의 메시지를 전송할 때 각 메시지를 따로 전송해야하는 기존의 메시징 시스템과 달리, 다수의 메시지를 batch 형태로 broker에게 한 번에 전달할 수 있다.
- `파일시스템에 저장`
  * 메시지를 기본적으로 메모리에 저장하는 기존 메시징 시스템과 달리, 메시지를 파일 시스템에 저장한다.
    + 데이터의 영속성이 보장된다.
    + 메시지를 메모리에 담고 있지 않기 때문에 메시지가 쌓여도 시스템의 성능 저하 등의 문제가 발생하지 않는다.
    + 많은 메시지를 쌓아둘 수 있어 실시간 처리 및 주기적인 batch 작업 등에 용이하다.
    + Consumer가 메시지 처리 도중 문제가 발생하거나 로직이 변경되는 경우, 메시지를 처음부터 다시 처리할 수 있다.
- `Consumer는 Pull`
  * 기존은 broker가 consumer에게 push 하는 방식이었으나, Kafka는 consumer가 broker에서 pull하는 방식이다.
    + Push 방식: Broker가 consumer에서 어떤 메시지를 처리하는지 계산하고 어떤 메시지를 처리 중이었는지 트래킹했어야 한다.
    + Pull 방식: Consumer가 필요한 메시지를 broker에서 직접 가져와 처리하고 어떤 메시지를 처리 중이었는지 트래킹한다.
      * Broker의 메시지 관리에 대한 부담이 경감된다.
      * 메시지를 쌓아두었다가 주기적으로 처리하는 batch consumer의 구현이 가능하다.

<br><br>

## Kafka의 주요 개념 및 용어
<img width="800" alt="image" src="https://user-images.githubusercontent.com/86760744/205550125-46b55f30-fc7a-4bce-a9cc-1d0e343104ce.png">

> Reference: https://www.cloudkarafka.com/blog/part1-kafka-for-beginners-what-is-apache-kafka.html

<br><br>

- `Producer`: 메세지를 생산(produce)해서 카프카의 토픽으로 메세지를 전송하는 역할을 하는 애플리케이션, 서버를 의미한다.
- `Consumer`: 카프카의 토픽에서 메시지를 가져와 소비(consume)하는 역할을 하는 애플리케이션, 서버를 의미한다.
- `Broker`: 카프카 애플리케이션이 설치된 서버 혹은 노드를 의미한다.
- `KafkaCluster`: Kafka 브로커들의 모임으로, Kafka는 고가용성과 확장성을 위해 브로커들이 클러스터로 구성된다.
- `Zookeeper`: Kafka 클러스터 정보 및 분산 처리 관리와 메타데이터 저장을 담당한다.
- `Topic`: 메시지를 구분하는 단위이다.
- `Partition`: 병렬처리가 가능하도록 토픽을 나눌 수 있고, 많은 양의 메시지 처리를 위해 파티션의 수를 늘려줄 수 있다.
- `Offset`: 파티션 내 데이터의 위치를 표시하는 유니크한 숫자이다.

<br><br>



