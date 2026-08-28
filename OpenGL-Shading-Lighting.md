### Shader Initialization

#include "shaders.h"

GLuint vertex shader, fragmentshader, shaderprogram;
    // Initialization in init() for Drawing
    glVertexArrays(numobjects, VAOs);
    glGenBuffers(numperobj*numobjects, buffers);
    initO