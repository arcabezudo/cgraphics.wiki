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

#### Property:

homogeneous coordinates are defined so that multiple 4D representations can correspond to the same 3D point.

1) start with an inhomogeneous point: $\mathbf{P = (3, 2, 4)}$
2) turn it homogeneous by adding additional 4th value, $w$: $\mathbf{P_h = (3, 2, 4, 1)}$
   * Point $P_H$ can also be represented by: $\mathbf{P_h = (6, 4, 8, 2) == (3, 2, 4, 1)}$
3) $x,y,z$ describe the spatial information, while $w$ tells us how that spatial information should be scaled when converting back to ordinary Cartesian coordinates.

$$ \mathbf{x = \frac{x_h}w}, \quad \mathbf{y = \frac{y_h}w}, \quad \mathbf{z = \frac{z_h}w}$$

$$\mathbf{(6, 4, 8, 2) \rightarrow (3, 2, 4)}$$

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

#### General Translation Matrix:

$$ T =
\begin{pmatrix}
1 & 0 & 0 & T_x \\
0 & 1 & 0 & T_y \\
0 & 0 & 1 & T_z \\
0 & 0 & 0 & 1
\end{pmatrix} =
\begin{pmatrix}
I_3 & T \\
0   & 1
\end{pmatrix}
$$

$$ P' = TP =
\begin{pmatrix}
1 & 0 & 0 & T_x \\
0 & 1 & 0 & T_y \\
0 & 0 & 1 & T_z \\
0 & 0 & 0 & 1
\end{pmatrix}
\begin{pmatrix}
x \\
y \\
z \\
1
\end{pmatrix} =
\begin{pmatrix}
x + T_x \\
y + T_y \\
z + T_z \\
1
\end{pmatrix} =
P + T
$$

#### Combining Translations and Rotations:

Order Matters, $TR  \neq RT$
* It is most common to rotate first, then translate. Due to the fact that rotation is done about the origin.

Used as the general form for rigid body transformations

Case 1: Rotate First

$$ P' = (TR)P = MP = RP + T $$

$$ M =
\begin{pmatrix}
1 & 0 & 0 & T_x \\
0 & 1 & 0 & T_y \\
0 & 0 & 1 & T_z \\
0 & 0 & 0 & 1
\end{pmatrix}
\begin{pmatrix}
R_{11} & R_{12} & R_{13} & 0 \\
R_{21} & R_{22} & R_{23} & 0 \\
R_{31} & R_{32} & R_{33} & 0 \\
0      & 0      & 0      & 1 
\end{pmatrix} =
\begin{pmatrix}
R_{11} & R_{12} & R_{13} & T_x \\
R_{21} & R_{22} & R_{23} & T_y \\
R_{31} & R_{32} & R_{33} & T_z \\
0      & 0      & 0      & 1
\end{pmatrix} =
\begin{pmatrix}
R & T \\
0 & 1
\end{pmatrix}
$$

Case 2: Translate First

$$ P' = (RT)P = MP = R(P + T) = RP + RT $$

$$ M =
\begin{pmatrix}
R_{11} & R_{12} & R_{13} & 0 \\
R_{21} & R_{22} & R_{23} & 0 \\
R_{31} & R_{32} & R_{33} & 0 \\
0      & 0      & 0      & 1 
\end{pmatrix} =
\begin{pmatrix}
1 & 0 & 0 & T_x \\
0 & 1 & 0 & T_y \\
0 & 0 & 1 & T_z \\
0 & 0 & 0 & 1
\end{pmatrix} =
\begin{pmatrix}
R_{3x3} & R_{3_3}T_{3x1} \\
0_{1x3} & 1
\end{pmatrix}
$$