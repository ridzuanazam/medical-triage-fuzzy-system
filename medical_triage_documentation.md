# Medical Triage Fuzzy Logic System

This document outlines the design and process of the Fuzzy Logic Medical Triage System implemented in Python using the `skfuzzy` library. The system simulates the triage process, automatically categorizing patients into different priority zones based on their vital signs.

> [!NOTE]
> The rules and threshold values are modeled after standard emergency medical triage guidelines (such as the Malaysian Triage System).

## 1. System Overview

The system uses **Fuzzy Logic** to handle the uncertainty and continuous nature of medical vitals. Instead of strict cutoffs (e.g., Temperature > 38°C is instantly "Fever", 37.9°C is "Normal"), fuzzy logic assigns a _degree of membership_ to ranges, allowing a smooth transition between conditions.

### The Process Flow

1. **Fuzzification (Input Variables):** The system takes real-world crisp values (like a heart rate of 110 bpm) and converts them into fuzzy memberships (e.g., 60% Tachycardia, 40% Normal).
2. **Inference Engine (Rules):** It evaluates these fuzzy inputs against a predefined set of logical rules (IF-THEN statements) to determine the fuzzy output.
3. **Defuzzification (Output):** The fuzzy output is aggregated and converted back into a single crisp value (Triage Score) which maps directly to a Priority Zone (Red, Yellow, or Green).

## 2. Input Variables (Antecedents)

The system tracks 8 physiological parameters. Each parameter has a defined universe (range) and is divided into several membership functions (categories).

| Variable                   | Abbreviation  | Range      | Categories (Membership Functions)                                                                |
| :------------------------- | :------------ | :--------- | :----------------------------------------------------------------------------------------------- |
| **Temperature (°C)**       | `temperature` | 28 - 45.1  | Severe Hypothermia, Mild Hypothermia, Normal, Fever, High Fever, Hyperpyrexia                    |
| **Heart Rate (bpm)**       | `hr`          | 20 - 161   | Severe Bradycardia, Bradycardia, Normal, Tachycardia, Severe Tachycardia                         |
| **Systolic BP (mmHg)**     | `sbp`         | 70 - 221   | Hypotension, Normal, Elevated, Hypertension, Crisis                                              |
| **Diastolic BP (mmHg)**    | `dbp`         | 40 - 151   | Hypotension, Normal, Elevated, Hypertension, Crisis                                              |
| **Respiratory Rate (bpm)** | `rr`          | 0 - 51     | Severe Bradycardia (Bradypnea), Bradycardia, Normal, Tachycardia (Tachypnea), Severe Tachycardia |
| **Oxygen Saturation (%)**  | `spo2`        | 80 - 100.1 | Severe Hypoxia, Mild Hypoxia, Normal                                                             |
| **Glasgow Coma Scale**     | `gcs`         | 3 - 16     | Severe Injury, Moderate Injury, Mild Injury, Normal                                              |
| **Pain Score**             | `pain_score`  | 0 - 10.1   | Mild Pain, Moderate Pain, Severe Pain                                                            |

## 3. Output Variable (Consequent)

The system outputs a single **Triage Score** ranging from `0.0` to `1.0`.

- **Green Zone (Non-Critical):** Triage Score < 0.4
- **Yellow Zone (Semi-Critical):** Triage Score between 0.4 and 0.7
- **Red Zone (Critical):** Triage Score > 0.7

## 4. Fuzzy Rules Engine

The decision-making heart of the system consists of three main rule categories. The inference engine evaluates these rules simultaneously.

> [!WARNING]
> The Red Zone takes absolute priority. If a single vital sign falls into a critical state, the patient is immediately flagged as Red, regardless of how normal the other vitals are.

# 🏥 Fuzzy Logic-Based Medical Triage System

## ✅ Rule-Based Decision Framework

This system classifies patients into three triage levels:

- 🔴 **RED (Critical)**
- 🟡 **YELLOW (Semi-Critical)**
- 🟢 **GREEN (Non-Critical)**

The rules are designed using a hybrid fuzzy logic approach combining **data-driven membership functions (HR, SBP, DBP)** and **expert-defined rules**.

---

## 🔴 Rule 1: RED ZONE (Critical)

### Description

A patient is immediately classified as **RED** if **any single vital sign is critically abnormal**.

### Rule

**IF** any of the following conditions are true:

- Heart Rate is **Severe Bradycardia** OR **Severe Tachycardia**
- Systolic Blood Pressure is **Hypotension** OR **Crisis**
- Diastolic Blood Pressure is **Crisis**
- Respiratory Rate is **Severe Bradypnea** OR **Severe Tachypnea**
- SpO₂ is **Severe Hypoxia**
- Temperature is **Severe Hypothermia** OR **Hyperpyrexia**
- Glasgow Coma Scale (GCS) is **Severe Injury**
- Pain Score is **Severe Pain**

**THEN**

➡️ Triage Level = **🔴 RED**

---

### ✅ Characteristics

- Uses **OR logic (maximum operator)**
- Highly sensitive to critical conditions
- Even **one abnormal parameter** triggers RED
- Designed for **life-threatening situations**

---

## 🟡 Rule 2: YELLOW ZONE (Semi-Critical)

### Description

A patient is classified as **YELLOW** if **moderate abnormalities exist**, without triggering any RED conditions.

### Rule

**IF** any of the following conditions are true:

- (**Heart Rate is Bradycardia OR Tachycardia**)  
  **AND**  
  (**Respiratory Rate is Bradypnea OR Tachypnea**)

**OR**

- Systolic AND Diastolic Blood Pressure indicate **Hypertension**
- SpO₂ is **Mild Hypoxia**
- Temperature is **Mild Hypothermia** OR **High Fever**
- GCS is **Moderate Injury** OR **Mild Injury**
- Pain Score is **Moderate Pain**

**THEN**

➡️ Triage Level = **🟡 YELLOW**

---

### ✅ Characteristics

- Uses **mixed logic (AND + OR)**
- Requires **combined physiological stress** OR **one moderate abnormality**
- Reduces false alarms compared to simple OR logic
- Represents **moderate risk requiring monitoring**

---

## 🟢 Rule 3: GREEN ZONE (Non-Critical)

### Description

A patient is classified as **GREEN** only if **all vital signs are within safe or acceptable ranges**.

### Rule

**IF** all the following conditions are satisfied:

- Heart Rate is **Normal**
- Systolic Blood Pressure is **Normal** OR **Elevated**
- Respiratory Rate is **Normal**
- SpO₂ is **Normal**
- GCS is **Normal**

**AND**

- Temperature is **Normal** OR **Fever**
- Pain Score is **Mild Pain**

**THEN**

➡️ Triage Level = **🟢 GREEN**

---

### ✅ Characteristics

- Uses **AND logic (minimum operator)**
- Strict condition: all parameters must be acceptable
- Represents **clinically stable patients**
- Slightly relaxed constraints improve robustness

---

## ✅ Key Improvements in This Design

### ✔ Balanced Sensitivity

| Zone   | Trigger Behavior                                   |
| ------ | -------------------------------------------------- |
| RED    | Immediate (any critical condition)                 |
| YELLOW | Moderate (combined or single moderate abnormality) |
| GREEN  | Strict stability (all conditions must be safe)     |

---

### ✔ Reduced Rule Conflict

- Prevents YELLOW from triggering too easily
- Reduces overlap misclassification
- Improves separation between triage levels

---

### ✔ Hybrid Approach

- **Data-driven (FCM-based):**
  - Heart Rate (HR)
  - Systolic Blood Pressure (SBP)
  - Diastolic Blood Pressure (DBP)

- **Expert-defined:**
  - RR, SpO₂, Temperature, GCS, Pain Score

---

## ✅ Final Insight

This fuzzy triage system mimics real clinical reasoning:

- 🔴 **Single critical abnormality → RED**
- 🟡 **Moderate combined abnormalities → YELLOW**
- 🟢 **Fully stable condition → GREEN**

It supports:

- ✅ smooth transitions between classes
- ✅ uncertainty handling
- ✅ interpretable medical decisions

---

## 5. System Execution

To run a simulation, the system accepts crisp values for a specific patient. For example:

```python
triage_sim.input['temperature'] = 38.8   # High Fever
triage_sim.input['hr'] = 110             # Tachycardia
triage_sim.input['sbp'] = 115            # Normal
triage_sim.input['dbp'] = 75             # Normal
triage_sim.input['rr'] = 22              # Mildly elevated
triage_sim.input['spo2'] = 98            # Normal
triage_sim.input['gcs'] = 15             # Alert
triage_sim.input['pain_score'] = 7       # Moderate-to-Severe pain
```

Once `triage_sim.compute()` is called, the system calculates the weighted overlap of all the triggered rules, applies defuzzification (commonly using the centroid method), and outputs a numerical Triage Score which translates to the final patient priority category.
