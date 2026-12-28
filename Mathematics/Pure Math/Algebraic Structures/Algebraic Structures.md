# Binary Operations
A binary operation is a function $\mu$ such that $$\mu: X\times X\to X$$
Typically you will denote this, not as a function, but with an operator like $ab, a+b,a\circ b, a*b$ etc.
## Closure
$\oplus$ is closed under $X$ if $\forall a, b\in X$: $$a\oplus b\in X$$
## Associativity
$\oplus$ is associative in a structure $X$ if $\forall( a, b, c) \in X$:
$$a \oplus (b \oplus c) = (a \oplus b) \oplus c$$
## Commutativity
$\oplus$ is commutative in a structure $X$ if $\forall a,b\in X$: $$a\oplus b=b\oplus a$$
## Distributivity
$*$ is distributive along $\oplus$ in a structure $X$ if it is left and right distributive along $\oplus$ in a structure $X$.
### Left Distributive
$*$ is left distributive along $\oplus$ in a structure $X$ if $\forall a,b,c\in X$: $$a*(b\oplus c)=(a*b)\oplus (a*c)$$
### Right Distributive
$*$ is right distributive along $\oplus$ in a structure $X$ if $\forall a,b,c\in X$: $$(b\oplus c)*a=(b* a)=b \oplus (c*a)$$

## Identity
$b$ is the identity in a structure $X$ if $\forall a \in X$:
$$a\oplus b=a$$
## Inverse
$\forall a \in G$ there exists $g^{-1}$ called the inverse of $g$ such that $$g \oplus g^{-1} = e$$ such that $e$ is the identity
## Absorption
Given two operations $\vee$ and $\wedge$, absorption occurs when $\forall x\in X$ $$a\wedge(a\vee b)=a$$
## Idempotency
A given element $x\in X$ is idempotent under $\oplus$ if $$x\oplus x=x$$
## Additivity
For functions, this means that:
$$f(x_1+x_2)=f(x_1)+f(x_2)$$
For general relations this means that $$a R b\Rightarrow(a+c)R(b+c)$$
## Homogeneity
$$f(ax)=a^kf(x)$$
for some integer $k$, where $k$ is known as the degree of homogeneity.
# Structures
An algebraic structure is a collection of objects with one or more operations that can be performed on those objects. They are represented by an ordered pair $(X, o)$ where $X$ is a set of our objects, and $o$ is the operation it is defining:
### Example
* Addition
* Multiplication
### Why use them?
- We use them to draw connections among all the number systems
- We can prove theorems using systems with the same properties
## Binary Operations
When talking about binary operations, we can think of them as operations between two elements of a set. We can denote these as maps. An example of a fields addition operation can be represented as: $$+:F\times F\to F$$
## Magma (Binar)
Basic algebraic structure which consists of a set and a binary operation that is closed under that set.
* Closure
## Semigroups
A Magma with an associative operator. 
* Closure
* Associativity
## Monoid
A semigroup with an identity operation, that means it has a binary operator on a set such that it has
* Closure
* Associativity
* Identity
# Commutative Monoid
A monoid which also includes commutativity.
## Generalized Separation Algebra
A monoid such that the following equations are satisfied for all $a, b, c\in X$:
* Right Separation $$ab=ac\Rightarrow b=c$$
* Left Separation $$ab=cb\Rightarrow a=c$$
# Groups
[[Group Theory|Covered in Group Theory]]
## Semirings
A semiring $(R, \oplus, \cdot)$ is a generalization of rings, which has two binary operations $\oplus$ and $\cdot$ such that:
* $(R, \oplus)$ is a commutative monoid with identity element $0$.
* $(R,\cdot)$ is a monoid with identity element $1$.
## Rng (Non-unital Ring)
A Rng (or Rong) $(R, \oplus, \cdot)$ is a generalization of rings, which has two binary operations $\oplus$ and $\cdot$ such that:
* $(R, \oplus)$ is an abelian group.
* $(R,\cdot)$ is a semigroup.
## Rings (Unital Ring)
A ring is a set also denoted by a capital letter. Here our ring is **$\mathcal{R}$** with 2 operations than can be denoted with $\oplus$ an $*$, where they have the following properties:
* $\mathcal{R}$ is a commutative group (also known as an Abelian Group) under $\oplus$
* $\mathcal{R}$ is associative under $*$
* Multiplicative identity: There is an element 1 such that $r * 1 = 1 * r = r \forall r \in R$ 
* The operation $*$ distributes over $\oplus$
$$
a*(b\oplus c)=(a*b)\oplus(a*c)
$$
$$
(a\oplus b)*c=(a*c)\oplus(b*c)
$$
Some vocabulary that arises from rings:
* ==**unit**==: also known as an ==**invertible element**==, is simply: $$
	u\in\{x\in\mathcal{R}|\exists{y}\in\mathcal{R}, xy=yx=1\}
$$such that $1$ here is the multiplicative identity. This is just a complicated way of saying that a unit $u$ in a Ring has a multiplicative inverse. The above statement can be rewritten as $U(\mathcal{R})$.
* ==**nonunit**==: also known as an ==**irreducible element**== is a non-zero element that is not invertible $v\neq 0,v\notin U(\mathcal{R})$, can be rewritten as $\mathcal{R}^{\#}$.
* ==**ideal**==: An ideal $I$ is a nonempty subset of $\mathcal{R}$ such that 
	1. It is closed under addition
	2. Has the property of ==**absorption**== such that when it is multiplied by the ideal of a ring it is absorbed into its ideal. This can be rephrased as: for $r\in\mathcal{R}$ and $i\in I$ has the property that $ri\in I$ called the left ideal or that $ir\in I$ is satisfied called the right ideal. If both are satisfied it is called two sided ideal. This is because a ring is not necessarily commutative
	* ==**Example**==: An ideal of the integers can be the set of all even integers $I=\{2|n \in \mathbb{Z}\}$. This is because it satisfied **1.** closed under addition, any even number summed by an even number gives another even number. **2.** Absorption as when any number is multiplied by an even number, it becomes an even number through associativity: 
	* ==**Proof**== 
		* $z \in \mathbb{Z}$ and $i \in I$, then $i=2n$ therefore $iz=2nz$ through associativity it follows that $2(nz)$ and since $\mathbb{Z}$ is closed under multiplication $nz \in \mathbb{Z}$. **Since $\mathbb{Z}$ is a commutative ring it also forms a double ideal**.
## Commutative Rings
As the name suggests, this form of a ring makes it so that the multiplicative operator of a ring, is also commutative. that is:
$$
	ab=ba
$$
* ==**Principal Ideals**==: If $\mathcal{R}$ is a commutative ring containing $1, a \in \mathcal{R}$, then the principal ideal generated by $a$ is $$(a)=\{ar|r\in \mathcal{R}\}=\mathcal{Ra}$$
## Zero Rings, and Nonzero Rings
The zero ring, also called **trivial ring**, is one that for all $a, b$ in said ring $ab=0$. Due to how trivial this is, while still being categorized as a Ring, we use the term **Nonzero Ring** to refer to all rings that don't behave like this.
* ==**Comaximal**==: For all non zero unital rings, there exists a maximal ideal $I, J$ such that $I + J=R$ where $R$ is the unital ring, and there exists $i \in I$ and $j \in J$ such that $i+j=1$.
## Integral Domain
An integral domain is simply a **nonzero ring** where the product of any two nonzero elements is also non zero. This has the property that:
* for any elements $a, b, c$ where $a\neq0$, then $ab=ac\Rightarrow b=c$
## Fields
A field is a set again denoted by a capital letter. Here our Field is **$F$**. A field is similar to a ring as it has 2 operations $\oplus$ and $*$ except that it has the following additional properties:
* $F$ is a commutative ring under $\oplus$ and $*$ (that is to say that both $\oplus$ and $*$ are commutative)
* Every nonzero $f \in F$ has a multiplicative inverse, that is, some element $g \in F$ for which $f * g = g * f = 1$
### Theorems
1. The additive and multiplicative identities are respectively unique.
2. The additive inverse of each element in $F$ is unique
3. $\forall a\in F, a\cdot 0=0$
4. $\forall a\in F, a\cdot -1=-a$
5. $\forall a,b\in F, a\cdot (-b)=(-a)\cdot b=-ab$
6. $\forall a\in F, -(-a)=a$
7. $\forall a\in F, a\cdot 0=0$
### Field Extensions
A field extension $L$ is an extension of a preexisting field $K$ called a ==**subfield**== of $L$, because $K \subseteq L$. A field extension can be written as $L/K$ ($L$ over $K$). An ==**intermediate extension**== is derived as follows: If $L$ is an extension of $F$ which is then an extension of  $K$, then $F$ is an intermediate field of $L/K$.
### Ordered Fields
These are fields $F$ which also have a [[Relations#Total Order|total ordering]] $R^<\subset F\times F$. The properties of ordered fields are:
1. By [[Relations#Trichotomy|trichotomy]] $\forall a, b\in F$ is either $a>b$ or $a<b$ or $a=b$.
2. By the [[Relations#Transitive|transitive]] property $a<b$ and $b<c$ implies that $a<c$.
3. The order relation has the additive property meaning that if $a<b$ then $a + c < b + c$. 
4. The order relation has the multiplicative property meaning that if $a<b$ then $ac < bc$ for $c>0$.
==**An ordered field is complete if**== every $A\subseteq F$ bounded from above has a supremum $\alpha =\text{sup}(A)\in F$.
#### Theorems of Ordered Fields
1. If $a>0$ then $-a < 0$.
2. If $a<b$ then $-a>-b$, as well as its converse $a>b$ then $-a<-b$
3. if $a<b$ and $c<0$ then $ac >bc$
4. $0<1$
5. if $a>0$ and $b>0$ then $a<b$ if and only if $a^2<b^2$
6. $a^2\geq 0$
7. if $a > 0$ then $a^{-1}>0$
8. $ab\leq \frac{a^2+b^2}{2}$
### Examples
* The rational numbers $\mathbb{Q}$ are a field
* The real numbers $\mathbb{R}$ are a field, and $\mathbb{Q}$ is their subfield
* The complex numbers $\mathbb{C}$ are a field with $\mathbb{R}$ being their subfield.
* the intermediate extension of $\mathbb{C}/\mathbb{Q}$ is $\mathbb{R}$ because $\mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}$.
# Semimodule
Can be thought of as a module over a semiring $R$ and that it forms a commutative monoid with respect to addition.
## Module
A module is similar to a vector space, except that instead of $V$ being over a set of scalars $F$ which is a field, instead it is over a set of scalars $R$ which is a ring
## Vector Spaces
A vector space is composed of a set of vectors **$V$** and a set of scalars **$F$** with the following properties:
* $V$ is a commutative group under vector addition
* $F$ is a field under multiplication (specifically scalar multiplication, scalar times vector)
* for each $s \in F$ and $v \in V$, scalar multiplication gives a unique element $s \cdot v \in V$ 
$$
1v=v
$$
$$
a(bv) = (ab)v
$$
$$
a(u+v) = au+av
$$
$$
(a+b)v=av+bv
$$
## Inner Product Space
the product is written as $\langle\vec{v}, \vec{w}\rangle$ or just as a multiplication $\vec{v} \cdot \vec{w}$.
the inner product space needs to cover the following criteria:
* $\langle a\vec{u} + b\vec{v}, \vec{w}\rangle = a\langle\vec{u}, \vec{w}\rangle + b\langle\vec{v}, \vec{w}\rangle$
* $\langle\vec{v}, \vec{v}\rangle$ with $\langle\vec{v}, \vec{v}\rangle = 0 \Leftrightarrow \vec{v} = 0$
The ==**dot product**== is a form of the inner product such that $$\vec{u}\cdot \vec{v}=||\vec{u}||||\vec{v}||cos(\theta)$$
## Normed Vector Space
has the operation $\vert \vert \vec{v} \rvert \rvert := \sqrt{\langle\vec{v}, \vec{v}\rangle}$ which is the magnitude of a vector. Not all norms are defined that way however, and norms are more generally known to have the following criteria:
* $\vert \vert \vec{v} \rvert \rvert \geq 0$ with $\vert \vert \vec{v} \rvert \rvert = 0 \Leftrightarrow \vec{v} = 0$
* $\vert \vert c\vec{v} \rvert \rvert := \vert c \vert \vert \vert \vec{v} \rvert \rvert$ for scalar $c$
* $\vert \vert \vec{u} + \vec{v} \rvert \rvert \leq \vert \vert \vec{u} \rvert \rvert + \vert \vert \vec{v} \rvert \rvert$
When a vector is normalized, it is denoted by a hat symbol $\hat{v}$.
## Grassman Algebra (Exterior Algebra)
A vector space which forms an associative algebra containing that vector space. It adds the exterior product, also known as the wedge product $\wedge$. It can be viewed as a more general version of the determinant, as it gives the signed area of the parallelogram formed by the vectors. The wedge product and anticommutative such that: $$u \wedge v = -v \wedge u$$and [[Relations#Antisymmetric|antisymmetric]]. If the wedge product is performed on two parallel vectors, their magnitude is $0$: $$|\lambda e_1 \wedge \delta e_1|=0$$
It is left associative:
$$\alpha(u+v)\wedge w=\alpha(u\wedge w)+v\wedge w$$
Right associative: $$u\wedge(\beta v + w)=\beta u\wedge v + u \wedge w$$
Distributive over addition: $$u\wedge (v+w)=u\wedge v + u\wedge w$$
The wedge product produces a bivector. We can also say that the wedge products magnitude is is $||\vec{u}\wedge \vec{v}||=||\vec{u}||||\vec{v}||sin(\theta)$. Two bivectors are equivalent if their area and orientation are the same.

In 2D with orthogonal basis vectors, the wedge product is equivalent to the determinant, while in 3D it is equivalent to the cross product.