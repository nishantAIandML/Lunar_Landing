# 🚀 Deep Q-Learning for Lunar Lander

This project implements a **Deep Q-Learning (DQN)** agent to solve the **Lunar Lander** environment from [OpenAI Gym](https://www.gymlibrary.dev/). The goal is to train an intelligent agent to safely land the lunar module between the flags by learning optimal control policies through reinforcement learning.

---

## 🧠 Overview

The **Lunar Lander-v2** environment simulates a 2D lunar landing scenario. The agent controls the lander’s main and side thrusters to achieve a soft landing.  
The project uses a **Deep Neural Network (DNN)** to approximate the Q-value function, enabling the agent to make decisions in continuous state space.

---

## 🏗️ Project Structure

```
Deep_Q_Learning_for_Lunar_Landing.ipynb   # Main Jupyter Notebook
models/                                   # (optional) Saved trained models
results/                                  # (optional) Training logs, rewards plots, etc.
README.md                                 # Project documentation
```

---

## ⚙️ Requirements

Install dependencies using:

```bash
pip install gym[box2d] numpy torch matplotlib
```

Or from a `requirements.txt` file if provided:

```bash
pip install -r requirements.txt
```

---

## 📈 Algorithm Details

**Deep Q-Network (DQN)** core concepts:
- Experience Replay Buffer  
- Epsilon-Greedy Exploration  
- Target Network for stable training  
- Mean Squared Error (MSE) loss for Q-value updates  

The neural network predicts Q-values for each action given a state.  
Weights are updated using mini-batch gradient descent on replayed experiences.

---

## 🧩 Environment Details

| Property | Description |
|-----------|--------------|
| Environment | `LunarLander-v2` |
| Action Space | Discrete (4 actions) |
| Observation Space | Continuous (8 values) |
| Reward | +100–140 for successful landing, -100 for crash |
| Termination | Lander crashes or lands successfully |

---

## 🏃‍♂️ How to Run

Open the notebook and run all cells in order:

```bash
jupyter notebook Deep_Q_Learning_for_Lunar_Landing.ipynb
```

or in VS Code / Colab, just execute the cells sequentially.

---

## 📊 Results

- Agent successfully learns to land the lunar module after training.
- Average reward stabilizes around **200+**, indicating optimal performance.
- Training progress and reward graphs are plotted within the notebook.

---

## 🔮 Future Improvements

- Implement **Double DQN** or **Dueling DQN**  
- Add **Prioritized Experience Replay**  
- Test with **Continuous Action Environments** using DDPG or PPO  

---

## 🤝 Acknowledgements

- [OpenAI Gym](https://www.gymlibrary.dev/)
- [PyTorch](https://pytorch.org/)
- [Udacity Deep Reinforcement Learning Nanodegree](https://www.udacity.com/course/deep-reinforcement-learning-nanodegree--nd893) for inspiration
