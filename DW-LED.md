# DW LEDs - Native LED Controller

## Overview

**DW LEDs** (Dune Weaver LEDs) is a native LED control system built directly into Dune Weaver, providing an alternative to WLED for controlling WS281x LED strips. Unlike WLED which requires a separate ESP device, DW LEDs runs directly on your Raspberry Pi, offering tighter integration with your sand table's pattern execution and state management.

### Supported GPIO Pins

DW LEDs uses **PWM-capable GPIO pins** for reliable signal timing. Supported BCM pins:

- **GPIO 12** (PWM0) - Default, recommended
- **GPIO 13** (PWM1)
- **GPIO 18** (PWM0)
- **GPIO 19** (PWM1)

## Wiring Diagram

```
Raspberry Pi                    WS281x LED Strip
┌─────────────┐                ┌──────────────┐
│             │                │              │
│  GPIO 12 ───┼────────────────┼─→ DIN        │
│             │  (via level    │              │
│  GND ───────┼────shifter)────┼─→ GND        │
│             │                │              │
└─────────────┘                │  5V/12V ←─────── Power Supply
                               │              │
                               └──────────────┘
```

**Important Connections:**

1. **Data**: GPIO pin → Level Shifter (Optional) → LED Strip DIN
2. **Ground**: Share common ground between Pi, LEDs, and power supply
3. **Power**: LED strip 5V/12V from dedicated power supply (NOT from Pi!)
- **Logic Level Shifter** (Optional) - Converts 3.3V GPIO to 5V for LED data signal

### Configure in Dune Weaver

1. Navigate to **Settings** page
2. Under **LED Controller**, select **DW LEDs**
3. Configure the following:
   - **Number of LEDs**: Total LED count in your strip (default: 60)
   - **GPIO Pin**: BCM pin number (default: 12)
   - **Pixel Order**: Color order of your LEDs (default: GRB)
4. Click **Save Settings**

## Automation Features

### State-Based Effects

DW LEDs can automatically change effects based on your sand table's state:

#### Playing Effect
Activates when the table is drawing a pattern. Configure:
1. Set up your desired effect, palette, speed, intensity, and colors
2. Click **Save Current** under "Playing Effect"
3. LEDs will automatically apply these settings when patterns execute

#### Idle Effect
Activates when the table has been idle for a specified time. Configure:
1. Set up your desired effect settings
2. Click **Save Current** under "Idle Effect"
3. LEDs will automatically apply when the table is idle

#### Auto Turn Off
Automatically turns off LEDs after prolonged inactivity:
1. Enable **Auto Turn Off** toggle
2. Set timeout duration in minutes (1-1440)
3. Click **Save Timeout Settings**
4. LEDs will turn off after the specified idle time

## API Endpoints

DW LEDs exposes REST API endpoints for programmatic control:

### Power Control
```bash
POST /api/dw_leds/power
Content-Type: application/json

{
  "state": 1  // 0=Off, 1=On, 2=Toggle
}
```

### Set Brightness
```bash
POST /api/dw_leds/brightness
Content-Type: application/json

{
  "value": 50  // 0-100
}
```

### Set Effect
```bash
POST /api/dw_leds/effect
Content-Type: application/json

{
  "effect_id": 8  // Effect ID (0-15)
}
```

### Set Palette
```bash
POST /api/dw_leds/palette
Content-Type: application/json

{
  "palette_id": 12  // Palette ID (0-58)
}
```

### Set Colors
```bash
POST /api/dw_leds/colors
Content-Type: application/json

{
  "color1": [255, 0, 0],    // RGB array
  "color2": [0, 255, 0],
  "color3": [0, 0, 255]
}
```

### Set Speed/Intensity
```bash
POST /api/dw_leds/speed
Content-Type: application/json

{
  "speed": 200  // 0-255
}

POST /api/dw_leds/intensity
Content-Type: application/json

{
  "intensity": 150  // 0-255
}
```

### Check Status
```bash
GET /api/dw_leds/status

Response:
{
  "connected": true,
  "power_on": true,
  "num_leds": 60,
  "gpio_pin": 12,
  "brightness": 35,
  "current_effect": 8,
  "current_palette": 0,
  "speed": 128,
  "intensity": 128,
  "colors": ["#ff0000", "#000000", "#0000ff"],
  "effect_running": true
}
```

## Troubleshooting

### LEDs Don't Light Up

**Check Power:**
- Verify 5V/12V power supply is connected and adequate for LED count
- Check power supply is turned on
- Measure voltage at LED strip (should be ~5V)

**Check Data Connection:**
- Verify GPIO pin number matches configuration
- Check level shifter connections
- Try connecting data wire directly (temporarily, for testing)

**Check Ground:**
- Ensure common ground between Pi and LED power supply
- Check all ground connections are secure

### LEDs Show Wrong Colors

**Pixel Order Issue:**
- Try different pixel order settings (GRB, RGB, RGBW, GRBW)
- Most WS2812B strips use GRB

**Power Issue:**
- Insufficient power can cause color errors
- Use dedicated power supply, not Pi power

### LEDs Flicker or Glitch

**Signal Quality:**
- Add or check logic level shifter
- Keep data wire short (< 1 meter from Pi to first LED)
- Add 330-470 ohm resistor between GPIO and data line

**Power Supply:**
- Use quality 5V/12V power supply with adequate current
- Add 1000µF capacitor across LED strip power/ground

**Software:**
- Ensure using PWM-capable GPIO pin (12, 13, 18, or 19)
- Check no other software is using the GPIO pin

### "Failed to initialize NeoPixel hardware"

**Library Issues:**
```bash
docker compose pull
docker compose restart
```
