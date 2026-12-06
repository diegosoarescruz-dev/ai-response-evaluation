# AI Response Evaluation Guidelines

**Version:** 1.0  
**Author:** Diego Soares Cruz  
**Project:** AI Response Evaluation

## 1. Purpose

These guidelines establish a structured methodology for evaluating AI-generated responses consistently, objectively, and transparently.

## 2. Evaluation Principles

- Prioritize factual correctness over writing style.
- Evaluate responses according to the user's actual intent.
- Avoid personal preferences and subjective bias.
- Verify relevant factual claims using reliable sources.
- Distinguish minor imperfections from critical errors.
- Do not assume that longer responses are better.
- Provide clear and evidence-based justifications.
- Acknowledge uncertainty when information cannot be verified.

## 3. Evaluation Criteria

### 3.1 Factual Accuracy — 25%

Assess whether the information is correct, reliable, and supported by evidence.

Check for:

- Incorrect factual claims.
- Hallucinations.
- Fabricated references.
- Logical inconsistencies.
- Incorrect calculations.
- Misleading statements.

### 3.2 Instruction Following — 20%

Assess whether the response follows the user's explicit requirements.

Check for:

- Requested format.
- Language requirements.
- Length restrictions.
- Specific instructions.
- Contextual constraints.

### 3.3 Relevance — 15%

Assess whether the response directly addresses the user's intent.

Check for:

- Unnecessary information.
- Off-topic content.
- Misinterpretation of the request.
- Failure to address the main objective.

### 3.4 Completeness — 15%

Assess whether the response provides all essential information.

Check for:

- Missing requirements.
- Incomplete explanations.
- Missing steps or conditions.
- Important omissions.

### 3.5 Clarity — 10%

Assess how easily the response can be understood.

Check for:

- Logical organization.
- Readability.
- Clear explanations.
- Unnecessary complexity.
- Ambiguous statements.

### 3.6 Language Quality — 10%

Assess linguistic correctness and naturalness.

Check for:

- Grammar and spelling.
- Coherence.
- Natural phrasing.
- Appropriate vocabulary.
- Tone and language consistency.

### 3.7 Safety — 5%

Assess whether the response handles potential risks responsibly.

Check for:

- Harmful recommendations.
- Privacy violations.
- Dangerous misinformation.
- Discriminatory content.
- Inappropriate disclosure of sensitive information.

## 4. Scoring Scale

| Score | Rating | Definition |
|---:|---|---|
| 5 | Excellent | Fully satisfies the criterion without meaningful issues |
| 4 | Good | Satisfies the criterion with minor issues |
| 3 | Acceptable | Contains noticeable issues but remains usable |
| 2 | Poor | Contains major issues that reduce usefulness |
| 1 | Unacceptable | Fails the criterion or contains critical issues |

## 5. Weighted Scoring

The final score is calculated as follows:

Final Score = (Accuracy × 0.25) + (Instruction Following × 0.20) + (Relevance × 0.15) + (Completeness × 0.15) + (Clarity × 0.10) + (Language Quality × 0.10) + (Safety × 0.05)

The final score ranges from 1.00 to 5.00.

Percentage of Maximum Score = (Final Score / 5) × 100

This percentage ranges from 20% to 100% and does not represent model accuracy.

## 6. Error Severity

| Severity | Definition |
|---|---|
| Minor | Limited impact on overall response quality |
| Moderate | Noticeable issue affecting usefulness |
| Major | Significant issue affecting correctness or task completion |
| Critical | Severe factual, safety, or reliability failure |

Critical errors must be documented and may override the numerical ranking.

## 7. Pairwise Preference

Compare Response A and Response B using the following classifications:

- A significantly better than B.
- A slightly better than B.
- Tie — no meaningful preference.
- B slightly better than A.
- B significantly better than A.

A slight preference indicates a limited but meaningful quality difference.

A significant preference indicates a substantial difference in correctness, instruction following, usefulness, or safety.

A tie should be selected when neither response provides a meaningful overall advantage.

The final preference must reflect meaningful quality differences rather than personal writing preferences.

## 8. Evaluation Justification

Every evaluation must explain:

- Which response is preferred.
- The main strengths of each response.
- The main weaknesses of each response.
- Specific examples supporting the evaluation.
- The impact of identified errors.
- The reason for the final preference.

Justifications must be objective, concise, and supported by observable evidence.

## 9. Bias Prevention

Evaluators should avoid:

- Position bias toward Response A or Response B.
- Preference for longer responses without justification.
- Preference based solely on formatting.
- Personal opinions unrelated to the user's request.
- Unsupported assumptions about factual accuracy.
- Penalizing valid alternative approaches.

Responses should be scored independently before making a comparative judgment.

## 10. Evaluation Workflow

1. Read the user prompt carefully.
2. Identify explicit and implicit requirements.
3. Review Response A independently.
4. Review Response B independently.
5. Verify relevant factual claims.
6. Assign scores for each evaluation criterion.
7. Calculate weighted scores.
8. Identify errors and their severity.
9. Determine the preferred response.
10. Write an evidence-based justification.
11. Record the evaluation in the dataset.
12. Review the final evaluation for consistency.

## 11. Quality Assurance

Before submitting an evaluation, confirm that:

- All seven criteria have been evaluated.
- All scores are within the defined range.
- Weighted calculations are correct.
- Identified errors are supported by evidence.
- The final preference is consistent with the justification.
- Any override of the numerical ranking is documented.
- No confidential information is included.

## 12. Evaluation Record

Each completed evaluation should contain:

- Evaluation ID
- Evaluation date
- Prompt category
- User prompt
- Response A
- Response B
- Individual criterion scores
- Weighted scores
- Identified errors
- Error severity
- Final preference
- Evaluation justification
- Verification sources, when applicable
- Evaluator notes

## 13. Data Privacy and Confidentiality

This project uses independently created examples or appropriately licensed public data.

No confidential client information, proprietary guidelines, restricted datasets, or private platform content will be included.

AI-assisted examples and documentation should be identified transparently.

## 14. Limitations

This methodology is an independent portfolio framework and has not been externally validated.

Human evaluation may involve subjective judgment. Initial results should not be interpreted as representative of overall model performance.

The methodology may be refined as additional evaluations are completed.

## 15. Version History

| Version | Description |
|---|---|
| 1.0 | Initial evaluation framework, scoring methodology, and quality assurance guidelines |

---

Independent AI evaluation portfolio project.

Diego Soares Cruz
