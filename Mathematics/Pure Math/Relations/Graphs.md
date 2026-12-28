# Associating Matrices to Relations
If $A=\{a_1, ..., a_m\}$ and $B=\{b_1,...b_n\}$ then for $R\subseteq A\times B$ the matrix $M_R$ is defined as: $$r_{ij}=\begin{cases}{1:   (a_i,b_j)\in R\\0:   (a_i,b_j)\not\in R}\end{cases}$$
Given an example matrix for the set $A=\{1,2,3\}$ and $B=\{a,b\}$ with [[Types of Orders|order]] $a_1=1,a_2=2.a_3=3$ and $b_1 = a, b_2 = b$, and a relation $R=\{(1,a), (1,b), (3,b)\}$, then the matrix is: $$M_R=\begin{bmatrix}1 & 1 \\ 0 & 0 \\ 0 & 1\end{bmatrix}$$

# Associating Digraphs to Relations
A directed graph is a relation $R\subseteq A\times A$ where $A$ contains the ==**vertices**== and the relation $R$ are the ==**directional edges**==. 
## Definitions
1. We say $a\to b$ when $(a,b)\in R$.
2. A loop is formed when $a\to a$.
3. The adjacency matrix of the graph is the matrix formed by the relation $M_R$.
# Degrees of a Graph
For a vertex $a$, the degree of output $d^+(a)$ is the number of directed edges leading out to some other vertex. The degree of input $d^-(a)$ is the number of directed edges leading towards $a$.
# Weights in Graphs
We can add weights to a graph $G=(V, E)$ as: $$\text{wt}(a\to b)=f(a,b)$$where $\text{wt}: E\to \mathbb{R}$. The total weight of some subedge-list $F\subseteq E$ is: $$\text{wt}(F)=\sum_{e\in F}\text{wt}(e)$$
## Matriz de Transferencia
According to my discrete math professor, a useful weight to use is: $$\text{wt}(a\to b)=(-1)^{a+b}$$This matrix is just the matrix of adjacency with weights instead of $1$.
### Example with de Bruijin's Graph
The graph: $$\mathbb{F}^3=\{(a,b,c)|a,b,c\in\{0,1\}\}$$
Consider the relation: $\sim$ where $$(a_1,b_1,c_1)\sim (a_2,b_2,c_2)\Leftrightarrow (b_1=a_2\wedge c_1=b_2)$$The matrix formed by this graph, using lexicographical order is: $$\begin{bmatrix}1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 1 & 0 & 0 & 0 & 0 \\ 0 &0 &0 &0 & 1 & 1 &0 &0  \\0 &0 &0 &0 &0 &0 & 1& 1\\1 & 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 1 & 0 & 0 & 0 & 0 \\ 0 &0 &0 &0 & 1 & 1 &0 &0  \\0 &0 &0 &0 &0 &0 & 1& 1\end{bmatrix}$$
This type of matrix is called (matriz 2-circulante) 
## Counting Degrees Theorem
In a finite digraph: $$\sum_{a\in A}{d^+(A)}=\sum_{a\in A}{d^-(a)}$$
### Using Matrices
We can count $d^+(a)$ of a vertex in a graph by counting the $1$'s in the row of a matrix, and $d^-(a)$ by counting the columns. Considering that the sum of all $1$'s is the same regardless of how you sum them, it gives the proof to the theorem above.
# Walks
A walk of length $k$ of $a, b$ is $$a\to x_1\to x_2\to ...\to x_{k-1}\to b$$ e.g. the number of arrows it took to reach $b$. It is also just the number of relations used in $R$, we can denote walks of $k$ length as $$a R^k b$$
The set of all walks is
$$R^\infty =\bigcup_{k=1}^\infty{R^k}$$
Another definition to note is reachability. Consider: $$\Delta_A = \{(a,a)| a\in A\}$$
A vertex is reachable if it is in: $$R^*=\Delta_A\cup R^\infty$$
## Product of Matrices with Walks
Consider the new matrix product $M_R^2=M_R\odot M_R$. We treat products as $\wedge$ and sums as $\vee$ so we write this as just the matrix multiplication with those operations replaced.
# Trees
Let $A\neq \emptyset$, and $T\subseteq A\times A$. Then $T$ is a tree, if there exists $v_0\in A$ s.t.
1. $\forall v \neq v_0, !\exists (v_0, v)\in T^\infty$, alternatively we could say that $T$ is [[Relations#Antitransitive|antitransitive]]
2. $T$ is [[Relations#Antireflexive|antireflexive]].
3. $T$ is [[Relations#Asymmetric|asymmetric]]
## Theorem
Let $(T, v_0)$ be a directed tree, then:
1. $T$ has no cycles (by consequence of antireflexivity)
2. The root $v_0$ is unique
3. $d^-(v_0)=0$ and $\forall v\in V$ s.t. $v\neq v_0$, then $d^-(v)=1$
## Siblings
If $(u_1, v_1), (u_1,v_2)\in T$ then $v_1, v_2$ are siblings.
## Leaves
If $d^+(v) =0$ then $v$ is a leaf node.
## Levels
The level of a node $v$ is the length of the walk to reach it from the root $v_0$. We can denote it as: $$\text{level}(v): A\to \mathbb{N}$$
### Height of Tree
The height of the tree is denoted as: $$h(T)=\max\{\text{level}(v)|v\in A\}$$
## Ordered Tree
A Tree is said to be ordered, if $\forall v\in A$, their children have some linear order defined on them.
## $n$-Tree
For $n\geq 1$, an $n$-tree is a tree $(T, v_0)$, over $A$ such that $\forall v\in A$ then $$d^+(v)\in [0, n]\subseteq \mathbb{N}$$Where a $0$ would denote a leaf node.
### Internal Vertex
Is a vertex that has descendants, e.g. child vertices.

### Theorem of Quantity of Vertices
Let $T$ be an $n$-tree over $A$ where $A$ is finite with $n\geq 2$, and height $h$. Then in the level $j\in [0,h]$ there are at most $n^j$ vertices and $$|A|\leq \frac{n^{h+1}-1}{n-1}$$
### Theorem of Quantity of Internal Vertices
Let $T$ be an $n$-tree with $n\geq 2$ and $I$ be the number of Internal vertices and $L$ the number of leaves. Then:
$$\begin{matrix} L=(n-1)I+1
\\|A|=nI+1\end{matrix}$$
## Subtrees
For some vertex $v$ of $(T, v_0)$, let $B$ be the set formed by $v$ and their descendants. Then $$T(v)=T\cap (B\times B)$$This is then called a subtree with root $v$.
### Theorem of Subtrees
$\forall v$ from the tree $(T, v_0)$, the relation $T(v)$ is a tree with root $v$.
## Operations on Directed Binary Trees
If we have a notion of left and right children, we denote the operation which brings the node $v$ to one of its children as $L(v)$ for left node and $R(v)$ for the right node.
## Searching
There's various ways we could run through the order of a tree:
1. Preorder: Root $\to$ Left $\to$ Right
2. Inorder: Left $\to$ Root $\to$ Right
3. Postorder: Left $\to$ Right $\to$ Root
# Generator Trees
A generator tree is some tree $T$ such that such that the sum of their weights is lesser than or equal to any other generator tree. $$\text{wt}(T)\leq \text{wt}(S)$$
A generator tree is then a subgraph $T=(V,E_T)$.

## Connected Graph
A connected graph is one where every vertex in the graph can be reached through a path.
## Cyclic and Acyclic Graphs
A cyclic graph is one where there is a closed path with no repeating vertices, e.g. a $a\to b\to c\to a$. The path $a\to b\to a$ is not a cyclic graph. If it does not accomplish this property, then it is acyclic. ==**All trees are connected and acyclic graphs**==. 
# Fusing Vertices
To fuse to vertices $a,b$ in a graph, we make the new fused vertex (Call it $c=a=b$) by making  the neighbors of $c$ the neighbors of $a, b$, without any loops (e.g. relations of the form $(c,c)$). We can also refer to this as the union of neighbors of $a, b$ without $a, b$.