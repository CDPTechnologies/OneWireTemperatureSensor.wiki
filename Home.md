![](https://camo.githubusercontent.com/e05b4c0c69e2f430f6f3ce60e57c60a8a49fb4db/687474703a2f2f63647073747564696f2e636f6d2f5573657266696c65732f55706c6f61642f696d616765732f6c6f676f2e706e67)

# Introduction
The goal of this project is to serve as an example for how you can use the [OneWireIO library](https://github.com/CDPTechnologies/OneWireIO) to read sensor values off of sensors using the [1-Wire protocol](https://en.wikipedia.org/wiki/1-Wire).

This is a preview of what the OneWireTemperatureSensor GUI looks like:


<img src="https://github.com/CDPTechnologies/OneWireTemperatureSensor/raw/master/img/20180118_131453.jpg" width="800" />

# Connecting Sensors and Configuring the Application
OneWireIO uses the Raspberry Pi [1-WIRE bus interface](https://pinout.xyz/pinout/1_wire#). You need to enable the interface by adding the following line to Raspberry Pi `/boot/config.txt` file, before rebooting your Pi:     

`dtoverlay=w1-gpio,gpiopin=x`

, where `x` is is GPIO number used to connect the sensors.

The OneWireTemperatureSensor app is can be read unlimited number of sensors from the Raspberry Pi 1-WIRE bus.
Temperature sensors should be connected to Raspberry Pi like is shown in the following diagram:
<img src="https://github.com/CDPTechnologies/OneWireTemperatureSensor/raw/master/img/diagram.png" width="800" />

Here you can see the photo example how the sensors are connected using test breadboard:

<img src="https://github.com/CDPTechnologies/OneWireTemperatureSensor/raw/master/img/20180118_131550.jpg" width="800" />

After all sensors connected and you should list the sensors that your Raspberry Pi has discovered via all 1-Wire buses, using command
`ls /sys/bus/w1/devices/`, like is shown in the example screenshot:
<img src="https://github.com/CDPTechnologies/OneWireTemperatureSensor/raw/master/img/pi_get_sensorid.png" width="800" />

Listed SensorId-s should be configured to the DashboardApp.OneWireIOServer component to OneWireSensor1 and OneWireSensor2, like is shown in the example screenshot:
<img src="https://github.com/CDPTechnologies/OneWireTemperatureSensor/raw/master/img/configuring_sensorid.png" width="800" />


