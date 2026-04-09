# Legg and Hutter: Universal Intelligence

Shane Legg and Marcus Hutter's work on universal intelligence provides the formal mathematical foundation for defining intelligence. Their approach complements Chollet's framework by offering a rigorous, environment-agnostic definition.

## The Survey: 70+ Definitions

In their 2007 paper "A Collection of Definitions of Intelligence," Legg and Hutter surveyed over 70 definitions of intelligence from psychology, AI, and cognitive science. They identified recurring themes:

- Intelligence involves learning and adaptation
- Intelligence involves dealing with new situations
- Intelligence involves achieving goals across diverse environments
- Intelligence is not task-specific but general

From these common threads, they distilled a single informal definition:

> "Intelligence measures an agent's ability to achieve goals in a wide range of environments."

## The Formal Definition

In "Universal Intelligence: A Definition of Machine Intelligence" (2007), they formalized this as a mathematical expression. The universal intelligence of an agent is the expected performance of that agent across all computable environments, weighted by the simplicity (Kolmogorov complexity) of each environment.

In essence:

- More intelligent agents perform well across more environments
- Simpler environments count more (this prevents gaming the metric with pathological environments)
- The definition is fully general: it applies to humans, animals, machines, or any other system

## AIXI: The Theoretically Optimal Agent

Hutter's AIXI framework describes a theoretically perfect intelligent agent. AIXI:

- Maintains a model of all computable environments weighted by simplicity
- At each step, chooses the action that maximizes expected future reward
- Is provably optimal in a well-defined mathematical sense
- Is incomputable (requires infinite resources), serving as an upper bound rather than a practical system

AIXI is important not as something to build, but as a formal reference point. It tells us what perfect intelligence looks like in theory, which helps us understand how far any real system is from that ideal.

## Relationship to Chollet's Framework

Chollet built on Legg-Hutter but added crucial refinements:

| Aspect | Legg-Hutter | Chollet |
|--------|------------|---------|
| Scope | All computable environments | Humanly-relevant tasks |
| Priors | Not specified | Four core knowledge priors |
| Curriculum | Not specified | Explicitly accounted for |
| Metric | Expected reward across environments | Skill-acquisition efficiency |
| Practicality | Theoretical (incomputable) | Practical (ARC benchmark) |

The key difference: Legg-Hutter defines intelligence in the abstract. Chollet makes it measurable for systems that share human priors.

## Relevance to Medicine

The Legg-Hutter framework matters for medicine in two ways:

1. **Generality as a virtue**: A physician who performs well across diverse clinical environments (different specialties, patient populations, resource settings) demonstrates higher intelligence by this definition than one who excels in a narrow domain.

2. **Simplicity weighting**: The Kolmogorov complexity weighting suggests that intelligence is most evident when handling common, simple problems in novel ways, not just exotic edge cases. A physician who finds an elegant solution to a common presentation seen from a new angle may be demonstrating more intelligence than one who memorizes a rare diagnosis.

## References

Legg, S. and Hutter, M. (2007). "Universal Intelligence: A Definition of Machine Intelligence." Minds and Machines, 17(4), 391-444.

Legg, S. and Hutter, M. (2007). "A Collection of Definitions of Intelligence." Frontiers in Artificial Intelligence and Applications, 157, 17-24.

Hutter, M. (2005). "Universal Artificial Intelligence: Sequential Decisions Based on Algorithmic Probability." Springer.
