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

