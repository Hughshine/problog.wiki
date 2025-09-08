Forward compilation in problog is not on-demand, i.e., building formulas and wmc are not fused together.

For the breaking cycle pipeline... Only transform the derivation graph to an equivalent acyclic graph, so that no fixpoint computation is needed, all node only need to build dd once. However, building formulas and wmc are still separated.
