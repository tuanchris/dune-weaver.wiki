## Printing instructions

- Print the enclosure last, starting with the base and the gears
- Confirm the distance of the screw holes of your lazy Susan first before printing the base and the angular gear. 
- Use a smooth plate for the radial arm for the best result. The radial arm and the gears should be printed with 0.12mm layer height for minimal friction caused by layer lines.
- There's a pause after printing the calibrations for two plates: angular gear and radial arm. Remove the calibration lines and continue to print.
- After confirming the electronics works, move on to print the enclosure. 
- Use a smooth plate or an effect plate to print the LED Cover

## Assembly instructions

- Assemble the IKEA leg upside down

![image](https://github.com/user-attachments/assets/f8c8c7ad-ae7d-4f9d-9068-21b7ea13a796)

- Add the base and secure the base aligner underneath with 4 M4x15mm self-tapping wood screws 

![image](https://github.com/user-attachments/assets/545356af-cfdb-41e8-a560-68026f420120)

![image](https://github.com/user-attachments/assets/d47ec8d0-81f7-477d-91ab-a14728a90063)


- Connect the motor cable, add the motors and secure the motors to the holder with 4 M3x10mm machine screw for each motor. Secure the motor with the aligner to the base with 2 M4x15mm self-tapping wood screws for each motor.

![image](https://github.com/user-attachments/assets/5d8ba3e8-9af6-4d10-a966-850a60148e24)

- Add four washers like this

![image](https://github.com/user-attachments/assets/375eadbd-8ecd-4771-8e88-1982f17f851f)


- Secure the inner ring of the lazy Susan to the angular gear with 4 M4x15mm self-tapping wood screws

![image](https://github.com/user-attachments/assets/fcc3c328-ee13-4ac9-8a64-62451946ff5d)

- Add the outer spur gear and secure the outer ring of the lazy Susan to the base with 4 M4x15mm self-tapping wood screws

![image](https://github.com/user-attachments/assets/6131d75e-93a3-4763-8026-a474c3355661)

- Add the radial arm and the inner spur gear 

![image](https://github.com/user-attachments/assets/9a7bc971-0ea0-4710-b813-aac611ca32a3)

- Secure the Raspberry Pi 2W (with usb cabled attached). Then secure the dlc32 board on top of the usb cable. You'd want to stop here and move on to [Electronics](https://github.com/tuanchris/dune-weaver/wiki/Dune-Weaver-Pro-Assembly-Instructions#electronics) to make sure everything is working, before moving on with the wiring. 

![image](https://github.com/user-attachments/assets/64c38b08-4a51-4c82-90f2-693026966c61)

- After you're done with the wiring, you can put the electronics cover on 

![image](https://github.com/user-attachments/assets/d642facd-654e-4082-a846-c872dd99b3fa)


- Assemble the enclosure around the wooden sand bed like so

![image](https://github.com/user-attachments/assets/9e5afcf6-c1e4-4109-a3fd-0263f168b088)

- Put the sand bed on the four legs. Add the glass ring and the glass on top

![image](https://github.com/user-attachments/assets/33bf3e0c-8e72-481c-a9b1-b52269107c57)
![image](https://github.com/user-attachments/assets/108c6d78-3716-4e22-9490-1ddab3b2e496)

## Wiring

![image](https://github.com/user-attachments/assets/173faf3c-8640-4aaa-bfed-4383ebb3fb1e)

- With this design, I use a single 12V 5A to power everything. Whether or not you can use the same power supply depends on the LED that you choose. My LED is 12V WS2815 60 LEDs/m. If you have more LEDs/m, you may need to increase the power supply's current.
- I use Duponts wires to power the Pi Zero 2W, and ESP32 board. These wires are known to cause a lot of problems, so after confirming everything works, you can consider soldering the connections in. 
- Confirm that all electronics work first, before you put everything in place.
- Connect the power cable to the female 12V plug and run the power wires through the steel tube
![F40CD8AA-4426-4F24-A531-BF897C314440_4_5005_c](https://github.com/user-attachments/assets/99adc955-2e15-48c7-9777-24906e2f9e8b)
- Refer to the wiring diagram, create a plug here so that we can take off the LED when taking off the table top
![9845BDBD-2C14-486D-9744-4D2E84227B5F_1_102_o](https://github.com/user-attachments/assets/71b1e2d3-2f55-4671-9b2e-ea05acb14535)
- The green cable is the data cable, will be connected to pin 16 on the ESP32 
![203DE44B-2DC4-4856-8BA0-BEB30C1BE114_1_102_o](https://github.com/user-attachments/assets/84ededdb-d60f-48a4-9343-027cbf334ed7)

