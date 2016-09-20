`florest` comes with a logger component to log application logs. It has the following characteristics:-

* Supports 5 log levels - `Debug`, `Info`, `Trace`, `Warning` & `Error`.
* Provides a stack trace for all the error logs
* Supports async logging
* Log Messages by default are in [logstash](https://www.elastic.co/products/logstash) compatible structured json format

## Structure

The logger design is looks like below:-

[[images/Logger.png]]

Logger can be configured to log either asynchronously or synchronously. By default it logs synchronously. However asynchronous logger is more performant than the sync logger. It is having a pluggable design in which the writer (by default it writes to file) and the formatter (by default it uses a standard json formatter) can be plugged in.

## Configuration

### Log Conf File 

The logging configuration is specified in [logger.json](../blob/master/config/logger/logger.json) which is read into [Config](../blob/master/src/common/logger/logger_config.go)

### Log Level

Like the most standard loggers it has 5 log levels:-

* `Debug`
* `Info`
* `Trace`
* `Warning`
* `Error`

The above log level maps to an integer value as shown [here](../blob/master/src/common/logger/logger_constants.go). In [logger.json](../blob/master/config/logger/logger.json) this is specified in `LogLevel` field. If we want to have the log level as `Info` for the application. Then `LogLevel` should be set to value `2`. The `LogLevel` can also be specified while building a florest app by executing the below command:-

```bash
make deploy LOGLEVEL=2
```

## Customization

### Writer

By default logger uses [FileWriter](../blob/master/src/common/logger/writers/filewriter/file_writer_impl.go) which implements the [LogWriter](../blob/master/src/common/logger/writers/writer_interface.go) interface. `FileWriter` configuration is specified in [FileLogger](../blob/master/config/logger/logger.json#L6) json node.

**Adding new writer**

To add new writer (let's say `mongoLogWriter`):-

1. `git clone https://github.com/jabong/florest-core`
2. Create a new package named `mongoLogWriter` under [writers](../blob/master/src/common/logger/writers/) package
3. Create a `struct` (named like `MongoLogWriter`) implementing [LogWriter](../blob/master/src/common/logger/writers/writer_interface.go) interface
4. Add the new writer config (named like MongoLogWriterConfig) in [logger_config.go](../blob/master/src/common/logger/logger_config.go) 
5. Add a new json node specifying the new config in `logger.json`. In our case a json node named `MongoLogWriter` to be added in `logger.json`
6. Add the initialization code (named like `initMongoLogger()`) like [initFileLogger()](../blob/master/src/common/logger/log_manager.go#L89) in log_manager.go and call it from [initLoggers()](..blob/master/src/common/logger/log_manager.go#L123)

## Writing Logs

`florest` logger supports multiple log handler. To make a log using [fileLoggerDefault](../blob/master/config/logger/logger.json#L8) the application should call [GetLoggerHandle](../blob/master/src/common/logger/log_manager.go#L56) with the appropriate key and then log. Refer this [code](../blob/master/src/common/logger/logger_helper.go#L33) for detail.