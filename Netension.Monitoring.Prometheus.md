Makes easier to use the [Prometheus](https://prometheus.io/) metrics.

[Prometheus](https://prometheus.io/) is an open-source system monitoring and alerting toolkit.

# IPrometheusMetricsRegistry
Manage the registrations of [Prometheus](https://prometheus.io/) metrics.

If a metric already exists with the given name and type the registration will be skipped.

## Usage
### [Counter](https://prometheus.io/docs/concepts/metric_types/#counter)
```csharp
public class Startup
    {
        // This method gets called by the runtime. Use this method to add services to the container.
        // For more information on how to configure your application, visit https://go.microsoft.com/fwlink/?LinkID=398940
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddPrometheusMetrics((registry, provider) =>
            {
                registry.RegistrateCounter(Metrics.CreateCounter("example_counter_metric", "Example counter metric."));
                registry.RegistrateCounter("example_counter_metric_without_label", "Example counter metric without label.");
                registry.RegistrateCounter("example_counter_metric_with_label", "Example counter metric with label.", new List<string> { "label1", "label2" });

                registry.RegistrateGauge(Metrics.CreateGauge("example_gauge_metric", "Example gauge metric."));
                registry.RegistrateGauge("example_gauge_metric_without_label", "Example gauge metric without label.");
                registry.RegistrateGauge("example_gauge_metric_with_label", "Example gauge metric with label.", new List<string> { "label1", "label2" });


                registry.RegistrateHistogram(Metrics.CreateHistogram("example_histogram_metric", "Example histogram metric."));
                registry.RegistrateHistogram("example_histogram_metric_without_label", "Example histogram metric without label.", new double[] { 1.0, 2.0, 3.0 });
                registry.RegistrateHistogram("example_histogram_metric_with_label", "Example histogram metric with label.", new double[] { 1.0, 2.0, 3.0 }, new List<string> { "label1", "label2" });

                registry.RegistrateSummary(Metrics.CreateSummary("example_summary_metric", "Example summary metric."));
                registry.RegistrateSummary("example_summary_metric_without_label", "Example summary metric without label.");
                registry.RegistrateSummary("example_summary_metric_with_label", "Example summary metric with label.", new List<string> { "label1", "label2" });
            });
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IWebHostEnvironment env, ICounterManager counterManager)
        {
            ...
            app.UseEndpoints(endpoints =>
            {
                ...
                endpoints.MapMetrics();
                ...
            });
        }
```

---
# ICounterManager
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
        var counter = _counterManager["example_counter_metric"];
    }
}
```

## Increase
Increase the value of a [Counter](https://prometheus.io/docs/concepts/metric_types/#counter) metric type.
If the [Counter](https://github.com/prometheus-net/prometheus-net#counters) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly ICounterManager _counterManager;

    public ExampleClass(ICounterManager counterManager)
    {
        _counterManager = counterManager;
    }

    public void Method()
    {
        // Increase counter value with 1.0
        _counterManager.Increase("example_counter_metric_without_label");

        // Increase counter value with 1.0 and labels
        _counterCollection.Increase("example_counter_metric_with_label", "label1", "label2");

        // Increase counter value with increment
        _counterManager.Increase("example_counter_metric_without_label", 2.0);

        // Increase counter value with increment and labels
        _counterManager.Increase("example_counter_metric_with_label", 2.0, "label1", "label2");
    }
}

```

## Set
Set the value of a [Counter](https://prometheus.io/docs/concepts/metric_types/#counter) metric type.
If the [Counter](https://github.com/prometheus-net/prometheus-net#counters) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly ICounterManager _counterManager;

    public ExampleClass(ICounterManager counterManager)
    {
        _counterManager = counterManager;
    }

    public void Method()
    {
        // Set the counter value to 5.0
        _counterManager.Set("example_counter_metric_without_label", 5.0);

        // Set the counter value to 5.0 with labels
        _counterManager.Set("example_counter_metric_with_label", 5.0, "label1", "label2");
    }
}
```

---
# IGaugeCollection
Manage [Prometheus](https://prometheus.io/)'s [Gauge](https://prometheus.io/docs/concepts/metric_types/#gauge) metric type.

## Get a metric
Get [Gauge](https://github.com/prometheus-net/prometheus-net#gauges) type.
If the [Gauge](https://github.com/prometheus-net/prometheus-net#gauges) does not exist with the given key ```InvalidOperationException``` will be thrown.

## Increase
Increase the value of a [Gauge](https://prometheus.io/docs/concepts/metric_types/#gauge) metric type.
If the [Gauge](https://github.com/prometheus-net/prometheus-net#gauges) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly IGaugeManager _gaugeManager;

    public ExampleClass(IGaugeManager gaugeManager)
    {
        _gaugeManager = gaugeManager;
    }

    public void Method()
    {
        // Increase gauge value with 1.0
        _gaugeManager.Increase("example_gauge_metric_without_label");

        // Increase gauge value with 1.0 and labels
        _gaugeManager.Increase("example_gauge_metric_with_label", "label1", "label2");

        // Increase gauge value with custom increment
        _gaugeManager.Increase("example_gauge_metric_without_label", 2.0);

        // Increase gauge value with custom increment and labels
        _gaugeManager.Increase("example_gauge_metric_with_label", 2.0, "label1", "label2");
    }
}

```

## Decrease
Decrease the value of a [Gauge](https://prometheus.io/docs/concepts/metric_types/#gauge) metric type.
If the [Gauge](https://github.com/prometheus-net/prometheus-net#gauges) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly IGaugeManager _gaugeManager;

    public ExampleClass(IGaugeManager gaugeManager)
    {
        _gaugeManager = gaugeManager;
    }

    public void Method()
    {
        // Decrease gauge value with 1.0
        _gaugeManager.Decrease("example_gauge_metric_without_label");

        // Decrease gauge value with 1.0 and labels
        _gaugeManager.Decrease("example_gauge_metric_with_label", "label1", "label2");

        // Decrease gauge value with custom decrement
        _gaugeManager.Decrease("example_gauge_metric_without_label", 2.0);

        // Decrease gauge value with custom decrement and labels
        _gaugeManager.Decrease("example_gauge_metric_with_label", 2.0, "label1", "label2");
    }
}

```

## Set
Set the value of a [Gauge](https://prometheus.io/docs/concepts/metric_types/#gauge) metric type.
If the [Gauge](https://github.com/prometheus-net/prometheus-net#gauges) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly IGaugeManager _gaugeManager;

    public ExampleClass(IGaugeManager gaugeManager)
    {
        _gaugeManager = gaugeManager;
    }

    public void Method()
    {
        // Set the gauge value to 5.0
        _gaugeManager.Set("example_gauge_metric_without_label", 5.0);

        // Set the counter value to 5.0 with labels
        _gaugeManager.Set("example_gauge_metric_with_label", 5.0, "label1", "label2");
    }
}
```

---
# IHistogramCollection
Manage [Prometheus](https://prometheus.io/)'s [Histogram](https://prometheus.io/docs/concepts/metric_types/#histogram) metric type.

## Get a metric
Get [Histogram](https://github.com/prometheus-net/prometheus-net#histograms) type.
If the [Histogram](https://github.com/prometheus-net/prometheus-net#histograms) does not exist with the given key ```InvalidOperationException``` will be thrown.

## Observe
Push a new value to the [Histogram](https://prometheus.io/docs/concepts/metric_types/#histogram).
If the [Histogram](https://github.com/prometheus-net/prometheus-net#histograms) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly IHistogramManager _histogramManager;

    public ExampleClass(IHistogramManager histogramManager)
    {
        _histogramManager = histogramManager;
    }

    public void Method()
    {
        // Push 5.0 as new value
        _histogramManager.Observe("example_histogram_metric_without_label", 5.0);

        // Push 5.0 as new value with labels
        _histogramManager.Observe("example_histogram_metric_with_label", 5.0, "label1", "label2");
    }
}
```

---
# ISummaryCollection
Manage [Prometheus](https://prometheus.io/)'s [Summary](https://prometheus.io/docs/concepts/metric_types/#summary) metric type.

## Get a metric
Get [Summary](https://github.com/prometheus-net/prometheus-net#summaries) type.
If the [Summary](https://github.com/prometheus-net/prometheus-net#summaries) does not exist with the given key ```InvalidOperationException``` will be thrown.

## Observe
Push a new value to the [Summary](https://prometheus.io/docs/concepts/metric_types/#summary).
If the [Summary](https://github.com/prometheus-net/prometheus-net#summaries) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly ISummaryManager _summaryManager;

    public ExampleClass(ISummaryManager summaryManager)
    {
        _summaryManager = summaryManager;
    }

    public void Method()
    {
        // Push 5.0 as new value
        _summaryManager.Observe("example_summary_metric_without_label", 5.0);

        // Push 5.0 as new value with labels
        _summaryManager.Observe("example_summary_metric_with_label", 5.0, "label1", "label2");
    }
}
```

## Measure duration
Measure the run time of a code snippet and push the result to the [Summary](https://prometheus.io/docs/concepts/metric_types/#summary).
If the [Summary](https://github.com/prometheus-net/prometheus-net#summaries) does not exist with the given key ```InvalidOperationException``` will be thrown.

```csharp
public class ExampleClass
{
    private readonly ISummaryManager _summaryManager;

    public ExampleClass(ISummaryManager summaryManager)
    {
        _summaryManager = summaryManager;
    }

    public void Method()
    {
        using (var stopwatch = _summaryManager.MeasureDuration("example_summary_metric_without_label"))
        {
            ...
        }

        using (var stopwatch = _summaryManager.MeasureDuration("example_summary_metric_with_label", "label1", "label2"))
        {
            ...
        }
    }
}
```