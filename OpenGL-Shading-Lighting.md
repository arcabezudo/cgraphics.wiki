### Shader Setup


### Shader Initialization

```cpp
#include "shaders.h"

GLuint vertex shader, fragmentshader, shaderprogram;
    
    // Initialization in init() for Drawing
    glVertexArrays(numobjects, VAOs);
    glGenBuffers(numperobj*numobjects, buffers);
    initobject(FLOOR, (GLfloat *) floorverts, sizeof(floorverts), (GLfloat *) floorcol,
               sizeof(floorcol), (GLubyte *) floorinds, sizeof(floorinds), GL_TRIANGLES);
    initobject(FLOOR2, (GLfloat *) floorverts2, sizeof(floorverts2), (GLfloat *) floorcol2,
               sizeof(floorcol2), (GLubyte *) floorinds2, sizeof(floorinds2), GL_TRIANGLES);
    
    // In init() for Shaders,
    vertexshader = initshaders(GL_VERTEX_SHADER, "shaders/nop.vert");
    fragmentshader = initshaders(GL_FRAGMENT_SHADER, "shaders/nop.frag");
    shaderprogram = initprogram(vertexshader, fragmentshader);
```