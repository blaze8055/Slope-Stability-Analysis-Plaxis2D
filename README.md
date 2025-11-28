# Slope-Stability-Analysis-Plaxis2D

This project demonstrates a finite element–based **slope stability analysis** carried out in **Plaxis 2D**.  
The objective is to study how soil parameters and groundwater conditions affect the **factor of safety (FoS)** and failure mechanism.

---

## 🎯 Objectives

- Model a soil slope in Plaxis 2D using the **Mohr–Coulomb** model  
- Evaluate FoS using the **strength reduction method (SRM)**  
- Compare behaviour under different groundwater conditions  
- Interpret deformations and potential failure surfaces  

---

## 🧱 Problem Description

- Slope height: ~6 m  
- Slope inclination: 1V : 2H (example)  
- Soil type: **Black Cotton Soil / cohesive soil**  
- Analysis type: Plane strain, drained/undrained (as per assumption)

> 📌 In your local files, you can store exact values you used in this study.

---

## 🔧 Software & Methods

- **Software:** Plaxis 2D  
- **Model:** Mohr–Coulomb  
- **Method:** Strength Reduction Method (c–φ reduction)  
- **Outputs studied:**
  - Total displacement
  - Shear strain
  - FoS
  - Failure surface

---

## 🧰 Typical Workflow

1. Define soil material (γ, c, φ, E, ν).  
2. Draw slope geometry and boundaries.  
3. Create mesh (refine near slope face and toe).  
4. Apply initial conditions (K₀ procedure).  
5. Run SRM analysis to compute FoS.  
6. Export:
   - Mesh view → `images/mesh.png`  
   - Deformation plot → `images/deformation.png`  
   - Failure surface → `images/failure_surface.png`  

---

## 📊 Sample Interpretation (Illustrative)

- FoS > 1.3 → Slope considered stable under assumed parameters.  
- Increased groundwater levels reduce FoS and increase displacements.  
- Reinforcement (e.g., geogrid) can improve stability and reduce deformation.

---

## 📂 Suggested Folder Structure

```text
.
├── README.md
├── input-data/
│   └── soil-properties.xlsx
├── methodology/
│   └── modelling-steps.md
├── results/
│   ├── fos-summary.txt
│   └── notes.md
└── images/
    ├── mesh.png
    ├── deformation.png
    └── failure_surface.png
