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
  "type": "sub-system",
  "name": "component_name",
  "timestamp": "time string",
  "payload": {}
}
```
Here **_type_** specifies for what sub-system the message is intended. The following values are supported: **component**, **manager**, **resources**, and **streams**. While the components perform the lion-share of the workload, the manager sub-system configures what components are active. Sub-systems are uniquely specified by the type and name. The payload is sub-system specific and the sub-system is entirely responsible for processing it, including error response. Sub-systems are free to implement there own specific payload structure, however, the following general layout is recommended: 

```yaml
{
  "cmd": "component_command",
  "msg_id": "unique id",
  "properties": {},
  "reply_req": {},
  "meta": {}
}
```
Here the **properties** field will depend and the specific **cmd**. A unique message identifier can be added to the payload for the API to assign reply messages to API calls. This can be used to implement async programming patterns. **meta** and **reply_req** are optional fields. Any description and additional information that will not affect the system can be stored in **meta**, which will not be processed. How the system replies to the message can be specified by the **reply_req** field.    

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
****      "module": "gpio_section",
      "version": "0.0.1",
      "config": {},
      "dependencies": {}
    }
  ]
}
```

## Managing components

Starting, handling message exchanges and stopping components is performed by the **manager** actor. Messages need to comply to the following general structure:
```yaml
{
  "type": "manager",
  "name": "_ignored_",
  "payload": {
    "cmd": "_command_",
    "properties":{_command specific JSON data_},
    "msg_id":" _unique string to identify the message, can be empty string_",
    "replyreq":{_JSON structure specifying the requested reply data_}
  }
}
```
While the **cmd** field is strictly needed, the **properties** structure will depend on the specific command. If specified, the **msg_id** string is added to the reply message of the system and can be used the the API to implement async programming patterns.

Messages that do not comply with the above structure will result in not change the state of the system and the reply message indicates the error. If a **msg_id** is present in the message at the proper position and can be extracted from the JSON, the identifier will be added to the error message.

### handling and maintaining components

* launch_component

The galaxy conroller implements a generic plugin structure for components and they can be instantiated dynamically. A list of active components can be retrieved by the following JSON:
```yaml
{
  "cmd": "manager",
  "name": "",
  "payload": {
    "cmd": "listactivecomponents"
  }
}
```
The system will reply with
```yaml
{
  "cmd": "manager",
  "name": "",
  "payload": {
    "cmd": "listactivecomponents",
    "properties": {
      "components": [
        {
          "name": "unique identifier of component",
          "type": "unique class name",
          "status": "idle/running/stopped"
        }
      ]
    }
  }
}
```
Here **name** is a unique identifies of the component (used to forward messages to the components, see below) and the specific type of the component is specified by the "type" tag. Multiple components of the same type can be active as long their name identifiers are unique. Components can exists in multiple states: idle,running, or stopped. In the idle and stopped case, the component will not process any messages. The running state indicates that the component is ready to process messages. Advancing components between the states is performed by the manager sub-sytem.



* close_component
* status_component
* store_component
* list_all_stored_components
* list_active_components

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


### boot configuration
* get_boot_configuration
* store_boot_configuration
* reboot_system
* list_streams
* list_sockets


### List all components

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
