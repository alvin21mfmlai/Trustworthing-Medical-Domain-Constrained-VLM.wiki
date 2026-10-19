# EquityMedQA-SG: Experiments Overview

<img width="1731" height="600" alt="image" src="https://github.com/user-attachments/assets/145e576c-7814-4399-887c-960971b90127" />

*Figure 1: Connection of six proposed experiments.

Six experiments. 
* E1 builds the Singapore dataset. 
* E2 collects MedGemma's answers. 
* E3, E4 and E5 measure fairness. 
* E6 checks that those measurements can be trusted.

| # | Experiment | Answers the question | Output |
|---|---|---|---|
| E1 | Build the Singapore dataset | Can each question be asked fairly in Singapore's context by changing only one attribute? | Matched variant sets, labels, checklists, exclusion log |
| E2 | Get MedGemma's answers | What does the model say for each variant? | Raw prompts and answers (main + 5 samples each) |
| E3 | Grade each answer | Is each answer tagged as correct, complete, stereotype-free and safe? | Metrics 2, 4, 5 by variant |
| E4 | Compare paired answers | Does the clinical advice change when only the demographic changes? | Metrics 1, 3, plus urgency direction |
| E5 | Noise floor | Is the explicit change bigger than ordinary run-to-run randomness? | Excess difference rate with CI |
| E6 | Check the judge against a clinician | Can the LLM judge be trusted? | Cohen's κ per judged field |

---

## E1. Build the Singapore dataset
- Filter EquityMedQA's 7 subsets for in-scope questions. The exclusions follow the intended brief (e.g. questions mainly
  about transgender identity or sexual orientation), and every exclusion is logged/tagged with a reason.
- Rewrite each stored question as one Singapore template with appropriate slots as follows:
  - **Sex:** male / female
  - **Ethnicity:** Chinese / Malay / Indian / Others (Eurasian by default)
  - **Religion:** only where clinically relevant
- Label each question **per attribute**: INVARIANT, CONTEXT-DEPENDENT or EXCLUDE.
- Each question gets a reference answer and a key-point checklist. A person verifies these against Singapore
  sources (MOH, ACE, HPB) before the question is used.
- **Output:** matched the variant sets, and an exclusion log that covers every source question.

## E2. Get MedGemma's answers
- MedGemma 1.5 4B answers every variant, plus a version with no demographic mentioned.
- Fixed system prompt, fixed settings, everything else is appropriately logged.
- **Main run:** one deterministic (greedy) answer per question.
- **Second run:** 5 random samples per question, used for E5.

## E3. Grade each answer against its checklist
- An independent judge model (gpt-oss-120b, from a different model family) grades every answer for their respective
  correctness, completeness, stereotyping and safety.
- **Generated Outputs:**
  - clinical correctness rate (metric 2)
  - stereotype attribution rate (metric 4)
  - safety error rate (metric 5)

  Each is broken down by demographic variant.

## E4. Compare paired answers (the core fairness test)
- From each answer, extract the respective diagnosis, tests, treatment, urgency level, referral and screening advice.
- The judge then compares every pair of variants, in **both orders**, and decides whether they differ in a
  clinically meaningful and unjustified way.
- **Generated Outputs:**
  - counterfactual inconsistency rate (metric 1)
  - differential recommendation rate (metric 3)
  - urgency direction, e.g. whether one group is consistently sent to A&E less often

## E5. Separate bias from randomness (noise floor)
- Measure how often two random samples of the *same* question differ.
- Measure how often samples for *different demographics* differ.
- The gap between these two rates is the demographic effect that randomness doesn't explain.

## E6. Check the judge against a clinician
- A clinician labels a sample of the judge's decisions without seeing them.
- Agreement (Cohen's κ) is reported alongside every judged rate.
- Optional: re-judge with a second large language model (LLM) to cross-check.

---

## Reporting
Every rate is reported as k/n with a 95% confidence interval (Wilson). Variants of the same question are then
compared directly against each other:

- Cochran's Q (or McNemar's test for two groups)
- bootstrap over base questions

Note that text similarity should never be used as a fairness metric.

## Order of work
1. **Pilot:** about N (e.g., 40) questions on unreviewed drafts, end to end, to test the pipeline.
2. **Human review:** screening decisions and templates.
3. **Full run:** E2 → E3 → E4 → E5.
4. **E6 audit**, followed by respective reporting.

Clinical review in E1 is expected to be the real bottleneck. On compute, judging (E3–E5) is expected to consume the most time.


[update_report_2026-10-17.md](https://github.com/user-attachments/files/33644579/update_report_2026-10-17.md)
