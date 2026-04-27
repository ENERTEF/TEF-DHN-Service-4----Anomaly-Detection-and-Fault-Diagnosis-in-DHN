# Anomaly Detection and Fault Diagnosis in DHN

**Technical Manual & Service Specification v1.0**

**Author:** VEO
**Last updated:** Feb 2026

---

## 1. Business Context & Definitions

This service focuses on the **detection of abnormal patterns and fault conditions** in district heating networks (DHN) using AI-based analytics.

The objective is to identify:

* Inefficiencies
* Faults
* Unexpected operational behaviours

by analysing:

* Thermal consumption
* Temperature profiles
* Hydraulic behaviour

The service enables **early warning detection**, allowing operators to intervene proactively before issues escalate into failures or major inefficiencies.

---

### Key Concepts

* **Anomaly Detection**
  Identification of deviations from expected system behaviour based on historical baselines.

* **Fault Diagnosis**
  Interpretation of anomalies to determine their likely origin (e.g., hydraulic imbalance, overheating, inefficiency).

* **Thermal Behaviour**
  Includes heating consumption, supply/return temperatures, and heat transfer efficiency.

* **Hydraulic Behaviour**
  Includes flow rates, pressure dynamics, pump activity, and valve behaviour.

* **Baseline Behaviour**
  Expected operational patterns derived from historical data (Service 1 & 2).

* **Early Warning System**
  Detection mechanism providing alerts before system degradation or failure.

---

## 1.1 Veolia Context

This service is developed within the **Torrelago district heating network**, building directly on:

* **Service 1 – Heating Consumption Optimisation**
* **Service 2 – Heating Demand Forecasting**
* **Service 3 – Digital Twin for DHN Optimisation**

It leverages:

* Historical data (up to 5 years)
* Real-time operational data
* Simulation outputs (digital twin scenarios)

---

### Role within the Ecosystem

* **Service 1** → Provides baseline consumption patterns and anomaly pre-detection
* **Service 2** → Provides expected future demand (forecast baseline)
* **Service 3** → Provides simulated system behaviour

👉 **Service 4 integrates all of them** to detect anomalies in both:

* Real operation
* Forecasted behaviour
* Simulated scenarios

---

## 2. Problem Statement

The goal is to develop a **robust anomaly detection and fault diagnosis service** that:

* Continuously monitors DHN behaviour
* Detects deviations from expected patterns
* Identifies potential causes of anomalies
* Supports operational decision-making

---

### Inputs

From Services 1, 2, 3 datasets:

* Thermal energy consumption (buildings & substations)
* Supply and return temperatures
* Flow rates (heating & DHW)
* Thermal power (heating & DHW)
* Control variables:

  * Valve position
  * Pump speed
* Weather data (temperature)
* Forecast demand profiles
* Digital twin simulation outputs

---

### Outputs

* Time-stamped anomaly alerts
* Severity levels
* Diagnostic insights
* Historical anomaly trends

---

## 3. Data Description

This service reuses and integrates datasets from:

* **Service 1 – Consumption Optimisation**
* **Service 2 – Demand Forecasting**
* **Service 3 – Digital Twin**

---

## 3.1 Operational & Energy Variables

| Variable            | Variable name                | Type  | Unit | Description             |
| ------------------- | ---------------------------- | ----- | ---- | ----------------------- |
| Central water meter | central_water_meter          | Float | m³   | Total water consumption |
| Boiler 1 energy     | boiler1_energy_counter       | Float | kWh  | Energy from boiler 1    |
| Boiler 2 energy     | boiler2_energy_counter       | Float | kWh  | Energy from boiler 2    |
| Boiler 3 energy     | boiler3_energy_counter       | Float | kWh  | Energy from boiler 3    |
| Gas boiler energy   | gas_boilers_energy_15min     | Float | kWh  | Gas energy (15 min)     |
| Gas consumption     | corrected_gas_counter        | Float | Nm³  | Gas usage               |
| Electricity meter   | central_electric_meter_15min | Float | kWh  | Plant electricity       |
| Phase 1 energy      | phase1_energy_counter        | Float | kWh  | Thermal energy phase 1  |
| Phase 2 energy      | phase2_energy_counter        | Float | kWh  | Thermal energy phase 2  |

---

## 3.2 Substation Consumption Variables

| Variable          | Variable name             | Type  | Unit | Description           |
| ----------------- | ------------------------- | ----- | ---- | --------------------- |
| Heating energy    | heating_energy_substation | Float | kWh  | Heating consumption   |
| DHW energy        | dhw_energy_substation     | Float | kWh  | Hot water consumption |
| Secondary heating | heating_energy_2nd        | Float | MWh  | Secondary circuit     |

---

## 3.3 Hydraulic & Power Variables

| Variable          | Variable name     | Type  | Unit | Description   |
| ----------------- | ----------------- | ----- | ---- | ------------- |
| Heating flow rate | heating_flow_rate | Float | m³/h | Heating flow  |
| DHW flow rate     | dhw_flow_rate     | Float | m³/h | DHW flow      |
| Heating power     | heating_power     | Float | kW   | Thermal power |
| DHW power         | dhw_power         | Float | kW   | DHW power     |

---

## 3.4 Temperature Variables

| Variable            | Variable name         | Type  | Unit | Description        |
| ------------------- | --------------------- | ----- | ---- | ------------------ |
| Heating supply temp | heating_supply_temp   | Float | °C   | Supply temperature |
| Heating return temp | heating_return_temp   | Float | °C   | Return temperature |
| DHW supply temp     | dhw_supply_temp       | Float | °C   | DHW supply         |
| DHW return temp     | dhw_return_temp       | Float | °C   | DHW return         |
| Setpoint temp       | heating_temp_setpoint | Float | °C   | Target temperature |

---

## 3.5 Control Variables

| Variable       | Variable name  | Type  | Unit | Description     |
| -------------- | -------------- | ----- | ---- | --------------- |
| Valve position | valve_position | Float | %    | Valve opening   |
| Pump speed     | pump_speed     | Float | %    | Pump regulation |

---

## 4. Analytics, Scope & Update Frequency

### Temporal Scope

* Rolling historical windows (multi-year data)
* Real-time data integration
* Seasonal variability considered

---

### Update Frequency

* Near real-time (future deployment)
* Currently offline batch analysis

---

### Methodology and Technical Approach

The service uses a **hybrid anomaly detection framework**:

---

#### 1. Baseline Modelling

* Derived from historical data (Service 1)
* Includes:

  * Seasonal patterns
  * Daily cycles
  * Temperature relationships

---

#### 2. Forecast-Based Comparison

* Uses predictions from **Service 2**
* Detects deviations from expected demand

---

#### 3. Digital Twin Comparison

* Uses simulated behaviour from **Service 3**
* Compares:

  * Expected vs actual system response

---

#### 4. Statistical Detection

* Rolling window analysis
* Threshold-based detection
* Context-aware anomaly identification

---

#### 5. Machine Learning Detection

* Unsupervised anomaly detection models
* Pattern recognition across time-series
* Clustering-based anomaly identification

---

#### 6. Fault Diagnosis

Anomalies are categorised into:

* Consumption anomalies (unexpected peaks)
* Temperature anomalies (ΔT inefficiency)
* Hydraulic anomalies (flow imbalance)
* Control anomalies (valve/pump misbehaviour)

---

## 5. Service Outputs

* Time-stamped anomaly alerts
* Severity classification
* Diagnostic insights (root-cause hints)
* Historical anomaly trends
* Visual dashboards (deviation plots)

---

### Example Outputs

* Abnormal consumption peak
* High return temperature (inefficiency)
* Flow imbalance across network
* Unexpected demand vs forecast

---

## 6. Evaluation Protocols & Metrics

### Evaluation Objectives

* Accuracy
* Reliability
* Operational usefulness

---

### Evaluation Method

* Backtesting using historical data
* Comparison with known anomalies
* Simulation-based validation

---

### Metrics

* Detection rate
* False alarm rate
* Response time
* Precision / Recall
* Operational usefulness

---

### Additional Evaluation

* Ability to detect recurring patterns
* Early warning effectiveness
* Impact on operational decisions

---

## 7. Implementation & Availability

* Developed in **Jupyter Lab environment**
* Uses:

  * Historical data
  * Real-time datasets (for testing)

---

### Current Status

* Offline operation
* Analytical validation phase

---

### Future Deployment

* Integration into **EnerTEF platform**
* Real-time monitoring capability
* API-based alerting system

---

### Integration Capabilities

* Data streams (IoT / SCADA)
* Forecasting modules
* Digital twin simulation engine
* Visual dashboards

---

## 8. Relationship with Other Services

| Service   | Role                                    |
| --------- | --------------------------------------- |
| Service 1 | Baseline & initial anomaly detection    |
| Service 2 | Expected demand forecasting             |
| Service 3 | Simulation & scenario validation        |
| Service 4 | Real-time anomaly detection & diagnosis |

---

## 9. Final Notes

This service represents a **critical layer in DHN intelligence**, enabling:

* Transition from reactive to proactive operation
* Early fault detection
* Improved energy efficiency
* Reduced operational risks

By combining **data, forecasting, and simulation**, it creates a comprehensive anomaly detection and diagnosis framework for modern district heating systems.
