# Galaxy API Documentation

The Galaxy control system can integrate several components:

* Components are independent units fullfilling certain tasks
* Components can be launched
* Components can react to messages
* Components can exchange messages and data

## Overview

Messages sent to the Galaxy controller must adhere to the following general JSON structure:

```yaml
{
  "type": "json_command",
  "name": "component_name",
  "timestamp": "time string",
  "payload": {}
}
```
Here **_type_** specifies if the message is for a component or other not. The component to receive the message is specified by **name**. Only the payload it forwarded to the specified component. Components are free to implement there own payload structure, however, the following general structure is recommended: 

```yaml
{
  "cmd": "component_command",
  "msg_id": "unique id",
  "properties": {},
  "reply_req": {},
  "meta": {}
}
```

## Starting and managing a new component

### handling components
* launch component
* close component
* status component
* list active components

### boot configuration
* boot configuration
* store wasm component
* store boot configuration
* get boot configuration
* reboot system

## 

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
