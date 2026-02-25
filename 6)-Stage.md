A stage component encapsulating communication with linear and circular axis.

{
  "cmd": "config",
  "properties": [
    {
      "name": "x",
      "axistype": "linear",
      "pos": {
        "value": 0,
        "min": -100,
        "max": 100,
        "step": 0.1
      },
      "speed": {
        "value": 100,
        "min": 0,
        "max": 1000,
        "step": 1
      },
      "status": "initilizing"
    },
    {
      "name": "y",
      "axistype": "linear",
      "pos": {
        "value": 1011,
        "min": -100,
        "max": 100,
        "step": 0.1
      },
      "speed": {
        "value": 100,
        "min": 0,
        "max": 1000,
        "step": 1
      },
      "status": "initilizing"
    }
  ]
}