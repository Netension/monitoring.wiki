Makes easier to use the [Prometheus](https://prometheus.io/) metrics.

[Prometheus](https://prometheus.io/) is an open-source system monitoring and alerting toolkit.

# IPrometheusMetricsRegistry
Manage the registrations of [Prometheus](https://prometheus.io/) metrics.

If a metric already exists with the given name and type the registration will be skipped.

## Usage
### [Counter](https://prometheus.io/docs/concepts/metric_types/#counter)
```csharp
public class ExampleClass
{
    private readonly IPrometheusMetricsRegistry _prometheusMetricsRegistry;

    public ExampleClass(IPrometheusMetricsRegistry prometheusMetricsRegistry)
    {
        _prometheusMetricsRegistry = prometheusMetricsRegistry;
    }

    public void Method()
    {
        // Register with metric definition
        _prometheusMetricsRegistry.RegisterCounter(Metrics.CreateCounter("Name", "Description", new string[] { "label" }));

       // Register with name and description
        _prometheusMetricsRegistry.RegisterCounter("Name", "Description");

       // Register with name, description and labels
        _prometheusMetricsRegistry.RegisterCounter("Name", "Description", new List<string> { "label" });
    }
}
```
### [Gauge](https://prometheus.io/docs/concepts/metric_types/#gauge)

```csharp
public class ExampleClass
{
    private readonly IPrometheusMetricsRegistry _prometheusMetricsRegistry;

    public ExampleClass(IPrometheusMetricsRegistry prometheusMetricsRegistry)
    {
        _prometheusMetricsRegistry = prometheusMetricsRegistry;
    }

    public void Method()
    {
        // Register with metric definition
        _prometheusMetricsRegistry.RegisterGauge(Metrics.CreateGauge("Name", "Description", new string[] { "label" }));

       // Register with name and description
        _prometheusMetricsRegistry.RegisterGauge("Name", "Description");

       // Register with name, description and labels
        _prometheusMetricsRegistry.RegisterGauge("Name", "Description", new List<string> { "label" });
    }
}
```

### [Histogram](https://prometheus.io/docs/concepts/metric_types/#histogram)
```csharp
public class ExampleClass
{
    private readonly IPrometheusMetricsRegistry _prometheusMetricsRegistry;

    public ExampleClass(IPrometheusMetricsRegistry prometheusMetricsRegistry)
    {
        _prometheusMetricsRegistry = prometheusMetricsRegistry;
    }

    public void Method()
    {
        // Register with metric definition
        _prometheusMetricsRegistry.RegisterHistogram(Metrics.CreateHistogram("Name", "Description", new string[] { "label" }));

       // Register with name and description
        _prometheusMetricsRegistry.RegisterHistogram("Name", "Description");

       // Register with name, description and labels
        _prometheusMetricsRegistry.RegisterHistogram("Name", "Description", new List<string> { "label" });

       // Register with name, description and buckets
        _prometheusMetricsRegistry.RegisterHistogram("Name", "Description", new List<double> { 1.0, 2.0 });

       // Register with name, description, buckets and labels
        _prometheusMetricsRegistry.RegisterHistogram("Name", "Description", new List<double> { 1.0, 2.0 }, new List<string> { "label" });
    }
}
```

### [Summary](https://prometheus.io/docs/concepts/metric_types/#summary)

```csharp
public class ExampleClass
{
    private readonly IPrometheusMetricsRegistry _prometheusMetricsRegistry;

    public ExampleClass(IPrometheusMetricsRegistry prometheusMetricsRegistry)
    {
        _prometheusMetricsRegistry = prometheusMetricsRegistry;
    }

    public void Method()
    {
        // Register with metric definition
        _prometheusMetricsRegistry.RegisterSummary(Metrics.CreateGauge("Name", "Description", new string[] { "label" }));

       // Register with name and description
        _prometheusMetricsRegistry.RegisterSummary("Name", "Description");

       // Register with name, description and labels
        _prometheusMetricsRegistry.RegisterSummary("Name", "Description", new List<string> { "label" });
    }
}
```

# ICounterCollection
Manage [Prometheus](https://prometheus.io/)'s [Counter](https://prometheus.io/docs/concepts/metric_types/#counter) metric type.

## Get a metric
Get [Counter](https://github.com/prometheus-net/prometheus-net#counters) type.
If the [Counter](https://github.com/prometheus-net/prometheus-net#counters) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly ICounterCollection _counterCollection;

    public ExampleClass(ICounterCollection counterCollection)
    {
        _counterCollection = counterCollection;
    }

    public void Method()
    {
        var counter = _counterCollection["counter"];
    }
}
```

## Increase
Increase the value of a [Counter](https://prometheus.io/docs/concepts/metric_types/#counter) metric type.
If the [Counter](https://github.com/prometheus-net/prometheus-net#counters) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly ICounterCollection _counterCollection;

    public ExampleClass(ICounterCollection counterCollection)
    {
        _counterCollection = counterCollection;
    }

    public void Method()
    {
        // Increase counter value with 1.0
        _counterCollection.Increase("counter");

        // Increase counter value with 1.0 and labels
        _counterCollection.Increase("counter", "label");

        // Increase counter value with custom increment
        _counterCollection.Increase("counter", 2.0);

        // Increase counter value with custom increment and labels
        _counterCollection.Increase("counter", 2.0, "label");
    }
}

```

## Set
Set the value of a [Counter](https://prometheus.io/docs/concepts/metric_types/#counter) metric type.
If the [Counter](https://github.com/prometheus-net/prometheus-net#counters) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly ICounterCollection _counterCollection;

    public ExampleClass(ICounterCollection counterCollection)
    {
        _counterCollection = counterCollection;
    }

    public void Method()
    {
        // Set the counter value to 5.0
        _counterCollection.Set("counter", 5.0);

        // Set the counter value to 5.0 with labels
        _counterCollection.Set("counter", 5.0, "label");
    }
}
```
---
# Usage in [.NET Core](https://docs.microsoft.com/en-us/dotnet/core/introduction)
__1. step - Install NuGet:__ [Netension.Monitoring.Prometheus](https://www.nuget.org/packages/Netension.Monitoring.Prometheus/) NuGet package.

__2. step - Register metrics:__ Register neccessary types and metrics with ```AddPrometheusMetrics()``` [```IServiceCollection```](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.iservicecollection?view=dotnet-plat-ext-3.1) extension method.
```csharp
public void Configure(IServiceCollection services)
{
    services.AddPrometheusMetrics((registry, context) => 
    {
        registry.RegisterCounter("counter", "Example Counter.");
        registry.RegisterGauge("gauge", "Example Gauge.");
        registry.RegisterHistogram("histogram", "Example Histogram.");
        registry.RegisterSummary("summary", "Example Summary.");
    });
}
```

__3. step - Push metric value:__ Push metric value via metric collections.

```csharp
public class ExampleClass
{
    private readonly ICounterCollection _counterCollection;
    private readonly IGaugeCollection _gaugeCollection ;
    private readonly IHistogramCollection _histogramCollection ;
    private readonly ISummaryCollection _summaryCollection ;

    public ExampleClass(ICounterCollection counterCollection, IGaugeCollection gaugeCollection, IHistogramCollection histogramCollection, ISummaryCollection summaryCollection)
    {
        _counterCollection = counterCollection;
        _gaugeCollection = gaugeCollection;
        _histogramCollection = histogramCollection;
        _summaryCollection = summaryCollection;
    }

    public void Method()
    {
        // Push Counter value
        _counterCollection.Increase("counter");

        // Push Gauge value
        _gaugeCollection.Increase("gauge");

        // Push Histogram value
        _histogramCollection.Increase("histogram", 5.0);

        // Push Summary value
        _summaryCollection.Increase("summary", 5.0);

       // Push duration
       using (_summaryCollection.StartDurationMeasurement("summary"))
       {
           // Do something
       }
    }
}
```