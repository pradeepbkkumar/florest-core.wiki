Florest provides some HTTP utilities to make external HTTP calls inside the application. [HTTP Client](../blob/master/src/common/utils/http/http_client.go) in Florest

* Supports connection pooling
* Supports GET, PUT, POST, DELETE, PATCH HTTP methods
* Handles errors,timeout, etc.,

## HTTP Connection Pool Initialization and Configuration

1. The `connection pool` configuration parameters are specified in [http_pool.go](../blob/master/src/common/utils/http/http_pool.go#L10)

2. When application boots up, [InitManager](../blob/master/src/core/service/init_manager.go#L58) initializes the connection pool with the [config](../blob/master/src/common/utils/http/http_pool.go#L10). So, when making any HTTP call using this utility, it uses the initialized connection pool. 

## Usage

1. Import http package in your file

   ```go
      import github.com/jabong/florest-core/src/common/utils/http
   ```
2. To call HTTP GET method,

   ```go
      resp, err := http.Get(url, headers, timeout) 
   ```
   where `resp` is an instance of [APIResponse](../blob/master/src/common/utils/http/http_response.go#L33)