
# AI-Powered IoT System

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-IoT%20Hardware-E7352C?logo=espressif&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-YAMNet-FF6F00?logo=tensorflow&logoColor=white)
![Flask](https://img.shields.io/badge/Backend-Flask-000000?logo=flask&logoColor=white)
![Firebase](https://img.shields.io/badge/Cloud-Firebase-FFCA28?logo=firebase&logoColor=black)

An AI-powered IoT agricultural monitoring system that combines environmental sensing, motion detection and audio event classification to support smarter field monitoring.

---

## Project Overview

<p align="center">
  <img src="images-for-readme/Smart-Agricultural-IoT-System-Overview.png" alt="Smart Agricultural Stick project overview poster" width="85%">
</p>

The **Smart Agricultural Project** is an IoT-based agricultural monitoring project developed to help observe field conditions through a combination of embedded sensors, cloud connected services and machine learning.

The hardware is built around an **ESP32 microcontroller** and integrates PIR motion sensors, a soil moisture sensor, a BME280 environmental sensor and a MAX4466 microphone amplifier. The collected sensor readings provide information about movement, soil moisture, temperature, humidity and atmospheric pressure.

In addition to environmental monitoring, the project incorporates **YAMNet**, a pretrained audio classification model, to analyze environmental sounds. A web based dashboard provides a centralized interface for monitoring system data and warning conditions.

The project brings together IoT hardware, Python based application development, cloud services and machine learning in an agricultural use case. By combining motion detection with AI-based audio classification, the system can distinguish potentially relevant animal activity from ordinary movement and trigger an appropriate audio response only when both conditions are met.

---

## Features

- **Environmental Monitoring** — Collects temperature, humidity, atmospheric pressure and soil moisture readings.
- **Motion Detection** — Uses HC-SR501 PIR sensors to detect movement around the monitored area.
- **Audio Capture** — Integrates a MAX4466 microphone amplifier to capture environmental sounds.
- **AI-Based Sound Classification** — Uses Google's pretrained YAMNet model to classify audio events.
- **Context Aware Audio Response** — Activates the connected speaker only when motion is detected and an alert triggering animal sound, such as a crow call, is classified.
- **Cloud Integration** — Incorporates Firebase and Google Cloud Storage into the data and model workflow.
- **Web Dashboard** — Provides a Flask based interface for monitoring sensor information and warning states.

---

## Hardware Components

| Component | Description |
|---|---|
| **ESP32** | Main microcontroller responsible for collecting sensor readings and controlling connected components. |
| **HC-SR501 PIR Motion Sensors** | Detect movement around the agricultural area. |
| **YL-69 Soil Moisture Sensor** | Measures soil moisture to support irrigation related monitoring. |
| **BME280** | Measures temperature, humidity and atmospheric pressure. |
| **MAX4466 Microphone Amplifier** | Captures ambient audio for sound event analysis. |
| **Speaker** | Provides an audio response when the motion detection condition is triggered. |

---

## AI-Based Audio Classification

The project integrates **YAMNet (Yet Another Audio Mobile Network)**, a pretrained audio event classification model developed by Google Research.

YAMNet takes waveform audio as input and predicts scores for **521 audio event classes** from the AudioSet dataset. This allows the system to extend its monitoring capabilities beyond motion detection by incorporating information obtained from environmental sounds.

Within the agricultural use case, audio classification is intended to help recognize relevant sounds in the surrounding field. When considered alongside motion sensor readings, audio events can provide additional context about activity in the monitored area.

---

## System Workflow

1. **Sensor Data Collection** — The ESP32 reads data from the PIR motion sensors, soil moisture sensor and BME280.
2. **Audio Acquisition** — The MAX4466 microphone amplifier captures environmental audio.
3. **Cloud Processing and Storage** — Firebase and Google Cloud Storage support the project's cloud based data and model workflow.
4. **Audio Classification** — Captured audio is processed using the YAMNet model to identify sound event categories.
5. **Event Detection and Response** — Motion sensor readings and YAMNet audio classification results are evaluated together. The speaker is activated only when movement is detected together with a predefined alert triggering animal sound.
6. **Web Monitoring** — The Flask application presents available monitoring information and warning states through the dashboard.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| **Python** | Application and service development |
| **Flask** | Web application and dashboard backend |
| **TensorFlow** | Machine learning framework |
| **TensorFlow Hub / YAMNet** | Pretrained audio event classification |
| **Firebase** | Cloud integration |
| **Google Cloud Storage** | Cloud storage |
| **NumPy** | Numerical and data processing |
| **SciPy** | Scientific and signal processing |
| **ESP32** | Embedded controller |
| **C++** | Microcontroller programming |
| **HTML, CSS, JavaScript** | Web interface |

---

## Preview

### Monitoring Dashboard

<p align="center">
  <strong>Normal State — No Active Warning</strong><br>
  <img src="images-for-readme/Dashboard.png" alt="Monitoring dashboard without an active warning" width="90%">
</p>

<p align="center">
  The dashboard displays the monitored information while no warning condition is active.
</p>

<p align="center">
  <strong>Alert State — Warning Detected</strong><br>
  <img src="images-for-readme/Dashboard-With-Warning.png" alt="Monitoring dashboard showing an active warning" width="90%">
</p>

<p align="center">
  The dashboard highlights the warning state when a monitored event requires attention.
</p>

---

## License

This project is licensed under the **MIT License**.

See the [`LICENSE`](LICENSE) file for details.
