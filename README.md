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

Each PDF starts with a short study guide, then the chapters. A chapter gives the idea first, then the algorithm in plain steps, then short pieces of code with explanations. The notebooks hold the same code, ready to run. 1 and 2 cover the basics, so skip them if you already know them. Papers are linked, not included.

`5_agentic_systems/Open_Problems_Notebook.md` is a blank template for writing down questions while reading.

## Setup

```
pip install torch torchvision numpy scipy matplotlib scikit-learn jupyter
```

Everything runs on a laptop CPU, and the longest notebooks take a few minutes. The EuroSAT starter in `extra` is the exception: it is much faster with a GPU.

## Credits

Lectures 1 to 3 in PDF 2 follow [Neural Networks: Zero to Hero](https://github.com/karpathy/nn-zero-to-hero) by Andrej Karpathy (MIT, licence text in `licenses`). The list of names comes from his [makemore](https://github.com/karpathy/makemore).
