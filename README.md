# ⚙️ MachineSense AI

AI-based machine vibration monitoring that flags abnormal behaviour and sends a mobile alert.

Built by team **E-Sprits** for **COMPUTE50**, the Golden Jubilee National Level Hackathon at PSG College of Technology.

| | |
|---|---|
| **Problem statement** | Manual inspection of machines in large-scale industry |
| **Domain** | Embedded Systems, IoT |
| **Category** | Software |

## Overview

Manual machine inspection takes time and manpower. MachineSense AI reads vibration data from an accelerometer, classifies each window of readings as **Normal** or **Abnormal**, and warns the user when abnormal vibration persists. It is a low-cost prototype intended to support maintenance teams in deciding when a machine needs inspection.

## Features

- Live X, Y and Z acceleration readings and graph
- Vibration analytics: RMS, standard deviation and peak-to-peak
- Labelled dataset recording and CSV download
- In-app training of a Random Forest classifier
- Inspection warning after 5 consecutive abnormal windows
- Mobile push notifications through [ntfy](https://ntfy.sh)
- Historical RMS trend

## How It Works

```
MPU6500 → Arduino → USB serial → Streamlit app → Random Forest → Dashboard + ntfy alert
```

1. The Arduino reads the MPU6500 and sends the values over serial.
2. The app groups them into windows of 100 samples.
3. Each axis mean is subtracted to remove gravity and offsets.
4. RMS, standard deviation and peak-to-peak are calculated.
5. The trained model classifies the window.
6. After 5 abnormal windows in a row, the app raises a warning and sends a notification.

## Tech Stack

- **Hardware:** Arduino, MPU6500, USB cable, breadboard, jumper wires
- **Software:** Python, Streamlit, scikit-learn, pandas, NumPy, Plotly, PySerial, Requests, Joblib

## Getting Started

### Prerequisites

- Python 3.10 or later
- An Arduino with an MPU6500, running firmware that sends data in the format below
- The ntfy app on your phone (for alerts)

### Serial data format

The app expects one line per sample at **115200 baud**:

```
timestamp_ms,ax_raw,ay_raw,az_raw
```

All four values are integers. Acceleration values are raw readings at the ±2g range. Lines starting with `#` are ignored.

### Installation

```bash
git clone https://github.com/jjayanth2008-ctrl/MSAI.git
cd MSAI
pip install "streamlit>=1.37" pyserial requests numpy pandas plotly joblib scikit-learn
streamlit run app.py
```

## Usage

1. Connect the Arduino, enter its COM port (default `COM3`) and click **Connect MPU6500**. Close the Arduino Serial Monitor first.
2. Choose the **Normal** label, enable dataset recording and run the machine normally.
3. Choose **Abnormal** and record the fault condition.
4. Collect at least **20 windows of each class**.
5. Turn off recording and click **TRAIN MY MACHINE SENSE AI MODEL**.
6. Subscribe in the ntfy app to the topic shown in the sidebar, then click **Send Test Notification**.

## Generated Files

The app creates these files while running. Do not commit `ntfy_topic.txt`, because anyone who has the topic can read or send your alerts.

| File | Contents |
|---|---|
| `mpu_vibration_dataset.csv` | Recorded training data |
| `mpu_vibration_model.pkl` | Trained model |
| `ntfy_topic.txt` | Private notification topic |

## Limitations

- The model only knows the conditions it was trained on, so it should be retrained for each machine and mounting position.
- It detects abnormal vibration but does not identify the specific fault or predict remaining life.
- Alerts need an internet connection.
- Results depend on sensor calibration and reliable data transmission.
- This is a prototype and does not replace professional inspection.

## Future Scope

- Dedicated PCB for easier integration and reliability
- Local data storage during network failures
- Temperature and gas sensors, and stronger vibration sensors
- Multiple machines on one dashboard
- Cloud-based monitoring
- Machine-specific fault identification
- Degradation analysis and remaining useful life estimation

## References

1. U.S. Department of Energy, *Operations & Maintenance Best Practices Guide*, Release 3.0, Chapter 6: Predictive Maintenance Technologies.
2. National Institute of Standards and Technology, *Manufacturing Machinery Maintenance*.
3. ISO 17359:2018, *Condition Monitoring and Diagnostics of Machines*.
4. ISO 20816-1:2026, *Mechanical Vibration: Measurement and Evaluation of Machine Vibration*.
5. Diaz-Elsayed et al. (2020), *Asset Condition Management: A Framework for Smart, Health-Ready Manufacturing Systems*, NIST.
