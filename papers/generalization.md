# Papers: Generalization

Papers on out-of-distribution performance, few-shot learning, transfer, and inductive biases. These address the core mechanism of intelligence: the ability to handle novel situations.

---

## Inductive Biases and Priors

**Goyal, A. and Bengio, Y. (2022). "Inductive Biases for Deep Learning of Higher-Level Cognition." Annals of the New York Academy of Sciences, 1517(1), 167-180.**

Argues that specific inductive biases (modularity, sparsity, causality) are needed for systems to achieve human-like generalization. Without the right biases, no amount of data produces genuine understanding.

**Mitchell, T.M. (1980). "The Need for Biases in Learning Generalizations." CBM-TR-117, Rutgers University.**

The classic argument that learning without biases is impossible. Every learner must make assumptions (priors) to generalize beyond its training data. This is the theoretical foundation for Chollet's emphasis on priors.

---

## Few-Shot and Meta-Learning

**Lake, B.M., Salakhutdinov, R., and Tenenbaum, J.B. (2015). "Human-level concept learning through probabilistic program induction." Science, 350(6266), 1332-1338.**

Shows that humans learn new concepts from one or few examples by building structured probabilistic programs. This is intelligence in action: rapid skill acquisition from minimal data.

**Finn, C., Abbeel, P., and Levine, S. (2017). "Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks." ICML 2017.**

Introduces MAML, a meta-learning algorithm that optimizes for fast adaptation to new tasks. Relevant as a computational model of what intelligence might look like: a system tuned for rapid skill acquisition rather than high performance on a fixed task.

---

## Out-of-Distribution Generalization

**Bengio, Y., Deleu, T., Rahaman, N., et al. (2020). "A Meta-Transfer Objective for Learning to Disentangle Causal Mechanisms." ICLR 2020.**

Proposes learning causal mechanisms that transfer across distributions. Relevant because clinical intelligence requires reasoning about causes (pathophysiology), not just correlations (symptom patterns).

**Arjovsky, M., Bottou, L., Gulczynski, I., and Lopez-Paz, D. (2019). "Invariant Risk Minimization." arXiv:1907.02893.**

Proposes learning representations that are invariant across environments. The medical parallel: a physician's diagnostic reasoning should work across different patient populations, hospitals, and clinical contexts.

---

## Transfer Learning and Compositionality

**Baxter, J. (2000). "A Model of Inductive Bias Learning." Journal of Artificial Intelligence Research, 12, 149-198.**

Formalizes how a learner can learn to learn: by extracting shared structure across multiple tasks. This is directly relevant to how physicians build transferable clinical reasoning from diverse case experience.

**Andreas, J., Klein, D., and Levine, S. (2016). "Modular Multitask Reinforcement Learning with Policy Sketches." ICML 2017.**

Shows that decomposing tasks into reusable modules enables better generalization. The medical analogy: physicians decompose complex clinical problems into sub-problems (differential diagnosis, risk stratification, treatment selection) and apply learned modules to each.

---

## Causal Reasoning

**Pearl, J. (2009). "Causality: Models, Reasoning, and Inference." 2nd edition. Cambridge University Press.**

The foundational work on causal reasoning. Distinguishes correlation from causation and provides formal tools for causal inference. Critical for medicine because pathophysiological reasoning is fundamentally causal.

**Scholkopf, B. (2022). "Causality for Machine Learning." Probabilistic and Causal Inference: The Works of Judea Pearl.**

Argues that causal reasoning is essential for genuine generalization. Systems that learn only correlations fail when the data distribution shifts. Physicians who understand causal mechanisms can adapt to novel situations; those who only know correlations cannot.
