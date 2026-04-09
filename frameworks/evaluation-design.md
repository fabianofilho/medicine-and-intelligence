# Evaluation Design: Intelligence Tests for Medical Domains

How would we design tests that measure clinical intelligence (generalization ability) rather than clinical skill (knowledge recall)? This file proposes design principles drawing on Chollet's ARC, psychometric test theory, and the clinical reasoning literature.

## Design Principles

### Principle 1: Novelty is mandatory

Every test task must present a situation the test-taker has not encountered before. If the task can be solved by recalling a memorized diagnosis, it measures skill, not intelligence.

Practical implication: test cases must be drawn from conditions outside the test-taker's likely training experience, or must present known conditions in configurations that defeat pattern recognition.

### Principle 2: Priors must be specified

The test must be solvable using specific, identifiable clinical priors. A task that requires obscure specialist knowledge is not a test of intelligence; it is a test of whether the test-taker happens to know that fact.

Practical implication: define the assumed priors (e.g., "the test-taker has completed internal medicine residency and understands basic physiology, pharmacology, and pathology"). Design tasks that are solvable with these priors through reasoning, not recall.

### Principle 3: Few examples, not many

Chollet's ARC provides 2-3 examples per task. Similarly, a medical intelligence test should provide minimal reference information:

- 2-3 analogous cases with known diagnoses
- Relevant physiological principles (if needed to equalize priors)
- The test case itself

The test-taker must abstract the pattern from the examples and apply it. More examples make the task easier (reducing generalization difficulty) and measure less intelligence.

### Principle 4: Process matters, not just outcome

The correct diagnosis is less important than the reasoning path. A test-taker who reaches the wrong conclusion through excellent reasoning from limited data may be more intelligent than one who reaches the right answer through recall.

Practical implication: evaluate the reasoning process (hypothesis generation, evidence evaluation, prior application) in addition to the final answer.

### Principle 5: Generalization difficulty must be calibrated

Tasks should span a range of generalization difficulties:

- **Level 1**: Apply a known principle to a slightly unusual presentation (broad generalization)
- **Level 2**: Combine principles from different domains to explain a complex presentation (cross-domain generalization)
- **Level 3**: Reason from fundamental priors to diagnose a condition never encountered or studied (extreme generalization)

## Proposed Test Formats

### Format A: Clinical ARC

Structure:
1. Present 2-3 cases with known diagnoses (analogous to ARC examples)
2. All cases share an underlying diagnostic principle (the "rule")
3. Present a test case where the same principle applies in a different clinical context
4. The test-taker must identify the principle and apply it to the test case

Example:
- Case 1: Drug-induced lupus from procainamide (autoimmune reaction to drug)
- Case 2: Drug-induced lupus from hydralazine (same mechanism, different drug)
- Test case: A new drug with similar molecular features causes unexplained joint pain, rash, and positive ANA. Diagnose and explain.

### Format B: Transfer Tasks

Structure:
1. Teach a new clinical concept through a brief module (standardizing the curriculum)
2. Test immediate application (measures skill acquisition)
3. Test application to a structurally similar but superficially different condition (measures transfer, a proxy for intelligence)

### Format C: Diagnostic Reasoning Under Constraint

Structure:
1. Present a complex case with incomplete information
2. Allow the test-taker to request specific additional information (each request has a cost)
3. Evaluate the efficiency of information gathering and the quality of reasoning at each stage

This format measures not just whether the test-taker can reach the right answer, but how intelligently she navigates the diagnostic process.

### Format D: Cross-Specialty Challenges

Structure:
1. Present a case that requires reasoning from a specialty outside the test-taker's training
2. Provide core principles from that specialty (equalizing priors)
3. Evaluate whether the test-taker can apply unfamiliar principles to reach a diagnosis

This directly measures the test-taker's ability to acquire new skills from provided information.

## Validation Requirements

A medical intelligence test must demonstrate:

1. **Construct validity**: It actually measures intelligence (generalization ability), not knowledge recall
2. **Predictive validity**: Scores predict performance on genuinely novel clinical situations
3. **Fairness**: Results are not confounded by differences in training quality or knowledge exposure
4. **Reliability**: Results are consistent across different test forms and time points
5. **Discrimination**: The test distinguishes between physicians with different levels of generalization ability

## Challenges

- Designing truly novel tasks is labor-intensive and requires constant updating (once a task becomes known, it measures recall)
- Evaluating reasoning processes requires expert judges or structured rubrics
- The relationship between test performance and real clinical outcomes is unclear
- Cultural and training differences make fair comparison across populations difficult

## Next Steps

1. Develop a prototype Clinical ARC with 20-30 tasks spanning different specialties
2. Pilot with physicians at different training levels
3. Correlate with existing measures (fluid intelligence tests, clinical performance evaluations)
4. Iterate based on item analysis and feedback

## References

Chollet, F. (2019). "On the Measure of Intelligence." arXiv:1911.01547.

Croskerry, P. (2009). "A Universal Model of Diagnostic Reasoning." Academic Medicine, 84(8), 1022-1028.

Downing, S.M. and Haladyna, T.M. (2006). "Handbook of Test Development." Lawrence Erlbaum Associates.
