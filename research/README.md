# Adventure Research Lineage

English | [한국어](README.ko.md)

Action recommendations in Adventure have developed through three model families. Research now continues on VELA and LYRA side by side.

- **X36:** Plays each candidate action to the end many times with a fast policy and compares the results.
- **VELA:** Looks up precomputed values and averages over dice and card outcomes.
- **LYRA:** Replaces the value table with a trained neural network. VELA v4.2 was its first teacher and remains the evaluation baseline.

## Documents

Topic pages and model reports are in Korean.

- [Value representation and planning](topics/value-and-planning.md): How X36 and VELA choose actions
- [Learning-based research](topics/learning.md): Early neural work and LYRA's training path
- [Limits and open problems](topics/limits.md): Where each family stopped improving, with evidence
- [Environment and computational cost](topics/environment.md): The game as an MDP, its state space and the Oracle experiments
- [Exact solutions](topics/exact-solutions.md): Exact values of fully solved states and their computational cost
- [Evaluation and shared criteria](topics/evaluation.md): How to read the scores, and terminology
- [Sources and scope](topics/sources.md): List of underlying evidence
- [Reproduction guide (English)](reproduction/README.md): Commands for generation, training and conversion

## At a glance

Solid arrows show development within a family and the teacher relationship; dotted arrows show changes of approach and related work. Scores are rounded figures from evaluations with different conditions.

```mermaid
flowchart TD
    subgraph X["X36 family · fast policies and rollout evaluation"]
        X0["Early heuristic (Fast) → X36 → G2 → G3<br/>Direct policy ≈1724 → 1776 → 1779 → 1792"]
        X1["G3 + candidate-action terminal rollouts<br/>R100K evaluation ≈1860"]
        X0 --> X1
    end
    subgraph V["VELA family · value tables and expectimax"]
        V1["v1 → v2 · hand projection and remaining deck<br/>≈1857 → 1864"]
        V2["v3 → v4 · five-card hands and execution structure<br/>≈1874 → 1875"]
        V3["v4.1 → v4.2 · compression and longer horizon<br/>≈1877 → 1878 · report evaluations"]
        V4["v4.3 · decision-time search strength<br/>≈1878 → 1879"]
        V5["v5 · deck-conditioned residual and new engine<br/>≈1879 → 1881"]
        V51["v5.1 · early stopping and close-decision rollouts<br/>+0.46 over v5"]
        V1 --> V2 --> V3 --> V4 --> V5 --> V51
    end
    subgraph L["LYRA family · neural values and expectimax"]
        L0["Hinge teacher → Actor → initial value network V₀"]
        L1["Value iteration → V₂₀ / π₂₀<br/>LYRA v1 · adjusted research score ≈1879"]
        L3["Fixed recipe, 40 rounds from V₀ → M₄₀<br/>LYRA v2 · adjusted research score ≈1880"]
        L2["Follow-up research<br/>Iterative self-improvement and generalization"]
        L0 --> L1
        L0 --> L3 --> L2
    end
    X1 -. "Change of decision approach" .-> V1
    X0 -.-> N["Earlier learned-policy branches<br/>Distillation, corrections and return-based learning"]
    V3 -->|"VELA v4.2 as teacher"| L0
    V2 -.-> E["Separate branch · exact solutions and action certification"]
    V3 -.-> S["Separate branch · selective additional search"]
    L1 -.-> S
```

## X36: a fast policy with simulation

X36 is a fast policy that scores the board, cards and hand with fixed weights. G2 revised its late-game terms and G3 added the value of future cards. The service plays each possible first action to the end many times with this policy and compares the results. Following the policy directly scores about 1792; following the simulation-based recommendations scores about 1860.

Further gains in the direct policy did not measurably improve the recommendations, and calling a neural network inside the simulation cost too much. VELA decides from precomputed values and expected outcomes instead of repeated simulation. [Details](topics/value-and-planning.md#x36-계열의-두-층)

## VELA: value tables and expectimax search

### v1–v3: a fuller picture of hand and deck

- **[v1](vela-v1/report-ko.md):** Solved hands of up to four cards and used them to approximate the value of real hands.
- **[v2](vela-v2/report-ko.md):** Added the long-term effect of the cards left in the deck.
- **[v3](vela-v3/report-ko.md):** Looked up every hand of up to five cards directly.

### v4–v4.2: making large tables small enough to run

- **[v4](vela-v4/report-ko.md):** Ran without the full table by storing values for some horizons and adding a time correction.
- **[v4.1](vela-v4.1/report-ko.md):** Compressed the full horizon-48 table with a shared structure. It did not meet the noninferiority criterion against the original.
- **[v4.2](vela-v4.2/report-ko.md):** Compressed the full horizon-100 table with Hinge training aimed at action choices. All later versions use this table.

### v4.3–v5.1: deeper search and the actual deck

- **[v4.3](vela-v4.3/report-ko.md):** Kept the table and searched up to 6 steps when the top actions were close.
- **[v5](vela-v5/report-ko.md):** Added a small residual that sees the actual remaining deck. A rewritten engine cut the mean decision time from 415 ms at the v4.3 Max level to 8 ms.
- **[v5.1](vela-v5.1/report-ko.md):** Kept the v5 model and changed only the search. It ends clear decisions early and compares close ones again by playing both actions on 288 paths. The mean decision time fell from 8.8 ms to 3.3 ms.

Decision times are native: measured with a C++ program running directly on a PC rather than in a browser. The two v5 figures (8 ms and 8.8 ms) come from separate measurements.

Larger search budgets and more residual training data gained almost nothing. See [value representation and planning](topics/value-and-planning.md#vela의-가치-표현).

## LYRA: a learned value network

LYRA aims for iterative self-improvement: training each model on games played by the previous one. It began by imitating VELA v4.2 and applying PPO, which did not raise the score. Improvement came from having the network estimate the value of the next state and averaging over the actual deck's transitions. [Training path](topics/learning.md)

- **[v1](lyra-v1/report-ko.md):** The 5.5M value network V₂₀ with the 1-step policy π₂₀.
- **[v2](lyra-v2/report-ko.md):** The same policy with the 15.4M value network M₄₀, trained from scratch for 40 rounds with one fixed recipe.

Since v2, extending training to 60 rounds scored about 0.2 points above M₄₀, but the gain was small and M₄₀ was kept. A larger model (61M) and new training recipes have not been confirmed to beat M₄₀. Adding search at decision time gains about +1.1 points, but training has not been able to absorb that gain. [Evidence and open questions](topics/limits.md#lyra)

## Evaluation results

Seeds, sample sizes and adjustments differ between evaluations, so read improvements from the Difference column rather than by subtracting means. Adjusted means reduce the error caused by luck. [Evaluation criteria](topics/evaluation.md)

<table>
<thead>
<tr><th nowrap>Policy</th><th nowrap align="right">Mean</th><th nowrap>Type</th><th nowrap align="right">Games</th><th nowrap>Compared with</th><th nowrap align="right">Difference</th><th nowrap>95% CI</th></tr>
</thead>
<tbody>
<tr><td nowrap>X36 · G3 direct</td><td nowrap align="right">1791.76</td><td nowrap>Raw</td><td nowrap align="right">10M</td><td nowrap>—</td><td nowrap align="right">—</td><td nowrap>—</td></tr>
<tr><td nowrap>X36 · R100K simulation</td><td nowrap align="right">1860.11</td><td nowrap>Raw</td><td nowrap align="right">512</td><td nowrap>—</td><td nowrap align="right">—</td><td nowrap>—</td></tr>
<tr><td nowrap>VELA v1</td><td nowrap align="right">1857.11</td><td nowrap>Raw</td><td nowrap align="right">100K</td><td nowrap>—</td><td nowrap align="right">—</td><td nowrap>—</td></tr>
<tr><td nowrap>VELA v2</td><td nowrap align="right">1863.96</td><td nowrap>Raw</td><td nowrap align="right">100K</td><td nowrap>v1</td><td nowrap align="right">+6.20</td><td nowrap>[4.85, 7.55]</td></tr>
<tr><td nowrap>VELA v3</td><td nowrap align="right">1873.63</td><td nowrap>Raw</td><td nowrap align="right">100K</td><td nowrap>v2</td><td nowrap align="right">+9.80</td><td nowrap>[8.28, 11.32]</td></tr>
<tr><td nowrap>VELA v4</td><td nowrap align="right">1874.83</td><td nowrap>Raw</td><td nowrap align="right">50K</td><td nowrap>v3</td><td nowrap align="right">+1.21</td><td nowrap>[−0.96, 3.38]</td></tr>
<tr><td nowrap>VELA v4.1</td><td nowrap align="right">1876.51</td><td nowrap>Raw</td><td nowrap align="right">90K</td><td nowrap>original FULL48</td><td nowrap align="right">−1.57</td><td nowrap>[−2.92, −0.23]</td></tr>
<tr><td nowrap>VELA v4.2</td><td nowrap align="right">1878.14</td><td nowrap>Raw</td><td nowrap align="right">100K</td><td nowrap>original FULL100</td><td nowrap align="right">+0.10</td><td nowrap>[−1.05, 1.24]</td></tr>
<tr><td nowrap>VELA v4.3 Max</td><td nowrap align="right">1879.83</td><td nowrap>Adjusted</td><td nowrap align="right">20K</td><td nowrap>v4.2</td><td nowrap align="right">+2.65</td><td nowrap>[2.26, 3.04]</td></tr>
<tr><td nowrap>VELA v5</td><td nowrap align="right">1880.55</td><td nowrap>Adjusted</td><td nowrap align="right">20K</td><td nowrap>v4.3 Max</td><td nowrap align="right">+0.71</td><td nowrap>[0.30, 1.13]</td></tr>
<tr><td nowrap>VELA v5.1</td><td nowrap align="right">1881.02</td><td nowrap>Adjusted</td><td nowrap align="right">70K</td><td nowrap>v5</td><td nowrap align="right">+0.46</td><td nowrap>[0.37, 0.55]</td></tr>
<tr><td nowrap>LYRA v1</td><td nowrap align="right">≈1879</td><td nowrap>Adjusted</td><td nowrap align="right">10K × 2</td><td nowrap>VELA v4.2</td><td nowrap align="right">+1.49 / +1.30</td><td nowrap>—</td></tr>
<tr><td nowrap>LYRA v2</td><td nowrap align="right">≈1880</td><td nowrap>Adjusted</td><td nowrap align="right">10K</td><td nowrap>LYRA v1</td><td nowrap align="right">+1.00</td><td nowrap>[0.53, 1.46]</td></tr>
</tbody>
</table>

- **X36 simulation:** From 512 archived games; the 95% CI of the mean is [1842.29, 1877.94].
- **VELA v4:** Compared with v3 on different seeds. Superiority was not established.
- **VELA v5.1:** The mean and the difference from v5 each come from 70K games; the seed sets overlap only in part.
- **LYRA v1 and v2:** v1 shows results from two separate seed sets. The v2 interval is a simultaneous CI adjusted for multiple comparisons.

## Naming

The names come from the Argonauts' quest for the Golden Fleece in Greek mythology and follow the research from departure through journey to achievement.

- **VELA (the Sails):** The sails of the former constellation Argo Navis. It stands for setting out to find better ways to decide.
- **LYRA (the Lyre):** The lyre of Orpheus, whose music helped the Argonauts on their voyage. It stands for the journey and harmony of refining decisions through experience.
- **ARIES (the Ram):** The ram that bore the Golden Fleece, standing for achievement. The name is reserved for a model with mathematically proven global optimality, or a demonstrated very small error relative to the optimum.
