# Open Questions: What Does Not Exist Yet

This is the frontier. These are research questions at the intersection of intelligence theory and medicine that, to my knowledge, no one has systematically addressed. Each question represents an opportunity for original research.

---

## 1. Can We Build a Medical ARC?

Chollet's ARC benchmark tests intelligence by presenting tasks that require discovering novel rules from a few examples. Could we design an analogous benchmark for medical reasoning?

A Medical ARC would need to:

- Present clinical scenarios that cannot be solved by recalling known diagnoses
- Provide 2-3 analogous cases as "training examples" for each task
- Require the test-taker to abstract a diagnostic principle and apply it to a novel case
- Be solvable by any physician with basic clinical priors, regardless of specialty
- Make memorization of specific conditions useless

Possible design: present cases of ultra-rare conditions where the physician has never seen the specific diagnosis but must reason from physiological principles and the provided analogies to reach the correct answer.

The challenge: unlike ARC's grid transformations, clinical reasoning involves noisy, ambiguous, high-dimensional data. Designing tasks with clean "correct answers" while preserving clinical realism is non-trivial.

---

## 2. What Are the Core Knowledge Priors of Medicine?

Chollet identifies four core priors for general intelligence (objectness, agentness, goal-directedness, arithmetic). What are the equivalent priors for clinical reasoning?

Proposed medical core priors:

| Chollet's Prior | Medical Equivalent | Description |
|----------------|-------------------|-------------|
| Objectness | Anatomical entity recognition | The body contains discrete structures with boundaries, persistence, and spatial relationships |
| Agentness | Biological agent recognition | Pathogens, immune cells, and organ systems behave as agents with apparent goals |
| Goal-directedness | Homeostatic reasoning | Biological systems maintain equilibrium; deviations indicate pathology |
| Arithmetic | Quantitative clinical reasoning | Lab values, doses, vital signs can be counted, compared, and their trends interpreted |

Additional proposed priors specific to medicine:

- **Temporal reasoning**: Diseases evolve over time; symptom onset, progression, and resolution follow patterns
- **Causal reasoning in biological systems**: Mechanisms connect causes to effects through physiological pathways
- **Probabilistic reasoning under uncertainty**: Not all information is available; reasoning must accommodate missing data
- **Anatomical contiguity**: Pathology spreads along anatomical boundaries and connections

Research needed: Are these priors sufficient? Are they truly "core" (required for all clinical reasoning) or domain-specific (only needed in certain specialties)?

---

## 3. How Do We Measure Clinical Intelligence vs Clinical Skill?

Current medical evaluation instruments (board exams, OSCEs, case-based assessments) overwhelmingly measure skill: can you recall the right diagnosis, apply the right protocol, perform the right procedure?

No existing instrument systematically measures clinical intelligence: how efficiently does a physician acquire new diagnostic abilities when facing unfamiliar situations?

Research directions:

- **Longitudinal skill-acquisition tracking**: Present physicians with unfamiliar case types over time and measure how quickly they develop competence. Faster acquisition = higher intelligence.
- **Transfer tasks**: After learning about a new condition in one context, test whether the physician can apply the underlying principle to a different but structurally similar condition.
- **Generalization gradients**: Present cases at increasing distances from the physician's training experience and measure where performance breaks down.

The practical challenge: this requires repeated testing over time, unlike current one-shot examinations.

---

## 4. Could Intelligence-Oriented Education Outperform Knowledge-Oriented Education?

Medical education currently optimizes for knowledge coverage: students must learn (and recall) an enormous body of facts. What if education instead optimized for intelligence, the rate at which students acquire new clinical skills?

Hypotheses to test:

- Students trained on diverse, novel case presentations (emphasizing generalization) may develop better diagnostic reasoning than students trained on comprehensive, systematic coverage (emphasizing recall)
- Teaching "how to learn new diagnoses" may be more valuable than teaching specific diagnoses, especially for rare conditions
- Structured reflection and metacognitive training may improve skill-acquisition efficiency more than additional content exposure
- Interleaved practice (mixing conditions that must be discriminated) may develop intelligence more effectively than blocked practice (studying one condition at a time)

This is testable. A controlled study comparing knowledge-oriented and intelligence-oriented curricula on novel case performance would be informative.

---

## 5. What Would Intelligence-Augmenting Clinical Tools Look Like?

Current clinical decision support replaces physician reasoning: the system takes in data and outputs a diagnosis or recommendation. What would a tool that augments physician intelligence look like?

Design principles for intelligence-augmenting tools:

- **Provide relevant analogies, not answers**: Instead of "the diagnosis is X," the tool presents similar cases the physician has not seen, letting her abstract the pattern herself
- **Expand the prior space**: The tool surfaces relevant physiological principles, epidemiological data, or case reports that the physician may not have encountered, expanding her available priors
- **Scaffold generalization**: The tool highlights structural similarities between the current case and cases from different domains, facilitating analogical reasoning
- **Support metacognition**: The tool flags when the current case deviates significantly from common patterns, prompting the physician to engage System 2 reasoning

The key distinction: the tool does not diagnose. It makes the physician more intelligent by enriching her priors and highlighting opportunities for generalization.

---

## 6. Rare Diseases as Intelligence Benchmarks

There are over 7,000 known rare diseases, most of which a typical physician will never encounter. When a physician faces a rare disease for the first time, she cannot rely on pattern recognition. She must reason from principles.

This makes rare disease diagnosis a natural benchmark for clinical intelligence:

- The physician has no prior exposure to the specific condition
- She must generalize from her training and the available clinical data
- Success depends on the quality of her priors and her generalization efficiency
- Memorization is useless (no one memorizes 7,000 rare diseases)

Research questions:

- What distinguishes physicians who successfully diagnose rare diseases on first encounter from those who do not?
- Is rare disease diagnostic success predicted by measures of fluid intelligence?
- Could training on rare disease reasoning (as generalization practice) improve diagnostic performance on common conditions seen in unusual presentations?

---

## 7. The Relationship Between Medical Intelligence and Clinical Error

If intelligence is the ability to handle novel situations, and cognitive errors occur primarily when System 1 fails on novelty, then clinical intelligence should predict clinical error rates in specific situations.

Hypothesis: physicians with higher generalization ability (clinical intelligence) make fewer errors on atypical presentations, even if their error rates on typical presentations are similar to less intelligent but equally skilled colleagues.

This is testable: measure physicians' performance on novel case types (clinical intelligence) and correlate with diagnostic error rates on atypical presentations of common conditions.

---

## 8. Cross-Domain Intelligence Transfer in Medicine

If intelligence is truly general (the g-factor argument from psychometrics), then a physician's intelligence should manifest across specialties. A highly intelligent internist should acquire dermatological diagnostic skills faster than a less intelligent one, even if both start from zero dermatological knowledge.

But if clinical intelligence is substantially domain-specific, then generalization ability in one specialty may not predict generalization ability in another.

Research needed: longitudinal studies tracking physicians' skill-acquisition rates across multiple unfamiliar clinical domains.

---

## Summary

These questions share a common structure: they take a concept from intelligence theory (skill-acquisition efficiency, priors, generalization, compression) and ask what it implies for a specific aspect of medicine (education, evaluation, tools, error). Answering them requires collaboration between intelligence researchers and medical educators, a bridge that this repository aims to build.
