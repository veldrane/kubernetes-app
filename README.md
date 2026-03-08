# simple-api

A minimal in-memory article API written in Rust and built with [Poem](https://github.com/poem-web/poem).

This project is primarily intended for **testing API gateways, proxies, observability pipelines, and fault-handling behavior**. It exposes a small CRUD-like HTTP API, Prometheus metrics, basic OpenTelemetry tracing, and configurable fault injection.

## Features

- Simple in-memory article API
- Built on the **Poem** web framework
- Configurable **fault injection**
  - artificial delay
  - timeout
  - error rate
  - configurable error status code
- **Prometheus** metrics endpoint
- Basic **OpenTelemetry** tracing with OTLP/gRPC exporter

## Main endpoints

The application exposes these routes:

| Method | Path | Description |
|---|---|---|
| GET | `/api/v1/status` | Basic health/status endpoint |
| GET | `/api/v1/articles` | Return all articles |
| GET | `/api/v1/article/:1` | Return one article by ID/path parameter |
| POST | `/api/v1/article` | Create a new article |
| GET | `/metrics` | Prometheus metrics |

## What it is for

`simple-api` is not meant to be a production business API. It is a lightweight test service useful for:

- API gateway validation
- fault-injection and resiliency testing
- tracing and metrics integration tests
- demo environments and lab setups
- smoke testing of reverse proxies and observability tooling

## Observability

### Prometheus

Metrics are exposed on:

```text
/metrics
```

### OpenTelemetry

Tracing is enabled through OpenTelemetry and exported over **OTLP/gRPC**.

Current code uses:

```text
http://localhost:4317
```

Service name:

```text
simple-api
```

Tracer name:

```text
simple-api-trace
```

## Configuration

Example configuration:

```yaml
addr: "0.0.0.0"
port: 8080
prefix: "/api/v1"
log: "console"
fault_inject:
  error_rate: 0.3
  min_delay: 50
  max_delay: 500
  timeout: 150
  status_code: 500
```

### Configuration reference

| Key | Description |
|---|---|
| `addr` | Address to bind the HTTP server to |
| `port` | Listening port |
| `prefix` | API prefix used by the application |
| `log` | Log output mode |
| `fault_inject.error_rate` | Probability of returning an injected error, from `0.0` to `1.0` |
| `fault_inject.min_delay` | Minimum injected delay |
| `fault_inject.max_delay` | Maximum injected delay |
| `fault_inject.timeout` | Artificial timeout value used by fault injection |
| `fault_inject.status_code` | HTTP status code returned when an injected error occurs |

## Fault injection notes

Fault injection is initialized from config and is intended to simulate unstable upstream behavior.

Validation rules in code include:

- `error_rate` must be between `0.0` and `1.0`
- `min_delay` must be less than or equal to `max_delay`
- `timeout` must not be zero

## Implementation notes

The application builds a shared `AppState` containing:

- in-memory `ArticleStore`
- logger
- Prometheus metrics registry
- metrics collector

The API routes are composed dynamically and wrapped with:

- OpenTelemetry tracing middleware
- optional fault-injection middleware

## Summary

`simple-api` is a small Rust test API for articles with built-in observability and fault simulation. It is well suited for gateway, proxy, telemetry, and resiliency experiments.
