<div align="center">
  <img width="690"  alt="image" src="https://github.com/user-attachments/assets/2759256e-36ca-463a-b8be-385f04b118d9" /><p>
  <em>Figure: 1</em>
</div>
<br>

### Orthographic Projection:

In orthographic the edges of the cube remain parallel. _See: Figure 1_

Simplest form would be to project on x-y coordinates and drop z coordinate.

Useful in following situations:
* Objects don’t need to have depth
* Objects are flat
* Commonly used in 2D games

#### General Orthographic Transformation:

1) define axis of cube cuboid (left,right; top,bottom; near,far)
2) translate cuboid to center 
3) scale cuboid
4) drop z coordinate

$$ \text{matrix = scale X translation(centering)}$$

$$M=ST$$
$$M=
\begin{pmatrix}
\frac2{r-l} & 0           & 0           & 0 \\
0           & \frac2{t-b} & 0           & 0 \\
0           & 0           & \frac2{f-n} & 0 \\
0           & 0           & 0           & 1
\end{pmatrix}
\begin{pmatrix}
1 & 0 & 0 & -\frac{l+r}2 \\
0 & 1 & 0 & -\frac{t+b}2 \\
0 & 0 & 1 & -\frac{f+n}2 \\
0 & 0 & 0 & 1
\end{pmatrix}
$$

$$=
\begin{pmatrix}
\frac2{r-l} & 0           & 0           & -\frac{l+r}2 \\
0           & \frac2{t-b} & 0           & -\frac{t+b}2 \\
0           & 0           & \frac2{f-n} & -\frac{f+n}2 \\
0           & 0           & 0           & 1
\end{pmatrix}
$$

When looking down the center we look down -z, f and n are negative (n>f)
OpenGL convention - specify n and f as positive values. negate internally.

$$glOrtho =
\begin{pmatrix}
\frac2{r-l} & 0           & 0           & -\frac{l+r}2 \\
0           & \frac2{t-b} & 0           & -\frac{t+b}2 \\
0           & 0           &\color{red}\frac{-2}{f-n} & -\frac{f+n}2 \\
0           & 0           & 0           & 1
\end{pmatrix}
$$

### Perspective Projection:

In the perspective render the cubes appear to be moving further away, have depth, and resemble how we would see them in the real world.  _See: Figure 1_

Most common projection system used in computer graphics, scene visualization, art, and 3D games

Useful in following situations:
* Need to simulate a real world view
* Scene needs to have depth

