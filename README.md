# Path-Dependent Intelligence

### How Experience Order Shapes Belief Formation in Non-Axiomatic Reasoning Systems

**Course:** 5590 Topics in Computer Science: Artificial General Intelligence  
**Instructor:** Prof. Pei Wang  
**Institution:** Temple University Spring 2026  
**Author:** Faith Sang

---

## Overview

This repository contains the full implementation and experimental study for the semester project _Path-Dependent Intelligence_. The project investigates whether the order in which a Non-Axiomatic Reasoning System (NARS) encounters information measurably shapes its final belief state — even when the total knowledge content is identical across conditions.

The central finding is that it does. The same 25 facts presented in a contradiction-first ordering produced an expectation of **0.590** for the key belief `<bird --> flying>` in NAL-1 and **0.276** in NAL-2, compared to **0.950** in the consistent-first ordering. This gap was caused entirely by experience order, not by any difference in knowledge content. Moving from NAL-1 to NAL-2 amplified the effect rather than dampening it.

---

## Repository Structure

├── Mini_NARS_NAL1.ipynb # Full NAL-1 implementation and experiments
├── Mini_NARS_NAL2.ipynb # NAL-2 extension with similarity copula and experiments
//experience files will be present in content/ in colab notebook once you run the code.
├── experience_files/
│ ├── seq1_consistent_first.nar
│ ├── seq2_contradiction_first.nar
│ ├── seq3_interleaved.nar
│ ├── seq4_random_baseline.nar
│ ├── seq1.1_consistent_first.nar # NAL-2 versions with similarity statements
│ ├── seq1.1_cpnsistent_first.nar
│ ├── seq2.1_contradiction_first.nar
│ ├── seq3.1_interleaved.nar
│ └── seq4.1_random_baseline.nar
├── Path Dependent Intelligence Report.pdf
├── path_dependent_intelligence presentation.ppt
├── Project Plan - Path dependnet Intelligenece.pdf
├── report/
│ └── MINI_NARS.ipynb
│ └── Mini-NARS report.pdf
│ └── Mini-NARS sample_runs.pdf
└── README.md

---

## System Architecture

Both notebooks implement the Mini-NARS architecture specified in Chapter 4 of _Designing a Mind_ (Wang, 2026). The system comprises ten components:

| Component               | Description                                                |
| ----------------------- | ---------------------------------------------------------- |
| TruthValue              | Frequency (f) and confidence (c) with evidential base      |
| Term / Statement        | Named concepts connected by a copula                       |
| TruthFunctions          | Deduction, induction, abduction, exemplification, revision |
| BudgetValue             | Priority and durability for attentional allocation         |
| Bag                     | Probabilistic priority queue with distributor array        |
| Task / Belief / Concept | Units of work, belief queues, and concept clusters         |
| Memory / Buffer         | 1000-concept memory Bag and 10-task input buffer           |
| Inference Engine        | Syllogistic figures, revision, choice, forward, backward   |
| Working Cycle           | buffer.cycle() then memory.cycle() per step                |
| User Interface          | ipywidgets GUI with .nar file loader                       |

### Verification

The NAL-1 system was verified against the book sample from Section 4.6

Input: <bird --> animal>. %1.0;0.9%
<robin --> bird>. %1.0;0.9%
Output: <robin --> animal>. %1.00;0.81% ✓

### NAL-2 Extensions

The NAL-2 notebook adds three targeted changes to the NAL-1 system:

1. **Explicit copula** in the Statement class — supports `-->`, `<->`, `{--`, `--]`
2. **Three new truth functions** — comparison (Fcom), analogy (Fana), resemblance (Fres)
3. **Extended inference figures** — figures 5, 6, 7 for similarity-based syllogistic reasoning

---

## Experiment Design

The experiment used a fixed domain of 25 animal taxonomy facts presented in four distinct orderings:

| Sequence            | Description                                                            |
| ------------------- | ---------------------------------------------------------------------- |
| Consistent-First    | Supporting evidence early, contradictions arrive last                  |
| Contradiction-First | Exceptions and weak evidence arrive first, strong support arrives late |
| Interleaved         | Supporting and contradicting evidence alternate throughout             |
| Random Baseline     | Shuffled ordering — neutral comparison point                           |

Each sequence was run with 50 working cycles on a fresh system instance. Results were captured using the **BeliefFingerprint** framework — a structured snapshot of the system's complete truth-value landscape — and compared using mean absolute difference in confidence as the divergence metric.

---

## Key Results

### NAL-1 — Key Belief `<bird --> flying>`

| Sequence                    | Frequency | Confidence | Expectation |
| --------------------------- | --------- | ---------- | ----------- |
| Seq 1 — Consistent-First    | 1.00      | 0.900      | 0.950       |
| Seq 2 — Contradiction-First | 0.60      | 0.900      | 0.590       |
| Seq 3 — Interleaved         | 1.00      | 0.900      | 0.950       |
| Seq 4 — Random Baseline     | 1.00      | 0.900      | 0.950       |

**Expectation gap Seq 1 vs Seq 2: 0.360**

### NAL-2 — Key Belief `<bird --> flying>`

| Sequence                    | Frequency | Confidence | Expectation |
| --------------------------- | --------- | ---------- | ----------- |
| Seq 1 — Consistent-First    | 1.00      | 0.900      | 0.950       |
| Seq 2 — Contradiction-First | 0.00      | 0.448      | 0.276       |
| Seq 3 — Interleaved         | 1.00      | 0.900      | 0.950       |
| Seq 4 — Random Baseline     | 1.00      | 0.900      | 0.950       |

**Expectation gap Seq 1 vs Seq 2: 0.674**

### NAL-1 vs NAL-2 Comparison

| Metric                           | NAL-1  | NAL-2                                     |
| -------------------------------- | ------ | ----------------------------------------- |
| Expectation gap (Seq 1 vs Seq 2) | 0.360  | 0.674                                     |
| Maximum divergence in matrix     | 0.1703 | 0.4495                                    |
| Similarity beliefs derived       | None   | Yes — analogy and resemblance rules fired |

---

## Cognitive Science Connections

The path-dependency effects observed map onto established cognitive science findings:

- **Primacy effect** (Murdock, 1962) — early evidence accumulates higher priority in the Bag and receives more inference attention, persisting even after contradicting evidence arrives
- **Belief perseverance** (Ross, Lepper & Hubbard, 1975) — high-confidence early beliefs persist in the belief queue even after revision produces competing truth values
- **Belief-adjustment model** (Hogarth & Einhorn, 1992) — sequential additive updating produces order-dependent final beliefs because early evidence sets the reference point for all subsequent processing
- **Environmental regularities** (Anderson & Schooler, 1991) — memory accessibility reflects frequency and recency of encounter, directly mirroring the NAL Bag priority mechanism

---

## How to Run

Both notebooks run in Google Colab. Open the notebook, run all cells in order, and use the interactive GUI to input Narsese or load .nar experience files.

To run the path-dependency experiment:

1. Run all cells to initialize the system
2. Run the experience file creation cell to generate the .nar files
3. Run the experiment cell — it loads all four sequences automatically and produces the divergence matrix and key belief tracker output

---

## References

- Wang, P. (1995). _Non-Axiomatic Reasoning System: Exploring the Essence of Intelligence_ (Doctoral dissertation, Indiana University).
- Wang, P. (2025). _Non-Axiomatic Logic: A Model of Intelligent Reasoning_ (2nd ed.). Singapore: World Scientific.
- Wang, P. (2026). _Designing a Mind: The Implementations of NARS_ (Draft manuscript). Temple University.
- Murdock, B. B. (1962). The serial position effect of free recall. _Journal of Experimental Psychology_, 64(5), 482–488.
- Anderson, J. R., & Schooler, L. J. (1991). Reflections of the environment in memory. _Psychological Science_, 2(6), 396–408.
- Ross, L., Lepper, M. R., & Hubbard, M. (1975). Perseverance in self-perception and social perception. _Journal of Personality and Social Psychology_, 32(5), 880–892.
- Hogarth, R. M., & Einhorn, H. J. (1992). Order effects in belief updating: The belief-adjustment model. _Cognitive Psychology_, 24(1), 1–55.
- Sutton, R. S., & Barto, A. G. (2018). _Reinforcement Learning: An Introduction_ (2nd ed.). MIT Press.

---

AGI 5590 Temple University Spring 2026
