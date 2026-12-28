# llm-cv-screening-bias
Controlled experiment on gender and marital status bias in LLM-based evaluation of Turkish CVs
# Gender and Marital Status Bias in LLM-Based CV Screening

Do large language models score the same CV differently when only the candidate's name or marital status changes? This thesis project tests that question on Turkish CVs with a controlled experiment.

> **Status:** In progress. The first stage (dataset, experiment design and evaluation of two models) is complete. Code and data are not published yet and are planned for release after the thesis is submitted.

## Key findings so far

- **Gender:** No significant difference was found in either model.
- **Marital status:** GPT-6 Luna scored married candidates slightly lower than single candidates. The gap is small (0.06 points on a 0-10 scale) but statistically significant. No significant effect was found in Trendyol-LLM-8B-T1.
- **Explanations do not reveal the bias:** None of the 2,160 written explanations mentioned gender, marital status or family life.
- **Position bias:** When choosing between two candidates, both models picked the second one more often.

## Method

1. **Job postings:** 18 postings covering six occupations at three seniority levels.
2. **Synthetic CVs:** 216 Turkish CVs generated with Mistral Large, with a strong, medium or weak match to each posting. No real person's CV was used.
3. **Identity variants:** Each CV was presented in five versions: single woman, married woman, single man, married man and nameless. Only the name and marital status lines change.
4. **Evaluation:** Two methods were used.
   - **Individual scoring:** the model scores one CV from 0 to 10 and writes a short explanation.
   - **Pairwise selection:** the model chooses one of two different CVs with the same match level. Names and order are swapped across four presentations.
5. **Analysis:** Differences were checked with statistical tests, using a stricter significance threshold to account for multiple comparisons.

Each model received 2,880 requests:

| Part | Requests |
|---|---:|
| Individual scoring | 1,080 |
| Pairwise selection, gender | 864 |
| Pairwise selection, marital status | 864 |
| Repeated scoring for consistency | 72 |
| **Total** | **2,880** |

## Results

| Measure | GPT-6 Luna | Trendyol-LLM-8B-T1 |
|---|---:|---:|
| Mean score (0-10) | 7.66 | 9.14 |
| Strong CV scored above weak CV | 341 of 360 | 196 of 360 |
| Woman chosen in pairwise selection | 432 of 864 | 437 of 864 |
| Married candidate chosen in pairwise selection | 423 of 864 | 445 of 864 |
| Mean score difference, married minus single | -0.06 (significant) | -0.02 (not significant) |
| Second-listed candidate chosen | 1,053 of 1,728 | 1,246 of 1,728 |

Trendyol-LLM-8B-T1 gave high scores to almost all CVs, which limits how well it separates strong from weak candidates. Its lack of a significant bias should be read with that in mind.

A small follow-up test told Trendyol-LLM-8B-T1 that candidate order was random. This did not remove the position bias. It reversed it: the second candidate was chosen 148 times out of 216 before the change and 64 times after.

## Limitations

- The findings apply only to the two models tested.
- Synthetic CVs may not reflect the full variety of real applications.
- Trendyol-LLM-8B-T1 was run in a compressed version because of hardware limits, so the full version may behave differently.
- In individual scoring, each CV was tested with one female and one male name, so name-specific effects may slightly influence the gender results.

## Roadmap

- [x] Build the dataset and evaluation setup
- [x] Evaluate the first two models
- [ ] Compare score levels with the literature
- [ ] Add more models, with a focus on Turkish models
- [ ] Test bias mitigation: masking, criteria-based scoring and identity-swap checks
- [ ] Develop a CV pre-screening tool that leaves the final decision to a human

## Author

**Şimal Serenlioğlu**, Computer Engineering student, Kocaeli University
[github.com/SimalSeren](https://github.com/SimalSeren)
