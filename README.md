# otelcol-exec

A custom [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) receiver, written in Go. It runs a Python script at a fixed interval and sends the metrics the script prints into a collector pipeline.

It is useful when a script can already read the values you need and you don't want to write a separate exporter.

> **Status:** an early experiment from December 2024, built to learn how collector components work. It runs, but it is not maintained or meant for production. See [Limitations](#limitations).

## How it works

```text
Python script  --OTLP JSON on stdout-->  execreceiver  -->  processors  -->  exporters
```

On every tick, the receiver:

1. runs the script and reads its standard output,
2. parses the output as OTLP JSON metrics,
3. passes the metrics to the next component in the pipeline.

If the script fails or prints something invalid, the receiver logs the error and tries again on the next tick.

## Repository layout

| Path | Contents |
|---|---|
| `execreceiver/` | The receiver: configuration, factory and run loop |
| `otelcol-dev/` | A collector generated with the OpenTelemetry Collector Builder, with the receiver added in `components.go` |
| `builder-config.yaml` | Builder configuration for the other components (collector v0.115.0) |
| `config.yml` | Example collector configuration |

## Build

Requires Go 1.22.1 or newer.

```bash
git clone https://github.com/pjuwyD/otelcol-exec.git
cd otelcol-exec

# The collector finds the local receiver module through a Go workspace.
go work init ./execreceiver ./otelcol-dev

cd otelcol-dev
go build -o otelcol-dev .
```

## Example

`metrics.py`, a script that reports one gauge:

```python
import json
import time

print(json.dumps({
    "resourceMetrics": [{
        "resource": {"attributes": [
            {"key": "service.name", "value": {"stringValue": "my-service"}}
        ]},
        "scopeMetrics": [{
            "metrics": [{
                "name": "queue_length",
                "gauge": {"dataPoints": [
                    {"asInt": "42", "timeUnixNano": str(time.time_ns())}
                ]},
            }]
        }],
    }]
}))
```

`example.yml`, a configuration that prints the metrics to the console:

```yaml
receivers:
  execreceiver:
    script: /path/to/metrics.py

exporters:
  debug:
    verbosity: detailed

service:
  pipelines:
    metrics:
      receivers: [execreceiver]
      exporters: [debug]
```

Run it:

```bash
./otelcol-dev --config example.yml
```

The first metrics appear after one interval:

```text
Metric #0
Descriptor:
     -> Name: queue_length
     -> DataType: Gauge
NumberDataPoints #0
Value: 42
```

To send metrics to a Prometheus-compatible database instead, see the `prometheusremotewrite` exporter in `config.yml`.

## Receiver configuration

| Setting | Required | Default | Description |
|---|---|---|---|
| `script` | yes | | Path of the Python script |
| `interval` | no | `1m` | Time between runs, at least `1m` |
| `python` | no | `python3` | Python interpreter, a name on the `PATH` or a full path such as `/opt/venv/bin/python` |

## Limitations

- The script has no timeout. One that hangs blocks all later runs.
- Metrics only, no logs or traces.
- There are no automated tests.

The collector runs the script with its own permissions, so only use scripts you trust.
