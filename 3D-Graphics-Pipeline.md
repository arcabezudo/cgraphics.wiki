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

$$\text{Model Coordinates}$$
$$↓$$

$$**Model Transformation**$$

$$↓$$

$$\text{World Coordinates}$$
$$↓$$

$$**Camera Transformation (gluLookAt)**$$

$$↓$$

$$\text{Eye Coordinates}$$
$$↓$$

$$ **Perspective Transformation (`gluPerspective`)** $$

$$↓$$

$$\text{Clip / NDC Coordinates}$$
$$↓$$

$$**Viewport Transformation**$$

$$↓$$

$$\text{Screen / Window Coordinates}$$
$$↓$$

$$**Rasterization**$$
