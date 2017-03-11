### TCS Build

    git clone https://github.com/orchestration-svc/tcs.git
    mvn clean install

### Docker Build

Use the Dockerfile under root directory, and the tar.gz from the above step, and run the following:

    mkdir /tmp-docker

    cp ./tcs-controller/target/tcs-controller-1.0-bin.tar.gz /tmp-docker
    cp ./tcs-controller/Dockerfile /tmp-docker

    cd /tmp-docker
    docker build -t tcs-rest-svc .

### Environment variables

Edit *tcs_controller_docker_params.list* and provide the configuration.

    # ZooKeeper IP address. This is optional. If ZooKeeper dependency is not needed, then set ZK_IP to blank
    ZK_IP=172.17.0.3

    # MySQL IP address
    MYSQL_IP=172.17.0.4
  
#### Run

    docker run -d --name tcs-controller -dp 8080:8080 --env-file tcs_controller_docker_params.list tcs-rest-svc
