## Configure logging

To set up the logger for this custom component add following lines to configuration.yaml

```yaml
logger:
  default: warn
  logs:
    custom_components.wibeee: info
    custom_components.wibeee.api: info
    custom_components.wibeee.nest: info
```

Possible log levels: `info`, `debug`, `warn`, `error`, `critical`.