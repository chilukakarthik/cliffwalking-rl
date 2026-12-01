## Notebooks
- **SARSA** (`notebooks/01_sarsa.ipynb`) — on-policy TD control; learns the safe top-row path (reward: `-17`, episode length: `17`)
- **Q-Learning** (`notebooks/02_q_learning.ipynb`) — off-policy TD control; learns the optimal cliff-edge path (reward: `-13`, episode length: `13`)

## Key Observations
- **Behavior during training:** Under $\epsilon$-greedy exploration, Q-Learning frequently falls off the cliff (`-100` penalty) because it walks right along the edge, whereas SARSA learns to stay away from the cliff to avoid exploration penalties.
- **Greedy evaluation:** Once exploration is turned off (`argmax`), Q-Learning achieves the strictly shorter, higher-reward path (`-13`, 13 steps) compared to SARSA's conservative route (`-17`, 17 steps).