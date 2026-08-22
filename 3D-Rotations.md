#### Rotations on Coordinate Axis

* Linear and Orthogonal. $\mathbf{R^T}R = I$
* Rows/Columns orthonormal

$$
R_z =
\begin{pmatrix}
\cos\theta & -\sin\theta & 0 \\
\sin\theta & \cos\theta  & 0 \\
0          & 0           & 1
\end{pmatrix}
$$


$$
R_y = \begin{pmatrix}
\cos\theta  & 0 & \sin\theta \\
0           & 1 & 0 \\
-\sin\theta & 0 & \cos\theta
\end{pmatrix}$$

$$
R_x = \begin{pmatrix}
1 & 0          & 0 \\
0 & \cos\theta & -\sin\theta \\
0 & \sin\theta & \cos\theta
\end{pmatrix}$$


#### Geometric Interpretation of 3D Rotations


* 3 orthonormal vectors can construct rotation matrix
* Each row of the the rotation matrix is 1 of the 3 unit vectors of new coordinate frame
* In essence it is really just projections of point(vector) P into a new coordinate frame
* New coordinate frame $uvw$ taken to cartesian components $xyz$
* inverse or transpose takes $xyz$ cartesian to $uvw$

$$
R_{uvw} = \begin{pmatrix}
U_x & U_y & U_z \\
V_x & V_y & V_z \\
W_x & W_y & W_z
\end{pmatrix}$$


$$
Rp = \begin{pmatrix}
U_x & U_y & U_z \\
V_x & V_y & V_z \\
W_x & W_y & W_z
\end{pmatrix}
\begin{pmatrix}
P_x \\
P_y \\
P_z
\end{pmatrix} =
\begin{pmatrix}
U \cdot p \\
V \cdot p \\
W \cdot p
\end{pmatrix}
$$

$$u = u_x X + u_y Y + u_z Z$$

#### Non Commutativity

The order of applying rotations matter in 3D rotations.

Rotation by X then Y is not the same as Y then X.

## Arbitrary Rotation Formula (_axis angle rotations_)

There is several rotation formulas, we will discuss specifically rotation around an axis angle. More specifically we will use the Rodrigues' Formula.

###  Rodrigues' Rotation Formula

#### Vector Form

Suppose:
* v = vector you want to rotate
* k = unit vector representing the axis of rotation 
   * (if k  is not unit vector, it should be normalized before using it in formula)
* θ = angle of rotation

$$\large V_{rot} = (1- \cos(\theta)) (V \cdot N)N + \cos(\theta)V + \sin(\theta)\mathbf{(N \times V)}$$

$$
\underbrace{(1-\cos(\theta))(\mathbf{k}\cdot\mathbf{v})\mathbf{k}}_{\text{axis component}}
\quad + 
\underbrace{\mathbf{v}\cos(\theta)}_{\text{original vector}}
+
\underbrace{\sin(\theta)(\mathbf{k}\times\mathbf{v})}_{\text{perpendicular component}}
$$

#### Matrix Form

$[k]_{×}$ is skew-symmetric matrix.$

$$\large R = I_{3x3} \cos\theta + (1 − \cos\theta)kk^{T} + [k]_{×}​sin\theta $$