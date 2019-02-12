Along the algorithm's run, we gain information about the abstract structure, which we can utilize, thus hopefully querying Z3 less.

Abbreviations:
E: Exists, NE: Not Exists.
over: over-approximations. 
We use abbreviations of the form <E/NE>_<may/must>[_over]. All abbreviations denote transitions. 

# The information gained:
* **Developing the unwinding tree**: we gain information about E_may. When an abstract state is split, we do not know which of the two split results inherited the may transition, and the information is lost until it is gained again. 
This is done by the following rule: when we find an abstract state of a node, we go to its parent and add a may transition.

* **Conducting EX splits**: When an abstract state is split, its 2 split results inherit its NE_may, E_must, E_may_over. Infomation concerning E_may, NE_may_over is lost. Assume the EX is done to a set of abstract states {B1,...,Bn}. Thus, the positive split result gains an E_must to {B1,...,Bn}, whereas the negative split result gain a NE_may to each of B1,..., Bn.

* **Conducting AX split**: Like EX split, but in this case the positive split result gains an E_may_over to {B1,...,Bn}, whereas the negative split results gains a NE_may_over to {B1,...,Bn}.

# Usage of information gained
## EE-closure
Suppose we are interested in proving refuting an EE-query (A, {B1,...,Bn}). 
The following kinds of information may be used:
### E_may
Assume there exists an abstract state C s.t. C != Bi forall i. Thus, if there exists a may edge between A and C, then there exists a in A and c in C s.t. (a,c) in R. Thus, it does not hold for a in A that all of its successors are in one of the Bi's, which contradicts closure. 
However, as may transitions are only learnt by concrete unwinding, such situations may not take place, as such C's will be a part of the Bi's.
### NE_may
Non-existing may transitions may be used in two manners:
* Updating existing E_may_over entries: 
## AE-closure
ilanaaaaaaaaaaaa