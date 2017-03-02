TCS needs MySQL and RabbitMQ.

To run in a cluster mode, TCS also needs ZooKeeper.

###  ZooKeeper

    docker pull zookeeper
    docker run --name tcs-zk -dp 2181:2181 --restart always -d zookeeper

### MySQL

    docker pull mysql/mysql-server:5.7.15
    docker run --name tcs-mysql -dp 3306:3306 -e MYSQL_ROOT_PASSWORD=root -d mysql/mysql-server:5.7.15

### RabbitMQ

    docker pull rabbitmq:3-management
    docker run -d --hostname tcsrmq --name tcs-rmq -dp 5672:5672 -dp 15672:15672 rabbitmq:3-management



