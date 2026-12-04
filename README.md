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

![Baseline Mesh](images/baseline_mesh.png)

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

![Baseline Normal Stress](images/baseline stress.png)

*Figure 3. Z-direction normal stress distribution for the finest mesh.*

The maximum tensile normal stress was 76.172 ksi, while the maximum compressive normal stress was -81.200 ksi. The largest stresses occurred near the fixed end of the wrench, where the bending moment is greatest.

**Total Deformation**

![Baseline Total Deformation](images/baseline total deformation.png)

*Figure 4. Total deformation distribution for the finest mesh.*

The maximum total deformation was 0.44810 in and occurred at the free end of the wrench handle. The deformation decreased toward the fixed support, where the displacement was zero.

**Directional Deformation**

![Baseline Directional Deformation](images/baseline directional deformation.png)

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

- [Complete ANSYS Mesh Refinement Results](files/ansys.pdf)
- [Baseline ANSYS Workbench Archive](files/MAE3270FINALHW.wbpz)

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
