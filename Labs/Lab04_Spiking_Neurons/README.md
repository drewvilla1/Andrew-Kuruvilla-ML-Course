# Lab 04 — Simulating Spiking Neurons

**Files:** [`L04_Spiking_Neurons.ipynb`](L04_Spiking_Neurons.ipynb)

## What I did
- **Part A:** Implemented a Leaky Integrate-and-Fire (LIF) neuron (dt 0.1 ms, 1000 ms run, input 2.5 from 100–800 ms): 31 spikes, average gap 22.0 ms, about 44.3 spikes/s. Wrapped in a reusable `run_lif`.
- **Part B:** Compared rate coding (counts `[0 19 43 60 81]`) with latency coding (first-spike times `[99 74 49 24 0]`); latency coding used about 5 spikes versus 203.
- **Part C:** Built a five-neuron spiking network (spike counts `[31, 12, 15, 8, 8]`) with a raster plot and voltage trace.
- **Part D:** Six predict/observe/explain experiments (e.g., input 2.5→4.0 gave 59 spikes; Experiment 4 gave 0) and a response curve (0 spikes/s at inputs 0.5 and 1.0; 30.0 to 84.3 spikes/s from 2.0 to 4.0; 110.0 at 5.0).
- **Bonus:** Added a 2 ms refractory period and re-ran the response curve.

## What I learned
- The leaky "bucket" picture explains the dead zone, knee, and rising firing rate.
- Weak input settles to a sub-threshold steady state, a built-in noise filter.
- Feedback inhibition explains why identical inputs led to different firing (12 vs 15 spikes).
- A refractory period caps the maximum firing rate, mostly at high input.

## Challenges
Predicting the effect of changing the time constant (tau) was the least intuitive; my prediction was only partly right, and the results helped correct my mental model.
