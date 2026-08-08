### Linear Algebra
***

* Vectors (dot products, cross products..)
* Matrices (matrix-matrix, matrix-vector mult.._

### Vectors and Dot Products
***

* Length and direction are all that matter.
* Absolute Position not important.
* Used to store offsets, displacements, locations.
* Positions are not vectors

A vector is usually written as $\mathbf{A}$ or in bold.
* Vector is usually given in component form. $\mathbf{A} = (A_x, A_y)$
* the components specify how far right to go $\mathbf{A_x}$ and how far vertically $\mathbf{A_y}$

Magnitude is a vectors length\
Magnitude written as: $|\mathbf{A}|$
* The formula to find a vectors magnitude is the Pythagorean theorem

$$
|\mathbf{A}| = \sqrt{A_x^2 + A_y^2}
$$


#### Vector Addition (cartesian method):
Add the components of each vector

$$\mathbf{C_x} = (A_x + B_x)$$
$$\mathbf{C_y} = (A_y + B_y)$$

Then use Pythagorean theorem to find magnitude:

$$
|\mathbf{C}| = \sqrt{C_x^2 + C_y^2}
$$

Other methods:
* Parallelogram Method
* Translation Method
<img width="710" height="533" alt="image" src="https://github.com/user-attachments/assets/a4f4a671-871e-41dc-a43e-7a6d5eec60a6" />

#### Vector Multiplication:

Two major multiplication methods for vectors
* Dot/Scalar product
* Cross/Vector product

* Orthonormal bases and coordinate frames

Dot(scalar) product
The dot product is commutative:

$$
\mathbf{A} \cdot \mathbf{B} = \mathbf{B} \cdot \mathbf{A}
$$

Thus if you know the components, you can simply multiply:

$$\mathbf{A} \cdot \mathbf{B} = \mathbf{A_x} \mathbf{B_x} + \mathbf{A_y}\mathbf{B_y}$$

If the vectors are not aligned. We must multiply the magnitude by the angle between two vectors:

$$
\mathbf{A} \cdot \mathbf{B} = |\mathbf{A}||\mathbf{B}|\cos(\theta)
$$

There are two formulas to calculate Angle between two vectors:

$$
\theta =
\cos^{-1}
\left(
\frac{\mathbf{A}\cdot\mathbf{B}}
{|\mathbf{A}||\mathbf{B}|}
\right)
$$

$$
\theta =
\cos^{-1}
\left(
\frac{|\mathbf{A}+\mathbf{B}|^2 - |\mathbf{A}|^2 - |\mathbf{B}|^2}
{2|\mathbf{A}||\mathbf{B}|}
\right)
$$


