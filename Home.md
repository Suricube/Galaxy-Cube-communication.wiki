# Galaxy API Documentation

## Overview


## Starting and managing a new component

The Galaxy control system can integrate several components:

* Components are independent units fullfilling certain tasks
* Components can be launched
* Components can react to messages
* Components can exchange messages and data

## 
```yaml
{
    "cmd": "json_command",
    "name": "ASG0",
    "payload": {}
}
```
### List all components
```yaml
{
  "cmd": "json_command",
  "name": "comp_manager",
  "payload": {
    "cmd": "list"
  }
}
```

Reply
```yaml
{
  "cmd": "json_command",
  "name": "comp_manager",
  "payload": {
    "cmd": "list",
    "components": [
      {
        "class": "analog_section",
        "description": "generates an analog output signal from sections",
        "version": "0.1.0",
        "requirements": "ddddd"
      }
    ]
  }
}
```

### Launch new component
```yaml
{
  "cmd": "json_command",
  "name": "comp_manager",
  "payload": {
    "cmd": "new",
    "properties": {
      "type": "wasm/rust",
      "path": "dddd",
      "name": "component name",
      "class": "unique class identifier",
      "wasm_string": "base64"
    }
  }
}
```
