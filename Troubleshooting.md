# Common Troubleshooting Steps

If you encounter issues with your sand table, go through the following troubleshooting steps:

## 1. Ensure the Device Has Power
- Use a **multimeter** to check the power supply.
- Verify that the voltage levels match the required specifications for your components (ESP32, Arduino, motor drivers, etc.).

## 2. Check the Wiring
- Ensure all **connections are properly wired** according to the circuit diagram.
- Verify that no wires are loose, disconnected, or in the wrong position.

## 3. Verify Microcontroller Flashing
- Make sure you **successfully flashed the firmware** onto the microcontroller.
- Try re-uploading the firmware if the device does not respond as expected.

## 4. Inspect Dupont Wires
- **Dupont wires are known to be unreliable**; if you suspect a bad connection, replace the wire.
- Tug on each wire gently to ensure a secure fit in its respective port.

## 5. Fix Motor Direction Issues
- If a **motor moves in the wrong direction**, adjust the wiring:
  - **For CNC Shield (Arduino UNO)**: Simply **reverse the motor cable** at the shield.
  - **For ESP32**:
    - If the stepper motor wiring is **IN1 → IN2 → IN3 → IN4**, swapping **IN1 and IN3** (or **IN2 and IN4**) will reverse the direction.

## 6. Address Stuck Gears
- If the gears **feel stuck or don't move smoothly**, apply a small amount of **lubricant** to improve movement.
- Ensure there is no dirt or debris obstructing the gear mechanism.

Following these steps should resolve most common issues with the sand table. If problems persist, double-check component specifications and firmware settings.

