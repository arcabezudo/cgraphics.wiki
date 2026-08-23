Not part of OpenGPL

Toolkits GLUT and freeglut are available

Callback functions for events
* keyboards, mouse, etc
* open, initialize, resize window

```cpp
glutDisplayFunc(display); // displays the scene
glutReshapeFunc(reshape); // reshape the window if we try to change the size of window
glutKeyboardFunc(keyboard); // responds to keyboard clicks
glutMouseFunc(mouse); // responds to mouse clicks
glutMotionFunc(mousedrag); // responds to mouse drag
```
#### window interaction code examples

```cpp
/**
* Defines what to do with keyboard input
*
* @param key key pressed, represented in ASCII code 
* @param x location on screen during press
* @param y location on screen during press
*/
void keyboard(unsigned char key, int x, int y) {
  switch (key) {
  case 27: // ASCII code for Escape key.  Quit if pressed
    exit(0);
    break;
  default:
    break;
  }
}
```

```cpp
/**
* Reshapes the window appropriately
*
* @param w the width to set
* @param h the height to set
*/
void reshape(int w, int h) {
  glViewport (0, 0, (GLsizei) w, (GLsizei) h);
  // note that the field of view takes in a radian angle
  projection = glm::perspective(
                 30.0f / 180.0f * glm::pi<float>(),
                 (GLfoat)w / (GLfloat)h, 1.0f, 10.0f
               );
  glUniformMatrix4fv(projectionPos, 1, GL_FALSE, &projection[0][0];
  //send projection matrix to shader
}
```
```cpp
/**
* Defines what to do with mouse click
*
* @param button which button was pressed
* @param state if mouse is up or down
* @param x location on screen during press
* @param y location on screen during press
*/
void mouse(int button, int state, int x, int y) {
  if (button == GLUT_LEFT_BUTTON {
    if (state == GLUT_UP) { /*Do nothing*/ }
    else if (state == GLUT_DOWN) {
      mouseoldx = x ; mouseoldy = y;  // so we can move with respect to x, y
    }
  }
  else if (button == GLUT_RIGHT_BUTTON && state == GLUT_DOWN) {
    // reset gluLookAt
    eyeloc = 2.0;
    modelview = glm::lookAt(
                    glm::vec3(0, -eyeloc, eyeloc),
                    glm::vec3(0, 0, 0),
                    glm::vec3(0, 1, 1));
  
    glUniformMatrix4fv(modelviewPos, 1, GL_FALSE, &modelview[0][0];
    //send projection matrix to shader
    glutPostRedisplay(); // Redraw scene
  }
}
```

```cpp
/**
* Defines what to do with mouse drag
*
* @param x location on screen during drag
* @param y location on screen during drag
*/
void mousedrag(int x, int y) {
  int yloc = y - mouseoldy; // we will use the y coord to zoom in/out
  
  eyeloc += 0.005*yloc;
  if (eyeloc < 0) eyeloc = 0.0;
  mouseoldy = y;

  /* set the eye location*/
  modelview = glm::lookAt(
                    glm::vec3(0, -eyeloc, eyeloc),
                    glm::vec3(0, 0, 0),
                    glm::vec3(0, 1, 1));
  
  glUniformMatrix4fv(modelviewPos, 1, GL_FALSE, &modelview[0][0];
  //send projection matrix to shader
  glutPostRedisplay(); // Redraw scene
}
```