# Theory of Operation

The theory of operation for the access control system is simple. The Core of the system will identify the user, consult a database to see if they are a valid user of this machine, and if so, command the Switch to turn on the machine for the user. The Core then continues to monitor if that person is using the machine, and when they are done, commands the Switch to turn off the machine. The Core also reports diagnostic and statistical data on the machine to a secondary database.

# Core 

The Core is the central component of the access control hardware, and is present on every machine. The Core handles identifying users with an NFC/RFID/Mifare reader. To prevent ID card spoofing, this reader only listens when a card-shaped device is present in the Core, and the antenna on the reader is positioned in such a way that it can only read a card/device a few millimeters in front of it. 

Once the Core has identified what user is using the machine by way of the ID card inserted, it consults a central database to see if the user is permitted to turn on this machine. The Core is designed to communicate wirelessly to this database, which is accomplished using a standard 2.4GHz transceiver. This enables the device to connect over WiFi to an internet database, or for situations where it is not practical to connect to the local network, the Cores can form a mesh network amongst each other, passing data long to a parent device acting as a gateway to the database. The database will simply return a "yes" or "no" to the machine, letting it know if it is OK to turn on. 

In addition to checking permissions, the Core can be used to gather secondary/diagnostic/statistical data about the machines. For instance, the machines can all report their current state to automatically update a website to show machine availability before arriving at the shop, or the machine can track its own utilization to help inform maintenance schedules or to determine if more capacity is needed. 

The Core has a DIP i2C EEPROM used to store configuration information in a standard format. This includes critical information such as the machine's unique identifier, what kind of switches should be expected, if the device is operating with an external interface, should the device operate in a secondary mode, etc. 

Besides access control, the Core can be used as a USB NFC card reader with the use of a USB Adapter board. This is to allow for the creation of check-in terminals that run on a normal Windows computer. 

The Core Main Board only has a passive buzzer for generating tones to act as feedback to the user. If more user interaction is desired, an optional Core Interface can be connected. This module uses one of the two DB9 connectors on the Core Main Board, and interfaces over RS232 and an interrupt pin. An Interface is detected by the switch type pin going to ground. This Interface contains a key switch that can be used to override the machine state (force on, force off, normal mode) as well as an RGB button that both shows machine state and can be used to call for assistance from shop staff.

# Switches

The Core itself is not capable of turning on or off equipment on its own. The Core will instead send a standard signal to one of many possible connected Switch devices. The Switches are then what handle actually interfacing with the machines. By having modular solutions for switching, the appropriate Switch can be chosen for each application depending on the machine. 

All switches are designed to be the main source of power for the entire machine's access control system. For many switches, this power is harvested directly from what is being switched. In other applications, a power inlet on the switch must be connected to an external power supply. 

If needed, a Switch Bypass board is provided as part of this project. This simple device will connect the DB9 of the switch to a rocker switch, allowing the switch to be manually operated. This is useful for testing, as well as a way to allow the machine to still function while in the midst of deployment. 

## AC Power Switch

The AC Power Switch is the most commonly used switch. This Switch, as the name implies, will interrupt the AC power going to a machine/device. The switch is rated to switch general loads up to 25A at 250VAC, and motors up to 1HP at 120VAC. We do generally derate this switch to only 10A though, mostly limited by the input power connectors we could get. In addition to switching, the AC Power Switch is capable of powering the system. A monolithic switching regulator taps off of the AC line on the source-facing side, providing an internal 12v rail for the relay's operation, as well as a regulated 5v rail that is passed back to the Core. This setup enables access control to be implemented without needing extra power outlets. 

## Signal Relay Switch

The Signal Relay is a general-purpose switch element meant for interacting with already existing switching elements, or for tapping into safety systems in larger/more complex systems. At its core the Signal Relay Switch is a DPDT Panasonic relay, rated for 2A at 30VDC continuous, 7.5A inrush for inductive loads, or 0.5A at 125VAC. While this is not enough current to run most equipment, the most common application found for the signal relay has been putting it in series with interlocks and other safety switches inside of devices too large to safely switch main power for. The Signal Relay is also ideal for jobs like this in that it has 2 sets of independent contacts switched by the same signal, that are both either normally open or normally closed. This provides maximum versatility in deployment. The biggest drawback to the Signal Relay is that it cannot siphon off power for the rest of the system like other Switch solutions. The Signal Switch, and the connected Core, needs to be powered through a USB connector on the Switch itself. 

## Contactor Switch

The Contactor Switch is the halfway point between the AC Power Switch and the Signal Relay Switch. It is intended for use either with machines that use an internal high-voltage contactor for their interlocks (that operates at too high of a voltage for the Signal Relay) or operate at too high of a current for the AC Power Switch, therefore requiring us to deploy our own contactor. 

The Contactor Switch is capable of switching up to 2A at 250VAC, and will harvest up to 2A at 5V from whatever circuit it is connected to. Screw terminals are used for the Live and Neutral inputs, making it easier to integrate inside of machines. The entire solution is much smaller than the AC power switch as well for ease of deployment. 

## USB Hub Switch

The USB Hub Switch is the most unique out of the current switching solutions. This is designed for machines that have a computer embedded in them, or for restricting access to computers themselves. The Switch is a 4 port USB 2.0 hub, and power to the 4 DFPs is switched on and off. The primary example of this is to disconnect the keyboard and mouse from a computer critical to a machine's operation, without having to hard-power-down the computer every time it is locked. This can also be used to interrupt the USB connection between a device and a computer. The USB hub IC used in this Switch should be compatible without drivers to every major operating system, and work with any USB 1.X or 2.0 low speed device. The USB Hub Switch also will draw some power from the UFP to power itself and the Core, eliminating the need for external power connections. 

## KMX Switch

The KMX Switch is a variant of the Signal Relay Switch, specifically developed for use with the ProtoTrak KMX controller. This controller has a secondary E-stop connection that can be triggered using a DB9 on the back of the console. This is advantageous over cutting the power as it does not abruptly stop the controller, and does not erase anything that is in RAM on the controller, such as tool offsets or the current program. 