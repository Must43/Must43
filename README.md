## Hi, I'm Hammad 👋

M.Eng. student in **International Automotive Engineering** at **Technische Hochschule Ingolstadt (THI)**, with a B.Sc. in Mechatronics Engineering.
I work on **machine learning for automotive systems**: battery data, in-vehicle networks (CAN) and sensor data from radar, LiDAR and camera.

🔎 **Currently looking for a Master's thesis or internship** in automotive ML / AI (Germany).

---

### 🔧 Tech stack

**Languages & ML:** Python · PyTorch · Scikit-learn · XGBoost · NumPy · Pandas · OpenCV · C++ · MATLAB/Simulink · Simscape<br>
**Automotive:** CAN / LIN · Vector CANoe & CANalyzer · CAPL · ECUs · UDS, AUTOSAR & ISO 26262 (basics)<br>
**Simulation & robotics:** ROS · Gazebo · CARLA · ANSYS (thermo-electric)<br>
**Methods:** Regression · Random Forest · Isolation Forest · Reinforcement Learning (DQN, DDPG) · Feature engineering · Sensor calibration

---

### 🚗 Projects with code

**[CAN-Bus Intrusion Detection](https://github.com/Must43/can-bus-anomaly-detection)** · Python, scikit-learn<br>
Rule-based IDS vs. Isolation Forest vs. Random Forest on the HCRL Car-Hacking dataset (real vehicle, DoS and Fuzzy attacks). Timing rules learned from attack-free traffic reach F1 0.99 with ~0.1 % false positives. A supervised Random Forest is perfect on attacks it has seen but detects 0.1 % of an unseen attack type.

**[Battery SoC & Temperature ML](https://github.com/Must43/battery-soc-temperature-ml)** · Python, scikit-learn<br>
SoC estimation and temperature-rise prediction on NASA Li-ion discharge data, evaluated on cells the model never saw (leave-one-battery-out). SoC RMSE 3.4 % (74 % lower than a voltage-only baseline); temperature-rise MAE 0.53 °C, R² 0.96.

**[Lane-Departure Warning with Haptic Steering Wheel](https://github.com/Must43/lane-departure-warning)** · Python, OpenCV, Arduino<br>
Based on my B.Sc. final project: classical lane detection (~230 FPS) with left/right departure warning sent to an Arduino that drives vibration motors in the steering wheel. Tested with simulated vehicle drift.

### 🔬 Other projects

**Battery Fast-Discharge Control with DQN** *(in collaboration with CARISSMA, THI)* · MATLAB/Simulink, Simscape<br>
Built a Simulink/Simscape battery model with a thermal sub-model, parameterised for a real 30 Ah cell, and trained a DQN agent to control discharge. ~23 % shorter discharge time than the conventional lab procedure, with 100 % thermal-safety compliance across 50 episodes.

**Multi-Sensor Degradation Study** · ROS<br>
Integrated radar, LiDAR and camera in ROS, built the data-acquisition pipeline and analysed sensor degradation in adverse weather.

**Radar Sensor De-Icing** · ANSYS<br>
Thermo-electric simulation of an SRR600 radar sensor: target de-icing in 90 s with max temperature below 85 °C.

---

### 🌐 Languages
English (C1) · German (B1, B2 in progress)

### 📫 Contact
[LinkedIn](https://www.linkedin.com/in/hammad-mustafa-a35320176/) · Based in Ingolstadt, Germany
