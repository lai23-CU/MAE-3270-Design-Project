## 5.1 The Baseline Design

The baseline torque wrench design was evaluated using analytical calculations and finite element analysis (FEA) to determine whether it satisfies the specified deflection, static strength, fracture, and fatigue requirements.

![Baseline CAD Design](baselinecad.png)
![Baseline CAD Design](zoomedbaselinecad.png)

*Figure 1. Original CAD model of the baseline torque wrench.*

### 5.1.1 Results

#### Hand Calculations

The baseline M42 steel torque wrench was analyzed using MATLAB and the analytical equations from HW 11, 12, and 13. The wrench handle was modeled as a cantilever beam subjected to a lateral force of 37.5 lbf, corresponding to the rated torque of 600 in-lbf.

**Baseline Design Parameters**

| Parameter | Value |
| --- | ---: |
| Material | M42 Steel |
| Rated torque | 600 in-lbf |
| Length, L | 16 in |
| Width, h | 0.45 in |
| Thickness, b | 0.50 in |
| Young's modulus | 32 Msi |
| Ultimate tensile strength | 370 ksi |
| Fracture toughness | 15 ksi√in |
| Fatigue strength | 150 ksi |
| Assumed crack depth | 0.04 in |

**Hand Calculation Results**

| Parameter | Analytical Result | Requirement | Status |
| --- | ---: | ---: | --- |
| Maximum normal stress | 35.56 ksi | N/A | N/A |
| Load point deflection | 0.421 in | ≥ 1 in | Fail |
| Strength safety factor | 10.41 | ≥ 2 | Pass |
| Crack growth safety factor | 1.06 | ≥ 2 | Fail |
| Fatigue safety factor | 4.22 | ≥ 1.5 | Pass |

The analytical results match the baseline calculations provided. Although the baseline design satisfies the static strength and fatigue requirements, it does not satisfy the minimum deflection or crack growth safety factor requirements.

#### FEM Analysis

*To be completed following ANSYS analysis.*

| Parameter | Hand Calculation | FEM Result |
| --- | ---: | ---: |
| Maximum normal stress (ksi) | 35.56 | TBD |
| Load point deflection (in) | 0.421 | TBD |

### 5.1.2 Questions

**1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?**

*To be completed.*

**2. How do the FEM and hand-calculated displacements compare? If they differ, why?**

*To be completed.*
