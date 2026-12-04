## 5.1 The Baseline Design

The baseline torque wrench design was evaluated using analytical calculations and finite element analysis (FEA) to determine whether it satisfies the specified deflection, static strength, fracture, and fatigue requirements.

![Baseline CAD Design](baselinecad.png)
![Baseline CAD Design](zommedbaslinecad.png)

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

The analytical results match the baseline calculations provided. Although the baseline design meets the static strength and fatigue requirements, it does not meet the minimum deflection or crack-growth safety factor requirements.

#### FEM Analysis

A static structural analysis was performed in ANSYS Mechanical using the baseline CAD geometry and M42 steel material properties. A fixed support was applied at the wrench head, and a lateral force of 37.5 lbf was applied at the free end of the handle to simulate the rated torque.

The normal stress in the Z-direction, total deformation, and X-direction deformation were evaluated.

**Mesh Generation**

![Baseline Mesh](baseline%20mesh.png)

*Figure 2. Finite element mesh of the baseline torque wrench.*

A mesh refinement study was conducted to evaluate the sensitivity of the FEM results to element size. Four mesh configurations were analyzed, beginning with the default mesh and progressively decreasing the element size.

**Mesh Refinement Results**

| Element Size (in) | Maximum Normal Stress (ksi) | Minimum Normal Stress (ksi) | Maximum Total Deformation (in) | Maximum X-Directional Deformation (in) |
| --- | ---: | ---: | ---: | ---: |
| Default | 42.941 | -47.523 | 0.43884 | 0.43874 |
| 0.20 | 60.529 | -60.893 | 0.44345 | N/A |
| 0.10 | 54.902 | -58.537 | 0.44603 | 0.44594 |
| 0.05 | 76.172 | -81.200 | 0.44810 | 0.44800 |

The maximum total deformation increased slightly with each mesh refinement, with a difference of approximately 0.46% between the final two mesh configurations. This indicates that the displacement results are approaching convergence.

However, the maximum normal stress did not converge consistently. This may be attributed to localized stress concentrations or stress singularities near the fixed support and sharp geometric transitions.

**Normal Stress**

![Baseline Normal Stress](baseline%20stress.png)

*Figure 3. Z-direction normal stress distribution for the finest mesh.*

The maximum tensile normal stress was 76.172 ksi, while the maximum compressive normal stress was -81.200 ksi. The largest stresses occurred near the fixed end of the wrench, where the bending moment is greatest.

**Total Deformation**

![Baseline Total Deformation](baseline%20total%20deformation.png)

*Figure 4. Total deformation distribution for the finest mesh.*

The maximum total deformation was 0.44810 in and occurred at the free end of the wrench handle. The deformation decreased toward the fixed support, where the displacement was zero.

**Directional Deformation**

![Baseline Directional Deformation](baseline%20directional%20deformation.png)

*Figure 5. X-direction deformation distribution for the finest mesh.*

The maximum directional deformation in the X-direction was 0.44800 in. Its similarity to the total deformation indicates that the displacement occurred primarily in the X-direction.

**Comparison of Analytical and FEM Results**

| Parameter | Hand Calculation | FEM Result | Percent Difference |
| --- | ---: | ---: | ---: |
| Maximum tensile normal stress (ksi) | 35.56 | 76.172 | 114.21% |
| Maximum absolute normal stress (ksi) | 35.56 | 81.200 | 128.35% |
| Load point deflection (in) | 0.421 | 0.44800 | 6.41% |

The FEM results from the finest mesh were used for comparison. The maximum X-direction deformation was used to approximate the load-point deflection. The peak FEM stress values are reported for comparison but should be interpreted cautiously because stress convergence was not achieved.

Both the analytical and FEM displacement results indicate that the baseline design does not satisfy the minimum deflection requirement of 1 in.

**Supplementary Files**

- [Complete ANSYS Mesh Refinement Results](ansys.pdf)
- [Baseline ANSYS Workbench Archive](MAE3270FINALHW.wbpz)

### 5.1.2 Questions

**1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?**

The hand-calculated maximum normal stress was 35.56 ksi, while the FEM analysis produced a maximum tensile normal stress of 76.172 ksi and a maximum compressive normal stress of -81.200 ksi.

The difference may be due to assumptions in the analytical model, which treats the wrench handle as an ideal cantilever beam with a uniform rectangular cross-section. The FEM model accounts for the actual geometry, geometric transitions, and localized stresses near the fixed support.

Additionally, the maximum FEM stress varied significantly with mesh refinement, suggesting a localized stress concentration or stress singularity. Therefore, the peak FEM stress should not be interpreted as fully converged.

**2. How do the FEM and hand-calculated displacements compare? If they differ, why?**

The hand-calculated load-point deflection was 0.421 in, while the FEM analysis produced a maximum X-direction deformation of 0.44800 in, a difference of approximately 6.41%.

The relatively small difference indicates reasonable agreement between the analytical and FEM models. The discrepancy may be attributed to differences between the idealized beam geometry and the actual three-dimensional geometry, as well as the assumptions made in the analytical beam equations.

The displacement results also became increasingly consistent with mesh refinement, indicating that the FEM displacement was approaching convergence.

### Baseline Design Summary

The baseline torque wrench satisfies the analytical static strength and fatigue requirements but fails to satisfy the minimum deflection and crack growth safety factor requirements. The FEM analysis also confirms that the deflection is below the required minimum.

Therefore, modifications to the baseline geometry and/or material are necessary to increase flexibility and improve resistance to crack growth while maintaining sufficient static strength and fatigue resistance.


## 5.2 Your Design

The baseline design was modified to improve torque wrench sensitivity and crack-growth resistance while maintaining sufficient static strength and fatigue resistance. MATLAB was used to iterate the handle dimensions, and Granta EduPack Level 3 was used to evaluate alternative materials.

### 5.2.1 Results

#### CAD Model

*To be completed following CAD modeling.*

**Redesigned Geometry**

| Parameter | Baseline Design | Redesigned Wrench |
| --- | ---: | ---: |
| Length, L (in) | 16.00 | 16.00 |
| Width, h (in) | 0.45 | 0.20 |
| Thickness, b (in) | 0.50 | 2.25 |
| Rated torque (in-lbf) | 600 | 600 |
| Assumed crack depth (in) | 0.04 | 0.04 |

The wrench handle width was reduced to increase flexibility, while the thickness was increased to maintain sufficient resistance to bending stress. This combination allows the wrench to achieve the required deflection while improving its mechanical safety factors.

#### Material Selection

AISI 4340 low-alloy steel, oil-quenched and tempered at 540°C, was selected as an alternative to M42 steel. Material properties were obtained from Granta EduPack 2026 R1, Level 3.

The selected material offers improved fracture toughness, lower material cost, and acceptable resistance to fresh water corrosion.

**Mechanical Properties**

| Property | Baseline M42 Steel | AISI 4340 Steel |
| --- | ---: | ---: |
| Young's modulus (Msi) | 32.0 | 30.8 |
| Poisson's ratio | 0.29 | 0.29 |
| Yield strength (ksi) | N/A | 164 |
| Ultimate tensile strength (ksi) | 370 | 174 |
| Fracture toughness (ksi√in) | 15 | 45.95 |
| Fatigue strength at 10^5 cycles (ksi) | 150 | 93 |
| Density (lb/in³) | 0.290 | 0.2835 |
| Material price ($/lb) | 6.00 | 0.7595 |

Representative values were selected from the material property ranges provided by Granta EduPack. The fatigue strength was evaluated at 10^5 cycles under fully reversed loading (R = -1).

The reported fracture toughness ranges from 33.7 to 58.2 ksi√in. We evaluated both the representative and lower-bound values to account for variability in material properties.

#### Analytical Design Iterations

Several handle dimension combinations were evaluated in MATLAB to meet the deflection, static strength, fracture, and fatigue requirements.

| Design | Width (in) | Thickness (in) | Deflection (in) | Fracture Safety Factor | Fatigue Safety Factor |
| --- | ---: | ---: | ---: | ---: | ---: |
| Baseline (M42 Steel) | 0.45 | 0.50 | 0.421 | 1.06 | 4.22 |
| Iteration 1 (AISI 4340) | 0.33 | 0.50 | 1.110 | 1.75 | 1.41 |
| Iteration 2 (AISI 4340) | 0.25 | 1.10 | 1.161 | 2.21 | 1.78 |
| Final Design (AISI 4340) | 0.20 | 2.25 | 1.108 | 2.89 | 2.33 |

The first iteration met the deflection requirement but not the fracture and fatigue requirements. Subsequent iterations adjusted the cross-sectional dimensions to reduce bending stress while maintaining sufficient flexibility.

The final design satisfies all analytical mechanical requirements, including the fracture safety factor requirement when evaluated using the lower-bound fracture toughness.

**Final Analytical Results**

| Parameter | Analytical Result | Requirement | Status |
| --- | ---: | ---: | --- |
| Maximum normal stress | 40.00 ksi | N/A | N/A |
| Load point deflection | 1.108 in | ≥ 1 in | Pass |
| Yield safety factor | 4.10 | ≥ 2 | Pass |
| Crack growth safety factor | 2.89 | ≥ 2 | Pass |
| Lower-bound crack growth safety factor | 2.12 | ≥ 2 | Pass |
| Fatigue safety factor | 2.33 | ≥ 1.5 | Pass |

Since AISI 4340 steel is ductile, the yield strength was used to evaluate the static strength safety factor.

#### FEM Loading and Boundary Conditions

*To be completed following ANSYS analysis.*

#### FEM Normal Stress

*To be completed following ANSYS analysis.*

#### FEM Deformation

*To be completed following ANSYS analysis.*

#### Comparison of Analytical and FEM Results

| Parameter | Analytical Result | FEM Result |
| --- | ---: | ---: |
| Maximum normal stress (ksi) | 40.00 | TBD |
| Load point deflection (in) | 1.108 | TBD |
| Torque wrench sensitivity (in/(in-lbf)) | 0.001847 | TBD |

#### Environmental and Economic Considerations

| Parameter | Baseline Design | Redesigned Wrench |
| --- | ---: | ---: |
| Estimated handle weight (lb) | 1.04 | 2.04 |
| Estimated material cost ($) | 6.26 | 1.55 |
| Recyclable | Yes | Yes |
| Fresh water corrosion resistance | Acceptable | Acceptable |
| Machinability | Average | Machining speed: 42 sfm |

Although the redesigned wrench has a higher estimated handle weight, the lower cost of AISI 4340 steel substantially reduces material cost. The material is recyclable and provides acceptable resistance to fresh water corrosion.

The increased weight and thickness reflect design trade-offs to improve flexibility and mechanical reliability. Further design refinement could focus on reducing weight and improving ergonomics.

#### Torque Wrench Sensitivity

| Parameter | Baseline Design | Redesigned Wrench |
| --- | ---: | ---: |
| Analytical sensitivity (in/(in-lbf)) | 0.000702 | 0.001847 |

The redesigned wrench achieves approximately 2.63 times the analytical sensitivity of the baseline design, improving the displacement response at the rated torque.

### 5.2.2 Reflection

*To be completed following final design evaluation.*
