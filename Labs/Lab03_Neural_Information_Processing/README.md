# Lab 03 — Exploring Neural Information Processing

**Files:** [`Lab03_Neuron_Implementation.ipynb`](Lab03_Neuron_Implementation.ipynb) · [`Lab03_Neuron_Analysis.docx`](Lab03_Neuron_Analysis.docx)

## What I did
In the notebook I built a `BiologicalNeuron` class (resting potential −70 mV, threshold −55 mV, peak about +40 mV, refractory period, all-or-none firing) and tested inputs of 0.3, 0.8, 1.5, and 3.0. I then built an `ArtificialNeuron` class with sigmoid, ReLU, and tanh activations, plotted them, and wired up simple networks to study information integration. The written analysis compares biological and artificial neurons and discusses which biological principles could inspire better AI.

## What I learned
- Biological neurons are threshold-based, temporal, and all-or-none; artificial neurons output smooth values with no notion of time.
- Ideas still missing from mainstream AI include spiking/neuromorphic computation, local learning rules, temporal dynamics, sparsity, and multi-timescale processing.
- Current artificial neuron models are powerful but heavily simplified.

## Challenges
- Choosing parameters so the biological model behaved plausibly (weak inputs should not fire).
- Comparing the two models fairly, since they differ in purpose and not only in realism.

*Note: the original files were named "B01"; the lab itself is titled "Lab 03".*
