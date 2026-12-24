# Physical AI notes

Notes on deep learning and on AI that works with physical systems: digital twins, physics-informed networks and agents that check their actions in a simulator. The maths is worked out step by step, with small numerical examples.

| | Read | Run |
|---|---|---|
| 1 | [Python and PyTorch](1_python_pytorch/Python_PyTorch.pdf) | |
| 2 | [Deep learning core](2_deep_learning/Deep_Learning_Core.pdf) | |
| 3 | [Digital twins and physical AI](3_digital_twins/Digital_Twins.pdf) | |
| 4 | [AI for science](4_ai4science/AI4Science.pdf) | [Heat equation with a PINN](4_ai4science/pinn_heat_lab.ipynb) |
| 5 | [Agentic systems](5_agentic_systems/Agentic_Systems.pdf) | [An agent that cools a server room](5_agentic_systems/server_room_agent.ipynb) |
| Extra | [More papers](extra/README.md) | [EuroSAT starter](extra/eurosat_starter.ipynb) |

Each PDF starts with a short study guide, then the notes. 1 and 2 cover the basics, so skip them if you already know them. Papers are linked, not included.

`5_agentic_systems/Open_Problems_Notebook.md` is a blank template for writing down questions while reading.

## Setup

```
pip install torch torchvision numpy scipy matplotlib scikit-learn jupyter
```

The labs in 4 and 5 run on a laptop CPU in a couple of minutes.

## Credits

Some pages come from other people's open material, with the layout changed and some outputs left out:

- PDF 1: [PyTorch tutorials](https://github.com/pytorch/tutorials), BSD 3-Clause.
- PDF 2: lecture notebooks from [Neural Networks: Zero to Hero](https://github.com/karpathy/nn-zero-to-hero) by Andrej Karpathy, MIT.
- PDF 2: chapters from [Dive into Deep Learning](https://d2l.ai) by Zhang, Lipton, Li and Smola, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The adapted chapters stay under the same licence.

The licence texts are in `licenses`.
