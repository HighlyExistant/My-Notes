# Prerequisites
1. [[Multivariable#Vector-Valued Functions|What are vector functions]]
2. [[Multivariable#Gradients|Gradients]]
# Definition
A vector field is the assignment of a vector to every point in a space. Consider a function $$F:D\to\mathbb{R}^n$$where $D$ is some arbitrary domain. Technically if we explore broader spaces such as [[Algebraic Structures#Vector Spaces|vector spaces]] this applies to much more than just $\mathbb{R}^n$ but for calculus, we just work with this.
# Properties of Gradients in Vector Fields
When we have some surface $f(x,y,z)$ (we can also refer to this as the ==**potential**==) and we grab its gradient $\nabla f$, we're obtaining a vector field which is ==**perpendicular**== to the surface $f$, or grabbing the normal of the surface $f$. 
## Why the normal? Why not the tangent?
Consider the function $$y=x^2+2x$$See how $x$, being an independent variable, changes linearly without change. It could be expressed as $x=t$. If we were to change this function to be a pair of coordinates $(x,y)$, we would describe it as: $$\begin{matrix}x=t\\y=t^2+2t\end{matrix}$$The vector formed by this is then $$v(t)=\langle t,t^2+2t\rangle$$
If we were to derive this vector component wise, it would indeed give us the tangent vector, that being: $$v'(t)=\langle 1,2t+2\rangle$$If we were to obtain the gradient of the function, keeping it as a function of two variables, then we would need to add a new value $z$ and treat it as the level curve constant. $y=x^2+2x$ would then turn into $$z=x^2+2x-y$$The gradient of $z$ would then be: $$\nabla z=\langle2x+2,-1\rangle$$e.g. its normal.
### Expanding Dimensions
Let $z=x^2+y^2-2xy$ be a function on 2 variables $x,y$. Then $x$ and $y$ are independent variables where $x=t$ and $y=u$. The function can be represented then as $$f(t,u)=\langle t,u,t^2+u^2-2tu\rangle$$We can represent its tangent by deriving component wise: $$f'(u,t)=\langle 1, 1, \frac{\partial z}{\partial x}\frac{\partial x}{\partial t}+\frac{\partial z}{\partial y}\frac{\partial y}{\partial u} \rangle$$Which would be: $$f'(u,t)=\langle 1, 1, 0\rangle$$So the tangent appears to be constant. Now the gradient, which will be the normal, will again add a new component $w$ to be the level curve, and denote the new curve as: $w=t^2+u^2-2tu-z$ so the normal will be: $$\nabla w=\langle 2t-2u,2u-2t,-1\rangle$$
# Curl
The curl of a vector field is denoted by the symbol $\nabla\times$. The symbol $\nabla$ is the symbol for the gradient, but it does not seem to be the gradient of a function. Instead we will be abusing notation! $\nabla$ will instead denote a vector of operators, specifically the partial derivatives: $$\nabla=\begin{bmatrix}\frac{\partial}{\partial x} \\ \frac{\partial}{\partial y} \\ \vdots\end{bmatrix}$$The $\times$ will denote the [[Algebraic Structures#Grassman Algebra (Exterior Algebra)|cross product]], which for an operation $a\times b$ can be expressed as the determinant $$\begin{vmatrix}i & j & k \\ a_0 & a_1 & a_2\\b_1 & b_2 & b_3\end{vmatrix}$$where $i, j, k$ are the basis vectors. Therefore the curl of some vector field $F=\langle f_1,f_2,f_3\rangle$ denoted $\nabla\times F$ is:
$$\nabla\times F=\text{curl}(F)=\begin{vmatrix}i & j & k \\\frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z}\\f_1 & f_2 & f_3\end{vmatrix}$$where you would originally have multiplied together the components of the second row with the third, you will instead apply their derivative. That is: $\frac{\partial}{\partial x}\cdot f_2\equiv \frac{\partial f_2}{\partial x}$.

You can intuitively think of curl as which direction and axis a particle spins/rotates when dropped in that specific location. 
# Divergence
The divergence of a vector field is denoted by $\nabla \cdot$ which similar to the curl, we can abuse the notation to get what it's trying to tell us. The $\nabla$ is a vector of operators while the $\cdot$ denotes the dot product, or scalar product. Therefore the divergence of some vector field $F=\langle f_1,f_2,f_3\rangle$ denoted $\nabla\cdot F$ is: $$\text{div}(F)=\nabla\cdot F=\frac{\partial f_1}{\partial x}+\frac{\partial f_2}{\partial y}+\frac{\partial f_3}{\partial z}$$Once again, where you would originally have multiplied together the components on similar positions, you will instead apply their derivative.

You can intuitively think of divergence as how much a particular particle gets sucked in or blown out of a particular sink or source. The 3Blue1Brown video I saw states that, if you view the vector field as a liquid in flux, then the divergence tells you how much fluid is being generated:
2. A source will be positive. (Producing)
3. A sink will be negative. (Sucking in)
# Checking for Continuous Second-Order Partial Derivatives
If $f$ is a function of three variables, that has continuous second-order partial derivatives, then: $$\nabla\times(\nabla f)=0i+0j+0k=0$$
## Conservative Vector Fields
Conservative vector fields $F$ are those for which there exist some scalar function $f$ which we denote the potential, such that $F=\nabla f$. The theorem for checking for continuous second order partial derivatives then tells us that $F=\nabla f$ therefore: $$\text{If } F\text{ is conservative, then } \nabla\times F=0$$
### Theorem for Curl
If $F$ is a vector field defined on all $\mathbb{R}^3$ whose component functions have continuous partial derivatives and $\nabla\times F=0$, then $F$ is a conservative vector field.
### Theorem for Divergence of Curl
If $F=Pi+Qj+Rk$ is a vector field on $\mathbb{R}^3$ and $P, Q, R$ have continuous second-order partial derivatives, then: $$\nabla\cdot(\nabla\times F)=0$$
This is intuitive since the components of the curl will look like: $$\langle \frac{\partial F}{\partial z}-\frac{\partial F}{\partial y}, \frac{\partial F}{\partial z}-\frac{\partial F}{\partial x}, \frac{\partial F}{\partial y}-\frac{\partial F}{\partial x}\rangle$$And since each component vector does not depend on another, then the partial derivatives with respect to each component will zero out.
### Solving Conservative Fields
Here's an example from "Calculus Transcendentals". Let $$F(x,y,z)=y^2z^3 i+2xyz^3+3xy^2z^2k$$
Be our conservative vector field (assume its already conservative). We can find its corresponding scalar function by denoting that if $$\nabla f=F\Rightarrow F=\langle f_x, f_y,f_z\rangle$$
meaning that $$\int f_x dy =\int y^2z^3 dy=xy^2z^3+g(y,z)=f(x,y,z)$$$$\frac{\partial}{\partial y}f(x,y,z)=f_y\Rightarrow 2xyz^3+g'(y,z)=2xyz^3$$
Solving for $g'(y,z)$ we get that $g'(y,z)=0$ which tells us that $g$ does not depend on $y$ or that $g(y,z)=h(z)$. We repeat the process giving us that: $$\frac{\partial}{\partial z}f(x,y,z)=f_z\Rightarrow3xy^2z^2+h'(z)=2xy^2z^2$$Solving for $h'(z)$ we get $0$ and so our scalar field is finally $$xy^2z^3+K$$
Where $K$ is constant term (like $C$).
# Curl-Free Vector Fields
A vector field $\vec{F}$ is said to be ==**curl free**== if any of the following conditions holds:
1. $\nabla\times \vec{F}=\vec{0}$
2. When the [[Line Integrals#Closed Line Integral|closed line integral]] $\oint_C \vec{F}d\vec{r}=0$
3. $\vec{F}=\nabla f$ for some $f$.
# Divergence-Free Vector Fields
A vector field $\vec{F}$ is said to be divergence free if:
1. $\nabla\cdot \vec{F}=0$
2. $\int_D \vec{F}dA=0$ where $D$ is a closed surface.
3. $\vec{F}=\nabla\times \vec{G}$ for some $\vec{G}$.
# Flow Lines
A flow line $\vec{x}(t)$ is a path traced by a vector field $\vec{F}$. You can think of it as $$\vec{x}'(t)=\vec{F}(\vec{x}(t))$$
## Definition
A more formal definition goes as follows:

Let $X\subseteq \mathbb{R}^n$. Then a flow line of a vector field $\vec{F}:X\to\mathbb{R}^n$ is a differentiable path $\vec{x}: I\to \mathbb{R}^n$ with the property that $$\forall t\in I(\vec{x}'(t)=\vec{F}(\vec{x}(t)))$$
## Properties
1. The flow lines of some gradient field $\nabla F$ are perpendicular to $F$. This is due to the fact that $\nabla F$ is perpendicular to $F$, and the flow lines simply follow the path of $\nabla F$.
# References
1. [Calculus Early Transcendentals](https://archive.org/details/stewart-j.-clegg-d.-watson-s.-calculus.-early-transcendentals-9ed-2020)
2. [3Blue1Brown Divergence and curl: The language of Maxwell's equations, fluid flow, and more](https://www.youtube.com/watch?v=rB83DpBJQsE)
3. [The Geometry of Static Fields 17.9](https://books.physics.oregonstate.edu/GSF/curlfree.html) and [17.10](https://books.physics.oregonstate.edu/GSF/divfree.html)
