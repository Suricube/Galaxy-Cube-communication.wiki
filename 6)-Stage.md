A stage component encapsulating communication with linear and circular axis. The stage api abstracts the specific stage implementation and exposes a few high level messages for the communication with the stage. The full stage configuration can be retrieved with the **getconfig** command. 






# Configuration of stage
Upon recieving a **getconfig** command, the embedded system replies the full configuration for each axis, including postision and speed values, limits, and the status. Status can take the values: **initilizing**, **idle**, **stopped**, **referencing**, and **error**.

```yaml
{
  "cmd": "config",
  "properties": [
    {
      "name": "x",
      "axistype": "linear",
      "pos": {"value": 0,"min": -100,"max": 100,"step": 0.1},
      "speed": {"value": 100,"min": 0,"max": 1000,"step": 1},
      "status": "initilizing"
    },
    {
      "name": "y",
      "axistype": "linear",
      "pos": {"value": 1011,"min": -100,"max": 100,"step": 0.1},
      "speed": {"value": 100,"min": 0,"max": 1000,"step": 1},
      "status": "initilizing"
    }
  ]
}
```

# Updating state 

Message sent from the embedded system to update the position values and status of each axis. This message is either sent automatically by the embedded system when **streaming** is enable for certain axis or it is the reply to the **getupdate** command.

```yaml
{
  "cmd": "update",
  "properties": [
    {"name": "x","value": 0,"status": "running"},
    {"name": "y","value": 1011,"status": "running"}
  ]
}
```
# Get configuration

Instructs the embedded system to send the stage configuration including limits for position and speed.

```yaml
{
  "cmd": "getconfig",
  "properties": {}
}
```

# Get update

Instructs the embedded system to send current postion and status information.

```yaml
{
  "cmd": "getupdate",
  "properties": {}
}
```

# Stop

Stops all axis from moving.

```yaml
{
  "cmd": "stop",
  "properties": {}
}
```

# Set speed

The speed of each axis can be altered by the **setspeed** commmand. Axis not mentioned by name in the properties array are ignored. 

```yaml
{
  "cmd": "setspeed",
  "properties": [
    {"name": "x","value": 101},
    {"name": "y","value": 1011}
  ]
}
```


# Move absolute

Instructs each mentioned axis to move to a specific position. Values will be coarsed to match the allow range parameters.

```yaml
{
  "cmd": "moveabs",
  "properties": [
    {"name": "x","value": 101},
    {"name": "y","value": 1011}
  ]
}
```

# Move relative 

Moves the specified axis relative from the current position by the amount given by value.
```yaml
{
  "cmd": "moverel",
  "properties": [
    {"name": "x","value": 101},
    {"name": "y","value": 1011}
  ]
}
```

# Enable/disable streaming of position

The embedded system can send updates of stage positions automatically to the UI on regular intervalls. The streaming feature can be enabled or disenabled for each axis individually. Enabled axis will send the **update** message above to the callees.

```yaml
{
  "cmd": "setstream",
  "properties": [
    {"name": "x","state": true},
    {"name": "y","state": false}
  ]
}
```



