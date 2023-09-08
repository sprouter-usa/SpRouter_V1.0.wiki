Uploading code to the microcontroller requires the following parts:

- Arduino UNO
- Arduino IDE
- Long USB cable
- Male-to-Female jumper wires (ideally with DuPont connectors)
- SpRouter connected to CNC controller

The microcontroller running the SpRouter is the venerable ATMega328P, the very same as on a standard Arduino UNO. To upload code to the controller, we will be using the ISP (In-System Programming) method with the Arduino UNO as the In-System Programmer. There are many detailed tutorials online on how to do this so only the most important details will be included below.

# Step 1 - Setup ISP programmer
- Install the Arduino IDE if not already on your computer.
- Open example sketch "ArduinoISP": File -> Examples -> 11.ArduinoISP -> ArduinoISP
- Connect the Arduino UNO with USB cable, select COM port and upload.
- Leave your freshly minted ISP programmer connected to the computer.

# Step 2 - Prepare firmware
- Download and extract the latest version of the firmware.
- Open the firmware by double-clicking the .ino file in the firmware directory or through the "Open" dialog(s) in the IDE.
- Test compilation of the firmware. You may need to install additional libraries.
- Once the firmware compiles successfully, configure the following settings:
-- Tools -> Board: "Arduino UNO"
-- Tools -> Programmer: "Arduino as ISP"

# Step 3 - Make physical connections
- Open the SpRouter by removing the screw on the right of the front panel.
- Locate the ISP header located above the OLED ribbon cable. Find image of ISP header pinout for visual reference.
- Make 
