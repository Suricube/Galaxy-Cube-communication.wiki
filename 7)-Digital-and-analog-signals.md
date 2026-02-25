Generation of digital and analog signal by the section generator

# Digital

```yaml
{
  "cmd": "set",
  "properties": {
    "sections": [
      {"value":false,"duration": {"ticks": 100}},
      {"value":true,"duration": {"ticks": 100}}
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

```yaml
{
  "cmd": "set",
  "properties": {
    "select_signal_generator": {
      "input_signal_generator_type": "input_signal_generator_index"
    },
    "select_pulse_type": "pulse_at_section",
    "pulse_divider_value": 0,
    "pulse_delayer": 0,
    "pulse_width": 2000,
    "flags": 0
  }
}
```


```yaml
{
  "cmd": "set",
  "properties": {
    "up_shifting": 0,
    "down_shifting": 1,
    "clocks_per_cycle": 2,
    "fpga_clock_freq": 124998749,
    "a": 0.00015,
    "b": -5,
    "repetitions": "infinite",
    "trigger_module_selection": 255,
    "driver_selection": 3,
    "SLICE_STARTING_BYTE": 0,
    "ORDER_STARTING_BYTE": 400
  }
}
```

