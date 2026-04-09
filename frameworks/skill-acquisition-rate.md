# Skill Acquisition Rate: Chollet's Core Metric Applied to Medicine

Chollet defines intelligence as skill-acquisition efficiency: how quickly and effectively a learner develops new skills at previously unseen tasks, given its priors and curriculum. This file explores how to operationalize this metric for medical contexts.

## The Metric

In Chollet's formulation:

```
Intelligence = f(skill_acquired, priors, curriculum, generalization_difficulty)
```

A more intelligent learner reaches the same skill level with less experience (fewer cases, less study time, fewer repetitions), all else being equal.

The crucial "all else being equal" means controlling for:

- **Priors**: What the learner already knows (medical school training, prior clinical experience)
- **Curriculum**: What learning opportunities were available (case mix, teaching quality, feedback)
- **Generalization difficulty**: How different the test tasks are from the training experience

## Measuring Skill Acquisition Rate in Medicine

### Approach 1: Learning Curve Analysis

Track a physician's diagnostic accuracy on a new clinical domain over time:

1. Identify a clinical domain the physician has not been trained in (e.g., a subspecialty outside her expertise)
2. Present cases from that domain in sequence, with feedback after each case
3. Plot accuracy as a function of cases seen
4. The slope of this curve is the skill acquisition rate

A steeper curve (faster improvement) indicates higher clinical intelligence.

**Controls needed**: All physicians in the comparison must start with equivalent priors (same training level) and receive the same curriculum (same cases in the same order).

### Approach 2: Transfer Testing

After a physician learns a new condition or principle:

1. Present the learning material (cases, explanations, mechanisms)
2. Test on the taught condition (measures skill acquisition)
3. Test on a structurally similar but superficially different condition (measures transfer, a stronger indicator of intelligence)

The gap between taught-condition performance and transfer-condition performance reveals how well the learner generalized the underlying principle.

### Approach 3: Few-Shot Clinical Reasoning

Inspired by few-shot learning in cognitive science:

1. Present 2-3 cases of a condition the physician has never seen, with diagnoses revealed
2. Present a new case of the same condition (or a structurally related condition) without the diagnosis
3. Measure whether the physician can diagnose the new case

This is the closest medical analogue to ARC tasks. It directly measures the efficiency of turning a few examples into a new diagnostic skill.

## Confounding Factors

Measuring clinical intelligence is harder than measuring general intelligence because:

- **Prior variation**: Physicians have vastly different prior knowledge and experience, making fair comparison difficult
- **Curriculum effects**: The quality of medical education varies enormously
- **Motivation**: Performance on test cases may not reflect real clinical reasoning
- **Domain specificity**: Intelligence may vary across clinical domains for the same physician
- **Case complexity**: Not all cases require the same level of generalization

## Proposed Study Design

A rigorous study of clinical skill acquisition rate:

**Participants**: Physicians at the same training level (e.g., PGY-3 residents in internal medicine)

**Phase 1 (baseline)**: Administer a standard fluid intelligence test (e.g., Raven's Progressive Matrices) and a medical knowledge assessment

**Phase 2 (learning)**: Present a structured curriculum on an unfamiliar clinical domain (e.g., tropical medicine for physicians in temperate climates). Track diagnostic accuracy across 20 cases with feedback.

**Phase 3 (transfer)**: Present cases from a related but untrained domain (e.g., parasitology for physicians trained on tropical infections) to measure generalization.

**Phase 4 (follow-up)**: Re-test after 3 months to measure retention.

**Analysis**: Correlate skill acquisition rate (Phase 2 slope), transfer performance (Phase 3), and retention (Phase 4) with fluid intelligence scores (Phase 1). Control for baseline medical knowledge.

**Prediction**: Fluid intelligence scores will predict skill acquisition rate and transfer performance, even after controlling for medical knowledge.

## Practical Applications

If clinical skill acquisition rate can be reliably measured, it could be used for:

- **Residency selection**: Identifying applicants who will learn fastest, not just those who currently know the most
- **Curriculum design**: Testing whether educational innovations actually improve intelligence (learning rate) or just improve knowledge (test scores)
- **Clinical team composition**: Ensuring that clinical teams include members with high generalization ability for handling novel cases
- **Continuing education**: Designing lifelong learning programs that maintain intelligence, not just update knowledge

## References

Chollet, F. (2019). "On the Measure of Intelligence." arXiv:1911.01547.

Ericsson, K.A. (2004). "Deliberate Practice and the Acquisition and Maintenance of Expert Performance in Medicine." Academic Medicine, 79(10), S70-S81.
