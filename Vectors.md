# Vectors and Dot Products
***

* Length and direction are all that matter.
* Absolute Position not important.
* Used to store offsets, displacements, locations.
* Positions are not vectors

**Vector Notation Style:**
* is usually written with an arrow and lower case character. $\vec{a}$
* or in bold with a capital character. $\mathbf{A}$ (_this wiki uses this notation style_)

**Vector Forms:**
* Vector is usually given in component form. $\mathbf{A} = (A_x, A_y)$
* the components specify how far right to go $\mathbf{A_x}$ and how far vertically $\mathbf{A_y}$
* Vector can be shown as a column vector/matrix.

$$\mathbf{A} =
\begin{bmatrix}
A_x \\
A_y
\end{bmatrix}
$$

* or as row vector called a transpose (important for when we get to matrix multiplication).

$$\mathbf{A}^T =
\begin{bmatrix}
A_x & A_y
\end{bmatrix}
$$


**Magnitude** is a vectors length\
Magnitude written as: $|\mathbf{A}|$
* The formula to find a vectors magnitude is the Pythagorean theorem

$$
|\mathbf{A}| = \sqrt{A_x^2 + A_y^2}
$$


## Vector Addition (cartesian method):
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

## Vector Multiplication:

Two major multiplication methods for vectors
* Dot/Scalar product
* Cross/Vector product
* Orthonormal bases and coordinate frames

### Dot(scalar) product

The dot product measures how much one vector points in the direction of another. The result of a dot product is a Scalar.

<table>
  <thead>
    <tr>
      <th>Relationship</th>
      <th>Angle</th>
      <th>Dot Product</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Same direction →</td>
      <td>0°</td>
      <td>+|A||B|</td>
    </tr>
    <tr>
      <td>Perpendicular ↑ →</td>
      <td>90°</td>
      <td>0</td>
    </tr>
    <tr>
      <td>Opposite direction ← →</td>
      <td>180°</td>
      <td>−|A||B|</td>
    </tr>
  </tbody>
</table>

The dot product is commutative:

$$
\mathbf{A} \cdot \mathbf{B} = \mathbf{B} \cdot \mathbf{A}
$$

Thus if you know the components, you can simply multiply:

$$\mathbf{A} \cdot \mathbf{B} = \mathbf{A_x} \mathbf{B_x} + \mathbf{A_y}\mathbf{B_y}$$

If you know the magnitude, but not the components. We must multiply the magnitude by the angle between two vectors:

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

### Projections 

($\mathbf{A}$ on $\mathbf{B}$) 

Projecting vector $\mathbf{A}$ onto vector $\mathbf{B}$ means finding the part of $\mathbf{A}$ that points in the direction of $\mathbf{B}$.

Think of it as the **shadow of $\mathbf{A}$ onto the direction of $\mathbf{B}$**.

#### Scalar Projection

The scalar projection tells you **how much** of $\mathbf{A}$ points in the direction of $\mathbf{B}$.

We can think of it as wanting to know the length of $\mathbf{A}$ that lies in the direction of $\mathbf{B}$. To calculate that, we multiply the magnitude of $\mathbf{A}$, which is $|\mathbf{A}$|, by the cosine of the angle between $\mathbf{A}$ and $\mathbf{B}$, which is $(\cos(\theta))$.

The formula can be derived from the dot product:

$$\mathbf{A} \cdot \mathbf{B} = |\mathbf{A}||\mathbf{B}|\cos(\theta)$$

$$\frac{\mathbf{A} \cdot \mathbf{B}}{|\mathbf{B}|} = \frac{|\mathbf{A}||\mathbf{B}|\cos(\theta)}{|\mathbf{B}|}$$

Thus:

$$\mathrm{comp}_\mathbf{B}(\mathbf{A}) = \frac{\mathbf{A} \cdot \mathbf{B}}{|\mathbf{B}|} = |\mathbf{A}|\cos(\theta)$$



where $\theta$ is the angle between $\mathbf{A}$ and $\mathbf{B}$.

#### Vector Projection

The vector projection gives you the **actual vector** representing that portion of $\mathbf{A}$.\
It is a vector that points in the direction of $\mathbf{B}$ and has a length of 1.

To get the vector projection we must.
1. Get the scalar projection (_shown above)_.
2. Find the unit vector in the direction of $\mathbf{B}$. A unit vector has a length of 1.

$$\hat{B} = \frac{B}{|B|}$$

3. Multiply them
* `Vector projection = scalar projection X unit direction vector`

$$\mathrm{proj}_\mathbf{B}(\mathbf{A}) = \mathrm{comp}_\mathbf{B}(\mathbf{A}) \hat{B}$$

$$\mathrm{proj}_\mathbf{B}(\mathbf{A}) = \left(\frac{\mathbf{A} \cdot \mathbf {B}}{\|\mathbf {B}\|}\right) \left(\frac{\mathbf {B}}{\|\mathbf {B}\|}\right)$$

$$\mathrm{proj}_\mathbf{B}(\mathbf{A}) = \frac{\mathbf{A} \cdot \mathbf {B}}{\|\mathbf {B}\|^2}\mathbf {B}$$

The resulting vector is parallel to $\mathbf{B}$.

#### In Simple Terms

- **Scalar projection** → how much of $\mathbf{A}$ points along $\mathbf{B}$
- **Vector projection** → the actual vector pointing along $\mathbf{B}$
