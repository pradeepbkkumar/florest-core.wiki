# How to define a workflow ?

Workflow is the sequence of the nodes connected to each other through which the workflow data passes from initiation to completion.

Each workflow will have the following.

1. Version
2. Workflow Definition
3. Health check

To explain this further, lets consider all the steps needed to implement a [HelloWorld](../blob/master/src/examples/helloworld) REST API.

* [api_interface](../blob/master/src/core/service/api_interface.go) is the interface for defining the workflow. To begin with each workflow has to implement the `APIInterface`
* The API needs to be defined as shown in [api_definition.go](../blob/master/src/examples/helloworld/api_definition.go). The mandatory fields in the structure of an API definition is returned from [GetVersion()](../blob/master/src/examples/helloworld/api_definition.go#L16). The URL structure is of the below form:-
   
   ```
   ACTION http://<somehost>:<someport>/APP_NAME/version string/resource/path
   ```
where, 
  * `version` - It is used for API versioning and is generally of the form `v1`, `v2`, etc
  * `resource` - It is used to define the REST resource. In this example `hello`.
  * `action`  - It denotes HTTP verbs like `GET`, `POST`, `PUT`, etc
  * `bucket` - It denotes the bucket to which this request belongs. Generally this is useful for A/B testing.
  * `path` - URL path following the resource. It supports named parameters in the form `/buckets/{bucketId}/keys/{keyId}` , where `bucketId` and `keyId` are named parameters. Refer [version_manager_test.go](../blob/master/src/core/common/versionmanager/version_manager_test.go) for its usage and examples.

* Define the workflow which is explained in the next section.
* Finally register the workflow which is explained in the section _"Registering a workflow"_ Section.

# Workflow Definition

It involves the following steps:-

1. Node Implementation - Following interfaces are defined for different types of nodes as explained in the Introduction
 1. [workflow_execute_node_interface](../blob/master/src/core/common/orchestrator/workflow_execute_node_interface.go) for execution node
 2. [workflow_decision_node_interface](../blob/master/src/core/common/orchestrator/workflow_decision_node_interface.go) for decision node
 3. [workflow_fork_node_interface](../blob/master/src/core/common/orchestrator/workflow_fork_node_interface.go) for fork node
 4. [workflow_join_node_interface](../blob/master/src/core/common/orchestrator/workflow_join_node_interface.go) for join node
   In this example [hello_world](../blob/master/src/examples/helloworld/hello_world.go) is an execution node.
2. Connect the implemented nodes to form the workflow. In our example [GetOrchestrator()](../blob/master/src/examples/helloworld/api_definition.go#L26) does the same.
3. Implement the [HCInterface](../blob/master/src/core/common/utils/healthcheck/hc_interface.go) which is the interface for the health-check definition. In our example [HelloWorldHealthCheck](../blob/master/src/examples/helloworld/hello_world_health_checker.go) is the implemented health-check for the hello_world API. [GetHealthCheck](../blob/master/src/core/service/api_interface.go#L14) method of the APIInterface will return this health-check instance as implemented in [HelloAPI](../blob/master/src/examples/helloworld/api_definition.go#L52)

In the next section how data is flowed through the workflow node is explained.

# Workflow Data

The data is passed from one node to the other with each node modifying the state of the data via its execution logic. This can also be viewed as the state of the workflow. Check src/core/common/orchestrator/workflow_data.go file. The input http.request will be converted to this workflow data before starting the workflow execution. [WorkFlowData](../blob/master/src/core/common/orchestrator/workflow_data.go) defines the structure of the workflow data. It consists of the following:-

* `IOData` - It is a key/value pair and denotes the Input / Output data format of a orchestrator node. It can be maintained in-memory or in some persistent data storage like DB. For now only in-memory implementation is supported via [WorkFlowIOInMemoryImpl](../blob/master/src/core/common/orchestrator/workflow_io_inmemory_impl.go) implementing the interface [WorkFlowIOInterface](../blob/master/src/core/common/orchestrator/workflow_io_interface.go)
* `state` - denotes the current state of the workflow as maintained by the workflow execution engine, orchestrator.
* `ExecContext`- maintains the execution context for a single processing thread. Like `IOData` this can also be maintained in-memory or in some persistent data storage like DB. So [WorkFlowExecutionContextInterface](../blob/master/src/core/common/orchestrator/workflow_execution_context_interface.go)

# Registering the WorkFlow

After creating the workflow, the workflow must be registered with the service by calling the [RegisterAPI](../blob/master/src/core/service/service_register.go#L14). In the example this is done in the [main](../blob/master/src/examples/main.go#L27) file. 

Along with registering workflow, we can register

1. Application Configuration - Registering the application specific config variable. In the example this is done in [registerConfig()](../blob/master/src/examples/main.go#L35) in main file.
2. Application HTTP Errors. It's a `Map<APP ERROR CODE>HTTP ERROR CODE`. HTTP Error code will be returned to the user.
3. Resource bucket mapping. It's a `MAP<RESOURCE> A/B ExperimentNAME`. Refer A/B Testing page to know more about the A/B Testing.
4. App Specific Initialization - Along with the `florest` initialization, if there is a requirement to initialize few more resources ( like DB, Cache, etc ) before the service boots up, it can be done through a function registered via [RegisterCustomAPIInitFunction](../blob/master/src/core/service/service_register.go#L33)
5. Environment Specific Configuration - To define different application configuration in different environment. Default configuration is defined in [conf.json](../blob/master/config/florest-core/conf.json). User has to identify the configuration which may differ in different environments (like in QA, Perf, Prod) and define "System Environment" key for each of them and map Config key to "System Environment" key and register the map via  [RegisterConfigEnvUpdateMap](../blob/master/src/core/service/service_register.go#L37). So, at runtime, if "System Environment" key is defined for a config, florest service will use it otherwise it uses default value defined in `conf.json`

# Request lifeline in workflow

For now florest can only be used as a REST API based workflow. When we start florest, it starts a webserver which listens on `http://<somehost>:<someport>`. A request hitting the server passes through the following steps at a very high level:-

1. Incoming `http.request` sets the header `Content-Type: application/json`  as for now only understands JSON request body. 
2. `http.request` is converted to Workflow Data
4. Then as per the route definition workflow data is routed to the appropriate workflow (which we call it as application workflow) based on `resource`, `bucketId` and the `path`. This is explained in the next section _Workflow Execution Algorithm_
5. The last node of the application workflow should set the output in [workflowData.IOData.#RESULT](../blob/master/src/core/common/orchestrator/workflow_data.go#L7), using which, the HTTP JSON response is created as explained in service workflow doc.

# Workflow Execution Algorithm

```
Begin execution from the start node id
    Get the Node Instance from the nodes map
    Check the type of node
   	 If node type is Execution Node
   		 Execute the business logic. Set the next node
   	 If node type is Decision Node
   		 Execute the decision. Based on TRUE or FALSE set the next node
   	 If node type is Fork Node
   		 Execute the business logic for this node
   		 Set up the buffered channel, to store the results of each forked workflow
   		 Start concurrent execution of all the next nodes and pass the buffered channel.    
                 Execute till the corresponding join node is reached.
   		 Get the workflow data (results) for the concurrent execution paths from the buffered channel.
		Set the next node as the join node and pass the results
      	 If node type is Join Node
   		 Get the list of the workflow data and merge into single workflow data. Set the next node
    Continue execution to the next node
    Stop execution when the last node is reached
```

# Service Workflow

In florest, URL routing to an appropriate workflow and response creation is itself a workflow. We call it as service workflow. It has the following execution nodes.

1. _URL Interpreter Node_ : Parses the request URL, extracts the resource, version string, action and path params and set it to workflow data
2. _Business Logic Executor Node_ : Extracts the `A/B bucketID` (if given) from the request and route the request-workflow data to the appropriate workflow, get its result and set it in [workflowData.IOData.#RESPONSE_DATA](../blob/master/src/core/common/orchestrator/workflow_data.go#L7)
3. _Response Header Writer Node_ : Set the response headers as defined in [ResponseHeaderFields](../blob/master/src/common/config/application_config.go#L31) and the `Content-Type` as `application/JSON`. Only JSON Request and response body is supported.
4. _HTTP Response Creator Node_ : Creates the JSON response following the below structure.
   
   ```json
   {
      "status": {
         "httpStatusCode": "<HTTP_STATUS_CODE>",
         "success": "<true/false>",
         "errors": "<null/[{errorCode:<ErrorCode>, errorMessage:<ErrorMessage>}]>"
      },
     "data": "workflowData.IOData.#RESPONSE_DATA",
     "_metaData": {
        "urlParams": {},
        "apiMetaData": {}
     }
   }
   ```

The service workflow is defined in [init_manager.go](../blob/master/src/core/service/init_manager.go) with URL `/ServiceName/v1`. `ServiceName` is read from the [AppName](../blob/master/config/florest-core/conf.json#L2) field in `conf.json`.
