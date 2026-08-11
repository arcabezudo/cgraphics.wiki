## Matrices 

Can be used to transform points (vectors)

Array of numbers ( m $\times$ n, m = rows, n = columns )

$$\begin{pmatrix} 
M_1N_1 \qquad M_1N_2 \\
M_2N_1 \qquad M_2N_2 \\
M_3N_1 \qquad M_3N_2
\end{pmatrix}$$

### Operations on a Matrix
***

#### Addition and Multiplication by a scalar
<br>
<br>

#### Matrix-Matrix Multiplication

$$\begin{pmatrix} 
A \qquad B \\
C \qquad D \\
E \qquad F
\end{pmatrix} 
\begin{pmatrix} 
3 \qquad 6 \qquad 9 \qquad 4 \\
2 \qquad 7 \qquad 8 \qquad 3
\end{pmatrix} =
\begin{pmatrix} 
3A+2B \qquad 6A+7B \qquad 9A+8B \qquad 4A+3B  \\
3C+2D \qquad 6C+7D \qquad 9C+8D \qquad 4C+3D \\
3E+2F \qquad 6E+7F \qquad 9E+8F \qquad 4E+3F
\end{pmatrix}
$$

* **Rule** to multiply two matrices
<br>

$$\Large  \text{number of columns in } M_1  == \text{number of rows in } M_2$$

<br>

$$\begin{pmatrix} 
1 \qquad 3 \\
5 \qquad 2 \\
0 \qquad 4
\end{pmatrix}
\begin{pmatrix} 
\color{red}3 \qquad \color{blue}6 \qquad \color{green}9 \qquad \color{purple}4 \\
\color{red}2 \qquad \color{blue}7 \qquad \color{green}8 \qquad \color{purple}3
\end{pmatrix} =
\begin{pmatrix} 
\color{red}9 \qquad \color{blue}27 \qquad \color{green}33 \qquad \color{purple}13  \\
\color{red}19 \qquad \color{blue}44 \qquad \color{green}61 \qquad \color{purple}26 \\
\color{red}8 \qquad \color{blue}28 \qquad \color{green}32 \qquad \color{purple}12
\end{pmatrix}
$$

<br>

$$
\text{THUS} \qquad
\begin{pmatrix} 
A \qquad B \qquad C \qquad D \\
E \qquad F \qquad G \qquad H
\end{pmatrix} 
\begin{pmatrix} 
I \qquad J \\
K \qquad L \\
M \qquad N
\end{pmatrix}
\qquad \text{NOT LEGAL!!}
$$

* Non-commutative: $\mathbf{M_1M_2} \neq \mathbf{M_2M_1}$

* Associative and distributive: 
   * $\mathbf{M_1}(\mathbf{M_2 + M_3}) = \mathbf{M_1M_2 + M_1M_3}$
   * $\mathbf{(M_1 + M_2)}\mathbf{M_3} = \mathbf{M_1M_3 + M_2M_3}$

#### Matrix-Vector Multiplication

* key for transforming points(vectors)

* construct vectors as a column matrix: 

$$\text{m number of rows x 1 column}  (mx1)$$

* Example 1: 2D reflection about y-axis.

$$\begin{pmatrix} 
-1 \quad 0 \\
0 \quad 1 \\
\end{pmatrix}
\begin{pmatrix} 
X \\
Y
\end{pmatrix} =
\begin{pmatrix} 
-X \\
Y
\end{pmatrix}
$$

<div align="center">
  <img src="https://www.math-only-math.com/images/reflection-in-y-axis.png" alt="Description">
</div>


#### Transpose Matrix

### Transpose

The **transpose** of a matrix swaps its rows and columns.

Each row in the original matrix becomes a column in the transposed matrix:

* **Row 1 → Column 1**
* **Row 2 → Column 2**
* **Row 3 → Column 3**
* and so on.

$$
M =
\begin{pmatrix}
A & B & C\\
D & E & F
\end{pmatrix}
\qquad\Longrightarrow\qquad
M^\top =
\begin{pmatrix}
A & D\\
B & E\\
C & F
\end{pmatrix}
$$

* Applies to Matrix Inverse
   * To transpose the product of two matrices. You reverse the order and transpose the individual matrices.

$$\mathbf{(AB)}^\top = \mathbf{B}^\top \mathbf{A}^\top $$

#### Identity Matrix and Inverses

* Has 1's along it's main diagonal, Zero's elsewhere

$$
\mathbf{I}_3 =
\begin{bmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{bmatrix}
$$

* Properties:
   *  $\mathbf{MM^{-1} = M^{-1} A = I}$
   *  $\mathbf{(M_1 M_2)^{-1}} = \mathbf{M_2^{-1}} \mathbf{M_1^{-1}}$

#### Vector Multiplication in Matrix Form

* Dot Product

$$\mathbf{A \cdot B = A^\top B = B^\top A}$$

$$
\begin{pmatrix}
A_x \quad A_y \quad A_z 
\end{pmatrix}
\begin{pmatrix}
B_x \\
B_y \\
B_z 
\end{pmatrix} =
\mathbf{(A_x B_x + A_y B_y + A_z B_z)}
$$

* Cross Product (_seen before on cross product page!_)

$$\mathbf{A} \times \mathbf{B} = 
[\vec A]_\times \mathbf{B} =
\begin{pmatrix}
0 & -A_z & A_y \\
A_z & 0 & -A_x \\
-A_y & A_x & 0
\end{pmatrix}
\begin{pmatrix}
B_x \\
B_y \\
B_z
\end{pmatrix}
$$






