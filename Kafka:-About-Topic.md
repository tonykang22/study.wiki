# Topic
- 메시지를 분류하기 위한 단위이다.
  + 분류를 목적으로 하기 때문에 topic 이름은 클러스터 내에 **유일**해야한다.
- 어떤 주제의 데이터를 보관할지를 결정짓는 `주제`라고 볼 수도 있다.

<br><br>

# Partition
- Topic은 1개 혹은 이상의 partition으로 분할될 수 있다.

<br>

## 왜 하나의 토픽에 여러 개의 파티션을 ?
- 앞서 `# of Consumer vs # of Partition`에서 보았듯, partition의 수가 늘어나게 되면 처리량(throughput)이 증가된다.
  + Partition 증가 후 consumer 수가 더 많거나 같은 경우
  + 만약 토픽을 소비하는 소비자가 메시지의 순서가 엄청나게 중요한 모델인 경우(증권 시스템 등), 순차적으로 소비됨을 보장해주지 않기 때문에 상당히 위험할 수 있다.
    * Producer에 의해 round-robin 방식으로 partition에 push 될테니 말이다.
  + 또한 partition이 많다고 늘 좋지 않은 이유로는 파일 핸들러 낭비 및 장애 복구 시간 증가가 있다.
    * `파일핸들 낭비`
      + 토픽이 분할되어 여러 개의 파티션으로 나눠질 때 각 파티션은 브로커의 디렉토리와 매핑되는데 데이터 마다 인덱스와 실제 데이터가 있는 2개의 파일이 존재하게 된다. 
      + Partition 수가 많아지면 이런 파일핸들도 많아져 리소스 낭비로 이어질 수도 있다.
    * `장애 복구 시간 증가`
      + 카프카에서 높은 가용성을 위해 제공하는 기능인 `replication`을 수행하는데, 복제??

<br>

## Leader / Follwer ?
### Leader Partition
- Leader partition은 producer 혹은 consumer와 직접 통신하는 partition이다.
  + 1 개의 topic에 leader partition은 1 개이다.
- 읽기, 쓰기 연산을 담당하게 된다.
  + Producer는 모든 replication(follower)에 메시지를 보내는 것이 아닌 leader에게만 메시지를 전송하게 된다.
  + Consumer 또한 leader로부터만 메시지를 가져오게 된다.

<br>

### Follower Partition
- Follower partition은 producer로부터 leader partition으로 전달된 데이터를 `복제(replication)`하여 복제된 데이터를 저장한다.
- 복제 데이터를 저장하는 역할을 하고 있지만, leader partition이 속한 브로커에 장애가 발생하면, follower partition에서 leader partition의 지위를 갖게 될 수도 있다.

<br>

### Replication Factor
- 복제 계수로서, 몇 개의 partition을 replication된 상태로 유지할지를 의미한다.
- Replication은 topic 단위가 아니라 partition 단위로 수행된다.


<br><br>

### In Sync Replica(ISR)
<img width="800" alt="image" src="https://user-images.githubusercontent.com/86760744/205599348-88d7b975-af9e-46ff-8c51-c0caf5c6d309.png">

- Leader와 follower는 ISR이라는 논리적 그룹으로 묶여있다.
  + ISR 내의 follower들은 leader와 데이터 일치를 유지하기 위해 지속적으로 leader의 데이터를 가져와 복제하게 된다.
  + Leader는 ISR 내 모든 follower가 메시지를 받을 때 까지 기다린다.
- ISR 그룹에 속하지 못한 follower는 새로운 leader의 자격을 가질 수 없다.
  + 네트워크 오류, 브로커 장애 등으로 leader의 데이터를 복제할 수 없는 경우로 해당 follower는 leader와 데이터가 불일치한 상태이다.
- 따라서 partition의 leader는 follower들이 replication 동작을 잘 하고 있는지 체크한다.
  + Follower가 특정 시간 이상 복제 요청을 하지 않는다면 leader는 follower의 replication 동작에 문제가 있다 판단하게 되어, 해당 follower를 ISR 그룹에서 추방하게 된다.
    * 모든 follower가 ISR 그룹에서 추방되어 leader만 존재하는 경우가 생길 수 있기 때문에, 이를 막기 위한 방안으로 `min.insync.replicas`라는 옵션이 존재한다.
    * 해당 옵션 값 아래로 ISR 내에 replica 수가 적어지면 전달 받는 메시지를 거절한다.
      + 메시지 유실을 막기 위한 안전 장치 정도로 생각할 수 있다.
  + Producer의 acks로 확인할 수 있다.

<br><br>

### Producer ACKS
- acks는 확인의 의미로, producer가 push한 메시지가 브로커에 잘 전달되었는지를 확인하기 위한 옵션이다.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/86760744/205598776-53d7da17-ee14-41d8-97a5-f2bf0d132827.png">

- `acks = 0`
  * Producer가 메시지를 보내고 브로커에게 잘 되었는지를 확인하지 않는다.
    + 메시지를 보내기만 하면 되는 경우로, 성능이 가장 뛰어나지만 메시지가 정상적으로 전달되고 있는지를 보장하지 않는다.
    + 메시지 유실보다 처리량이 우선된느 경우에 적용을 고민해볼 수 있다.

<br>

<img width="800" alt="image" src="https://user-images.githubusercontent.com/86760744/205598812-1a7833ac-4d9d-4f7f-a9d9-5357efc33572.png">

- `acks = 1`
  * Producer가 메시지를 보내고, leader partition에 메시지가 제대로 전달되었는지를 확인하기 위한 옵션이다.
    + Leader는 메시지를 받아 로그 파일에 이를 추가하고, 다른 follower들이 메시지를 복제하는 것을 기다리지 않고 잘 전달되었다고 producer에게 알린다.
    + 리더가 메시지를 받고 바로 장애가 발생할 경우 메시지가 유실될 수 있다.

<br>

<img width="800" alt="image" src="https://user-images.githubusercontent.com/86760744/205598869-0da10956-ea3b-4ac9-a8c3-a0c1f5b27ca0.png">

- `acks = all (-1)`
  * Producer가 메시지를 보내고, leader와 모든 ISR follower들에 메시지가 제대로 전달되었는지를 확인하기 위한 옵션이다.
    + 메시지 전달에 있어 상대적으로 매우 긴 시간이 필요하지만 월등한 안정성을 제공하는 옵션이다.

> Reference: https://www.conduktor.io/kafka/kafka-topic-replication