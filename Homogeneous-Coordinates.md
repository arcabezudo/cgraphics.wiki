### Outline
* Translation: Homogenous Coordinates
* Transforming Normals
* Rotations revisited: coordinate frames
* gluLookAt

## Homogeneous Coordinates

A way of representing points and vectors using **one extra coordinate**. This means that transformations like translations, rotation, scaling, and prospective projection can be represented using matrices.

#### Example (3D point):

$$p = \begin{bmatrix}
x \\
y \\
z \\
1
\end{bmatrix}$$

### Translation

Move x, by n units, leave y and z coodinates unchanged

Add a fourth coordinate to the vector, called a homogeneous coordinate

$$\begin{pmatrix}
x \\
y \\
z \\
\color{red}w
\end{pmatrix} =
\begin{pmatrix}
1 & 0 & 0 & \color{red}5 \\
0 & 1 & 0 & \color{red}0 \\
0 & 0 & 1 & \color{red}0 \\
\color{red}0 & \color{red}0 & \color{red}0 & \color{red}1
\end{pmatrix}
\begin{pmatrix}
x \\
y \\
z \\
\color{red}1
\end{pmatrix} =
\begin{pmatrix}
x + 5\\
y \\
z \\
\color{red}1
\end{pmatrix}
$$