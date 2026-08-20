# Perspective Projection

Perspective projection is the process of projecting a 3D object onto a 2D image plane in a way that mimics how cameras and human vision work.

It is the most common type of projection used in computer graphics. Objects that are farther away from the camera appear smaller, and parallel lines can appear to converge toward a single point.

Useful in following situations:
* Need to simulate a real world view
* Scene needs to have depth

---

## Basic Idea

<div align="center">
  <img width="587" height="268" alt="image" src="https://github.com/user-attachments/assets/abcdf557-829d-4fee-8572-f83d909fe7cf" /><p>
  <em>Figure 1: Overhead View of Screen</em>
</div>
<br>

Consider a camera looking down the (z)-axis.

The camera/eye is the **center of projection**. A point in 3D space is projected onto a **plane of projection**.

Suppose we have a point:

$$
P=(x,y,z)
$$

and the projection plane is located a distance (d) from the camera.

The projected point will be:

$$
P'=(x',y',d)
$$

The important observation is that the triangles formed by the point, the camera, and the projection plane are **similar triangles**.

### Projecting the (x) coordinate

From the similar triangles:

$$
\frac{x}{z}=\frac{x'}{d}
$$

Solving for (x'):

$$
x'=d\frac{x}{z}
$$

### Projecting the (y) coordinate

Similarly:

$$
\frac{y}{z}=\frac{y'}{d}
$$

Therefore:

$$
y'=d\frac{y}{z}
$$

The resulting projected point is therefore:

$$
P'=
\begin{bmatrix}
d\frac{x}{z} \\
d\frac{y}{z} \\
d
\end{bmatrix}
$$

The important part is that **(x) and (y) are divided by (z)**.

This is what causes distant objects to appear smaller.

---

## Why Distance Makes Objects Smaller

Consider two objects with the same physical size.

If one is close to the camera and another is farther away, their projected sizes are different because of the division by depth:

$$
x'=d\frac{x}{z}
$$

As (z) increases, the magnitude of (x') decreases.

For example, if the distance from the camera doubles:

$$
z \rightarrow 2z
$$

then:

$$
x'=d\frac{x}{2z}
$$

which is half the original projected size.

This is the mathematical basis for the familiar perspective effect:

> **Objects farther away appear smaller.**

---

# Perspective Projection Matrix

The perspective transformation can be represented using a matrix.

Using homogeneous coordinates, represent a 3D point as:

$$
P=
\begin{bmatrix}
x\
y\
z\
1
\end{bmatrix}
$$

The projection matrix from the lecture is:

$$
P=
\begin{bmatrix}
1 & 0 & 0            & 0 \\
0 & 1 & 0            & 0 \\
0 & 0 & 1            & 0 \\
0 & 0 & -\frac{1}{d} & 0
\end{bmatrix}
$$

The important difference from the transformation matrices we've seen previously is the **last row**.

For ordinary affine transformations, the last row is:

$$
\begin{bmatrix}
0 & 0 & 0 & 1
\end{bmatrix}
$$

For perspective projection, it becomes:

$$
\begin{bmatrix}
0 & 0 & -\frac{1}{d} & 0
\end{bmatrix}
$$

The lecture specifically points out that the (z) coordinate is negated because the focal plane is located at (-d), and that the resulting (w) coordinate is no longer (1).

---

## Applying the Matrix

Multiply the projection matrix by the point:

$$
\begin{bmatrix}
1 & 0 & 0            & 0 \\
0 & 1 & 0            & 0 \\
0 & 0 & 1            & 0 \\
0 & 0 & -\frac{1}{d} & 0
\end{bmatrix}
\begin{bmatrix}
x \\
y \\
z \\
1
\end{bmatrix}
$$

The result is:

$$
\begin{bmatrix}
x \\
y \\
z \\
-\frac{z}{d}
\end{bmatrix}
$$

Notice that the (w) coordinate is now:

$$
w=-\frac{z}{d}
$$

It is no longer (1).

---

# Perspective Divide

This is the crucial step.

With homogeneous coordinates, we obtain the final Cartesian coordinates by dividing by (w):

$$
x'=\frac{x}{w}
$$

$$
y'=\frac{y}{w}
$$

Using:

$$
w=-\frac{z}{d}
$$

we get:

$$
x'=\frac{x}{-\frac{z}{d}}
$$

which simplifies to:

$$
x'=-d\frac{x}{z}
$$

Similarly:

$$
y'=-d\frac{y}{z}
$$

Therefore:

$$
P'=
\begin{bmatrix}
-d\frac{x}{z} \\
-d\frac{y}{z} \\
-d \\
1
\end{bmatrix}
$$

The negative signs come from the coordinate convention used in the lecture, where the focal plane is located at (-d).

---

# Why Use a Matrix?

At first, perspective projection appears to require division:

$$
x'=-d\frac{x}{z}
$$

$$
y'=-d\frac{y}{z}
$$

A normal $(3\times3)$ or $(4\times4)$ affine transformation matrix cannot directly perform this division.

Homogeneous coordinates provide a way to represent the transformation as a matrix multiplication followed by a **perspective divide**.

The process is therefore:

$$
\boxed{
\text{3D Point}
\rightarrow
\text{Projection Matrix}
\rightarrow
\text{Homogeneous Point}
\rightarrow
\text{Perspective Divide}
\rightarrow
\text{2D Projection}
}
$$

The projection matrix produces the appropriate (w) value, and dividing by (w) introduces the required division by depth.

---

# Viewing Frustum

Perspective projection can also be visualized as a **viewing frustum**.

Instead of every point being projected onto an infinite plane, the camera defines a finite volume of visible space.

This volume is bounded by:

* Left plane
* Right plane
* Top plane
* Bottom plane
* Near plane
* Far plane

The lecture concludes by connecting perspective projection to the concept of the **viewing frustum**.

The frustum looks roughly like a truncated pyramid:

```text
             Far Plane
        ┌───────────────┐
         \             /
          \           /
           \         /
            \       /
             \     /
              \   /
               \ /
            Near Plane
```

Objects inside this volume can potentially appear in the final image.

---

# Key Idea

The most important concept to remember is that **perspective projection is fundamentally a division by depth**:

$$
x' \propto \frac{x}{z}
$$

$$
y' \propto \frac{y}{z}
$$

The projection matrix doesn't directly perform this division. Instead, it places a value related to (z) into the homogeneous (w) coordinate:

$$
w=-\frac{z}{d}
$$

The subsequent perspective divide:

$$
(x',y',z')=
\left(
\frac{x}{w},
\frac{y}{w},
\frac{z}{w}
\right)
$$

produces the perspective effect.

This is one of the major differences between **ordinary transformations** such as translation, rotation, and scaling and **perspective projection**.

Ordinary transformations can be represented as affine transformations using (4\times4) matrices. Perspective projection requires homogeneous coordinates and a perspective divide.
