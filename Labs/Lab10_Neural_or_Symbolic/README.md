# Lab 10 — Neural or Symbolic? Rebuild the Lab Loop

**Files:** [`L10_Neural_or_Symbolic.docx`](L10_Neural_or_Symbolic.docx)

## What I did
- **Part 1:** Mapped the self-driving-lab loop (Predict → Act, first a dry run in the VERID simulator then the real robot → Compare → Update, with a human checkpoint) and tagged each step Neural, Symbolic, or Both, using generative world models, digital twins, active inference, prediction error, closed-loop learning, and exploration vs. exploitation, with case studies (alpha-thrombin Round 1 at 0% hit rate; a sticky G-quadruplex whose specificity fell from 75.0% to 19.1%).
- **Part 2 — From Messy Results to Rules:** Turned Gecko-Bot gripper-pad results into IF/THEN rules (reject extra-tacky gel and smooth pads, prefer small/medium ridges, add a safety check after a Round 6 dry-run block).
- **Part 3 — Human in the Loop:** Argued that humans stay in charge of goals and irreversible actions.

## What I learned
Neural components excel at prediction and pattern finding, symbolic rules provide transparency and safety, and the strongest systems combine both. Rules learned from too little data can mislead.

## Challenges
Deciding whether steps are truly neural or symbolic (many are both) and avoiding rules that overfit a few rounds.
