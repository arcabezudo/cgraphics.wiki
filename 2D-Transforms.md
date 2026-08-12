One of the fundamental concepts of computer graphics

**Motivation:** In computer graphics there are many different coordinate systems.
   * World, model, body, arms, etc...

In order to relate them we must transform between them.

Teapot Model Example:
* Want to place it at correct location in the world
* Want to view it from different angels
* Want to scale it to make it bigger or smaller

#### Overview of Transform Object
Object in model coordinates \
transform the object into world coordinates \
represent points on object as vectors \
multiply vectors by matrices which correspond to different coordinations

### 2D Transformation Types:
Rotation, Scale, and Shear

#### Scale (non-uniform)

You can scale in the x or y directions

Formula/Transform Matrix for scale:

$$ Scale\mathbf{(S_x,S_y)} =
\begin{bmatrix}
S_x \quad 0 \\
0 \quad S_y
\end{bmatrix}
$$

Each coordinate is multiplied by the corresponding scale factor.

$$ Scale\mathbf{(S_x,S_y,S_z)} =
\begin{bmatrix}
S_x \quad 0 \quad 0 \\
0 \quad S_y \quad 0 \\
0 \quad 0 \quad S_z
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
S^{-1}_x \qquad 0 \\
0 \qquad S^{-1}_y
\end{bmatrix}
$$

#### Shear

process that you take a rectangular shape and transform it into a paralleogram

X = X + AY

$$ Shear =
\begin{bmatrix}
1 \quad a \\
0 \quad 1
\end{bmatrix}
$$

Shear Inverse Transform:

$$ \mathbf{S^{-1}} =
\begin{bmatrix}
1 \quad -a \\
0 \quad 1
\end{bmatrix}
$$

#### Rotations
* Linear
* Commutative (only in 2D)

$$R(θ)(A+B)=R(θ)A+R(θ)B$$

Rotation Transform Matrix:

$$\begin{bmatrix}
x' \\
y'
\end{bmatrix} =
\begin{bmatrix}
\cos(\theta) \quad -\sin(\theta) \\
\sin(\theta) \quad \cos(\theta) 
\end{bmatrix}
\begin{bmatrix}
x \\
y
\end{bmatrix}
$$

* rotations are orthogonal

$$ {R^T}R = I $$ 
<br>

$$\begin{bmatrix}
\cos{\theta} \quad \sin{\theta} \\
-\sin{\theta} \quad \cos{\theta}
\end{bmatrix}
\begin{bmatrix}
cos{\theta} \quad -sin{\theta} \\
sin{\theta} \quad cos{\theta}
\end{bmatrix} =
\begin{bmatrix}
1 \quad 0 \\
0 \quad 1
\end{bmatrix}
$$

* Constructing Rotation Matrix from Angles

$$ R(\theta_1 + \theta_2) = R(\theta_1)R(\theta_2) $$


### Composing Transforms

* Combining to transforms
* E.g first scale by 2, then rotate by 45 degrees
* Not Commutative
* order of operation is right to left. right most transform acts on data first.

#### Composing rotations + scales

$$ x_2 = Sx_1 $$
$$ x_3 = Rx_2 $$

* Associative

$$ x_3 = R(Sx_1) = (RS)x_1 $$ 

* Not Commutative

$$ \mathbf x_3 \neq SRX_1 $$

#### Inverting Composing Transforms

* Option 1: Find the matrix composition, then invert it.
* Option 2: Invert each transform, then swap the order you would have applied if doing a normal transform.

$$\mathbf {M = M_1M_2M_3}$$

$$M^{-1} = M^{-1}_3M^{-1}_2M^{-1}_1$$

$$M^{-1}M = M^{-1}_3(M^{-1}_2(M^{-1}_1M_1)M_2)M_3$$

