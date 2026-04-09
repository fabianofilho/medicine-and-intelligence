# Papers: Abstraction and Reasoning

Papers on abstraction, analogical reasoning, program synthesis, and concept learning. These address the mechanisms by which intelligence operates.

---

## Abstraction and Analogy

**Hofstadter, D. and Sander, E. (2013). "Surfaces and Essences: Analogy as the Fuel and Fire of Thinking." Basic Books.**

Argues that analogy is not a peripheral cognitive ability but the core mechanism of all thought. Every concept we have is built from analogies. Relevant because clinical reasoning often depends on recognizing deep structural similarities between superficially different cases.

**Mitchell, M. (2021). "Abstraction and Analogy-Making in Artificial Intelligence." Annals of the New York Academy of Sciences, 1505(1), 79-101.**

Reviews the history and current state of analogy-making in AI. Shows that this remains one of the hardest problems, despite advances in other areas. Connects to Chollet's emphasis on abstraction as the core of intelligence.

**Gentner, D. (1983). "Structure-Mapping: A Theoretical Framework for Analogy." Cognitive Science, 7(2), 155-170.**

The foundational theory of analogical reasoning. Proposes that analogy involves mapping relational structures (not surface features) between domains. Directly relevant to how physicians reason by analogy between known and novel conditions.

---

## Program Synthesis and ARC

**Johnson, A., Vong, W.K., Lake, B.M., and Gureckis, T.M. (2021). "Fast and Slow Learning of Recurrent Independent Mechanisms." ICLR 2021.**

Explores modular learning architectures that can quickly adapt to novel tasks. Relevant to ARC-style challenges and to understanding how learners can rapidly acquire new skills.

**Ellis, K., Wong, C., Nye, M., Sable-Meyer, M., Morales, L., Hewitt, L., Cary, L., Solar-Lezama, A., and Tenenbaum, J.B. (2021). "DreamCoder: Learning to Code by Writing Programs." PLDI 2021.**

A system that learns to write programs by building a library of reusable abstractions. Relevant because it demonstrates how intelligence (in the Chollet sense) might work: building compressed representations that transfer to novel tasks.

**Xu, Y., Khalil, E.B., and Sanner, S. (2023). "Graph-Based Representation for Solving Abstract Reasoning Tasks." NeurIPS 2023 Workshop.**

Explores structured representations for ARC tasks. Shows that the right representation matters more than the amount of data, supporting Chollet's argument about priors.

---

## Concept Learning

**Lake, B.M., Salakhutdinov, R., and Tenenbaum, J.B. (2015). "Human-level concept learning through probabilistic program induction." Science, 350(6266), 1332-1338.**

Demonstrates that human-like concept learning (from one or few examples) can be achieved through probabilistic programs. Characters can be learned from a single example, unlike deep learning which requires thousands. This is skill acquisition efficiency in action.

**Tenenbaum, J.B., Kemp, C., Griffiths, T.L., and Goodman, N.D. (2011). "How to Grow a Mind: Statistics, Structure, and Abstraction." Science, 331(6022), 1279-1285.**

Proposes that human learning combines statistical inference with structured representations (graph grammars, causal models). Explains how humans can learn so much from so little data.

---

## Compositionality and Systematicity

**Fodor, J.A. and Pylyshyn, Z.W. (1988). "Connectionism and Cognitive Architecture: A Critical Analysis." Cognition, 28(1-2), 3-71.**

The classic argument that intelligence requires systematic, compositional representations. A system that understands "John loves Mary" should automatically understand "Mary loves John." Current neural networks often fail this test.

**Marcus, G. (2003). "The Algebraic Mind: Integrating Connectionism and Cognitive Science." MIT Press.**

Argues that intelligence requires algebraic (variable-binding) operations, not just statistical associations. Relevant because clinical reasoning often requires compositional logic: if A causes B and B causes C, then A may cause C.
