<div align="center">
  <img width="600" height="427" alt="image" src="https://github.com/user-attachments/assets/40cec72b-706b-448b-a6fb-eadba45c893e" />
</div>
<br>

The OpenGL function `gluLookAt()` defines the viewing camera. It is fundamental in how we see images. The camera is at eye, looking at center, with an up direction.

Function call: `gluLookAt(eyex, eyey, eyez, centerx, centery, centerz, upx, downx, upz)`

#### How do we turn eye, center, and up into a camera/view matrix?

### Steps

1. Create a coordinate frame - 
2. Define a rotation matrix
3. Apply appropriate translation for camera(eye) location 


