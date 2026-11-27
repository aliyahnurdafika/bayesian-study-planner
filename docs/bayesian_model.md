# Bayesian Model

## Overview
`bayesian_model.py` creates the Bayesian Network for the study planner. It uses **concept difficulty** and **days remaining before the exam** to predict the student's **Mastery**, **Stress**, and **Exam Success**.

The model contains seven variables:

```text
Concept1Difficulty
Concept2Difficulty
Concept3Difficulty
DaysRemaining
Mastery
Stress
ExamSuccess
```

The structure is:

```text
Concept1Difficulty ─┐
Concept2Difficulty ─┼──> Mastery ───────> ExamSuccess
Concept3Difficulty ─┘        │                ↑
                             ↓                │
DaysRemaining ────────────> Stress ───────────┘
```

---

## Variables and States

Each variable is discrete and has three possible states.

| Variable | States | Description |
|---|---|---|
| `Concept1Difficulty` | easy, medium, hard | Difficulty of the first concept |
| `Concept2Difficulty` | easy, medium, hard | Difficulty of the second concept |
| `Concept3Difficulty` | easy, medium, hard | Difficulty of the third concept |
| `DaysRemaining` | few, moderate, many | Time remaining before the exam |
| `Mastery` | low, medium, high | Overall mastery level across the three concepts |
| `Stress` | low, medium, high | Estimated student stress level |
| `ExamSuccess` | low, medium, high | Estimated likelihood of exam success |

`DaysRemaining` is categorized as:

```text
few       → 0–2 days
moderate  → 3–7 days
many      → 8 or more days
```

The four root nodes (`Concept1Difficulty`, `Concept2Difficulty`, `Concept3Difficulty`, and `DaysRemaining`) use a uniform prior distribution before user input, meaning that each possible state is treated as equally likely:

```text
1/3
1/3
1/3
```

When the planner runs, the user enters the difficulty level for three concepts (easy/medium/hard) and the exam date. The exam date is then converted into the `DaysRemaining` state. These observed values are used as evidence for Bayesian inference.

---

## CPD Design

The model uses handcrafted Conditional Probability Distributions (CPDs). 

### Mastery

`Mastery` is determined by the difficulty of the three concepts.

The CPD assumes that harder concepts make lower mastery more likely, while easier concepts make higher mastery more likely. The three concept difficulties are treated as contributing to the student's overall mastery.

### Stress

`Stress` is determined by `Mastery` and `DaysRemaining`.

The CPD assumes that lower mastery and fewer days remaining make higher stress more likely.

### Exam Success

`ExamSuccess` is determined by `Mastery` and `Stress`.

The CPD assumes that higher mastery increases the likelihood of exam success, while higher stress decreases it.

---

## Unit Tests
To check each function involved in constructing the Bayesian Network.

Run:
```bash
python tests/test_bayesian_model.py
```

Test coverage includes:
- Bayesian Network nodes
- Bayesian Network edges
- Prior probability distributions
- Mastery CPD
- Stress CPD
- Exam Success CPD
- Complete Bayesian model validation

All unit tests passed successfully.