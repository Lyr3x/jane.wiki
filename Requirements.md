# Requirements
## Hardware components
To build your own Jane you need the following hardware components.<br/>
This requirements list is for a single IR-Emitter setup:

- Raspberry Pi (Rev A/B/B+) - **Raspberry Pi 2 is not tested yet, but should work**
- eurocard and/or plugboard
- 1x IR-Emitter - TSAL 6200
- 1x IR-Receiver - TSOP4838
- 1x 1 kOhm Resistor 1/4W
- 1x 100 Ohm Resistor 1/4W
- 1x bipolar Transistor NPN - BC547C

### Optional
- WiFi-stick recommended for more flexibility
- Raspberry Pi case for better protection

## Software
The Jane brain is not a single program. Its a combination of own scripts and third party software packages. <br/>
The following packages are required:

- LIRC
- Ruby >= 2.1.x + rubygems (using bundler)
- wiringPi
