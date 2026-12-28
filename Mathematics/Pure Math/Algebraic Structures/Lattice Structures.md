# Semilattice
There are two types of semilattices, a ==**meet semilattice**== (denoting the infimum) and a ==**join semilattice**== (denoting a supremum). They both have the properties that:
2. $\vee$ and $\wedge$ are [[Algebraic Structures#Associativity|associative.]]
3. $\vee$ and $\wedge$ are [[Algebraic Structures#Commutativity|commutative]].
4. $\vee$ and $\wedge$ are [[Algebraic Structures#Idempotency|idempotent]].
# Bisemilattices
These are algebras of the form $(L, \vee, \wedge)$ e.g. with both meet and join.
## Birkhoff Systems
These are Bisemilattices which have two properties:
1. ==**Meet-distributive**==: $x\wedge (y\vee z)=(x\wedge y)\vee (x\wedge z)$.
2. ==**Join-distributive**==: $x\vee (y\wedge z)=(x\vee y)\wedge (x\vee z)$.
This makes it satisfy being a distributive Birkhoff system. 
# Definition
A lattice is an algebra $(L, \vee, \wedge)$ with two binary operations denotes *join* and *meet* respectively. The operations have the same properties as a semilattice, for each individual operation, but we now have the property that :
1. $\vee$ and $\wedge$ have [[Algebraic Structures#Absorption|absorption laws]] for each other.
# References
1. [Algebraic Structure Representations for Lattices](https://arxiv.org/pdf/1812.00803)
2. [Birkhoff Bisemilattice System](https://aaa.karlin.mff.cuni.cz/aaa92/presentations/romanowska.pdf)
3. [NTT](https://arxiv.org/pdf/2509.05884)
