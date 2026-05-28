# Real-Time Industrial Defect Detection System using YOLOv11

## Overview
Developed an AI-powered industrial defect detection system for high-speed fuse manufacturing using a custom YOLOv11 model and a 4-camera inspection setup. The system performs real-time multi-angle inspection to detect defects such as cracks, chipouts, solder defects, and printing errors with high accuracy.

The solution was designed for Eaton Power Quality and deployed on an edge-computing platform for low-latency industrial inspection.

---

## Features
- Real-time industrial defect detection using YOLOv11
- 4-camera simultaneous image acquisition system
- Multi-angle fuse inspection
- Edge AI deployment with NVIDIA RTX GPU
- Automated PASS / REJECT decision system
- Human-in-the-Loop (HITL) verification interface
- Streamlit-based monitoring dashboard
- Automated inspection logging and retraining pipeline

---

## Technologies Used
- YOLOv11
- Python
- OpenCV
- PyTorch
- Arduino Uno
- Streamlit
- Computer Vision
- Industrial Automation
- Edge AI

---

## Hardware Components
- Waveshare OV5693 5MP USB Cameras
- NVIDIA RTX GPU System
- Arduino Uno
- Servo Motor
- 3W SMD LED Lights
- Custom Inspection Enclosure

---

## System Workflow
1. Operator places fuse inside inspection enclosure
2. Servo-controlled door closes automatically
3. 4 cameras capture fuse images simultaneously
4. YOLOv11 model performs real-time defect detection
5. Defect Priority Logic Engine evaluates results
6. System displays PASS / REJECT verdict
7. Inspection data gets logged for traceability

---

## Detectable Defects
- Body Crack
- Solder Crack
- Body Chipout
- Printing Errors
- Silicate Overflow
- Wrong Printing Position
- Inner Cap Visibility

---

## Project Outcome
- Achieved real-time industrial inspection capability
- Improved inspection consistency and reliability
- Reduced dependency on manual quality inspection
- Built scalable AI-based quality assurance system

---
