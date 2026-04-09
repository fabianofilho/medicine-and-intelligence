# Medicine and Intelligence

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/fabianofilho/medicine-and-intelligence)](https://github.com/fabianofilho/medicine-and-intelligence/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/fabianofilho/medicine-and-intelligence)](https://github.com/fabianofilho/medicine-and-intelligence/network)

A research hub exploring the science of intelligence, not artificial intelligence as a product, but intelligence as a measurable cognitive phenomenon, and its intersection with medicine.

Intelligence here means: the rate at which a learner turns its experience and priors into new skills at valuable tasks (Chollet, 2019). This repository investigates what that definition implies for medical reasoning, clinical decision-making, and the future of diagnostic science.

---

## Why This Exists

Medicine rewards knowledge. Board exams, residency selection, clinical guidelines: all built on the assumption that more knowledge equals better physicians. But knowledge is not intelligence. A physician who memorizes 10,000 diagnoses has skill. A physician who correctly diagnoses a condition she has never encountered, from fragmentary evidence, using principled reasoning from priors, demonstrates intelligence.

Francois Chollet formalized this distinction in 2019. Intelligence is not what you know or what you can do. It is the efficiency with which you acquire new skills when facing novel tasks. Shane Legg and Marcus Hutter reached a similar conclusion from a different angle: intelligence is an agent's ability to achieve goals across a wide range of environments, especially unfamiliar ones.

Medicine is a uniquely interesting domain for studying intelligence. Physicians face novel presentations daily. They must generalize from limited cases, reason under uncertainty, and create diagnostic hypotheses for conditions they may have never seen. Rare diseases, atypical presentations, emerging pathogens: these are the clinical equivalent of Chollet's ARC tasks, situations where memorized patterns fail and only genuine generalization succeeds.

No existing framework connects formal intelligence theory (Chollet, Legg, Hutter, Hernandez-Orallo) to medical cognition. This repository aims to build that bridge: curating the foundational literature, mapping intelligence concepts to clinical reasoning, and posing the research questions that could transform how we train, evaluate, and augment physicians.

---

## Core Thesis

> A physician who memorizes 10,000 diagnoses has **skill**.
> A physician who correctly diagnoses a condition she has never seen,
> from fragmentary evidence, using principled reasoning from priors,
> demonstrates **intelligence**.

Understanding this distinction, formally, could transform how we train physicians, design clinical decision support, and evaluate medical competence.

---

## Table of Contents

### [Foundations](foundations/) : defining intelligence

- [Chollet's Framework](foundations/chollet.md) : skill vs intelligence, priors, generalization spectrum
- [Legg and Hutter: Universal Intelligence](foundations/legg-hutter.md) : formal mathematical definition
- [ARC: Abstraction and Reasoning Corpus](foundations/arc.md) : benchmark design and implications
- [Psychometrics and g-factor](foundations/psychometrics.md) : fluid vs crystallized intelligence
- [Cognitive Science of Expertise](foundations/cognitive-science.md) : dual process theory, deliberate practice
- [Algorithmic Information Theory](foundations/information-theory.md) : Kolmogorov complexity, compression

### [Papers](papers/) : curated reading by topic

- [Intelligence Theory](papers/intelligence-theory.md) : defining and measuring intelligence
- [Abstraction and Reasoning](papers/abstraction-reasoning.md) : ARC, program synthesis, analogical reasoning
- [Medical Reasoning](papers/medical-reasoning.md) : clinical reasoning, diagnostic error
- [Generalization](papers/generalization.md) : out-of-distribution, few-shot, transfer
- [Cognitive Load and Expertise](papers/cognitive-load.md) : cognitive science of medical expertise

### [The Medical Intersection](medical-intersection/) : where it gets interesting

- [Diagnostic Creativity](medical-intersection/diagnostic-creativity.md) : novel diagnosis from incomplete information
- [Clinical Reasoning as Intelligence](medical-intersection/clinical-reasoning.md) : how physicians generalize and adapt
- [Rare Diseases: The Generalization Test](medical-intersection/rare-diseases.md) : the ultimate benchmark
- [Medical Education](medical-intersection/medical-education.md) : teaching intelligence, not just knowledge
- [Open Questions](medical-intersection/open-questions.md) : what does not exist yet and could be built

### [Frameworks](frameworks/) : analytical tools

- [Skill Acquisition Rate](frameworks/skill-acquisition-rate.md) : Chollet's core metric applied to medicine
- [Priors Taxonomy](frameworks/priors-taxonomy.md) : core knowledge priors mapped to clinical priors
- [Evaluation Design](frameworks/evaluation-design.md) : intelligence tests for medical domains

### [Notes](notes/) : research log

- [Reading Log](notes/reading-log.md) : chronological paper reading with reflections
- [Ideas](notes/ideas.md) : raw connections, hypotheses, open threads

### [Resources](resources/) : people, terms, links

- [Key Authors](resources/authors.md) : researchers and their contributions
- [Glossary](resources/glossary.md) : precise definitions of key terms
- [Talks and Links](resources/links.md) : videos, blog posts, podcasts

---

## Key Definitions

**Intelligence**: The rate at which a learner turns its experience and priors into new skills at previously unseen tasks that matter (Chollet, 2019).

**Skill**: Performance on a specific task, which can result from either intelligence or memorization. High skill does not imply high intelligence.

**Generalization**: The ability to handle situations that differ from anything encountered during training or experience. Chollet distinguishes local generalization (interpolation), broad generalization (handling new tasks within a known distribution), and extreme generalization (handling tasks from entirely novel distributions).

**Priors**: Innate or acquired knowledge that constrains and guides learning. Chollet identifies four core priors: objectness, agentness, goal-directedness, and natural number arithmetic.

**Curriculum**: The sequence of experiences a learner encounters. Intelligence is meaningless without specifying the curriculum, because a learner's efficiency depends on what information was available.

**ARC (Abstraction and Reasoning Corpus)**: A benchmark designed by Chollet to measure intelligence rather than skill. Each task requires discovering a novel transformation rule from a few examples, making memorization useless.

---

## Foundational Reading

Start here, in this order:

1. Chollet, F. (2019). "On the Measure of Intelligence." arXiv:1911.01547
2. Legg, S. and Hutter, M. (2007). "Universal Intelligence: A Definition of Machine Intelligence." Minds and Machines, 17(4), 391-444
3. Legg, S. and Hutter, M. (2007). "A Collection of Definitions of Intelligence." Frontiers in Artificial Intelligence and Applications, 157
4. Hernandez-Orallo, J. (2017). "The Measure of All Minds: Evaluating Natural and Artificial Intelligence." Cambridge University Press
5. Lake, B.M., Ullman, T.D., Tenenbaum, J.B., and Gershman, S.J. (2017). "Building Machines That Learn and Think Like People." Behavioral and Brain Sciences, 40
6. Kahneman, D. (2011). "Thinking, Fast and Slow." Farrar, Straus and Giroux
7. Croskerry, P. (2009). "A Universal Model of Diagnostic Reasoning." Academic Medicine, 84(8), 1022-1028
8. Norman, G. (2005). "Research in clinical reasoning: past history and current trends." Medical Education, 39(4), 418-427
9. Ericsson, K.A. (2004). "Deliberate Practice and the Acquisition and Maintenance of Expert Performance in Medicine." Academic Medicine, 79(10), S70-S81

---

## Status

This is a living research document, updated as I read, think, and connect ideas. It is part of my PhD work at USP on the intersection of medicine and technology.

---

## License

MIT. See [LICENSE](LICENSE).
