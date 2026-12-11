# Project Name (e.g., PulseWatch)
One-line description: ESP32-based smartwatch with time, step counting,
heart rate, and phone notifications.

![demo](media/demo.gif)

## Features
- [x] Time display (NTP sync + RTC)
- [ ] Step counter
- [ ] Heart rate (MAX30102)
- [ ] BLE phone notifications
- [ ] Battery + charging

## Hardware
Table of main components (ESP32, OLED, MPU6050, MAX30102, battery).
Link to hardware/bom.md.

## Wiring
Pinout table or diagram image.

## Getting Started
1. Clone the repo
2. Install PlatformIO / Arduino IDE + required libraries
3. Copy `secrets.example.h` to `secrets.h` and fill in WiFi details
4. Flash the firmware

## How It Works
Short explanation of step detection and BPM algorithms.

## Challenges & Learnings
The noisy heart rate signal, how you fixed it, ANCS vs Android, etc.

## Roadmap
What's done, what's next.

## License
MIT