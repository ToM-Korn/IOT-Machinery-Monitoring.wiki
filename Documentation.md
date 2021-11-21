# ESP Dev Board and toolchain setup
I got myself a ESP Dev Board from Conrad.at [Espressif Entwicklungsboard](https://www.conrad.at/de/p/espressif-entwicklungsboard-esp32-devkitc-02d-f-2383841.html)

![Espressive Development Board ESP32](https://asset.conrad.com/media10/isa/160267/c1/-/de/002383841PI00/espressif-entwicklungsboard-esp32-devkitc-02d-f.jpg?x=480&y=480&format=jpg&ex=480&ey=480&align=center)

I installed the Toolchain on my Computer like described on the [getting started page](https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/get-started/index.html) from Espressif

I just didn't install the required python modules sytemwide but used a virtualenv and installed the modules in this with pip 

There were no problems in installing the toolchain. everything worked out smoothly and I got a correct feedback from the 'hello world' example that is installed at the end. 

# First steps
## Getting Wifi to Work 

## Testing the Proximity Switch 
I bought a standard inductive Sensor from Conrad [Inductive Proximity Switch](https://www.conrad.at/de/p/tru-components-induktiver-naeherungsschalter-m12-nicht-buendig-pnp-tc-9393060-2348265.html)

![Inductive Proximity Switch](https://asset.conrad.com/media10/isa/160267/c1/-/de/002348265PI00/tru-components-induktiver-naeherungsschalter-m12-nicht-buendig-pnp-tc-9393060.jpg?x=480&y=480&format=jpg&ex=480&ey=480&align=center)

I tested it using a standard laboratory constant voltage source and gathered the switching data with a oscilloscope. 

### Data Sheet
The connection is: Brown +, Blue -, Black OUT

From the Datasheet I cannot say if the the max electric load should not exceed 200 mA or if the Device uses up to 200 mA. For security I first test it with 100 mA and move up if it is not working.

I hooked the switch to 24 V (industrial standard) with a Resistor of 220 Ohm first. 
At the output i used a voltage divider of to resistors with 22 kOhm Ohm and 4,7 kOhm. 
This was just for testing. 

At a measured Voltage of 22 Volt comming from the sensor and the 22 kOhm Resistor we have a perfect 10 mA to attach a Optocoupler 4N35.
At the other side I connect the ESP Dev Board with GPIO 14 (because it fits well to the board) with Pull-up True to the Collector of the Optocoupler (PIN 5). 
The Emitter (PIN 4) is connected to ground. 
This follows in a Logic 0 everytime the Sensor connects. 
I do it so because the ESP only has pull up resistors for its IO's > [GPIO API for ESP32](https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/api-reference/peripherals/gpio.html)

## ESP System 
As i just found out I started with the RTOS system which seems to be a realtime multitaskting os configured for esp 

As it seems to take away a lot of coding and configuring ... I stay with it for now. Maybe I switch over to the non OS > IDF version then...

link to descripiton: [differences between RTOS and IDF on ESP32](https://bbs.espressif.com/viewtopic.php?t=838)

## Reading a Value from a Sensor through a GPIO

## Sending the Value over Wifi to a IOT Platform using MQTT
