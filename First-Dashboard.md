# Creating Your First Dashboard

This guide will walk you through creating your first DataDog dashboard using the DataDog Dashboard Deployer.

## Prerequisites

- DataDog Dashboard Deployer installed
- DataDog API and Application keys configured
- Basic understanding of YAML configuration

## Quick Start

1. Create a configuration file `dashboard.yaml`:

```yaml
version: "1.0"
dashboards:
  - name: "My First Dashboard"
    description: "Basic system metrics dashboard"
    widgets:
      - title: "CPU Usage"
        type: "timeseries"
        query: "avg:system.cpu.user{*}"
      - title: "Memory Usage"
        type: "timeseries"
        query: "avg:system.mem.used{*}"
```

2. Deploy the dashboard:

```bash
datadog-dashboard-deploy dashboard.yaml
```

## Understanding the Configuration

- `version`: Specifies the configuration format version
- `dashboards`: List of dashboards to deploy
- `widgets`: List of widgets in each dashboard

## Next Steps

- Check out more [Dashboard Examples](Dashboard-Examples)
- Learn about [Configuration Options](Configuration-Guide)
- Explore [Advanced Features](Templating-Guide)
