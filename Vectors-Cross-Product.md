#### Definition:

The idea of the cross product is the **area** of a parallelogram spanned by $\mathbf{A} and \mathbf{B} $

* cross product is orthogonal (at right angles **90°**  to each other) to two initial vectors
* two vectors are orthogonal if their dot product is zero. This means they are perpendicular, even in higher-dimensional spaces.
* useful in constructing coordinate systems (will get to later)
* the result of cross product is a new vector that is orthogonal to both original vectors. 

<table>
  <tr>
    <td align="center">
      <img src="https://upload.wikimedia.org/wikipedia/commons/5/5f/Cross-product-with-area.svg">
      <br>
      <em>Figure 1:</em>
    </td>
    <td align="center">
      <img src="https://www.sharetechnote.com/image/EngMath_Matrix_CrossProduct_01.png" width="480">
      <br>
      <em>Figure 2:</em>
    </td>
  </tr>
</table>

#### Properties:

$\mathbf{X} \times \mathbf{Y} = \mathbf{Z}$ 

$\mathbf{Y} \times \mathbf{Z} = \mathbf{X}$ 

$\mathbf{Z} \times \mathbf{X} = \mathbf{Y}$

_Flip the axis and you get the negative (see: Figure 1)_

$\mathbf{Y} \times \mathbf{X} = \mathbf{-Z}$

$\mathbf{Z} \times \mathbf{Y} = \mathbf{-X}$

$\mathbf{X} \times \mathbf{Z} = \mathbf{-Y}$

$\text{cross product equals cross product with vectors swapped places and first vector negated}$
* $\mathbf{A} \times \mathbf{B} = \mathbf{-B} \times \mathbf{A} $

$\text{cross product of vector with itself is zero}$
* $\mathbf{A} \times \mathbf{A} = \mathbf{0} $

$\text{associativity}$
* $\mathbf{A} \times \left(\mathbf{B} + \mathbf{C} \right)  = \mathbf{A} \times \mathbf{B} + \mathbf{A} \times \mathbf{C}$

$\text{scaling a vector, scales the whole cross product}$
* $\mathbf{A} \times \left(\mathbf{KB}\right) = \mathbf{K}\left(\mathbf{A} \times \mathbf{B} \right)$


#### Formulas:

**Magnitude** of cross product:
* Tells you how long the resulting vector is, but not the direction it points.

$$
|\mathbf{A} \times \mathbf{B}| = |\mathbf{A}||\mathbf{B}|\sin(\theta)
$$

**Component** formula gives you a vector:

$$\mathbf{A} \times \mathbf{B} = 
\begin{vmatrix} 
\mathbf{i} & \mathbf{j} & \mathbf{k} \\
A_x & A_y & A_z \\
B_x & B_y & B_z
\end{vmatrix} =
\begin{array}{c}
A_x\hat{\mathbf{x}} + A_y\hat{\mathbf{y}} + A_z\hat{\mathbf{z}} \\
\times \\
B_x\hat{\mathbf{x}} + B_y\hat{\mathbf{y}} + B_z\hat{\mathbf{z}}
\end{array} =
\begin{pmatrix} 
A_yB_z - A_zB_y \\
A_zB_x - A_xB_z \\
A_xB_y - A_yB_x
\end{pmatrix}$$

**matrix-vector multiplication:** 

_notation:_
* special convention for turning a vector into matrix representing cross product, $$[\vec A]_\times$$
* this states that we should build a special **skew-symmetric matrix** from $\mathbf{A}$

$$
[\vec A]_\times =
\begin{pmatrix}
0    & -A_z & A_y \\
A_z  & 0    & -A_x \\
-A_y & A_x  & 0
\end{pmatrix}
$$


Now we can state that the cross product of $\mathbf{A} \times \mathbf{B} = [\vec A]_\times \mathbf{B}$

$$
[\vec A]_\times \mathbf{B} =
\begin{pmatrix}
0    & -A_z & A_y \\
A_z  & 0    & -A_x \\
-A_y & A_x  & 0
\end{pmatrix}
\begin{pmatrix}
B_x \\
B_y \\
B_z
\end{pmatrix} =
\begin{pmatrix} 
A_yB_z - A_zB_y \\
A_zB_x - A_xB_z \\
A_xB_y - A_yB_x
\end{pmatrix}$$
$$

