# SmartPump Digital Twin

A small digital-twin proof of concept for manufacturing quality control. It simulates industrial pump sensor readings, flags readings that cross fixed thresholds, and presents machine-health and estimated-impact KPIs in a Streamlit dashboard.

## Features

- Simulates readings for temperature, vibration, pressure, RPM, flow rate, and motor current.
- Injects five example operating conditions: overheating, leakage, blockage, bearing fault, and motor overload.
- Flags abnormal readings using rule-based thresholds.
- Displays sensor trends, fault distribution, anomaly records, and the complete generated dataset.
- Provides estimated anomaly rate, downtime, and scrap units, and allows the dashboard dataset to be downloaded as CSV.

## Requirements

- Python
- The packages listed in `requriements.txt` (the filename is spelled this way in the project)

## Setup and run

From this directory, create and activate a virtual environment, then install the dependencies and start the dashboard:

```bash
python -m venv .venv
```

On Windows:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requriements.txt
streamlit run app.py
```

On macOS or Linux:

```bash
source .venv/bin/activate
python -m pip install -r requriements.txt
streamlit run app.py
```

Streamlit will print a local URL to open in your browser. The app generates 1,000 simulated readings when it starts; select **Generate New Simulation** to create another dataset.

## Project files

| File | Purpose |
| --- | --- |
| `app.py` | Streamlit dashboard and CSV download |
| `simulator.py` | Generates synthetic pump sensor data |
| `anomaly.py` | Applies rule-based anomaly thresholds |
| `kpi.py` | Calculates anomaly and estimated manufacturing-impact KPIs |
| `analyze_data.py` | Prints dataset summaries and plots fault distribution from the saved CSV |
| `test_anomaly.py` | Runs a simple normal-versus-faulty anomaly detection example |
| `data/pump_sensor_data.csv` | Example generated sensor dataset |

## Generate and analyze a CSV

Run the simulator from this directory to generate `data/pump_sensor_data.csv`:

```bash
python simulator.py
```

Then inspect the saved data and plot fault counts:

```bash
python analyze_data.py
```

## Anomaly rules and KPI assumptions

A reading is considered abnormal if any of these conditions are met:

| Sensor | Condition |
| --- | --- |
| Temperature | Greater than 75 |
| Vibration | Greater than 4 |
| Pressure | Less than 4.5 |
| RPM | Less than 1350 |
| Flow rate | Less than 85 |
| Motor current | Greater than 9 |

The downtime and scrap figures are illustrative estimates, not measured production outcomes: the KPI calculation assumes two minutes of downtime and one scrap unit per anomalous reading.

## Run the anomaly example

```bash
python test_anomaly.py
```

This script prints the detected status for one normal and one deliberately faulty example reading.