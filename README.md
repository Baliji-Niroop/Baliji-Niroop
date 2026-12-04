<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Baliji Niroop. Student engineer building tools that read the health of batteries and vehicles." width="100%">
</picture>

I study Automobile Engineering (VII semester) at VNR VJIET and learn by building: models that estimate battery health from imperfect real-world signals, software that screens vehicle telemetry for faults, and fail-safe embedded firmware. Every project below says what works, what is tested and what is not.

[LinkedIn](https://www.linkedin.com/in/niroop-b-061a17374) · Open to internships, research and collaboration

### Projects

**[Battery Passport Estimator](https://github.com/Baliji-Niroop/EV-BATTERY-PASSPORT)**<br>
A signed battery-health certificate built from the short, noisy slice of charging a car actually logs. It reports state of health with a calibrated interval, separates lithium loss from active-material loss, and withholds the number when conditions fall outside its training data.<br>
<sub>Python · machine learning · Ed25519 · synthetic data · EU Regulation 2023/1542</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v-passport-dark.svg">
  <img src="assets/v-passport-light.svg" alt="Animation: a battery cell's dQ/dV curve flattens as state of health falls" width="100%">
</picture>


**[OBD-X](https://github.com/Baliji-Niroop/OBD-X)**<br>
Offline vehicle diagnostics: a React dashboard and FastAPI service fed by a simulator or an ELM327 OBD-II adapter, with health scores, anomaly flags and PDF reports.<br>
<sub>Python · FastAPI · React · SQLite · a screening tool, not a safety system</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v-obdx-dark.svg">
  <img src="assets/v-obdx-light.svg" alt="Animation: telemetry traces scroll and an anomaly is flagged" width="100%">
</picture>


**[Engine Oil Health Prediction](https://github.com/Baliji-Niroop/engine-oil-health-prediction-IDEAS-2025)**<br>
Classifies engine-oil health from RPM, temperature and pressure. Seven base models, a stacking ensemble and a Keras network, explained with SHAP.<br>
<sub>Python · XGBoost · Keras · SHAP · team project, IDEAS Internship, ISI Kolkata, 2025</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v-oil-dark.svg">
  <img src="assets/v-oil-light.svg" alt="Animation: sensor readings flow into a classifier that outputs an oil health label" width="100%">
</picture>


**[ESP32 Smart Plant Care](https://github.com/Baliji-Niroop/SMART_PLANT_CARE)**<br>
Fail-safe watering firmware. The pump runs only when the sensor frame, soil, climate, tank and cooldown checks all pass.<br>
<sub>C++ · ESP32 · PlatformIO · MQTT · CI and Wokwi simulation</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v-plant-dark.svg">
  <img src="assets/v-plant-light.svg" alt="Animation: six safety checks light up before the pump runs" width="100%">
</picture>


### Now

- **Learning** MATLAB/Simulink and machine learning for vehicle systems
- **Exploring** materials and composites, data analysis, research
- **Next** moving the battery work from synthetic to real cell data

### Tools

Python · C++ · MATLAB · JavaScript · scikit-learn · XGBoost · Keras · SHAP · NumPy · pandas · FastAPI · React · SQLite · ESP32 · PlatformIO · Git
