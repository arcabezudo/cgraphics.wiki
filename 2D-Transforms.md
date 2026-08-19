One of the fundamental concepts of computer graphics

**Motivation:** In computer graphics there are many different coordinate systems.
   * World, model, body, arms, etc...

In order to relate them we must transform between them.

Teapot Model Example:
* Want to place it at correct location in the world
* Want to view it from different angels
* Want to scale it to make it bigger or smaller

#### Overview of Transform Object
1. Object in model coordinates
2. transform the object into world coordinates
3. represent points on object as vectors
4. multiply vectors by matrices which correspond to different coordinations

### 2D Transformation Types:
Rotation, Scale, and Shear

#### Scale (non-uniform)

You can scale in the x or y directions

Formula/Transform Matrix for scale:

$$
\operatorname{scale}(S_x,S_y) =
\begin{bmatrix}
S_x & 0 \\
0   & S_y
\end{bmatrix}
$$

Each coordinate is multiplied by the corresponding scale factor.

$$
\operatorname{scale}(S_x,S_y,S_z) =
\begin{bmatrix}
S_x & 0   & 0 \\
0   & S_y & 0 \\
0   & 0   & S_z
\end{bmatrix}
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix} =
\begin{bmatrix}
S_x X \\
S_y Y \\
S_z Z
\end{bmatrix}
$$

Formula/Transform Matrix for scale inverse:

$$\mathbf{S^{-1}} =
\begin{bmatrix}
S^{-1}_x & 0 \\
0        & S^{-1}_y
\end{bmatrix}
$$

#### Shear

process that you take a rectangular shape and transform it into a paralleogram

X = X + AY

$$\operatorname{shear} =
\begin{bmatrix}
1 & a \\
0 & 1
\end{bmatrix}
$$

Shear Inverse Transform:

$$ \mathbf{S^{-1}} =
\begin{bmatrix}
1 & -a \\
0 & 1
\end{bmatrix}
$$

#### Rotations
* Linear
* Rotations in 2D are commutative
* Rotations in 3D are generally not commutative

$$R(θ)(A+B)=R(θ)A+R(θ)B$$

Rotation Transform Matrix:

$$\begin{bmatrix}
x' \\
y'
\end{bmatrix} =
\begin{bmatrix}
\cos\theta & -\sin\theta \\
\sin\theta & \cos\theta 
\end{bmatrix}
\begin{bmatrix}
x \\
y
\end{bmatrix}
$$

* rotations are orthogonal

$$ 
R^{T}R = I 
$$ 
<br>

$$\begin{bmatrix}
\cos\theta  & \sin\theta \\
-\sin\theta & \cos\theta
\end{bmatrix}
\begin{bmatrix}
cos\theta & -sin\theta \\
sin\theta & cos\theta
\end{bmatrix} =
\begin{bmatrix}
1 \quad 0 \\
0 \quad 1
\end{bmatrix}
$$

* Constructing Rotation Matrix from Angles

For 2D rotations:

$$ R(\theta_1 + \theta_2) = R(\theta_1)R(\theta_2) $$


### Composing Transforms

* Combining two transforms
* E.g first scale by 2, then rotate by 45 degrees
* Not Commutative
* order of operation is right to left. right most transform acts on data first.

#### Composing rotations + scales

$$ x_2 = Sx_1 $$
$$ x_3 = Rx_2 $$

* Associative

$$
x_3 = R(Sx_1) = (RS)x_1
$$

* Not Commutative

$$
RS \neq SR
$$

#### Inverting Composing Transforms

* Option 1: Find the matrix composition, then invert it.
* Option 2: Invert each transform, then swap the order you would have applied if doing a normal transform.

$$M = M_1M_2M_3$$


$$
M^{-1} = M_3^{-1}M_2^{-1}M_1^{-1}
$$

$$
M^{-1}M
=
(M_3^{-1}M_2^{-1}M_1^{-1})
(M_1M_2M_3)
$$

$$
=
M_3^{-1}M_2^{-1}
(M_1^{-1}M_1)
M_2M_3
$$

$$
=
M_3^{-1}M_2^{-1}M_2M_3
$$

$$
=
M_3^{-1}M_3
=
I
$$

