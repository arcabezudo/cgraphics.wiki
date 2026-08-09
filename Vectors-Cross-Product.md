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
      <em>Figure 1: A raytraced scene with an area light.</em>
    </td>
    <td align="center">
      <img src="https://www.sharetechnote.com/image/EngMath_Matrix_CrossProduct_01.png">
      <br>
      <em>Figure 2: 3D rendered using cobalt.</em>
    </td>
  </tr>
</table>

#### Formula:

$$\mathbf{A} \times \mathbf{B} = \mathbf{-B} \times \mathbf{A} $$

$$
|\mathbf{A} \times \mathbf{B}| = |\mathbf{A}||\mathbf{B}|\sin(\theta)
$$




$$\mathbf{A} \times \mathbf{B} = 
\begin{vmatrix} 
\mathbf{i} & \mathbf{j} & \mathbf{k} \\
A_x & A_y & A_z \\
B_x & B_y & B_z
\end{vmatrix} $$