## Matrices 

Can be used to transform points (vectors)

Array of numbers ( m $\times$ n, m = rows, n = columns )

$$\begin{pmatrix} 
M_1N_1 & M_1N_2 \\
M_2N_1 & M_2N_2 \\
M_3N_1 & M_3N_2
\end{pmatrix}$$

### Operations on a Matrix
***

#### Addition and Multiplication by a scalar
<br>
<br>

#### Matrix-Matrix Multiplication

$$\begin{pmatrix} 
A & B \\
C & D \\
E & F
\end{pmatrix} 
\begin{pmatrix} 
3 & 6 & 9 & 4 \\
2 & 7 & 8 & 3
\end{pmatrix} =
\begin{pmatrix} 
3A+2B & 6A+7B & 9A+8B & 4A+3B  \\
3C+2D & 6C+7D & 9C+8D & 4C+3D \\
3E+2F & 6E+7F & 9E+8F & 4E+3F
\end{pmatrix}
$$

* **Rule** to multiply two matrices
<br>

$$\Large  \text{number of columns in } M_1  == \text{number of rows in } M_2$$

<br>

$$\begin{pmatrix} 
1 & 3 \\
5 & 2 \\
0 & 4
\end{pmatrix}
\begin{pmatrix} 
\color{red}3 & \color{blue}6 & \color{green}9 & \color{purple}4 \\
\color{red}2 & \color{blue}7 & \color{green}8 & \color{purple}3
\end{pmatrix} =
\begin{pmatrix} 
\color{red}9  & \color{blue}27 & \color{green}33 & \color{purple}13  \\
\color{red}19 & \color{blue}44 & \color{green}61 & \color{purple}26 \\
\color{red}8  & \color{blue}28 & \color{green}32 & \color{purple}12
\end{pmatrix}
$$

<br>

$$
\text{THUS} \qquad
\begin{pmatrix} 
A & B & C & D \\
E & F & G & H
\end{pmatrix} 
\begin{pmatrix} 
I & J \\
K & L \\
M & N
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
-1 & 0 \\
0  & 1 \\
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

$$\mathbf{A \cdot B = A^\top B}$$

$$
\begin{pmatrix}
A_x & A_y & A_z 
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






