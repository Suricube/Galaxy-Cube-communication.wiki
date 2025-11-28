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
Here **_type_** specifies for what layer the message is intended. The following values are supported: **component**, **boot**, **resources**, and **streams**. The component to receive the message is specified by **name**. Only the payload it forwarded to the specified component. Components are free to implement there own payload structure, however, the following general structure is recommended: 

```yaml
{
  "cmd": "component_command",
  "msg_id": "unique id",
  "properties": {},
  "reply_req": {},
  "meta": {}
}
```

## Boot configuration file

```yaml
{
  "version": "0.0.1",
  "comm_sockets": [
    {
      "name": "http server",
      "type": "http",
      "properties": {
        "port": 8080,
        "route": "/index.thml"
      }
    },
    {
      "name": "galaxy ws commands",
      "type": "ws",
      "properties": {
        "port": 8081
      }
    },
    {
      "name": "galaxy mqtt commands",
      "type": "mqtt",
      "properties": {
        "port": 1883,
        "ip": "192.168.1.1",
        "topic": "embedded",
        "subscriptions": [
          "ui"
        ]
      }
    }
  ],
  "streams": [
    {
      "name": "analog",
      "type": "ws",
      "properties": {}
    }
  ],
  "fpga": {
    "bit_file": "section",
    "properties": {}
  },
  "components": "filename",
  "boot_props": {}
}
```
### Boot components configuration file

```yaml
{
  "version": "0.0.1",
  "name": "digital and analog section generator",
  "description": "generation output signals from sections",
  "components": [
    {
      "name": "SAG_0",
      "module": "analog_section",
      "version": "0.0.1",
      "config": {},
      "dependencies": {}
    },
    {
      "name": "SAG_1",
      "module": "analog_section",
      "version": "0.0.1",
      "config": {},
      "dependencies": {}
    },
    {
      "name": "SDG_0",
      "module": "digital_section",
      "version": "0.0.1",
      "config": {},
      "dependencies": {}
    },
    {
      "name": "GPIO",
      "module": "gpio_section",
      "version": "0.0.1",
      "config": {},
      "dependencies": {}
    }
  ]
}
```

## Starting and managing a new component

### handling components
* launch_component
* close_component
* status_component
* store_component
* list_all_stored_components
* list_active_components

### boot configuration
* get_boot_configuration
* store_boot_configuration
* reboot_system
* list_streams
* list_sockets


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
