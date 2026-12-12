# Market-Based Multi-Robot Task Allocation for Inspection Drones

Semester project · EPFL, Distributed Intelligent Systems and Algorithms Laboratory (DISAL) · Sept. 2025 – Jan. 2026
Supervision: Prof. Alcherio Martinoli, Kagan Erunsal

A team of micro aerial vehicles (MAVs) has to inspect tasks that appear over time on a map. Each drone has a limited battery and must return to a docking station to recharge. I built a 2D multi-robot simulator from scratch. In it, I implemented and compared two decentralized, market-based task allocation algorithms: **CBBA** (Consensus-Based Bundle Algorithm) and **Hoplites**.

![Simulation with several task clusters (left) and one large cluster (right)](docs/simulation.png)

## Problem

- **Drones** move at up to 5 m/s, communicate only with neighbors within 20 m (multi-hop relaying), and see tasks only within a bid distance.
- **Tasks** appear at unknown times and take 1–60 s to complete. Their positions, and the drones' own positions, are estimated with Gaussian noise.
- **Docking stations** recharge drones at 2 %/s. A drone whose battery runs out crashes.
- **Goal:** complete as many tasks as possible while minimizing travel distance and mission time, without losing any drone.

In MRTA taxonomy terms, this is an SR-ST / ND / TA problem, dynamic and unknown, with local communication.

![Problem formulation](docs/problem.png)

## What I built

**Simulator (Python, Matplotlib)**
- 100 m × 100 m environment, time step of 0.2 s, live visualization of drones, tasks, docking stations and communication links.
- Scenarios configured in YAML, a JSON logger, and a separate metrics and plotting module.
- A battery model with speed-dependent, hover and task consumption.

![Simulator architecture](docs/architecture.png)

**Algorithms**
- **CBBA:** bundle construction (auction) and consensus phase. The cost function enforces the diminishing marginal gain property.
- **Hoplites:** passive coordination with conflict-dependent reward penalties. Active coordination forms a team plan through angular task partitioning, then task swaps and docking-station swaps. Agents switch to active coordination when profit drops, a conflict persists or rewards become negative.
- **Shared parts:** a nearest-neighbor + 2-opt TSP planner, a battery-aware cost function that appends a docking station to every plan, and a feasibility check that drops any task that would bring the battery below 10 %.

## Experiments

| Parameter | Values |
|---|---|
| Number of drones | 2, 4, 6, 8, 10 |
| Position noise σ² | 0 – 1.0 |
| Docking communication radius | 40 – 100 m |
| Bid distance | 20 – 100 m |

I ran four scenarios: several task clusters or one large cluster, with fast or slow task arrival, and with battery consumption ×15.

Metrics: total mission time, planner computation time, task completion time, unsolved tasks, idle, crashed and critical-battery drones, and distance per drone.

## Key results

| Single cluster, slow arrivals (10 drones) | CBBA | Hoplites |
|---|---|---|
| Tasks solved | 30 / 30 | 29 / 30 |
| Mean task completion time | 6.97 s | 7.99 s |
| Planner computation time | 0.13 s | 0.33 s |

- **CBBA** produced more optimal plans (shorter routes, faster task completion) and stayed robust to position noise. Its computation time grew quickly with the number of tasks and the bid distance.
- **Hoplites** was slightly less optimal but held up better under severe battery constraints: with ×15 consumption, its planning time was 0.11 s against 0.32 s for CBBA.
- **Limitation:** CBBA showed convergence problems in the hardest configurations (many drones, severe battery constraints). This limited the head-to-head comparison to a subset of scenarios. Likely causes are discussed in the report: the path-level cost function and the docking stations forced at the end of each path.

<p float="left">
  <img src="docs/sim_time_vs_drones.png" width="45%" />
  <img src="docs/planner_time_vs_drones.png" width="45%" />
</p>

## Tech stack

Python 3.13 · NumPy · Matplotlib · YAML/JSON

## Code

The source code is not public. **It is available on request**: contact me via [LinkedIn](https://www.linkedin.com/in/francis-pannatier).
The full report is here: [docs/report.pdf](docs/report.pdf).
