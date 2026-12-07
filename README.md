# Hall Effect Keyboard

A hall-effect keyboard I'm building from scratch (PCB, firmware, software and case), starting with a 3-key test keypad built around an STM32F411 and TI DRV5055 sensors.

**Status:** Breadboard prototype working · 3-key test PCB designed · full keyboard planned

<p align="center">
  <img src="images/breadboard.jpg" width="500"><br>
  <em>Breadboard prototype: STM32F411 reading a DRV5055 hall sensor</em>
</p>


Welcome to my keyboard project! Thank you for visiting and taking the time to view my work. This README will be updated if new changes are made to the project in the future.

**CONTEXT**

This project is about building a hall effect (HE) keyboard from scratch, consisting of a PCB, firmware, software, and case. Switches and keycaps are not included since I am essentially playing the role of a keyboard manufacturer and thereby making my product hot-swappable with most switches and keycaps on the market, like most keyboards are. 



This project is inspired by Optimum Tech's custom 22g mouse, which you can find [here](https://www.youtube.com/watch?v=712C0VWQp_Q). 
He makes very high quality tech - related content. (Picture below for reference)
<p align="center"><img src="images/optimum-mouse.png" width="500"><br><em>Optimum Tech's custom 22 g mouse (image: Optimum Tech)</em></p>

So what is "Hall-effect"?

In the keyboard space, hall effect, or HE (which I'm going to use) refers to the type of switches used in the keyboard.
A keyboard switch is a small object containing a plunger + plastic stem (for keycaps to attach to), a spring, and a supporting housing to hold it all together. 
<p align="center">
  <img src="images/lekker-tikken-medium.png" width="400"><br>
  <em>Wooting's Lekker Tikken Medium HE switch (image: Wooting)</em>
</p>  
<p align="center">
  <img src="images/lekker-exploded.png" width="400"><br>
  <em>Expanded view of the switch: top housing, stem + plunger, spring and bottom housing (image: Wooting)</em>
</p>

Conventional mechanical switches activate (i.e. when a keypress is registered) when the plastic plunger travels below a certain point in the switch, sending a signal to the PCB to activate the key. This point is usually around 1-2mm from the top of the switch, and only allows these switches to be in "on" and "off" modes, since the activation distance (called "actuation point" in keyboard terms) is preset. 
So for example, the cherry MX SPEED switches (Used on the Corsair K70 TKL, one of my former keyboards), have an actuation point of 1.2mm. So if you press the switch down more than 1.2mm from the top, it will activate anywhere below that, and not activate anywhere above that region. 

An HE switch, however, has a small metallic magnet on the bottom of its stem rather than a plastic one. 
Because HE sensors generate a voltage based on the magnetic field around them, you can read a switch's pressed-down position very precisely by matching the voltage to the change in the magnetic field created by varying the position of the magnet
(i.e., pressing the switch stem up and down)
This essentially allows you to freely set the actuation point, and a whole lot of other things we'll get into later since the magnet and sensor output different voltages based on the distance between them. 

History lesson over! Now onto the board.

As this was my first time designing a PCB, I decided to go with a smaller, cheaper keypad first to explore the software and learn the basics of PCB design before scaling it up to a full board, which is much more expensive to fix mistakes on.
Most of my knowledge and learning came from Youtube tutorials, with help from Claude to verify and gather information quickly. 
An inspiration is the below, the Sayodevice O3C, a 3 key keypad commonly used to play games like OSU and Geometry Dash.
<p align="center"><img src="images/sayodevice-o3c.png" width="500"><br><em>Sayodevice O3C 3-key keypad</em></p>


Here is the first breadboard prototype. This was theoretically how the circuit on the PCB should work
Please ignore the worst soldering job ever I promise I have improved
<p align="center"><img src="images/breadboard.jpg" width="500"><br><em>First breadboard prototype</em></p>

https://github.com/user-attachments/assets/7a5eb299-4312-4f18-b00a-a1b7795fc2da

It consists of three hall effect sensors (black things with three legs, right), connected to the STM32 (left). The picture as shown only has one connected as this prototype was only used to play around with the sensor / HE switch and try to output a signal at all 




Here is a picture of the schematic I made. It consists of:

- A USB-C port (bottom left) for the device to plug into the computer 
- A STM32F411 black pill like my breadboard circuit (middle-left, large rectangle), the "brain" of the keypad 
- Three DRV5055 HE sensors from TI (Right), to place the switches + keycaps on 
- A crystal oscillator (Bottom), necessary to time the MCU's actions 
- A 5 to 3.3V voltage regulator next to the USB port 
- Various resistors and capacitors. Most are there as decoupling caps, keeping voltages steady.  
The exception is C14 and C15, which are the crystal oscillator's load capacitors.
<p align="center"><img src="images/schematic.png" width="700"><br><em>Schematic</em></p>

Here is a picture of the PCB layout.
<p align="center"><img src="images/pcb-layout.png" width="700"><br><em>PCB layout</em></p>
