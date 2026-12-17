# Dual Water Tank Feedback Control

**ENG216 — Dynamic Systems and Control | Murdoch University | 2026**

A team engineering investigation into modelling, identifying and controlling a non-interacting dual water tank process using PI feedback, MATLAB/Simulink and LabVIEW.

![Representative dual tank system](images/tank-system.png)

## Objective and system

Maintain Tank 2 water level by adjusting the inlet valve feeding Tank 1. Project 1 investigated a second-order-plus-time-delay model; Project 2 used a first-order-plus-time-delay (FOPTD) approximation for tuning and compared three PI controllers. The nominal setpoint was 40%.

| Variable | Description |
|---|---|
| MV | Inlet valve position |
| PV | Tank 2 water level |
| Control strategy | PI feedback |
| Tools | MATLAB, Simulink, LabVIEW, Excel |

## Process identification

The final revised presentation reports the following FOPTD model (s in inverse seconds):

$$G(s)=\frac{1.663e^{-18.11s}}{70.85s+1}$$

![Experimental and model response](images/process-model.png)

![Comparison of model fits](images/model-fit-comparison.png)

## Controller tuning and simulation

The group compared Ziegler–Nichols, Cohen–Coon and Internal Model Control (IMC). The reported simulation results are reproduced below, not independently recalculated.

| Method | Kc | Ti (s) | Ki (1/s) | Overshoot (%) | Settling time (s) | Steady-state error |
|---|---:|---:|---:|---:|---:|---:|
| Ziegler–Nichols | 2.1179 | 60.3 | 0.03512 | 28.10 | 236.25 | 0 |
| Cohen–Coon | 2.168 | 39.479 | 0.05491 | 43.65 | 308.23 | 0 |
| IMC | 1.5165 | 79.9 | 0.01898 | 12.18 | 218.39 | 0 |

IMC was selected for the reported lowest overshoot and shortest settling time.

![Simulink comparison model](images/simulink-controller-model.png)

![Controller responses](images/response-a.png)

Additional simulations: [response B](images/response-b.png) · [response C](images/response-c.png).

## Physical experiments

The team implemented the chosen controller using the LabVIEW PID Advanced VI. The presentation reports a setpoint change from 35% to 50% and a disturbance test at 40%. The level approached the new setpoint and recovered toward the original target after disturbance. Valve sticking and inconsistent small valve-command responses were reported limitations.

![Setpoint tracking test](images/setpoint-test.png)

![Disturbance test](images/disturbance-test.png)

![Simulation versus experimental response](images/simulation-vs-experiment.png)

## Stability and limitations

The presentation includes root-locus and Routh analyses. See [ZN](images/root-locus-zn.png), [IMC](images/root-locus-imc.png) and [CC](images/root-locus-cc.png). Stability of a simplified model is not a proof of stability under every physical condition or exact delay representation.

Further work: quantify valve deadband, independently fit and validate the final process model, measure tracking/disturbance metrics consistently, and evaluate robustness under model mismatch.

## Data and reproducibility

[Numeric data exports and provenance](data/README.md) are included. The workbooks contain different fit values from the revised slides; the final presentation model is reported separately. Native MATLAB, Simulink and LabVIEW files are not included. The supplied written reports appear to be incomplete drafts; this case study relies principally on the revised presentation.

## Team and contribution

Corey Scott-Lobmiller, Thomas Arentz and Liam Jones. This is collaborative coursework; individual tasks should be confirmed before claiming personal authorship of specific code or analyses.

Educational project only. Obtain permission before publishing team materials or datasets.
