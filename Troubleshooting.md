## Configure logging

To set up more verbose logging add following lines to configuration.yaml

```yaml
logger:
  default: warn
  logs:
    custom_components.wibeee: debug
```

Possible log levels: `info`, `debug`, `warn`, `error`, `critical`.