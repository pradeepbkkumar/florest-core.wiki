[workerpool](https://github.com/jabong/florest-core/tree/master/src/core/common/workerpool) package provides a buffered channel of workers that can be used to perform task asynchronously in the background.

## Usage 
1.  _Configuration_ The `workerpool` configuration parameters are specified in [config.go](../blob/master/src/core/common/workerpool/config.go)
2. _Instantiation_ - Create a new instance of `WPExecutor` which internally creates a `taskqueue` and `workerchannelpool` : 

   ```go
   c := Config{NWorkers: 10, TaskQueueSize: 15}
   wp, err := NewWPExecutor(c)
   if err != nil {
       log.Printf("Failed to instantiate WPExecutor")
   }
   ``` 
3. _Task Creation_ - Let's say we have a structure as shown below:-
  
   ```go
   type Hello struct {
   }

   func (h *Hello) DisplayMsg(msg string) {
       fmt.Println("Hello " + msg)
   }

   hello := new(Hello)
   ```
  `DisplayMsg` for the `Hello` instance can be created as a worker task as shown below:-

   ```go
   b := make([]interface{}, 1)
   b[0] = "Florest"
   task := workerpool.Task{hello, "DisplayMsg", b}
   ```
4. _Task Submission_ - The task can then be submitted to workerpool for executing in the background as shown below:-

   ```go
   wp.Execute(task)
   ```

## How it works
1. `WPExecutor` is initialised with a `workerchannelpool`,`taskqueue` and a `taskdispatcher`
   * `taskqueue` - A Buffered channel of tasks
   * `workerchannelpool` - A Buffered channel of worker channels. `workerchannel` is an unbuffered channel of tasks submitted to a `worker`. Each `worker` has it's own `workerchannel` and will be waiting for tasks from that. when task found, `worker` executes it.
   * `taskdispatcher` - It's a go-routine which dispatches the task to worker for execution. It polls the `taskqueue` for tasks, polls the `workerchannelpool` for worker channels
2. When the client submits a task to `WPExecutor`, it adds that task in `taskqueue`
3. `taskdispatcher` fetches that task from `taskqueue` and dispatches it to a `workerchannel` that it fetched from `workerchannelpool`. 
4. `worker` who is listening to that `workerchannel` executes that task, if not busy. Before executing, it adds it's `workerchannel` to `workerchannelpool` for getting more tasks.

## NOTE
1. `taskqueue` internally uses buffered channel. So when the task queue is already full and if the caller is trying to submit a new task, then the caller will be blocked.
2. `workerpool` is mainly designed to execute task in the background asynchronously. So right now, it is not possible to return some value (including errors) to the job submitter.