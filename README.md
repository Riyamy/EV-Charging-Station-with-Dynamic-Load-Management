# EV Charging Station with Dynamic Load Management

Simulates a multi-port EV charging station in MATLAB, models battery SOC and grid constraints, 
and implements a dynamic load-balancing algorithm that optimizes charging schedules and prevents overloading.

## Highlights
- Multi-port EV charging simulation.
- Battery SOC model and power allocation per vehicle.
- Dynamic load-balancing algorithm that minimizes charging completion time while respecting grid max power.
- Example results show reductions in total charging time and grid stability checks.

## How to run
1. Open MATLAB/Simulink.
2. Run `src/main_simulation.m` for MATLAB simulation.
3. Open `models/ev_charging_station.mdl` for Simulink demo model.
