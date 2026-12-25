# Car Radar

A car tracking and anti-theft prototype using an ESP32, with a live web map. The hardware is simulated in [Wokwi](https://wokwi.com) and the GPS position is faked in code.

## Features
- Live car position, trail and estimated speed on a map
- Arm and disarm with a push button
- Theft alert: movement while armed
- Impact alert: sudden hit, armed or not
- LED, buzzer and OLED feedback

## How it works
```
MPU6050 + button -> ESP32 -> Wi-Fi -> MQTT broker -> map.html in the browser
```
The ESP32 reads the motion sensor about every 50 ms (longer while an alarm sounds). It sends position and status over MQTT every 2 seconds, and immediately on an alert.

| State | Meaning |
|---|---|
| DISARMED | Car in use; the simulated position moves |
| ARMED | Car parked; current sensor values are saved |
| THEFT | Armed, and readings changed by more than 0.3 g in total |
| IMPACT | Total acceleration above 1.8 g |

## Wiring
| Part | Pin | ESP32 |
|---|---|---|
| MPU6050 | VCC, GND, SDA, SCL | 3V3, GND, 21, 22 |
| SSD1306 OLED | VIN, GND, DATA, CLK | 3V3, GND, 21, 22 |
| LED (with 220 ohm resistor) | Anode, cathode | 2, GND |
| Buzzer | Pin 2, pin 1 | 4, GND |
| Push button | 1.l, 2.l | 18, GND |

## Run it
1. In Wokwi, create an ESP32 project with the parts above and `sketch.ino`.
2. Add the libraries PubSubClient, Adafruit SSD1306 and Adafruit GFX Library.
3. Start the simulation.
4. In this folder, run `python -m http.server 8000`.
5. Open `http://localhost:8000/map.html`.

The MQTT topic must be the same in `sketch.ino` and `map.html`.

## Limitations
- GPS is simulated.
- The public MQTT broker has no privacy or login. Do not send real location data through it.
- Alert thresholds have not been tuned on a real car.

## Next steps
- Real GPS module (NEO-6M) and 4G
- Private broker with authentication and encryption
- Multiple cars
- Custom PCB in KiCad