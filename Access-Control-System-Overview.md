# Theory of Operation

The theory of operation for the access control system is simple. The Core of the system will identify the user, consult a database to see if they are a valid user of this machine, and if so, command the Switch to turn on the machine for the user. The Core then continues to monitor if that person is using the machine, and when they are done, commands the Switch to turn off the machine. The Core also reports diagnostic and statistical data on the machine to a secondary database.

# Core Overview

The Core is the central component of the access control hardware, and is present on every machine. The Core handles identifying users with an NFC/RFID/Mifare reader. To prevent ID card spoofing, this reader only listens when a card-shaped device is present in the Core, and the antenna on the reader is positioned in such a way that it can only read a card/device a few millimeters in front of it. 

Once the Core has identified what user is using the machine by way of the ID card inserted, it consults a central database to see if the user is permitted to turn on this machine. The Core is designed to communicate wirelessly to this database, which is accomplished using a standard 2.4GHz transceiver. This enables the device to connect over WiFi to an internet database, or for situations where it is not practical to connect to the local network, the Cores can form a mesh network amongst each other, passing data long to a parent device acting as a gateway to the database. The database will simply return a "yes" or "no" to the machine, letting it know if it is OK to turn on. 

The Core can also read and respond to a number of specialty cards without consulting a central database. For instance, there are lines in the MicroSD card's configuration file to recognize the ID of an always-on and always-off key. The always-on key, when inserted will unlock the machine without consulting the database. The always-off key, when inserted, will for the machine into an off state and ignore any future inserted keycards except for the always-on one. This provides an easy way to completely disable access to a machine for situations such as when it is offline, or to force a machine to be on for situations like training classes, where not every person may be in the database yet.

In addition to checking permissions, the Core can be used to gather secondary/diagnostic/statistical data about the machines. For instance, the machines can all report their current state to automatically update a website to show machine availability before arriving at the shop, or the machine can track its own utilization to help inform maintenance schedules or to determine if more capacity is needed. 

The Core has a simple user interface. In addition to the slot for keycards, there are only 3 LEDs and one button on the front of the device. The first 2 LEDs are used to show machine state; a red lamp to show machine is off/standby, and a green one to show machine is on/running. Alternating flashing patterns on these lights can be used to show alternative states, such as lock-out, always-on, or to show error states, like no connection to the network or to the NFC reader. 

The button and third LED serve as a means for the user to request assistance. Pressing the button will illuminate a light at the shop supervisor's desk, showing that someone needs assistance at that machine. The third LED, a blue lamp, will show the state of this help request. 

The Core is also built with a passive buzzer, allowing the device to produce a series of tones to indicate state.

The Core has a MicroSD card slot that is used for configuration. A standard-format config file loaded onto this card will be read every time the machine powers up, informing it of critical settings. If configured as such, the MicroSD card can also serve as a secondary/local database for the system to fall back on if the networked one is not available. 

The Core has a standard USB-C connection that can be used in 3 different configurations. By default, the USB-C port is a UFP, with a USB-UART bridge for programming and using the Core as a serial device. Through software configuration, the USB port can be configured as a native USB device to present as a keyboard or for faster serial communication, or it can be configured as a USB host, for connecting USB accessories such as remote card readers. 

# Switches

The Core itself is not capable of turning on or off equipment on its own. The Core will instead send a standard signal to one of many possible connected Switch devices. The Switches are then what handle actually interfacing with the machines. By having modular solutions for switching, the appropriate Switch can be chosen for each application depending on the machine. 

## AC Power Switch

The AC Power Switch is the most commonly used switch. This Switch, as the name implies, will interrupt the AC power going to a machine/device. The switch is rated to switch general loads up to 25A at 250VAC, and motors up to 1HP at 120VAC. We do generally derate this switch to only 10A though, mostly limited by the input power connectors we could get. In addition to switching, the AC Power Switch is capable of powering the system. A monolithic switching regulator taps off of the AC line on the source-facing side, providing an internal 12v rail for the relay's operation, as well as a regulated 5v rail that is passed back to the Core. This setup enables access control to be implemented without needing extra power outlets. 

## Signal Relay Switch

The Signal Relay is a general-purpose switch element meant for interacting with already existing switching elements, or for tapping into safety systems in larger/more complex systems. At its core the Signal Relay Switch is a DPDT Panasonic relay, rated for 2A at 30VDC continuous, 7.5A inrush for inductive loads, or 0.5A at 125VAC. While this is not enough current to run most equipment, the most common application found for the signal relay has been putting it in series with interlocks and other safety switches inside of devices too large to safely switch main power for. The Signal Relay is also benefitted for jobs like this in that it has 2 sets of independent contacts switched by the same signal, that are both either normally open or normally closed. This provides maximum versatility in deployment. The biggest drawback to the Signal Relay is that it cannot siphon off power for the rest of the system like other Switch solutions. The Signal Switch, and the connected Core, needs to be powered through the 5v USB input to the Core. 

## USB Hub Switch

The USB Hub Switch is the most unique out of the 3. This is designed for machines that have a computer embedded in them, or for restricting access to computers themselves. The Switch is a 4 port USB 2.0 hub, and power to the 4 DFPs is switched on and off. The primary example of this is to disconnect the keyboard and mouse from a computer critical to a machine's operation, without having to hard-power-down the computer every time it is locked. This can also be used to interrupt the USB connection between a device and a computer. The USB hub IC used in this Switch should be compatible without drivers to every major operating system, and work with any USB 1.X or 2.0 low speed device. The USB Hub Switch also will draw some power from the UFP to power itself and the Core, eliminating the need for external power connections. 