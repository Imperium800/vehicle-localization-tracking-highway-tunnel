# Vehicle Localization & Tracking in a Highway Tunnel

How accurately can a vehicle be positioned inside a tunnel using radio measurements from a single base station? This MATLAB project investigates that question with snapshot positioning and sequential tracking, comparing time-of-arrival-derived range, angle of arrival, and their combination.

![Comparison of estimated and reference trajectories](results/figures/task2_traj_joint.png)

## What the project does

- Analyses multipath measurements and line-of-sight residuals to estimate measurement noise.
- Estimates horizontal position with a regularized Gauss-Newton nonlinear least-squares (NLS) solver and an extended Kalman filter (EKF).
- Compares constant-position, constant-velocity, and constant-acceleration EKF motion models.
- Evaluates position errors, measurement gating, process-noise sensitivity, and covariance ellipses.
- Generates trajectory plots, error distributions, a metrics table, and an optional tracking animation.

The supplied dataset contains 113 time steps sampled at 0.036 seconds. It includes base-station and antenna geometry, multiple candidate rays, measured and reference range and angle values, and reference vehicle positions. The estimators assume a known vehicle height and constrain position to the tunnel bounds.

## Example results

The following values come from the included [`results/metrics_table.csv`](results/metrics_table.csv). Position RMSE is computed against the supplied reference trajectory.

| Configuration | Measurements | Position RMSE | Median error | 95th percentile error |
| --- | --- | ---: | ---: | ---: |
| NLS | Range + angles | 2.842 m | 0.168 m | 1.825 m |
| EKF, constant velocity | Range only | 4.964 m | 4.557 m | 7.815 m |
| EKF, constant velocity | Angles only | 0.810 m | 0.618 m | 1.526 m |
| EKF, constant velocity | Range + angles | **0.401 m** | 0.254 m | 0.685 m |

These are results for the supplied trajectory, not an independently validated performance guarantee. Task 1 estimates the noise model using reference rays from the dataset, and the process-noise settings were tuned for the experiment. In particular, range-only localization with one base station has limited lateral observability.

## Getting started

### Requirements

- MATLAB with support for the graphics and video functions used by the scripts, including `exportgraphics` and `VideoWriter`. Release compatibility has not been verified.
- The included `data/LNSM_project_data_2026.mat` dataset.

### Run the full analysis

Open MATLAB, set its current folder to the repository root, and run:

```matlab
addpath('scripts')
run_all
```

The script runs the four analysis stages in order and attempts to create an animation. Figures are saved under `results/figures/`, the comparison table under `results/metrics_table.csv`, and the animation under `results/video/`. Existing outputs at these paths may be overwritten. If animation creation fails, the other analysis results remain available.

To run a stage separately from the repository root:

```matlab
run('scripts/task1_data_analysis.m')
run('scripts/task2_nls_vs_ekf.m')
run('scripts/task3_motion_models.m')
run('scripts/task4_evaluation.m')
```

Run Task 1 first to generate the noise model required by the later stages. An existing noise model and metrics table are included.

### Run the reliability checks

```matlab
run('scripts/run_checks.m')
```

The checks exercise repeatability, convergence, finite estimates and tunnel bounds, initialization and process-noise sensitivity, covariance coverage, and a measurement-model edge case. They use the included data and generated noise model; they are not a substitute for validation on new trajectories.

## How it works

1. **Data analysis:** associate candidate measured and reference rays, inspect residuals, and build a range/angle noise model.
2. **Position estimation:** choose a measured ray and compare snapshot NLS with an EKF for range-only, angle-only, and joint measurements. The EKF uses innovation-based gating to reject unsuitable rays.
3. **Motion-model comparison:** compare constant-position, constant-velocity, and constant-acceleration state models and explore process-noise settings.
4. **Evaluation:** compare 12 configurations using trajectory overlays, RMSE, percentiles, empirical error distributions, and covariance ellipses.

The `toa` mode uses range values derived from time of arrival; `aoa` uses azimuth and elevation angles. Reference positions are used to score estimated trajectories. Reference rays are also used in the offline noise-calibration step.

## Repository layout

| Path | Contents |
| --- | --- |
| `data/` | Input MATLAB dataset. |
| `scripts/` | Full workflow, individual analysis stages, and reliability checks. |
| `src/` | Measurement models, ray association, estimators, metrics, and plotting utilities. |
| `results/metrics_table.csv` | Included comparison of the 12 configurations. |
| `results/figures/` | Included analysis plots and destination for regenerated plots. |
| `results/video/` | Example EKF tracking animation. |

## Scope and limitations

This is an offline analysis of a single supplied tunnel scenario. The implementation assumes a known vehicle height, base-station geometry, and tunnel bounds; the measurements and their reference values are already provided. The results should not be treated as evidence of real-world performance on unseen routes, environments, or vehicles.

