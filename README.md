# Data for "Teacher Judgment as Reward"

Anonymized data for the paper *Teacher Judgment as Reward: Reinforcement Learning from Human Feedback for Adaptive Learning Pathways in STEM Education*.

The paper presents a human-in-the-loop framework in which a contextual multi-armed bandit learns, from teachers' accept/reject decisions, which AI-generated recommendations to propose for inquiry-based learning (IBL) scenarios. This repository contains the data behind its evaluation:

1. a classroom comparison of a static scenario and an AI-assisted scenario (Section 5.1),
2. a workshop questionnaire and teachers' accept/reject decisions on AI recommendations (Section 5.2),
3. the bandit's Q-values exported from the platform (Section 5.3).

## Files

| File | Content |
|---|---|
| `student_performance_anonymized.csv` | 996 students (baseline n = 759, AI-assisted n = 237) in the Pendulum physics scenario, gymnasium level, one didactic hour. |
| `teacher_survey_anonymized.csv` | Workshop questionnaire, 10 teachers. |
| `teacher_survey_codebook.csv` | Full questionnaire wording for each survey column. |
| `teacher_decisions_anonymized.csv` | The 77 teacher accept/reject decisions on AI recommendations (65 accepted, 12 rejected). |
| `q_values_exported.csv` | The bandit's non-zero Q-values (20 flag type x category x action entries), exported from the platform database on 18 December 2025. |
| `LICENSE.md` | CC BY 4.0. |
| `CITATION.cff` | Citation metadata. |

## Privacy

No names, usernames, account IDs, e-mail addresses or timestamps are included. Rows were shuffled and every identifier (`student_id`, `teacher_id`, `reviewer_id`, `decision_id`) is a random label with no stored mapping. Teachers' specialties were grouped, and the free-text answers of the questionnaire and the text of teachers' edits were removed. Please do not attempt to re-identify participants.

## student_performance_anonymized.csv

One row per student. The baseline cohort used the static scenario and the AI cohort the AI-assisted version; the two are different classroom cohorts, not a randomized assignment.

| Column | Meaning |
|---|---|
| `student_id` | Random label (S0001 ...) |
| `cohort` | `baseline` or `AI` |
| `engagement_`, `hypothesis_`, `experiment_`, `reflection_` + `categorization` | Performance category in the inquiry phase: Low, Moderate, High |
| same prefixes + `time` | Time spent in the phase, in seconds |
| same prefixes + `score` | Phase score (observed range: Engagement 1-9, Hypothesis 0-6, Experiment 0-6, Reflection 0-9) |
| `final_categorization` | Final scenario category: Low, Moderate, High |
| `completer` | 1 if `experiment_score` > 0, else 0 |

## teacher_survey_anonymized.csv

Ten experienced STEM teachers answered the questionnaire after reviewing AI-generated recommendations. All items are 5-point Likert ratings (1 = strongly disagree, 5 = strongly agree). The full wording of every item is in `teacher_survey_codebook.csv`.

| Column | Meaning |
|---|---|
| `teacher_id` | Random label (T01 ...) |
| `specialty_group` | Physics/Chemistry or Other STEM |
| `tech_knowledge` | Level of technological knowledge (1-5) |
| `used_similar_tool` | Yes/No: has used a similar tool before |
| `satisfaction` | Overall satisfaction with the AI recommendations |
| `learning_impact` | Recommendations can positively impact student learning outcomes |
| `goals_faster` | Recommendations can help students achieve their learning goals faster |
| `usability_understand` | Recommendations were simple and easy to understand and apply |
| `usability_review_efficient` | Reviewing, accepting or rejecting recommendations was straightforward and efficient |
| `validity` | Recommendations are valid and accurate |
| `trust` | Trust in the recommendations |
| `explainability` | Recommendations provided clear justifications |
| `accountability` | Clear that teachers are responsible for learning outcomes |
| `fairness` | Recommendations were fair and free from bias |
| `privacy` | Recommendations are only visible to teachers, preserving privacy |
| `security` | Recommendations are handled in a way that safeguards sensitive student data |
| `fear_replace_teachers` | Fear that the system might replace the role of teachers |

## teacher_decisions_anonymized.csv

The 77 accept/reject decisions teachers made on AI recommendations, from 9 reviewer accounts, across several scenarios (59 Pendulum).

| Column | Meaning |
|---|---|
| `decision_id` | Random label (D001 ...) |
| `reviewer_id` | Random label of the reviewing account (R01 ...) |
| `decision` | `accepted` or `rejected` |
| `action` | Recommended action: create, revise or skip |
| `teacher_edited` | 1 if the teacher edited the proposal before deciding, else 0 |
| `scenario_topic` | Topic of the scenario (Pendulum, Moon phases, ...) |
| `flag_types` | Risk flag type(s) that triggered the recommendation, joined with ` \| `; blank if none was recorded (49 decisions) |
| `flag_categories` | Student performance categor(ies) of the flag, joined with ` \| `; blank if none was recorded |

## q_values_exported.csv

Non-zero Q-values of the contextual bandit (20 entries), exported from the platform database on 18 December 2025 after the teacher reviews.

| Column | Meaning |
|---|---|
| `flag_type` | Risk flag type (context) |
| `category` | Student performance category: High, Moderate, Low (context) |
| `action` | Recommended action: create, revise or skip |
| `q_value` | Learned value of the action in that context (reward +1 accepted, -1 rejected) |

## License and citation

CC BY 4.0 (see `LICENSE.md`). Cite as in `CITATION.cff`.
