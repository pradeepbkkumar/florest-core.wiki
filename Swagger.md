## Why swagger?

The goal of Swagger is to define a standard, language-agnostic interface to REST APIs which allows both humans and computers to discover and understand the capabilities of the service without access to source code, documentation, or through network traffic inspection. When properly defined via Swagger, a consumer can understand and interact with the remote service with a minimal amount of implementation logic. Similar to what interfaces have done for lower-level programming, Swagger removes the guesswork in calling the service.
Refer [this](https://github.com/swagger-api/swagger-ui#whats-swagger) for more info.

## Dependency

```go
go get github.com/yvasiyarov/swagger
```

Once done, verify it as below

```
user@machine:~$ swagger --help
Usage of swagger:
  -apiPackage="": The package that implements the API controllers, relative to $GOPATH/src
  -controllerClass="": Speed up parsing by specifying which receiver objects have the controller methods
  -format="go": Output format type for the generated files: go|swagger|asciidoc|markdown|confluence
  -ignore="^$": Ignore packages that satisfy this match
  -mainApiFile="": The file that contains the general API annotations, relative to $GOPATH/src
  -output="": Output (path) for the generated file(s)
```

## How to use swagger in florest?

1. Create an empty `swagger.go` file in your directory e.g `florest/src/<mydir>/swagger.go`
2. Declare the base path and version of api
   
   ```
   // @APIVersion 1.0.0
   // @basePath /<my-repo-name>/<api-version>
   package examples
   ```
  **NOTE** -  This must be above your package name

3. Example of simple get endpoint
   
   ```
   // @Title list
   // @Description get hello
   // @Accept  json
   // @Router /hello [get]
   func list() {}
  ```
  **NOTE** - Empty function name is mandatory and title name must match the function name given in comment

4. Example of get endpoint with some parameters

   ```
   // @Title getSkuDetails
   // @Description get sku
   // @Accept  json
   // @Param   Limit                  query   string    true        "limit"
   // @Param   Offset                 query   string    true        "offset"
   // @Param   Sku                    path    string    true        "sku to be listed"
   // @Param   SESSION_ID             header  string    true        "ssn"
   // @Param   TOKEN_ID               header  string    true        "token"
   // @Router /hello/listSku [get]
   func getSkuDetails() {}
   ```

5. Example of post endpoint with body parameter

   ```go
   // @Title add
   // @Description add sku
   // @Accept  json
   // @Param   BodyParam      body    AddParam     true        "body"
   // @Param   SESSION_ID     header  string       true        "ssn"
   // @Param   TOKEN_ID       header  string       true        "token"
   // @Router /hello [post]
   func add() {}
  ```
  **NOTE** `AddParam` structure used as body should be defined somewhere in the package

6. Sample swagger implementation can be seen in :[swagger.go](../blob/master/src/examples/helloworld/swagger.go)
7. After creating the swagger.go file as mentioned above, run make command as below

   ```bash
   make deploy SWAGGER=examples/hello # make deploy SWAGGER=<relative-path-to-swagger.go- package>
   building swagger support
   2015/12/01 14:04:23 Start parsing
   2015/12/01 14:04:24 Finish parsing
   2015/12/01 14:04:24 Wrote hello/index.json
   2015/12/01 14:04:24 Swagger UI files generated
   ```

8. Now run the application from `<my-repo-name>/bin`
   
   ```
   florest/bin$ ./floRest
   APPLICATION BEGIN
   2015/12/01 14:08:45 Web server Initialization begin
   Application Config Created
   No of Cpu Core to be Used = 4
   ```

9. Access your swagger at 
   
   ```
   http://localhost:8080/swagger/v1/hello/apidocs.json # http://<hostName>:<port>/swagger/<api-version>/<route-name>/apidocs.json
   ```
## Limitations

1. Interface type is not supported for Parameters
2. Currently response object structure is not shown