## Overview

TCS is a Distributed Task Orchestration Service. It orchestrates a Job across various task executors. TCS communicates with the task executors using RabbitMQ.

![](https://github.com/orchestration-svc/tcs/blob/master/images/tcs.jpg)

### Common Definitions

##### Job
A Job is a Directed Acyclic Graph of Tasks.

##### Task
A Task is a unit of execution. It is part of a Job. A task is ready for execution, when all its predecessor tasks have completed execution.

##### JobSpec and TaskSpec

A JobSpec (Job specification) is a blue-print for a Job. A TaskSpec (Task specification) is a blue-print for a Task. A JobSpec contains a set of TaskSpecs, and the dependency association between the Tasks, in the form of a DAG.

##### TCS
TCS is a micro-service that performs Job orchestration.

##### TCSClient
A TCSClient is a participant in the Job orchestration. It can register a Job, submit a Job for execution, or act as a Task executor.

##### Task Execution Endpoint
A RabbitMQ endpoint that the TaskExecutors bind to, in order to receive Task messages from TCS. The Task Execution endpoint URI is specified in the Task specification.