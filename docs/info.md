<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

🧠 How it works
*The DIP switch is used to input a binary code (like a password).
*The buttons (RESET and STEP) control the system:
*RESET clears the current state.
*STEP moves the system forward to check the input.
*The input signals go through a combination of logic gates (AND, OR, NOT) that compare the entered code with the correct one.
*If the correct combination is entered:
*The green LED turns ON (access granted).
*The buzzer stays OFF.
*If the code is incorrect:
*The red LED turns ON and/or the buzzer activates (access denied).

## How to test

*
To use this system, set the DIP switch to enter a 4-bit binary code. The correct password is 0101. After setting the switches, press the STEP button to check the input. If the entered code matches 0101, the green LED will turn on, indicating access is granted. If the input is 1111, the system treats it as a special incorrect case and turns on both the red LED and the buzzer as an alert. Any other combination is also considered incorrect, and the system will deny access (red LED on). You can press the RESET button at any time to clear the inputs and try again.
<img width="1536" height="1024" alt="ccc6f031-042b-4ac9-943b-47124df92481" src="https://github.com/user-attachments/assets/03392955-ecf0-412f-9ba5-d8e64e85defc" /> over here you can check the image.
## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
*Components used
*DIP switch (input code)
*Push buttons (control)
*Logic gates (AND, OR, NOT)
*LEDs (status indication)
*Buzzer (alert)
