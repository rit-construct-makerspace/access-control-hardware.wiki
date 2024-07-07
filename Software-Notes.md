# Core

The software on the Core is some of the most complex. The first thing the Core does is to load configuration settings from the EEPROM. Optional settings in the firmware can make it so default values are loaded, or nothing is loaded and the system tries to mount an EEPROM forever. Once it mounts an EEPROM, it will attempt to connect to the correct switch type (as indicated in the EEPROM) forever. Both of these are blocking operations that will stop the rest of startup from happening. If an Interface is connected, this can be observed by the LED going into a Red-Green-Blue light pattern, its default until told otherwise. 

Once past these two blocking events, the rest of setup is non-blocking. During setup, if there is no interface connected, the system is forced into normal operating mode. If the interface is connected, the key switch is read to set initial state. One of the last things done during setup is to send a startup message to the Gateway. Until the acknowledge to this startup message is received, the system cannot be used in normal mode. The key switch can be used to set the machine to always on or lockout mode, but setting to normal mode results in a flashing red light and a lockout. The help button also does not work until the first acknowledge of this message. 

_For information on how the NFC reader in the Core works, see the section on the Sign In Reader below. The two work the same, with the only difference being that the Core doesn't take a reading until a card is detected inside._

The Core uses a task scheduler to juggle everything that needs to be done. Some of these tasks are always running;
* CheckCard: Runs every 100mS, handles everything regarding cards. 
  * Only checks for cards if in the right mode (Lockout = 0 and AlwaysOn = 0).
  * When new card is detected, reads the card and sends for authentication.
  * Monitors for card to be present, shuts down access when card is removed.
  * Shutdown has a grace period on it, defined in code. If a card is re-inserted during that time, doesn't turn off or re-run authentication.
* UpdateInterface: Runs every 50mS, checks for new serial messages from the interface. See the Interface section below for more info.
* CheckForGateway: Runs every 10 seconds, checks if there is still a connection to the Gateway. If not detected 2 times consecutively, enters an error state. 
  * This check is only performed when in normal mode and there isn't a card inserted.
* CheckRemote: Runs every 5 seconds, checks if too many consecutive messages to the Remote have failed. If so, stops trying and sends a warning to the Gateway that there may be a problem.
* CheckTemperature: Runs every second, checks the temperature reported by all connected temperature sensors (usually Switch and Core).
  * If any temperature exceeds the warning temperature (default 60C), a message is sent to the Gateway.
  * If any temperature exceeds the error temperature (default 70C), the system enters an error state.

There are a number of tasks that are enabled as needed, and disabled when complete. These are mostly used as a way to automate retrying to send messages once a second until an acknowledge is received. They are as follows;
* TransmitAccess: Send request for authentication to Gateway. Format "a,[MachineID],[UID]"
* TransmitHelp: Send Gateway notification that help button has been pressed. Format "h,[MachineID]"
* TransmitStatus: Send Gateway a status report. Format changes depending on the state of the system;
  * Format: "s,[MachineID],[SwitchState],[Lockout],[AlwaysOn],[CardPresent],[CurrentID],[OnDuration],[Temperature],[RemoteConnected]"
  * If there isn't an active session, [CurrentID] is the last ID, and [OnDuration] is the last session's duration.
  * If the remote is disabled in EEPROM, then the [RemoteConnected] portion is not included in status messages.
  * If no session has been started since startup, [LastSessionDuration] returns 0.
  * If no session has been started since startup, [LastID] returns "N/A".
  * Status reports can be requested over the network, or are automatically generated on special events (session ending, key switch changing, etc.).
  * Every time TransmitStatus is called, it re-acquires all the data in the message. So the data is always fresh, even if the task was enabled a while ago and has been having issues sending.
* TransmitRemote: Command the Remote GPIO to change to a state. Format: "r,[0/1],[MachineID]".
* TransmitRemoteFail: Send Gateway notification that Core cannot communicate with Remote. Format: "c,[MachineID],[RemoteID]".
* TransmitTemperature: Send Gateway a warning that the current temperature is too high. Format: "t,[Temperature]"
  * Temperature is sent with up to 3 decimals of precision. 
* TransmitStartup: Send initial startup message to the Gateway when first connected. Format: "n,[MachineID],[MachineType]".
  * This task does not attempt to send a message if the Gateway is not on the network.

Upon receiving a message, a special task "ReceivedCallback" is invoked. This processes the incoming message, and reacts accordingly.
* The majority of incoming messages are acknowledgements. These take the format "k,x", where x is the message type being acknowledged.
  * Example: If we send an authentication request ("a,[MachineID],[UID]") to the gateway, we'd expect a response of "k,a".
  * When an acknowledgement is received, the corresponding task for that message type is disabled. 
* If the message received was not an acknowledgement, we send our own. This takes the same format, "k,x".
* If the message starts with "a", we know it is a response to an authentication request.
  * Format: "a,[MachineID],[UID],[0/1]"
  * UID is returned so the Core can check that the same card is still present from when the request was made
  * If the UIDs match, the authentication value is a 1, and the system is not in Lockout, then the switch is turned on and the Interface updated.
* If the message starts with an "s", we know it is a request for a status update.
  * No matter who requested the status update, it is always sent to the Gateway.
  * This enables the task TransmitStatus.
* If the message starts with an "h", we know it is a staff acknowledgement of the help button.
  * This is different from a message acknowledgement, that just means the Gateway got our request for help.
  * This message means to tell the user "Help is on the way!"
  * If present, the interface lights should switch from blinking blue to solid blue.
* If the message starts with a "d", we know it is a request to remotely disable the system.
  * The system immediately enters a lockout state, and the Switch is turned off.
  * If an Interface is present, the LEDs will flash red and a buzzer sound.
  * This can only be released by using the keys on the interface, or power cycling the system.

## Core Interface

The Core connects via RS323 to an Interface, and can send/receive data. Since Serial is considered resilient, there are no acknowledges. The Interface checks for the following commands every 5 milliseconds;
* "c" requests the current state of the key switch. Normally the state only sends on a change, this is useful for initial setup though.
* "l,x" requests the LED be set to pattern x. The patterns are hard-coded in the Interface. It will maintain that animation until told otherwise. The Interface initializes with animation "1", which is cycling red-green-blue. If this animation persists, it is usually a sign that initialization of the Core failed. 
* "b,x" requests the buzzer play pattern x. The patterns are hard-coded in the Interface. when the pattern ends, it will return to no noise.
* "r" and "t" block and play special tunes. A serial message is sent when complete. 

The Interface has the following possible transmissions to the Core;
* "i,b,x" indicates the button has changed to state x (0 or 1).
* "i,k,x" indicates the key switch has changed to state x (0, 1, 2). This is also the response to "c".

# Sign In Reader
The center of an Access Control Zone is called the Gateway. the Gateway acts as the root of the mesh network, and serves as an interface between the devices on the mesh and a computer that interfaces with the rest of Access Control (databases, etc.). While the Gateway can be any ESP32-based device with a connection to a computer, in most implementations this job is given to the Sign In Reader. The Sign In Reader doubles as a way for users to sign into the lab, by tapping their NFC ID. 

When the Sign In Reader is implemented using V2.0.1 hardware, the system takes advantage of the CBI LEDs on the board to indicate state. 

When receiving wireless messages, the Sign In Reader sends the same "k x" acknowledgement format that the Cores do. When the Sign In Reader receives a message, it sends it directly to the computer, no matter the content. See the Core documentation for the standard messages expected.

One reserved message type is "p,", this is a special debug message. When the computer receives a message with a "p" at the front, it is an indicator to print the rest of the message to the lab staff's console. This is a good way to send error messages or to alert to anomalies the code wouldn't expect. For example, if the Core is set to AlwaysOn mode, but the Switch is turned off, it will automatically correct it but it may also want to notify someone that there may be a code issue. 

The Sign In Reader can receive the following message from the computer, and does the following. There are no acknowledgements for serial, since it is considered resilient.
* "a,[MachineID],[UID],[0/1]" is a response to a authentication request. 
* "s,[MachineID]" is a request for machine status from a specific machine, so a "s" is sent to that address.
* "h,[MachineID]" is a command to acknowledge the help request on that machine, so a "h" is sent to that address.
* "d,[MachineID]" is a command to deactivate that specific machine, so a "d" is sent to that address. 
  * If "@" is put in place of the MachineID, all machines are shut off using a broadcast of "d".
* "c" is a Serial check. Returns "y".
  * This allows the computer to scan through all connected COM devices and determine which is the Gateway automatically. 

The Sign In Reader will send a message every 50mS to the computer, indicating that it is ready to receive. The Sign In Reader will hold for a response, so the computer must respond promptly. If the computer has nothing to send, it can reply with any invalid response ("q" is reserved for situations like this) to indicate nothing to send. If the computer does have something to send, it can read the message from the Sign In Reader to know which transmit buffers are currently open to receive new messages. The message takes the format "b,x,y,z,a", with b indicating the message type, and x, y, z, and a being 0/1 showing if message type a, s, h, or d respectively are able to be sent. A 1 indicates the buffer currently has something in it, so sending a new message of that type is not allowed. 

If the Sign In Reader receives a request to send a message type, but it already has that message type queued to send, the system will echo back the message with an "e " in the front. This informs the computer that this message could not be sent at this time. 

If the Sign In Reader fails to send a message 5 times, it will abort it. The message is sent back to the computer with an "f " at the front. This informs the computer that it could not send this message, likely due to a mesh failure.

In addition to the above serial messages, the Sign In Reader will send a message to the computer when a keycard is tapped on it. This is sent in the form "w [UID]" if it is a valid ID. The system will hold until it gets a response of "w x", meaning the card is invalid (0) or valid (1), and play a corresponding tone. Alternatively, responding with a "w" followed by anything else will simply not play a tone and continue on. 

On the note of NFC...

## NFC Reader
For this project, the PN532 was selected as the main NFC reader IC. It was selected for its prevalence and software support in the hobbyist world, making it easy to build around. It was implemented by using off-the-shelf modules that incorporate the IC, supporting components, and the antenna for faster development. These modules proved to be somewhat finicky though, requiring constant restarts and re-attempts to communicate with them. Therefore, a routine was developed to restart the reader periodically.

During startup and after any read (success or failure), a function "NFCStartup" is called. This function checks if it can communicate with the PN532 by checking its version number. If it can't, it attempts to power cycle and try again. If it makes it through 10 power cycles with no luck, it is assumed to be a critical error and the system falls into an error while(1) loop. 

Upon a successful read, the NFC reader checks the ISO UID length received. The IDs used at RIT are expected to be a relatively modern Mifare card, so a 7 byte ID should be returned. If a 4 byte ID is returned, the system automatically rejects that card. Only if the length is correct is it sent to the computer. For ease of processing and transmitting on the Core side, all UIDs are converted from 7 hex values to their binary-equivalent decimal numbers, and appended together to make an (up to) 14 digit number.