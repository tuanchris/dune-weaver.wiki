## Assembly instructions

- Assemble the IKEA leg upside down

  ![image](https://github.com/user-attachments/assets/f8c8c7ad-ae7d-4f9d-9068-21b7ea13a796)

- Add the base and secure the base aligner underneath with 4 M4x15mm self-tapping wood screws 

  ![image](https://github.com/user-attachments/assets/545356af-cfdb-41e8-a560-68026f420120)

  ![image](https://github.com/user-attachments/assets/d47ec8d0-81f7-477d-91ab-a14728a90063)


- Connect the motor cable, add the motors and secure the motors to the holder with 4 M3x10mm machine screw for each motor. Secure the motor with the aligner to the base with 2 M4x15mm self-tapping wood screws for each motor.

  ![image](https://github.com/user-attachments/assets/5d8ba3e8-9af6-4d10-a966-850a60148e24)

- Add the bearing to the outer bearing holder like so. Secure with M4 set screws or scale the model for a tight press fit. You can also use a dap of glue to hold the bearing in place.
  
  ![image](https://github.com/user-attachments/assets/c8bbcad4-1e62-49d2-a1cb-50b41d516e98)

- Add the inner bearing to the angular gear and glue it in place. Wait for the glue to completely dry.
  
  ![image](https://github.com/user-attachments/assets/16aa368f-0e6f-4513-9ee1-00dffb58f412)

- Press fit the angular gear to the bearing. Add set screws or glue to secure it in place. Make sure that the inner bearing moves when the angular gear moves.
  
  ![image](https://github.com/user-attachments/assets/a04a6eb0-dc0a-43da-aa18-ab2e7c3e16a9)

- Add the assembly to the base and secure with 4 M4x15mm self tapping screws. 

  ![image](https://github.com/user-attachments/assets/e729626f-c351-4b7e-93c9-75bf8c0e50aa)

- Add the radial arm and the inner spur gear 

  ![image](https://github.com/user-attachments/assets/21bfc4c9-c47c-473d-84d3-2552d7d0a6c7)

- Secure the Raspberry Pi 2W (with usb cabled attached). Then secure the dlc32 board on top of the usb cable. You'd want to stop here and move on to [Electronics](https://github.com/tuanchris/dune-weaver/wiki/Dune-Weaver-Pro-Assembly-Instructions#electronics) to make sure everything is working, before moving on with the wiring. 

  ![image](https://github.com/user-attachments/assets/64c38b08-4a51-4c82-90f2-693026966c61)

- After you're done with the wiring, you can put the electronics cover on 

  ![image](https://github.com/user-attachments/assets/93746c82-eaa0-4b40-94cd-cfe5cc83bfab)

- Trace and cut out the EVA to the shape of the wooden base. You may add a dab of glue to the edge if your EVA foam curls up, but don't add too much glue. 

  ![image](https://github.com/user-attachments/assets/07df0be2-7f2d-40ff-9f4b-2b26ffb54284)

- Add the led wires 
  
  ![image](https://github.com/user-attachments/assets/480323c1-0def-4306-abdb-f44bb7b20141)


- Assemble the enclosure around the wooden sand bed like so

  ![image](https://github.com/user-attachments/assets/e5a75def-2658-4d25-9a23-6ecb6af12f9a)
  ![image](https://github.com/user-attachments/assets/c6350219-d969-490c-9e70-f98c872f2e81)
  ![image](https://github.com/user-attachments/assets/3cb00146-5c3f-4620-9a7c-565d4dc90d8d)

- You may want to caulk the bottom of the sand bed to prevent sand from getting out

  ![95045983-0E2D-4DC2-A736-7BE6EFB7871C_1_105_c](https://github.com/user-attachments/assets/d222212c-386a-49a3-b203-dcc12af41857)


- Add about 1.4kg of sand and the magnetic ball. You'd want the sand to cover about 25% of the height of the magnetic ball. Install the LEDs and solder in the connection 

  ![image](https://github.com/user-attachments/assets/6ef59175-a351-4f1f-be8c-8dd637510733)

- Add the LED cover to the glass and put the glass ring on

  ![image](https://github.com/user-attachments/assets/8100716f-31ae-47d8-9166-26418c70dcdf)
  ![image](https://github.com/user-attachments/assets/66017fd8-80eb-4e43-9ec0-c08af7163512)

- Put the sand bed on the four legs. Add the glass ring with the glass on top

  ![image](https://github.com/user-attachments/assets/5a8d648b-32f4-4a19-8cdc-b27947f5c820)


## Wiring
<img style="max-width: 100%; height: auto; aspect-ratio: 886/1030;" alt="image" src="https://github.com/user-attachments/assets/1188396f-ad3c-48c4-9fba-2ddee426e36d" />

- Add the Pi Zero 2W and wire them to the DLC32. If you still use WLED (not recommended anymore; check out [DW LEDs](https://github.com/tuanchris/dune-weaver/wiki/DW-LEDs-%E2%80%90-Native-LED-Controller)), attach the ESP32 as well. 

- If you have an USB-a to micro USB adapter, simply skip this step and plug the dlc32 into the pi (not the power port). If not you can set up UART over pins. There are some additional steps as outlined [here](https://github.com/tuanchris/dune-weaver/wiki/Deploying-backend-code#setting-up-uart-over-pin). 

- Set the 3 switches under the motor drivers to off for both axes
- Adjust Vref values using the instructions [here](https://github.com/tuanchris/dune-weaver/wiki/Setting-VREF).


- With this design, I use a single 12V 5A to power everything. Whether or not you can use the same power supply depends on the LED that you choose. My LED is 12V WS2815 60 LEDs/m. If you have more LEDs/m, you may need to increase the power supply's current.
- I use Duponts wires to power the Pi Zero 2W, and ESP32 board. These wires are known to cause a lot of problems, so after confirming everything works, you can consider soldering the connections in. 
- Confirm that all electronics work first, before you put everything in place.
- Connect the power cable to the female 12V plug and run the power wires through the steel tube
  
  ![F40CD8AA-4426-4F24-A531-BF897C314440_4_5005_c](https://github.com/user-attachments/assets/99adc955-2e15-48c7-9777-24906e2f9e8b)

- Refer to the wiring diagram, create a plug here so that we can take off the LED when taking off the table top
  
  ![9845BDBD-2C14-486D-9744-4D2E84227B5F_1_102_o](https://github.com/user-attachments/assets/71b1e2d3-2f55-4671-9b2e-ea05acb14535)

- The green cable is the data cable, will be connected to pin 16 on the ESP32 
  
  ![203DE44B-2DC4-4856-8BA0-BEB30C1BE114_1_102_o](https://github.com/user-attachments/assets/84ededdb-d60f-48a4-9343-027cbf334ed7)