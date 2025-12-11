### boot configuration
* get_boot_configuration
* store_boot_configuration
* reboot_system
* list_streams
* list_sockets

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
