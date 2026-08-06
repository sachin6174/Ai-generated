# Category 13 — Machine Learning Engines & Automatic Differentiation Benchmarks

This benchmark category evaluates an AI model's deep learning framework internals understanding: Reverse-Mode Automatic Differentiation (DAG autograd graph), Tensor allocation, Gradient Tape computation, and Loss optimization algorithms built strictly from scratch.

---

## 🧪 Benchmark Prompt 13.1: Zero-Dependency Reverse-Mode Automatic Differentiation & Neural Network Engine

- **Difficulty:** Nightmare / Frontier
- **Target Capability:** Reverse-Mode Autograd, Computational Graph Execution, Tensor Math, Backpropagation.

### Prompt Text:
```text
Build a complete, standalone Neural Network and Automatic Differentiation Engine in pure Python (`micro_autograd.py`) without PyTorch, NumPy, or TensorFlow.

Technical Requirements:
1. `Value` / `Tensor` Scalar/Matrix Engine:
   - Stores data float, gradient float (`grad`), backward execution closure (`_backward`), and set of child nodes (`_prev`).
   - Supports operations: `+`, `-`, `*`, `/`, `pow(x, n)`, `relu()`, `tanh()`, `exp()`, `sigmoid()`.
2. Reverse-Mode Autograd Graph Execution:
   - `backward()` method constructs topological sort of the computational graph and executes `_backward()` chain to compute exact analytical gradients for all leaf parameters.
3. Multi-Layer Perceptron (MLP) Neural Network:
   - Implement `Neuron`, `Layer`, and `MLP` classes.
   - Support `parameters()`, `zero_grad()`, and `Adam` / `SGD` optimizer step.
4. Embedded Training Verification Harness:
   - Train an MLP (Architecture: 2 Inputs -> 8 Hidden -> 8 Hidden -> 1 Output) on a binary XOR dataset.
   - Train for 100 epochs, print loss convergence, and verify model achieves > 99% accuracy on predictions.

Provide 100% complete Python code without skipping derivative math calculations.
```

### Why AIs Struggle:
- **Gradient Accumulation & Graph Topological Sorting:** Models frequently fail to build a proper topological order of the graph before calling `_backward()`, or use `=` instead of `+=` for gradient accumulation (`grad += ...`), causing incorrect gradients on branching nodes.
