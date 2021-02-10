# Docker 이미지 빌드하기

해당 프로젝트에서 사용하는 Docker 이미지를 빌드하는 과정입니다. 

## ZooKeeper 이미지 빌드

```shell script
cd zookeeper/
docker login
docker build -t cdfs-zookeeper . 
docker tag cdfs-zookeeper [Docker Hub ID]/cdfs-zookeeper:latest
docker push [Docker Hub ID]/cdfs-zookeeper:latest
```
## Kafka 이미지 빌드

```shell script
cd kafka/
docker login
docker build -t cdfs-kafka .
docker tag cdfs-kafka [Docker Hub ID]/cdfs-kafka:latest
docker push [Docker Hub ID]/cdfs-kafka:latest
```

## Producer 이미지 빌드

```shell script
cd producer
docker build -t cdfs-kafka-producer .
docker tag cdfs-kafka-producer hahafree12/cdfs-kafka-producer
docker push hahafree12/cdfs-kafka-producer
```

## Consumer 이미지 빌드

```shell script
cd consumer
docker build -t cdfs-kafka-consumer .
docker tag cdfs-kafka-consumer hahafree12/cdfs-kafka-consumer
docker push hahafree12/cdfs-kafka-consumer
```