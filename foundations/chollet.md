# Chollet's Framework: On the Measure of Intelligence

Francois Chollet's 2019 paper "On the Measure of Intelligence" is the most rigorous modern attempt to define what intelligence actually is and how to measure it. This document summarizes the core arguments and their implications for medicine.

## The Central Problem

Most AI benchmarks (ImageNet, SuperGLUE, MMLU) measure **skill**: performance on a specific task. A system that memorizes every possible answer scores perfectly but demonstrates zero intelligence. Chollet argues that intelligence and skill are fundamentally different things, and that conflating them has distorted the entire field.

## Intelligence Defined

> "The intelligence of a system is a measure of its skill-acquisition efficiency over a scope of tasks, with respect to priors, experience, and generalization difficulty."

In plain language: intelligence is how quickly and efficiently you can learn to do new things you have never seen before, given what you already know.

Key components:

- **Skill**: Performance on a specific task. Can result from intelligence, memorization, or brute-force search. High skill does not imply high intelligence.
- **Intelligence**: The rate of skill acquisition on novel tasks. A system that reaches the same skill level with less experience is more intelligent.
- **Priors**: What the learner starts with. You cannot evaluate intelligence without accounting for priors, because a learner with more relevant prior knowledge needs less experience.
- **Curriculum**: The sequence of experiences. Intelligence is relative to what information was available.
- **Generalization difficulty**: How different the test tasks are from anything in the training experience.

## The Generalization Spectrum

Chollet defines a spectrum of generalization:

1. **No generalization**: Memorization. The system can only reproduce what it has seen.
2. **Local generalization (robustness)**: Handling small variations of known inputs. Most ML systems operate here.
3. **Broad generalization**: Handling new tasks within a known distribution. Transfer learning operates here.
4. **Extreme generalization**: Handling tasks from entirely novel distributions. This is what intelligence enables.

The further right on this spectrum a system can perform, the more intelligent it is. Current AI systems rarely go beyond local generalization. Humans routinely achieve extreme generalization.

## Core Knowledge Priors

Chollet draws on developmental psychology (Spelke, 2007) to identify four innate priors that human learners start with:

1. **Objectness**: The world contains discrete objects with persistence, cohesion, and boundaries.
2. **Agentness**: Some objects are agents with goals, intentions, and autonomous behavior.
3. **Goal-directedness**: Actions are oriented toward goals; outcomes can be evaluated against intentions.
4. **Natural number arithmetic**: Small quantities can be counted, compared, and manipulated.

These priors are not learned. They are the cognitive infrastructure on which all learning is built. Any fair comparison of intelligence must account for shared priors.

### Medical Parallels

These priors have direct medical analogues:

- **Objectness** maps to anatomical entity recognition: the body contains discrete structures with boundaries and persistence.
- **Agentness** maps to understanding biological agents: pathogens, immune cells, and other entities that act with apparent purpose.
- **Goal-directedness** maps to homeostasis: biological systems are oriented toward equilibrium, and deviations signal pathology.
- **Arithmetic** maps to quantitative clinical reasoning: dose calculations, lab value interpretation, risk scores.

These medical priors are not innate but are acquired early in medical training and function as the foundation for all subsequent clinical learning.

## The ARC Benchmark

To operationalize his definition, Chollet designed the Abstraction and Reasoning Corpus (ARC). Each ARC task:

- Presents a few input-output grid pairs as examples
- Requires discovering the underlying transformation rule
- Tests on a new input that requires applying the discovered rule
- Cannot be solved by memorization (each task has a unique rule)
- Assumes only the four core knowledge priors

ARC is designed so that any human with basic cognitive abilities can solve the tasks, but systems that rely on memorization or narrow pattern-matching cannot.

## Implications for Medicine

Chollet's framework suggests several provocative questions for medicine:

1. **Medical board exams measure skill, not intelligence.** They test recall of known diagnoses and treatment protocols. A physician who scores perfectly may have memorized everything but may fail when facing a genuinely novel presentation.

2. **Clinical intelligence is measurable.** If we can define the priors, curriculum, and task novelty, we can in principle measure a physician's skill-acquisition efficiency, their clinical intelligence.

3. **Education could optimize for intelligence.** Instead of maximizing knowledge coverage, medical education could focus on developing the ability to generalize from limited information.

4. **Decision support could augment intelligence.** Instead of replacing physician reasoning with AI predictions, tools could be designed to extend the physician's generalization ability by providing relevant priors and analogies.

## Key Quotes

"Skill is merely the output of the process of intelligence."

"A general AI system should be defined not by what it can do, but by how efficiently it can learn to do new things."

"The measure of intelligence is not the breadth of skills, but the efficiency of skill acquisition."

## Reference

Chollet, F. (2019). "On the Measure of Intelligence." arXiv:1911.01547
