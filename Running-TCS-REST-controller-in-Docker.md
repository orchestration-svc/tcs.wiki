### TCS Build

    git clone https://github.com/orchestration-svc/tcs.git
    mvn clean install

This creates a tar/zip with all the required jars that's needed to run TCS service:

    task-coordinator-controller-1.0-SNAPSHOT-bin.tar.gz

### Docker Build

Use the Dockerfile under root directory, and the tar.gz from the above step, and run the following:

    mkdir /tmp-docker

    cp ./task-coordinator-controller/target/task-coordinator-controller-1.0-SNAPSHOT-bin.tar.gz /tmp-docker
    cp ./task-coordinator-controller/Dockerfile /tmp-docker

    cd /tmp-docker
    docker build -t tcs-rest-svc .

### Run TCS REST Controller Service as Docker container

#### Environment variables

Edit *tcs_controller_docker_params.list* and provide the configuration.

    # ZooKeeper IP address. This is optional. If ZooKeeper dependency is not needed, then set ZK_IP to blank
    ZK_IP=172.17.0.3

    # MySQL IP address
    MYSQL_IP=172.17.0.4
  
#### Run in foreground

    docker run -i -t --rm --name tcs-controller -p 8080:8080 --env-file tcs_controller_docker_params.list tcs-rest-svc

#### Run in background

    docker run -d --name tcs-controller -dp 8080:8080 --env-file tcs_controller_docker_params.list tcs-rest-svc
