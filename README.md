# CliffWalking RL: SARSA vs Q-Learning

Comparing on-policy (**SARSA**) and off-policy (**Q-Learning**) tabular reinforcement learning on Gymnasium's `CliffWalking-v1` environment.

## Overview
`CliffWalking-v1` is a 4×12 gridworld where the agent starts at the bottom-left (`36`) and must reach the goal at the bottom-right (`47`). Every normal step costs `-1`, and stepping onto the cliff (`37`–`46`) gives a `-100` penalty and resets the agent to the start.

Because both agents train with an $\epsilon$-greedy policy:
- **SARSA (on-policy)** accounts for its own exploratory moves and learns the **safe path** along the top row.
- **Q-Learning (off-policy)** updates using the greedy maximum of the next state and learns the **optimal shortest path** right along the cliff edge.

## Results (Greedy Evaluation after 500 Episodes)

| Algorithm | Policy Type | Update Target | Learned Path | Greedy Reward | Episode Length |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **SARSA** | On-policy | $r + \gamma Q(s', a')$ | Safe (top row) | `-17` | `17` |
| **Q-Learning** | Off-policy | $r + \gamma \max_{a'} Q(s', a')$ | Optimal (cliff edge) | `-13` | `13` |

## Progress
- [x] **SARSA** (`notebooks/01_sarsa.ipynb`) — learns the safe top-row path (reward: `-17`, episode length: `17`)
- [x] **Q-Learning** (`notebooks/02_q_learning.ipynb`) — learns the optimal cliff-edge path (reward: `-13`, episode length: `13`)
- [ ] **Comparison** (`notebooks/03_comparison.ipynb`) — training reward curves, cliff-fall counts, and learned policy grids side-by-side

## Setup
```bash
conda env create -f environment.yml
conda activate cliffwalking-rl
```