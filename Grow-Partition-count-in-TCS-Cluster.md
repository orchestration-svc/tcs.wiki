### Grow Partition count in TCS Cluster.

#### RabbitMQ configuration

Create queues and bindings for partitions being added

    bin/configure_rmq.sh <RabbitMQ-IP> <partition-count>

#### Helix/ZooKeeper configuration

    bin/grow_shard.sh <config.json> <partition-count>



