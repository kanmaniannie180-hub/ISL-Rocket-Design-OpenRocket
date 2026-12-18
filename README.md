<p align="center">
  <img src="assets/readme/banner.png" alt="Model rocket design and flight simulation banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Aerospace-Engineering-blue" alt="Aerospace">
  <img src="https://img.shields.io/badge/OpenRocket-Simulation-orange" alt="OpenRocket">
  <img src="https://img.shields.io/badge/Rocketry-Flight%20Analysis-red" alt="Rocketry">
  <img src="https://img.shields.io/badge/Java-17%2B-007396?logo=openjdk&logoColor=white" alt="Java 17+">
  <img src="https://img.shields.io/badge/Project-Completed-success" alt="Completed">
</p>

<h3 align="center">🚀 A single-stage model rocket designed, simulated and optimised in OpenRocket – reaching 1587 m and Mach ~1.7 with stable flight and safe recovery.</h3>

---

## 📌 Table of contents

- [🏆 Highlights](#-highlights)
- [📖 Overview](#-overview)
- [🎯 Objectives](#-objectives)
- [🏗️ Rocket configuration](#️-rocket-configuration)
- [🛰️ Stability analysis](#️-stability-analysis)
- [🔄 Design & simulation workflow](#-design--simulation-workflow)
- [🔥 Motor configuration analysis](#-motor-configuration-analysis)
- [📊 Flight simulation results](#-flight-simulation-results)
- [🪂 Recovery system](#-recovery-system)
- [⚙️ Getting started](#️-getting-started)
- [🎓 Skills demonstrated](#-skills-demonstrated)
- [🔮 Future enhancements](#-future-enhancements)
- [👩‍💻 Author](#-author)

---

## 🏆 Highlights

| | | |
|:---:|:---:|:---:|
| 🏔️ **1,587 m**<br><sub>peak apogee</sub> | ⚡ **598 m/s**<br><sub>peak velocity · Mach ~1.7</sub> | 📈 **592 m/s²**<br><sub>peak acceleration</sub> |
| 🔥 **3 motors**<br><sub>H128W-6 · H170-10A · J350W-14A</sub> | 🛰️ **100% stable**<br><sub>positive margin in every run</sub> | 🪂 **100% recovered**<br><sub>successful deployment in every run</sub> |

---

## 📖 Overview

Rocket design is a balance of aerodynamics, stability, propulsion and recovery – small changes can transform altitude, speed and mission success.

This project delivers the complete design and simulation of a **single-stage model rocket** in **OpenRocket**, the open-source rocket simulator used across education and aerospace research. Multiple simulation scenarios compare three motor configurations to find the best set-up for **high-altitude, stable flight**, measuring:

| 🚀 Apogee | ⚡ Velocity | 📈 Acceleration | 🛰️ Stability | 🪂 Recovery | ⏱️ Flight time |
|:---:|:---:|:---:|:---:|:---:|:---:|

---

## 🎯 Objectives

| Area | Goals |
|---|---|
| 🚀 **Rocket design** | Stable single-stage design · aerodynamically efficient airframe · geometry optimised for altitude |
| 📊 **Performance** | Simulate altitude, velocity and acceleration · compare motor configurations |
| 🛰️ **Stability** | Locate CG and CP · verify the stability margin throughout flight |
| 🪂 **Recovery** | Validate parachute deployment · check landing velocity · ensure safe recovery |
| 🎓 **Learning** | Hands-on aerospace design, simulation and analysis |

---

## 🏗️ Rocket configuration

<p align="center">
  <img src="assets/readme/rocket_anatomy.png" alt="Labelled schematic of the rocket showing nose cone, recovery bay, CG, CP, motor mount and fins" width="95%">
</p>

```mermaid
flowchart LR
    R(("🚀 Rocket"))
    R --> N["🔺 Ogive nose cone<br/>low drag · smooth airflow"]
    R --> B["🧱 Body tube<br/>lightweight structural core"]
    R --> F["🛩️ 3-fin system<br/>directional stability"]
    R --> M["🔥 Motor mount<br/>fits all 3 test motors"]
    R --> C["🪂 Recovery system<br/>parachute · shock cord · bay"]

    style R fill:#e63946,stroke:#7a1c24,color:#fff
    style N fill:#eef6ff,stroke:#257de0
    style B fill:#eef6ff,stroke:#257de0
    style F fill:#eef6ff,stroke:#257de0
    style M fill:#fff4ec,stroke:#f47230
    style C fill:#ecfbf5,stroke:#00b894
```

| Subsystem | Design | Purpose |
|---|---|---|
| 🔺 Nose cone | Ogive profile | Reduces drag, improves airflow, raises altitude |
| 🧱 Body tube | Lightweight airframe | Houses recovery system, internals and motor |
| 🛩️ Fins | Three-fin stabilisation | Keeps the rocket on course and prevents tumbling |
| 🔥 Motor mount | Multi-motor fit | Accepts every motor tested |
| 🪂 Recovery | Parachute + shock cord + recovery bay | Safe, reusable recovery |

---

## 🛰️ Stability analysis

A rocket is stable when its **Centre of Gravity (CG)** sits ahead of its **Centre of Pressure (CP)** – aerodynamic forces then turn the nose back into the airflow.

```mermaid
flowchart LR
    CG["⚖️ Centre of Gravity<br/>balance point"] -->|"must sit ahead of"| CP["🌬️ Centre of Pressure<br/>where aerodynamic forces act"]
    CP --> S["✅ Positive stability margin"]
    S --> R1["🎯 Stable flight path"]
    S --> R2["〰️ Reduced oscillation"]
    S --> R3["🚀 Safe launch"]
```

**Result across every simulation:** ✅ positive stability margin · ✅ stable flight path · ✅ reduced oscillation · ✅ safe launch characteristics

---

## 🔄 Design & simulation workflow

```mermaid
flowchart TB
    A["📐 Design airframe<br/>nose · body · fins"] --> B["⚖️ Check CG / CP<br/>stability margin"]
    B -->|"margin too low"| A
    B -->|"stable ✅"| C["🔥 Select motor<br/>H128W · H170 · J350W"]
    C --> D["▶️ Run OpenRocket<br/>flight simulation"]
    D --> E["📊 Analyse<br/>apogee · velocity · acceleration"]
    E --> F["🪂 Validate recovery<br/>deployment · descent · landing"]
    F --> G{"Best<br/>configuration?"}
    G -->|"compare next motor"| C
    G -->|"yes"| H["🏆 J350W-14A<br/>1587 m apogee"]

    classDef design fill:#eef6ff,stroke:#257de0,color:#191919
    classDef sim fill:#fff4ec,stroke:#f47230,color:#191919
    classDef win fill:#ecfbf5,stroke:#00b894,color:#191919
    class A,B design
    class C,D,E,F,G sim
    class H win
```

### 🛫 Flight profile

```mermaid
flowchart LR
    L["🔥 Launch<br/>rail departure"] --> BO["⚡ Motor burnout<br/>peak velocity"]
    BO --> CO["🌌 Coast<br/>climb on momentum"]
    CO --> AP["🏔️ Apogee<br/>up to 1587 m"]
    AP --> DP["🪂 Ejection<br/>parachute deploys"]
    DP --> DE["⬇️ Controlled descent"]
    DE --> LD["✅ Safe landing<br/>reusable"]
```

---

## 🔥 Motor configuration analysis

Three motors were simulated, from a moderate H-class to a high-impulse J-class.

<table>
<tr>
<td width="33%" valign="top">

### 🟢 H128W-6
| Metric | Value |
|---|---|
| 🏔️ Apogee | 733–761 m |
| ⚡ Max velocity | 256 m/s |
| 📈 Max accel. | 326–328 m/s² |
| ⏱️ Flight time | 134–140 s |

✨ Smooth, stable ascent – ideal for educational launches.

</td>
<td width="33%" valign="top">

### 🟡 H170-10A
| Metric | Value |
|---|---|
| 🏔️ Apogee | 1011 m |
| ⚡ Max velocity | 282 m/s |
| 📈 Max accel. | 424 m/s² |
| ⏱️ Flight time | 142 s |

✨ Higher thrust and better ascent efficiency – passes the 1 km mark.

</td>
<td width="33%" valign="top">

### 🔴 J350W-14A 🏆
| Metric | Value |
|---|---|
| 🏔️ Apogee | 1523–1587 m |
| ⚡ Max velocity | 592–598 m/s |
| 📈 Max accel. | 364–592 m/s² |
| ⏱️ Flight time | 113–185 s |

✨ Highest altitude and supersonic speed – best overall performance.

</td>
</tr>
</table>

---

## 📊 Flight simulation results

<p align="center">
  <img src="assets/readme/motor_comparison.png" alt="Bar charts comparing apogee, velocity, acceleration and flight time across the three motors" width="100%">
</p>

| Parameter | H128W-6 | H170-10A | J350W-14A 🏆 |
|---|:---:|:---:|:---:|
| 🏔️ Apogee | 761 m | 1011 m | **1587 m** |
| ⚡ Max velocity | 256 m/s | 282 m/s | **598 m/s** |
| 📈 Max acceleration | 328 m/s² | 424 m/s² | **592 m/s²** |
| ⏱️ Flight time | 140 s | 142 s | **185 s** |

<sub>Best simulated run per motor.</sub>

| | Result | Why it matters |
|:---:|---|---|
| 🏔️ | **1,587 m apogee** with J350W-14A | Higher thrust gives greater vertical acceleration and lower gravity losses |
| ⚡ | **598 m/s ≈ Mach 1.7** | Supersonic flight while staying aerodynamically stable |
| 📈 | **592 m/s² peak acceleration** | Fast rail departure and a strong climb |
| ⏱️ | **185 s** longest flight | Combines high apogee with a controlled parachute descent |

### 🎯 Major findings

- ✅ Higher motor thrust **significantly increases altitude** – apogee doubles from H128W-6 to J350W-14A.
- ✅ **Stability was maintained** across every simulation.
- ✅ **Recovery performance was reliable** in every run.
- ✅ **J350W-14A** delivered the best overall performance.
- ✅ The design reached **supersonic speed** while staying stable.
- ✅ OpenRocket **validated the design before any physical build**, saving time and cost.

---

## 🪂 Recovery system

| Check | Result |
|---|---|
| 🪂 Parachute deployment | ✅ Successful in every run |
| ⬇️ Descent profile | ✅ Stable |
| 🛬 Landing | ✅ Controlled, within safe operating limits |

**Benefits:** 🛡️ minimal structural damage · ♻️ reusable airframe · 👷 safer recovery operations

---

## ⚙️ Getting started

**🧰 Prerequisites**

| Software | Version |
|---|---|
| ☕ Java | 17 or higher |
| 🚀 OpenRocket | Latest – [openrocket.info](https://openrocket.info/) |

**▶️ Run the simulation**

1. 📥 Install Java 17+ and OpenRocket.
2. 📂 Open the provided `.ork` rocket design file.
3. 🧭 Go to the **Flight simulations** tab.
4. 🔥 Pick a motor configuration (H128W-6, H170-10A or J350W-14A).
5. ▶️ Run the simulation.
6. 📊 Explore the trajectory, stability, velocity, acceleration and recovery plots.

---

## 🎓 Skills demonstrated

| | |
|---|---|
| 🛩️ Aerospace engineering concepts | 🛰️ Rocket stability analysis |
| 💻 Flight simulation techniques | 🌬️ Aerodynamic design principles |
| 🔥 Propulsion system evaluation | ⚙️ Engineering optimisation methods |

---

## 🔮 Future enhancements

| | Area | Next steps |
|:---:|---|---|
| 🚀 | **Advanced designs** | Multi-stage rockets · payload integration · modular architecture |
| 🌬️ | **Aerodynamics** | CFD validation · drag reduction · fin geometry optimisation |
| 🪂 | **Recovery** | Dual-deployment parachutes · autonomous recovery |
| 📡 | **Electronics** | Flight computer · altimeter · GPS tracking · live telemetry |
| 🧪 | **Experimental validation** | Build a physical prototype · flight test · compare real data with simulation |

---

## 👩‍💻 Author

**Annie Darling Kanmani A**
🎓 Department of Artificial Intelligence and Data Science
🏛️ SRM Madurai College for Engineering and Technology

---

## 📜 License

Intended for 🎓 academic research, 📚 educational purposes, 🛩️ aerospace learning and ⚙️ engineering demonstrations.

---

<p align="center">
  <b>🚀 Design → 🛰️ Simulate → 📊 Analyse → 🌍 Innovate</b><br><br>
  ⭐ If you enjoyed this project, consider giving it a star!
</p>
