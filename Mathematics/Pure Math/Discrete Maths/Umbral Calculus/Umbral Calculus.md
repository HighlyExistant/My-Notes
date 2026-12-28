The umbral calculus is a way of treating opera tors as values, or more controversially, subscripts of sequences as exponents.
# Shift Operator
The shift operator $E^a$ is the operator on $\mathcal{P}$ defined by $$(E^{a}p)(x):= p(x+a)$$Let's practice with treating this operator as a value. If we have the function $f(x)=2x$, then $$(E^1 f)(x)=f(x+1)$$Introducing the identity operator $I$, which does nothing, e.g. $(If)(x)=f(x)$, we can form an operator similar to what we would denote by $\Delta$ in the usual calculus, which would be $E^1-I$. Here we call it the forward difference operator. Since $$\begin{align}((E^1-I)f)(x) \\= (E^1 f)(x)-(If)(x)\\=f(x+1)-f(x)\end{align}$$
## Shift-Invariant Operator
An operator $T$ on $\mathcal{P}$ is called **shift-invariant** if $\forall a, E^aT=TE^a$. Some examples provided by Bucchianico, of shift-invariant operators are:
1. the identity operator $I$.
2. the differentiation operator $D$.
3. the shift-operator $E^a$.
4. the forward difference operator $E^1-I$.
5. the backward difference operator $I-E^{-1}$
6. the Abel operators $DE^a$
7. the Laguerre operator $L$, defined by $$(Lp)(x):=\int_{0}^{\infty}{e^{-t}p'(x+t)dt}$$
8. the Bernoulli operator $J$, defined by $$(Jp)(x):=\int_{x}^{x+1}{p(t)}dt$$
### Theorem 2.1.7 in (1)
Let $D$ be the differentiation operator and define $q_n(x)=\frac{x^n}{n!}$ $\forall n\in\mathbb{N}$. Then $T$ is a *linear shift-invariant operator* on $\mathcal{P}$ *iff* $$T=\sum_{k=0}^{\infty}{(Tq_k)(0)D^{k}}$$
### Example 2.1.8 in (1)
By the previous theorem $E^a=e^{aD}$, e.g. $$p(x+a)=(E^ap)(x)=\sum_{k=0}^{\infty}{(D^{k}p)(x)\frac{a^{k}}{k!}}$$$\forall p\in\mathcal{P}$, which is the Taylor Series.
# References
1. An Introduction to Umbral Calculus. Euler Institute for Discrete Mathematics and its Applications. (A. Di Bucchianico)