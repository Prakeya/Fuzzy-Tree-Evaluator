# Fuzzy Tree-Based Appliance Aging & Health Estimator

## Overview

The Fuzzy Tree-Based Appliance Aging & Health Estimator is a predictive maintenance system designed to evaluate the health condition of a washing machine using fuzzy logic and fuzzy decision tree techniques.

The system analyzes appliance behavior through operational parameters and classifies the appliance into one of three categories:

- Healthy
- Aging
- Near Failure

Unlike traditional monitoring systems, this approach does not require expensive sensors or large machine-learning datasets, making it a cost-effective software-based solution.

---

## Problem Statement

Electrical appliances gradually deteriorate due to continuous operation, component wear, and aging. Existing monitoring techniques often rely on:

- Manual inspection
- Scheduled maintenance
- Hardware sensor-based monitoring
- Machine learning models requiring large datasets

These methods can be costly, complex, and difficult to deploy for small-scale household appliances.

This project aims to provide an intelligent software-based solution that estimates appliance health using fuzzy logic.

---

## Objectives

- Develop a fuzzy tree-based appliance health estimation system.
- Analyze appliance behavior using:
  - Power Consumption Increase
  - Startup Delay
  - Harmonic Distortion
  - Usage Frequency
- Handle uncertainty and imprecision through fuzzy logic.
- Classify appliance health as:
  - Healthy
  - Aging
  - Near Failure
- Demonstrate predictive maintenance without expensive hardware.

---

## Technologies Used

- Python
- Fuzzy Logic
- Fuzzy Inference System (FIS)
- Decision Tree Structure
- NumPy
- Matplotlib (Optional for Visualization)

---

## System Architecture

### Inputs

1. Power Consumption Increase (%)
2. Startup Delay (seconds)
3. Harmonic Distortion (%)
4. Usage Frequency (cycles/day)

### Fuzzy Tree Structure

#### FIS1 – Electrical Stress Estimation

Inputs:
- Power Consumption
- Startup Delay

Output:
- Electrical Stress (ES)

#### FIS2 – Thermal Stress Estimation

Inputs:
- Harmonic Distortion
- Usage Frequency

Output:
- Thermal Stress (TS)

#### FIS3 – Final Health Estimation

Inputs:
- Electrical Stress
- Thermal Stress

Output:
- Health Score (HS)

---

## Methodology

### Step 1: Input Collection

The appliance operating parameters are collected.

### Step 2: Fuzzification

Input values are converted into fuzzy membership values using triangular membership functions:

- Low
- Medium
- High

### Step 3: Rule Evaluation

IF–THEN fuzzy rules are applied.

Example:

```
IF Power is High AND Startup Delay is Slow
THEN Electrical Stress is Severe
```

### Step 4: Fuzzy Tree Processing

The outputs of lower-level fuzzy systems become inputs to higher-level systems.

### Step 5: Defuzzification

The fuzzy output is converted into a crisp health score.

### Step 6: Classification

The appliance condition is classified as:

| Health Score | Condition |
|-------------|------------|
| 80 – 100 | Healthy |
| 50 – 79 | Aging |
| 0 – 49 | Near Failure |

---

## Mathematical Model

Health Score:

```
HS = f(P, S, H, U)
```

Where:

- P = Power Consumption
- S = Startup Delay
- H = Harmonic Distortion
- U = Usage Frequency

The fuzzy decision system performs:

```
HS = Defuzzification(
        Rule Evaluation(
            Fuzzification(P,S,H,U)
        )
     )
```

---

## Sample Test Case

Input:

```
Power = 750 W
Startup Delay = 2.5 s
Harmonics = 4.5 %
Usage = 2 cycles/day
```

Results:

```
Electrical Stress = 60
Thermal Stress = 60
Health Score = 60
```

Prediction:

```
Appliance Condition = Aging
```

---

## Results

- Successfully developed a fuzzy tree-based health prediction model.
- Accurately analyzed appliance behavior using selected parameters.
- Classified appliance conditions into:
  - Healthy
  - Aging
  - Near Failure
- Demonstrated predictive maintenance using fuzzy logic.
- Reduced dependency on costly monitoring hardware.

---

## Advantages

- Low-cost implementation
- No expensive sensors required
- Handles uncertain data effectively
- Easy to interpret
- Supports preventive maintenance
- Scalable to other household appliances

---

## Future Enhancements

- Real-time IoT integration
- Smart sensor data collection
- Mobile dashboard for monitoring
- Machine learning and fuzzy hybrid models
- Multi-appliance health monitoring

---

## Team Members

- Prakeya S
- S Harshini Sree
- Thiyaanesh N R
- Yuvanidhi R

Course:
**22AIE114 – Introduction to Electrical and Electronics Engineering**

---

## References

1. Hung-Lu Wang, Reliability Evaluation of Household Appliance Protection System Based on Fuzzy Fault Tree Analysis, FSKD 2015.
2. S. R. Patil, P. R. Kumar, Smart Washing Machine Monitoring System Using IoT and Fuzzy Logic, 2021.
3. R. Kumar, S. Mishra, Condition Monitoring of Household Appliances Using Fuzzy Inference Systems, Wiley, 2019.
4. C. C. Lee, Fuzzy Logic in Control Systems, IEEE Transactions, 1990.
5. L. X. Wang and J. M. Mendel, Generating Fuzzy Rules by Learning from Examples, IEEE Transactions, 1992.
6. George J. Klir and Bo Yuan, Fuzzy Sets and Fuzzy Logic: Theory and Applications, 1995.

---

## License

This project is developed for academic and educational purposes.
