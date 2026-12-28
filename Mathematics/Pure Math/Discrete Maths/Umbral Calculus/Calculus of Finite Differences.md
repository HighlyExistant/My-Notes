Here we will treat it as an offshoot of the [[Umbral Calculus|umbral calculus]]. 
1. $E^a$: The shift operator.
## Difference Operators
The difference operator is denoted by an uppercase delta $\Delta$, and it is defined as: $\Delta= E^1-I$. When applied to a function: $$\Delta f(x)=f(x+1)-f(x)$$
This is a special case of what is known as the ==**forward difference operator**== $\Delta_h$ which is defined as $\Delta_h=E^h-I$. There's also the ==**backward difference operator**== $\nabla_h=I-E^{-h}$. The final operator is the central difference operator: $$\delta_h=E^{\frac{h}{2}}-E^{-\frac{h}{2}}=\Delta_{\frac{h}{2}}+\nabla_{\frac{h}{2}}$$
# Similarities to Calculus
In calculus the integral is defined as the sum of infinitesimally small pieces of $f(x)dx$. In the calculus of finite differences, the $dx$ is replaced by $\Delta x$ and the integral $\int$ is replaced by a sum $\sum$. In some sense, the calculus of finite differences is analogous to the discrete version of differential calculus which works on continuous real values. In a similar vein, the calculus of finite differences has similar rules to that of the standard calculus.
# The Derivative
The derivative $D$ has the property that $$f(x+a)=f(x)+aDf(x)+a^2\frac{D^{2}f(x)}{2!}...$$
This is nothing more than the Taylor series of $f(x)$ which is $$f(x+a)=\sum_{n=0}^{\infty}a^{n}\frac{D^{n}f(x)}{n!}$$
If we make $u=aD$ then $$E^a=\sum_{n=0}^{\infty}{\frac{u^n}{n!}}=e^{u}=e^{aD}$$
Solving for $D$ we obtain $$\Delta=e^D-1\Rightarrow D=\ln(\Delta + 1)$$Where $$\ln(x)=\sum_{n=1}^\infty(-1)^{n+1}{\frac{x^n}{n}}$$Therefore: $$D=\sum_{n=1}^{\infty}(-1)^{n+1}\frac{(1+\Delta)^n}{n}$$


# Rules
## Fundamental Theorem of Calculus
$$\sum_{n=a}^{b}{\Delta f(n)}=f(b+1)-f(a)$$
## Fundamental Theorem of Calculus 2
$$\Delta\sum_{n=a}^{b}{g}=g$$
## Constant Rule
If $c$ is a constant, then $$\Delta c=0$$
## Product Rule
From (2, p.67)
$$\Delta (fg)=f\Delta g  + g\Delta f$$
## Summation by Parts
From the product rule we can get to summation by parts, using the Fundamental Theorem of Calculus.
$$\sum f(k)\Delta g(k)=f(k)g(k)-\sum{g(k+h)\Delta f(k)}$$
For $h=1$, the definite version of this summation is: $$\sum_{k=m}^{n}{f(k)\Delta g(k)}=(f(n+1)g(n+1)-f(m)g(m))-\sum_{k=m}^{n}{g(k+1)\Delta f(k)}$$
# The Euler-Maclaurin Formula
This gives us an error bound for our sum in terms of an integral, and Bernoulli numbers. The general form of this formula is:
$$\begin{align*}\sum_{n=a}^{b}{f(n)}=\int_a^b{f(t)}dt + \frac{1}{2}(f(b)+f(a)) \\+\sum_{i=2}^k\frac{b_i}{i!}(f^{(i-1)}(b)-f^{(i-1)}(a))\\ -\int_a^b{\frac{B_k(\{1-t\})}{k!}}f^{(k)}(t)\end{align*}$$
Here
1. $B_n$ is a Bernoulli polynomial
2. $b_n$ is a Bernoulli number
3. $a, b\in\mathbb{R}\text{ s.t. }a-b\in\mathbb{N}$.
4. $k\in\mathbb{N}$, and denotes how many derivatives $f$.
5. $\{x\}$ is the fractional part of $x$.
# Deltas of Common Functions
## Polynomials
For any given polynomial $$\sum_{i=a}^{b}{((i+1)^n-i^n)}=i^{n}{\Big\rvert}_{a}^{b}$$
More generally we can rewrite the delta of any polynomial by the [[Discrete Maths#Combinations without Repetitions|binomial theorem]], minus the final term: $$\Delta x^n=\sum_{r=0}^{n-1}{n\choose r}x^r$$
## Binomial Theorem
The sum of the binomial theorem is: $$\sum_{i=a}^{b}{n\choose i}=2^n{\Big\rvert}_{a}^{b}$$
## Exponentials
These are [[Sequences#Geometric Sequence|geometric sequences]].
$$\sum_{i=0}^{n-1}{a^{i}}=\frac{1-a^n}{1-a}$$

The sequence which sums to an exponential $a^x$ is: $$\begin{align}\Delta a^x=a^{x+1}-a^x\\=aa^{x}-a^x\\=(a-1)a^x\end{align}$$
## Logarithms
Logarithmic sequences are of the form: $$\sum_{i=1}^{n}\ln(i)=\ln(n!)$$Alternatively it can also be replaced with its analytic continuation $\Gamma(x)$ since $\forall n\in\mathbb{N}, \Gamma(n)=(n-1)!$, therefore $$\sum_{i=1}^{n}\ln(i)=\ln(\Gamma (n+1))$$
The sequence which sums to a logarithm is: $$\sum_{i=0}^{n}{\ln(1+\frac{1}{n})}=\ln(n)$$
# References
1. [Derivativeofx: The Dark Side of Calculus (Umbral Calculus)](https://www.youtube.com/watch?v=0eEM7bZO3Wc&t=18s)
2. Peter Saveliev: Elementary Discrete Calculus
3. [Wolfram](https://mathworld.wolfram.com/SummationbyParts.html)
4. [Prof. Viktor Kaˇc, Kuat Yessenov: 18.704 Seminar in Algebra and Number Theory](https://people.csail.mit.edu/kuat/courses/euler-maclaurin.pdf)
5. [Euler-Maclaurin Summation Formula: Definition](https://www.statisticshowto.com/euler-maclaurin-summation-formula-definition/)
