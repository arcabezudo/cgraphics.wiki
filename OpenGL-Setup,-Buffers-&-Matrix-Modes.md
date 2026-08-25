### Buffers
 When drawing in OpenGL we write the data to a **vertex buffer**.

 A buffer or memory buffer is an array of bytes. When writing to it, we can push bytes into memory. Because vertex buffer is tied to OpenGL, this means the buffer is in the GPU, on the VRAM (Video RAM).

The two commonly used buffers are the front and depth buffer, but there are several.

1. Color Buffers:
   1. Front Buffer
   2. Back Buffer - often draw to have complete drawing before writing to front
   3. Left Buffer - used for stereo, often useful for in the context of VR
   4. Right Buffer - used for stereo, often useful for in the context of VR
2. Depth(z) Buffer
3. Accumulation Buffer
4. Stencil Buffer

Buffers also used for vertices to get information about the geometry in the scene. Buffer data and buffer arrays.

No window system interactions in OpenGL to allow for portability. Instead use outside tools
* GLUT, Motif, GLX, Tcl/Tk
* Callbacks to implement mouse and keyboard interaction

### Basic OpenGL Setup

```cpp
glutInitDisplay(GLUT_SINGLE | GLUT_RGB);
```
The two parameters describe the types of buffers we request from Glut:

* **`GLUT_SINGLE`** — just the front buffer.
* **`GLUT_RGB`** — says the front buffer is a color buffer with red, green, and blue.


```cpp
int main(int argc, char** argv {
  glutInit(&argc, argv);
  // Requests the type of buffers (Single, RGB).
  glutInitDisplay(GLUT_SINGLE | GLUT_RGB);
  // Need to add GLUT_3_2_CORE_PROFILE for Apple/Mac Os (not shown in this example)
  glutInitWindowSize(500,500);
  glutInitWindowPosition(100, 100);
  glutCreateWindow ("Simple Demo with Shaders");
  glewInit(); //GLEW related stuff for non-Apple systems
  init (); //Always initialize first

  // Now define callbacks and functions for various tasks
  glutDisplayFunc(display); // displays the scene
  glutReshapeFunc(reshape); // reshape the window if we try to change the size of window
  glutKeyboardFunc(keyboard); // responds to keyboard clicks
  glutMouseFunc(mouse); // responds to mouse clicks
  glutMotionFunc(mousedrag); // responds to mouse drags
  glutMainLoop(); // Start the main Code
  
  // custom function created by Ravi
  deleteBuffers(); //Termination. Delete buffers generated in init()
  
  return 0; 
}
```
### Viewing in OpenGL

#### Viewing consists of two parts:
1. Object Positioning - need to position the object correctly in the scene
   1. model position -  have the object in coordinates, now want to translate, rotate it, scale it, to position it correctly in the world.
   2. view transformation - camera and what orientation it has so it can view the objects in scene.
   * Model View Transformation Matrix or mvt
2. View Projection
   * Take the 3d world and project it based on the camera to a 2d image

Together they are known as Model View Projection or mvp

In OpenGL Matrix stacks are used where we `push` and `pop` matrixes on the stacks..

Use C++ STL templates and GLM to make stacks as needed.

```cpp
stack <mat4> modelview; 
glm::mat4 I(1.0f); // Identity Matrix
modelview.push(I);
```

#### Notes
Convention: camera points at origin, pointing at the -z direction. 
  * (in general this is assumed, but you could always define camera to world coordinates or somewhere else interesting in the scene)

transformations move objects relative to camera

GLM matrices are column-major and right-multiply top of stack.

---
#### Basic Init code for Viewing

```cpp
#include <GL/glut.h> //also <GL/glew.h>; <GLUT/glut.h> for Mac OS
#include <stdlib.h> //also stdio.h, assert.h, glm, others

int mouseoldx, mouseoldy; // for mouse motions
GLFfloat eyeloc = 2.0; // Where to look from; initially 0, -2, 2
glm::mat4 projection, modelview; // The mvp matrices

void init (void) {
/* select clearing color */
  glClearColor(0.0, 0.0, 0.0, 0.0);
/* initalize viewing matrices */
  projection = glm::mat4(1.0f); // Identity Matrix
  modelview = glm::lookAt(
        glm::vec3(0, -eyeloc, eyeloc),
        glm::vec3(0, 0,       0),
        glm::vec3(0, 1,       1);

// .... more to come later to setup Geometry and shaders
}
```

#### State Machine  (move this section?)

OpenGL operates like a state machine.

