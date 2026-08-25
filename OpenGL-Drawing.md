### Primitives


Points - stored in Homogenous coordinates, `GL_POINTS`

Line Segments `GL_LINES`, also `GL_LINE_STRIP`, `GL_LINE_LOOP`

Triangles
*  `GL_TRIANGLES`
* Triangle Strip - `GL_TRIANGLE_STRIP`
* Triange Flan - `GL_TRIANGLE_FAN`


More complex primitives, sphere, teapot, cube... were available via GLUT. These must be converted into triangles before use.

<br>
<div align="center">
  <img width="450" alt="image" src="https://github.com/user-attachments/assets/dad0be57-57d1-4cf6-b245-3ddf00dd66f5" /><p>
  <em>Figure 1</em>
</div>

### Vertex Array Objects


#### Example: A Floor specification

```cpp
const GLfloat floorverts [4][3] = {
  { 0.5,  0.5, 0.0},
  {-0.5,  0.5, 0.0},
  {-0.5, -0.5, 0.0},
  {0.5,  -0.5, 0.0},
};
const GLfloat floorcol [4][3] = {
  {1.0, 0.0, 0.0},
  {0.0, 1.0, 0.0},
  {0.0, 0.0, 1.0},
  {1.0, 1.0, 1.0},
};
const GLubyte floorindices [1][6] = { {0, 1, 2, 0, 2, 3} }; // triangles

const GLfloat floorverts2 [4][3] = {
  { 0.5,  0.5, 1.0},
  {-0.5,  0.5, 1.0},
  {-0.5, -0.5, 1.0},
  { 0.5, -0.5, 1.0},
};
const GLfloat floorcol2 [4][3] = {
  {1.0, 0.0, 0.0},
  {1.0, 0.0, 0.0},
  {1.0, 0.0, 0.0},
  {1.0, 0.0, 0.0},
};
const GLubyte floorindices2 [1][6] = { {0, 1, 2, 0, 2, 3} }; // triangles
```