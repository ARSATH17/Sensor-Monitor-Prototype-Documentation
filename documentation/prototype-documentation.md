# SENSOR MONITOR – PROTOTYPE DOCUMENTATION

## 1. Project Introduction

This project describes a simulated Sensor Monitor Prototype developed as part of the SWYNEX Technologies Embedded Systems Internship.

The prototype represents a virtual sensor monitoring system that checks sensor readings against their corresponding threshold values.

This is a fictional practice project. No real customer data or physical hardware is used.

## 2. Project Objective

The main objective is to document the virtual wiring, system architecture, sensor connections and limitations of the simulated prototype.

The system is designed to demonstrate how sensor data can be collected, processed and monitored.

## 3. Input Data Description

The project uses the supplied practice-data.csv file.

The dataset contains 24 records and six fields.

| Field | Description |
|---|---|
| sample_id | Unique synthetic sample identifier |
| timestamp | Sensor reading date and time |
| sensor | Sensor type |
| value | Sensor reading |
| threshold | Reference threshold |
| status | Current sample status |

The sensor types include voltage, current and temperature.

The dataset contains fictional practice values. Physical measurement units are not supplied.

## 4. Prototype Architecture

The simulated prototype consists of the following stages:

1. Sensor Input
2. Data Collection
3. Data Processing
4. Threshold Comparison
5. Status Monitoring
6. Output Generation

The input data is processed virtually without connecting physical sensors.

## 5. Virtual Wiring Description

The prototype represents three virtual sensor inputs:

- Voltage Sensor
- Current Sensor
- Temperature Sensor

The virtual sensor inputs are connected to a simulated processing unit.

The processing unit receives sensor values and compares them with their corresponding threshold values.

If the value is greater than the threshold, the system identifies a threshold condition.

Otherwise, the reading is identified as being within the threshold.

The processed information is represented as simulated output.

No physical wiring or electrical connections are performed.

## 6. System Components

| Component | Purpose |
|---|---|
| Virtual Voltage Sensor | Represents voltage readings |
| Virtual Current Sensor | Represents current readings |
| Virtual Temperature Sensor | Represents temperature readings |
| Simulated Controller | Represents data processing |
| Threshold Logic | Compares values with thresholds |
| Output Monitor | Represents processed results |

These components are conceptual representations and are not physically assembled.

## 7. Working Principle

The prototype follows these steps:

1. Read the sensor information from the input dataset.
2. Identify the sensor type.
3. Read the value and threshold.
4. Compare the sensor value with the threshold.
5. Identify whether the reading is above or below the threshold.
6. Record the result in the output documentation.

The comparison is a simplified simulation and does not represent a calibrated physical monitoring system.

## 8. Data Flow

Input Dataset → Virtual Sensor Inputs → Simulated Controller → Threshold Comparison → Output

## 9. Validation

The prototype is checked using three required validation cases:

- Normal Input
- Missing or Empty Input
- Constraint Violation

Expected and observed results are recorded separately in the validation report.

Screenshots are maintained as supporting evidence.

## 10. Tools Used

- Visual Studio Code
- Microsoft PowerShell
- CSV files
- GitHub

## 11. Conclusion

The Sensor Monitor Prototype demonstrates a basic virtual sensor monitoring architecture.

The documentation explains the virtual wiring concept, data flow, threshold comparison and system limitations.

The project is completed as a simulated prototype without physical hardware deployment.