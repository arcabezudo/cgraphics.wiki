### Definitions:

_Coordinate System_ - is the mathematical convention of assigning coordinates to points. \
_Coordinate Frame_ - a specific origin and basis/directions/axes that defines the coordinate system in a particular space.

_Orthonormal Basis Frame:_ `A perpendicular unit length set of vectors`
* _Basis_ - a set of vectors that can describe any vector in the space
* _Ortho_ - means perpendicular.  the three axis meet at **90°**

$$\hat{\mathbf{x}} \cdot \hat{\mathbf{y}} = \hat{\mathbf{y}} \cdot \hat{\mathbf{z}} = \hat{\mathbf{z}} \cdot \hat{\mathbf{x}} = 0$$

* _Normal_ - unit length. each basis vector has a unit length  of 1

$$\hat{|\mathbf{x}|} = \hat{|\mathbf{y}|} = \hat{|\mathbf{z}|} = 1$$

A vector can be written as the sum of it's projections onto unit basis vectors $\hat{\mathbf{x}}, \hat{\mathbf{y}}, \hat{\mathbf{z}}$

Thus if we remember that vector projection formula we can derive that vector:

$$\mathrm{proj}_\mathbf{B}(\mathbf{A}) = \frac{\mathbf{A} \cdot \mathbf {B}}{\|\mathbf {B}\|^2}\mathbf {B}$$

Since $\hat{|\mathbf{x}|}, \hat{|\mathbf{y}|}, \hat{|\mathbf{z}|}$ are unit vectors. The denominator is 1 and therefore can be removed.

$$\mathbf{p} = \left (\mathbf{p} \cdot \mathbf{u} \right)\mathbf{u} + \left(\mathbf{p} \cdot \mathbf{v}\right)\mathbf{v} + \left(\mathbf{p} \cdot \mathbf{w}\right)\mathbf{w}$$

Orthonormal coordinate frames can be used to represent many things. For example:
* World coordinate frame — origin and X/Y/Z axes defining the world.
* Camera coordinate frame — origin and axes attached to the camera.
* Object/local coordinate frame — origin and axes attached to an object.

## Constructing an Orthonormal Coordinate Frames

**Why?** Imagine you know one direction vector $\mathbf{A}$. We want to construct a complete 3D coordinate frame around it.

For example a camera has a viewing direction, but a viewing direction alone does not tell us how the camera is rotated around that direction. You'll need a second vector that represents a preferred up direction.

Given:
* $\mathbf{A}$ -- the primary direction (e.g. viewing direction)
* $\mathbf{B}$ -- the reference direction (e.g world up)
* $\mathbf{A}$ and $\mathbf{B}$ are neither orthogonal nor unit norm.

We can accomplish this by constructing three mutually perpendicular unit vectors: $\mathbf{W}, \mathbf{U},$ and $\mathbf{V}$

* $\mathbf{W}$ and $\mathbf{U}$ are not orthogonal or unit norm.
* We need to find a third Vector, $\mathbf{V}$
* Remember! The result of cross product is a vector perpendicular to both original vectors.

1. Normalize the primary direction by turning $\mathbf{A}$ into a unit vector:

$$\mathbf{W} = \frac{\mathbf{A}}{|\mathbf{A}|}$$

2. Construct the perpendicular direction, Find $\mathbf{U}$.

$$\mathbf{U} = \frac{\mathbf{B} \times \mathbf{W}}{|\mathbf{B} \times \mathbf{W}|}$$

3. Construct the final direction, Find $\mathbf{V}$

$$\mathbf{V} = \mathbf{W} \times \mathbf{U}$$
