<div align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/0449ed26-3910-41e9-92d8-b16c4e5bc20b" /><p>
  <em>Figure 1</em>
</div>
<br>

### OpenGL function:

Perspective projection models the way objects appear smaller as they move farther away from the camera. In OpenGL, the perspective projection is commonly created with:

```cpp
gluPerspective(fovy, aspect, zNear, zFar);
```

The four parameters describe the viewing volume:

* **`fovy`** — vertical field of view, measured in degrees.
* **`aspect`** — width-to-height ratio of the projection plane. (viewport width / viewport height)
* **`zNear`** — distance to the near clipping plane.
* **`zFar`** — distance to the far clipping plane.

The perspective projection transforms coordinates from **eye space** into a form that can eventually be mapped to the screen.

---

### Viewing Frustrum

A frustrum is the base part of a solid cone or pyramid left over when you cut off the top tip with a plane parallel to the base.

The frustum looks roughly like a truncated pyramid:

```text
             Far Plane
        ┌───────────────┐
         \             /
          \           /
           \         /
            \       /
             \     / 
              \___/ 
            Near Plane
```

A viewing frustum is the 3D region of space in a virtual world that a camera can see and render on a screen.

Perspective projection can be visualized as a viewing frustum. Instead of every point being projected onto an infinite plane, the camera defines a finite volume of visible space.

**The Camera Point:** The camera position (or eye point) sits at the imaginary peak or apex of the full pyramid, which is behind the near plane. \
**The Rendered Space:** Any geometry located between the camera origin and the near plane falls outside the valid rendering volume and gets clipped. \
**The Boundary Planes:** The complete bounding volume relies on six specific boundaries: the left, right, top, bottom, **near**, and **far planes**.

#### Field of View in the $(Y)$-direction (fovy)

<div align="center">
  <img width="600" alt="XMDwq" src="https://github.com/user-attachments/assets/7b023bd8-8487-454c-a44e-f178d00fd443" /><p>
  <em>Figure 2</em>
</div>
<br>

#### Z mapping derivation

$$
\begin{pmatrix}
A  & B \\
-1 & 0
\end{pmatrix}
\begin{pmatrix}
z & 1
\end{pmatrix} =
\begin{pmatrix}
Az + B \\
-z
\end{pmatrix}


# Perspective Projection



---

## 1. Perspective Projection

Unlike orthographic projection, perspective projection causes objects farther from the camera to appear smaller.

Consider a point in eye space:

$$
P=(x,y,z)
$$

In the OpenGL camera coordinate system, visible objects are located along the **negative Z axis**, so a point in front of the camera has:

$$
z < 0
$$

The basic perspective projection can be derived using similar triangles.

### Similar Triangles

Suppose the projection plane is a distance $d$ from the camera.

For the horizontal coordinate:

$$
\frac{x'}{d}=\frac{x}{-z}
$$

Therefore:

$$
x'=-\frac{dx}{z}
$$

Similarly, for the vertical coordinate:

$$
y'=-\frac{dy}{z}
$$

The important part is the division by $z$:

$$
x' \propto \frac{x}{-z}
$$

$$
y' \propto \frac{y}{-z}
$$

As $|z|$ increases, the projected coordinates become smaller. This is the mathematical basis of perspective.

---

# 2. Field of View

The projection plane is determined by the camera's field of view.

`gluPerspective` specifies the **vertical** field of view as `fovy`.

Looking at the projection plane from above:

$$
\theta=\frac{fovy}{2}
$$

Using the right triangle formed between the camera and the edge of the projection plane:

$$
\tan(\theta)=\frac{1}{d}
$$

Therefore:

$$
d=\frac{1}{\tan(\theta)}
$$

or:

$$
\boxed{
d=\cot\left(\frac{fovy}{2}\right)
}
$$

This value determines how strongly the perspective projection scales the $x$ and $y$ coordinates.

A smaller field of view produces a narrower viewing angle, while a larger field of view produces a wider viewing angle.

---

# 3. Aspect Ratio

The aspect ratio describes the shape of the projection plane:

$$
\boxed{
aspect=\frac{width}{height}
}
$$

The projection needs to account for this difference between the horizontal and vertical dimensions.

For example, if the viewport is:

$$
1920\times1080
$$

then:

$$
aspect=\frac{1920}{1080}
\approx1.778
$$

Because `fovy` specifies the **vertical** field of view, the horizontal field of view is determined by the aspect ratio.

The relationship is:

$$
\tan\left(\frac{fov_x}{2}\right)
================================

aspect\cdot
\tan\left(\frac{fovy}{2}\right)
$$

Thus:

$$
\boxed{
fov_x=
2\tan^{-1}
\left(
aspect\cdot
\tan\left(\frac{fovy}{2}\right)
\right)
}
$$

The aspect ratio therefore controls how much wider the horizontal viewing angle is compared with the vertical viewing angle.

---

# 4. Perspective Projection Matrix

The perspective projection can initially be represented as:

$$
P=
\begin{bmatrix}
\frac{1}{aspect} & 0 & 0 & 0\
0 & 1 & 0 & 0\
0 & 0 & 1 & 0\
0 & 0 & -\frac{1}{d} & 0
\end{bmatrix}
$$

where:

$$
d=
\cot\left(\frac{fovy}{2}\right)
$$

The matrix transforms the eye-space point:

$$
\begin{bmatrix}
x\
y\
z\
1
\end{bmatrix}
$$

into:

$$
\begin{bmatrix}
\frac{x}{aspect}\
y\
z\
-\frac{z}{d}
\end{bmatrix}
$$

After the **perspective divide**, each component is divided by the resulting $w$ coordinate:

$$
x_{ndc}
=======

\frac{x/aspect}{-z/d}
$$

$$
y_{ndc}
=======

\frac{y}{-z/d}
$$

Therefore:

$$
x_{ndc}
=======

-\frac{dx}{aspect;z}
$$

and:

$$
y_{ndc}
=======

-\frac{dy}{z}
$$

This is the perspective effect: the projected coordinates depend on the point's distance from the camera.

---

# 5. Why Homogeneous Coordinates Are Used

The perspective division by $z$ cannot be represented directly by an ordinary linear transformation.

Homogeneous coordinates provide a way to postpone this division.

Instead of directly calculating:

$$
x'=-\frac{dx}{z}
$$

the projection matrix produces a value of $w$ related to $z$:

$$
w=-\frac{z}{d}
$$

The GPU later performs the perspective divide:

$$
(x,y,z,w)
\rightarrow
\left(
\frac{x}{w},
\frac{y}{w},
\frac{z}{w}
\right)
$$

This is why the perspective projection matrix contains the unusual entry in its fourth row:

$$
-\frac{1}{d}
$$

---

# 6. Incorporating the Near and Far Planes

The previous matrix correctly produces perspective in $x$ and $y$, but it does not yet correctly map depth.

The projection also needs to map the depth range between the near and far clipping planes into normalized device coordinates.

Let:

$$
n=zNear
$$

and:

$$
f=zFar
$$

Because the OpenGL camera looks down the negative Z axis, the actual eye-space coordinates of the clipping planes are:

$$
z=-n
$$

and:

$$
z=-f
$$

The projection matrix therefore takes the form:

$$
P=
\begin{bmatrix}
\frac{1}{aspect} & 0 & 0 & 0\
0 & 1 & 0 & 0\
0 & 0 & A & B\
0 & 0 & -\frac{1}{d} & 0
\end{bmatrix}
$$

The constants $A$ and $B$ are chosen so that the near and far planes map to the desired normalized depth range.

---

# 7. Deriving the Z Mapping

The Z portion of the matrix is:

$$
\begin{bmatrix}
A & B\
-\frac{1}{d} & 0
\end{bmatrix}
$$

For simplicity, after accounting for the scaling by $d$, the important relationship is:

$$
z_{clip}=Az+B
$$

and:

$$
w_{clip}=-z
$$

The perspective divide gives:

$$
z_{ndc}
=======

\frac{Az+B}{-z}
$$

which can be rewritten as:

$$
\boxed{
z_{ndc}
=======

-A-\frac{B}{z}
}
$$

Notice that this is **not a linear function of $z$**.

---

# 8. Choosing A and B

We want the near and far planes to map to the normalized depth range:

$$
z=-n
\rightarrow
z_{ndc}=-1
$$

and:

$$
z=-f
\rightarrow
z_{ndc}=+1
$$

Substituting $z=-n$:

$$
-A+\frac{B}{n}=-1
$$

Substituting $z=-f$:

$$
-A+\frac{B}{f}=+1
$$

Solving these simultaneous equations gives:

$$
\boxed{
A=-\frac{f+n}{f-n}
}
$$

and:

$$
\boxed{
B=-\frac{2fn}{f-n}
}
$$

Therefore, the perspective projection matrix becomes:

$$
\boxed{
P=
\begin{bmatrix}
\frac{1}{aspect} & 0 & 0 & 0\
0 & 1 & 0 & 0\
0 & 0 &
-\frac{f+n}{f-n} &
-\frac{2fn}{f-n}\
0 & 0 & -1 & 0
\end{bmatrix}
}
$$

The final matrix assumes the conventional OpenGL perspective setup where the camera looks along the negative Z axis.

---

# 9. Nonlinear Depth Mapping

An important consequence of the perspective divide is that depth is mapped **nonlinearly**.

The resulting relationship is:

$$
z_{ndc}
=======

-A-\frac{B}{z}
$$

The $1/z$ term means that equal distances in eye space do not receive equal amounts of depth-buffer precision.

More precision is concentrated near the **near clipping plane**, while less precision is available farther from the camera.

This allows a depth buffer to represent a very large range of distances, but it can also cause depth-buffer precision problems when the near plane is extremely close to the camera and the far plane is extremely distant.

The lecture specifically warns against setting:

$$
zNear=0
$$

A perspective projection cannot use a near plane at zero because the perspective division depends on $1/z$. The near plane should therefore be set to a reasonable positive distance.

---

# 10. The Viewing Frustum

Perspective projection transforms the rectangular viewing region into a **viewing frustum**.

The frustum is bounded by:

* Left plane
* Right plane
* Top plane
* Bottom plane
* Near plane
* Far plane

Objects outside these planes are clipped.

The near and far planes are particularly important because they determine the range of depths represented by the projection.

---

# 11. `gluPerspective`

The complete OpenGL call is:

```cpp
gluPerspective(fovy, aspect, zNear, zFar);
```

Conceptually:

```text
              Far Plane
          /---------------\
         /                 \
        /                   \
       /                     \
      /                       \
     /                         \
    /---------------------------\
          Near Plane
             Camera
```

The parameters determine the frustum:

```text
fovy   → vertical field of view
aspect → width / height
zNear  → near clipping distance
zFar   → far clipping distance
```

The perspective matrix then transforms points from eye space into clip space. After the perspective divide, the result is in normalized device coordinates.

---

# 12. Viewing Pipeline

Perspective projection is only one stage of the complete graphics viewing pipeline.

The overall sequence is:

$$
\text{Model Coordinates}
$$

↓

**Model Transformation**

↓

$$
\text{World Coordinates}
$$

↓

**Camera Transformation (`gluLookAt`)**

↓

$$
\text{Eye Coordinates}
$$

↓

**Perspective Transformation (`gluPerspective`)**

↓

$$
\text{Clip / NDC Coordinates}
$$

↓

**Viewport Transformation**

↓

$$
\text{Screen / Window Coordinates}
$$

↓

**Rasterization**

The lecture summarizes the pipeline as model transformation, camera transformation, perspective transformation, viewport transformation, and raster transformation.

---

# Key Ideas

The most important ideas to remember are:

1. **Perspective projection makes distant objects appear smaller.**

2. The perspective effect comes from dividing by depth:

   $$
   x' \propto \frac{x}{-z}
   $$

   $$
   y' \propto \frac{y}{-z}
   $$

3. `fovy` determines the **vertical** field of view.

4. `aspect` is:

   $$
   \frac{width}{height}
   $$

5. `zNear` and `zFar` define the depth range of the viewing frustum.

6. Homogeneous coordinates allow the perspective divide to be performed after the matrix transformation.

7. The Z mapping is nonlinear because of the perspective divide.

8. Depth precision is greater near the near plane and decreases toward the far plane.

9. The near plane cannot be zero.

10. `gluPerspective` is the projection stage that follows the camera transformation in the viewing pipeline.

