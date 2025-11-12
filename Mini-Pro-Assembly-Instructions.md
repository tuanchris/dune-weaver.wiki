## Printing Instructions
- Everything can be printed out of PLA. If you prefer, you can print the gears with PETG, but avoid mixing and matching materials for moving parts (e.g., a radial arm in PLA, a spur gear in PETG).
- Save the magnet cup and the sand bed for for last because you may have to scale this part to fit your particular setup. 
- Print the acrylic holder and test fit for your bowl. I've seen reports of varying sizes for the bowl. If yours don't fit, try a different size from the Patreon page. If you still cannot find a good fit, message me on Discord and I'd love to make adjustments for you. 
- If you're in Europe, you'd have to print the 250mm OD version for the acrylic holder (I heard that it's hard to find 10-inch acrylic over there). 
- If you have a printer bed bigger than 256mm^3, you can also print the acrylic holder in 1 piece.

## 28BYJ-48 version
For the 28BYJ-48 version, print these parts differently. The rest of the parts use the standard files. 

  <img width="624" height="603" alt="image" src="https://github.com/user-attachments/assets/f702722c-b85a-4da5-b9da-4d9629d98849" />


## Assembly instructions
- Start by assembling the electronics and make sure that everything works before mounting them in the bowl. 

- Test fit your bearing to the motor holder and the big angular gear. If needed, add threaded inserts and use M3 set screws (or short screws). 

- Attach the motor wires, sit the two motors in their slots (label the wires so you know what cable is for what axis. Add the motor holder and secure it with 4 M3 screws (corners). You can also secure the motor to the holder, but it's optional.

  <img width="832" height="832" alt="image" src="https://github.com/user-attachments/assets/8116ae62-4995-4bac-ae71-d548abe47b6c" />

- Flip the motor base around and secure the DLC32 to the motor base using 3 M3 screws. The orientation should match as follows. 

  <img width="764" height="669" alt="image" src="https://github.com/user-attachments/assets/01e697dc-3d44-4c11-883a-c57638213646" />

- Add the Pi Zero 2W and wire them to the DLC32. If you still use WLED (not recommended anymore; check out [DW LEDs](https://github.com/tuanchris/dune-weaver/wiki/DW-LEDs-%E2%80%90-Native-LED-Controller)), attach the ESP32 as well. After that, secure the Pi and the ESP32 to the base using M3 screws.

- If you have an USB-a to micro USB adapter, simply skip this step and plug the dlc32 into the pi (not the power port). If not you can set up UART over pins. There are some additional steps as outlined [here](https://github.com/tuanchris/dune-weaver/wiki/Deploying-backend-code#setting-up-uart-over-pin). 

- Set the 3 switches under the motor drivers to off for both axes
- Adjust Vref values using the instructions [here](https://github.com/tuanchris/dune-weaver/wiki/Setting-VREF).

- Add connector for the LED. Make sure the radial arm does not get caught with anything.

  ![F2DCC257-4930-4060-B477-9839C158A174_1_105_c](https://github.com/user-attachments/assets/b2a24b33-5aec-4450-966a-591e6d538d69)
  ![4D6A444B-8718-4889-B77B-ED8E93C2B82D_1_105_c](https://github.com/user-attachments/assets/b14713c3-8782-4861-9c4d-904710fba394)
  ![3715EA27-4A30-4491-9CDA-5E64F7B2C6F4_1_105_c](https://github.com/user-attachments/assets/1122e3a9-3b9a-4b03-95c2-69fb751eb7fa)




- Secure the base to the base holder with m3 screws 

  <img width="1163" height="657" alt="image" src="https://github.com/user-attachments/assets/b5d04f9c-fd18-4818-b0e4-cc0d5ce5bdd0" />

- Assemble the angular gear like this. Depending on the fit, you may want to add some glue so the radial arm won't rotate around. 

  <img width="946" height="731" alt="image" src="https://github.com/user-attachments/assets/4c5f5bf9-8fe8-4f03-bde7-c29c21d3ffea" />


- Add the angular gear, radial arm and two spur gears (the longer one in the center)

  <img width="752" height="758" alt="image" src="https://github.com/user-attachments/assets/dea66e46-f606-4538-b1b5-2e8feef37d6b" />

- Add the LED strip to the sand bed. You should have a connector here so you can easily take off the base. LED strips usually come with both female and male connectors. On the other end, you can use a heat-shrink tube or your preferred method to connect to the DuPont wires. 
- Add the Eva foam to the sand bed, secure it in place using double-sided tape. Don't overlap any tape sections.

  ![37CFB452-17BF-4DF4-8288-0981FEE93921_1_105_c](https://github.com/user-attachments/assets/a91baccd-aa88-496f-901a-eaab3514d566)

- Test fit your two pieces of acrylic holder to the top of the wooden bowl first. The ring should sit flush with the top of the bowl. Next, add the acrylic in place. Everything should fit nicely. Please reach out to me in Discord if you have any problems and I can provide some adjustments.

- Glue (hot or instant) the acrylic holder to the sand bed. If your acrylic holder is printed in two segments, use electrical tape (preferably on the underside) to prevent light leak. You may also want to add some super glue to secure the electrical tape in place.

  <img width="968" height="848" alt="image" src="https://github.com/user-attachments/assets/77a0d4aa-a19c-450f-bf06-90187dfc0291" />

- Cut out a small section of the acrylic holder for the LED wires to come through. 

  ![AFFEC7DE-6F16-4535-940D-51174D61764D_1_105_c](https://github.com/user-attachments/assets/81ba1e24-2e07-4c6f-a429-30bffacc82a7)


- Drill a hole through the wooden base and add a female-to-male DC cable. Make sure that the power cable can connect fully and there's current. Secure the female side with hot glue. 

  ![2D0BD7D6-7AF8-4D15-82AC-41F203CC5395_1_105_c](https://github.com/user-attachments/assets/e70bf5ee-6154-4509-9e9f-2d00410fdcc5)
  ![1ED18CC4-E502-455B-9E6F-2C8DA4D61EEB_1_105_c](https://github.com/user-attachments/assets/d738390e-4a36-4c76-b22d-9b43481f07fe)
  ![50558755-F2CC-4671-9CD6-B221B8250948_1_105_c](https://github.com/user-attachments/assets/a637f1d2-f4f5-4364-9b89-63406dd71d58)

- Use the drill template as a guide at the bottom (thanks, Bill, for the idea), drill two holes to secure the base in place. You can also use thin two-sided tape or other adhesive here. Please be mindful that we don't have a lot of clearance height. Use M3 or M4 10mm wood screws to secure the base holder to the bowl. Make sure that the base holder is level with the bottom of the bowl.  

  <img width="886" height="802" alt="image" src="https://github.com/user-attachments/assets/b4e98570-f846-46c9-88f5-136cd0abe383" />

- Add the motor assembly and secure in place

  <img width="825" height="764" alt="image" src="https://github.com/user-attachments/assets/660a8b42-f814-4951-ae5e-2aa9287afd40" />

- Now, you want to measure the distance from the top of the magnet ring to the top of the bowl in various places (center, fully extended in the four posts' directions). If there are too many discrepancies here, you may have got yourself a bowl with an uneven bottom. Adding a couple of washers in some of the posts may help. 

  <img width="815" height="759" alt="image" src="https://github.com/user-attachments/assets/7c3ff825-891f-4daf-88fa-f1e8d613cd77" />

- The distance in the model is 30.4mm. The height of the sand bed + acrylic holder is 25.75, leaving us a gap of 4.65mm (from the top of the magnet cup to the bottom of the sand bed). The magnet cup depth is 6mm; therefore, we should have the magnet adapter of 6mm + 4.65mm - 1mm (tolerance) = 9.65mm. You'd want to swap out 4.65 with your smallest gap measured above to make sure we have enough clearance. You can then scale the height of the adapter in your slicer. 

- Once I receive enough feedback here, I can standardize a couple of adapter sizes and include them in the model. 

  <img width="699" height="755" alt="image" src="https://github.com/user-attachments/assets/4bc5fab1-443e-4940-bc0e-5989738ac8a8" />

- The sand bed is thin enough that you can use a steel ball here instead of a magnet ball. Make sure that you don't use a ring magnet because the steel ball can be off-center. You also don't need to use big magnets like the DWP. I actually use 3 5x3mm magnets, and they work great. 

- Once the adapter is printed, add it to the magnet cup, add the sand bed + acrylic holder, sand, magnet ball or steel ball, and acrylic. Enjoy the DWMP!


  <img width="728" height="533" alt="image" src="https://github.com/user-attachments/assets/14737b84-690c-4611-a7ee-364e8b28f9f5" />

## Wiring
- If you have an USB-a to micro USB adapter, simply skip the blue and green wires and plug the dlc32 into the pi (not the power port). If not you can set up UART over pins. There are some additional steps as outlined [here](https://github.com/tuanchris/dune-weaver/wiki/Deploying-backend-code#setting-up-uart-over-pin).

  <img style="max-width: 100%; height: auto; aspect-ratio: 886/1030;" alt="image" src="https://github.com/user-attachments/assets/450abd2e-83bb-4399-ba30-b9c8fafcefd7" />


### 28BYJ-48 wiring

  <img style="max-width: 100%; height: auto; aspect-ratio: 1622/1008;" alt="image" src="https://github.com/user-attachments/assets/7830f750-85d2-4abb-b6ef-4f2f85457a0b" />

- Wiring for the 28BYJ-48 is tricky because we have to supply power to 5 components. If you have some lying around, it's recommended to use two five-way Wago connectors for this. If not, you can always bundle the wires together. Use heat sink tube and or solder to secure the connection.
- For the Dupont jumpers, these tend to loosen up the more you connect and disconnect them, so avoid doing that. Use hot glue to secure the connection if needed. 
- For the motor signal wires, if you need to change direction, you should do that in the firmware file instead of physically moving the wires. 