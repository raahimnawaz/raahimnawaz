### Hi, I'm Raahim

Robotics and autonomous systems engineer. I build intelligent machines that connect physical engineering with modern AI, from mathematical models and embedded control to autonomous systems operating in the real world.

My work spans robotics, aerospace, and physics-informed machine learning. I care about the entire engineering stack: understanding the underlying physics, designing the hardware, developing the intelligence, and validating the resulting system.

Most of my work falls into three lines, each building on earlier projects:

🌐 [Portfolio](https://raahimnawaz.vercel.app/)

---

#### Robotics

**[workbench-copilot](https://github.com/raahimnawaz/workbench-copilot)** · *Python · LeRobot · SO-101 arm*<br>
A voice-controlled lab assistant with a robot arm, built for the Meta Global AI Developer Hackathon 2026. A desk camera finds the tool you name and the arm picks it up; a command only runs when a local Llama model and a rule-based parser agree, giving **0 wrong moves** on 117 new phrasings.

Built from:

-  **[singularity-guard](https://github.com/raahimnawaz/singularity-guard)** · *groundwork*: the damped-least-squares control the arm's IK uses, studied on its own. Through a singularity the naive controller asks for **2,434 rad/s**; the damped one, 2.8.
-  **[ros2-vision-nodes](https://github.com/raahimnawaz/ros2-vision-nodes)** · *groundwork*: the same perception → decision → action loop, with hand gestures driving a robot base in Python and ROS 2.
-  **[monocular-vo](https://github.com/raahimnawaz/monocular-vo)** · *planned*: the wrist camera: visual SLAM from a single RGB camera, with foundation-model depth (Depth Anything v2) and a gtsam pose graph. On the TUM RGB-D benchmark, scored against motion-capture ground truth, it tracks all 256 keyframes with no resets, and 53 loop closures cut trajectory error by **36 %**.

#### Wildfire drone

**[wildfire-vtol](https://github.com/raahimnawaz/wildfire-vtol)** · *CFD · embedded · PCB Design*<br>
The flight core for a simulated wildfire-mapping fleet: a tiltrotor mothership and four fixed-wing FPV drones. Today it is quaternion attitude control on a chip with no floating-point unit, with the control loop sped up from **23 Hz to 179 Hz**.

Built with:

-  **[liftline](https://github.com/raahimnawaz/liftline)** · *planned: the wing model*: ML aerodynamics that hold up through stall, where the classic theory fails.
-  **[wildfire](https://github.com/raahimnawaz/wildfire)** · [live](https://raahimnawaz.github.io/wildfire/) · *planned: the fire forecast*: predicts where California fires will start and spread, from satellite data.

#### Motorsport

**[parc-ferme](https://github.com/raahimnawaz/parc-ferme)** · [live](https://raahimnawaz.github.io/parc-ferme/) · *Python · Numba · Bayesian Modeling*<br>
Post-session engineering debriefs for 2026 F1, worked out from public timing data by physics models checked against what the cars actually did. A digital 2026 car laps in **0.3 ms**, and a test bench with known answers recovers each team's mechanical grip to **0.3 %**.

Built on:

-  **[engine-map-pinn](https://github.com/raahimnawaz/engine-map-pinn)** · *in use: track model and lap simulator*: a better racing line saves **53 s** at the Nürburgring; doubling the power gains only **5–6 %**.
-  **[vehicle-dynamics-estimation](https://github.com/raahimnawaz/vehicle-dynamics-estimation)** · *planned: tyres and brakes*: five estimators, from a Kalman filter to physics-informed neural networks, compared on the same braking data. The C++ port runs a filter step in **7 ns**.
-  **[apex-forecast](https://github.com/raahimnawaz/apex-forecast)** · [live](https://raahimnawaz.github.io/apex-forecast/) · *planned: race strategy*: Bayesian F1 race forecasts for 2026. **93 %** of the finishing order comes down to the car.

#### Also

  - **[rsna-knee-abnormality-detection](https://github.com/raahimnawaz/rsna-knee-abnormality-detection)** · *Kaggle*: twelve findings per knee MRI, learned only from free-text radiology reports, with no paid API or compute. I found that every report-trained model treats three separate arthritis findings as one, and trained a model to separate them. Final submission 0.943 AUROC (Top 8%) on the private leaderboard.
- [flux](https://raahimnawaz.github.io/flux/) (interactive visualizations of the math behind robotics and machine learning) · [neutrino-atlas-reconstruction](https://github.com/raahimnawaz/neutrino-atlas-reconstruction) (finding neutrinos in real ATLAS collision data) · [poker-trainer](https://github.com/raahimnawaz/poker-trainer) (No-Limit Hold'em against bots, with each opponent's range inferred from their own play and every decision graded)

---

Python · C++ · PyTorch · NumPy / SciPy · ROS 2 · OpenCV · sensor fusion · physics-informed ML · embedded & edge deployment · KiCad
