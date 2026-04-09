# ARC: Abstraction and Reasoning Corpus

The Abstraction and Reasoning Corpus (ARC) is a benchmark designed by Francois Chollet to measure intelligence rather than skill. It operationalizes his definition of intelligence as skill-acquisition efficiency on novel tasks.

## Design Principles

ARC was designed with specific constraints that make it fundamentally different from typical benchmarks:

1. **Novel rules**: Each task uses a unique transformation rule. There is no training set of rules to memorize.
2. **Few examples**: Each task provides only 2-3 input-output pairs as demonstrations, then one test input.
3. **Core knowledge priors only**: Tasks are solvable by any human with basic cognitive abilities (objectness, agentness, goal-directedness, arithmetic). No specialized knowledge required.
4. **No shortcut solutions**: The diversity of rules prevents statistical pattern-matching from succeeding.

## How It Works

A typical ARC task:

1. You see 2-3 grids showing an input and its corresponding output
2. You must figure out the rule that transforms input to output
3. You apply that rule to a new test input to produce the correct output

The rules involve operations like: rotating objects, filling enclosed regions, extending patterns, reflecting shapes, counting and replicating, identifying symmetries, and many others. Each rule is unique to its task.

## Why It Matters

ARC exposes the difference between intelligence and memorization:

- A system that has memorized millions of patterns fails on ARC because each rule is novel
- A system with genuine abstraction and reasoning ability succeeds because it can discover new rules from a few examples
- Human performance on ARC is high (around 80-85%), while the best AI systems still struggle significantly

This is precisely the kind of test that reveals whether a system can generalize from priors and limited experience, Chollet's definition of intelligence.

## The ARC Prize

The ARC Prize Foundation (launched 2024) offers a significant prize for systems that can match human performance on ARC. As of early 2026, no system has achieved this. The best approaches combine:

- Program synthesis (generating candidate programs that transform inputs to outputs)
- Search over a domain-specific language of grid transformations
- Neural-guided search to prune the program space

Notably, large language models perform poorly on ARC despite their vast training data, reinforcing Chollet's argument that scale and memorization do not produce intelligence.

## Medical Analogy

ARC tasks are structurally similar to a specific type of clinical challenge:

**ARC task**: Given 2-3 examples of input-output pairs, discover the rule and apply it to a new input.

**Clinical analogy**: Given 2-3 case presentations with known diagnoses, identify the diagnostic pattern and apply it to a new patient with a previously unseen presentation.

The physician who can do this is not recalling a memorized diagnosis. She is abstracting a pattern from limited examples and applying it to a novel situation. This is clinical intelligence in Chollet's sense.

A "Medical ARC" would present cases where:

- The diagnosis cannot be found in textbooks (novel or ultra-rare conditions)
- Only a few analogous cases exist as reference
- The correct answer requires abstracting a principle from the examples and applying it creatively
- Memorization of known diagnoses is insufficient

## Limitations

ARC is not perfect:

- Grid-based tasks are a narrow domain; intelligence in other domains may require different priors
- The difficulty gradient is not perfectly calibrated
- Some tasks may have multiple valid solutions that the evaluation does not accept

Despite these limitations, ARC remains the best available benchmark for measuring general intelligence as distinct from skill.

## References

Chollet, F. (2019). "On the Measure of Intelligence." arXiv:1911.01547

ARC Prize Foundation (2024). arcprize.org
