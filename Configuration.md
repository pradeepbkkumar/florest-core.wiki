All the configurations are passed to the application via a JSON configuration file (e.g - [conf.json](../blob/master/config/florest-core/conf.json)). The config specified in JSON configuration file maps to [AppConfig](../blob/master/src/common/config/application_config.go). 

## Dynamic Config

Many times it is needed to change the configuration value without stopping the application, so to support this feature `florest` provides a dynamic config which internally uses cache package and updates the configuration when there is a change. 

The dynamic configuration parameter are to be added in the json configuration file like as shown below:- 

```json
"DynamicConfig": {
    "Active" : true,
    "RefreshInterval" : 300,
    "ConfigKey" : "florest_config",
    "Cache": {
        "Platform": "centralcache",
	 "Host": "http://localhost:2196/config/api/v1"
    }
}
```