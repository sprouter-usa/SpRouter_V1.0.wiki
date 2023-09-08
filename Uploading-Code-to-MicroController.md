Uploading code to the microcontroller requires the following parts:

- Arduino UNO
- Arduino IDE
- USB cable
- Male-to-Female jumper wires (ideally with DuPont connectors)
- SpRouter connected to CNC controller

The microcontroller running the SpRouter is the venerable ATMega328P, the very same as on a standard Arduino UNO. To upload code to the controller, we will be using the ISP (In-System Programming) method. There are many detailed tutorials online on how to do this so only the most important details will be included below.

# Step 1
Open the SpRouter by removing the screw on the right of the front panel.
Locate the ISP header 