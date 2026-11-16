# Lab 07 — Memory & Attention in AI Systems

**Files:** [`L07_Memory_and_Attention.ipynb`](L07_Memory_and_Attention.ipynb) (includes embedded screenshots)

## What I did
This lab was a practice audit for the midterm (Modules 06 and 07). In Part A I ran memory experiments on the **Grok (xAI)** chatbot, starting with working-memory capacity (lists of 5, 10, 20, and 50 items, all recalled correctly). In Part B I visualized transformer attention using PyTorch/transformers and seaborn. I summarized the findings in a Brain vs. AI scorecard.

## What I learned
- A chatbot's context window behaves like a very large working memory, but the mechanism differs from the brain's limited, decaying memory.
- Attention maps give an inspectable analogue to selective attention.
- Auditing an AI system against neuroscience concepts requires being specific about what is tested.

## Challenges
Designing prompts that truly test memory rather than simply echo, and capturing results with screenshots reproducibly.
