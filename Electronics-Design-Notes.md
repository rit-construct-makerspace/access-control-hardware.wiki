# System-Wide Standards

## Unique Identification

There are 2 ways to identify the components that make up an ACS deployment;

First, the Switch has a identification pin. This pin is grounded through a 1% or better resistor, with a value determined by the switch type. This allows the Core to identify what Switch it is connected to. The values of these resistors are noted below in their respective sections.

Second, all discrete components of the ACS have a Dallas DS18B20 or comparable OneWire temperature sensor. In addition to their primary use of monitoring temperature, this provides each component with a globally unique 64 bit identifier. 

Both of these can optionally be monitored to ensure the intended deployment of a system, and that no components have been swapped or tampered with.

## Connection Standard

All switches, and any other devices that connect to ACS, must comply to a standard. Components that connect in ACS must do so only through a single standard DE9 connector. All devices are intended to use a female DE9 connector, so male-to-male cables are used to connect them. The pins in these connections are straight through. All pins must have up to 2kV ESD HBM protections guaranteed by all devices. 

The pinout is as follows;
1. NOHP: Signal indicating the Switch should be opened. 5v logic level, source needs to drive and sink at least 20mA on this line. Switches and other devices are permitted to use up to 15mA of this drive strength.
2. TEMP: OneWire bus, intended primarily for temperature sensors. Pulled up to 3.3v at the Core. 
3. Ground. All components of ACS must have a shared ground reference, unless otherwise not permitted for compliance with another standard.
4. Power: 5v power for system. Any power-providing device in ACS must be able to source at least 400mA on this pin. All power-consuming devices should be built assuming 200mA max available. Any power-providing device must have reverse-polarity protection on this pin, such as a diode, allowing multiple power-providing devices in the same ACS deployment. All power-providing devices must have active current-limiting and perpetual short-to-ground protection on this pin. The active current limiting can be programmed to engage anywhere between 450 and 1500mA. All power-consuming devices must have active currnet-limiting and perpetual short-to-ground protection on this pin. The current limiting can be programmed as no more than 500mA. 