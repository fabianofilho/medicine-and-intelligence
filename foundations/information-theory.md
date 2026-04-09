# Algorithmic Information Theory

Algorithmic information theory (AIT) provides the mathematical backbone for understanding intelligence as efficient information processing. Chollet's and Legg-Hutter's frameworks both build on these ideas.

## Kolmogorov Complexity

The Kolmogorov complexity of an object (string, image, dataset) is the length of the shortest program that produces it. In essence, it measures how compressible something is.

- A string of 1000 identical characters has low Kolmogorov complexity (the program is: "print 'a' 1000 times")
- A string of 1000 random characters has high Kolmogorov complexity (the shortest program is roughly the string itself)

Why this matters for intelligence: finding patterns is compression. When a learner discovers a rule that explains data, she is compressing her experience into a shorter description. Intelligence, in this view, is the ability to find short programs that explain novel observations.

## Solomonoff Induction

Ray Solomonoff (1964) proposed a universal theory of prediction: given a sequence of observations, the best prediction is the one implied by the simplest program (lowest Kolmogorov complexity) consistent with the data.

This is formalized as: weight each possible explanation by 2^(-length), where length is the Kolmogorov complexity of the program that generates the explanation. Simpler explanations get exponentially more weight.

The medical parallel is striking: this is Occam's razor formalized. When a physician faces a set of symptoms, the simplest unifying diagnosis (the shortest "program" that explains all the data) is the most likely.

## Minimum Description Length

The Minimum Description Length (MDL) principle (Rissanen, 1978) is a practical approximation of Kolmogorov complexity:

- The best model is the one that minimizes the total description length: the length of the model plus the length of the data encoded by the model
- This balances model complexity against explanatory power
- It naturally prevents overfitting (overly complex models)

In clinical reasoning, MDL suggests that the best diagnostic hypothesis is one that explains all the patient's findings with the least additional complexity. A single diagnosis explaining five symptoms is preferable to five separate diagnoses each explaining one symptom.

## Compression as Understanding

If intelligence is efficient compression, then understanding is the act of finding structure in data. A learner who discovers a simple rule governing a complex dataset has understood something. A learner who memorizes the dataset without finding the rule has learned but not understood.

This maps to medicine:

- **Memorization**: The physician who knows that Drug X treats Condition Y but cannot explain why. She has the data but no compression.
- **Understanding**: The physician who knows the mechanism of action and can predict which related conditions Drug X might also treat. She has compressed the information into a principle.
- **Intelligence**: The physician who, encountering a novel condition, can reason from pharmacological principles to propose a treatment that has never been tried. She is generating new compressions from old ones.

## Connection to Chollet and Legg-Hutter

- **Legg-Hutter** use Kolmogorov complexity to weight environments in their universal intelligence definition. Simpler environments count more, preventing pathological edge cases from dominating the metric.
- **Chollet** argues that intelligence is the efficiency of converting experience into generalizable programs (compressions) that solve novel tasks. The better the compression, the more general the solution.
- **ARC tasks** can be understood as compression problems: find the shortest rule (program) that transforms input grids to output grids.

## References

Kolmogorov, A.N. (1965). "Three Approaches to the Quantitative Definition of Information." Problems of Information Transmission, 1(1), 1-7.

Solomonoff, R.J. (1964). "A Formal Theory of Inductive Inference." Information and Control, 7(1), 1-22.

Rissanen, J. (1978). "Modeling by Shortest Data Description." Automatica, 14(5), 465-471.

Li, M. and Vitanyi, P. (2008). "An Introduction to Kolmogorov Complexity and Its Applications." Springer.
