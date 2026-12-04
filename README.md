<h1 align="center">Baliji Niroop</h1>

<p align="center">
  <strong>Automobile Engineering × Applied Machine Learning</strong><br/>
  Building data-driven tools for EV batteries, vehicle diagnostics and embedded systems.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/niroop-b-061a17374"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
  <img alt="Location" src="https://img.shields.io/badge/Hyderabad,_India-24292F?style=flat-square&logo=googlemaps&logoColor=white"/>
  <img alt="Status" src="https://img.shields.io/badge/Open_to-internships_%26_collaboration-2EA043?style=flat-square"/>
</p>

---

## About

B.Tech student in Automobile Engineering (VII semester) at **VNR VJIET**. My work sits where vehicle engineering meets data: estimating battery health from imperfect real-world signals, screening vehicle telemetry for faults, and writing fail-safe embedded firmware.

I prefer projects that state their limits plainly. Each repository below documents what is implemented, what is tested, and what is not.

**Focus areas**

- EV battery state-of-health and remaining-life estimation
- Vehicle diagnostics, OBD-II telemetry and predictive maintenance
- Embedded control with fail-safe logic (ESP32)
- Vehicle safety analytics

---

## Featured projects

### [Battery Passport Estimator](https://github.com/Baliji-Niroop/EV-BATTERY-PASSPORT)
Produces a signed EV battery-health passport from a short, noisy slice of charging data, the kind a car actually logs. Outputs state of health with calibrated 90% intervals, degradation-mode split from the dQ/dV fingerprint, and remaining cycles to 80%. It withholds the number when conditions fall outside its training data, and records that refusal. Tamper evidence uses Ed25519 signatures and a hash chain, with the EU Battery Regulation (2023/1542) as the motivating context.
`Python` `Machine Learning` `Cryptographic signing` `Uncertainty calibration`

### [OBD-X](https://github.com/Baliji-Niroop/OBD-X)
Local, offline vehicle diagnostics, monitoring and predictive-maintenance platform. A single process serves a React dashboard and a FastAPI service; telemetry comes from a built-in ICE/EV simulator or a read-only ELM327 OBD-II adapter. Provides per-system health scores, evidence-backed findings, Isolation Forest anomaly flags, trip analytics, PDF reports and CSV scoring.
`Python` `FastAPI` `React` `SQLite` `scikit-learn` `Streamlit`

### [ESP32 Smart Plant Care](https://github.com/Baliji-Niroop/SMART_PLANT_CARE)
Fail-safe watering controller firmware. The pump runs only when a valid sensor frame, dry soil, safe environment, water in the tank and an expired cooldown all hold; a separate watchdog limits runtime. Includes calibration stored in NVS, optional MQTT telemetry, CI and a Wokwi simulation.
`C++` `ESP32` `PlatformIO` `MQTT`

---

## Technical skills

| Area | Tools |
| :-- | :-- |
| **Languages** | Python, C++, MATLAB, JavaScript |
| **Machine learning & data** | scikit-learn, NumPy, pandas, Jupyter |
| **Backend & frontend** | FastAPI, React, SQLite, Streamlit |
| **Embedded** | ESP32, PlatformIO, MQTT |
| **Modelling & tooling** | MATLAB/Simulink (learning), Git, GitHub Actions, VS Code |

---

## Currently

- Deepening MATLAB/Simulink and machine learning for vehicle systems
- Extending battery-health work toward real, non-synthetic cell data
- Exploring materials and composites for lightweight automotive structures

---

## Get in touch

Open to internships, research collaboration and engineering conversations in EV systems, vehicle safety and automotive ML.
Reach me on [LinkedIn](https://www.linkedin.com/in/niroop-b-061a17374).
