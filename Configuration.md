All the configurations are passed to the application via a JSON configuration file (e.g - [conf.json](../blob/master/config/florest-core/conf.json)). The config specified in JSON configuration file maps to [AppConfig](../blob/master/src/common/config/application_config.go). 

## Custom Config

To have application specific configuration `florest` provides an [ApplicationConfig](../blob/master/src/common/config/application_config.go#L21). To use this:-

1. Add the application specific config under [ApplicationConfig](../blob/master/config/florest-core/conf.json#L28) node in the JSON configuration file. Let's say we want to have an application specific configuration as [here](https://github.com/jabong/florest-core/blob/master/README.md#example-config)
2. Create a struct to load the application specific configuration from JSON as shown [here](../blob/master/src/examples/config/example_app_config.go)
3. Register the application specific configuration at the very start of the main function by calling [RegisterConfig](../blob/master/src/core/service/service_register.go#L18). For example check the [example](../blob/master/src/examples/main.go#L19) app.

The configuration can then be accessed by as shown below:-

```go
import "github.com/jabong/florest-core/src/common/config"

...

c := config.GlobalAppConfig.ApplicationConfig.(*ExampleAppConfig)
```

## Dynamic Config

Many times it is needed to change the configuration value without stopping the application, so to support this feature `florest` provides a dynamic config which internally uses cache package and updates the configuration when there is a change. 

The dynamic configuration parameter are to be added in the json configuration file as shown below:- 

```json
"DynamicConfig": {
    "Active" : true,
    "RefreshInterval" : 300,
    "ConfigKey" : "florest_config",
    "Cache" : {
         "Redis" : {
            "Platform" : "redis",
            "ConnStr" : "localhost:6379",
            "Password" : "",
            "BucketHashes" : ["hello"],
            "Cluster" : false
         }
     }
}
```

* `Active` - specifies if the dynamic config is enabled or not.
* `RefreshInterval` - specifies how often `florest` will poll for change in dynamic config.
* `ConfigKey` - specifies the key under which dynamic configuration parameters will be stored.
* `Cache` - specifies the cache configuration where configuration is stored. 