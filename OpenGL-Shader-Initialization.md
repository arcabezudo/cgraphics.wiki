### Shader Setup

$$  \text{create shader (Vertex and Fragment) --> compile shader ->> Attach Shader to program -->> Link Program -->> Use program}$$

Shaders are compiled at runtime. The GPU runs the shader program. 

### Graphics Program Initialization

* a code snippet of the `init()` function for a graphics program

```cpp
#include "shaders.h"

void init (void) {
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
}
```

### Shader Initialization and Compile

```cpp
GLuint initshaders (GLenum type, const char *filename) {
    // Using GLSL shaders
    GLuint shader = glCreateShader(type); GLint compiled; // create variable to store shader
    string str = textFileRead(filename);                  // read shader from file to string
    const GLchar * cstr = str.c_str();                    // create pointer to shader
    glShaderSource(shader, 1, &cstr, NULL);               // tell opengl where shader source is
    glCompileShader(shader);                              // compile shader
    glGetShaderiv(shader, GL_COMPILE_STATUS, &compiled);  // check if shaders compiled
    if (!compiled) {
        shadererrors(shader);
        throw 3;
    } else {
       cout<<"Shader compiled successfully." << endl;
    return shader;
}
```

### Shader Linking

```cpp
GLuint initprogram (GLuint vertexshader, GLuint fragmentshader) {
    GLuint program = glCreateProgram();                 // create a new program
    GLint linked;                                           
    glAttachShader(program, vertexshader);              // Attach vertex shader to program 
    glAttachShader(program, fragmentshader);            // Attach fragment shader to program
    glLinkProgram(program);                             // Link the program
    glGetProgramiv(program, GL_LINK_STATUS, &linked);   // check if program linked successfully
    if(linked) glUseProgram(program);
    else (
        programerrors(program);
        throw 4;
    }
    cout<<"Shader program successfully attached and linked." << endl;
    return program;
}
```

### Shader Code example

* Vertex shader
```
// Do not modify version directive to anything older
# version 330 core

// shader inputs
layout (location = 0) in vec3 position;
layout (location = 0) in vec3 color;

// shader outputs
out vec3 Color;

// uniform variables
uniform mat4 modelview;
uniform mat4 projection;

void main() {
    gl_Position = projection * modelview * vec4(position. 1.0f);
    Color = color; // Forwards color to fragment shader
}
```
* Fragment shader
```
# version 330 core

in vec3 color;
// Uniform variables (none)

// Output
out vec4 fragColor;
void main (void) {
    fragColor = vec4(Color, 1.0f);
}
```