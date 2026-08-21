<div align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/0449ed26-3910-41e9-92d8-b16c4e5bc20b" /><p>
  <em>Figure 1</em>
</div>
<br>

#### OpenGL function:
* `gluPerspsective(fovy, aspect, zNear > 0, zFar > 0)`
* Fovy - field of view, controls fov in x,y directions
* aspect - aspect ratio = viewport width / viewport height, controls fov in x,y directions, tells openGl how much wider viewport is than height.
* zNear, ZFar control the viewing frustum


#### Viewing Frustrum

A frustrum is the base part of a solid cone or pyramid left over when you cut off the top tip with a plane parallel to the base.

A viewing frustum is the 3D region of space in a virtual world that a camera can see and render on a screen.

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
