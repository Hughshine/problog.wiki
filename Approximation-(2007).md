# Technical Summary: The ProbLog Approximation Algorithm (2007)

A summary of the approximation algorithm for the ProbLog probabilistic logic programming language, as described by De Raedt, Kimmig, and Toivonen.

## 1. Objective & Core Problem

For large ProbLog programs, finding all possible proofs for a query can lead to a **combinatorially explosive** monotone Disjunctive Normal Form (DNF) formula. Computing the exact probability of this formula is often infeasible. The objective of this algorithm is to efficiently approximate this probability.

## 2. Core Strategy: Proof Truncation and Bounded Approximation

The core strategy is to truncate the depth of the proof search. For any given query, the algorithm calculates upper and lower probability bounds based on the derivations found within this depth limit.

* Each complete derivation represents a specific conjunction of clauses that makes the query succeed.
* **The Lower Bound (`p₁`)**: Calculated from the DNF formula containing only the conjunctions from **fully completed** derivations.
* **The Upper Bound (`p₂`)**: Designed to be comprehensive, accounting for **every single derivation path** explored within the depth limit. The information from each path is included as follows:
    * If a derivation is **complete**, its exact conjunction of clauses is added to the formula.
    * If a derivation is **incomplete** (truncated), its partial conjunction is added as an **overapproximation**, assuming the remainder of the proof would have succeeded.

## 3. The `Approximate` Algorithm (The High-Level Manager)

This is the top-level controller that iteratively increases the depth limit and checks for convergence (`p₂ - p₁ <= ε`).

## 4. The `Iterate` Algorithm (The Core Recursive Worker)

This is the recursive function that explores proof paths and updates the DNF bounds according to the logic of proof truncation.

* **On Proof Success**: A complete derivation contributes its conjunction `c` to **both** the lower bound (`d₁`) and the upper bound (`d₂`).
* **On Depth Cutoff**: An incomplete derivation contributes its partial conjunction `c` **only** to the upper bound (`d₂`) as an overapproximation.

## 5. Key Optimization: The Simplified Entailment Check

This optimization is critical for the algorithm's efficiency in pruning redundant proofs (subsumption).

* **The Challenge**: A new proof `c` (a single conjunction) is redundant if it is logically entailed by the DNF formula `d` of existing proofs. `d` is not a single conjunction, but a disjunction (OR) of all individual proof conjunctions found so far (i.e., `d = p₁ ∨ p₂ ∨ ...`). The check to be performed is `(p₁ ∨ p₂ ∨ ...) |= c`.

* **The Solution: Monotonicity and Set Theory**:
    1.  **Simplifying the Check**: The logical statement `(p₁ ∨ p₂ ∨ ...) |= c` holds true if and only if at least one of the individual conjunctions `pᵢ` entails `c`. This simplifies the problem to a series of checks: `p₁ |= c`, `p₂ |= c`, etc.
    2.  **Monotonicity**: The formulas are **monotone** (they contain no negations), as a proof's success only depends on the **presence** of clauses, never on their absence.
    3.  **From Logic to Sets**: This monotone property transforms the complex logical entailment `pᵢ |= c` into a simple set-inclusion test. The check holds if and only if the set of clauses in `pᵢ` is a **subset** of the set of clauses in `c`. This allows redundant proofs to be identified and pruned with minimal overhead.
---

最初：可以处理几百条facts+rules. BDD. 发现已经mention过BDD，虽然目前problog实现中没有相关内容。