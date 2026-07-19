Design-Based-On-Body-Circular-Patch-Antenna-for-Breast-Cancer-Detection
----------------------------------------------------------------------

This project presents the design and simulation of an **on-body circular microstrip patch antenna** for breast cancer detection using microwave sensing technology.

The proposed system uses a wearable circular patch antenna placed close to a breast tissue model. Since cancerous tissues have different electromagnetic properties compared to normal tissues, the presence of a tumor causes measurable changes in antenna parameters such as **reflection coefficient (S11)**, resonant frequency, efficiency, and electromagnetic field distribution.




## Project Objective

The main objectives of this project are:

- Design a compact circular microstrip patch antenna for biomedical applications.
- Develop realistic breast phantom models for simulation.
- Detect tumor presence by analyzing microwave signal variations.
- Study antenna performance parameters when placed on human tissue.
- Evaluate safety using Specific Absorption Rate (SAR).

---

## Working Principle

Microwave breast cancer detection is based on the difference in dielectric properties between healthy and cancerous tissues.

### Detection Process


Microwave Signal Generation
|
↓
Circular Patch Antenna
|
↓
Breast Phantom Model
|
↓
Tumor Interaction
|
↓
Change in S11 Parameter
|
↓
Tumor Detection


A tumor produces a different electromagnetic response because malignant tissue generally has higher water content and different permittivity compared with normal breast tissue.

---

# System Architecture


+-----------------------+
| CST Simulation Setup |
+-----------------------+
|
↓
+-----------------------+
| Circular Patch Antenna|
+-----------------------+
|
↓
+-----------------------+
| Breast Phantom Model |
| |
| - Skin Layer |
| - Fat Tissue |
| - Tumor Inclusion |
+-----------------------+
|
↓
+-----------------------+
| Parameter Analysis |
| |
| - S11 |
| - Gain |
| - Efficiency |
| - SAR |
+-----------------------+


---

# Antenna Design

## Antenna Type

- Circular Microstrip Patch Antenna
- On-body wearable antenna

## Materials

| Component | Material |
|-----------|----------|
| Patch | Copper |
| Ground Plane | Copper |
| Substrate | Flexible FR-4 |

Copper is used because of its high electrical conductivity, while FR-4 provides a low-cost and easily available substrate material. :contentReference[oaicite:2]{index=2}

---

# Operating Frequency

The antenna is designed around the ISM frequency region.

| Parameter | Value |
|-----------|-------|
| Frequency Band | ISM Band |
| Target Frequency | ~2.45 GHz |
| Simulation Tool | CST Studio Suite |

The original study designed the antenna in CST and evaluated it with two breast phantom models. :contentReference[oaicite:3]{index=3}

---

# Breast Phantom Model

The breast phantom represents human breast tissue using different dielectric layers.

## Layers

Skin
Fat Tissue
Tumor

Two phantom configurations are simulated:

1. Healthy breast model
2. Breast model containing tumor

The antenna response is compared between both cases.

---

# Simulation Environment

## Software Requirements

- CST Studio Suite

## Simulation Steps

1. Create circular patch antenna geometry.
2. Assign material properties.
3. Design breast phantom model.
4. Insert tumor model.
5. Place antenna on phantom surface.
6. Perform electromagnetic simulation.
7. Analyze S-parameters and SAR.

---

# Performance Parameters

## 1. Reflection Coefficient (S11)

S11 represents how much signal is reflected back from the antenna.

A tumor changes the electromagnetic loading of the antenna, producing variations in:

- Resonant frequency
- Return loss

---

## 2. Radiation Characteristics

The antenna is evaluated using:

- Gain
- Directivity
- Radiation efficiency
- Far-field pattern

---

## 3. Specific Absorption Rate (SAR)

SAR measures electromagnetic energy absorbed by biological tissue.

A lower SAR value indicates safer operation for biomedical applications.

---

# Expected Results

The presence of a tumor should create measurable differences between healthy and tumor cases.

Example observations:

| Parameter | Healthy Tissue | Tumor Tissue |
|-----------|---------------|--------------|
| Resonant Frequency | Reference value | Shifted frequency |
| S11 | Normal response | Changed response |
| Electric Field | Normal distribution | Disturbed distribution |

The referenced study reported that tumors were detectable in both simulated breast phantom models by observing changes in antenna parameters. :contentReference[oaicite:4]{index=4}

---

# Advantages

- Non-ionizing microwave technology
- Low-cost implementation
- Compact wearable design
- Potential for portable screening devices
- Safer alternative research direction compared with ionizing radiation methods

---

# Limitations

- Simulation-based validation only
- Requires experimental testing with fabricated antennas
- Small tumors may produce weak signal variations
- Human tissue properties vary between individuals

---

# Future Improvements

Possible improvements include:

- Ultra-wideband antenna design
- Antenna array implementation
- Metamaterial-based enhancement
- Flexible textile antennas
- Machine learning based tumor classification
- Real-time microwave imaging

---


# Technologies Used



| Technology | Purpose |
|------------|---------|
| CST Studio Suite | Electromagnetic simulation |
| Microstrip Antenna Design | Microwave sensing |
| Breast Phantom Modeling | Tissue simulation |
| SAR Analysis | Safety evaluation |

---


# Disclaimer
This project is intended for academic and research purposes. It is not a clinically approved medical diagnostic system.



Project References; 
-------------------



Academic/ Capstone Project outcome for paid acess Article; https://ieeexplore.ieee.org/document/8928707 


And for Academic/ Capstone Project outcome free access article; https://www.researchgate.net/publication/338199295_On-Body_Circular_Patch_Antenna_for_Breast_Cancer_Detection
