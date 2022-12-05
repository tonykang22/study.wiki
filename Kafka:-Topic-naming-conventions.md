![image](https://user-images.githubusercontent.com/86760744/203016786-ca3c905d-c415-4cc5-86dd-fc9a273f87a4.png)

# Naming Conventions
- 카프카에서 토픽 생성 시에 사용하는 문자는 다음과 같다.
    * 영문, 숫자, `.`, `_`, `-`
- 널리 사용되는 케이스들은 아래와 같다.
    * `namespace`.`product`.`event-type`
    * `application`-`data-type`-`event-type`
    * `organization`.`application-name`.`event-type`.`event`
    * `message type`.`dataset name`.`data name`
    * `root name space`.`product`.`product specific hierarchy`
    * `app type`.`app name`.`dataset name`.`stage of processing`
    * `app type`.`dataset name`.`data`
- 카프카 네이밍 시 유의사항
    * 변경될 여지가 있는 네이밍을 사용하지 않는다.
    * 메타데이터, 스키마 정보를 네이밍에 사용하지 않는다.
    * 파티션, 보안 정보를 네이밍에 사용하지 않는다.
    * 토픽 이름에 consumers, producers 등의 정보를 담지 않는다.
- [해당 글](https://cnr.sh/essays/how-paint-bike-shed-kafka-topic-naming-conventions)에서는 `<message type>.<dataset name>.<data name>`를 추천한다고 한다.
    * message type
        * logging, queuing, tracking, streaming, push, user, ...
    * dataset name
        * 해당 데이터 셋의 이름 [데이터베이스로 치면 데이터베이스 이름]
    * data name
        * 해당 데이터의 이름 [데이터베이스로 치면 테이블 이름: 계층을 나타내기에 좋다고 한다.]
> Reference : [참고](https://medium.com/@kiranprabhu/kafka-topic-naming-conventions-best-practices-6b6b332769a3)

<br><br>