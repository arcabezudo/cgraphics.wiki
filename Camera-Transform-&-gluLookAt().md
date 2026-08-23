<p align="center">
  <img width="600" height="427" alt="image" src="https://github.com/user-attachments/assets/40cec72b-706b-448b-a6fb-eadba45c893e"><br>
  <em>Figure 1</em>
</p>

The OpenGL function `gluLookAt()` defines the viewing camera. It is fundamental in how we see images. The camera is at eye, looking at center, with an up direction.

Function call: 
```cpp
gluLookAt(eyex, eyey, eyez, centerx, centery, centerz, upx, downx, upz)
```

#### How do we turn eye, center, and up into a camera/view matrix?

### Steps

1. Create a coordinate frame
2. Define a rotation matrix
3. Apply appropriate translation for camera(eye) location 

#### Create Coordinate Frame

_See:_ [Constructing Orthonormal Coordinate Frames](Vectors-Orthonormal-Basis-Frames#constructing-an-orthonormal-coordinate-frames)

What is $a$ and $b$?

We need to position camera at origin, looking down the $-Z$ direction. Hence vector $a$ is given by **center(_at_ in figure 1) - eye**.

vector $b$ is simply the up vector. 

#### Define Rotation Matrix

_See:_ [Rotation Matrix as a Coordinate Frame](Coordinate-Frames-&-Rotation-Matrices#rotation-matrix-as-a-coordinate-frame-reminder)

#### Apply appropriate translation for camera(eye) location 

Translation must be applied first (to bring camera to origin) before rotation is applied.

_See:_ [Combining Translations and Rotations](Homogeneous-Coordinates-&-Translations#combining-translations-and-rotations)

**gluLookAt Final Form:**

$$\begin{pmatrix}
U_x & U_y & U_z & 0 \\
V_x & V_y & V_z & 0 \\
W_x & W_y & W_z & 0 \\
0   & 0   & 0   & 1
\end{pmatrix}
\begin{pmatrix}
1 & 0 & 0 & -e_x \\
0 & 1 & 0 & -e_y \\
0 & 0 & 1 & -e_z \\
0 & 0 & 0 & 1
\end{pmatrix}
$$

$$\begin{pmatrix}
U_x & U_y & U_z & -U_xe_x -U_ye_y -U_ze_z \\
V_x & V_y & V_z & -V_xe_x -V_ye_y -V_ze_z \\
W_x & W_y & W_z & -W_xe_x -W_ye_y -W_ze_z \\
0   & 0   & 0   & 1
\end{pmatrix}
$$

---

### Note

Why understand the derivation of OpenGL formulas gluLookat() and glOrtho()?

When designing a scene using OpenGL. It takes all the Geometric points and transforms them by a 4x4 matrix.

So the goal is to understand how the 3d pipeline works, and therefore need to understand the basics of orthographic and perspective projections and how to actually create 4x4 matrices that one actually uses from them.

Of course in practice you can just specify the function with some intuitive parameters. There will be no need to derive the formulas from scratch.