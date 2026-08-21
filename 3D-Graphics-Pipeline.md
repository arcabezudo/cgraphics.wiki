The 3-d graphics pipeline consists of 3 main steps:  Modeling -> Animation -> Rendering

#### Modeling

process of creating geometric representations of an object. examples: polygon mesh or an object model

#### Animation

the motion of characters or objects from one point to another

#### Rendering

creating realistic images given the geometry and animation of an object.

 * Two main methods of rendering: (_rudimentary definitions_)
   * rasterization - goes through all geometric primitives and determines where they should go on the screen
   * ray tracing - goes through all the screen points(pixels) and determines which geometric primitive(s) it corresponds to (if any)

<br>

The overall sequence is:

$$
\begin{gathered}
\text{Model Coordinates} \\
\downarrow \\
\large{\text{Model Transformation}} \\
\downarrow \\
\text{World Coordinates} \\
\downarrow \\
\large{\textbf{Camera Transformation (gluLookAt)}} \\
\downarrow \\
\text{Eye Coordinates} \\
\downarrow \\
\large{\textbf{Perspective Transformation (gluPerspective)}} \\
\downarrow \\
\text{Clip / NDC Coordinates} \\
\downarrow \\
\large{\textbf{Viewport Transformation}} \\
\downarrow \\
\text{Screen / Window Coordinates} \\
\downarrow \\
\textbf{Rasterization}
\end{gathered}
$$