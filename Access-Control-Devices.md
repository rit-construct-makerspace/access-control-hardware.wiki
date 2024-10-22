# Directory
1. [Core](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#core)
2. [AC Power Switch](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#ac-power-switch)
3. [Contactor Switch](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#contactor-switch)
4. [USB Hub Switch](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#usb-hub-switch)
5. [Signal Relay Switch](https://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#signal-relay-switch)
6. [KMX Switch](hhttps://github.com/rit-construct-makerspace/access-control-hardware/wiki/Access-Control-Devices#kmx-switch)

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

## Hardware Changelog

### V2.3.2 - August 2024
* V2.3.2 is the first stable, public, widely-deployed version of the hardware. 

## Frontend Software Changelog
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
### V232-BE-241017
* 241017 is the first stable, public, widely-deployed version of the backend software.
* New features:
  * Failure to reach server or lack of connection to WiFi can now be automatically corrected without intervention.
  * System now reports backend and frontend firmware version in status updates, along with hardware revision.
    * Currently, hardware revision must be manually hard-coded as code is uploaded. Investigating alternatives that are more reliable...
 * Bug Fixes:
  * System will now time out when attempting to read a card for too long, instead of waiting forever.

# AC Power Switch

# Contactor Switch

# USB Hub Switch

# Signal Relay Switch

# KMX Switch