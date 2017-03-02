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
TCS is a micro-service that performs Job orchestration. It orchestrates a Job execution across multiple TaskExecutor services. TCS communicates with Task executor Services over RabbitMQ.

##### JobSubmitter
JobSubmitter is a TCSClient that initiates a Job execution.

##### TaskExecutor
TaskExecutor is a TCSClient that is a participant in the Job execution. It is responsible for executing one or more tasks. It is possible for the same service to act as both JobSubmitter and TaskExecutor.

##### Task Execution Endpoint
A RabbitMQ endpoint that the TaskExecutors bind to, in order to receive Task messages from TCS. The Task Execution endpoint URI is specified in the Task specification.

##### DAG
A Job consists of a set of Tasks whose interdependency can be specified as a Directed Acyclic Graph, or DAG. As TCS orchestrates a Job execution, it traverses the DAG, and dispatches the Tasks to the respective TaskExecutor services for execution. A Task is dispatched for execution, when all its predecessor Tasks have completed execution.

## Life of a Job

### JobSpec Registration
A one-time JobSpec registration needs to be done with TCS, by providing a Job specification (blueprint).

A JobSpec consists of a Job name, and a DAG of TaskSpecs.
Each TaskSpec consists of a Task name, and a Task execution endpoint URI, in the form of rmq://exchange/routingKey
An TaskExecutor Service that intends to execute a Task, subscribes to the Task execution URI.

Put diagram here

### Running a Job
A JobSubmitter Service submits an instance of Job for execution to TCS.

TCS starts the Job orchestration, by dispatching the root task(s) to the corresponding TaskExecutor Service(s).
When a TaskExecutor has completed execution of a Task, it sends a task completion notification to TCS.

As a Task becomes complete, TCS dispatches its successor tasks for execution, if all their predecessor tasks are complete.

When all Tasks are complete, TCS marks the Job instance as complete.

When one or more Task(s) fail, TCS marks the Job instance as failed.
