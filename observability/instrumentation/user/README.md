# Instrumentation: user

**Language:** python

## Environment Variables

- `OTEL_SERVICE_NAME=user`
- `OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317`
- `OTEL_TRACES_EXPORTER=otlp`
- `OTEL_METRICS_EXPORTER=otlp`
- `OTEL_LOG_LEVEL=info`

## Dependencies

- `opentelemetry-api`
- `opentelemetry-sdk`
- `opentelemetry-exporter-otlp-proto-grpc`
- `opentelemetry-instrumentation-fastapi`
- `opentelemetry-instrumentation-httpx`

## Dockerfile Addition

```dockerfile
# Add to Dockerfile
RUN pip install opentelemetry-api opentelemetry-sdk \
    opentelemetry-exporter-otlp-proto-grpc \
    opentelemetry-instrumentation-fastapi \
    opentelemetry-instrumentation-httpx
```

## Notes

Call configure_telemetry(app) in your FastAPI/Flask startup.
