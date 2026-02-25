A stage component encapsulating communication with linear and circular axis.

# Configuration of stage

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

```yaml
{
  "cmd": "update",
  "properties": [
    {"name": "x","value": 0,"status": "running"},
    {"name": "y","value": 1011,"status": "running"}
  ]
}
```


# Set speed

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



```yaml
{
  "cmd": "setstream",
  "properties": [
    {"name": "x","state": true},
    {"name": "y","state": false}
  ]
}
```



