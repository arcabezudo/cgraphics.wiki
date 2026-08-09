#### Definition:

The idea of the cross product is the **area** of a parallelogram spanned by $\mathbf{A} and \mathbf{B} $

* cross product is orthogonal (at right angles **90°**  to each other) to two initial vectors
* two vectors are orthogonal if their dot product is zero. This means they are perpendicular, even in higher-dimensional spaces.
* useful in constructing coordinate systems (will get to later)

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


#### Formula:


$$
|\mathbf{A} \times \mathbf{B}| = |\mathbf{A}||\mathbf{B}|\sin(\theta)
$$




$$\mathbf{A} \times \mathbf{B} = 
\begin{vmatrix} 
\mathbf{i} & \mathbf{j} & \mathbf{k} \\
A_x & A_y & A_z \\
B_x & B_y & B_z
\end{vmatrix} =
\begin{pmatrix} 
A_yB_z - A_zB_y \\
A_zB_x - A_xB_z \\
A_xB_y - A_yB_x
\end{pmatrix}$$

