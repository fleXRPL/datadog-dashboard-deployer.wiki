# CLI Reference

Complete reference for the DataDog Dashboard Deployer command-line interface.

## Command Overview

```bash
datadog-dashboard-deploy [OPTIONS] CONFIG_FILE
```

## Global Options

- `--version`: Show the version and exit
- `--help`: Show help message and exit

## Commands

### Deploy Command

Deploy dashboards from a configuration file:

```bash
datadog-dashboard-deploy CONFIG_FILE [OPTIONS]
```

#### Options

- `--dry-run`: Validate configuration without deploying
- `--verbose, -v`: Enable verbose logging
- `--site`: Specify DataDog site (e.g., datadoghq.com)

### Validate Command

Validate a dashboard configuration file:

```bash
datadog-dashboard-deploy validate CONFIG_FILE
```

## Environment Variables

Required variables:

- `DATADOG_API_KEY`: Your DataDog API key
- `DATADOG_APP_KEY`: Your DataDog Application key

Optional variables:

- `DATADOG_SITE`: DataDog site (default: datadoghq.com)
- `DATADOG_LOG_LEVEL`: Logging level (default: INFO)

## Examples

### Basic Usage

```bash
# Deploy dashboards
datadog-dashboard-deploy config/dashboard.yaml

# Validate configuration
datadog-dashboard-deploy validate config/dashboard.yaml

# Dry run
datadog-dashboard-deploy --dry-run config/dashboard.yaml

# Verbose output
datadog-dashboard-deploy -v config/dashboard.yaml
```

### Advanced Usage

```bash
# Deploy to EU site
datadog-dashboard-deploy --site datadoghq.eu config/dashboard.yaml

# Multiple options
datadog-dashboard-deploy --dry-run -v config/dashboard.yaml
```

## Exit Codes

- `0`: Success
- `1`: Error (invalid configuration, API error, etc.)

## Error Handling

Common error scenarios and solutions:

1. **Missing Credentials**

   ```bash
   Error: Missing required environment variables: DATADOG_API_KEY, DATADOG_APP_KEY
   ```

   Solution: Set the required environment variables

2. **Invalid Configuration**

   ```bash
   Error: Configuration validation failed: Missing required field 'widgets'
   ```

   Solution: Check configuration against schema

3. **API Errors**

   ```bash
   Error: Failed to create dashboard: API returned 403
   ```

   Solution: Verify API credentials and permissions

## Related Resources

- [Configuration Guide](Configuration-Guide)
- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
