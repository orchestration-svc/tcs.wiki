## TCS protocol messages

#### BeginJob
JobSubmitter sends BeginJob message to TCS to begin a Job instance.

#### BeginTask
TCS sends BeginTask message to the TaskExecutor, when the Task's predecessors are done.

#### TaskComplete
TaskExecutor sends TaskComplete message to TCS, upon task completion.

#### TaskFailed
TaskExecutor sends TaskFailed message to TCS, when task execution fails.

#### JobComplete
TCS sends JobComplete message to JobStatusListener, when Job execution completes successfully.

#### JobFailed
TCS sends JobFailed message to JobStatusListener, when Job execution fails.

#### JobRolledBack
TCS sends JobRolledBack message to JobStatusListener, when Job rollback completes.

#### TaskRetry
TCS sends TaskRetry message to TaskExecutor, to retry task execution, if the task did not complete before timeout.

#### TaskInProgress
TaskExecutor sends TaskInProgress message to TCS, as a heartbeat mechanism to indicate that the Task execution is still in progress, and that TCS should not send a TaskRetry notification.

## Complete picture

Here is a picture that shows the interaction of TCS with the Job submitter and Task executors, during the execution of a Job.

![](https://github.com/orchestration-svc/tcs/blob/master/images/job_execution.jpg)