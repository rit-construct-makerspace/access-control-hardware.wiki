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

The front of the PCB has a basic user interface. Primarily, there are 3 CBI LEDs. These are all driven using a WS28-compatible driver, to provide better control over brightness and easier animation programming. The digital output of the ESP32 is passed through a 5v-powered non-inverting Schmitt trigger before going to the WS28 driver, to ensure sound operation. There is a red, green, and blue LED, intended to indicate machine off, machine on, and assistance requested respectively. Combinations of blinking LEDs can also be used to describe errors or alternative states. For instance;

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

Electrically, this multi-role port is not implemented in a non-traditional way. The implementation consists of two parts; data flow control and power flow control. The state of both halves of the system are controlled by a single GPIO, that is biased in a way to force the device into serial mode by default (for programming). For data, an Onsemi FSUSB42MUX routes the USB differential pair to either the CH340C USB-UART bridge or the native USB connections on the ESP32. On the note of the differential pair, this pair is not matched perfectly to the USB spec. BY differential impedance, it is likely closer to 110-120R versus the 90R expected. However, being a 2-layer board, the coplanar waveguide effect likely reduces that amount significantly. On the power side, there are 2 MT9700s in parallel but opposing directions, that are used to determine the flow direction of current. The MT9700 has a poorly documented reverse-current-blocking system, and I am not sure how it will react to being bypassed like this. The IO of these two are wired together through an inverter, so they are always in opposing states. By default, the MT9700s are configured to allow external power into the device. Changing the USB mode I/O will flip both halves of the system, technically making native USB UFP not possible without independent power, but this is such an obscure use-case that manual bodging can fix this the few times it is needed. 

# Switches

One of the major drawbacks of the old access control design is that it was simply incompatible with many devices, due to their extreme current draw exceeding the relay inside of the access control box. Beyond that, having to route all power into the access control interface made deployment awkward on many machines. Therefore, one of the major decisions made in this version of access control was to use remote-placed, modular, interchangeable switching elements. This would allow for the system to cleanly integrate with a wide variety of systems, and enabled new switching mechanisms to be developed without re-spinning the entire system. 

When developing the switches, one main consideration that was also added was power. In the old system, the access control box would need its own power from a wall wart. This was fine in areas where there were multiple outlets, but many of our machines were located with a single dedicated power drop. Since we were already interrupting and interfacing with this mains voltage, I came up with the idea to harvest some of that to power the system. This evolved into the idea that the switch is the main power source for the system, not the core. With this decision though also came thew drawback that systems were generally limited to only 1 switch now. Having multiple switches would mean potential power mismatches as multiple regulator are tied to the same rail. While no machine was identified at the SHED that required multiple switches, a theoretical adaptor board was conceptualized for this situation that is simply a DB9 breakout to multiple other DB9s, with port 0 having a normal connection through and ports 1-N having diodes on their power rails, only allowing power from the hub to the switch. In this situation, the address pin is grounded, to indicate to the core that there is a multi-switch array connected. 

All switches have the aforementioned standard DB9 connection directly on the board, along with 2 CBIs repurposed from the Core. The first of these is connected to power, and the second is connected to the switching digital pin, to show (what is supposed to be the) switch state. Another part of the switch standard is that all devices have a DS18B20 temperature sensor located next to the highest-heat element of the switch. This can monitor for switch faults and abnormalities, but also provides an easy way to give a unique serial identifier to each switch. 

## AC Relay Switch

The first switch developed and the most common to be used is the AC Relay Switch, also referred to as the mains switch. This operates closest to the traditional concept for access control, where mains power to a machine is interrupted. For many machines, this was the least invasive way to interact with them, requiring no modification of the machine itself. To accommodate as many machine types as possible, a quite significant relay was chosen. The delay is UL listed to switch 25A at 250VAC for resistive loads, and inductive motor loads up to 1 horsepower. The relay will directly interrupt the live line of the power. The relay selected is also nice in that the contacts are not connected to through the PCB primarily, but rather with crimp spade terminals in the top of the relay. This means that the PCB doesn't have to be designed to necessarily handle 25A, which would have made for a very unwieldy board. However, the relay does still have traditional soldered connections that are electrically identical to the spade terminals, allowing for the aforementioned power tap off of the always-on side of the contacts. 

This always-on contact, along with screw points for neutral and earth, provides a means to power the switch and the rest of the implementation of access control. A monolithic power module is implemented to provide regulated 12v from up to 280VAC. The implementation was 1:1 from the datasheet, including all EMI-reducing measures and a fuse. The 12v from this module is used to switch the relay (with some glue logic to make sure the logic isn't inverted), and then is passed to a monolithic 5v switching regulator. The output of this regulator is fused before going to the DB9, to prevent excess stress on the regulators. 

The output ability of this regulator chain is what drove the maximum power budget of the core, and other switches are designed around to match this limit. Taking into account internal current draws and regulator efficiencies, the switch can provide around 600mA at 5v. To provide some overhead, it was determined to make the limit 500mA. 

## Signal Relay Switch

The Signal Relay Switch is the second most commonly used switch, and is ideal for tapping into already-existing means of shutting off a machine (interlocks, emergency stops, etc.), especially on machines that draw too much power from the wall for the AC switch to work effectively with. The Signal Relay is the simplest of the 3 switches, and is the only one that does not provide power to the system. 

The Signal Relay at its core is a Panasonic TX2-5V DPDT relay. This relay was selected primarily for being widely available, but it has many other benefits. It is capable of switching 2A 30V DC resistive loads per contact, with up to 7.5A inrush for inductive loads, or 0.5A 120VAC resistive loads. This makes it ideal for interrupting power going to already-existing contactors inside machines, or logic-level interlocks. 

Since the system the switch is connected to is unknown and likely low-current, no considerations were made for internal power harvesting on this switch. In applications where power harvesting is required and interfacing with an AC contactor, it may be possible to use the AC switch instead. 

Each output of the switch is fused with a standard 5x20mm glass fuse holder, and each relay channel has both a normally open and a normally closed side, allowing for integration with a wider array of systems. 

## USB Switch

The USB Switch is the least used of the 3. Unlike the others that center around shutting down a machine directly, the USB Switch works by cutting off the ability of the user to interact with the machine. This is ideal for very complex machines/systems that do not like having their power regularly interrupted. The USB Switch was heavily influenced by the [i2C USB Hub developed by Jim Heaney](https://github.com/JimHeaney/i2c-usb-hub).

The USB Switch is primarily a USB Hub, built around the SL2.1A, a single-transfer-level USB 2.0 FS/HS 4-port hub. This hub should work driverless with all major operating systems, and sits between a host computer and critical computer peripherals like a keyboard, mouse, or USB connection to a machine. 

The actual switching on the USB Switch is handled by an MT9700, a low-resistance high-side switch intended for 5v switching applications. This device interrupts power coming from the host computer going towards the downstream devices. In the case of bus-powered devices, like keyboards and mice, this is the equivalent of unplugging them. The MT9700 also will actively limit the downstream devices to 500mA current max. 2 more MT9700s are used in an always-on configuration as current limiters/fuses, one limiting the current draw on the computer to 1A maximum, and the other one limits current going to the Core to 500mA. Power to the Core from the host device can be severed by removing the MT9700. 