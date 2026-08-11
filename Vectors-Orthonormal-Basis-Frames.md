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

## Constructing Coordinate Frames

**Why?** Imagine you have vector $\mathbf{A}$ that represents the viewing direction. You want to construct an orthonormal basis from that vector. Let's say for instance a camera coordinate frame. You'll need a second vector.

We can accomplish this by associating a vector, $\mathbf{W}$ with $\mathbf{A}$, and $\mathbf{V}$ with $\mathbf{B}$
* $\mathbf{W}$ and $\mathbf{U}$ are not orthogonal or unit norm.
* We need to find a third Vector, $\mathbf{U}$

1. Find $\mathbf{W}$

$$\mathbf{W} = \frac{\mathbf{A}}{|\mathbf{A}|}$$

2. Find $\mathbf{U}$

$$\mathbf{U} = \frac{\mathbf{B} \times \mathbf{W}}{|\mathbf{B} \times \mathbf{W}|}$$

3. Find $\mathbf{V}$

$$\mathbf{V} = \mathbf{W} \times \mathbf{U}$$
