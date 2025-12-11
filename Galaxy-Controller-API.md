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
