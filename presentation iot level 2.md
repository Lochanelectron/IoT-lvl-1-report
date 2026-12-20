# Smart Parking System Using ESP32, Ultrasonic Sensor and Blynk

## 1. Objective

The objective of this project was to develop a simple IoT-based smart parking system that detects whether a parking space is occupied using an ultrasonic sensor and displays the parking status in real time on the Blynk mobile application.

## 2. System Working

The HC-SR04 ultrasonic sensor continuously measures the distance between the sensor and an object/vehicle.

The ESP32 calculates the distance based on the time taken for the ultrasonic signal to return.

A threshold distance of **20 cm** was selected for the initial implementation:

* **Distance ≤ 20 cm:** Parking space is considered **PARKED**
* **Distance > 20 cm:** Parking space is considered **EMPTY**

The ESP32 sends both the measured distance and parking status to the Blynk cloud over Wi-Fi. The Blynk mobile application displays the current status and distance.

## 3. Blynk Configuration

A Blynk IoT template named **Smart Parking** was created for the ESP32.

Two virtual datastreams were configured:

| Datastream     | Virtual Pin | Purpose                          |
| -------------- | ----------- | -------------------------------- |
| Parking Status | V0          | Displays PARKED or EMPTY         |
| Distance       | V1          | Displays measured distance in cm |

The Blynk mobile dashboard was configured to display:

* **Parking Status:** `🚗 PARKED` or `🅿️ EMPTY`
* **Distance:** Current ultrasonic sensor measurement in centimeters

The ESP32 was connected to the Blynk device using the Blynk Template ID, Template Name and Auth Token.

## 4. Software Implementation

The ESP32 was programmed using the Arduino IDE with the ESP32 board package and Blynk library.

The program performs the following operations:

1. Connects the ESP32 to the configured Wi-Fi network.
2. Connects the ESP32 to Blynk.
3. Sends a trigger pulse to the ultrasonic sensor.
4. Measures the returning echo pulse.
5. Calculates the distance in centimeters.
6. Compares the distance with the 20 cm threshold.
7. Determines whether the parking space is occupied.
8. Sends the parking status to Blynk through V0.
9. Sends the measured distance to Blynk through V1.
10. Repeats the measurement approximately every second.

## 5. Detection Logic

```text
             Ultrasonic Sensor
                     |
                     ↓
              Measure Distance
                     |
                     ↓
             ESP32 calculates
                distance
                     |
              ┌──────┴──────┐
              ↓             ↓
        Distance ≤ 20 cm   > 20 cm
              ↓             ↓
          🚗 PARKED       🅿️ EMPTY
              │             │
              └──────┬──────┘
                     ↓
                  Wi-Fi
                     ↓
                   Blynk
                     ↓
              Mobile Dashboard
```

## 6. Testing

The system was tested by placing an object within and outside the selected detection distance.

When the object was close to the ultrasonic sensor, the Blynk application displayed:

```text
🚗 PARKED
```

When the object was moved away from the sensor, the application displayed:

```text
🅿️ EMPTY
```

The measured distance was also displayed in centimeters on the Blynk dashboard.

## 7. Result

The smart parking system successfully demonstrates real-time parking-space monitoring using an ESP32 and ultrasonic sensor. The parking status and distance measurements can be monitored remotely through the Blynk mobile application.

# Task 3 – Smart Street Lighting with Node-RED Dashboard

## 1. Project Overview

The project implements a smart street-lighting system using an **ESP32**, an **LDR (Light Dependent Resistor)**, an **HC-SR501 PIR motion sensor**, and a simple **LED** as the street light.

The system automatically changes the LED brightness according to the surrounding light level and motion. The ESP32 sends real-time sensor and lighting information through **HiveMQ Cloud MQTT** to **Node-RED**, where the data is displayed on a **FlowFuse Dashboard**.


## 2. LDR Light Detection

The LDR was connected as a voltage divider:

```text
3.3 V
 |
LDR
 |
 +------ GPIO 34
 |
10 kΩ
 |
GND
```

Testing showed that the LDR value decreases when the sensor is covered and increases under normal room light.

Example readings:

- Normal room light: approximately **1400**
- LDR covered: approximately **194**

A night threshold of **800** was therefore used for the automatic lighting logic.

---

## 3. PIR Motion Detection

The HC-SR501 PIR sensor was connected as follows:

```text
VCC  -> ESP32 5 V / VIN
GND  -> ESP32 GND
OUT  -> ESP32 GPIO 27
```

The PIR detects movement and provides a digital signal to the ESP32.

---

## 4. Automatic Lighting Logic

The LED brightness is controlled using ESP32 PWM rather than a relay.

The implemented logic is:

| Condition | LED State | Brightness |
|---|---|---:|
| Daylight | OFF | 0% |
| Night + No Motion | DIM | 30% |
| Night + Motion | BRIGHT | 100% |

The PWM values used were:

- OFF = `0`
- DIM = `77` (approximately 30% of 255)
- FULL = `255` (100%)

The system therefore saves energy by keeping the street light dim when it is dark but there is no movement, while providing full brightness when motion is detected.

---

## 5. ESP32 and MQTT Communication

The ESP32 was connected to Wi-Fi and successfully connected to **HiveMQ Cloud** using secure MQTT on port **8883**.

The MQTT topics used were:

- `smartstreet/status` – ESP32 publishes sensor and lighting status.
- `smartstreet/control` – reserved for control commands from Node-RED.

The ESP32 publishes status data approximately once per second in JSON format.

Example:

```json
{
  "ldr": 1409,
  "motion": 0,
  "dark": 0,
  "brightness": 0,
  "mode": "AUTO",
  "lightMode": "DAY"
}
```

The implementation also supports the following control modes in the ESP32 code:

- `AUTO`
- `OFF`
- `MANUAL:<0-100>`

The project currently operates in **AUTO mode**, which is sufficient for the required automatic smart-lighting demonstration.

---

## 6. Node-RED Implementation

Node-RED was installed and configured on Ubuntu.

The working environment used:

- Node-RED: **v5.0.7**
- Node.js: **v24.21.0**
- FlowFuse Dashboard package: `@flowfuse/node-red-dashboard`

Node-RED receives MQTT messages from HiveMQ using the topic:

```text
smartstreet/status
```

The MQTT connection was successfully tested and live ESP32 data was received in Node-RED.


## 7. FlowFuse Dashboard

A live dashboard was created using FlowFuse Dashboard.

The dashboard currently displays:

### LDR Reading

A live gauge shows the current LDR sensor value.

### Motion Status

The dashboard displays:

- `MOTION DETECTED`
- `NO MOTION`


### Day/Night Status

The dashboard displays:

- `DAY`
- `NIGHT`

### Light Brightness

A gauge displays the current LED brightness from **0% to 100%**.

## 8. Final Working Flow

The final data flow is:

```text
LDR ─────┐
         │
PIR ─────┼──> ESP32 ──Wi-Fi──> HiveMQ Cloud ──MQTT──> Node-RED
         │                                               |
LED <────┘                                               |
                                                        v
                                               FlowFuse Dashboard
                                                        |
                                  +---------------------+------------------+
                                  |                     |                  |
                              LDR Gauge            Motion Status      Day/Night
                                                                         |
                                                                    Brightness
                                                                       Gauge
```

---

## 9. Testing Results

The complete system was tested successfully.

Example ESP32 results:

```text
LDR: 91   | PIR: 1 | NIGHT | BRIGHTNESS: 100% | MODE: AUTO | MQTT: SENT
LDR: 101  | PIR: 0 | NIGHT | BRIGHTNESS: 30%  | MODE: AUTO | MQTT: SENT
LDR: 1409 | PIR: 0 | DAY   | BRIGHTNESS: 0%   | MODE: AUTO | MQTT: SENT
```

These results confirm that:

1. The LDR detects changes in ambient light.
2. The PIR detects motion.
3. The LED turns off during daylight.
4. The LED becomes dim at night when there is no motion.
5. The LED becomes fully bright at night when motion is detected.
6. ESP32 data is successfully published to HiveMQ.
7. Node-RED successfully receives the MQTT data.
8. The FlowFuse Dashboard displays live operational information.

---

# Task 4 – Intro to RFID and Attendance Logger

## Objective

To interface an RC522 RFID reader with an ESP32, read RFID card UIDs, identify registered users, and log attendance with timestamps to Google Sheets using Google Apps Script.


## 2. RFID UID Reading

The ESP32 was programmed to detect an RFID card and print its UID in hexadecimal format on the Serial Monitor.

The RFID cards were successfully detected.

Example UIDs:

- `2A:D1:69:32`
- `23:BE:F1:0B`

## 3. User Identification

The RFID UIDs were mapped to users in the ESP32 program:

| UID | Person | Attendance |
|---|---|---|
| `2A:D1:69:32` | Alice | PRESENT |
| `23:BE:F1:0B` | Bob | PRESENT |

Unregistered cards are identified as `UNKNOWN` and are not sent to Google Sheets.

## 4. Wi-Fi Configuration

The ESP32 was configured to connect to a Wi-Fi network.

After connecting, the Serial Monitor displays the ESP32 IP address and confirms that the system is ready to scan cards.

## 5. Google Sheets Setup

A Google Sheet was created to store attendance records with the following columns:

| Timestamp | UID | Name | Status |
|---|---|---|---|

Google Apps Script was added to the spreadsheet through:

**Extensions → Apps Script**

The script contains:

- `doGet()` to test the web application.
- `doPost()` to receive attendance data.
- Code to append the attendance record to the spreadsheet with a timestamp.

## 6. Google Apps Script Web App

The Apps Script was deployed as a Web App.

The intended configuration is:

- **Execute as:** Me
- **Who has access:** Anyone, where available
- **Deployment type:** Web app

The generated `/exec` Web App URL was added to the ESP32 program.

## 7. Attendance Data Transfer

When a registered RFID card is scanned, the ESP32 creates JSON data such as:

```json
{
  "uid": "23:BE:F1:0B",
  "name": "Bob",
  "status": "PRESENT"
}
```

This data is sent to the Google Apps Script Web App using HTTPS.

The Apps Script then adds the data to Google Sheets along with the current timestamp.

## 8. Duplicate Scan Protection

A 5-second scan cooldown was added to prevent the same card from being recorded repeatedly when it remains close to the RFID reader.

## 9. Testing

The RFID reader, UID detection, user identification, Wi-Fi connection, and communication with Google were tested successfully.

Example Serial Monitor output:

```text
Card detected!
Card UID: 23:BE:F1:0B
Person: Bob
Attendance: PRESENT
Sending attendance to Google Sheets...
```

During the final Google Sheets test, the ESP32 received:

```text
HTTP Response Code: 403
```

The Google response indicated **"You need access"**. This means the ESP32 reached Google, but the Web App access permissions still need to be corrected.

## 10. Final Step to Complete the Implementation

Open:

**Google Sheet → Extensions → Apps Script → Deploy → Manage deployments**

Verify the Web App settings:

- Deployment type: **Web app**
- Execute as: **Me**
- Who has access: **Anyone**, if available

After changing the settings, redeploy the Web App and copy the latest `/exec` URL into the ESP32 code.

Then test again. A successful result should look like:

```text
HTTP Response Code: 200
Google response: SUCCESS
✓ Attendance recorded successfully!
```

The attendance record should then appear in Google Sheets with:

**Timestamp + UID + Name + Status**

# Task 5 – House Security System

## 1. Objective

The objective of this project was to develop a basic IoT-based house security system capable of:

* Detecting motion using a PIR sensor.
* Capturing images using an ESP32-CAM.
* Activating a buzzer when motion is detected.
* Sending real-time intrusion notifications through the Blynk IoT platform.
* Providing remote access to the ESP32-CAM camera through a Blynk interface.

---

## 2. Motion Detection

The HC-SR501 PIR sensor was connected to GPIO13.

The ESP32-CAM continuously checks the PIR output:

```cpp
int motion = digitalRead(PIR_PIN);
```

When the PIR output becomes HIGH, motion is considered to have been detected.

The system then:

1. Detects the intrusion.
2. Activates the buzzer.
3. Updates the Blynk dashboard.
4. Generates a Blynk intrusion event.
5. Captures a camera image.
6. Optionally saves the image to a microSD card.

---

## 3. Alarm System

The buzzer was connected to GPIO14.

When an intrusion is detected:

```cpp
digitalWrite(BUZZER_PIN, HIGH);
```

The buzzer remains active for a predefined period and is then switched off automatically.

The implemented alarm duration was approximately:

```text
10 seconds
```

A detection cooldown was also included to prevent repeated notifications when the PIR sensor remains continuously triggered.

The cooldown was configured as:

```text
30 seconds
```

---

## 4. Blynk IoT Integration

A Blynk IoT template named:

```text
House Security System
```

was created.

The ESP32-CAM was registered as a device under this template.

### Blynk Datastreams

The following virtual datastreams were configured:

| Datastream | Purpose              |
| ---------- | -------------------- |
| V0         | Motion status        |
| V1         | Alarm status         |
| V2         | ESP32-CAM camera URL |

### Motion

When motion is detected:

```text
V0 = 1
```

When there is no motion:

```text
V0 = 0
```

### Alarm

When the buzzer is active:

```text
V1 = 1
```

When the buzzer is inactive:

```text
V1 = 0
```

### Camera URL

The ESP32-CAM's local IP address is sent to V2 so that the camera webpage can be accessed from the Blynk interface when the phone and ESP32-CAM are connected to the same network.

---

## 5. Blynk Intrusion Notification

A Blynk Event named:

```text
Intruder Detected
```

was created with the event code:

```text
intruder_detected
```

The ESP32-CAM generates the event using:

```cpp
Blynk.logEvent(
    "intruder_detected",
    "Motion detected! Check the security camera."
);
```

When motion is detected, Blynk can send a push notification to the user's mobile device.

The notification system provides real-time awareness of an intrusion without requiring the user to continuously monitor the camera.

---

## 6. Blynk Mobile Dashboard

The Blynk mobile dashboard was configured with:

* Motion indicator
* Alarm indicator
* Camera access button

The dashboard provides a simple interface for monitoring the security system.

The camera button opens the ESP32-CAM webpage using its local network IP address.

Example:

```text
http://192.168.1.123
```

This allows the user to view the camera and capture a current image.

---

## 7. Image Capture

When an intrusion is detected, the ESP32-CAM captures a JPEG frame using the camera interface.

The camera capture operation uses:

```cpp
esp_camera_fb_get();
```

The captured frame can be accessed through the camera web server.

A microSD card can additionally be used to store captured images locally, with filenames generated using the ESP32's runtime value.

Example:

```text
/intruder_123456.jpg
```

For the initial implementation, camera viewing through the ESP32-CAM webpage was prioritized because it simplifies the system and reduces networking complexity.

---

## 8. Overall System Operation

The completed system operates according to the following sequence:

```text
             PIR Sensor
                 │
                 │ Motion
                 ▼
            ESP32-CAM
                 │
       ┌─────────┼─────────┐
       │         │         │
       ▼         ▼         ▼
    Buzzer     Camera    Blynk
      ON       Capture    Event
       │         │         │
       │         │         ▼
       │         │    Mobile Alert
       │         │
       │         ▼
       │     JPEG Image
       │
       ▼
   Audible Alarm
```
## 9. Result

The final implementation successfully demonstrates a basic IoT-based house security system.

The completed system provides:

* Motion detection using a PIR sensor.
* Audible intrusion indication using a buzzer.
* Image capture using an ESP32-CAM.
* Wi-Fi connectivity.
* Blynk IoT integration.
* Real-time mobile intrusion notifications.
* Remote access to the ESP32-CAM camera webpage.
* Optional local image storage using a microSD card.

---

# Red Light, Green Light — ESP32-CAM Squid Game Project

## Objective
Build a motion-detection game inspired by Squid Game, using an ESP32-CAM for video capture, OpenCV for motion detection, and a buzzer for player elimination alerts.

## Architecture
- **ESP32-CAM** runs an Arduino sketch that:
  - Streams live MJPEG video over WiFi at `http://<esp32-ip>:81/stream`
  - Exposes a `http://<esp32-ip>/buzz` endpoint that fires the buzzer on GPIO13 for 800ms
- **Python (OpenCV)** on the laptop:
  - Reads frames from the ESP32-CAM stream (or a laptop webcam for testing)
  - Compares consecutive frames (frame differencing) to compute a motion score
  - Randomly alternates GREEN LIGHT / RED LIGHT phases
  - If motion exceeds a threshold during RED LIGHT, marks the player "eliminated" and sends an HTTP request to `/buzz`

## Firmware Setup (Arduino IDE)
1. Added ESP32 board support via Boards Manager URL.
2. Selected board: **AI Thinker ESP32-CAM**, Partition Scheme: **Huge APP**.
3. Set WiFi SSID/password in the sketch.
4. Flashed with GPIO0 grounded, then removed the jumper and reset to run normally.
5. Confirmed via Serial Monitor that the board connects to WiFi and prints its IP address and stream/buzzer URLs.

## Python Environment Setup (Ubuntu)
1. Created a virtual environment: `python3 -m venv squidgame-env`
2. Activated it and installed dependencies: `opencv-python`, `requests`, `numpy`
3. Configured VS Code to use the venv's interpreter (`squidgame-env/bin/python`) so `cv2` resolves correctly instead of falling back to system Python.
4. Verified with `python -c "import cv2; print(cv2.__version__)"`.

## Testing Progress
- ✅ Python environment fixed — `cv2` imports correctly, script runs.
- ✅ Game logic (red/green light switching, motion detection, on-screen overlay) verified against the laptop webcam.
- 🔄 **In progress:** connecting to the live ESP32-CAM stream — currently hitting a TCP connection timeout to `http://<esp32-ip>:81/stream`.

## Current Troubleshooting (Open Item)
Diagnosing the ESP32-CAM stream timeout by checking, in order:
1. Serial Monitor still shows the board connected with the expected IP
2. The stream URL loads directly in a browser (isolates network vs. Python issue)
3. Both devices are on the same 2.4GHz WiFi network (ESP32 doesn't support 5GHz)
4. ESP32-CAM is powered from a proper 5V/2A supply rather than the FTDI adapter (camera current draw can brown out FTDI power)
5. IP address hasn't changed after a reboot (DHCP reassignment)

## Next Steps
- Resolve the stream connection (network/power check above)
- Once connected, tune `MOTION_THRESHOLD` for the actual game environment and lighting
- Optional: adjust `FRAMESIZE` in firmware for smoother streaming over WiFi

# Task 7: Voice-Controlled Home Assistant using ESP32 and AI

## 1. Objective
Build a smart-home system on an ESP32 that takes voice commands, uses an AI model to understand them, controls LEDs and a motor, and answers general questions by voice.

## 2. System Architecture

```
Hold button -> ESP32 records audio -> WiFi (TCP) -> Python server on PC
   -> Gemini AI: speech understanding + intent + answer (JSON)
   -> Gemini TTS: answer converted to speech
   -> ESP32 receives "led1=on,motor=70" + speech audio
   -> switches LED / motor and plays the reply on the speaker
```

The ESP32 has limited memory and cannot safely call cloud AI services directly. A small Python server on the PC handles the AI calls, which also keeps the API key off the microcontroller.

Key design points:
- **Push-to-talk** was used instead of wake-word detection, which is more reliable for a first build.
- **Streaming protocol:** audio is sent in small length-prefixed frames, so no large buffer is needed on the ESP32.
- **AI returns structured JSON** (`transcript`, `reply`, `actions`). The server validates it before sending short commands such as `led1=on,motor=70` to the ESP32.
- **Device state memory:** the server tracks the state of the LEDs and motor and gives it to the AI, so questions like "is the green light on?" work.
- **Question answering:** general questions are answered by the AI and spoken back.
- **INMP441 handling:** 24-bit samples in 32-bit I2S slots are shifted down to 16-bit, with an adjustable gain.

## 3. Implementation Steps
1. Installed Arduino IDE 2.x and the ESP32 board package (v2.0.17) on Ubuntu, and fixed serial-port permissions (`dialout` group, `brltty` removed).
2. Created a Python virtual environment, installed `google-genai`, and set up a Gemini API key.
3. Wired the components according to the table in Section 2.
4. Ran `hardware_test.ino` to verify each component separately.
5. Started `server.py`, entered WiFi details and the server IP in `home_assistant.ino`, and uploaded it.
6. Tested voice commands, for example "turn on the red light", "run the fan at 60 percent", "what is the capital of France?"

## 4. Problems Faced and Solutions

| Problem | Solution |
|---|---|
| INMP441 did not produce usable audio | Added a laptop-microphone mode (`python server.py --laptop-mic`). The ESP32 button still controls recording, but the voice is captured from the laptop. Likely causes to check on the INMP441: unsoldered pins, L/R pin wiring, channel setting, swapped SCK/WS/SD wires. |
| `No module named 'numpy'` on the server | `sounddevice` needed numpy. Fixed by installing numpy and by switching the code to `RawInputStream`. |
| Speaker is small and low power | Amplifier on 3.3 V, software volume limited, gain pin left at default. |
| Server appeared to "hang" when typing commands | The server occupies its terminal. Stop it with Ctrl+C, run other commands in a separate terminal. |

## 5. Results
*(Fill in after your final test.)*

- [ ] LEDs switch on/off by voice
- [ ] Motor starts, stops and changes speed by voice
- [ ] Questions are answered and spoken through the speaker
- [ ] Microphone used in final demo: INMP441 / laptop microphone

## 6. Limitations and Future Work
- Needs a PC on the same network for the AI calls (could be moved to a cloud server).
- Push-to-talk only; a wake word such as "Hey Assistant" could be added.
- Free AI and text-to-speech tiers have rate limits, so replies may occasionally be text only.
- More devices can be added (relay for a lamp, servo for a door) by extending the device list in the server's prompt.

# Task 1: Smart Irrigation System using ESP32, Relay and Solenoid Valve

## 1. Objective
Build an automatic plant-watering system on an ESP32 that continuously monitors soil moisture and, when the moisture drops below a set threshold, switches on a solenoid valve through a relay until the soil is wet enough again.


## 2. System Architecture

```
Soil moisture sensor -> ESP32 ADC (average of samples) -> convert to % moisture
        -> compare with thresholds
              moisture < LOW  threshold -> relay ON  -> solenoid valve opens  -> water flows
              moisture > HIGH threshold -> relay OFF -> solenoid valve closes -> water stops
        -> status printed on Serial Monitor (and status LED)
```

Two thresholds (**hysteresis**) are used instead of one, so the valve does not rapidly switch on and off when the moisture value hovers around a single limit.

## 3. Results
*(Fill in after your final test.)*

- [ ] Soil moisture is read continuously and printed as a percentage
- [ ] Relay and valve switch ON when moisture falls below the low threshold
- [ ] Relay and valve switch OFF when moisture reaches the high threshold
- [ ] Safety timeout stops watering if moisture does not rise
- [ ] No leaks or overheating during the test

Calibration and test readings:

| Item | Value |
|---|---|
| Dry reading (sensor in air) | ___ |
| Wet reading (sensor in water) | ___ |
| Low threshold (valve opens) | ___ % |
| High threshold (valve closes) | ___ % |
| Moisture before watering | ___ % |
| Moisture after watering | ___ % |
| Watering time taken | ___ s |

## 4. Limitations and Future Work
- Uses a single sensor, so it only represents the moisture at one spot in the pot.
- Thresholds are fixed in the code; they could be adjusted from a phone or web page over WiFi.
- No water-level sensor in the tank, so the system cannot tell if the tank is empty. A float switch could be added.
- Data is not logged. Moisture history could be sent to a cloud dashboard (Blynk, ThingSpeak, MQTT) with notifications.
- Could be extended with several sensors and valves (multi-zone), a rain sensor, a real-time clock for scheduled watering, or solar power.

## 5. Conclusion
The project demonstrates a complete automatic irrigation loop: sensing soil moisture, deciding with calibrated thresholds, and actuating a solenoid valve safely through a relay. It combines analog sensing, relay-based switching of a higher-voltage load, and simple safety logic (hysteresis, timeout, soak delay) on a low-cost ESP32.