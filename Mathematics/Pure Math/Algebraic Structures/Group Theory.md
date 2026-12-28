# Groups
A group is a set $G$ associated with an operation $\cdot$ that satisfied the following axioms:
* [[Algebraic Structures#Closure|Closure]]
* [[Algebraic Structures#Associativity|Associativity]]
* [[Algebraic Structures#Identity|Identity]]
* [[Algebraic Structures#Inverse|Inverse]]
## Order
The order of a group $G$ is the amount of elements $|G|$.
### Theorem
An element of order $n$ has exactly $n$ distinct powers. If an element has order $\infty$, then all of its powers are distinct.
# Examples of Groups
## Group of Transformations of a Square
The dihedral group $D_4$ is the set of symmetries of a square: $$\{I, V, H, D_1, D_, R_{90}, R_{180}, R_{270}\}$$with composition $\circ$ as the operation. 
## General Linear Groups
This is the set of degree $n$ matrices with $n\times n$ invertible matrices, and the matrix multiplication operation.
## Finite Groups
Finite groups are (very intuitively) groups with a finite set of elements. Some examples of finite groups are presented in the following sections
### Cyclic Groups
A group $G$ is cyclic, if $$G=\{a^n|a\in G, n\in\mathbb{Z}\}$$i.e the powers of one element in $a\in G$ covers the whole group. We can denote this as $G=\langle a\rangle$ where $a$ is a generator of $G$. If the operation were addition, you could view $a^n$ as the multiples of $a$ (e.g. repeated addition).
#### Properties
The Cyclic group $Z_n$ has the property that $$a^n=a^0=e$$where $e$ is the ==**identity**==. These can be seen as the ==**nth roots of unity**== which can be derived from any finite cyclic group.
#### Fundamental Theorem of Cyclic Groups
Let $G$ be a finite cyclic group $\langle a\rangle$ with order $n$, then every subgroup $H$ of $G$ must satisfy the following:
1. $H$ is also cyclic, specifically $H=\langle a^m\rangle$
2. $|H|$ is a divisor of $n$, specifically if $H=\langle a^m\rangle$, then $H=\frac{n}{m}$
3. If the order of $H$ is known, then $H$ is unique.
#### Set of Integers under Addition
The set of integers $\mathbb{Z}$ under addition forms a cyclic group with the generator $\langle 1\rangle$. You can view: $$\mathbb{Z}=\{a^n|n\in \mathbb{Z}\}$$Where $a=1$ as the cyclic group, where $a^n$ represents repeated addition, and $a^{-n}$ as subtraction, and therefore it generates $\mathbb{Z}$. We could also write it as: $$\mathbb{Z}=\langle 1\rangle$$
#### Integers mod $n$
If we instead take $\mathbb{Z}_n$ under modular addition, we could also generate it with $\langle 3\rangle$. It could also be formed by various generators (generators are not unique), for example: $$\mathbb{Z}_8=\langle 1\rangle=\langle 3\rangle$$
### Permutation Groups
# Subgroups
A subgroup $H$ of a group $G$ is a group such that all elements of $H$ are also elements of $G$, and the operation is the same.
## Theorem
For $1$ being the identity and the operation being denoted as $ab$, then if $H$ is a subset of a group $G$, then $H$ is a subgroup of $G$ iff:
1. $1\in H$
2. $a \in H\Rightarrow a^{-1}\in H$
3. $a,b\in H\Rightarrow ab\in H$
# Abelian (Commutative) Groups
Are groups that have the added property of [[Algebraic Structures#Commutativity|commutativity]].
# Character
A character $\chi: G\to F$ is a

# References
1. [MIT: Introduction to Group Theory](https://math.mit.edu/research/highschool/primes/materials/2025/May/4-4-Jenny-Sylvia.pdf)
2. [MIT Primes]([https://math.mit.edu/research/highschool/primes/circle/documents/2022/Sophia%20&%20Jaeyi.pdf](https://math.mit.edu/research/highschool/primes/circle/documents/2022/Sophia%20&%20Jaeyi.pdf))
