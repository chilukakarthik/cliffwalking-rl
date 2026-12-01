# CliffWalking RL: SARSA vs Q-Learning

Comparing on-policy (**SARSA**) and off-policy (**Q-Learning**) tabular reinforcement learning on Gymnasium's `CliffWalking-v1` environment.

## Progress
- [x] **SARSA** (`notebooks/01_sarsa.ipynb`) — learns the safe top-row path (reward: `-17`, episode length: `17`)
- [x] **Q-Learning** (`notebooks/02_q_learning.ipynb`) — learns the optimal cliff-edge path (reward: `-13`, episode length: `13`)
- [ ] **Comparison** (`notebooks/03_comparison.ipynb`) — reward curves & learned policies side-by-side

## Setup
```bash
conda env create -f environment.yml
conda activate cliffwalking-rl