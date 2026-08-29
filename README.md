# Non-Zero Weight Initialization Using Tanh

## 📌 Project Overview

This project demonstrates the importance of **non-zero weight initialization** when training an Artificial Neural Network (ANN) using the **Tanh activation function**.

The notebook uses the **U-Shape dataset** to explore how initializing neural network weights with non-zero values helps break symmetry between neurons and allows the network to learn meaningful patterns.

This experiment is part of a series exploring **weight initialization and activation functions** in neural networks.

---

## 🎯 Objective

The main objective is to understand:

* Why initializing all weights to zero is problematic
* How non-zero initialization breaks neuron symmetry
* How Tanh behaves inside a neural network
* How proper initialization affects gradient updates
* How initialization influences training convergence

---

## 📊 Dataset

The project uses the U-Shape dataset:

**Dataset:** `ushape.csv`

The dataset contains a non-linear pattern, making it suitable for demonstrating the learning capability of neural networks.

---

## 🧠 Problem With Zero Initialization

If all neurons start with the same zero weights, they produce identical outputs and receive identical gradients.

```text
Same Initial Weights
        ↓
Same Neuron Outputs
        ↓
Same Gradients
        ↓
Same Weight Updates
        ↓
Neurons Learn the Same Features
```

This is known as the **symmetry problem**.

Non-zero initialization gives neurons different starting points, allowing them to learn different representations.

---

## 🔬 Why Tanh?

The **Tanh activation function** maps values approximately into the range:

```text
-1 to +1
```

Unlike Sigmoid, Tanh is centered around zero, which can make optimization more favorable in some situations.

However, Tanh can still suffer from **saturation and vanishing gradients** when activations become very large or very small.

Therefore, proper weight initialization remains important.

---

## ⚙️ Weight Initialization

The notebook uses **non-zero/random weight initialization** instead of initializing every weight to zero.

This allows:

* Symmetry breaking
* Different neuron activations
* Different gradient updates
* More effective feature learning
* Better optimization behavior

In practical neural networks, initialization methods such as **Xavier/Glorot initialization** are commonly associated with Tanh and Sigmoid-based networks.

---

## 🏗️ Model Architecture

The ANN follows a structure similar to:

```text
Input Layer
     ↓
2 Input Features
     ↓
Hidden Layer 1
16 Neurons + Tanh
     ↓
Hidden Layer 2
8 Neurons + Tanh
     ↓
Output Layer
1 Neuron
```

### Architecture Summary

| Layer          | Neurons | Activation            |
| -------------- | ------: | --------------------- |
| Input          |       2 | —                     |
| Hidden Layer 1 |      16 | Tanh                  |
| Hidden Layer 2 |       8 | Tanh                  |
| Output         |       1 | Tanh / task-dependent |

**Initialization:** Non-zero / Random Weight Initialization

---

## 🔄 Project Workflow

1. Load the U-Shape dataset
2. Explore the dataset
3. Prepare input features and target
4. Scale the input features
5. Build the ANN
6. Initialize weights with non-zero values
7. Apply Tanh activation
8. Train the neural network
9. Monitor training performance
10. Analyze convergence and learning behavior

---

## 📈 Key Observations

* Non-zero initialization breaks the symmetry between neurons.
* Different neurons can learn different patterns.
* The network receives meaningful gradient updates.
* Training becomes more effective than with identical zero initialization.
* Tanh provides outputs centered around zero.
* Tanh can still experience vanishing gradients because of saturation.

---

## 💡 Key Learnings

### 1. Initialization Matters

The initial weights can significantly affect how a neural network begins learning.

### 2. Symmetry Must Be Broken

Different neurons need different starting parameters so they can learn different features.

### 3. Tanh is Zero-Centered

Tanh produces both positive and negative outputs, unlike Sigmoid's typical range of 0 to 1.

### 4. Tanh Can Saturate

For very large positive or negative inputs, the Tanh gradient becomes very small.

### 5. Initialization Should Match the Activation

Xavier/Glorot initialization is commonly suitable for activation functions such as Tanh because it helps maintain reasonable activation and gradient scales.

---

## 🆚 Zero vs Non-Zero Initialization

| Property         | Zero Initialization | Non-Zero Initialization |
| ---------------- | ------------------- | ----------------------- |
| Initial weights  | All zero            | Different values        |
| Symmetry         | ❌ Remains           | ✅ Broken                |
| Neuron learning  | Identical           | Different               |
| Gradient updates | Identical           | Different               |
| Feature learning | Limited             | Effective               |
| Practical usage  | Generally avoided   | Commonly used           |

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* TensorFlow
* Keras
* Jupyter Notebook

---

## 📚 Concepts Covered

* Artificial Neural Networks
* Weight Initialization
* Non-Zero Initialization
* Random Initialization
* Tanh Activation Function
* Forward Propagation
* Backpropagation
* Gradient Descent
* Symmetry Breaking
* Gradient Flow
* Vanishing Gradients
* Model Convergence
* Neural Network Optimization

---

## 🎓 Learning Outcomes

After completing this project, I gained a better understanding of:

* Why zero initialization causes the symmetry problem
* How non-zero initialization allows neurons to learn independently
* How Tanh behaves in neural networks
* Why Tanh is zero-centered
* How saturation can lead to small gradients
* Why initialization affects optimization and convergence
* Why Xavier initialization is commonly useful with Tanh

---

## 🚀 Future Improvements

Possible extensions include:

* Compare zero vs non-zero initialization
* Compare Tanh with Sigmoid and ReLU
* Implement Xavier/Glorot initialization
* Compare Xavier and He initialization
* Visualize gradient flow
* Demonstrate the vanishing gradient problem
* Visualize decision boundaries
* Experiment with different network depths
* Compare different initialization distributions

---

## 🎯 Project Purpose

This project is part of my **Deep Learning learning journey**, where I am studying neural networks by understanding their fundamental components rather than treating them as black boxes.

The experiment builds on the idea that **proper weight initialization and activation functions work together to determine how effectively a neural network learns**.

By experimenting with non-zero initialization and Tanh activation, the project provides a practical understanding of **symmetry breaking, gradient flow, and neural network optimization**.

---

## ⭐ Final Takeaway

**Non-zero initialization allows neurons to start differently, break symmetry, and learn different representations.**

While Tanh provides a zero-centered activation function, it can still suffer from saturation and vanishing gradients. Therefore, choosing an appropriate initialization strategy is an important part of designing an effective neural network.
