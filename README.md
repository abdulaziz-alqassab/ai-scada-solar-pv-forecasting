# AI-Based SCADA System for Solar PV Monitoring and Power Forecasting

**Senior Design Project** · Electrical and Computer Engineering · King Abdulaziz University

> 🚧 **Status:** in progress (2026–2027)

## Overview
A SCADA (Supervisory Control and Data Acquisition) system that monitors a solar photovoltaic (PV) installation in real time and uses artificial intelligence to forecast its power output for the coming months.

## How it works
1. **Data acquisition:** ESP32 microcontrollers with sensors measure the PV system's power output.
2. **Cloud storage:** readings are sent over Wi-Fi to a cloud database.
3. **Monitoring:** the stored data can be viewed and supervised remotely.
4. **Forecasting:** after collecting a month of measurements, we train an AI model to predict PV power generation for the following months.

```
PV panels → Sensors → ESP32 → Cloud database → AI model → Power forecast
```

## Tech stack
- **Hardware:** ESP32, sensors
- **Cloud and data:** cloud computing, database
- **AI:** Python, machine learning

## Roadmap
- [ ] Hardware setup and sensor integration
- [ ] ESP32 to cloud data pipeline
- [ ] Collect one month of PV power data
- [ ] Train and evaluate the forecasting model
- [ ] Final results and documentation

## Author
**Abdulaziz AlQassab** · [LinkedIn](https://www.linkedin.com/in/abdulaziz-alqassab-16963a32b)
