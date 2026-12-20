# Nonlinear Cyclic Analysis of RC Shear Wall (RW2) Using PERFORM-3D

## Project Overview

This project presents the numerical modeling and nonlinear cyclic analysis of a reinforced concrete (RC) shear wall designated RW2, based on the experimental study by Thomsen and Wallace (2004).

The wall was modeled using CSI PERFORM-3D to investigate its nonlinear behavior under reversed cyclic lateral loading. The numerical results were evaluated through hysteretic response curves and compared with experimental observations.

## Reference Structure

**Experimental Reference:** Thomsen & Wallace (2004) – RW2 Reinforced Concrete Shear Wall.

| Parameter | Specification |
|---|---|
| Wall height | 12 ft |
| Wall length | 4 ft |
| Concrete compressive strength | 4 ksi |
| Reinforcement yield strength | 60 ksi |
| Web reinforcement | #2 bars @ 6 in |
| Boundary confinement | #3 ties @ 3 in |

## Modeling and Analysis

The numerical model incorporates:

- Confined and unconfined concrete material models.
- Non-buckling reinforcing steel.
- Elastic shear material properties.
- Nonlinear wall cross-sections and compound shear wall components.
- Gravity loading and lateral cyclic loading.
- P-Delta effects.
- Roof drift-based cyclic loading protocol.
- Sequential cyclic pushover load cases up to 2.5% drift.

## Analysis Objectives

1. Develop a nonlinear numerical model of the RW2 reinforced concrete shear wall.
2. Define appropriate cyclic material properties for concrete and reinforcement.
3. Perform nonlinear cyclic pushover analysis.
4. Evaluate the wall's hysteretic response in terms of base shear and base moment.
5. Compare numerical results with the experimental response reported by Thomsen and Wallace (2004).

## Results and Observations

The PERFORM-3D model demonstrates the nonlinear hysteretic behavior of the reinforced concrete shear wall under reversed cyclic loading.

The numerical model exhibits slightly higher initial stiffness compared with the experimental response, while showing an overall reasonable agreement in the hysteretic behavior.

## Software

- CSI PERFORM-3D

## Reference

Thomsen, J. H., and Wallace, J. W. (2004). Experimental study of reinforced concrete structural walls.

*Note: Refer to the original publication for the complete experimental reference and specimen details.*

## Disclaimer

This repository is intended for educational, research, and technical demonstration purposes. The numerical model and results are based on the referenced experimental study and should not be used directly for engineering design without independent verification.

![image alt](https://github.com/Sajan364/Nonlinear-Cyclic-Analysis-of-RC-Shear-Wall-RW2-/blob/73f161dd62057d54bcf8a5fb36220228a4693d3a/Screenshot%202026-12-20%20130446.png)
![image alt](https://github.com/Sajan364/Nonlinear-Cyclic-Analysis-of-RC-Shear-Wall-RW2-/blob/7aead1228e6749b018f0373f4db0a094a788c2bf/Screenshot%202026-12-20%20142229.png)
