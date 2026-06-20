# 🚦 Urban Artery: Adaptive Traffic Flow with Multi-Agent Reinforcement Learning

**A lightweight, from-scratch RL implementation that trains an AI to dynamically control traffic lights at a 4-way intersection—reducing wait times by learning optimal signal policies through Q-Learning.**

![Traffic Simulation Animation](visualization_1.png)
*Final trained agent dynamically switching traffic lights to minimize congestion in a simulated 4-way intersection.*

---

## 📖 Overview

### **Problem Statement**
Traffic congestion at urban intersections leads to wasted time, increased emissions, and economic losses. Traditional traffic light systems use **static timers** that fail to adapt to real-time traffic conditions, resulting in suboptimal flow and unnecessary delays.

### **Solution Approach**
This notebook implements a **custom Reinforcement Learning (RL) environment** where an AI agent learns to **dynamically control traffic lights** at a 4-way intersection. Using **tabular Q-Learning**, the agent discovers an optimal policy to minimize the total wait time of all cars by:
- Observing the number of cars waiting in each direction (North/South and East/West).
- Choosing between two actions: **keep/switch to green for NS** or **keep/switch to green for EW**.
- Receiving a **reward signal** proportional to the negative of total waiting cars (encouraging minimal congestion).

### **Key Highlights**
✅ **From-Scratch Implementation**: No heavy RL frameworks (e.g., Stable Baselines, RLlib). Pure NumPy + custom logic.
✅ **Visual Storytelling**: Animated simulation to demonstrate the agent’s learned policy.
✅ **Portfolio-Ready**: Clean code, clear explanations, and polished visualizations for GitHub/LinkedIn.

---

## 🗂️ Notebook Structure

| Section | Description |
|--------|-------------|
| **1. Environment Setup & Imports** | Imports core libraries (`numpy`, `matplotlib`, `seaborn`) and configures plot aesthetics. |
| **2. Building the Simulation Environment** | Defines the `TrafficIntersection` class with state, action, and reward logic. Simulates car arrivals (Poisson distribution) and departures. |
| **3. The Q-Learning Agent** | Implements a `QAgent` class with ε-greedy exploration, Q-table updates (Bellman equation), and epsilon decay. |
| **4. Training Loop** | Trains the agent over 500 episodes, logging rewards and wait times. |
| **5. Visualizing the Learning Curve** | Plots **smoothed reward trends** and **cumulative wait times** to validate learning. |
| **6. Simulation Animation** | Generates a **matplotlib animation** of the trained agent’s policy in action (ideal for sharing on social media). |

---

## 🔬 Key Techniques & Libraries

### **Core Libraries**
| Library | Purpose |
|--------|--------|
| `numpy` | Numerical operations (state/action handling, Q-table updates). |
| `matplotlib` | Static and animated visualizations (learning curves, simulation). |
| `seaborn` | Enhanced plot aesthetics (dark grid, pastel palette). |
| `random` | ε-greedy action selection. |

### **Reinforcement Learning Concepts**
- **Q-Learning**: Tabular off-policy TD control algorithm.
- **ε-Greedy Exploration**: Balances exploration/exploitation with decaying epsilon.
- **Bellman Equation**: Updates Q-values using `Q(s,a) = Q(s,a) + α[r + γ max Q(s',a') - Q(s,a)]`.
- **State Discretization**: Caps car counts at `max_cars=20` to limit Q-table size.

### **Simulation Mechanics**
- **Car Arrivals**: Modeled using `np.random.poisson(lam=[0.8, 0.6])` (NS direction gets slightly more traffic).
- **Car Departures**: Up to 3 cars pass per time step when their direction is green.
- **Reward Signal**: Negative sum of waiting cars (penalizes congestion).

---

## 🚀 How to Run

### **Prerequisites**
- Python 3.8+
- Jupyter Notebook/Lab

### **Step-by-Step Instructions**
1. **Clone the Repository** (or download the notebook):
   ```bash
   git clone https://github.com/your-repo/urban-artery.git
   cd urban-artery
   ```

2. **Install Dependencies**:
   ```bash
   pip install numpy matplotlib seaborn jupyter
   ```

3. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook 01_Urban_Artery.ipynb
   ```

4. **Run All Cells**:
   - Execute cells sequentially (Kernel → Restart & Run All).
   - The final animation will render automatically.

5. **(Optional) Export Animation**:
   To save the animation as a GIF:
   ```python
   anim.save('traffic_simulation.gif', writer='pillow', fps=10)
   ```

---

## 📊 Results / Insights

### **Learning Curves**
![Learning Curves](visualization_1.png)
*Left: Smoothed reward per episode (higher is better). Right: Smoothed cumulative wait time (lower is better). The agent successfully learns to reduce congestion over time.*

- **Reward Trend**: The agent’s total reward per episode **increases** as training progresses, indicating improved policy performance.
- **Wait Time Trend**: Cumulative wait time **decreases**, showing the agent’s ability to minimize congestion.
- **Convergence**: After ~300 episodes, the curves stabilize, suggesting the Q-table has learned a near-optimal policy.

### **Agent Behavior**
- **Dynamic Switching**: The trained agent **adaptively switches lights** based on real-time traffic, unlike static timers.
- **Traffic Prioritization**: Favors the direction with more waiting cars (e.g., switches to NS green when NS traffic is heavier).

---

## 💡 Possible Extensions

| Idea | Description |
|------|-------------|
| **Multi-Agent RL** | Extend to multiple intersections with **cooperative agents** (e.g., using MARL frameworks like RLlib). |
| **Deep Q-Networks (DQN)** | Replace the Q-table with a neural network to handle **larger state spaces** (e.g., more lanes, variable car speeds). |
| **Real-World Data Integration** | Train the agent on **real traffic data** (e.g., from city APIs or traffic cameras). |
| **Traffic Flow Metrics** | Add metrics like **throughput**, **emissions**, or **fuel consumption** to the reward function. |
| **Deployment** | Wrap the agent in a **FastAPI/Flask app** for real-time traffic light control in a simulated city. |
| **Hyperparameter Tuning** | Use **Optuna** or **Ray Tune** to optimize `alpha`, `gamma`, and `epsilon_decay`. |
| **Explainability** | Add **SHAP values** or **attention mechanisms** to explain the agent’s decisions. |

---

## 📊 Contributors

### Omar Hany Darwish

- **GitHub**: [OmarHanyDarwish](https://github.com/OmarDarwish483)
- **LinkedIn**: [Omar Hany Darwish](https://www.linkedin.com/in/omardrwish/)
- **Email**: darwishomar158@gmail.com