# Taxi Route Optimization using Q-Learning

## Project Overview
This project uses Reinforcement Learning (RL) to train an agent in the Taxi-v4 Gymnasium environment. The goal of the agent is to navigate a 5x5 grid, pick up a passenger, and drop them off at the correct destination in the minimum number of steps possible.

The agent learns through trial and error using the Q-Learning algorithm.

---

## Algorithm Used — Q-Learning

This project implements **Q-Learning**, a model-free reinforcement learning algorithm that learns the optimal action-value function using a Q-table.

### Environment Details
- **States:** 500
- **Actions:** 6
  - Move North
  - Move South
  - Move East
  - Move West
  - Pickup Passenger
  - Dropoff Passenger

### Policy
- **Epsilon-Greedy Policy**
  - Encourages exploration initially
  - Gradually shifts toward exploitation over time

---

## Hyperparameters

| Hyperparameter | Value |
|---|---|
| Learning Rate (`α`) | 0.1 |
| Discount Factor (`γ`) | 0.95 |
| Initial Epsilon | 1.0 |
| Epsilon Decay | 0.99 |

---

## Results

- The agent successfully learned an optimal policy within **5,000 episodes**
- After training, the agent completed the task in **9 steps**

---

## Performance Graph
<img width="696" height="463" alt="image" src="https://github.com/user-attachments/assets/4647b81d-fd8f-4695-92b9-3a17c7a85504" />
<img width="678" height="458" alt="image" src="https://github.com/user-attachments/assets/1d235dc7-fe56-41ab-947f-8e2ae10ad6f6" />



---

## Tech Stack

- Python
- NumPy
- Matplotlib
- Gymnasium

---

## Key Learning Outcomes

- Understanding Reinforcement Learning fundamentals
- Implementing the Q-Learning algorithm
- Balancing exploration and exploitation
- Training and evaluating RL agents
- Visualizing learning performance

---

## Future Improvements

- Implement Deep Q-Networks (DQN)
- Add reward shaping
- Compare multiple RL algorithms
- Build a visual simulation dashboard


## Key Takeaways

### The Mechanics of Q-Learning
I learned that Q-Learning is a **model-free reinforcement learning algorithm**. Instead of the agent knowing the rules of the environment beforehand, it learns through trial and error by maintaining a **Q-Table**.

The Q-Table acts as the agent’s memory, storing the “quality” or expected reward of every possible action in every possible state.

---

### Technical Environment Management (The “Notebook” Lesson)
I gained practical experience working with **stateful environments in Jupyter Notebooks**.

One important lesson was understanding that variables (such as the rewards list) remain in memory between runs. This can lead to unintended data accumulation and inaccurate results if the environment is not reset properly.

This taught me the importance of:
- Resetting the environment
- Reinitializing the Q-table
- Running experiments in a clean state

to ensure valid and reproducible results.

---

### The Exploration vs. Exploitation Trade-off
One of the biggest takeaways from this project was understanding the balance between:

- **Exploration** → Trying new random actions to discover better paths
- **Exploitation** → Using previously learned actions that give high rewards

I learned that **Epsilon (`ε`)** controls this balance.

- A high epsilon at the beginning encourages exploration
- Gradually decreasing epsilon using **Epsilon Decay** allows the agent to settle on an optimal strategy over time

I also observed that:
- If epsilon decays too slowly, the agent wastes time exploring
- If epsilon decays too quickly, the agent may never discover the optimal solution
