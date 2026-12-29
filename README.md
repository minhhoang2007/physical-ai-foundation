# Physical AI notes

Notes on deep learning and on AI that works with physical systems: digital twins, physics-informed networks and agents that check their actions in a simulator. The maths is worked out step by step, with small numerical examples.

| | Read | Run |
|---|---|---|
| 1 | [Python and PyTorch](1_python_pytorch/Python_PyTorch.pdf) | [First network](1_python_pytorch/first_network.ipynb) |
| 2 | [Deep learning core](2_deep_learning/Deep_Learning_Core.pdf) | [Micrograd](2_deep_learning/micrograd.ipynb), [bigram](2_deep_learning/bigram.ipynb), [MLP](2_deep_learning/mlp.ipynb), [CNN](2_deep_learning/cnn.ipynb), [Transformer](2_deep_learning/transformer.ipynb) |
| 3 | [Digital twins and physical AI](3_digital_twins/Digital_Twins.pdf) | |
| 4 | [AI for science](4_ai4science/AI4Science.pdf) | [Heat equation with a PINN](4_ai4science/pinn_heat_lab.ipynb) |
| 5 | [Agentic systems](5_agentic_systems/Agentic_Systems.pdf) | [An agent that cools a server room](5_agentic_systems/server_room_agent.ipynb) |
| Extra | [More papers](extra/README.md) | [EuroSAT starter](extra/eurosat_starter.ipynb) |

## Setup

```
pip install torch torchvision numpy scipy matplotlib scikit-learn jupyter
```

## Credits

Lectures 1 to 3 in PDF 2 follow [Neural Networks: Zero to Hero](https://github.com/karpathy/nn-zero-to-hero) by Andrej Karpathy (MIT, licence text in `licenses`). The list of names comes from his [makemore](https://github.com/karpathy/makemore).
