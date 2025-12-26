# 🖼️ Computer Vision I: Foundations & ResNet34

This project serves as a comprehensive exploration of deep learning fundamentals, ranging from manual mathematical derivations to the implementation of modern residual architectures.

---

## 🧠 Part 1: Deep Learning Foundations

Before utilizing high-level frameworks, I implemented and validated the core "engine" of neural networks to ensure mathematical correctness and numerical stability.

### 1. Manual Backpropagation & Autograd
* **Gradient Validation**: Manually derived and implemented backpropagation gradients for various layers, comparing the results against PyTorch's **Autograd** system to ensure high-precision alignment.
* **Custom Autograd Functions**: Extended the PyTorch engine by defining custom `torch.autograd.Function` classes, manually implementing both `forward` and `backward` passes.

### 2. Numerical Stability & Loss Debugging
* **Softmax Stability**: Addressed the common "exploding/vanishing" issues in Softmax by implementing the **Log-Sum-Exp trick**, ensuring numerical stability when dealing with extreme logit values.
* **Loss Function Mechanics**: Debugged the interaction between Cross-Entropy loss and unnormalized scores (logits), validating the model's initial state against expected theoretical loss values.

---

## 🏗️ Part 2: ResNet34 Classification

The second phase of the project transitions to **Residual Learning**, utilizing a ResNet34 architecture to perform image classification.

* **Architecture**: 34-layer residual network utilizing skip connections to facilitate gradient flow.
* **Implementation**: Leveraging PyTorch's `torchvision` models for robust training and evaluation.

---

## 📂 Repository Structure
```text
├── DSAI544_Assignment_1.ipynb  # Manual gradients, Autograd, and ResNet logic
├── requirements.txt            # Library dependencies
├── .gitignore                  # Excludes heavy datasets and weights
└── README.md                   # Project documentation
```

## 🚀 Usage
1. Clone the repository.
2. Install requirements: `pip install -r requirements.txt`.
3. Run the notebook to see the manual gradient comparison and ResNet training loops.
```
