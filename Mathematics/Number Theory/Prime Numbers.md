Also known as irreducible numbers, are elements of $a\in\mathbb{N}$ s.t. they only have 2 distinct factors: which are $1, a$. 
## The Prime Counting Function $\pi$
The prime counting function, counts how many primes are present, which are lesser than $n$, so for example $\pi(10)$:
$$
\{1, \underline{2}, \underline{3}, 4, \underline{5}, 6, \underline{7}, 8, 9\}\Rightarrow\pi(10)=4
$$
An estimate for the probability that from $0$ to $x$ if you picked at random, a prime appears, according to Gauss, he found as a good approximation, was: $$\frac{1}{\ln(x)}$$
# Coprime Numbers
Two numbers are coprime if they have no common factors, e.g. two elements $a,b\in\mathbb{Z}$ are coprime if $\gcd{(a,b)}=1$. They can also referred to as ==**relatively prime to eachother**==
## Euler's Totient Function $\varphi$
The Euler totient function counts the number of positive integers up to $n$ which are relatively prime to $n$. For example, if we highlight with an underline the numbers relatively prime to $10$:
$$\{1,2, \underline{3}, 4, 5, 6, \underline{7}, 8, \underline{9}\}\Rightarrow \varphi(10)=3$$
A formal definition states that: $$\varphi(n)=n\prod_{p|n}\left({1-\frac{1}{p}}\right)$$
Where $p|n$ represents the primes that divide $n$. 
### Properties
1. $\forall p$ where $p$ is a prime number $\varphi(p)=p-1$
2. $\varphi(m)\varphi(n)=\varphi(mn)$
# References
1. Prime Numbers: A Computational Perspective, Second Edition. By Richard Crandell and Carl Pomerance.