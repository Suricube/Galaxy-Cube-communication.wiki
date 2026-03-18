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

* deploy wasm component from URL

Instructs the controller to deploy a new wasm component and its configuration file under **name** identifier from URL repo.
```yaml
{
  "type": "manager",
  "name": "notneeded",
  "timestamp": "2025-12-31T23:59:60Z",
  "payload": {
    "cmd": "component_launch",
    "properties": {
      "actor_name_id": "stage",
      "ui_info":["components/settings/stagexy","components/navigation/stagexy"],
      "wasmfile_path": {
        "from_url": {
          "wasm_url": "https://api.github.com/repos/Suricube/Galaxy-Components/git/blobs/4e50ac6615eda16c7437927d5937a694fcfca3c0",
          "config_url": "https://api.github.com/repos/Suricube/Galaxy-Components/git/blobs/37880ed813ec842b8827b67c8128ba814b0056d2"
        }
      },
      "msg_id": "unique id",
      "reply_req": null,
      "meta": {}
    }
  }
}
```


* launch_component

Instructs the controller to launch a new component with **name** identifier.
```yaml
{
  "cmd": "manager",
  "name": "",
  "payload": {
    "cmd": "launchcomponent",
    "properties":{
      "type":"wasm/rust",
      "name":"name of local wasm/rust file including version",
    }
  }
}
```
* close_component

```yaml
{
  "cmd": "manager",
  "name": "",
  "payload": {
    "cmd": "closecomponent",
    "properties":{}
  }
}
```

* status_component
```yaml
{
  "cmd": "manager",
  "name": "",
  "payload": {
    "cmd": "statuscomponent",
    "properties":{}
  }
}
```
Reply:
```yaml
{
  "cmd": "manager",
  "name": "",
  "payload": {
    "cmd": "statuscomponent",
    "properties":{
      "comp_state":"idle/running/stopped"
    }
  }
}
```

* Store wasm on disc

Store component file on disc
```yaml
{
  "cmd": "manager",
  "name": "",
  "payload": {
    "cmd": "storewasm",
    "properties":{
      "name":"name of local wasm/rust file including version",
      "wasm":"base64 encoded wasm binary",
      "overwrite":true/false,
    }
  }
}
```

* Delete component file on disc

Store wasm file on disc
```yaml
{
  "cmd": "manager",
  "name": "",
  "payload": {
    "cmd": "deletecompfile",
    "properties":{
      "name":"name of local wasm/rust file including version",
    }
  }
}
```
* list all local components

The galaxy conroller implements a generic plugin structure for components and they can be instantiated dynamically. A list of all components stored on the embedded controller can be retrieved by the following JSON:
```yaml
{
  "cmd": "manager",
  "name": "",
  "payload": {
    "cmd": "liststoredcomponents"
  }
}
```
The system will reply with
```yaml
{
  "cmd": "manager",
  "name": "",
  "payload": {
    "cmd": "storedcomponents",
    "properties": {
      "components": [
        {
          "name": "unique identifier of component",
          "type": "unique class name",
          "version":"0.0.1",
          "status": "idle/running/stopped"
        }
      ]
    }
  }
}
```


* list all active components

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
    "cmd": "activecomponents",
    "properties": {
      "components": [
        {
          "name": "unique identifier of component",
          "type": "unique class name",
          "version":"0.0.1",
          "status": "idle/running/stopped"
        }
      ]
    }
  }
}
```
Here **name** is a unique identifies of the component (used to forward messages to the components, see below) and the specific type of the component is specified by the "type" tag. Multiple components of the same type can be active as long their name identifiers are unique. Components can exists in multiple states: idle,running, or stopped. In the idle and stopped case, the component will not process any messages. The running state indicates that the component is ready to process messages. Advancing components between the states is performed by the manager sub-sytem.


