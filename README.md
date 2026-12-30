
# Shadow Hand Simulation Calibration

**Optimizing physics parameters to improve simulation fidelity in robotic manipulation.**

## Overview

This project explores different optimization strategies for calibrating physical parameters in robotic hand simulations, aiming to reduce the gap between simulated behaviour and real-world physical interactions.

The use case combines [MuJoCo](https://mujoco.org/), a physics engine for model-based simulation, with the [Shadow Dexterous Hand](https://www.shadowrobot.com/dexterous-hand-series/), a multi-finger robotic hand designed for dexterous manipulation.

The main objective is to investigate how different optimization algorithms can improve the accuracy and realism of simulated physical behaviour by identifying suitable model parameters.

## Objectives

- Improve the physical realism of robotic hand simulations.
- Investigate and compare different parameter optimization strategies.
- Evaluate the impact of physical parameter variations on simulated behaviour.
- Develop reproducible workflows for simulation calibration.
- Support further research into robotic manipulation and sim-to-real transfer.

## Optimization Approaches

The project explores multiple optimization techniques, including:

| Algorithm | Description |
|---|---|
| Bayesian Optimization | Efficient parameter search using probabilistic modelling. |
| Particle Swarm Optimization (PSO) | Population-based optimization inspired by collective behaviour. |
| Random Search | Baseline approach based on randomly sampled parameter configurations. |

## Technology Stack

- **Physics engine:** MuJoCo
- **Robotic platform:** Shadow Dexterous Hand
- **Programming language:** Python
- **Optimization:** Bayesian Optimization, Particle Swarm Optimization and Random Search
- **Data analysis:** Experimental results processing and visualization

## Repository Structure

```text
Shadow-simulation-calibration/
├── optimization/
├── simulation/
├── data/
├── analysis/
└── README.md
```

*The structure above is illustrative and should be updated to reflect the actual repository contents.*

## Workflow

The general calibration workflow consists of:

1. Defining the physical parameters to optimize.
2. Running simulations using MuJoCo.
3. Evaluating simulated behaviour against the selected reference or objective.
4. Applying optimization algorithms to explore parameter configurations.
5. Comparing optimization results and analysing simulation performance.

## Research and Development

This repository is intended as an experimental and research-oriented environment for exploring physical parameter calibration in robotic simulation.

The different approaches provide a foundation for comparing optimization strategies and investigating their potential to improve simulation fidelity.

## Contributions

Contributions, suggestions and discussions are welcome.

Potential areas for improvement include:

- Additional optimization algorithms.
- Improved simulation calibration methods.
- Performance and reproducibility improvements.
- Integration with other MuJoCo-based simulation workflows.
- Better visualization and analysis tools.

## License

See [LICENSE](LICENSE) for licensing information.
