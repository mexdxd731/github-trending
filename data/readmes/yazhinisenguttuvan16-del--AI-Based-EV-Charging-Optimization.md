# AI-Based EV Charging Optimization System

A project repository for an EV charging energy-management system integrating renewable energy, battery storage, MATLAB/Simulink simulation, ESP32-based monitoring/control, and a ThingSpeak dashboard.

## Repository contents

| Folder | Contents |
|---|---|
| `01_Simulink_Model/` | MATLAB/Simulink EV charging optimization model (`.slx`) |
| `02_MATLAB_Scripts/` | Script to run the three storage state-of-charge scenarios and export KPIs |
| `03_IoT_Dashboard/` | ThingSpeak-connected web dashboard (credentials intentionally replaced with placeholders) |
| `04_Results/Scenario_Plots/` | Scenario A, B, and C simulation plots |
| `05_Documentation/` | Space for the project report, setup notes, and additional documentation |

## Simulation scenarios

The MATLAB script `run_scenarios.m` runs the Simulink model for three initial storage battery SOC conditions:

- Scenario A: 60% SOC (healthy storage)
- Scenario B: 40% SOC (medium storage)
- Scenario C: 25% SOC (depleted storage, below the 30% limit)

The script calculates energy and performance indicators including PV energy, grid energy, EV energy, storage charge/discharge energy, system efficiency, renewable contribution, and grid dependency. It exports `EV_EMS_KPIs.csv`, scenario plots, and a KPI comparison plot when run in MATLAB/Simulink.

## Requirements

- MATLAB
- Simulink
- ThingSpeak channel access for the live dashboard
- ESP32 development environment (Arduino IDE) if using the hardware firmware

## Running the simulation

1. Open MATLAB.
2. Keep `EV_AI_Charging_Optimization.slx` and `run_scenarios.m` in their repository folders.
3. Change the current folder to `02_MATLAB_Scripts`.
4. The script automatically looks for the model in `../01_Simulink_Model/`.
5. Run:
   ```matlab
   run_scenarios
   ```

The script restores the storage SOC parameter to 60% after the scenario runs.

## Configure the ThingSpeak dashboard

Open `03_IoT_Dashboard/index.html` in a browser after configuring the channel details.

In the HTML file, replace these placeholders with your own ThingSpeak values:

```javascript
const CHANNEL_ID = "YOUR_THINGSPEAK_CHANNEL_ID";
const READ_KEY = "YOUR_THINGSPEAK_READ_API_KEY";
```

Do not commit private API keys or write keys to a public repository. If a real key was previously shared publicly, regenerate it in ThingSpeak.

The dashboard displays battery voltage, current, temperature, humidity, state of charge, state of discharge, calculated power, historical charts, and a rule-based charging suggestion based on the available channel fields.

## Results

The `04_Results/Scenario_Plots/` folder contains the supplied simulation plots for the three SOC scenarios.

## Project status / contribution note

This upload contains the Simulink model, MATLAB scenario runner, ThingSpeak dashboard, and three scenario plots supplied for repository setup. Add the Python AI model source code and ESP32 firmware in their own folders when those files are ready; they are not included in this package yet.

## Authors

- Yazhini S
- Uma Priyangaa S

