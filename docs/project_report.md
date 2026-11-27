# Bayesian Study Planner Project Report

## Overview

The Bayesian Study Planner uses Bayesian inference and expected utility to recommend one of three study actions: **Intensive Study**, **Light Review**, or **Rest**. The recommendation changes based on the difficulty of three concepts and the number of days remaining before the exam.

---

## Documentation

Technical implementation details, unit tests, and feature-specific documentation/report are available in the other files under `docs/.` and `README.md`.

- [Bayesian Model](bayesian_model.md)
- [Study Planner](study_planner.md)
- [Google Calendar Integration](calendar_integration.md)
- [Test Cases](test-cases.txt)

---

## Results

The planner was tested using several example scenarios to observe how the recommendation changes when the input changes.

The following are some examples of the results obtained during testing:

| Example Scenario | Concept Difficulties | Days Remaining | Recommendation |
|---|---|---|---|
| 1 | Hard, Hard, Hard | Moderate | Intensive Study |
| 2 | Medium, Medium, Medium | Moderate | Light Review |
| 3 | Easy, Easy, Easy | Few | Rest |

### Example 1: Intensive Study

For this tested scenario:

```text
Concept 1 Difficulty: hard
Concept 2 Difficulty: hard
Concept 3 Difficulty: hard
Days Remaining: moderate
```

The result was:

```text
Recommended Action: Intensive Study
```

The expected utilities were:

```text
Intensive Study: 7.69
Light Review:    5.49
Rest:            2.34
```

In this example, Intensive Study had the highest expected utility.

### Example 2: Light Review

For this tested scenario:

```text
Concept 1 Difficulty: medium
Concept 2 Difficulty: medium
Concept 3 Difficulty: medium
Days Remaining: moderate
```

The result was:

```text
Recommended Action: Light Review
```

The expected utilities were approximately:

```text
Intensive Study: 4.97
Light Review:    5.69
Rest:            3.90
```

In this example, Light Review had the highest expected utility.

### Example 3: Rest

For this tested scenario:

```text
Concept 1 Difficulty: easy
Concept 2 Difficulty: easy
Concept 3 Difficulty: easy
Days Remaining: few
```

The result was:

```text
Recommended Action: Rest
```

The expected utilities were approximately:

```text
Intensive Study: 2.11
Light Review:    5.62
Rest:            6.41
```

In this example, Rest had the highest expected utility.

Overall, these example results show that the planner is able to produce all three available actions under different conditions.

---

## Discussion

The example results were consistent with the assumptions used in the Bayesian Network and utility values.

In the first tested scenario, the three concepts were hard and there was a moderate amount of time remaining. This increased the probability of lower Mastery and lower Exam Success. Intensive Study received the highest expected utility, which was expected because the utility design makes Intensive Study more desirable when Exam Success is lower.

In the second tested scenario, all three concept difficulties were medium and there was a moderate amount of time remaining. The student's condition was less extreme, so neither a long study session nor a full rest day was strongly preferred. Light Review received the highest expected utility and became the middle option.

The third tested scenario was more interesting. All three concepts were easy, which increased the probability of higher Mastery and higher Exam Success. However, there were only a few days remaining before the exam, which could increase Stress. In this example, Rest received the highest expected utility.

This result shows that the planner considers all possible combinations of Exam Success and Stress, and calculates the expected utility of each action before making the final recommendation. Overall, the results show the adaptive behavior expected from the system.

---

## Limitations

The model uses one overall **Mastery** variable for all three concepts. In reality, a student may understand one concept well while struggling with another.

Another limitation is the current Google Calendar scheduling method. A study session starts one hour after the planner is run instead of checking the user's existing schedule for an available time.

---

## Future Improvements

Separate Mastery variables could be created for each concept. This would allow the planner to identify which specific concepts need more attention.

The Google Calendar integration could also be improved by checking existing events and finding an available study period automatically.

The planner could also include more study actions, such as:

- practice questions
- concept-specific review
- multiple study sessions across several days

---

## Conclusion

The results were consistent with the assumptions used in the Bayesian Network and utility design. The three test scenarios produced Intensive Study, Light Review, and Rest, showing that the planner can adapt its recommendation based on the user's situation.