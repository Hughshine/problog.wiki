Forward compilation in problog is not on-demand, i.e., building formulas and wmc are not fused together.

For the breaking cycle pipeline... Only transform the derivation graph to an equivalent acyclic graph, so that no fixpoint computation is needed, all node only need to build dd once. However, building formulas and wmc are still separated.

Which means, problog is not "on-demand" at all.

The choice of the two pipelines are conceptually doing a space-time trade-off. Space becomes more iterations. There should be something in between. However, how is the acyclic graph's size comparing to the bdd size? Kind of questioning which one is more favorable for problog's computation.  