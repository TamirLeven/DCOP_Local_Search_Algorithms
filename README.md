# Distributed constraint optimisation (DSA-C)

**Question:** how does the probability `p` of an agent changing its value affect the quality and speed of a solution?

**Method:** 30 agents with random constraints, the DSA-C local search, 100 iterations, averaged over 30 seeded runs, on sparse (`k=0.2`) and dense (`k=0.7`) networks.

**Result:** `p=0.7` did best in both: it dropped quickly and reached the lowest cost. `p=1` stalled at a higher cost, and `p=0.2` improved slowly.

![Sparse network](images/k02.png)
![Dense network](images/k07.png)

Run it with `python main.py` (needs numpy and matplotlib).

---

## Original notes

# DCOP_Local_Search_Algorithms
"Implementation and comparison of incomplete local search algorithms for DCOP problems."
