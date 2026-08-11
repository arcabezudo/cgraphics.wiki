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

Formula for scale:

$$ Scale\mathbf{(S_x,S_y)} =
\begin{bmatrix}
S_x \quad 0 \\
0 \quad S_y
\end{bmatrix}
$$

Formula for scale inverse:

$$\mathbf{S^\neg{1}} =
\begin{bmatrix}
S_x \quad 0 \\
0 \quad S_y
\end{bmatrix}
$$

Composing Transforms
3D rotations
Translations: Homogeneous Coordinates (next section)
Transforming Normals (next section)


