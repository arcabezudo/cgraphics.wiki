### What is a Normal?

A normal is a vector perpendicular to a surface, plane, or other geometric object at a particular point.

<br>
<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a5/Normal_vectors2.svg/1280px-Normal_vectors2.svg.png" width=350px>
  <p><em>Figure 1: A polygon with it's two normals.</em></p>
</div>
<br>

When transforming an object, the surface normal must be transformed appropriately to remain perpendicular to the transformed surface.

* Translation: normals are unaffected.
* Rotation: normals rotate with the surface and can be transformed directly by the rotation matrix.
* Uniform scaling: normals can be transformed by the same linear transformation and then normalized.
* **Non-uniform scaling:** normals must generally be transformed using the inverse transpose.
* **Shearing:** normals must generally be transformed using the inverse transpose.
* **Reflection/negative scaling:** normals can change orientation; the inverse-transpose rule still applies, with winding/orientation handled appropriately.

<br>
<div align="center">
  <img src="https://math.hws.edu/graphicsbook/c7/normal-transform.png" width=600>
  <p><em>Figure 2: Effects of a shear on Normal</em></p>
</div>

#### Normal Transform Equation

Consider:

points on a surface and geometric locations around it

Tangents are geometric locations on a surface. They transform the same way that surface transforms \
Therefore Transforms of tangents occur using matrix multiplication. $t′ = Mt$

Normal should transform with a different matrix that can correctly transform it. $n′ = Qn$

So what is the matrix $Q$ ?

Normal has to be 90 degrees with respect to the tangents. $(n′)^Tt′ = 0$

Therefore:

$$t′ = Mt$$
$$n′ = Qn$$

$$(n′)^Tt′ = 0$$

$$Qn^T = n^T Q^T$$
$$
n^{T} Q^T Mt = 0
$$ 


$$
(n')^{T}t' = 0
\quad\Rightarrow\quad
Q^{T}M = I
$$

$$Q^T = (M^{-1})$$
$$Q = (M^{-1})^T$$

$$n′ = (M^{-1})^tn$$

Applies to the upper 3 X 3 Matrix only.
* doesn't apply to homogenous coordinates
* doesn't apply to translation

       
