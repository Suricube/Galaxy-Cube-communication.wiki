Once a component is launched, initilized and in a "running" state, the internal state of the component can be altered by sending it JSON message: 
```yaml
{
    "type": "component",
    "name": "_name-of-component_",
    "payload": {
    "cmd": "_command_",
    "properties":{_command specific JSON data_},
    "msg_id":" _unique string to identify the message, can be empty string_",
    "version":"0.1.0",
    "reply_req":{_JSON structure specifying the requested reply data_},
    "meta":{
        "description":"some text here, not used by the component"
        }
    }
}
```
Here the **type** field indicates that the message is intented for the component with specified by the **name** field. The system manager will try to forward the payload of the message to the component. If a component with the specified name is not present, an error message (including the msg_id, if supplied) is returened.

The component only processes the payload of the message and the **cmd** field indicates the specific task. Any data needed to fullfil this task is stored in the **properties** field. A **version** field might be supplied to ensure backwards compatibility with older version. The **msg_id** use included in the reply of the system to enable async interaction with the callee. What information is inclided in the reply of the system is specified py the **reply_req** structre. This can be component specific and range from no reply to a reply message including the full state and configuration of the component.

While components have fulll fexibility of implementing their messages, some general messages are usefull for all components:

## Get configuration of component

Queries the current configuration of the component specified by **name**.
```yaml
{
    "type": "component",
    "name": "_name-of-component_",
    "payload": {
        "cmd": "getconfig",
        "properties":{},
        "msg_id":" _unique string to identify the message, can be empty string_",
        "version":"0.1.0"
    }
}
```

The component will reply with
```yaml
{
    "type": "component",
    "name": "_name-of-component_",
    "payload": {
        "cmd": "config",
        "properties":{_fields-specifiying-current-state_},
        "config":{_additional-field-needed-for-configurations_},
        "msg_id":" _unique-identifier, if supplied with the getconfig message_",
        "version":"0.1.0"
    }
}
```
Here **properties** contains the data reflecting the current state and **config** includes additional data which might be needed to configure, for example, a user interface. The distinction between **properties** and **config** is best drawn by including in properties everything that can be altered from the outside, e.g. intensity of a certain laser. While **config** includes data that cannot be changed, e.g. name of all connected lasers.

## Get component state

Queries the current state of the component specified by **name**. All components have a **comp_state**, which is either "idle", "running" or "stopped", indicating that the component is unconfigure, operational, or has been stopped. Furthermore, the component can possess internal states specific to the component implementation.


```yaml
{
    "type": "component",
    "name": "_name-of-component_",
    "payload": {
        "cmd": "getstate",
        "properties":{},
        "msg_id":" _unique string to identify the message, can be empty string_",
        "version":"0.1.0"
    }
}
```

Component reply message:

```yaml
{
    "type": "component",
    "name": "_name-of-component_",
    "payload": {
        "cmd": "getstate",
        "properties":{
            "comp_state":"idle/running/stopped",
            "state":"different state of component"
            },
        "msg_id":" _unique string to identify the message, can be empty string_",
        "version":"0.1.0"
    }
}
```
