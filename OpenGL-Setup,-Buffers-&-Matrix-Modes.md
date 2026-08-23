### Buffers
 When drawing in OpenGL we write to some buffer. Most simply the front and depth buffer, but there are several.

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
{
glutInit(&argc, argv);
// Requests the type of buffers (Single, RGB).

// Think about what buffers you need...
// Requests the types of buffers we want from Glut.
GLUT_SINGLE - just the front buffer
GLUT_RGB - says the front buffer is a color buffer with red, green, and blue.
glutInitDisplay(GLUT_SINGLE | GLUT_RGB);
// Need to add GLUT_3_2_CORE_PROFILE for Apple/Mac Os (not shown in this example)
glutInitWindowSize(500,500);
glutInitWindowPosition(100, 100);
glutCreateWindow ("Simple Demo with Shaders");
// glewInit(); //GLEW related stuff for non-Apple systems
init (); //Always initialize first
```
// Now, define callbacks and functions for various tasks.