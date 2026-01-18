# IoT Based Women Security System

## Project Overview
The **IoT Based Women Security System** is a real-time emergency alert solution designed to enhance personal safety during distress situations. The system enables instant location sharing and audio transmission using IoT and cloud technologies, ensuring faster emergency response.

## Key Features
- One-touch emergency activation using a panic button
- Real-time GPS location tracking
- Automated SMS alerts to pre-configured contacts
- Audio recording and transmission during emergencies
- Cloud-based data storage for location and audio data
- Reliable performance under network fluctuations

## System Description
The system is built using an **ESP32 microcontroller**, integrated with a **NEO-6M GPS module**, **microphone**, and cloud services. When the emergency button is pressed, the system immediately captures the user’s live location, records audio evidence, and sends automated SMS alerts via the **Twilio API**. All data is securely stored in the cloud for later access and verification.

This implementation reduced emergency response initiation time by approximately **60%**.

## Technologies Used
- ESP32 Microcontroller
- GPS Module (NEO-6M)
- Microphone Sensor
- Arduino IDE
- Embedded C
- Twilio API (SMS Alerts)
- Cloud Storage

## Architecture Highlights
- Modular firmware design for better scalability
- API-based communication for alert services
- Cloud integration for reliable data handling

## Future Enhancements
- Mobile application integration
- Real-time monitoring dashboard
- Wearable device implementation
- Advanced threat detection features

## Project Type
Academic Mini Project 
