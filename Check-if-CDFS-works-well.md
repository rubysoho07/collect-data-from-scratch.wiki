# 정상 작동 확인하기

## 주의사항

* Kubernetes 설정 파일을 받았다면, 설정 파일의 경로를 `KUBE_CONFIG` 환경변수로 지정 후(`export KUBE_CONFIG=<PATH>`), kubectl에 `--kubeconfig $KUBE_CONFIG` 옵션을 붙여서 아래 내용을 실행하여야 합니다. 

## ZooKeeper 정상 작동 확인하기

먼저 ZooKeeper가 동작 중인 Pod에 데이터를 써 봅니다.

```shell script
kubectl exec zookeeper-0 -i -t -- bash
cd apache-zookeeper-3.6.2-bin/bin
source zkCli.sh create /hello world
```

아래와 같이 나오면 성공입니다.

```
WATCHER::

WatchedEvent state:SyncConnected type:None path:null
Created /hello
2020-12-29 09:03:50,997 [myid:] - ERROR [main:ServiceUtils@42] - Exiting JVM with code 0
```

그리고 ZooKeeper가 동작 중인 다른 Pod에서 다음 명령을 실행합니다.

```shell script
kubectl exec zookeeper-1 -i -t -- bash
cd apache-zookeeper-3.6.2-bin/bin
./zkCli.sh get /hello
```

아래와 같이 나오면 성공입니다.

```
WATCHER::

WatchedEvent state:SyncConnected type:None path:null
world
2020-12-29 09:05:42,849 [myid:] - ERROR [main:ServiceUtils@42] - Exiting JVM with code 0
```

## Kafka 정상 동작 확인하기

먼저 Kafka Pod 중 하나를 선택해서 Topic을 만들고, Producer 역할로서 메시지를 보내 봅니다.

```shell script
kubectl exec -it kafka-0 -- bash
root@kafka-0:/kafka# cd kafka_2.13-2.6.0
root@kafka-0:/kafka/kafka_2.13-2.6.0# bin/kafka-topics.sh --create --topic quickstart-events --bootstrap-server `hostname -f`:9092 --replication-factor 3 --partitions 20
Created topic quickstart-events.
root@kafka-0:/kafka/kafka_2.13-2.6.0# bin/kafka-console-producer.sh --topic quickstart-events --bootstrap-server `hostname -f`:9092
>message 1
>message 2
```

그리고 다른 터미널을 실행해서, 다른 Kafka Pod에서 Consumer 역할을 수행해 봅니다. 

```shell script
kubectl exec -it kafka-1 -- bash
root@kafka-1:/kafka# cd kafka_2.13-2.6.0
root@kafka-1:/kafka/kafka_2.13-2.6.0# bin/kafka-console-consumer.sh --topic quickstart-events --from-beginning --bootstrap-server `hostname -f`:9092
message 1
message 2
```

위 결과에서 확인할 수 있듯이, 메시지를 잘 받고 있네요.

## Ingress 정상 동작 확인하기

외부에서 접속할 경로를 알아보기 위해, 다음 명령으로 주소를 확인합니다. 

```shell script
kubectl --kubeconfig $KUBE_CONFIG get ingress
NAME                          HOSTS   ADDRESS                                     PORTS   AGE
cdfs-kafka-producer-ingress   *       (URL of LB managed by Ingress Controller)   80      13s
```

정리해 보면 다음과 같이 트래픽이 들어가게 됩니다. 

> Ingress Controller가 생성한 Load Balancer:80 -> Service(80 포트 -> 5000 포트) -> Service 내 Pod (5000 포트)

이제 모든 설정이 되었으니, 데이터를 생성해 보겠습니다. 

```
curl -X POST (URL of LB managed by Ingress Controller)/upload
{"eventTime":"2021-01-11T12:28:55.985","message":"Random Message: 289"}
```

데이터가 정상적으로 생성되는 것을 확인할 수 있습니다. 