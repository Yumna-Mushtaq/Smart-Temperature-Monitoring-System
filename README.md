# 🌡️ Smart Temperature Monitoring System (IoT)

A professional IoT-based real-time temperature monitoring system developed as a final project for the **SoftGrow Tech Internship**. This project showcases the integration of hardware sensors with microcontrollers to process and visualize environmental data.

## 🚀 Project Overview
This project demonstrates a complete IoT data cycle—sensing, processing, and output. It was designed to meet the following objectives:
* **Real-time Data Collection:** Using a TMP36 sensor to monitor ambient temperature.
* **Signal Processing:** Converting analog voltage signals into digital Celsius readings via Arduino Uno.
* **User Interface:** Providing a live data feed on a 16x2 LCD screen for immediate monitoring.

## 🛠️ Hardware Architecture
The system is built using the following components:
* **Microcontroller:** Arduino Uno R3
* **Sensing Unit:** TMP36 Precision Temperature Sensor
* **Output Unit:** LCD 16x2 (Liquid Crystal Display)
* **Control Unit:** Potentiometer (for precise LCD contrast management)
* **Support Components:** 220Ω Resistor, Breadboard, and Jumper Wires

## 🔌 Connection Mapping
| Component | Pin | Arduino Connection |
| :--- | :--- | :--- |
| TMP36 Sensor | Vout | Analog Pin A0 |
| LCD Display | RS | Digital Pin 12 |
| LCD Display | E | Digital Pin 11 |
| LCD Display | D4-D7 | Digital Pins 5, 4, 3, 2 |
| Potentiometer | Wiper | LCD V0 Pin |

## 💻 Technical Implementation
The system utilizes the `LiquidCrystal` library to manage data transmission to the display. The logic includes a mathematical conversion of the sensor's analog output to ensure accuracy within a ±1°C range.
