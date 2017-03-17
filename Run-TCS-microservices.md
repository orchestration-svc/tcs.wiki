## Build

Download the code from GitHub, build the code using maven

    git clone https://github.com/orchestration-svc/tcs.git
    mvn clean install

## Configure and run TCS

### Pre-requisites

* ZooKeeper
* RabbitMQ
* MySQL

[Check out how to run the pre-requisite infra services in Docker](https://github.com/orchestration-svc/tcs/wiki/Running-infra-services-in-Docker)

After running the above services, export the following environment variables.

### Environment variables

    export ZK_IP=<ZooKeeper IP>
    export RMQ_IP=<RabbitMQ IP>
    export MYSQL_IP=<MySQL IP>
    export NUM_SHARDS=<Shard count>

### TCS configuration

Perform TCS configuration, such as RMQ queues/exchanges, MySQL database/tables, and ZooKeeper/Helix. This needs to be done only once.

*Need to have mysql command in the PATH*

    tar -xvf tcs-1.0-bin.tar.gz
    bin/configure_tcs.sh

### Run TCS

    bin/runtcs_wrapper.sh <TCS instance name>

### Configure and run TCS

Optionally, the above two steps can be combined as follows:

    CONFIG_TCS=true bin/runtcs_wrapper.sh <TCS instance name>

## Configure and run TCS REST service

    tar -xvf tcs-controller-1.0-bin.tar.gz

    # Set ZooKeeper IP and MySQL IP
    export ZK_IP=10.20.30.40
    export MYSQL_IP=50.60.70.80

    bin/runtcs_controller_wrapper.sh


