# Micrograd
Built a minimal scalar-valued autograd engine (Value class) supporting +, *, **, tanh, exp, and full reverse-mode backpropagation via topological sort.
On top of it, implemented Neuron, Layer, and MLP classes — no PyTorch, no frameworks.
Trained a 3→4→4→1 MLP on a toy binary classification task using MSE loss and manual gradient descent. 
Inspired by Andrej Karpathy's micrograd.
