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
