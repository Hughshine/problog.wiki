Forward compilation in problog is not on-demand, i.e., building formulas and wmc are not fused together.

For the breaking cycle pipeline... Only transform the derivation graph to an equivalent acyclic graph, so that no fixpoint computation is needed, all node only need to build dd once. However, building formulas and wmc are still separated.

Which means, problog is not "on-demand" at all.

The choice of the two pipelines are conceptually doing a space-time trade-off. Space becomes more iterations. There should be something in between. However, how is the acyclic graph's size comparing to the bdd size? Kind of questioning which one is more favorable for problog's computation.  

---

### Summary of ProbLog's Computational Pipelines

ProbLog’s architecture for probabilistic inference is built upon a **staged pipeline**, where the compilation of a logic program into a circuit representation is strictly separated from the final probability evaluation. This design leads to a longer lifetime for the compiled decision diagrams. The system offers two primary compilation paths that diverge after an initial, common grounding phase. The main difference between them is how they handle cycles in the derivation graph, representing a classic **space-time tradeoff**.

---

### 1. The Common Grounding Phase

Both pipelines begin with the same initial step:

* **Grounding**: The input ProbLog program, which may contain variables and recursive rules, is first grounded. This process creates a propositional `LogicFormula` object. This object is a direct, in-memory representation of the program's derivation graph. If the original program contained recursive rules, this `LogicFormula` graph will contain corresponding cycles.

At this point, the two pipelines diverge.

---

### 2. Divergence: A Trade-off in Handling Cycles

#### A. The Forward Compilation Path

This path works directly on the potentially cyclic graph using a fixed-point iteration approach.

* **Strategy**: This method avoids modifying the graph structure. Instead, it computes the BDD/SDD for every node by iterating until the formulas converge.
* **Mechanism**:
    1.  The `ForwardEvaluator` is initialized with the cyclic `LogicFormula`.
    2.  Its `initialize()` method calls **`ForwardInference.build_dd()`**, which repeatedly executes `build_stratum` and `build_iteration`.
    3.  This iterative process updates the BDD/SDD for each node based on the results from the previous iteration. For nodes within a cycle, their formulas are re-computed in each iteration until they stabilize and no longer change. This is known as reaching a **fixed point**.
* **Trade-off**: This is a **time-for-space** approach. It saves the memory that would be required to unroll the cycles but spends computational time on iteration to ensure convergence. The BDD/SDD for every node is held in memory simultaneously.

#### B. The Knowledge Compilation Path (with Cycle-Breaking)

This path pre-processes the graph to eliminate cycles before compilation.

* **Strategy**: This method transforms the cyclic graph into an equivalent Directed Acyclic Graph (DAG) first, which simplifies the subsequent compilation step.
* **Mechanism**:
    1.  The system's transform pipeline is triggered, invoking **`cycles.py: break_cycles()`** via the `@transform(LogicFormula, LogicDAG)` decorator.
    2.  This function traverses the `LogicFormula` and reconstructs it as a new `LogicDAG` object. When it detects a cycle (by tracking ancestor nodes), it prunes the recursive path.
    3.  This process may introduce new auxiliary nodes and can result in a larger, but acyclic, graph.
* **Trade-off**: This is a **space-for-time** approach. It potentially uses more memory to create the unrolled, acyclic `LogicDAG` but saves computational time by eliminating the need for a fixed-point iteration. The compilation can then be done with a simpler, non-iterative recursive algorithm.

---

### 3. The Compilation Stage

After the graph is prepared (either left cyclic or made acyclic), the core compilation into a decision diagram occurs.

* **Semantic Equivalence**: The original `LogicFormula` and the transformed `LogicDAG` are semantically equivalent. Therefore, the decision diagrams compiled from them for any given query are also logically equivalent, though their internal structure may differ.
* **Compilation as a "Library"**: The function **`dd_formula.py: build_dd()`** is called on the prepared graph (`LogicDAG`). This function performs a bottom-up, cached compilation of **every node** in the graph. The resulting `SDD` object is not a single large formula but rather a **pre-compiled component library**, where each node from the logic graph has a corresponding, ready-to-use SDD node.

---

### 4. The Final Evaluation Stage

This final stage is strictly separated from compilation and is identical for both pipelines.

1.  **Lookup**: The evaluator (`SDDEvaluator` or `DDEvaluator`) is asked for the probability of a specific query. It looks up the pre-compiled DD for that query node using **`DD.get_inode(index)`**.
2.  **Conditioning**: It retrieves the pre-compiled DD for the evidence and combines it with the query's DD using a fast **`conjoin`** operation.
3.  **WMC**: It performs a **Weighted Model Count (`wmc`)** on the final, query-specific DD to calculate the probability.

This confirms that in both paths, the expensive compilation is a distinct, upfront stage that produces long-lived DDs, which are then used in a separate, faster evaluation stage. There is no fusion of the `build_dd` and `wmc` processes.