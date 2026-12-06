# AntiBurnout
GitHub: https://github.com/Denisgri109/AntiBurnout

Live application : https://antiburnout.online/
## Introduction 
For our group project in UDP/IoT we have went with the idea where we measure the time spent on computers and give notifications to help users take more breaks via using raspberry PI 5 with PIR Motion sensor and a Pressure sensor. 

<img src="Anti_Burnout (1).gif" width="100%" alt="Anti Burnout GIF">

## Why we went with this Idea? 
The reason we went with this idea is that people who spend long periods on computers can forget to take breaks due to being focused on work or studies.
Which can lead to tired eyes, exhaustion, irritablility. So thats why we went with this idea so it can remind people to take regular breaks, stretch, move around and rest
their eyes while using a computer, imporving more healthier habits.

## Hardware Required
- Raspberry Pi 5
- USB C Power Supply
- Pio buzzer
- Motion Sensor
- Pressure sensor
- MicroSD card
- Resistors - 220R and 10K
- 5MM LED
- Female to Male wires
- Male to Male wires
- Breadboard
- MCP3008

## Case Design
### Application Used - Sketchup
<img src="case1.png" width="100%" alt="Case Design 1">
<img src="case2.png" width="100%" alt="Case Design 2">

## 3D Model Design for 3D Print
<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/2c6b561b-4c65-454a-9854-05c555a38970" />
<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/177ad073-3e7c-4786-84a3-3516b815158a" />

## Alpha Prototype
<img width="4096" height="2304" alt="image" src="https://github.com/user-attachments/assets/88623eba-b344-4043-864d-3da2c7b30ec7" />
<img width="849" height="451" alt="image" src="https://github.com/user-attachments/assets/3ddfffcb-90d4-4529-970d-05e4cd33ddcf" />

## Beta Release Case
<img width="4096" height="2304" alt="IMG_20261205_222817" src="https://github.com/user-attachments/assets/1cc486c6-535d-4bba-b3d0-11fab9d8242f" />



## Running the Application
The web application runs on Python 3.10 or later. From the repository root, create and activate a virtual environment, then install its dependencies:
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install fastapi "uvicorn[standard]" sqlalchemy aiosqlite python-dotenv PyJWT paho-mqtt "pwdlib[argon2]" bcrypt python-multipart email-validator Jinja2
```
If you do not already have a root-level `.env` file, create one from the example:
```bash
cp .env.example .env
```
Replace the placeholder values for `SECRET_KEY`, `PI_SECRET_KEY`, and the MQTT connection with your own configuration. The web application creates its SQLite database (`Backend/readings.db`) when it starts.
Start the web application from the `Backend` directory:
```bash
cd Backend
uvicorn main:app --reload
```
To use the deployed application, open [https://antiburnout.online/](https://antiburnout.online/). When running it locally, open [http://127.0.0.1:8000](http://127.0.0.1:8000) instead. The web application can run without the Raspberry Pi, but sensor and actuator features require a reachable MQTT broker and the sensor client below.
### Running the Raspberry Pi Sensor Client
Connect the required sensors and actuators to the Raspberry Pi, configure the same MQTT broker in the root `.env` file, then install the client dependencies and start it from the repository root:
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install paho-mqtt python-dotenv gpiozero
python Hardware/main.py
```
Both clients enable TLS when `MQTT_PORT` is `8883`; otherwise, they connect without TLS. Set the port to match your broker.


## Fritizing Diagram
<img width="1594" height="735" alt="44image" src="https://github.com/user-attachments/assets/74f9940b-1754-4d4c-8781-7fc328f98f9d" />



