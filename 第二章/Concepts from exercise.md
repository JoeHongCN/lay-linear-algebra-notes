# Concepts from exercise

### Nilpotent
这是一个关于矩阵的性质。如果一个矩阵是 *nilpotent of index k* 的，那么它满足：

$$
A^j \ne 0\text{ for } j =1, 2,\dots k-1 \text{ and } A^k = 0
$$

比如说下面两个矩阵就是 *nilpotent* 的：

$$
\begin{bmatrix}
1 & -1 & 0 \\
1 & -1 & 0  \\
0 & 0 & 0
\end{bmatrix}
\begin{bmatrix}
0 & 1 & 2 \\
0 & 0 & 3 \\
0 & 0 & 0
\end{bmatrix}
$$

### Pauli spin matrices
说的是下面两个矩阵：

$$
A = \begin{bmatrix}
1 & 0 \\
0 & -1
\end{bmatrix}
$$

$$
B=\begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}
$$

它们满足这么两个性质：

$$
A^2=B^2 =I
$$

$$
AB=-BA\text{ (anticommute)}
$$

### Vandermonde matrix
说的是这样一个矩阵：

$$
V = \begin{bmatrix}
1 & x _{1} & x_{1}^2 & \dots & x_{1}^{n-1} \\
1 & x _{2} & x_{2}^2 & \dots & x_{2}^{n-2} \\
\vdots & \vdots & \vdots &  & \vdots \\
1 & x _{n} & x_{n}^2 & \dots & x_{n}^{n-1}
\end{bmatrix}
$$

这个矩阵被应用于信号处理，修正码和多项式插值中。  
比如说对于一个 $`ℝ^n`$ 中的向量 $`\mathbf{}{y} = (y_{1},y_{2},\dots,y_{n})`$，我们假设有这样一个向量 $`\mathbf{c} = (c_{0},\dots c_{n-1})`$ 满足 $`V\mathbf{c} = \mathbf{y}`$，然后，我们确定一个多项式

$$
p(t) = c _{0}+c_{1}t+c_{2}t^2+\dots+c_{n-1}t^{n-1}
$$

容易验证，这个多项式过$`(x_{1},y_{1}),(x_{2},y_{2}),\dots,(x_{n},y_{n})`$这样这个多项式就是一个 *interpolating polynomial for the points...*  
同时，如果 $`x_{i}`$ 两两不同，那么我们就可以知道 $`V`$ 的各列是线性无关的。如果它们线性相关，我们就可以找到一个向量使得 $`V\mathbf{x} = \mathbf{0}`$，这就会对应一个 $`n-1`$ 次多项式，但是这个多项式有 $`n`$ 个解，矛盾，所以 $`V`$ 的各列是线性无关的。  
既然线性无关，那么 $`V`$ 一定可逆。所以对于任意的 $`\mathbf{y}`$，我们都能找到唯一的 $`\mathbf{c}`$ 使得 $`V\mathbf{c} = \mathbf{y}`$，只需要取 $`\mathbf{c} = V^{-1}\mathbf{y}`$ 就可以了。
