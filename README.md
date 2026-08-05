# Final-year-project-2
Smart monitoring of mechanical power transmission systems

Tech Stack: Python (NumPy), MATLAB, SCADA (LabVIEW ), MQTT
1.Developed software modules to process vibration and operational data and perform FFT-based
frequency analysis for fault detection.
2.Integrated FFT analysis results with a SCADA dashboard to enable real-time visualization, data
logging, and alarm generation.
3.Implemented MQTT-based data communication between signal processing modules and the
SCADA interface for continuous monitoring.

Problem Statement:

Mechanical faults in power transmission systems often go undetected until they escalate into major failures. Current methods of fault detection are either manual or based on scheduled inspections, which are inefficient and costly. 
A smart system that monitors component conditions continuously and detects faults early can significantly enhance operational reliability and reduce maintenance costs.

Flow Diagram :

<img width="1478" height="585" alt="image" src="https://github.com/user-attachments/assets/2fc73e33-9146-4ec9-8570-f134ebf39e7e" />

Objective :

To design and implement a system that combines SCADA(Supervisory Control and Data Acquisition) with a CMS for real-time monitoring and,
Analysis of mechanical power transmission components using data capturing and FFT-based signal analysis techniques.

Block Diagram :

<img width="1455" height="939" alt="image" src="https://github.com/user-attachments/assets/0605f201-d51d-4514-a2e1-6e56b5251c4a" />

Tools :

Sensors: Vibration sensors (accelerometers), temperature sensors. 
• Hardware: Arduino, ESP32, or National Instruments DAQ (for prototype). 
• Software: 
              o Signal Processing: MATLAB, Python (NumPy, SciPy) 
              o SCADA Interface: LabVIEW, Ignition, or Node-RED with MQTT 
• Protocols: MQTT



