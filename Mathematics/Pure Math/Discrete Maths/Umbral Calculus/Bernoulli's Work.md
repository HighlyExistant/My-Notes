This document is presented so that I can list all of Bernoulli's contributions, since, at the time of writing, I am coming across his work very often, and need a place to link to.
# Bernoulli Numbers
The Bernoulli numbers are a sequence of numbers $b_n$ which satisfy the property that the $n$th Bernoulli number satisfies: $$(b+1)^n=b^n$$The first Bernoulli number $b_0=1$ and the second, solving for the above equation $n=2$ gives us $b_1=-\frac{1}{2}$. Using [[Umbral Calculus|umbral calculus]] and changing the exponents to be subscripts, we can arrive at a reasonable sequence: $$\begin{align}(b+1)^n=b^n\\\text{Binomial Theorem} && =\sum_{k=0}^{n}{{n\choose k}b^k}=b^n\text{ s.t. }b_0=1\\\text{Umbral Calculus} && =\sum_{k=0}^n{n\choose k}b_k=b_n\text{ s.t. }b_0=1\\\text{Increment} && = \sum_{k=0}^{n+1}{{n+1}\choose k}{b_k}=b_{n+1}\\ \text{s.t. }b_0=1 &&b_n=-\frac{1}{n+1}\sum_{k=0}^{n-1}{{n+1}\choose k}b_k\end{align}$$
# Bernoulli Polynomials
The Bernoulli polynomial is the generalization of the equation we saw previously when discussing Bernoulli numbers. It is denoted as $$(b+x)^n=\sum_{k=0}^n{n\choose k}b^kx^{n-k}$$To differentiate them from one another, we're going to denote the Bernoulli polynomial as $B_n(x)$ and define it using the subscript version of the Bernoulli numbers, e.g. $$B_n(x)=\sum_{k=0}^n{n\choose k}b_kx^{n-k}$$

# Linear Extension
There's a function called $L$ which maps $L(b^n)=b_n$, e.g. exponents to subscripts. The function $L$ is [[Functions#Linearity|linear]]. An example would be: $$\begin{align}L((b+1)^2)\\=L(b^2+2b+1)\\=b_2+2b_1+1b_0\\=\frac{1}{6}+1+1\\=\frac{13}{6}\end{align}$$
The equation which gives the next Bernoulli number can be simplified to $$\forall n\geq  2,L((b+1)^n-b^n)\text{ s.t. L(1)=1}$$
# Second Bernoulli Numbers
These are numbers where instead of arriving at $b_1=-\frac{1}{2}$ we reach $b_1=\frac{1}{2}$, but every other term stays the same. We denote the first Bernoulli numbers as $b^-=-\frac{1}{2}$ while we denote the second Bernoulli numbers as $b_1^+=\frac{1}{2}$
# Relation to Derivatives
The Bernoulli numbers are a gateway to the power rule from derivatives, in the integers. $$\Delta(b+x)^n=nx^{n-1}$$
# Faulhaber's Formula
The Bernoulli numbers by consequence are also related to the summations of $p$th powers of the first $n$ positive integers.  $$\sum_{k=1}^{n}{k^p}=\frac{1}{p+1}\sum_{r=0}^{p}{{p+1}\choose r}b_r^+n^{p+1-r}$$
