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
  <em>Figure 1: Three vertices connected to create a triangle</em>
</div>


#### Example: A Floor specification

```cpp

// specifies the vertices to be used to create the floor plate. one vertex for each corner
const GLfloat floorvertices [4][3] = {
  { 0.5,  0.5, 0.0},
  {-0.5,  0.5, 0.0},
  {-0.5, -0.5, 0.0},
  {0.5,  -0.5, 0.0},
};

// array of colors 
const GLfloat floorcolors [4][3] = {
  {1.0, 0.0, 0.0}, // Red
  {0.0, 1.0, 0.0}, // Green
  {0.0, 0.0, 1.0}, // Blue
  {1.0, 1.0, 1.0}, // White
};

// indicates the vertex indices. Will be used to tell OpenGl how to connect the vertices to create triangles
const GLubyte floorindices [1][6] = { {0, 1, 2, 0, 2, 3} }; 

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
```
1 ______________ 0
  |            / 
  |         /  |
  |      /     |
  |   /        |
  |/           |
2 -------------- 3
```

#### Vertex Array Objects

```cpp
const int numobjects = 2;   // number of objects for buffer
const int numperobject = 3; // The number of vertices, colors, indices per object
GLuint VAOs[numobjects];    // Instantiate A Vertex Array Object with appropriate amount of objects
GLuint buffers[numperobj * numobjects]; // List of buffers, stores geometric data
GLuint objects[numobjects]; // For each object, stores object IDs
GLenum PrimType[numobjects]; // Stores Primitive Type
GLsize NumElements[numobjects]; // Number of geometric elements

// Floor Geometry is specified with a vertex array
enum {Vertices, Colors, Elements}; // For arrays for object
enum {FLOOR, FLOOR2}; // For objects, for the floor

//...

// generate vertex array object //
glGenVertexArrays(numobjects, VAOs); // creates unique VAO names/identifiers that will be stored in the second parameter (VAOs)
// generates buffers and ids
glGenBuffers(numperobject*numobjects, buffers); // buffers/Buffer Array Object will be populated with 6 unique names/IDS

void deleteBuffers() {
  glDeleteVertexArrays(numobjects, VAOs);
  glDeleteBuffers(numperobjects*numobjects, buffers);
}
```

#### Initialize Buffers

```cpp
void initobject(GLuint object, GLfloat * vertices, GLint sizevertices, GLfloat * colors, 
                GLint sizecolors, GLubyte * indices, GLint sizeindices, GLenum type) {
  
  int offset = object * numperobj;
  glBindVertexArray(VAOs[object]);
  
  // Vertices
  glBindBuffer(GL_ARRAY_BUFFER, buffers[Vertices+offset]);
  glBufferData(GL_ARRAY_BUFFER, sizevertices, vertices, GL_STATIC_DRAW);
  // Use layout location 0 for the vertices
  glEnableVertexAttribArray(0);
  glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(GLfloat), 0);
  
  // Colors
  glBindBuffer(GL_ARRAY_BUFFER, buffers[Colors+offset]);
  glBufferData(GL_ARRAY_BUFFER, sizecolors, colors, GL_STATIC_DRAW);
  // Use layout location 1 for the colors
  glEnableVertexAttribArray(1);
  glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(GLfloat), 0);
  
  // Indices
  glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, buffers[Elements+offset]);
  glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeindices, indices, GL_STATIC_DRAW);
  PrimType[object] =  type;
  NumElems[object] = sizeindices;
  
  // prevent further modification of this VAO by unbinding it
  glBindVertexArray(0);
} 
```

#### Draw Vertex Object

```cpp
void drawobject(GLuint object) {
  glBindVertexArray(VAOs[object]);
  glDrawElements(PrimType[object], NumElems[object], GL_UNSIGNED_BYTE, 0);
  glBindVertexArray(0);
}

void display(void) {
  glClear (GL_COLOR_BUFFER_BIT):
  drawobject(FLOOR);
  drawobject(FLOOR2);
  glFlush();
  // start processing buffered OpenGL commands.
}
```