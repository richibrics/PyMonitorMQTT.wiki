PyMonitorMQTT has a lot of sensors that you can choose to enable/disable or pass options to.

Each sensor must be placed in the 'sensors' list in the `configuration.yaml` file:

```
sensors:
  - Sensor1
  - Sensor2
  - Sensor3
```

To pass options to a Sensor, follow this example:

```
I want to set a custom_topic for the Screenshot sensor to receive the screen picture to a specific topic (test_topic/myphoto):

sensors:
  - Sensor1
  - Screenshot:
        custom_topics: 
          - test_topic/myphoto
  - Sensor2
  - Sensor3

```

As you can see you must place ':' after the sensor name and in the next line write (as dict) the option name followed by ':' and the value.

*You can find the possible options for sensors and commands in the appropriate page*