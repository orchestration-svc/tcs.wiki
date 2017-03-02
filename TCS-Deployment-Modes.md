TCS Service can be run in one of the following deployment modes:

### TCS Deployment Modes

* MULTI_INSTANCE  (default)
* ACTIVE_STANDBY
* STANDALONE
* LIGHTWEIGHT

#### MULTI_INSTANCE

This is the default deployment mode. In this mode, multiple instances of TCS run in a cluster, and the shards (partitions) are evenly distributed among the TCS instances. This mode is suitable for scale-out TCS architecture, and also load-balancing.

##### Pre-requisite services

* ZooKeeper
* MySQL
* RabbitMQ

#### ACTIVE_STANDBY

In this mode, multiple instances of TCS can run in a cluster. However, only one TCS instance is active, and processes all orchestration requests for all the shards (partitions). Rest of the TCS instances are in standby mode. When the active TCS instance goes down, one of the other standby instances is promoted to be the active instance. This mode is suitable for HA and Fault-tolerance.

##### Pre-requisite services

* ZooKeeper
* MySQL
* RabbitMQ

#### STANDALONE

In this mode, only one instance of TCS can be run, per cluster. It is responsible for processing all the orchestration requests for all the shards (partitions). Since there is no need for cluster-coordination, therefore ZooKeeper is not a pre-requisite service.

This mode is useful for simple single-instance deployments, and when ZooKeeper is not deployed.

It is also useful for multi-cluster scale-out deployments, where there is no coordination across different clusters.

##### Pre-requisite services

* MySQL
* RabbitMQ

#### LIGHTWEIGHT

This is the simplest deployment mode. It is almost similar to STANDALONE mode, but instead of MySQL, it uses H2 Embedded DB.

Since this deployment mode uses an in-memory embedded-DB, all the job and task state is lost if the service goes down. As such, it should only be used for testing purposes.

##### Pre-requisite service

* RabbitMQ

### Configure Deployment Mode

#### conf/config.json

Set **tcsDeploymentMode** in config.json

    {
        "tcsDeploymentMode" : "MULTI_INSTANCE",
        "zookeeperConnectString" : $ZK_IP,
        "dbConfig" : {
            "dbConnectString" : "jdbc:mysql://MYSQL_IP:3306/tcsdb?autoReconnect=true",
            "userName" : "root",
            "password" : "root"
        },
        "clusterConfig" : {
            "clusterName" : "APIC-TCS",
            "shardGroupName" : "tcs-shard",
            "numPartitions" : $SHARD_COUNT
        },
        "rabbitConfig" : {
            "brokerAddress" : $RMQ_IP
        }
    }
