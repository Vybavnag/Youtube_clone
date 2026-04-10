# Observability Bundle

Generated for: **https://github.com/Vybavnag/Youtube_clone**
Environment: **prod**
Language: **python**

Detected frameworks: express, react, nextjs

## Summary

- **1** services instrumented
- **0** metrics recommended
- **0** dashboard widgets (cloudwatch)
- **0** alert rules (cloudwatch)

## Contents

| Path | Description |
|------|-------------|
| `metrics-recommendations.json` | Recommended CloudWatch metrics per service |
| `dashboard.json` | Cloudwatch dashboard definition |
| `alerts.json` | Cloudwatch alert rules |
| `instrumentation/` | Per-service OTel setup code |
| `otel-collector-config.yaml` | OpenTelemetry Collector configuration |
| `docker-compose.otel.yaml` | Docker Compose with OTel Collector sidecar |

## How to Apply

1. Copy the `observability/` folder into your project root
2. Install dependencies listed in each service's `README.md`
3. Import and call the telemetry setup in your application entry point
4. Start the OTel Collector: `docker-compose -f docker-compose.otel.yaml up -d`
5. Deploy and verify traces/metrics in your monitoring backend

## Next Steps

- Review and customize alert thresholds for your workload
- Import the dashboard JSON into your monitoring tool
- Add custom spans for business-critical operations
