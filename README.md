<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Baliji Niroop. Automobile engineering student exploring where vehicles meet IoT, AI and ML." width="100%">
</picture>

## If it moves, I want to make it think.

I'm a final-year Automobile Engineering student at VNR VJIET, Hyderabad, graduating in 2027. My interest goes beyond cars, to bikes, drones and whatever comes next.

Most machines only follow commands. I want to build ones that sense what is happening around them, understand it and adapt. AI and embedded systems are how I'm working towards that.

I've started with vehicle diagnostics, CAN bus security and EV battery health. I learn by building, testing and being honest about what doesn't work yet.

**Open to internships, research and collaboration** in intelligent vehicles, embedded systems, automotive software and EVs.

[LinkedIn](https://www.linkedin.com/in/niroop-baliji-061a17374) · [All repositories](https://github.com/Baliji-Niroop?tab=repositories)

## Featured projects

### [OBD-X](https://github.com/Baliji-Niroop/OBD-X): offline vehicle diagnostics

A local app that turns vehicle data into live dashboards, health scores and PDF reports. It works with a built-in simulator or an OBD-II CSV log.

- **Built with:** Python, FastAPI, React, SQLite
- **Checked by:** 65 automated tests on Linux and Windows
- **Status:** the ELM327 adapter connection is written, but not yet tested on a real vehicle

### [CAN-Guard](https://github.com/Baliji-Niroop/CAN-GUARD): sensor fault or cyberattack?

Checks whether signals on a car's CAN bus obey physics, then labels a problem as a fault, an attack or a harmless driving effect.

- **Built with:** Python, scikit-learn, cantools, python-can, Streamlit
- **Result:** 0.92 macro-F1 at telling attacks from faults, against 0.46 for a timing-only baseline
- **Status:** tested on simulated drives only, with a small test set

### [Battery Passport Estimator](https://github.com/Baliji-Niroop/EV-BATTERY-PASSPORT): EV battery health

Estimates battery health from a short, noisy piece of charging data, shows how certain it is, and signs the result so that edits can be detected.

- **Built with:** Python, machine learning, Kalman filter, Ed25519 signatures
- **Result:** 3.68-point error, against 4.40 for a linear baseline
- **Status:** tested on synthetic battery data only

## More work

- **[ESP32 Smart Plant Care](https://github.com/Baliji-Niroop/SMART_PLANT_CARE):** C++ firmware that runs a pump only when every sensor and safety check passes. Includes unit tests and a Wokwi simulation.
- **[Engine Oil Health](https://github.com/Baliji-Niroop/engine-oil-health-prediction-IDEAS-2025):** four-person internship project comparing machine-learning models on engine data. The labels come from fixed rules, so the scores do not show real oil-condition accuracy.

## Experience

- **IDEAS, ISI Kolkata:** internship in autumn 2025, working on the engine oil project above
- **South Central Railway:** internship observing coach and wheel maintenance workshops
- **Aravalli Terrain Vehicle Championship 2025:** member of a student all-terrain vehicle team

## Skills

| Area | Tools |
|---|---|
| **Automotive** | OBD-II, CAN bus, DBC files, EV battery modelling |
| **Embedded** | ESP32, C++, PlatformIO, MQTT |
| **Machine learning** | Python, scikit-learn, XGBoost, Keras, SHAP, pandas, NumPy |
| **Software** | FastAPI, React, SQLite, Streamlit, pytest, Git, GitHub Actions |
| **Engineering** | MATLAB/Simulink, CATIA |

## What's next

1. Test OBD-X on a real car, in read-only mode
2. Try the battery estimator on real cell data
3. Run CAN-Guard on a small ESP32 CAN test bench
