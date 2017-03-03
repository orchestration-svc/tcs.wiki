### REST API

#### JobSpecs

##### Get all JobSpecs
    http://<ControllerIP>:8080/tcs/jobspecs

##### Get a JobSpec by name
    http://<ControllerIP>:8080/tcs/jobspec/<jobName>

##### Get JobSpecs count
    http://<ControllerIP>:8080/tcs/jobspec/count

#### Job Instances

##### Get all Jobs
    http://<ControllerIP>:8080/tcs/jobs

##### Get all Jobs by a state
    http://<ControllerIP>:8080/tcs/jobsByState?state=<jobstate>

##### Get a Job instance
    http://<ControllerIP>:8080/tcs/job/<jobInstanceId>

##### Get Job instances count
    http://<ControllerIP>:8080/tcs/jobs/count

#### Task Instances

##### Get all tasks for a Job instance
    http://<ControllerIP>:8080/tcs/tasks/<jobInstanceId>

##### Get all tasks in a state for a Job instance
    http://<ControllerIP>:8080/tcs/tasksByState/<jobInstanceId>?state=<taskState>

##### Get all task instances count
    http://<ControllerIP>:8080/tcs/tasks/count

#### TCS Cluster

##### Get cluster information
    http://<ControllerIP>:8080/tcs/clusterinfo