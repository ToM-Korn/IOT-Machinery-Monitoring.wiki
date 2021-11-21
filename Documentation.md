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
At the output i used a power devider of to resistors with 470 Ohm and 100 Ohm. 
It worked but when the switch is on the power over the Resistors is to much... 

I changed the resistors to 47 kOhm and 10 kOhm -> switched the overall power consumption is then 7 mA -> closed it is 5 mA

The output from the Sensor is 19 Volt. At the outpoint of the Divider the Voltage is appx. 3.8 Volt which is perfectly suitable for a optocoppler to the ESP Dev Board. 

## Reading a Value from a Sensor through a GPIO

## Sending the Value over Wifi to a IOT Platform using MQTT
