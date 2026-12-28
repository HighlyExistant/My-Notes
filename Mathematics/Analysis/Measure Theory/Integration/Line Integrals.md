A line integral will integrate a surface $f(x,y)$ along a curve $C$. It is written as:
$$
\int_C{f(x,y)ds}
$$
A line integral constrains the two variables $x$ and $y$, and so can't be integrated separately. A line integral $C$ can be expressed with two functions $x(t)$ and $y(t)$, which define the curve for the respective axis. These functions are known as parametric equations, since they are defined based on a $t$ value.
$$
ds=\sqrt{(\frac{dx}{dt})^2+(\frac{dy}{dt})^2}dt
$$
where
$$
\frac{dx}{dt}=\frac{d}{dt}x(t) 
$$
$$
\frac{dy}{dt}=\frac{d}{dt}y(t) 
$$
$f(x,y)$ represents an arbitrary function
$$
{\int_{a}^{b}f(x,y)\sqrt{(\frac{dx}{dt})^2+(\frac{dy}{dt})^2}dt}
$$
to solve for, where $a$ and $b$ are the ranges the $t$ value goes to. **Important to note that these are not limited to 2 dimensions** if we wished to add another variable the equation above would change to:
$$
{\int_{a}^{b}f(x,y, z)\sqrt{(\frac{dx}{dt})^2+(\frac{dy}{dt})^2+(\frac{dz}{dt})^2}dt}
$$
When it comes to vector fields we are integrating for the work done along a curve in a vector field.. It's written as:
$$
\int_C F \cdot dr
$$
where $F$ is a vector field and $d$r is the vector containing the derivatives of $F$. Finally the operation being performed is the dot product. When this is expanded it can be written as
$$
\Large{\int_C Pdx + Qdy + Rdz}
$$
This also being able to be expanded across dimensions.
# Fundamental Theorem of Line Integrals
Given a [[Multivariable#Gradients|gradient vector]] $\nabla f$ ([[Vector Fields#Conservative Vector Fields|A conservative vector field]]), and a smooth curve $C$ given by $\vec{r}(t)$ such that $a\leq t\leq b$ then: $$\int_{C}{\nabla f}\cdot d\vec{r}=f(\vec{r}(b))-f(\vec{r}(a))$$
## Properties
1. When $\vec{F}$ is a [[Vector Fields#Conservative Vector Fields|conservative vector field]] where $C_1, C_2$ are distinct paths which go from $a$ to $b$ then: $$\int_{C_1}\nabla f\cdot \vec{dr}=\int_{C_2}\nabla f\cdot \vec{dr}$$
   Alternatively we can say it is ==**independent of path**==. Therefore for some curve $C$ given by some function $\vec{r}(t)$ where $a\leq t\leq b$ then, it goes from $\vec{r}(a)\to \vec{r}(b)$ or $(a,b)\to (c,d)$: $$\int_{C}\nabla f\cdot \vec{dr}=\int_{a}$$

# Closed Line Integral
The closed line integral, as the name suggests, denotes a line integral for when the curve $C$ has start and end points equal to one another. We denote this integral as: $$\oint_C{\vec{F}\cdot\vec{dr}}$$

## Properties
1. When $C$ is closed and $\vec{F}$ is a [[Vector Fields#Conservative Vector Fields|conservative vector field]] then: $$\oint_C{\vec{F}\cdot \vec{dr}}=0$$Which is a consequence of the fundamental theorem of line integrals.
## Greens Theorem
Given a piecewise, smooth, simple closed curve, then: $$\oint{(P dx+Q dy)}=\iint_D{(\frac{\partial Q}{dx}-\frac{\partial P}{dy})}dA$$
We denote $\frac{\partial Q}{dx}-\frac{\partial P}{dy}$ as the circulation density, so integrating over it, gives us the overall circulation in that region.
