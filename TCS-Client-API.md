### Initialize TCS Client Runtime

    int rmqBrokerIP = "10.22.33.55";
    TCSClient tcsClient = TCSClientFactory.createTCSClient(rmqBrokerIP);
    tcsClient.initialize();

### TCS JobSpec Registration

#### Define a Job Specification

    /*
     * Create a JobSpec with three Tasks t1 => t2 =>t3 to be executed sequentially
     */
    final JobSpec job = TCSClientFactory.createJobSpec("demojob");

    // create task t1, with predecessor as null
    job.addTask("t1", "rmq://broker/exchange/rkey-t1", null);

    // create task t2, with predecessor as t1
    job.addTask("t2", "rmq://broker/exchange/rkey-t2", Collections.singleton("t1"));

    // create task t3, with predecessor as t2
    job.addTask("t3", "rmq://broker/exchange/rkey-t3", Collections.singleton("t2"));

    tcsClient.registerJob(job);

#### Define a Job Specification (another example)

    /*
     * Create a JobSpec with four Tasks t1, t2, t3, t4
     */
    final JobSpec job = TCSClientFactory.createJobSpec("demojob");

    // create task t1, with predecessor as null
    job.addTask("t1", "rmq://broker/exchange/rkey-t1", null);

    // create tasks t2 and t3 with predecessor as t1
    job.addTask("t2", "rmq://broker/exchange/rkey-t2", Collections.singleton("t1"));
    job.addTask("t3", "rmq://broker/exchange/rkey-t3", Collections.singleton("t1"));

    // create task t4, with predecessors as t2 and t3
    job.addTask("t4", "rmq://broker/exchange/rkey-t4", new HashSet<String>(Arrays.asList("t2", "t3")));

    tcsClient.registerJob(job);

#### Define a Job Specification (fluent-style)

    /*
     * Create a JobSpec with three Tasks t1 => t2 =>t3 to be executed sequentially
     */
    final JobSpec job = TCSClientFactory.createJobSpec("demojob")
        .addTask("t1", "rmq://broker/exchange/rkey-t1", null)
        .addTask("t2", "rmq://broker/exchange/rkey-t2", Collections.singleton("t1"))
        .addTask("t3", "rmq://broker/exchange/rkey-t3", Collections.singleton("t2"));

    tcsClient.registerJob(job);
    
### Prepare a TCS client for Task execution

#### Implement TCSCallback Interface

A TCS client must implement TCSCallback interface, in order to execute a Task.

    /**
     * A TCS client must implement this interface to receive BeginTask related
     * notifications from TCS.
     */
    public interface TCSCallback {
        /**
         * Called by Task Coordination Service (TCS) to start a Task.
         */
        public void startTask(TCSTaskContext taskContext, byte[] taskInput, ParentTaskOutput parentTasksOutput, Map<String, String> jobContext);
    }

#### Implement TCSCallback and start listening on TaskExecutionTarget endpoints

    Map<String, TCSCallback> taskCallbackHandlers = new HashMap<>();

    // Prepare to execute Task t1 and t2
    TCSCallback t1Callback = new TaskCallbackImpl();
    taskCallbackHandlers.put("t1", t1Callback);

    TCSCallback t2Callback = new TaskCallbackImpl();
    taskCallbackHandlers.put("t2", t2Callback);

    // Register TCSCallback handlers
    tcsClient.prepareToExecute("demojob", taskCallbackHandlers);

### Prepare a TCS client for submitting Job

#### Implement TCSJobHandler Interface

A TCS client must implement TCSJobHandler interface, in order to get notified of Job completion.

    /**
     * A TCS client must implement this interface to receive Job related
     * notifications from TCS.
     */
    public interface TCSJobHandler {
        /**
         * Called by Task Coordination Service (TCS) upon Job completion.
         */
        public void jobComplete(String jobId);

        /**
         * Called by Task Coordination Service (TCS) upon Job failure, as a result
         * of one or more task failures.
         */
        public void jobFailed(String jobId);
    }

#### Register JobHandler to listen for Job notifications

    // Prepare to handle Job notifications
    TCSJobHandler jobHandler = new TCSJobHandlerImpl();

    // Register TCSCallback handlers with TCSClient
    tcsClient.registerJobListener("demojob", jobHandler);

### Execute a Job

#### Submit a Job for execution

    TCSClient tcsClient;
    String jobName = "demojob";

    Map<String, byte[]> tasksInputMap = new HashMap<>();
    tasksInputMap.put("task1", "task1Input".getBytes());
    tasksInputMap.put("task2", "task2Input".getBytes());
    tasksInputMap.put("task3", "task3Input".getBytes());

    tcsClient.startJob(jobName, tasksInputMap);

#### Submit a Job for execution, with a JobContext map

    TCSClient tcsClient;
    String jobName = "demojob";

    Map<String, byte[]> tasksInputMap = new HashMap<>();
    tasksInputMap.put("task1", "task1Input".getBytes());
    tasksInputMap.put("task2", "task2Input".getBytes());
    tasksInputMap.put("task3", "task3Input".getBytes());

    Map<String, String> jobContextMap = new HashMap<>();
    jobContextMap.put("key1", "val1");
    jobContextMap.put("key2", "val2");

    tcsClient.startJob(jobName, tasksInputMap, jobContextMap);

#### Handle a Task begin execution notification

When a Task instance is ready to execute, TCSClientRuntime delivers it via TCSCallback.startTask() callback.

    public class TaskCallbackImpl implements TaskCallback {
        @Override
        public void startTask(TCSTaskContext taskContext, byte[] taskInput, ParentTaskOutput parentTasksOutput, Map<String, String> jobContext) {
            // process task
        }
    }

#### Mark the task as complete

    TCSTaskContext taskExecutionContext;
    String taskOutput = "task output";
    tcsClient.taskComplete(taskExecutionContext, taskOutput.getBytes());

#### Mark the task as complete, along with task output map 

    TCSTaskContext taskExecutionContext;
    String taskOutput = "task output";

    Map<String, String> taskContextOutput = new HashMap<>();
    taskContextOutput.put("key1", "val1");
    taskContextOutput.put("key2", "val2");
    tcsClient.taskComplete(taskExecutionContext, taskOutput.getBytes(), taskContextOutput);

#### Mark the task as failed

    TCSTaskContext taskExecutionContext;
    String error = "task failure reason";
    tcsClient.taskFailed(taskExecutionContext, error.getBytes());

#### Handle Job completion notification

  When a Job instance execution is complete, TCSClientRuntime delivers it via JobHandler.jobComplete() callback.

    public class JobHandlerImpl implements JobHandler {
        @Override
        public void jobComplete(String jobId) {
            // process Job-completion notification
        }
    }

#### Handle Job Failed notification

  When a Job instance execution has failed, TCSClientRuntime delivers it via JobHandler.jobFailed() callback.

    public class JobHandlerImpl implements JobHandler {
        @Override
        public void jobFailed(String jobId) {
            // process Job-completion notification
        }
    }

    
    