Uploading code to the microcontroller requires the following parts:

- Arduino UNO
- Arduino IDE
- Long USB cable
- Male-to-Female jumper wires (ideally with DuPont connectors)
- SpRouter connected to CNC controller

The microcontroller running the SpRouter is the venerable ATMega328P, the very same as on a standard Arduino UNO. To upload code to the controller, we will be using the ISP (In-System Programming) method with the Arduino UNO as the In-System Programmer. There are many detailed tutorials online on how to do this so only the most important details will be included below.

# Step 1 - Setup ISP programmer
- Install the Arduino IDE if not already on your computer.
- Open example sketch "ArduinoISP": 
> File -> Examples -> 11.ArduinoISP -> ArduinoISP
- Connect the Arduino UNO with USB cable, select COM port and upload.
- Leave your freshly minted ISP programmer connected to the computer.

# Step 2 - Prepare firmware
- Download and extract the latest version of the firmware.
- Open the firmware by double-clicking the .ino file in the firmware directory or through the "Open" dialog(s) in the IDE.
- Test compilation of the firmware. You may need to install additional libraries.
- Once the firmware compiles successfully, navigate to "config.h" in the IDE and change "Hardware Version" to match that silk screened on the SpRouter PCB on the top left corner of the PCB.
- Finally, configure the following settings:
> - Tools -> Board: "Arduino UNO"
> - Tools -> Programmer: "Arduino as ISP"

# Step 3 - Make physical connections
- Open the SpRouter by removing the screw on the right of the front panel.
- Locate the ISP header located above the OLED FPC cable. Find image of ISP header pinout for visual reference.
- Make connections between ISP header on the SpRouter and the ISP programmer (Arduino UNO). ISP pin 1, MISO, is the bottom left pin of the header, immediately above the 2.2uF capacitor. 

| SpRouter ISP Header | Arduino UNO ISP programmer | Function |
|---------------------|----------------------------|----------|
|1|12|MISO|
|2|N.C.|Vcc|
|3|13 |SCK|
|4|11 |MOSI|
|5|10 |RESET|
|6|GND |GND|

- Note: The Vcc pin is not connected (N.C.), or populated on the PCB since the Arduino UNO by default runs on USB voltage, ~5V, and the SpRouter logic runs on 3.3V. As a result, the SpRouter will need to be powered by the CNC controller during programming.

# Step 4 - Upload firmware
- Once all the connections are made and everthing powered up, go to the Arduino IDE with the compiled firmware and Upload:
> Sketch -> Upload Using Programmer
- This upload process is much slower than the standard bootloader method but be patient and wait for the "Upload Finished" message in the IDE.
- If everything went well, the new firmware is on the SpRouter and it will reboot and then be ready for action.

# Step 5 - Clean up
- Disconnect the cables from the ISP header, close and secure the front panel.
- IMPORTANT: In the Arduino IDE, set the programmer back to the default:
> - Tools -> Programmer: "AVRISP mkII"
