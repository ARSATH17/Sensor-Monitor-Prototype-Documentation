# VIRTUAL WIRING DIAGRAM

## Project: Sensor Monitor – Simulated Prototype

### 1. System Architecture

```text
       VOLTAGE SENSOR
              |
              |
       CURRENT SENSOR
              |
              |
     TEMPERATURE SENSOR
              |
              |
      SIMULATED CONTROLLER
              |
              |
        DATA PROCESSING
              |
              |
      THRESHOLD COMPARISON
              |
              |
        OUTPUT MONITOR
```

### 2. Virtual Components

| Component | Description |
|---|---|
| Voltage Sensor | Represents voltage input |
| Current Sensor | Represents current input |
| Temperature Sensor | Represents temperature input |
| Simulated Controller | Processes sensor information |
| Threshold Logic | Compares values with thresholds |
| Output Monitor | Displays simulated results |

### 3. Virtual Connection Details

| Source | Destination | Purpose |
|---|---|---|
| Voltage Sensor | Simulated Controller | Provide voltage readings |
| Current Sensor | Simulated Controller | Provide current readings |
| Temperature Sensor | Simulated Controller | Provide temperature readings |
| Simulated Controller | Threshold Logic | Process sensor values |
| Threshold Logic | Output Monitor | Display monitoring results |

### 4. Working Explanation

The three virtual sensors represent different sensor inputs.

The simulated controller receives the input values.

The data processing section reads the sensor values and their corresponding thresholds.

The threshold logic compares both values.

Finally, the output monitor represents the monitoring result.

### 5. Physical Wiring Limitations

- No physical sensors are connected.
- No microcontroller is used.
- No breadboard or jumper wires are used.
- No actual electrical connections are performed.
- The diagram represents a conceptual virtual architecture only.

### 6. Conclusion

This virtual wiring diagram explains the conceptual connections between sensor inputs, processing logic and output monitoring.

It is created only for documentation and educational purposes.