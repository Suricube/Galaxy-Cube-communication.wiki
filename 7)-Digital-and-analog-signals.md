Generation of digital and analog signal by the section generator

# Digital

# Analog

```yaml
{
  "cmd": "set",
  "properties": {
    "sections": [
      {"yl": 0,"yr": 1,"dl": 1,"dr": 1,"duration": {"ticks": 100}},
      {"yl": 1,"yr": 0,"dl": -1,"dr": -1,"duration": {"ticks": 100}}
    ],
    "order": [
      {"index": 0,"transition": "continuous"},
      {"index": 1,"transition": "continuous"},
      {"index": 0,"transition": "continuous"}
    ],
    "repetitions": "infinite"
  }
}
```

# Generator

```yaml
{
  "cmd": "start/stop",
  "properties": {}
}
```

