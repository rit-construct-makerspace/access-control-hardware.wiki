# Core

The software on the Core is some of the most complex. The first thing the Core does is to load configuration settings from the EEPROM. Optional settings in the firmware can make it so default values are loaded, or nothing is loaded. 

_For information on how the NFC reader in the Core works, see the section on the Sign In Reader below. The two work the same, with the only difference being that the Core doesn't take a reading until a card is detected inside._

After setup, there are a number of tasks that the Core always runs:
* TaskCheckCard: Executed every 50mS, checks for a new inserted card, and if so, reads it and asks for authentication. Also monitors if a card has been removed and shuts things down if needed. If remote GPIO is enabled, removing the card sends a command to turn that off.
* TaskUpdateInterface: Executed every 50mS, checks for updates from the Interface (if one is connected), and acts on it accordingly.
* TaskCheckForGateway: Executed every 10 seconds, checks for connection to the Gateway. If no connection is on 2 consecutive checks;
  * in normal mode without a card inserted; sets the machine into lockout/error mode, stopping new card reads
  * in normal mode with a card inserted, allows the current session to continue until card is removed, then enters lockout/error mode.
  * in always-on or lockout mode, continues as normal.

There are also some tasks that are only enabled when needed. These all relate to transmitting messages, and have a time interval of 1 second. They are disabled when the proper acknowledge is received. This means the system will continue to try and send the message once per second until successful.
* TaskCallForHelp: Transmit press of help button
  * Help message is "h [MachineID]"
* TaskTransmitRemote: Sends the current switch state to the remote GPIO, if present. This message will fail out after 5 failed attempts. 
  * Remote message is "r [SwitchState]"
* TaskTransmitAccess: Sends a request to the gateway to authenticate an ID
  * Access message is "a [MachineID] [UID]"
* TaskTransmitStatus: Sends a status report to the gateway when first turned on, when a session ends, and when prompted.
  * On startup, message is "s [MachineID] [SwitchState] [Lockout] [AlwaysOn] [RemoteConnected (if enabled)]
  * On request or session end, message is "s [MachineID] [SwitchState] [Lockout] [AlwaysOn] [CardPresent] [UID (if card present)] [SessionDuration or LastSessionDuration (depending on if currently in a session)] [Remote Connected (if enabled)]"

There are a few wireless outputs from the Core not associated with scheduled tasks; 
* "n [MachineID]" is sent when a device first detects a connection to the Gateway, as a way to indicate logon. 
* Acknowledgements are sent to the device that sent the message, and take the form "k x", where x is the message type identifier that was sent.

If configured to use Remote GPIO, the Core will monitor how many attempts are made to send it a message. If 5 consecutive attempts fail, it will stop trying and alert the Gateway of this failure with the message; "c [MachineID] [RemoteID]".

If the temperature in the Core or Switch gets above 60C, a warning will be sent to the Gateway. If it gets above 70C, the Core sends a warning and enters an error state. This warning is in the format "t [MachineID] [Temperature]".

The Core can receive a number of messages;
* Acknowledges are the most common form of message, and take the format "k x", where x is the message type identifier that was sent. For instance, an acknowledgement from the gateway that it received an access request would be "k a", or one confirming the help button was pressed would be "k h". The exception to this rule is the new device logon, which simply checks for a message starting with "k" and doesn't care otherwise. The system does not check/care that the acknowledgement came from the target device, so prevent sending spurious acknowledges. 
* "a [MachineID] [UID] [0/1]" is a response to a request for authentication. 0/1 is a yes/no. The system also checks that the UIDs still match before granting access.
* "s" is a request for a status report.
* "h" is the _Help is on the way!_ message. This is a way for the shop staff to inform a user that they are responding to their assistance request. When received, it turns the flashing blue light on the Interface solid.
* "d" is a remote disable command. This immediately ends an ongoing session, and puts the machine into a lockout/error state. This command can come from any device on the network. This state cannot be reversed without either power cycling, or using the keys to set a new state.

## Core Interface

The Core connects via RS323 to an Interface, and can send/receive data. Since Serial is considered resilient, there are no acknowledges. The Interface checks for the following commands every 100 milliseconds;
* "c" requests the current state of the key switch. Normally the state only sends on a change, this is useful for initial setup though.
* "l x" requests the LED be set to pattern x. The patterns are hard-coded in the Interface. It will maintain that animation until told otherwise. The Interface initializes with animation "1", which is cycling red-green-blue. If this animation persists, it is usually a sign that initialization of the Core failed. 
* "b x" requests the buzzer play pattern x. The patterns are hard-coded in the Interface. when the pattern ends, it will return to no noise.

The Interface has the following possible transmissions to the Core;
* "i b x" indicates the button has changed to state x (0 or 1).
* "i k x" indicates the key switch has changed to state x (0, 1, 2). This is also the response to "c".

# Sign In Reader
The Sign In Reader is intended to act as the center of an Access Control System, and is also commonly referred to as the Gateway. It is the point of contact between the wireless mesh network, and the computer that handles interpreting and responding to commands, parsing serial outputs from the Sign In Reader. The Sign In Reader doubles as a way for users to sign into the lab, by tapping their NFC ID. 

When the Sign In Reader is implemented using V2.0.1 hardware, the system takes advantage of the CBI LEDs on the board to indicate state. 

When receiving wireless messages, the Sign In Reader sends the same "k x" acknowledgement format that the Cores do. When the Sign In Reader receives a message, it sends it directly to the computer, no matter the content. It is intended to be used with the following;
* "a [MachineID] [UID]" is a request to authenticate a user.
* "h [MachineID]" is a request for help from a user on that machine. 
* "s..." is a status update, and depending on the type of status update can have different forms.
* "n [MachineID] [MachineType]" is an indicator that a new machine has logged onto the network.
* "c [MachineID] [RemoteID]" is an indicator from [MachineID] that it could not connect to its assigned Remote GPIO, [RemoteID].
* "t [MachineID] [Temperature]" is an indicator from [MachineID] that the temperature of either the core or the switch has exceeded a preset limit. 

The Sign In Reader can receive the following message from the computer, and does the following. There are no acknowledgements for serial, since it is considered resilient.
* "a [MachineID] [UID] [0/1]" is a response to a authentication request. 
* "s [MachineID]" is a request for machine status from a specific machine, so a "s" is sent to that address.
* "h [MachineID]" is a command to acknowledge the help request on that machine, so a "h" is sent to that address.
* "d [MachineID]" is a command to deactivate that specific machine, so a "d" is sent. If "@" is put in place of the MachineID, all machines are shut off.

If the Sign In Reader receives a request to send a message type, but it already has that message type queued to send, the system will echo back the message with an "e " in the front. This informs the computer that this message could not be sent at this time. 

If the Sign In Reader fails to send a message 5 times, it will abort it. The message is sent back to the computer with an "f " at the front. This informs the computer that it could not send this message. 

In addition to the above serial messages, the Sign In Reader will send a message to the computer when a keycard is tapped on it. This is sent in the form "w [UID]" if it is a valid ID. The system will hold until it gets a response of "w x", meaning the card is invalid (0) or valid (1), and play a corresponding tone. Alternatively, responding with a "w" followed by anything else will simply not play a tone and continue on. 

On the note of NFC...

## NFC Reader
For this project, the PN532 was selected as the main NFC reader IC. It was selected for its prevalence and software support in the hobbyist world, making it easy to build around. It was implemented by using off-the-shelf modules that incorporate the IC, supporting components, and the antenna for faster development. These modules proved to be somewhat finicky though, requiring constant restarts and re-attempts to communicate with them. Therefore, a routine was developed to restart the reader periodically.

During startup and after any read (success or failure), a function "NFCStartup" is called. This function checks if it can communicate with the PN532 by checking its version number. If it can't, it attempts to power cycle and try again. If it makes it through 10 power cycles with no luck, it is assumed to be a critical error and the system falls into an error while(1) loop. 

Upon a successful read, the NFC reader checks the ISO UID length received. The IDs used at RIT are expected to be a relatively modern Mifare card, so a 7 byte ID should be returned. If a 4 byte ID is returned, the system automatically rejects that card. Only if the length is correct is it sent to the computer. For ease of processing and transmitting on the Core side, all UIDs are converted from 7 hex values to their binary-equivalent decimal numbers, and appended together to make an (up to) 14 digit number.