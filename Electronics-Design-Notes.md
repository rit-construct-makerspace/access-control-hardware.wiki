# Core

At the core of the Core is the ESP32-S2. This replaced the Raspberry Pi 3B that was present in V1.X of the Access Control Hardware. The ESP32 was chosen for a number of reasons;

* Reasonable I/O and communication peripherals

* Widely available

* Well supported by hobbyist IDFs like Arduino

* WiFi capable of connecting to EDURoam networks

* Native USB host/client support, in case magstripe readers were needed again. 

A full-sized S2 module was put onto the board, to allow for different memory options to be utilized depending on need and stock availability. 

The next most important part of the board is the NFC reader. The PN532 was selected for this task. Despite being EOL, it is the most widely-supported one with off-the-shelf libraries, and was also commercially available from many sources in a convenient Arduino development module. It was decided that while integrating our own antenna and NFC IC to the board would slightly reduce BOM cost, it was too much of a scope creep and would massively slow board development times. Beyond that, with the PN532 being EOL, the bare ICs were actually more expensive than pre-made modules, so a different IC would need to be used. The PN532 module was wired for its more reliable SPI interface, and the IRQ and RST pins were also wired despite not being used in most implementations of the chip's SPI interface. 

In initial brainstorming, two malicious concerns were brought up relating to NFC. The first of these would be that one person could use their ID to swipe in multiple friends / teammates to use machines they were not trained on. The second concern was that an NFC spoofing device, like a Flipper Zero, could be used to clone someone's ID. To combat both of these issues, it was decided that the ID card must be physically present before any authentication takes place, and it must stay present the duration of use. This makes spoofing much harder, since another NFC device needs to be physically closer to the reader, and software checks throw errors if more than one NFC device is detected. This also stops the multiple swipes by essentially locking that person's ID into the machine to keep it running. 

ID detection is achieved with two board-mounted microswitches, which are hardware debounced to 20mS following Texas Instrument's Reference Document SCEA094. In software, further debounce padding is added, in case the ID is shifted slightly the user has time to respond and fix it. The PN532 does not start paying attention to NFC connections until both switches are depressed. 

There are 2 7mm tall soldered nuts on the board behind where the card is inserted, that the card will run into the stop it over the PN532 when being inserted. These also serve as the main housing screws, with bolts extending into them from both the top plate and the bottom housing. The pads for 4 additional M3 soldered nuts are placed on the back of the board, to provide and easy and rigid way to mount the system to devices, without having to resort to adhesives. 

The front of the PCB has a basic user interface. Primarily, there are 3 CBI LEDs. These are all driven using a WS28-compatible driver, to provide better control over brightness and easier animation programming. There is a red, green, and blue LED, intended to indicate machine off, machine on, and assistance requested respectively. Combinations of blinking LEDs can also be used to describe errors or alternative states. For instance;

* Red Blinking: Machine is in a locked out / always off mode

* Green Blinking: Machine is in a locked on / always on mode

* Alternating Red/Green: No switch detected, No SD card detected, some other hardware issue

* Both On: No network connection

The blue LED, as mentioned above, is meant to be used as part of the assistance buzzer. Next to the blue LED is a push button, that if pressed by the user, will alert the supervising staff that assistance is needed at this machine. Blue was chosen for this as it is very far from any color (namely red) that can be interpreted as an emergency stop. This button is debounced the same way as the keycard detection switches. 

On the back of the Core are 3 connectors. The first of these is a Micro SD card slot. This card is primarily meant to store a configuration file that describes to the Core how to operate. This includes things such as what machine type it is, what kind of switch it should have, what UIDs are an always on/always off indicator, etc. The card can also be used as mass storage for diagnostic and statistic data, or to serve a local backup for the database. 

The second connector on the back of the board is the DB9 used to connect to switches. The DB9 was selected for being keyed, latching, capable of carrying sufficient current, and pre-made cables are readily available. Only 5 of these pins are actually used in current switches (listed below), but the remaining 4 connections were populated on the core for future-proofing (also listed below).

1. Normally Open switch connection, 5v logic level with line driver.

2. Temperature, shared Onewire data bus for DS18B20-style temperature sensors. A DS18B20 is mounted on the Core as well to use as a reference temperature. 

3. Ground

4. Switch Power, either power to the switch (in case of Signal Relay) or power to the Core (in case of AC Relay, USB Switch).

5. Ground

6. Switch Type, a 5.1k resistor pulls this pin to 3.3v. A different resistor value is placed between this pin and ground on the Switch, creating an analog value the ESP32 can read to determine what switch type is connected. If no switch is connected, it'd read as 3.3v. 

7. Reserved HV, a currently unused output pin that has the same 5v line driver setup as pin 1.

8. Reserved 2, a currently unused pin connected directly to ESP32 I/O.

9. Reserved 3, a currently unused pin connected directly to ESP32 I/O. 

The third connection on the back of the Core is a USB-C port. This port can serve multiple purposes. By default, the port is configured to power the Core, and connects through a USB-UART bridge to the ESP32. This implements the standard ESP32 programming interface found on development modules from Espressif. This bridge also allows the Core to be used as a serially-connected NFC reader, which is likely how makerspace sign-in computers will work. 

The USB-C port can be programmatically configured for a native connection to the ESP32's USB controller as well. This would enable the ESP to connect as an HID device (such as a keyboard) to a computer, or instead for the ESP32 to connect to USB devices like keyboards or magnetic stripe readers. Power flow control on the port will automatically switch reverse current blocking properly depending on the mode of the port. 