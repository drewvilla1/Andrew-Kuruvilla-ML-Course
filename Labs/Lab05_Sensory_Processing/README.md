# Lab 05 — Sensory Processing & AI Perception

**Files:** [`L05_Sensory_Processing.ipynb`](L05_Sensory_Processing.ipynb) (CPU-only)

## What I did
- **Part A — Be the Retina:** Applied center-surround (Difference-of-Gaussians) and Gabor filters to programmatically generated test images.
- **Part B — Inside a CNN:** Compared Gabor/V1-style filters with CNN first-layer filters and the hierarchy V1→IT versus CNN layers (Hubel & Wiesel).
- **Part C — Hearing in Pictures:** Explored tonotopy and spectrograms processed by a CNN like images.
- **Parts D–E:** Predict/observe/explain experiments and five written reflections (universal local filters, hierarchy differences, audio as vision, the binding problem, a new experiment design).

## What I learned
- Edge and contrast detection appear in both brains and CNNs; local filters are a universal first step.
- A DoG filter sums to zero, so uniform regions give roughly zero response.
- Treating sound as an image shows how one architecture can serve multiple senses.

## Challenges
Connecting abstract biological ideas (receptive fields, hierarchy, binding) to concrete filter outputs, and keeping analogy separate from equivalence.
