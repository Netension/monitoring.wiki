Provides generally used types for metrics produce.

# StopwatchCollection
Supports to manage multiple stopwatches in an application.

## Usage
Use with ```Stop(string key)``` method. The ```Stop(string key)``` method stop and remote the [Stopwatch](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.stopwatch?view=netcore-3.1) instance from the collection and returns with it.

```csharp
public class ExampleClass
{
    var _stopwatchCollection;

    public ExampleClass(StopwatchCollection stopwatchCollection)
    {
        _stopwatchCollection = stopwatchCollection;
    }

    public void Method()
    {
        _stopwatchCollection.Start("example");
        // Do something
        var stopwatch = _stopwatchCollection.Stop("example");
    }
}
```

Use with [indexer](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/indexers/). The [indexer](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/indexers/) stop and remove [Stopwatch](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.stopwatch?view=netcore-3.1) instance from the collection and returns with a [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan?view=netcore-3.1) instance what represents the elapsed time.
```csharp
public class ExampleClass
{
    var _stopwatchCollection;

    public ExampleClass(StopwatchCollection stopwatchCollection)
    {
        _stopwatchCollection = stopwatchCollection;
    }

    public void Method()
    {
        _stopwatchCollection.Start("example");
        // Do something
        var elapsedTime = _stopwatchCollection["example"];
    }
}
```