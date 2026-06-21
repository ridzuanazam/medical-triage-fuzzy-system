# 🏥 Fuzzy Logic-Based Medical Triage System

## 📌 Overview

This project implements a **Fuzzy Inference System (FIS)** for medical triage classification, designed to assist in categorizing patients into:

- 🟢 **GREEN** – Non-Critical
- 🟡 **YELLOW** – Semi-Critical
- 🔴 **RED** – Critical

The system combines **data-driven clustering (Fuzzy C-Means)** with **expert-defined clinical rules** to simulate real-world triage decision-making under uncertainty.

---

## 🧠 Key Features

✅ Hybrid approach:

- **Data-driven membership functions** for:
  - Heart Rate (HR)
  - Systolic Blood Pressure (SBP)
  - Diastolic Blood Pressure (DBP)

- **Expert-defined membership functions** for:
  - Respiratory Rate (RR)
  - Oxygen Saturation (SpO₂)
  - Temperature
  - Glasgow Coma Scale (GCS)
  - Pain Score

✅ Fuzzy logic rules for realistic medical reasoning  
✅ Handles uncertainty and overlapping conditions  
✅ Produces interpretable outputs (membership degrees & triage score)

---

## ⚙️ Methodology

### 1. Data-Driven Membership Functions

- Applied **Fuzzy C-Means (FCM)** clustering
- Extracted cluster centers and spreads
- Converted into **trapezoidal membership functions**

### 2. Fuzzy Rule Base

Three main rule categories:

- 🔴 **RED** → triggered by any critical abnormality
- 🟡 **YELLOW** → triggered by moderate abnormalities
- 🟢 **GREEN** → requires all vital signs to be normal

### 3. Fuzzy Inference

- Mamdani-type fuzzy inference system
- Aggregation of rules
- Defuzzification to obtain crisp triage score

---

## 📊 Input Variables

| Variable    | Description              | Range              |
| ----------- | ------------------------ | ------------------ |
| HR          | Heart Rate               | 20 – 160 bpm       |
| SBP         | Systolic Blood Pressure  | 70 – 220 mmHg      |
| DBP         | Diastolic Blood Pressure | 40 – 150 mmHg      |
| RR          | Respiratory Rate         | 0 – 50 breaths/min |
| SpO₂        | Oxygen Saturation        | 80 – 100 %         |
| Temperature | Body Temperature         | 28 – 45 °C         |
| GCS         | Neurological Status      | 3 – 15             |
| Pain Score  | Pain Level               | 0 – 10             |

---

## 🧾 Output

The system produces:

- **Triage Score (0–1)**
- **Membership Degrees:**
  - Green
  - Yellow
  - Red

Final decision is based on the **maximum membership value**.

---

## 🧪 Example Interpretation

```

Score = 0.52

Green: 0.10
Yellow: 0.85
Red: 0.05

→ Final Decision: YELLOW

```

---

## 🧩 System Pipeline

```

Input Data
↓
Fuzzy C-Means (HR, SBP, DBP)
↓
Membership Function Creation
↓
Fuzzy Rule Evaluation
↓
Aggregation
↓
Defuzzification
↓
Triage Output

```

---

## 🚀 How to Run

```bash
# Install dependencies
pip install numpy scikit-fuzzy matplotlib

# Run your script
python main.py
```

---

## 📁 Project Structure

```
medical-triage/
│
├── data/
├── notebooks/
├── src/
│   ├── clustering.py
│   ├── fuzzy_system.py
│   ├── rules.py
│
├── README.md
└── requirements.txt
```

---

## ✅ Key Contributions

- ✅ Integration of **FCM with fuzzy inference**
- ✅ Hybrid data + expert rule system
- ✅ Improved rule balancing (AND vs OR tuning)
- ✅ Interpretable decision support model

---

## ⚠️ Limitations

- Dependent on quality of input data
- Membership functions for some variables are manually defined
- Not yet validated on real clinical datasets

---

## 🔧 Future Improvements

- Use full data-driven approach for all variables
- Optimize rules using machine learning
- Add real patient dataset validation
- Deploy as web application or dashboard

---

## 📚 References

- Zadeh, L. A. (1965). Fuzzy Sets
- Bezdek, J. C. (1981). Pattern Recognition with Fuzzy Objective Function Algorithms

---

## 👨‍💻 Author

**Muhammad Azam Ridzuan Bin Noor Hanan**

Aspiring AI Engineer | Fuzzy Logic & Intelligent Systems

---

## ⭐ License

This project is for academic and research purposes.

```

---

# ✅ ✅ Why this README is strong

This version:

✅ Looks professional (good for GitHub/portfolio)
✅ Explains your **hybrid fuzzy + FCM system clearly**
✅ Shows **technical depth** (good for AI/DS roles)
✅ Includes examples + structure + future work

---

```
