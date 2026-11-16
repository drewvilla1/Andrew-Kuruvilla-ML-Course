# Lab 02 — Cortical Column Voting Simulation

**Files:** [`L02_Cortical_Column_Voting.ipynb`](L02_Cortical_Column_Voting.ipynb) (Google Colab, Python, NumPy, Matplotlib)

## What I did
I simulated the voting mechanism from Jeff Hawkins' Thousand Brains Theory. Five objects (cup, ball, book, phone, apple) were modeled, and several "cortical columns" each received only partial, noisy sensory evidence (`create_sensory_input`). Each column started with its own beliefs. In every `voting_round`, a column blended its own evidence with the average belief of the other columns, then squared and renormalized the result (an analogy to lateral inhibition). `run_voting` repeated this until consensus passed a 0.9 threshold or 20 iterations were reached, and I plotted consensus and agreement over time (seed 42).

## What I learned
- No single column needs to be certain; reliable recognition can emerge from many uncertain columns sharing evidence.
- Squaring and renormalizing beliefs sharpens the winner, much like competition between neurons.
- A simple distributed algorithm can reach a shared decision quickly.

## Challenges
- Balancing a column's own evidence against the group's average belief.
- Making the noisy evidence realistic without making it impossible to resolve.
