# Discrete Mathematics, Probability, Statistics and Cryptographic Mathematics

## Logic and sets

Propositional logic uses statements and connectives: NOT, AND, OR, XOR, implication and equivalence. Truth tables formalise expressions. Predicates describe properties of elements; quantifiers include universal (for all) and existential (there exists). Learn De Morgan's laws and implication equivalences because they appear in access-control conditions and formal verification.

Set operations: union, intersection, difference, complement, subset and Cartesian product. Relations can be reflexive, symmetric, transitive and antisymmetric. Functions map domain elements to codomain elements; injective, surjective and bijective mappings matter in cryptographic reasoning.

## Proof and counting

Learn direct proof, contradiction, contrapositive and induction. Counting includes permutations, combinations, product/sum rules and inclusion-exclusion. Combinatorics helps reason about password search spaces, key sizes and collision probabilities.

## Modular arithmetic

For integers a,b and modulus n, `a ≡ b (mod n)` when n divides a-b. Addition, subtraction and multiplication can be performed modulo n. A multiplicative inverse exists modulo n when gcd(a,n)=1. The extended Euclidean algorithm finds inverses. Modular exponentiation is efficient using repeated squaring.

Cryptography uses prime numbers, finite fields, groups and modular arithmetic. This note introduces the mathematics; it is not a cryptographic implementation guide.

## Probability

Probability ranges from 0 to 1. Conditional probability is P(A|B)=P(A∩B)/P(B) when P(B)>0. Bayes' theorem updates beliefs with evidence. Independence means P(A∩B)=P(A)P(B). Random variables have distributions, expectation and variance.

Security applications: false-positive rates, false-negative rates, threat detection, password entropy, collision probability, sampling and risk estimation. A rare event can still matter when impact is severe.

## Statistics

Learn mean, median, mode, variance, standard deviation, percentiles, distributions, confidence intervals, hypothesis testing, correlation and regression. Correlation does not imply causation. Sampling bias, missing telemetry, base-rate neglect and multiple comparisons can mislead security analytics.

## Entropy and password space

If a secret is uniformly selected from N possibilities, entropy is log2(N) bits. Human-chosen passwords are not uniformly random; real guessing order is shaped by common patterns and leaked-password dictionaries. Length, uniqueness, rate limits, MFA, password hashing and breach detection are more useful than simple complexity rules alone.

## Statistics in detection

A detection threshold trades false positives against false negatives. Precision = TP/(TP+FP); recall = TP/(TP+FN); specificity = TN/(TN+FP). Base rate matters: even a detector with good sensitivity/specificity can produce many false positives if malicious events are very rare. Evaluate with representative, time-separated data and account for adversarial adaptation.

## Numerical computing caution

Floating-point numbers have finite precision; do not compare floats for exact equality without understanding representation. Cryptographic code should use vetted integer/field libraries and constant-time operations where required, not ad hoc floating-point arithmetic.
