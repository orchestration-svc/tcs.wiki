### Build

Download the code from GitHub, build the code using maven

    git clone git clone https://github.com/orchestration-svc/tcs.git

    cd tcs-controller/
    mvn clean install

This creates a tar/zip with all the required jars that's needed to run TCS REST controller service:

    tcs-controller-1.0-SNAPSHOT-bin.tar.gz

### Run

    tar -xvf tcs-controller-1.0-SNAPSHOT-bin.tar.gz

    # Set ZooKeeper IP and MySQL IP
    export ZK_IP=10.20.30.40
    export MYSQL_IP=50.60.70.80

    bin/runtcs_controller_wrapper.sh
