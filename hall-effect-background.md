# So what is "Hall-effect"?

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
