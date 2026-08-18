### What is a Normal?

An object that is perpendicular to a given object. In computer graphics, this would generally be a vector that is perpendicular to a plane or other object.

<br>
<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a5/Normal_vectors2.svg/1280px-Normal_vectors2.svg.png" width=350px>
  <p><em>Figure 1: A polygon with it's 2 normals.</em></p>
</div>
<br>

When transforming an object, the surface normal becomes distorted. This is a consequence of the transformation.

<br>
<div align="center">
  <img src="https://math.hws.edu/graphicsbook/c7/normal-transform.png" width=600>
  <p><em>Figure 2: Effects of transformation on Normal</em></p>
</div>

#### Normal Transform Equation

Consider:

points on a surface and geometric locations around it

Tangents are geometric locations on a surface. They transform the same way that surface transforms \
Therefore Transforms of tangents occur using matrix multiplication. $t \rightarrow Mt$

Normals should transform with a different matrix that can correctly transform it. $n \rightarrow Qn$

So what is the matrix $Q$ ?

Normal has to be 90 degrees with respect to the tangets. $n^tt = 0$

Therefore:

$$n^tt = 0$$
$$(Qn)^t == n^t Q^t$$
$$n^t Q^tMt = 0 => Q^tM = I$$
$$ Q = (M^{-1})^t$$


Applies to the upper 3 X 3 Matrix only.
* doesn't apply to homogenous coordinates
* doesn't apply to translation

       
