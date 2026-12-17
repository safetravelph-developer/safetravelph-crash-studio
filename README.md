# SafeTravelPH Crash Studio

**An open-source, interactive 3D road safety and kinetic energy simulator built for Philippine streets.**

[![Live Simulator](https://img.shields.io/badge/Live%20App-safetravelph.org-059669?style=for-the-badge)](https://www.safetravelph.org/safetravelph-crash-studio)
[![GitHub Repo](https://img.shields.io/badge/Open%20Source-GitHub-0f172a?style=for-the-badge&logo=github)](https://github.com/safetravelph-developer/safetravelph-crash-studio)

[**Launch SafeTravelPH Crash Studio →**](https://www.safetravelph.org/safetravelph-crash-studio)

---

## About the Project

**SafeTravelPH Crash Studio** makes the invisible physics of traffic collisions easy to see, test, and understand. Designed by **SafeTravelPH Mobility Innovations Organization, Inc.**, it lets commuters, students, educators, engineers, and government planners simulate how **mass, speed, weather, street protection, and timing** shape crash severity across everyday Philippine road users.

Built as a **zero-build, single-file HTML web app**, anyone can open it directly in a browser, embed it in a CMS (such as Wix), or fork and extend it for classrooms, LGU workshops, and policy research.

---

## Key Features

- **11 Philippine Road User & Vehicle Classes:**
  - *Vulnerable Road Users & Micromobility:* Pedestrian (Adult), Cyclist (Bicycle), LEV / E-Bike ($\le 50\text{ kg}$), Motorcycle
  - *Three-Wheelers:* Light E-Trike, Tricycle / Utility E-Trike
  - *Four-Wheelers & Heavy Transit:* Passenger Sedan, SUV / Pickup / AUV, PUJ / Modern Jeepney, City Bus, Loaded 10-Wheeler Truck (with toggleable $+14,805\text{ kg}$ freight cargo)
- **Continuous Multi-Box Collision Solver (SAT):**
  - Uses part-level bounding boxes and continuous Separating-Axis Theorem (SAT) math to calculate the exact time and contact point of impact—or confirm a true **`NO COLLISION`** outcome when vehicles brake in time, travel in separated lanes, or clear an intersection.
- **Forgiving Street Infrastructure:**
  - **2-Way / 1-Way** road configurations with upright regulatory speed-limit signs ($10\text{–}100\text{ km/h}$).
  - **Dry ($\mu = 0.75$) vs. Wet ($\mu = 0.45$)** asphalt friction modeling.
  - **3-Tier Sidewalk & Bike/LEV Protection:** `None`, `Raised` / `Painted`, and `Protected · strong bollards` (modeled as physical barriers with realistic gaps at crossings and junctions).
  - **Marked Crosswalk** toggle and a dynamic **Crossing Distance** slider ($0\text{–}35\text{ m}$) for T-Bone scenarios.
- **5 Collision & Encroachment Scenarios:**
  1. Head-On Collision ($180^\circ$)
  2. Rear-End Collision ($0^\circ$)
  3. T-Bone / Side-Impact ($90^\circ$)
  4. Sideswipe / Lane Encroachment
  5. Bike Lane / Sidewalk Encroachment
- **Interactive Physics & Policy Telemetry:**
  - **Impact Severity Gauge:** Dissipated crash energy ($\text{kJ}$) and closing speed ($\text{km/h}$).
  - **Real-World Impact Translator:** Converts crash energy into equivalent free-fall building storeys, bowling balls dropped from $10\text{ m}$, and TNT equivalent.
  - **Pre-Impact Kinetic Energy & Momentum Tug-of-War:** Compares $KE = \frac{1}{2}mv^2$, velocity shock ($\Delta v$), burden split, and estimated peak G-forces.
  - **1:1 True-Scale Stopping Distance Carpets:** Visualizes perception-reaction ($1.5\text{ s}$) and braking distance live from Party A's front bumper.
  - **Vulnerable User Fatality Risk:** Based on the Rosén & Sander (2009) logistic fatality curve.
  - **SafeTravelPH Energy Equivalence:** Calculates the maximum speed a heavier vehicle can travel to match the kinetic energy of an $80\text{ kg}$ cyclist at $30\text{ km/h}$ ($2.78\text{ kJ}$) or in a $20\text{ km/h}$ bike lane ($1.23\text{ kJ}$).
- **6 Quick PH Case Studies & 4 Road Safety Engineer Missions:**
  - Preloaded scenarios including SUV vs. Light E-Trike, Bike vs. LEV Equivalence, Loaded Modern Jeepney vs. Pedestrian, 10-Wheeler Truck vs. Sedan, Cyclist vs. Pedestrian, and Car vs. Pedestrian.
  - Four interactive challenges that ask learners to tune speeds and road conditions to meet Safe System thresholds.
- **Desktop & Mobile Editions:**
  - **Desktop / Responsive (`index.html` / `ph_road_safety_3d_simulator.html`):** Full Three.js r128 WebGL scene with `OrbitControls`, hideable sidebars, bottom-sheet drawers on smaller screens, and `H` shortcut for **Full 3D** mode.
  - **Lightweight Mobile (`safetravelph_crash_studio_mobile.html`):** Zero-dependency self-contained 2D `<canvas>` 3D projection engine with pure JS vector math, touch orbit, and pinch-to-zoom.

---

## The Science Behind the Simulator

Kinetic energy scales linearly with mass ($m$) and **quadratically with speed ($v$)**:

$$KE = \frac{1}{2}mv^2$$

Stopping distance combines perception-reaction time ($t_r = 1.5\text{ s}$) and tire-road friction ($\mu$):

$$d = v t_r + \frac{v^2}{2 \mu g}$$

Velocity shock ($\Delta v$) follows conservation of momentum—meaning in a mismatch collision, the lighter road user absorbs the overwhelming majority of the impact impulse.

---

## Getting Started (Local Use)

No build tools, Node.js, or package installation required.

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/safetravelph-developer/safetravelph-crash-studio.git
   ```
2. **Open the HTML file** directly in any modern browser (Chrome, Edge, Firefox, Safari):
   - Desktop / Responsive version: `ph_road_safety_3d_simulator.html`
   - Standalone Mobile version: `safetravelph_crash_studio_mobile.html`
3. **Interact:**
   - Drag to orbit, scroll or pinch to zoom.
   - Use **Road & Vehicle Setup** to pick road users, speeds, passenger loads, surface wetness, and street protection.
   - Press **Run Simulation** to test the outcome and inspect the **Crash Lab**, **Safety & Risk**, and **Challenges** tabs.
   - Press **`H`** (on desktop) to toggle **Full 3D** unobstructed view.

---

## Contributing

**SafeTravelPH Crash Studio is open source**, and we welcome contributions from **everyone**—especially:

- **Educators** (elementary, high school, and university) creating physics lesson plans, worksheets, or classroom missions.
- **Urban & Transport Planners, Engineers, and Government Teams** (LGUs, DOTr, DPWH, DILG) refining road cross-sections, local vehicle specs, or speed-limit presets.
- **Developers & Designers** improving 3D vehicle models, accessibility, performance, or mobile UX.

### How to Contribute

1. Fork this repository.
2. Create a feature branch (`git checkout -b feature/your-improvement`).
3. Commit your changes (`git commit -m "Add description of your change"`).
4. Push to your fork and open a **Pull Request**.
5. For bug reports, vehicle data corrections, or feature ideas, please open an **Issue**.

---

## Policy Frameworks & Research References

1. **SafeTravelPH (Nov 29, 2025).** *DOTr-LTO Impounding Confusion: Why the Philippines Needs Smart, Data-Driven Rules for E-Trikes and E-Bikes.* [safetravelph.org](https://www.safetravelph.org/post/dotr-lto-impounding-confusion-why-philippines-needs-smart-data-driven-rule-for-e-trikes-e-bikes)
2. **Republic Act No. 4136** — *Land Transportation and Traffic Code* ([lto.gov.ph](https://lto.gov.ph/)).
3. **DOTr–DPWH–DILG Joint Memorandum Circular No. 2018-001** — *Guidelines and Standards for the Classifications of Roads and Setting of Speed Limits Under RA 4136* ([dotr.gov.ph](https://dotr.gov.ph/)).
4. **Republic Act No. 11697 (EVIDA)** — *Electric Vehicle Industry Development Act & Light Electric Vehicle ($\le 50\text{ kg}$) Exemptions* ([doe.gov.ph](https://doe.gov.ph/)).
5. **Rosén, E., & Sander, U. (2009).** Pedestrian fatality risk as a function of car impact speed. *Accident Analysis & Prevention*, 41(3), 536–542. https://doi.org/10.1016/j.aap.2009.02.002
6. **Kim, E., Muennig, P., & Rosen, Z. (2017).** Vision Zero: A toolkit for road safety in the modern era. *Injury Epidemiology*, 4. https://doi.org/10.1186/s40621-016-0098-z
7. **Schepers, J. P., et al. (2014).** The safety of electrically assisted bicycles compared to classic bicycles. *Accident Analysis & Prevention*, 73, 174–180. https://doi.org/10.1016/j.aap.2014.09.010
8. **Zhou, N., et al. (2024).** Analysis of road traffic accidents and casualties associated with electric bikes and bicycles in Guangzhou, China. *Heliyon*, 10, e29961. https://doi.org/10.1016/j.heliyon.2024.e29961
9. **Wu, Z., Zeng, X., & Wang, L. (2020).** A New Traffic Conflict Measure for Electric Bicycles at Intersections. *Promet - Traffic&Transportation*, 32(3), 309–320. https://doi.org/10.7307/ptt.v32i3.3222

---

## Attribution & Notice

Copyright &copy; 2025–2026 **SafeTravelPH Mobility Innovations Organization, Inc.**  
UP National College of Public Administration and Governance (NCPAG), R.P. Guzman St., University of the Philippines Diliman, Quezon City 1101  
Website: [https://www.safetravelph.org/](https://www.safetravelph.org/)

Educational and non-commercial public road safety use is permitted with proper attribution to **SafeTravelPH Mobility Innovations Organization, Inc.**
