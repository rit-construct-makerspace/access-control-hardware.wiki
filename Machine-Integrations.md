Below is a list of the machines and systems in which Access Control was integrated in the SHED, and notes on how that was achieved.

For the sake of readability, each section has been collapsed. Click on the name of a system to expand and view the contents. 

<details>
  <summary>Electronics Benches</summary>

## Electronics Benches

The Electronics Benches in the SHED Makerspace already had a convenient single power strip running all equipment on the bench - soldering iron, electrical test equipment, overhead lights, etc., so a mains power switch was simply put in series with the entire bench. This also provides the benefit that the overhead lighting on the bench can be wired "always on" and serve as a visual indicator of if a bench is activated or not. 

Full Bench Max Current Draw: 

</details>

<details>
  <summary>Bernina Sewing Machine, Embroiderer, Serger</summary>

## Bernina Sewing Machine, Embroiderer, Serger

All Bernina textiles equipment worked well with a simple power interruption. The machines are able to gracefully recover from being powered down and up by a mains disconnect, and it was the least invasive way to interact with the machine. 

Bernina 475 Sewing Machine Current Draw: 

Bernina 590 Sewing Machine Current Draw:

Bernina Serger Sewing Machine Current Draw:

Bernina E16 Embroidery Machine Current Draw: 

</details>

<details>
  <summary>Roland Vinyl Cutter</summary>

## Roland Viny Cutter

The Roland Vinyl Cutter is another machine where a simple power interruption was fine. While we implemented this switch on the AC side so we can also siphon off power to run the access control system, the system's low-current external DC power supply lends itself to easily using the signal relay switch. 

Roland Vinyl Cutter Max Current Draw:

</details>

<details>
  <summary>Epilog Fusion Edge Laser Cutter</summary>

##Epilog Fusion Edge Laser Cutter

The SHED has 2 Fusion Edge laser cutters, an Edge 12 and an Edge 24. Both of these draw a low enough current that a simple AC switch is more than sufficient. Alternatively, it was considered to use a USB switch to disconnect both the keyboard/mouse from the control computer, as well as the laser from the computer itself. The tradeoff here is that this would allow the laser to still operate without a keycard present. The signal relay could also be used along with the fume extractor data connection, with the access control system emulating a fume extractor fault to "turn off" the laser cutter. 

Fusion Edge 12 Max Current Draw:

Fusion Edge 24 Max Current Draw:

</details>

<details>
  <summary>Epilog Fusion Pro Laser Cutter</summary>

## Epilog Fusion Pro Laser Cutter

The Fusion Pro at the SHED is both too high current and voltage for the AC switch to work. Therefore, either a USB switch or signal relay will have to be used to switch it. The signal relay can either be implemented in the fume extractor connection, emulating a fault signal unless a valid keycard is present, although this would mean the laser cutter itself is always on. The same goes for using a USB switch to lock out its control computer or connection to the control computer. Therefore, the most likely solution is to replace the key switch on the Fusion Pro with a signal relay. In addition to providing an easy way to turn off main power to the machine itself, we've always been concerned about losing/having the key be stolen, and suddenly not being able to turn on the machine. 

Fusion Pro Key Switch Voltage/Current: 

</details>

<details>
  <summary>Bantam CNC Mill</summary>

## Bantam CNC Mill

The Bantam CNC Mill is small enough that directly interrupting its AC power is sufficient to turn it off. If needed, you could alternatively interrupt the USB connection from the computer to the mill, since it drip-feeds G-Code. 

Bantam Mill Max Current Draw: 

</details>

<details>
  <summary>ProtoTrak ELX Lathe</summary>

## ProtoTrak ELX Lathe

The ProtoTrak machines offer a simple, obvious way to switch them off, but with a major drawback. All of the controllers have an independent 120v connection coming from the control box that only runs the controller itself, meaning the high-current, high-voltage connection to the machine can be safely ignored while still resulting in an effective lockout. The drawback to this is that removing the keycard would hard-kill the machine, which in addition to not being proper shutdown procedure, means all critical data (XYZ position, program, tool libraries, etc.) is lost. Therefore, we've put a call in to TRAK to see if there is a way to add a secondary e-stop to the controller. Pressing the e-stop does not interrupt power to the controller so all data is preserved, but it does completely stop the ability to interact with the controller and stop all axis/spindle movements until the e-stop is cleared. 

ELX Controller Max Current Draw:

</details>

<details>
  <summary>ProtoTrak RLX Lathe</summary>

## ProtoTrak RLX Lathe

The ProtoTrak machines offer a simple, obvious way to switch them off, but with a major drawback. All of the controllers have an independent 120v connection coming from the control box that only runs the controller itself, meaning the high-current, high-voltage connection to the machine can be safely ignored while still resulting in an effective lockout. The drawback to this is that removing the keycard would hard-kill the machine, which in addition to not being proper shutdown procedure, means all critical data (XYZ position, program, tool libraries, etc.) is lost. Therefore, we've put a call in to TRAK to see if there is a way to add a secondary e-stop to the controller. Pressing the e-stop does not interrupt power to the controller so all data is preserved, but it does completely stop the ability to interact with the controller and stop all axis/spindle movements until the e-stop is cleared. 

RLX Controller Max Current Draw:

</details>

<details>
  <summary>ProtoTrak KMX Mill</summary>

## ProtoTrak KMX Mill

The ProtoTrak machines offer a simple, obvious way to switch them off, but with a major drawback. All of the controllers have an independent 120v connection coming from the control box that only runs the controller itself, meaning the high-current, high-voltage connection to the machine can be safely ignored while still resulting in an effective lockout. The drawback to this is that removing the keycard would hard-kill the machine, which in addition to not being proper shutdown procedure, means all critical data (XYZ position, program, tool libraries, etc.) is lost. Therefore, we've put a call in to TRAK to see if there is a way to add a secondary e-stop to the controller. Pressing the e-stop does not interrupt power to the controller so all data is preserved, but it does completely stop the ability to interact with the controller and stop all axis/spindle movements until the e-stop is cleared. 

KMX Controller Max Current Draw:

</details>

<details>
  <summary>Laguna 14CX Bandsaw</summary>

## Laguna 14CX Bandsaw

All of our Laguna bandsaws have motors too large to AC switch. Luckily, they all also have a limit switch connected to the brake pedal, that turns off the motor when it is pressed. This measures as a very low voltage, low current connection, that is easily interrupted with the signal relay.

</details>

<details>
  <summary>Powermatic PM2820EVS Variable Speed Drill Press </summary>

## Powermatic PM2820EVS Variable Speed Drill Press

Our PowerMatic drill presses have at most a 1HP motor, so the AC switch can be used to toggle them. 

</details>

<details>
  <summary>Jet 8x14 Horizontal Bandsaw</summary>

## Jet 8x14 Horizontal Bandsaw

The Jet 8x14 is a 1HP motor, so it can be interrupted with the AC switch. 

</details>

<details>
  <summary>SawStop Pro 3HP</summary>

## SawStop Pro 3HP

The SawStop is a tricky one. Since it is a 220V and 3HP machine, the AC switch is not sufficient for turning it on/off directly. However, there is a contactor already built into the machine. By putting the AC switch between L1 and A1 of the contactor, you can both power the access control, as well as interrupt power to the switching system. 

</details>

<details>
  <summary>Powermatic PM2800B Drill Press</summary>

## Powermatic PM2800B Drill Press

Our PowerMatic drill presses have at most a 1HP motor, so the AC switch can be used to toggle them. 

</details>

<details>
  <summary>Laguna DB126 Sander</summary>

## Laguna DB126 Sander

the DB126 has a motor too large for an AC switch. There are no interlocks or secondary ways to internally shut it off. A custom solution may be needed for this device. The most likely solution is to integrate an AC switch and a contactor to make a bigger/stronger AC switch for these devices.

</details>

<details>
  <summary>Laguna 186BX Bandsaw</summary>

## Laguna 186BX Bandsaw

All of our Laguna bandsaws have motors too large to AC switch. Luckily, they all also have a limit switch connected to the brake pedal, that turns off the motor when it is pressed. This measures as a very low voltage, low current connection, that is easily interrupted with the signal relay.

</details>

<details>
  <summary>Laguna SS24T Spindle Sander</summary>

## Laguna SS24T Spindle Sander

The SS24T has a 1HP motor, so it can be controlled with the AC switch.

</details>

<details>
  <summary>Laguna PX20 Planer</summary>

## Laguna PX20 Planer

The PX20 has a limit switch on the hood, that a signal relay can go in series with to control the machine. 

</details>

<details>
  <summary>Laguna JX8 Jointer</summary>

## Laguna JX8 Jointer

The JX8 has a knee stop bar on it, that internally is a limit switch. A signal relay in series with this will stop the motor from moving. 

</details>

<details>
  <summary>Festool KS120 Miter Saw</summary>

## Festool KS120 Miter Saw

The KS120 has a max current draw of 13A, so the AC Power Switch can be used to run it. 

The KS120 is normally run connected to the plug on the Festool vacuum. The vacuum and the saw together would be close to the limit of the AC power switch. Therefore, the switching element should go between the vacuum and the saw. This allows the saw to still turn on the vacuum when it is used. 

</details>

<details>
  <summary>Jet Scroll Saw TSS18</summary>

## Jet Scroll Saw TSS18

The JET scroll saw is only a 1/16HP motor, so it can easily be interfaced with using an AC switch. 

</details>

<details>
  <summary>ShopSabre IS510 CNC Router</summary>

##ShopSabre IS510 CNC Router

The ShopSabre machine is an excellent candidate for a USB switch. Without the keyboard and mouse, there is no way to move/manipulate the machine. 

</details>

<details>
  <summary>ShopBot 5 Axis CNC Router</summary>

##ShopBot 5 Axis CNC Router

Unknown, todo once the machine is set up

</details>

<details>
  <summary>Panel Saw</summary>

## Panel Saw

The Panel Saw will probably just be an AC switch on the power to the saw itself, which seems to just be a normal circular saw.

</details>

<details>
  <summary>Haas TM1P CNC Mill</summary>

## Haas TM1P CNC Mill

On Haas machines, we've found the best solution is to go in series with the door interlock switch. This provides a low-voltage, easy-to-adapt interface for a signal relay. With the door interlock stuck in the open position, you cannot complete the machine startup sequence, spin the spindle, turn on coolant, or execute programs. 

</details>

<details>
  <summary>Haas ST10 CNC Lathe</summary>

## Haas ST10 CNC Lathe

On Haas machines, we've found the best solution is to go in series with the door interlock switch. This provides a low-voltage, easy-to-adapt interface for a signal relay. With the door interlock stuck in the open position, you cannot complete the machine startup sequence, spin the spindle, turn on coolant, or execute programs. 

</details>

<details>
  <summary>OMAX MicroMax Water Jet</summary>

## OMAX MicroMax Water Jet

The OMAX MicroMax is a perfect candidate for a USB switch. Without the keyboard and mouse, all you can do on the machine is turn on/off the pump's low-pressure side, or press the e-stop. 

</details>

<details>
  <summary>Fablight 4500 Laser Cutter</summary>

## Fablight 4500 Laser Cutter

The Fablight 4500 has a small key interlock on the front panel, that can be piggybacked off of with a signal relay. 

</details>