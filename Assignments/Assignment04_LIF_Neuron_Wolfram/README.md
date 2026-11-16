# Assignment 04 — Leaky Integrate-and-Fire Neuron in Wolfram Language

**Deliverable:** [`A04_LIF_Neuron_Wolfram.pdf`](A04_LIF_Neuron_Wolfram.pdf) (exported Mathematica session with AI-assistant dialogue)

## Problem
Use an AI assistant to build and explore a Leaky Integrate-and-Fire neuron in Wolfram Language, then analyze its behavior.

## Approach / Methods
- Modeled the neuron with tau = 20 ms, rest −70 mV, threshold −55 mV, reset −75 mV, and input current 18 from 0.05 to 0.4 s.
- Used `WhenEvent` for spike detection and reset, plotted voltage traces, and built interactive controls such as a threshold slider.
- Added a refractory period and computed firing rate versus input current (f–I curves).
- Debugged assistant-generated code (e.g., a `vThresh` vs `Vthresh` naming mismatch).

## Results and what they mean
Firing starts only above a minimum (rheobase) current and rises with input; raising the threshold enough stops firing because the steady-state voltage stays below it. An AI assistant speeds up modeling, but the human must check the code and interpret the neuroscience.
