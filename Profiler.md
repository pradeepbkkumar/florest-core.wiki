Application Profiling is a form of dynamic program analysis that measures, for example, the space (memory) or time complexity of a program, the usage of particular instructions, or the frequency and duration of function calls. This profiling information helps to pinpoint "sluggish" areas of our code that could run more efficiently. Basically it helps to improve the performance of our application. Refer [Wiki](https://en.wikipedia.org/wiki/Profiling_(computer_programming)) for more.

Generally, we profile the following by increasing the rate of function/api calls. 

* CPU 
* Memory
* IO
* Time duration of a code snippet.

CPU, Memory, IO and other system stats are already provided by the [[monitoring component|7.-Monitor]]

So, Profiler in `florest` is a simple utility used to measure the time duration for executing a code snippet running under it. It also publishes that time duration to the monitoring agent. 

## Usage

Let's say we want to profile the below factorial method.

```go
   func (h *Hello) Factorial(n int) int {
      fact := 1
      for i := 1; i <= n; i++ {
          fact = fact * i
      }
      return fact
   }
```

1. Import Profiler package in your file

   ```go
      import github.com/jabong/florest-core/src/common/profiler
   ```
2. Create and Start the profiler

   ```go
      prof := NewProfiler()
      prof.StartProfiler("fact")
   ```
3. Time duration of the code snippet defined in between start and end profiler will be measured by the profiler. So, to profile factorial function, call it in between start and end profiler.

   ```go
      Factorial(1000)
   ```
4. End the profiler. When ending the profiler, we can choose to publish the time duration to the monitoring agent and that metric can be customized. Check [here](../blob/master/src/common/profiler/profiler.go)

    ```go
      prof.EndProfiler()
    ```


    