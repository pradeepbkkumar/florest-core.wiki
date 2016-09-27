##  What is Florest ?

Flo(w)Rest is a workflow based REST API framework. Each request to the REST api (defined) triggers a workflow consisting of different nodes and the request data flows through each one of them in the way that they are connected to each other.

Other than the workflow florest has the following features built in:-

 * [A/B Test](A-B-Test)
 * [Dynamic Config](https://github.com/jabong/florest-core/wiki/Configuration#dynamic-config)
 * [[Logger|Logger]]
 * [[Monitor|Monitor]]
 * [[Profiler|Profiler]]
 * [[Database & Cache Adapters|Components]]
 * [[Worker Pool|Worker-Pool]]
 * [[HTTP Utilities e.g connection pool|HTTP-Utilities]]
 * [[Swagger|Swagger]] 

We can define the following different types of nodes:-

1. _Execution Node_ - To execute the business logic.
2. _Decision Node_  - Based on some boolean condition (Yes/No) defined on the workflow data, this nodes decides on which node to forward the request, similar to what we get in flow-chart.
3. _Fork Node_ - Forks multiple sub-workflows concurrently. The results of all sub-workflows must be merged/joined together using Join Node. So, If Fork node exists, then there should be a join node. Fork node shouldn't exists without a corresponding join node and vice versa. It's like open/close bracket, fork node as open bracket and join node as close bracket.   
4. _Join Node_ - As explained above, Join node is used for joining/merging the results of multiple sub-workflows forked by it's corresponding fork node. Joining logic should be implemented by clients.

The below diagram summarizes the nodes behavior explained above.

[[images/WorkflowNodes.png]]

At a very high level, the `florest` works like below:-

[[images/Workflow.png]]

Each of the components in the above diagram is explained further in the subsequent pages.





