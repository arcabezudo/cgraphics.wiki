### What is a Normal?

An object that is perpendicular to a given object. In computer graphics, this would generally be a vector that is perpendicular to a plane or other object.

<br>
<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a5/Normal_vectors2.svg/1280px-Normal_vectors2.svg.png" width=350px>
  <p><em>Figure 1: A polygon with it's 2 normals.</em></p>
</div>
<br>

When transforming an object, the surface normal becomes distorted. This is a consequence of the transformation. We must take steps to correct the normal.

<br>
<div align="center">
  <img src="https://math.hws.edu/graphicsbook/c7/normal-transform.png" width=600>
  <p><em>Figure 2: Effects of transformation on Normal</em></p>
</div>

#### Correcting Normal after Transform

Consider:

$Transform -> Matrix(transform) and  normal -> Qn$       
