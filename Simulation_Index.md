# Simulation Project Index

This document provides a structured index of all simulation files, scenarios, and models used in this project.

---

## Project Structure
``` 
simulation_project_results/
├── simulate_model1
├── simulate_model2
├── truth
└── Simulation_Index.md
``` 
## GM1: simulate_model1

Location:
``` 
simulate_model1/
``` 
This folder contains all simulation experiments under Generative Model 1.

### Main Code

Location:
``` 
simulate_model1/Main_Code/
``` 

| File | Description |
|------|-------------|
| simulate_mrt_data.R | Generate MRT data under GM1 |
| calculate_mrt_effect_size.R | Compute standardized effect size |
| simulation.R | Run the full simulation pipeline |

---

### Experiments

Location:

``` 
simulate_model1/Experiments/
``` 

This folder contains different experimental scenarios under GM1.

#### Covariate Scenarios

Location:

``` 
covariate_scenarios/
``` 

| Folder | Description |
|--------|-------------|
| nullcov | no covariates |
| covariate1 | include X1 |
| covariate1_2 | include X1 and X2 |

---

#### Parameter Variation

Location:
``` 
parameter_variation/

``` 

Folder naming rule:

``` 
degree_span
``` 

| Folder | Degree | Span |
|--------|--------|------|
| 1_0.5 | 1 | 0.5 |
| 1_0.8 | 1 | 0.8 |
| 1_0.25 | 1 | 0.25 |
| 2_0.5 | 2 | 0.5 |
| 2_0.8 | 2 | 0.8 |
| 2_0.25 | 2 | 0.25 |

---

#### Shape Variation

Location:
``` 
shape_variation/
``` 

| Folder | Truth Shape |
|--------|-------------|
| hump | nonlinear hump |
| line_down | decreasing linear |

## GM2: simulate_model2

Location:


``` 
simulate_model2/
``` 

This folder contains all simulation experiments under Generative Model 2.

The structure of this folder is consistent with GM1, including:

- covariate_scenarios
- parameter_variation
- Main_Code

## Truth Files

Location:
``` 
truth/
``` 

| File Name | Description |
|----------|-------------|
| truth_d_t_N100.RDS | true standardized effect size for N=100 |
| truth_d_t_N200.RDS | true standardized effect size for N=200 |
| truth_d_t_N500.RDS | true standardized effect size for N=500 |

These files store the true effect sizes used to evaluate bias, MSE, and coverage probability.

## Performance Metrics

Across all scenarios, we evaluate:

- Bias
- Mean Squared Error (MSE)
- Coverage Probability (CP)

---

## Main Conclusions

- All tested methods perform well in terms of bias, MSE, and CP.
- Parameter tuning (span and degree) does not significantly affect performance in tested scenarios.
- Results are stable across different covariate and truth shape settings.

---

## Notes

This document serves as a reference for locating simulation scenarios, interpreting results, and supporting reproducibility of the study.






