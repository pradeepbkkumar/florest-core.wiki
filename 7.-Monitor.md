Once an application is up and running, one of the major task is to quickly know the response time, number of hits, failure/success ratio, etc for each api defined inside the application. This is called monitoring. For monitoring `florest`, it provides a Monitor component with [datadog](http://docs.datadoghq.com/guides/monitoring/) (as default) implementation. 

Monitor package in `florest` follows the [[component architecture|3.-Components]], where `platform` field in [MonitorConfig](../blob/master/src/common/monitor/m_config.go) differentiates between different monitor implementations. So, adding a new monitor impl is pretty simple. It should implement [MInterface](../blob/master/src/common/monitor/m_interface.go) and [MonitorManager's Get](../blob/master/src/common/monitor/monitor_manager.go#L9) method should return the implementation based on its `platform`.

## Initialization and Configuration

1. Monitor Configuration parameters are specified in [MConf](../blob/master/src/common/monitor/m_config.go)

2. When application boots up, [InitManager](../blob/master/src/core/service/init_manager.go#L270) initializes the monitor with the above configuration. Please note, the monitor instance created is Singleton.

## Usage

1. Import Monitor package in your file

   ```go
      import github.com/jabong/florest-core/src/common/monitor
   ```
2. Get the singleton monitor instance

   ```go
      monitorObj := monitor.GetInstance()
   ```
3. Then call the methods defined in the interface. Check godoc in [MonitorInterface](../blob/master/src/common/monitor/m_interface.go) for the documentation of all methods defined in it. 

    ```go
       monitorObj.Count(apiName, count, tags, rate)
    ```
