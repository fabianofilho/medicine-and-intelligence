# Priors Taxonomy: Mapping Intelligence Priors to Clinical Priors

Chollet's framework insists that intelligence cannot be evaluated without specifying priors. This file maps his four core knowledge priors to their medical equivalents and proposes additional domain-specific priors for clinical reasoning.

## Chollet's Core Priors

Drawn from developmental psychology (Spelke, 2007), these are cognitive capacities present in human infants:

1. **Objectness**: The world contains discrete objects with persistence, cohesion, and boundaries
2. **Agentness**: Some objects are autonomous agents with goals and intentions
3. **Goal-directedness**: Actions are oriented toward outcomes; success and failure can be evaluated
4. **Natural number arithmetic**: Small quantities can be counted, compared, and manipulated

These are the shared priors that make fair intelligence comparison possible. Any system that possesses these priors can be compared on how efficiently it acquires new skills.

## Mapping to Medical Priors

Medical priors are not innate. They are acquired during early medical training and become the cognitive infrastructure for all subsequent clinical learning. A medical student who has internalized these priors can begin acquiring clinical skills efficiently. One who has not will struggle regardless of intelligence.

### Tier 1: Direct Mappings

| Chollet's Prior | Medical Prior | Description | Acquired When |
|----------------|--------------|-------------|---------------|
| Objectness | Anatomical entity recognition | The body contains discrete structures (organs, tissues, cells) with boundaries, spatial relationships, and persistence | Anatomy courses, first clinical year |
| Agentness | Biological agent recognition | Pathogens, immune cells, hormones, and organ systems behave as entities with apparent purposes | Microbiology, immunology, physiology |
| Goal-directedness | Homeostatic reasoning | Biological systems maintain equilibrium; deviations from setpoints indicate pathology; the body "tries" to restore balance | Physiology, pathophysiology |
| Arithmetic | Quantitative clinical reasoning | Lab values have normal ranges, doses are calculated, vital sign trends are interpreted, risk is quantified | Pharmacology, clinical rotations |

### Tier 2: Additional Medical Priors

These go beyond Chollet's four core priors but appear necessary for clinical reasoning:

**Temporal reasoning**: Diseases evolve over time. Symptom onset (acute vs chronic), progression (stable vs deteriorating), and resolution patterns (self-limited vs progressive) are diagnostic clues. A physician who cannot reason temporally cannot reason clinically.

**Causal reasoning in biological systems**: Mechanisms connect causes to effects through physiological pathways. Understanding that hypertension damages blood vessels which damages kidneys which worsens hypertension (a causal loop) is fundamental to clinical reasoning. This goes beyond simple cause-and-effect to include feedback loops, cascades, and compensatory mechanisms.

**Probabilistic reasoning under uncertainty**: Not all information is available. The physician must reason with incomplete data, weigh the likelihood of competing hypotheses, and update beliefs as new information arrives. This is Bayesian reasoning applied to clinical contexts.

**Anatomical contiguity**: Pathology spreads along anatomical boundaries and connections. A lung infection can spread to the pleural space. A blood clot in the leg can travel to the lung. Nerve damage at one level affects structures downstream. Understanding spatial and functional connectivity in the body constrains diagnostic hypotheses.

**Normality baselines**: What a healthy state looks like at different ages, sexes, and contexts. Without a model of "normal," abnormality cannot be detected. This is more than knowing reference ranges; it includes understanding developmental changes, physiological variation, and context-dependent norms.

## Prior Depth and Intelligence

The depth and quality of a physician's priors affect her intelligence (skill-acquisition efficiency):

- **Shallow priors** (knowing that hypertension causes kidney damage) enable pattern matching but not generalization
- **Deep priors** (understanding the mechanism by which elevated pressure damages glomerular capillaries) enable reasoning about novel situations (e.g., predicting that a new drug that reduces glomerular pressure might be nephroprotective, even without seeing trial data)

Intelligence is maximized when priors are deep enough to support generalization but not so specific that they only apply to known cases.

## Prior Interaction

Priors do not operate independently. Clinical intelligence emerges from the interaction of multiple priors:

**Example**: A patient presents with sudden onset (temporal reasoning) of chest pain and shortness of breath. The physician reasons:

1. Sudden onset suggests an acute event, not a chronic process (temporal prior)
2. The lungs and heart are anatomically connected through the pulmonary vasculature (anatomical contiguity prior)
3. An obstruction in the pulmonary vessels would impair gas exchange (causal reasoning prior)
4. This is consistent with a pulmonary embolism (homeostatic reasoning: the cardiovascular system is disrupted)
5. Risk factors modify the probability (probabilistic reasoning prior)

This multi-prior reasoning enables the physician to hypothesize pulmonary embolism even if she has never personally seen one. The priors generate the hypothesis; experience is not required.

## Implications for Assessment

If we know what priors are necessary for clinical intelligence, we can:

1. **Assess prior quality**: Test whether a student has internalized deep, generalizable priors rather than superficial associations
2. **Design intelligence tests**: Create tasks that require combining multiple priors to solve novel clinical problems (analogous to ARC)
3. **Target education**: Focus curriculum on building high-quality priors rather than maximizing fact coverage

## Open Questions

- Is this taxonomy complete? Are there additional core clinical priors?
- How do we measure prior depth independently of skill?
- Do different medical specialties require different prior configurations?
- Can prior quality be improved in practicing physicians, or does it solidify during training?

## References

Spelke, E.S. and Kinzler, K.D. (2007). "Core Knowledge." Developmental Science, 10(1), 89-96.

Chollet, F. (2019). "On the Measure of Intelligence." arXiv:1911.01547.
