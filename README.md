# NAI-Redd

**Redd** it's an autonomous drone that fly with remote control phone app or you can just talk during the app with the AI to let him move as you want. I build it just because it's interesting idea to build your companion drone that follows you and talk to you.

## Design

It uses these components:

- XIAO ESP32-S3 Sense (flight controller, Wi-Fi and camera)
- MPU6050 (IMU), VL53L3CX (ToF), BMP280 (barometer), on I2C headers J4–J6
- N-AI carrier board with the MT3608 5V boost, a PTC fuse (F1), and four AO3400A MOSFET motor drivers
- 1S LiPo, 600 mAh
- 4× 8520 brushed coreless motors
- 75 mm props

## Architecture

<img width="2980" height="1540" alt="nai-lucifer-architecture" src="https://github.com/user-attachments/assets/cc65f330-8300-45a3-ad13-8d13f2d176b0" />

### PCB

<img width="966" height="857" alt="Screenshot 2026-11-30 224437" src="https://github.com/user-attachments/assets/9a6e120b-d6c9-4d3c-876e-37e5dafe624d" />

#### 2D

<img width="870" height="877" alt="Screenshot 2026-11-30 224913" src="https://github.com/user-attachments/assets/3bdfb7b7-138d-4f1f-9e97-9399cfdef7c8" />

#### 3D

<img width="1311" height="915" alt="Screenshot 2026-11-30 224844" src="https://github.com/user-attachments/assets/c5b2eaac-3b28-478b-867c-4b8f006eee10" />
inside KiCad:
<img width="997" height="929" alt="Screenshot 2026-11-30 234653" src="https://github.com/user-attachments/assets/b65aa953-279a-43f7-8b4e-326316e69098" />

### Schematic

<img width="1128" height="606" alt="Screenshot 2026-11-30 033047" src="https://github.com/user-attachments/assets/d6ab3c45-02ec-40fd-add3-e9a6ee17afa2" />

## About

WHY Redd?
since autonomous drones isn't unique idea at 2026 and it was built before, but Redd is special drone that act like a companion and can talk to you, assist you with not feeling you are alone.

