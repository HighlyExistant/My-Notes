# Preliminary Information
## Polynomial Multiplication on Standard Convolution
Let $G(x)$ and $H(x)$ be polynomials of degree $n-1$ in the ring $\mathbb{Z}_q[X]$ where $q\in \mathbb{Z}$ and $x$ is a polynomial variable. Then: $$Y(x)=G(x)\cdot H(x)=\sum_{k=0}^{2(n-1)}{y_kx^k}$$Such that $$y_k=\sum_{i=0}^k g_i h_{k-i}\mod{q}$$
and $g, h$ are polynomial coefficients of $G(x)$ and $H(x)$ respectively. The above is equivalent to the discrete linear [[Functions#Convolution|convolution]] between the coefficients vectors $g$ and $h$: $$y[k]=(g*h)[k]=\sum_{i=0}^k{g[i]h[k-i]}$$
### Example 2.1
$$\begin{align}G(x)=1+2x+3x^3+4x^4\\H(x)=5+6x+7x^2+8x^3\end{align}$$Which in vector notation is just: $$\begin{align}g=[1,2,3,4]\\h=[5,6,7,8]\end{align}$$
It's important that when you do the convolution on the two vectors, to zero pad the polynomials (e.g. when it goes out of bounds, it is equal to 0).
### Cyclic Convolution
We now perform a polynomial multiplication between polynomials of degree $n-1$ denoted $G(x), H(x)$ which are part of the quotient ring $$R_{n.q}=\mathbb{Z}_q[x]/(x^n-1)$$Elements $a(x)\in R_{n,q}$ look like such: $$a(x)=\sum_{j=0}^{n-1}{a_jx^{j}}$$Where the coefficients of $a(x)$ denoted $a_j$ are in the range $a_j\in [0, q-1]$, $n$ is a power of 2 number, and $q\in \mathbb{Z}$. 

A cyclic convolution, also known as a ==**positive wrapped convolution**==, is written as: $$\text{PWC}(x)=\sum_{k=0}^{n-1}{c_k x^k}$$Where $$c_k=\sum_{i=0}^{k}{g_i h_{k-i}}+\sum_{i=k+1}^{n-1}{g_i h_{k+n-i}}\mod{q}$$Alternatively, if $Y(x)$ is the result of their linear convolution, in the ring $\mathbb{Z}_q[x]$ then it can be defined as: $$\text{PWC}(x)=Y(x)\mod{(x^n-1)}$$
### Naive NTT Convolution
1. The length of a convolutions vector will be $n=2^d$ such that $d\in\mathbb{N}$.
2. Let $q\in \mathbb{Z}$ be some prime number, which will be the modulus for our ring $\mathbb{Z}/q\mathbb{Z}$.
3. $\omega$ represents some integer such that $\omega^n\equiv 1\mod q$. (This is called the nth root of unity, and is not necessarily unique. For example, for $n=2^2=4$ and $q=7681$ there are 2, 4th roots of unity $4298$ and $3383$)
4. $\omega^{-1}$ is the inverse of the nth root of unity, which can be represented as $\omega^{-1}=q-\omega$.
5. Let $\langle P \rangle_q$ represent a $P\mod q$. 
There's two ways we can represent the NTT, either as a sum or as a matrix! Let $a$ be a vector of polynomial coefficients in $\mathbb{Z}/q\mathbb{Z}$ and $\hat{a}=\text{NTT}(a)$, then: $$\hat{a}_j=\langle\sum_{i=0}^{n-1}{\omega^{ij}a_i}\rangle_q$$
The inverse is performed as such: $$a_i=\langle\frac{1}{n}\sum_{j=0}^{n-1}{\omega^{-ij}\hat{a}_j}\rangle_q$$
Keep in mind also, that since $\omega$ is an nth root of unity, it has the property that: $$k>n\Rightarrow\omega^k=\omega^{\langle k\rangle_n}$$
# Negatively Wrapped Convolutions
For negatively wrapped convolutions we need a 2nth root of unity $\psi$. These are defined as: $$\psi^2\equiv \omega\mod q$$
Properties of the 2nth root of unity:
$$\begin{matrix}\psi^{k+2n}=\psi^k\\\psi^{k+n}=-\psi^k\end{matrix}$$

# References
1. [Ardianto Satriawan. et al: A Complete Beginner Guide to the Number Theoretic Transform (NTT)](https://eprint.iacr.org/2024/585.pdf)
2. [Introduction to Number Theoretic Transform](https://arxiv.org/html/2509.05884v1)
3. [Long Polynomial Modular Multiplication using Low-Complexity Number Theoretic Transform](https://arxiv.org/pdf/2306.12519)
