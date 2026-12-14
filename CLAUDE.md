# CLAUDE.md

## What this is

Code for "Dynamics-Aware Quality-Diversity for Efficient Learning of Skill Repertoires" (Lim, Grillotti,
Bernasconi, Cully, ICRA 2022). DA-QD runs MAP-Elites (unstructured archive) "in imagination": a
probabilistic-ensemble dynamics model (4 x MLP 500-500, trained online from every real rollout) predicts
the outcome of mutated controllers, and only those the model predicts to be novel or better are evaluated
in the real simulator. Claim: about 20x fewer real evaluations than plain QD for the same repertoire.

Task in the released scripts: omni-directional hexapod locomotion in DART/RobotDART. Genotype = 36
sinusoid-controller parameters, behaviour descriptor = final (x, y) after 3 s, fitness = -|yaw error|
w.r.t. the circular-arc trajectory to that point.

## Build / run

Dependencies (upstream): DART + dartpy, RobotDART Python bindings, PyTorch, numpy, scikit-learn, cma.
Upstream provides only a Singularity definition based on a private-library image (`airl_env:base_2.0`).

- `run_scripts/hexapod_omni_daqd_main.py` - DA-QD (probabilistic ensemble, random emitter).
- `run_scripts/hexapod_omni_qd_main.py` - QD baseline. As released `random_init` is 0.99 (random search);
  vanilla MAP-Elites needs 0.005 (`docker/run_qd.py me` sets it without editing the file).
- `run_scripts/hexapod_uni_*` - uni-directional task; `hexapod_mqd_main.py` - variant.
- Scripts must be run from the repository root (URDF path `src/envs/hexapod_dart/robot_model/` is relative)
  with the root on `PYTHONPATH`. Arguments: `--num_cores`, `--log_dir`, `--dump_period`, `--max_evals`
  (default 1e6).
- Outputs in `--log_dir`: `log_file.dat` (one line per generation: gen, n_evals, [n_model_evals],
  archive size, max/sum/mean/median/p5/p95 fitness, ...), `archive_<n_evals>.dat`, `trained_model.pth`.
- `analysis.py`, `vis_repertoire*.py`: plotting (paths hard-coded to the authors' HPC results).

## Architecture

- `src/map_elites/mbqd.py` `ModelBasedQD.compute`: random init -> copy archive -> emitter mutates and
  evaluates with the model (`f_model`) -> model-novel solutions evaluated for real (`f_real`) -> archive
  update -> replay buffer -> retrain the dynamics model every 40 generations or 500 real evaluations.
- `src/map_elites/qd.py`: plain QD loop. `common.py`, `unstructured_container.py`: archive, variation (iso_dd).
- `src/envs/hexapod_dart/hexapod_env.py`: RobotDART simulation (1 kHz, 100 Hz control, bullet collisions),
  model rollouts (`evaluate_solution_model_ensemble`).
- `src/models/dynamics_models/probabilistic_ensemble.py`, `src/trainers/mbrl/mbrl.py`: ensemble and trainer
  (adapted from lifelong_rl). Everything runs on CPU (`ptu.set_gpu_mode` is never called).

## Docker (replication)

- `Dockerfile`: Ubuntu 20.04, DART v6.12.1 (+dartpy) from source, RobotDART @ 789b476 (Dec 2020) with Python
  bindings and no GUI, CPU PyTorch 2.2.2. Newer RobotDART versions break the env: `rd.Descriptor` was removed
  (Sep 2021) and `add_checkerboard_floor` changed its arguments (Dec 2020 / Mar 2021).
- `docker/run_demo.sh` (default CMD): DA-QD and MAP-Elites with `DEMO_EVALS` (500) real evaluations each,
  then `docker/compare.py`; prints `[demo] RESULT: PASS|FAIL`.
- `docker/run_qd.py {daqd|me|random} <args>`: wrapper around the run scripts.
- `docker/compare.py <dir> <dir>...`: archive size / QD score at equal real-evaluation budgets and the
  evaluations the other runs need to reach the first run's final values.

```
docker build -t osrr/adaptive-intelligent-robotics__dynamics-aware_quality-diversity:demo .
docker run --rm osrr/adaptive-intelligent-robotics__dynamics-aware_quality-diversity:demo
```
