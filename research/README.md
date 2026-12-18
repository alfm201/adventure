# Adventure Research Lineage

English | [한국어](README.ko.md)

Adventure action recommendations started with X36 terminal rollouts. VELA (precomputed value tables) and LYRA (learned value networks) are now two approaches developed side by side; LYRA uses VELA v4.2 as its starting teacher and evaluation baseline. This overview explains the background of each family, the reported performance, and the remaining research questions.

- [Reproduction guide](reproduction/README.md): Generation, training and conversion
- [Environment and computational cost — Korean](topics/environment.md): Finite-resource MDP, state space and oracle experiments
- [Exact solutions — Korean](topics/exact-solutions.md): Exact solutions under the real rules (Q\*, V\*, a\*) and search cost
- [Value representation and planning — Korean](topics/value-and-planning.md): X36, value tables and planning
- [Learning-based research — Korean](topics/learning.md): Earlier neural branches and LYRA v1/v2 training
- [Limits and open problems — Korean](topics/limits.md): Limits of X36, VELA and LYRA, and open questions
- [Evaluation and shared criteria — Korean](topics/evaluation.md): Scores, evidence and terminology
- [Sources and scope — Korean](topics/sources.md): Reports and shared-hub evidence

## At a glance

Solid arrows show development within a family and the labeled teacher relationship; dotted arrows mark the change of approach from X36 to VELA and related work. Scores are rounded from evaluations with different conditions. Checkpoint inheritance and performance gains require the evidence in each report.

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
        V1 --> V2 --> V3 --> V4 --> V5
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

## The major transitions

### 1. X36: improve a fast policy with terminal rollouts

The initial heuristic was implemented as `chooseAction()`. It was later split into `chooseActionFast()` and adjusted when the engine selector was introduced. Fast is the evaluation label for that implementation.

X36 used a weighted board/card/hand scorer, followed by G2's revised late-game terms and G3's future-card term. The service uses the direct policy as a **continuation policy**: fix each candidate first action, simulate to termination, and compare final scores. Its recommendation score therefore differs from the ≈1792-point direct G3 score.

Some earlier learned policies improved direct play. They still required separate tests of recommendation quality and the cost of running the model at every simulated decision.

### 2. VELA v1–v3: represent more of the state's value

VELA moved to precomputed values and probability-weighted action outcomes. v2 strengthened remaining-deck effects; v3 directly represented five-card hand interactions. Both improved their paired baselines, even though v3 reduced online search to 1-step.

### 3. VELA v4–v4.2: make large value tables usable

Representing larger hands and longer horizons requires larger tables. v4 combined retained H24 values with a time correction; v4.1 compressed FULL48 with a shared structure; v4.2 compressed horizon-100 values using Hinge training. These changes addressed model size and decision latency while preserving useful values. Score improvements over the original policy and suitability for service use were evaluated separately.

### 4. VELA v4.3: same value table, deeper decisions

v4.3 keeps the v4.2 value model and splits decision-time computation into search-strength levels. It refines the 2-step result one step deeper and, when the top actions are close, expands branches up to 6 steps. On 20K pairs from two seed sets the Normal, High and Max levels scored +1.41, +2.10 and +2.65 over v4.2, and each step up was also confirmed. More than half of the gain comes from the smallest budget. The [report](vela-v4.3/report-ko.md) describes the search and the variants that were not adopted.

### 5. VELA v5: a residual that sees the actual remaining deck

v5 keeps the v4.2 value table and adds a small residual that takes the actual remaining deck as input. The residual is a 20-component inner product between a board-and-time vector and a hand-and-deck vector, trained on complete games as the difference between the policy's value and the Hinge value. The search rule is the same as in v4.3; the engine was rewritten with float32 SIMD and the search strength is fixed at one setting. On the 20K seed pairs used to confirm the v4.3 budget extensions, v5 scored +0.71 over the v4.3 Max level (CI [+0.30, +1.13]), and the native mean decision time fell from 415 ms to 8 ms. Turning the residual off in the same engine costs 1.6 points, and so does removing only its deck inputs. The [report](vela-v5/report-ko.md) describes the value function, the two ways to ship the residual, and the variants that were not adopted. Later diagnostics estimated that correcting only the decisions v5 itself rates as close would gain about 0.65 points per game; the leaf calibrations and the alternative search structure tested so far did not recover it.

### 6. LYRA v1: learn a value representation

LYRA aimed to build an iterative self-improvement loop: collect games with a model, train its successor, and repeat. It began with VELA v4.2 imitation followed by PPO, which did not deliver the desired improvement. The research then moved to value iteration using neural child-state values and exact expectations over actual-deck transitions. **LYRA v1 is the V₂₀ value network with the π₂₀ 1-step policy.** The older QStar `v20` is a separate research version.

### 7. LYRA v2: same policy, larger value network

LYRA v2 uses the same 1-step policy with the 15.4M value network **M₄₀**. Instead of continuing from V₂₀, the larger network was trained from V₀ for 40 rounds with one fixed recipe. In a sealed evaluation on 10K new seed pairs it scored +1.00 points above π₂₀ (simultaneous CI [0.53, 1.46]), and +1.08 in a confirmation at deployment precision (FP32). The scale gain over 5.5M replicated with a second training seed. A 61M model was indistinguishable from 15.4M after 8 rounds, but after 20 rounds of the same recipe it scored +0.85 points above the 15.4M model at 20 rounds (CI [0.48, 1.22], 9,200 new seed pairs, one training run). [LYRA v2 report (Korean)](lyra-v2/report-ko.md) · [learning path (Korean)](topics/learning.md)

### 8. LYRA's open problem: the gap between training and policy improvement

No new training recipe after LYRA v2 has raised the game score. Continuing the same recipe from 40 to 60 rounds gave +0.21 points, but the gain was small for the cost of replacing the deployed model, so that model was held back. The following were observed; which factor drives them has not yet been isolated.
- Error against the teacher falls sharply on trained states but barely on new states, and retraining also changes choices that were already right.
- More training updates or more independent games did not close this gap, and training that corrects only close decisions was still worse than M₄₀ on new games.
- Lowering teacher-referenced error or level bias did not raise the score.
- Decision-time search still adds about +1.1 points on top of M₄₀, but none of the training recipes that learn from search (its self-play data, its 2-step targets, or its final scores) turned this into a lasting score gain.

See [limits and open problems (Korean)](topics/limits.md#lyra-학습-오차-감소가-지속적인-정책-개선으로-이어지지-않았다) for the evidence; the same page covers the limits of X36 and VELA.

## Representative research evaluations

These evaluations used fixed policies. Seed sets, sample sizes and statistical adjustments differ, so individual report means can differ from the service references (X36 ≈1860, VELA ≈1881, LYRA v1 ≈1879, LYRA v2 ≈1880). Read each improvement claim within its stated comparison.

- **Early X36 / G2 / G3, direct: 1776.42 / 1779.30 / 1791.76.** 10M episodes each under common evaluation conditions; not root-engine scores. [Historical evaluation](topics/value-and-planning.md#x36-계열의-두-층)
- **G3-based R100K: 1860.11.** Archived 512 episodes; mean CI [1842.29, 1877.94]. [Historical evaluation](topics/value-and-planning.md#x36-계열의-두-층)
- **VELA v1: 1857.11013.** Independent 100K episodes. [Report](vela-v1/report-ko.md)
- **VELA v2: 1863.96061.** Paired v1 delta +6.20234, CI [4.85477, 7.54991]. [Report](vela-v2/report-ko.md)
- **VELA v3: 1873.62695.** Paired v2 delta +9.80262, CI [8.28441, 11.32083]. [Report](vela-v3/report-ko.md)
- **VELA v4: 1874.83320.** Independent 50K; a higher point estimate does not establish superiority to v3. [Report](vela-v4/report-ko.md)
- **VELA v4.1 / COMPACT48: 1876.5108.** Independent 90K pairs; FULL48 delta -1.5740; original noninferiority gate not met. [Report](vela-v4.1/report-ko.md)
- **VELA v4.2 / Hinge: 1878.13502.** Frozen 100K; FULL100 delta +0.09784, CI [-1.04640, 1.24208]; superiority not established. [Report](vela-v4.2/report-ko.md#3-평가-결과)
- **VELA v4.3 / search strength: 1878.59 / 1879.28 / 1879.83.** Normal / High / Max. Control-variate-adjusted means on 20K pairs from two seed sets; +1.41 / +2.10 / +2.65 vs v4.2. [Report](vela-v4.3/report-ko.md)
- **VELA v5 / deck-conditioned residual: 1880.55.** Control-variate-adjusted mean on the 20K seed pairs of the v4.3 budget-extension check; +0.71 vs v4.3 Max, CI [+0.30, +1.13]; +1.42 vs Normal. [Report](vela-v5/report-ko.md)
- **LYRA v1 / π₂₀: ≈1879.** Control-variate-adjusted reference; v4.2 deltas +1.30 / +1.49 in separate sets of 10K episode pairs. [Report](lyra-v1/report-ko.md)
- **LYRA v2 / M₄₀: ≈1880.** Control-variate-adjusted reference; sealed 10K new-seed pairs: +1.00 vs π₂₀, simultaneous CI [0.53, 1.46]; FP32 confirmation on 10K pairs: +1.08. [Report](lyra-v2/report-ko.md)

CI denotes a confidence interval. The [evaluation guide](topics/evaluation.md) explains raw and adjusted scores and how the comparisons were made.

## Naming

VELA and LYRA take their names from the story of Jason and the Argonauts' quest for the Golden Fleece in Greek mythology. The constellation names and their connections to the expedition give the research a shared narrative: departure, journey and achievement.

**VELA** comes from the Sails, one of the constellations formed from the former Argo Navis constellation. Raising the sails for an unfamiliar voyage symbolizes exploring possibilities and seeking solutions. Within this naming scheme, VELA marks the departure: setting out to find better ways to make decisions.

**LYRA** comes from the constellation associated with the lyre of Orpheus, a member of the Argonauts whose music helped the expedition on its voyage. It symbolizes the journey and harmony, with an emphasis on refining decisions through experience. The research began with VELA as a teacher, then pursued iterative self-improvement: using experience collected by a model and newly computed training targets to improve its successor.

**ARIES**, a candidate name for a future model, comes from the constellation associated with the ram that bore the Golden Fleece. The expedition's pursuit of the fleece gives the name its meaning of achievement. It is reserved for a model or policy with mathematically proven global optimality, or a demonstrated very small error relative to the global optimum.

## Continue reading

- **Reproduce:** [guide](reproduction/README.md). Model reports (Korean): [VELA v4.2](vela-v4.2/report-ko.md), [VELA v4.3](vela-v4.3/report-ko.md), [VELA v5](vela-v5/report-ko.md), [LYRA v1](lyra-v1/report-ko.md), [LYRA v2](lyra-v2/report-ko.md).
- **Research detail:** [values and search](topics/value-and-planning.md), [learning-based research](topics/learning.md), [limits and open problems](topics/limits.md).
- **Shared foundations:** [environment, state space and oracle experiments — Korean](topics/environment.md), [state definitions, policies and evaluation criteria](topics/evaluation.md), [sources and evidence limits](topics/sources.md).
