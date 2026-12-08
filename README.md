# Hall Effect Keyboard

Welcome to my keyboard project! Thank you for visiting and taking the time to view my work. This README will be updated if new changes are made to the project in the future.

**Progress Update 12/07/2026**
- Breadboard prototype working and signal successfully read from serial plotter
- PCB ordered, expected arrival mid December
- Currently figuring out case + firmware
- Will do software last

<p align="center">
  <img src="images/breadboard.jpg" width="500"><br>
  <em>Breadboard prototype: STM32F411 reading a DRV5055 hall sensor</em>
</p>

**CONTEXT**

This project is inspired by Optimum Tech's custom 22g mouse, which you can find [here](https://www.youtube.com/watch?v=712C0VWQp_Q). 
He makes very high quality tech - related content. (Picture below for reference)
<p align="center"><img src="images/optimum-mouse.png" width="500"><br><em>Optimum Tech's custom 22 g mouse (image: Optimum Tech)</em></p>

For more information on how keyboard switches work, read [hall-effect-background.md](hall-effect-background.md).

**What makes up a keyboard?** 
A typical keyboard consists of a PCB, firmware, case, switches + keycaps, and (optionally) software for customization for features such as RGB. I am attempting to create the PCB, firmware, software, and case myself. I am designing it to take a variety of switches available on the market, so it will be customizable later if I want to change the sound or feel of the keys.



**PCB**

As this was my first time designing a PCB, I decided to go with a smaller, cheaper keypad first to explore the software and learn the basics of PCB design before scaling it up to a full board, which is much more expensive to fix mistakes on.
Most of my knowledge and learning came from Youtube tutorials, with help from Claude to verify and gather information quickly. 
An inspiration is the below, the Sayodevice O3C, a 3 key keypad commonly used to play games like OSU and Geometry Dash.
<p align="center"><img src="images/sayodevice-o3c.png" width="500"><br><em>Sayodevice O3C 3-key keypad</em></p>


Here is the first breadboard prototype. This was theoretically how the circuit on the PCB should work.
Please ignore the worst soldering job ever I promise I have improved :p
<p align="center"><img src="images/breadboard.jpg" width="500"><br><em>First breadboard prototype</em></p>

https://github.com/user-attachments/assets/7a5eb299-4312-4f18-b00a-a1b7795fc2da

It consists of three hall effect sensors (black things with three legs, right), connected to the STM32 (left). The picture as shown only has one connected as this prototype was only used to play around with the sensor / HE switch and try to output a signal at all 




Here is a picture of the schematic I made. It consists of:

- A USB-C port (bottom left) for the device to plug into the computer 
- A STM32F411CEU6 like my breadboard circuit (middle-left, large rectangle), the "brain" of the keypad 
- Three DRV5055 HE sensors from TI (Right), to place the switches + keycaps on 
- A crystal oscillator (Bottom), necessary since the USB requires an accurate clock
- A 5 to 3.3V voltage regulator next to the USB port 
- Various resistors and capacitors. Most are there as decoupling caps, keeping voltages steady.  
The exceptions are C14 and C15, which are the crystal oscillator's load capacitors.
<p align="center"><img src="images/schematic.png" width="700"><br><em>Schematic</em></p>

Here is a picture of the PCB layout. Feel free to roast my routing......
<p align="center"><img src="images/pcb-layout.png" width="700"><br><em>PCB layout</em></p>
