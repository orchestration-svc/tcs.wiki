### TCS Build

    git clone https://github.com/orchestration-svc/tcs.git
    mvn clean install

This creates a tar/zip with all the required jars that's needed to run TCS service:

    tcs-1.0-SNAPSHOT-bin.tar.gz

### Docker Build

Use the Dockerfile under root directory, and the tar.gz from the above step, and run the following:

    mkdir /tmp-docker

    cp ./tcs/target/tcs-1.0-SNAPSHOT-bin.tar.gz /tmp-docker
    cp ./tcs/Dockerfile /tmp-docker

    cd /tmp-docker
    docker build -t tcs-svc .

### Run TCS as Docker container

#### Environment variables

Edit *tcs_docker_params.list* and provide the configuration.

    # RabbitMQ IP address
    RMQ_IP=172.17.0.2

    # ZooKeeper IP address
    ZK_IP=172.17.0.3

    # MySQL IP address
    MYSQL_IP=172.17.0.4

    # Number of shards/partitions
    NUM_SHARDS=4

    # TCS instance name (must be unique to run multi-instance TCS)
    TCS_INSTANCE=tcs5000

    # Perform TCS configuration, such as RMQ queues/exchanges, MySQL database/tables, ZooKeeper/Helix shard. Needs to be done only once.
    CONFIG_TCS=false 

#### Run in foreground

    docker run -i -t --rm --name <TCS-Instance-Name> --env-file tcs_docker_params.list tcs-svc

#### Run in background

    docker run -d --name <TCS-Instance-Name> --env-file tcs_docker_params.list tcs-svc

#### Run in background, and configure TCS

    Set CONFIG_TCS=true in tcs_docker_params.list
    docker run -d --name <TCS-Instance-Name> --env-file tcs_docker_params.list tcs-svc

#### Run multiple TCS instances (example)
    Set TCS_INSTANCE=tcs5000
    docker run -d --name tcs-svc0 --env-file tcs_docker_params.list tcs-svc

    Set TCS_INSTANCE=tcs5001
    docker run -d --name tcs-svc1 --env-file tcs_docker_params.list tcs-svc

    Set TCS_INSTANCE=tcs5002
    docker run -d --name tcs-svc2 --env-file tcs_docker_params.list tcs-svc