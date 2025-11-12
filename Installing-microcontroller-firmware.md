Starting from v2.0, the Dune Weaver software moved away from custom firmware to using fluidnc. 

## Fluidnc install (DW Mini, DW Pro, DW with DLC32)

- Installing fluidnc is super easy. To start, go to the following address using Chrome: https://installer.fluidnc.com
- Click Connect and select the serial port for your Dune Weaver. Then follow the instructions. (you may have to press or hold down the boot button)
- **IMPORTANT**: Since the mini uses unipolar motors, which support was removed from fluidnc after v3.8.3, you'd need to use v3.8.3 for the Mini Dune Weaver. Any other tables would use bipolar motors and you can use the latest version. 
- There are two versions for the Mini Pro. If you use 28BYJ-48 motors, you'd have to install v3.8.3 also. If not, you can use the latest version.
- **IMPORTANT**: If you're using DLC32 board, make sure all switches labeled 1, 2, 3 are off for both x and y axis 
- If you plan to use wifi or Bluetooth (you must choose one), you can choose the corresponding version. Bluetooth works right out of the box, since it's serial connection. You only need to connect the host device (your computer or the pi) to the esp32/dlc32 board using Bluetooth and the serial port should show up. Wifi connection is implemented, but not optimized, so it's disabled by default for now. 
- After installing the firmware, go to File browser, and upload the corresponding config for your table. The config can be found in the `firmware` folder in the root directory of this repo. After that, restart the board. 

  ![image](https://github.com/user-attachments/assets/7f744455-5174-4a9a-993e-f86622866713)

- Go to terminal and confirm the following: 
  - Send command `$J=G91 G21 Y5 F100.0`, the ball should move outwards
  - Send command `$J=G91 G21 X5 F100.0`, the ball should move clockwise
  - If these are not correct, you must revert the direction to make the table work. With the mini, you can swap pin 1-3 or 2-4 to reverse the direction. With the dlc32, you can go to the config and select the corresponding axis to do that. You would want to toggle the invert box for the direction pin. After that, restart the board. 

  ![image](https://github.com/user-attachments/assets/ef0e9124-5578-4274-bb57-6385b4daea20) 

  ![image](https://github.com/user-attachments/assets/ef0e9124-5578-4274-bb57-6385b4daea20)

## grbl install (Dune Weaver with Arduino and CNC Shield)
- Install grbl following instructions [here](https://www.instructables.com/How-to-Installuse-GRBL-With-Your-Cnc-Machine/). If you cannot add a zip library, you can manually copy the grbl folder (inside the unzipped folder) to where Arduino stores your libraries. On my mac, it's `~/Documents/Arduino/libraries`
- Change the following settings with serial monitor. Just type each line into the console and confirm with $$

```
$3=2
$22=0
$100=320
$101=287
$110=900
$111=3000
$120=30
$121=30
$131=10
```
- Go to serial monitor and confirm the following: 
  - Send command `$J=G91 G21 Y5 F100.0`, the ball should move outwards
  - Send command `$J=G91 G21 X5 F100.0`, the ball should move clockwise
  - If these are not correct, you must revert the direction to make the table work. Simply reverse the motor cable (at the shield) for the relevant motor. 

## Sensorless homing

Sensorless homing is complicated and does not work reliably. If you're interested in trying it out, please search our Discord for more information. 