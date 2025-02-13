# Directory
1. [Core](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#core)
2. [AC Power Switch](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#ac-power-switch)
3. [Contactor Switch](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#contactor-switch)
4. [USB Hub Switch](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#usb-hub-switch)
5. [Signal Relay Switch](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#signal-relay-switch)
6. [KMX Switch](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#kmx-switch)
7. [Expansion Card](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#Expansion-Card)
8. [Logic Connector](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#Logic-Connector)

# Core

## Overview

[Link to Github Repository](https://github.com/rit-construct-makerspace/access-control-hardware/tree/main/Core)

The Core is the heart of the Access Control System. One is deployed on every machine, and the hardware is also used as the sign in reader.

When deployed as an ACS Core, the core is responsible for reading the user's ID, verifying it with the server, and commanding the attached switching module to turn on the equipment if approved. It then monitors for the removal of the ID, and will shut down the machine. The state of the Core and the machine attached to it can be discerned by the status LED on the front of the Core, which also doubles as a help request button. This allows the user to summon shop staff when needed. Also on the front of the Core is a 3-position switch, allowing the system to swap between normal operation, a locked-on mode (essentially as if ACS was not on the machine) and a locked-off mode. 

There are two editions of the Core - a Lite Edition and the Full Edition. The Lite Edition is cheaper to produce and more resilient against parts shortages, but is missing some key features. Either one can perform the same core functionalities, though. The Full Edition, in addition to all the features of the Lite Edition, has;
* 10/100 Ethernet connection, with link and activity lights, and the ability to automatically swap between WiFi and Ethernet if desired.
* Integrated frontend programming interface, making software updates faster and easier (no need for external programmer, or to disassemble the Core).
* Integrated debugging serial interface for the frontend, to help diagnose technical issues more effectively. 
* USB Hub, to allow the preceding two features to be accessed through the same USB port on the back of the Core easily from a computer.

## Mechanical Changelog
### Oct 22 2024 for V2.3.2
* Added larger mounting holes to the base of the Core case design.
* Added 2 mounting plates for the Core, one that is flat and one that holds it up at a 10 degree angle. 
* Added optional break-away cover for ethernet jack, so that same case design can be used for Lite Edition and Full Edition.

## Hardware Changelog
### V2.3.2 - August 2024
* V2.3.2 is the first stable, public, widely-deployed version of the hardware. 

## Frontend Software Changelog
### V232-FE-250117
* New Features:
  * Changes to keyswitch overrides; The key switch can now be turned at any time to lock out the machine. The machine cannot be taken out of lockout or put into always-on mode without a "Valid ID" present. See below for more info.
  * "Valid ID" recognition - the backend now keeps a list of valid IDs, which are used when the network cannot be reached or for non-auth checks.
* Removed Features:
  * The button no longer needs to be pressed down for the keyswitch to work. 
  * The help button functionality was removed due to lack of use, and it being potentially the cause of the persistent "pink eye" bug.
### V232-FE-241017
* 241017 is the first stable, public, widely-deployed version of the frontend software.
* New Features:
  * Frontend can now report its firmware version to the backend for eventual reporting to the server
* Bug Fixes:
  * Potentially resolved "Pink Eye" bug that caused status LED to get stuck on pink/purple (as if the button was depressed)
  * Frontend now updates lighting cues to reflect if the backend has re-established a network connection
  * Fixed "seizure mode" rapidly flashing white light, caused by the system attempting to re-assert a bad network connection over and over.
  * Increased reliability of card detections. 
  * Key position now properly read on startup, so machine can be powered on into a locked-out or locked-on state.

## Backend Software Changelog
### V232-BE-240117
* New Features:
  * The backend now keeps a list of valid IDs that have unlocked the machine in the past. This list is referenced for changes to the keyswitch and for auth when there is no network connection.
* Bug Fixes:
  * Fixed a but where the system always reported session lengths as 0 in the "State Change" status update. 
### V232-BE-241017
* 241017 is the first stable, public, widely-deployed version of the backend software.
* New features:
  * Failure to reach server or lack of connection to WiFi can now be automatically corrected without intervention.
  * System now reports backend and frontend firmware version in status updates, along with hardware revision.
    * Currently, hardware revision must be manually hard-coded as code is uploaded. Investigating alternatives that are more reliable...
 * Bug Fixes:
  * System will now time out when attempting to read a card for too long, instead of waiting forever.

## TODO List
* Investigate more reliable mounting solution - peg and teardrop mounting currently not conducive to 3D printing
* Integrate NFC reader directly into PCB to eliminate assembly step, reduce cost. 
* Finish integrating sign in reader - mechanical design and software both missing
* Implement functionality on all DIP switches
* Test, write code for ethernet, auto-switching, etc.
* New software feature - key switch only works when device is unlocked. Means only approved users can key bypass machine.
* Related to above - keep offline list of users approved to use the equipment, reduces response time and allows systems to work without internet.
* Need to implement code for detecting switch type connected.
* Implement code to determine if the right number of devices are connected (via OneWire ID count).

# AC Power Switch

The AC power switch is the most common switch type, being used to interrupt an AC power connection to a device. It has a single NEMA 5-15R (standard North American outlet) grounded receptacle for plugging the device into, and an IEC-320-C14 (standard computer power cable) receptacle as the power inlet. There are 2 fuses on the board, one protecting the power output, and one protecting the internal circuitry. 

The switch is rated for continuous 15A connection, and is able to make/break connections in excess of 30A. The switch harvests some of the AC power on the input to power the ACS, it is rated to output a consistent 500mA at 5v, with a current-limiting output capable of surviving a perpetual short.

## Mechanical Changelog
### 2-13-25 for V2.1.1
* Added optional mounting bracket for better mounting the AC Power Switch
* Added optional plug bracket that stops the AC Power Switch from being unplugged and bypassed.
### 10-22-24 for V2.1.1
* Adapted case for new receptacle.
* Made case slightly larger to accommodate improperly-cut leads on THT parts.
* Made lip of parts slightly larger to make any slightly warped parts still viable.
* Reduced openings around ports and LEDs to reduce dust ingress.

## Hardware Changelog
### V2.1.1 - October 2024
* V2.1.1 is the first stable, public, widely-deployed version of the switch.
* Changed hard-to-source TE Connectivity 5-15R for a Qualtek one.
* Corrected part numbers for fuse holders to variant that is soldered, not the bundled one with a cap (allowing end-user to choose fuse type).
* Increased trace sizes for AC power passthrough.

## TODO List
* Nothing TODO.

# Contactor Switch

The Contactor switch is for integration into high-current, high-voltage equipment. It is capable of running on up to a 250V AC input, and is intended to be used in conjunction with a contactor already integrated into the machine, and/or put in series with a high-voltage, low-current (<2A) control loop. Optional EMI filtering and earthing protection available through a screw lug.

A regulated 5v at 500mA is provided to the Core, with a perpetual short-to-ground protection. 

## Mechanical Changelog
### 10-22-24 for V2.0.2
* Adjust case dimensions to accommodate new fuses

## Hardware Changelog
### V2.0.2 - August 2024
* V2.0.2 is the first stable, public, widely-deployed version of the switch.
* Added silkscreen notes on polarity, maximum ratings
* Added 5x20mm fuse holder to both the regulator and the passthrough, to protect the system in dead shorts.

## TODO List
* No TODOs. 

# USB Hub Switch

The USB Hub Switch is intended for restricting access to hardware by making their control computer inaccessible. It is built around a 4 port USB 2.0 hub (Single Transaction Layer), with the power to the 4 downstream ports being controlled. This means that any bus powered devices (keyboard, mouse, etc.) can be disabled. Power for the ACS Core is drawn off of the upward facing USB port.

## Mechanical Changelog
### 10-22-24 for V2.0.2
* New case design from scratch; 
* Easier to assemble.
* Fully encapsulates wires for tamper resistance.
* Counterbores bolts and nuts.
* Mounting spot for Dual-Lock.

## Hardware Changelog
### V2.0.2 - May 2024
* V2.0.2 is the first stable, public, widely-deployed version of the switch.
* Swapped USB-C port for an easier-to-assemble, more rugged USB-B port.

##TODO List
* Nothing TODO

# Signal Relay Switch

The Signal Relay Switch is for integrated with low-voltage, low-current systems. It is unique from the other switches in that it is the only one to offer both Normally Open and Normally Closed functionality, depending on wiring. It also has 2 simultaneously-switched channels, allowing for control of multiple sub-systems of the equipment. Each channel is rated for 1A at 30VDC or 0.5A at 120VAC, with a maximum switching voltage of 220VDC or 250VAC, and a max current of 7.5A for resistive loads. Each channel of the relay has a 5x20mm fuse holder for protecting the connected circuit and/or the switching element. 

Power through the Signal Relay Switch is provided with a USB-B port. Alternatively, the Signal Relay is designed that it can be powered by the Core, if it is more convenient to provide USB power to the Core directly. 

## Mechanical Changelog
(Nothing here yet)

## Hardware Changelog
### V2.0.2 - May 2024
* Added indicator LEDs
* Added USB port, fuse
* Relocated screw terminals for more convenient wiring. 

## TODO List
* Complete mechanical design

# KMX Switch

The KMX Switch is a special variant of the Signal Relay Switch, specifically designed for integration with ProtoTrak KMX-based mills. The KMX controller, when sold in the US, has a bypass plug installed in a DE9 port on the back, labeled "Euro EStop". Inside of this bypass, there are a series of bridged wires. By unbridging certain pins, the system can be put into an emergency stop condition. In such a state, the spindle controls and X/Y handwheels would not work, effectively locking out the machine.

This solution is preferable to using an AC power switch on the controller, as suddenly shutting power to the controller is not recommended. Additionally, doing so would wipe local configurations, tool tables, the in-progress program, etc.

## Mechanical Changelog
### May 22 2024 for V2.0.1
* Initial release.

## Hardware Changelog
### V2.0.1
* Initial release.

## TODO List
* Nothing TODO.

# Expansion Card

The Expansion Card is a device that allows for fanning out an ACS system, with one upstream device (Core) driving multiple downstream devices (switches or similar). This can be used to switch off a device in multiple ways, or to integrate accessories like automated blast gates to a deployment. 

All inputs and outputs are bidirectionally current limited to 500mA with perpetual short-to-ground connection. Power can freely flow from and to any of the DB9 connectors, allowing for diode OR-ing of multiple power supplies (using the diode internal to the switch and core).

There are 20mA redrivers on each of the DB9 output switch signals from the DB9 input, to allow more fan-out over longer wires.

The Expansion Card has a DS18B providing it with a unique ID number for verifying deployment integrity. 

# Logic Connector

The Logic Connector allows 2 upstream devices (Core) to control the same downstream device (switch). It can operate in one of 3 modes;
* AND Mode: Both upstream devices need to have a valid output to turn on the output.
* OR Mode: Either of the upstream devices need to have a valid output to turn on the output. 
* AND-OR Mode: Both upstream devices need to be valid to initially activate the output, but only one or the other is needed after that to keep it valid.

The mode the Logic Connector is in can be changed using a switch on the board, and can be swapped mid-operation with a 100mS grace period. 

## Mechanical Changelog

## Hardware Changelog

## TODO List

This component was developed to address situations that come up regarding complex or long-runtime machines. Some example implementations include:
* A welder that is potentially hazardous to run, so we want to enforce buddy policy and ensure at least 2 trained personnel are present (AND Mode).
* A laser cutter that is often used for long jobs, and students change off who is watching the machine while others go to class (OR Mode). 
* A CNC machine that requires professional staff to review the setup and code before starting, but then the student can run on their own (AND-OR Mode).

The Logic Connector has a DS18B providing it with a unique ID number for verifying deployment integrity.

## Mechanical Changelog

## Hardware Changelog

## TODO List