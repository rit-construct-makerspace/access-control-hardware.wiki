# System-Wide Standards

## System Assumptions

The system was originally designed and intended to be made of one Core and one Switch, but there are situations where more than one Switch or some other accessory may be needed. In these scenarios, only one Core can be used at once. These are multiple signals in an ACS deployment that are intended to come from or go to a single source, adding multiple cores would be too complex. Furthermore, ACS deployments make no checks that the proper number of power providers are there for all power consumers to operate properly. Devices are designed to fail gracefully in such situations, but it is on the person deploying the system to ensure there is enough power available for all consumers. 

## Unique Identification

There are 2 ways to identify the components that make up an ACS deployment;

First, the Switch has a identification pin. This pin is grounded through a 1% or better resistor, with a value determined by the switch type. This allows the Core to identify what Switch it is connected to. The values of these resistors are noted below in their respective sections.

Second, all discrete components of the ACS have a Dallas DS18B20 or comparable OneWire temperature sensor. In addition to their primary use of monitoring temperature, this provides each component with a globally unique 64 bit identifier. 

Both of these can optionally be monitored to ensure the intended deployment of a system, and that no components have been swapped or tampered with.

## Connection Standard

All switches, and any other devices that connect to ACS, must comply to a connector standard. Components that connect in ACS must do so only through a single standard DE9 connector. No device, except for special signal splitters or "inline" devices, are allowed to have more than one DE9 connector. All devices are intended to use a female DE9 connector, so male-to-male cables are used to connect them. The pins in these connections are straight through (e.g. Core pin 1 to Switch pin 1). All pins must have up to 2kV ESD HBM protections guaranteed by all devices. 

The pinout is as follows;
1. NOHP: Signal indicating the Switch should be opened. Specified as a 5v logic level, but high is actually referenced to the Core's input power at the power pin (pin 4). Source needs to drive and sink at least 20mA on this line. Switches and other devices are permitted to use up to 10mA of this drive strength. Signal is normally open, meaning it is drive high when the equipment should be on. All components must be designed to return to an open state when this pin is floating.
2. TEMP: OneWire bus, intended primarily for temperature sensors. Pulled up to 3.3v at the Core. 
3. Ground: All components of ACS must have a shared ground reference, unless otherwise not permitted for compliance with another standard.
4. Power: 5v power for system. See the "Power Standards" section below for more information. 
5. Ground: All components of ACS must have a shared ground reference, unless otherwise not permitted for compliance with another standard.
6. Identification: All devices except the Core are required to have a 1% tolerance resistance connection between this pin and ground to identify its type to the Core. 
7. Interrupt: Allows devices in an ACS deployment to notify the Core, by pulling this pin low. There is no standard for what pulling this pin low entails, although it can only be pulled low by devices that can somehow receive an acknowledgement from the Core and clear the interrupt. The Core pulls this pin up to a logic level that can be anywhere between 1.8 and 5 volts, and any other device cannot pull this pin up. 
8. Reserved: This pin is reserved for future use. It should be left disconnected if not used. Assume it is a push-pull, 3.3v logic level digital pin.
9. Reserved: This pin is reserved for future use. It should be left disconnected if not used. Assume it is a push-pull, 3.3v logic level digital pin.

## Power Standards

ACS deployments are intended to harvest their needed power from one of the Switch devices, which will then share it with the Core and any other power-consuming devices. System power is a nominal 5v rail. Any device with access to a non-limited (i.e. not a battery, generator, etc.) external power source must make power available as a power-providing device. The following specifications dictate the design of power consumers and providers. 

### Power Providers
* Must be able to supply at least 400mA continuously at the DE9, without voltage going more than 500mV below or 200mV above nominal. This stability must be ensured at all loads from 0mA to maximum output. 
* Must implement reverse-polarity-protection on the power output, such as a diode, allowing other power-sourcing devices to be connected without interference.
* Must provide active current limiting on this pin, to respond to short circuits elsewhere in the system without the provider itself losing power. This current limit can be set anywhere between 450 and 1500mA nominal. This active current limiting must be able to withstand perpetual short-to-ground scenarios, and return to normal operation within 5 seconds of the short being removed. 

### Power Consumers
* Must be designed to consume no more than 300mA from the ACS system.
* Must operate up to 1V below nominal, and up to 500mV above nominal input voltage.
* Must integrate active current limiting, with the same short-to-ground and recovery criteria of a power provider. The current limit for consumers must be set at no more than 400mA. 

# Specific Component Details

## Core

### Network MCU

The Core is built around an ESP32 S2. The S2 was originally chosen for its ability to act as a USB host, when the plan was to integrate a magstripe reader. The component was kept since it is a good overall network-capable MCU, widely available in a small-form-factor module for a reasonable cost. It also reduces BOM cost by having so many components integrated (RAM, flash, oscillator, etc.). Lastly, ACS was designed to be open-source and modification-friendly. The ESP32 is the most widely-used wireless MCU by hobbyists and in makerspaces where you'd expect this system to be deployed. Perhaps a multi-core ESP32 would have been a better idea, to eliminate the current 2-MCU design in use. Furthermore, Bluetooth may have been useful as a secondary peer-to-peer network option, which the S2 does not support. 

### Frontend MCU

To ensure a good user experience, any interactions with the local user are managed by a secondary MCU, in the most recent version (V2.3.2 as of writing) this was an AtTiny 1616. This is responsible for detecting cards, controlling the switch, driving the status LED, reading the key switch/button, etc., and communicating back to the ESP32 via UART. This allows the ESP32 to be as inefficient and blocking as it wants/needs (leading to much simpler code to write, debug, share, etc.), without having a negative impact on the user experience. 

### Frontend Electromechanical

There are 2 electromechanical components of the Core that are not directly mounted to the PCB; the button and the key switch. 

The keys witch is a 