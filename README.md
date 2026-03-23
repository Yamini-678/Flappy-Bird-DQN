# 🐦 Flappy Bird AI using Deep Q-Network (DQN)

## 📌 Overview

This project implements a Deep Reinforcement Learning agent that learns to play Flappy Bird using the Deep Q-Network (DQN) algorithm. The agent interacts with the environment, learns from its experiences, and improves its performance over time.

The implementation uses PyTorch for building the neural network and Gymnasium for the environment simulation.

---

## 🚀 Features

* Deep Q-Network (DQN) implementation
* Experience Replay for stable learning
* Target Network for improved convergence
* Epsilon-greedy strategy for exploration vs exploitation
* Model saving and logging of best performance

---

## 🛠️ Tech Stack

* Python
* PyTorch
* Gymnasium
* Flappy Bird Gym Environment

---

## 📂 Project Structure

```
├── dqn.py                # Neural network model
├── experience.py        # Replay memory implementation
├── parameters.yaml      # Hyperparameters
├── main.py              # Training & testing script
├── runs/                # Saved models and logs
```

---

## ⚙️ Installation

1. Clone the repository:

```
git clone https://github.com/Yamini-678/FlappyBird.git
cd FlappyBird
```

2. Install dependencies:

```
pip install -r requirements.txt
```

---

## ▶️ Usage

### 🔹 Train the model

```
python main.py <parameter_set> --train
```

### 🔹 Test the trained model

```
python main.py <parameter_set>
```

---

## 🧠 How It Works

The agent follows the reinforcement learning loop:

1. Observe the current state
2. Select an action using epsilon-greedy policy
3. Execute the action in the environment
4. Store experience in replay memory
5. Sample mini-batch and train the DQN
6. Update target network periodically

The model learns using the Bellman Equation to update Q-values.

---

## 📈 Results

* The agent improves its score over episodes
* Best-performing model is saved automatically

---

## 📌 Future Improvements

* Double DQN implementation
* Dueling DQN architecture
* Hyperparameter tuning
* Visualization of training performance

---

## 🤝 Contributing

Feel free to fork this repository and contribute by submitting a pull request.

---

## 📄 License

This project is open-source and available under the MIT License.

---

## ✨ Author

Yamini

---

## ⭐ If you like this project

Give it a star on GitHub!
