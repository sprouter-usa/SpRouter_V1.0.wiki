# Unpacking SpRouter
The following checklists ensure you have all of the necessary components and tools to complete the install of your new SpRouter system!
***
## "DIY" kit
|Component|Qty|
|----|---|
|SpRouter|1|
|Black M5 Screws|2|
|GX12 6-pin 10ft cable|1|
|JST Harness|1|
|Load Board|1|
|Tach Board|1|
|1/16" Heat shrink tubing|3|
|White wire with screw terminal|1|

|Tool|Use|
|----|---|
|3mm??? Allen key| Mount SpRouter to gantry|
|Long #1?? Phillips head screw driver| Open Makita router|
|#2?? Phillips head screw driver| Open/close SpRouter front cover|
|Small flat head screw driver|Load board screw terminals|
|Soldering iron|Solder potentiometer wires|
|Wire cutters and strippers| Cut/strip Makita potentiometer wires|
|High temperature hot glue| Mechanically secure the Hall effect sensor|


## "Plug and Play" (P&P) kit
|Component|Qty|
|----|---|
|SpRouter|1|
|Black M5 Screws|2|
|GX12 6-pin 10ft cable|1|
|JST Harness (leave attached to router)|1|
|Converted Makita router|1|
|White wire with screw terminal|1|

|Tool|Use|
|----|---|
|3mm??? Allen key| Mount SpRouter to gantry|
|#2??? Phillips head screw driver| Open/close SpRouter front 

***
# Initial Install Steps - Both kits
1. Power off Masso controller and unplug power supply box from mains supply. Press the power button on the power supply box to discharge internal power supply. 

2. Open the Masso controller by removing the four M5??? Allen screws on the front panel using a 3mm??? Allen key. Set screws aside and swing open controller. In the harness below the G3 controller, there is an unconnected white wire secured by a zip-tie. Free the wire and connect it to the included white wire using the single screw terminal. The other end of the wire should be routed to the top right corner of the G3 controller. There is an unpopulated connector labelled "+24V"???. With a small flat head screw driver, loosen the screw terminal. Then insert free end of the white wire and tighten the screw terminal. Give wire a gentle tug to confirm a good connection. The Masso controller can now be closed and the M5??? screws reinstalled and tightened.

*** 
# Converting Router - "DIY" Kit Only! "P&P" Kits, skip to next section below.
The process to convert a router is straight forward but requires a few more tools and patience. Let's get started!

1. Make sure router is unplugged from mains. Open the router using a long #1??? Phillips head screw driver.
<p align="center" width="100%">
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/56d06be3-7122-4a41-9bbc-16e327b2fb17"/>
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/f9efc625-8444-4ac9-b62d-a99d8392e004"/>
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/ef826f9f-1c85-49e6-9bc8-4d549ea8ade4"/>
</p>

***
2. Remove terminal block for AC power.
<p align="center" width="100%">
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/6ad0d938-c314-44d8-8ed3-e5a749aad19f"/>
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/6cd96fc1-bf98-4e20-94cb-144bd1e50df6"/>
</p>

***
3. Bring in the Load Board and make sure the screw terminals are fully open. Then position it so the terminal next to the word "Mains" is facing the black and white wires coming from the power cord; toward the rear of the router. Gather and twist the strands of each wire, insert into the screw terminal and tighten screw, one at a time. We recommend starting with the black/white mains pair. Once all wires and the load board are secured, make sure the wires are tucked away so they won't be pinched by the lid when it is reinstalled later.

|Wire Pair|Terminals (respectively)|
|----|--------|
|Black/White|Mains L/Mains N|
|Black/Red|Router L/Router N|

<p align="center" width="100%">
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/6ad0d938-c314-44d8-8ed3-e5a749aad19f"/>
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/6cd96fc1-bf98-4e20-94cb-144bd1e50df6"/>
</p>

***
4. This next step requires the soldering iron. Measure the red, white, and black wires attached to the red speed adjusting potentiometer starting at the black "brain box" inside the router and make a mark at 1.250". Cut the three wires and strip about 1/16" of the insulation from each wire. Then, tin each wire. **Important** Slide the included heat-shrink tubing onto the wires and tuck them as far away from the solder joints. Bring in the included three wire harness with three tinned ends and solder them according to the chart below. Finally, slide the heat-shrink tubing over the solder joint and apply heat.

|"Brain Box" wire|Three wire Harness|
|----|--------|
|Red|Red|
|White|Yellow|
|Black|Black|

<p align="center" width="100%">
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/6ad0d938-c314-44d8-8ed3-e5a749aad19f"/>
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/6cd96fc1-bf98-4e20-94cb-144bd1e50df6"/>
</p>

***
5. Bring in the "Tach Board" assembly and install it where the speed adjusting potentiometer used to be. The long-legged three terminal component (Hall effect sensor) is supposed to be bent as it is and the head goes in the small pocket in the router housing. It should naturally drop into place as the "tach board" assembly is lowered into position. Once in position, use the high temperature hot glue gun to apply glue in the pocket and secure the Hall effect sensor. Position the sensor as close to the router housing as possible, but without touching it. This will allow the glue to provide a level of vibration isolation/dampening as well as mechanical mounting. Once the glue has cooled, bring in the connectors from the Load board and the router Brain box and install onto the Tach board. See picture(s) below for positioning. As with the Load board wiring, make sure to tuck the wiring into the channels so it won't be pinched by the router lid. Finally, bring in the included long wiring harness and make the final connections to the Tach board. 

<p align="center" width="100%">
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/6ad0d938-c314-44d8-8ed3-e5a749aad19f"/>
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/6cd96fc1-bf98-4e20-94cb-144bd1e50df6"/>
</p>

***
6. Congratulations! You have completed the conversion of your router! The last step is to close things up. Again, check the wires to make sure they are clear of any pinch points; the best thing to do is make sure they follow the path(s) of the original wiring inside the router. Bring in the router lid and fish the long wires through the hole where the original red potentiometer used to go, then press it into place. We have found getting the front started first and then leaning the lid back and pressing down works best. Take your time here and once the lid is full seated, flip the router over and reinstall the 4 Phillip head screws. If you find the screws are fighting you or squeaking a lot while tightening, try backing out the screw and trying it in a different hole. The screws are aggressive and tend to cross thread/cut new threads in the plastic.

<p align="center" width="100%">
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/6ad0d938-c314-44d8-8ed3-e5a749aad19f"/>
    <img width="30%" src="https://github.com/sprouter-usa/SpRouter_V1.0/assets/144474513/6cd96fc1-bf98-4e20-94cb-144bd1e50df6"/>
</p>

***
# Mounting SpRouter - Both Kits
1. Install converted router in the gantry clamp with the power cord facing to the left (while looking at the machine head on). Position as desired and tighten the two Allen screws, securing the router to the gantry.

2. Open the SpRouter front panel by removing the small Phillips head screw. Position the SpRouter on the gantry clamp in front of the router, where the four threaded mounting holes are. Make sure the hinge of the SpRouter unit faces to the left. Install the two black M5 screws and tighten with the 3mm??? Allen key. Snug is tight enough, over-tightening can crack the plastic housing.

3. With the SpRouter front panel still open, install the JST harness to the top two connectors on the PCB. Close the front panel and secure with screw. Again snug is enough, over-tightening can strip the plastic.

4. Connect the GX12 6-pin cable to the top left connector on the SpRouter. Route cable through cable chain to the Masso controller. Connect to mating GX12 connector on the bottom of the controller. 

***
# System Test
All of the necessary connections have been made and a basic operational test can now be performed to verify the SpRouter install. After this test, we will configure the Masso controller to work with the SpRouter and then perform a final functionality test; after which installation will be complete! The following table will familiarize you with the front panel controls/features of the SpRouter.

|Front Panel Feature|Function|
|-------------------|--------|
|Knob|"Local" speed control of router (emulates the original red dial for speed control)| 
|Switch|Control mode selection: Up = Remote, Down = Local|
|Recessed button|SpRouter controller reset|
|OLED Display|Displays: Splash screen, Real-time RPM, Relative cutter load|

Make sure the Control Mode switch is in the down position and the knob is fully counter-clockwise. This sets the SpRouter to Local control and the requested RPM at a minimum. Now, plug the router back into the Masso power supply box and power on the Masso controller. The boot-up splash screen should appear on the OLED screen of the SpRouter which will display the hardware and firmware versions for about four seconds. After which, the main (and only) operational screen will appear with 0 RPM and the relative Load bar at a minimum. Next, make sure the router is secure in the gantry clamp and the collet is tight (preferably with no cutter for this test). Then, after cycling the emergency stop button on the Masso like normal, navigate to the F2??? screen and press the "Spindle CW" button. The router should spin to life as usual, but unlike before you now know what RPM it is spinning at! (if you do not see the RPM value updating, see the section on Troubleshooting). Now that it is spinning, rotate the knob on the SpRouter front panel and the router should speed up and the RPM on the display change accordingly. If all is well, turn off the router as it is now time to configure the Masso.

***
# Configuring Masso controller
The Masso controller needs to be configured in the same way as if you just installed a real spindle. With the Masso powered on navigate to the spindle settings:

F1 -> Enter password to unlock settings -> Spindle Settings

Select the entry box for "RPM at 10V" and enter 30000, since the max speed of the Makita router is 30K RPM. This maps the 0-10V analog spindle speed control voltage outputted from the Masso to 0-30K RPM. Now, here is a small operational issue: The Masso will now allow you to request any speed between 0 and 30K RPM and will output the proportional voltage to the SpRouter, however the Makita router only supports rotation speeds between 10K-30K RPM. If you request a speed below 10K RPM, the SpRouter will treat it as if you requested 10K RPM; the minimum the Makita router supports.

***
# Final system test
For this final test, move the switch on the front panel of the SpRouter to the Up position. This places the SpRouter in the Remote Control mode. It's good practice to turn the Local control knob fully counter-clockwise when switching to Remote mode so there aren't any high-speed surprises when switching back to Local control mode. On the F2??? screen of the Masso, there is an entry box to the right of the "Spindle CW" button. Type in any RPM between 10K-30K and then press the "Spindle CW" button and the Router will turn on at that speed! To change the speed, you can stop the router, type in a new speed, then start the router again. Or while the router is running, simply type in the new speed and press the "Spindle CW" button again and the router speed will change. You may notice there is a disagreement between the requested RPM and the actual measured RPM being displayed on the SpRouter OLED screen. This is due to imperfections and small errors in the analog circuitry but have been characterized to agree typically within ~5%??? across the entire RPM range. 

If you have made it to this point and everything has worked as described, then your SpRouter installation is complete!!!!  Congratulations; we hope this system will help provide you with important feedback and controls of your router; allowing you to optimize your cutting speeds and feeds and extend the life of your cutters... all without the large upfront expense and complexity of a true spindle system. If you have any issues, questions, feedback or suggestions, please feel free to email us or open a Github issue and we will address it as soon as we can . Thank you and happy carving!


