# AI Assignment 1: Intelligent Agent Specification

## Project Overview
This repository contains the first assignment for the CS301 Artificial Intelligence course. The objective is to apply Russell & Norvig's agent frameworks (Chapter 2) to a real-world system, emphasizing the design of rational agents that operate effectively in complex, uncertain environments.

**Course Requirements:** Students must specify a chosen agent system, decompose it using PEAS analysis, classify its environment properties, and provide critical analysis with practical implications.

---

## Chosen System: Autonomous Crop Health Monitoring Agent

An intelligent agent system designed for precision agriculture, specifically targeting early-stage crop disease detection and plant health assessment in large-scale farms (100+ hectares).

**System Scope:** The agent combines aerial reconnaissance with ground-level data collection to provide comprehensive crop health monitoring and actionable recommendations for farm management.

---

## Task 1: PEAS Specification

### Performance Measures
- **Detection Accuracy**: F1-score ≥ 0.92 for disease identification
- **Operational Efficiency**: Coverage rate ≥ 50 hectares/battery cycle
- **Response Latency**: Detection-to-alert time ≤ 2 hours
- **Safety Compliance**: Zero incidents per 1,000 flight hours
- **Cost Effectiveness**: Cost per hectare monitored ≤ $5
- **Data Quality**: Image resolution ≥ 0.5cm/pixel at survey altitude

### Environment Characteristics
- **Physical Setting**: Rural agricultural landscapes (fields, orchards, vineyards)
- **Weather Conditions**: Variable cloud cover, wind speeds (0-25 mph), seasonal precipitation
- **Lighting**: Diurnal cycles, seasonal variation in solar angle, atmospheric scattering
- **Obstacles**: Trees, irrigation infrastructure, power lines, variable terrain elevation
- **Temporal Factors**: Crop growth stages, disease progression cycles, seasonal variations
- **Other Agents**: Farm workers, livestock, weather systems, pest populations

### Actuators (Output Mechanisms)
- **Primary Motion**: Brushless DC motors with variable speed controllers (4x for quadcopter)
- **Stabilization**: 3-axis gimbal system (roll, pitch, yaw) for camera stabilization
- **Sampling Devices**: Spectral filters, thermal camera gimbal rotation, ground sample collection arms
- **Communication**: Long-range wireless transmitter (5km range), data logging systems
- **Ground Systems**: Automated irrigation trigger system, pesticide application coordination interface

### Sensors (Input Mechanisms)
- **Optical Sensors**: Multispectral camera array (RGB, NIR, Red-edge, Thermal channels)
- **Positioning**: RTK-GPS for centimeter-level accuracy, barometric altimeter, compass
- **Flight Dynamics**: 9-axis IMU (accelerometer, gyroscope, magnetometer), ultrasonic downward-facing rangefinder
- **Environmental**: Ambient light sensors, wind speed anemometer, temperature/humidity probe
- **Computer Vision**: Optical flow sensor for drift detection, monocular depth estimation
- **Ground Sensors**: Soil moisture probes, soil temperature sensors at multiple depths

---

## Task 2: Environment Classification & Justification

| Property | Classification | Justification |
|----------|---------------|----|
| **Observability** | Partially Observable | Sensors have limited range and field-of-view; cannot detect subsurface soil pathogens, internal plant vascular diseases, or conditions obscured by leaf canopy. Weather and lighting limit sensor effectiveness. |
| **Agent Count** | Multi-agent | While the primary drone operates autonomously, it interacts with weather systems, farm workers, livestock, and other environmental agents. Ground sensors and irrigation systems form a larger agent ecosystem. |
| **Determinism** | Stochastic | Wind gusts cause unpredictable flight path deviations; sensor noise from lighting variations; disease progression follows probabilistic patterns; weather introduces uncertainty in scheduling and data quality. |
| **Episode vs. Sequential** | Sequential | Battery consumption, flight fatigue on motors, and cumulative sensor calibration drift depend on previous actions. Disease detection prioritization depends on historical health data. |
| **Static vs. Dynamic** | Dynamic | Environment changes continuously: crops grow, weather shifts, pests migrate, farm workers move through fields, and disease spreads. The agent must act while the world changes. |
| **Discrete vs. Continuous** | Continuous | Motor thrust (0-100%), gimbal angles (±180°), flight altitude, and spectral reflectance values exist in continuous spaces. However, decision-making may use discretized thresholds. |
| **Known vs. Unknown Environment** | Unknown | The agent must learn field topology, baseline crop health signatures, disease patterns, and environmental conditions through exploration and historical data. |

---

## Task 3: Critical Analysis

### 3.1 Most Challenging Environmental Property

**Primary Challenge: Stochastic Uncertainty**

The **stochastic** nature of the environment presents the greatest complexity because:

1. **Sensor Noise Compounding**: Environmental variables (wind-induced motion, cloud shadows, atmospheric scattering) create measurement noise that accumulates over time. A 5% detection error per image becomes compounded across 10,000+ images per survey.

2. **Decision Under Uncertainty**: The agent must distinguish between:
   - Actual disease symptoms (requiring intervention)
   - Environmental noise (shadows, water droplets, sensor artifacts)
   - Natural plant variation and stress responses
   
   Misclassification costs are asymmetric: false positives waste resources; false negatives allow disease spread.

3. **Probabilistic Disease Progression**: Crop diseases don't manifest deterministically. The same environmental conditions may trigger disease in stressed plants but not in healthy ones, requiring probabilistic reasoning about plant vulnerability.

4. **Optimal Action Selection**: The agent must trade off:
   - **Speed** (quick survey, cover more area) vs. **Precision** (slow flight, higher image resolution)
   - **Coverage** (systematic survey) vs. **Targeting** (focus on high-risk areas with incomplete information)
   - **Resource Consumption** (battery drain) vs. **Information Gain**

**Mitigation Strategy**: Implement Bayesian filtering to maintain belief states about crop health, combine multiple sensor modalities to reduce individual sensor noise, and use ensemble methods for disease detection to improve robustness to stochasticity.

### 3.2 Secondary Challenge: Dynamic + Partial Observability

The interaction between **dynamic** and **partially observable** properties creates a compounding challenge:
- Crops grow between surveys, changing appearance and making historical comparisons difficult
- Disease spreads while the agent is still surveying (latency problem)
- Weather changes during a flight mission, affecting data quality
- Worker activity and irrigation events occur between observations

**Implication**: The agent must plan survey routes considering both incomplete current knowledge AND predicted environmental changes.

### 3.3 Utility Function Design

#### Initial Utility Function
```
U(Action) = w₁·Accuracy + w₂·Coverage + w₃·Safety - w₄·Cost
```

**Component Definitions:**
- **Accuracy**: F1-score for disease detection (0 to 1)
- **Coverage**: Hectares surveyed per battery cycle (continuous, 0 to 100)
- **Safety**: Inverse of collision risk score (0 to 1)
- **Cost**: Operational costs in dollars (0 to 1000)

#### Weighted Configuration Examples

**Configuration A - High Precision (Disease Hotspot):**
```
U = 0.50·Accuracy + 0.15·Coverage + 0.30·Safety - 0.05·Cost
```
**Result**: Agent flies slowly (0.5 m/s), maintains low altitude (10m), spends 15 seconds per plot.
**Use Case**: Vineyards with history of fungal infections; premium grapes requiring perfect quality.

**Configuration B - Balanced (General Farm):**
```
U = 0.30·Accuracy + 0.40·Coverage + 0.20·Safety - 0.10·Cost
```
**Result**: Agent flies at moderate speed (2 m/s), altitude (20m), surveys quickly but thoroughly.
**Use Case**: Commodity crops on large acreage with moderate disease pressure.

**Configuration C - High Efficiency (Monitoring Only):**
```
U = 0.20·Accuracy + 0.50·Coverage + 0.20·Safety - 0.10·Cost
```
**Result**: Agent flies fast (4 m/s), higher altitude (30m), prioritizes area coverage.
**Use Case**: Early-season scouting to identify problem areas for detailed follow-up.

---

## Task 4: Implementation Considerations

### Sensing Strategy
- **Multispectral Fusion**: Combine RGB, NIR, and thermal data; calculate vegetation indices (NDVI) for health assessment
- **Temporal Comparison**: Compare current survey against baseline and previous surveys to detect changes
- **Multi-Scale Analysis**: Analyze both pixel-level details and field-level patterns

### Reasoning Architecture
- **Belief State**: Maintain probabilistic map of crop health confidence levels
- **Anomaly Detection**: Identify regions that deviate from expected patterns
- **Causal Reasoning**: Distinguish correlation (symptom) from causation (disease type)

### Decision-Making Framework
- **Greedy Approach**: Simple coverage-first strategy for baseline comparison
- **MDP Formulation**: Model as Markov Decision Process with battery state, location state, and partial health knowledge
- **Information Gain**: Prioritize surveying high-uncertainty regions

### Failure Modes & Mitigation
| Failure Mode | Impact | Mitigation |
|-------------|--------|-----------|
| GPS drift in tree cover | Navigation errors, missed areas | Fallback to optical flow, pre-planned waypoints |
| Spectral sensor saturation in bright sun | Detection failures | Adaptive exposure, multiple passes at different times |
| Battery depletion mid-survey | Incomplete data, crash risk | Conservative flight planning, mid-flight rechaging stations |
| False positives on disease | Unnecessary pesticide application | Ensemble voting, human expert review threshold |

---

## Task 5: Evaluation Metrics

### Quantitative Metrics
- **Disease Detection Precision/Recall**: TP/(TP+FP) and TP/(TP+FN) against ground truth (manual scouting)
- **Coverage Completeness**: Percentage of field surveyed per mission
- **Operational Efficiency**: Hectares per watt-hour, cost per hectare surveyed
- **Latency**: Time from disease emergence to detection alert
- **Safety**: Near-miss events, obstacle detection accuracy

### Qualitative Assessment
- **Farmer Satisfaction**: Usefulness of recommendations for management decisions
- **Integration**: Compatibility with existing farm management systems
- **Adaptability**: Performance across different crop types and farm sizes

---

## Conclusion

The autonomous crop health monitoring agent must balance multiple competing objectives in a complex, uncertain environment. The stochastic nature of agricultural systems requires sophisticated probabilistic reasoning, while the multi-faceted utility function demands careful weight calibration based on farm-specific priorities. Success depends on robust sensor fusion, adaptive planning, and human-in-the-loop validation to handle edge cases and novel disease presentations.

**Key Insight**: The agent's rationality should be measured not by perfect accuracy in isolation, but by maximizing expected utility given real-world constraints of incomplete information, resource limitations, and the stochastic nature of both environmental conditions and biological systems.
