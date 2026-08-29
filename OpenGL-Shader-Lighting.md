Importance of Lighting

Proper lighting brings out 3D appearance.
Gives correct shading under lights

Lighting Types:
* ambient
* diffuse
* Specular


## A Brief on Color

<br>
<div align="center">
  <img width="383" height="362" alt="image" src="https://github.com/user-attachments/assets/d61961f6-6f07-44df-b200-ceb26ec4d151" /><p>
  <em>Figure 1: Color Cube</em>
</div>
<br>

Primary colors are Red, Green, and Blue

Can be thought of as vertices of a color cube _(see: Figure 1)_

$$\large \color{#FF0000}\blacksquare  \ \color{black}{+} \  \color{#00FF00}\blacksquare \ \color{black}{=} \ \color{#FFFF00}\blacksquare$$

$$\large \color{#0000FF}\blacksquare  \ \color{black}{+} \  \color{#00FF00}\blacksquare \ \color{black}{=} \ \color{#00FFFF}\blacksquare$$

$$\large \color{#0000FF}\blacksquare  \ \color{black}{+} \  \color{#FF0000}\blacksquare \ \color{black}{=} \ \color{#FF00FF}\blacksquare$$

$$\large \color{#FF0000}\blacksquare  \ \color{black}{+} \  \color{#00FF00}\blacksquare \  \color{black}{+} \ \color{#0000FF}\blacksquare \ \color{black}{=} \ \square$$


Each color channel (R,G,B) treated seperately

RGBA 32 bit mode (8 bits per channel) often used
* A is for alpha. Used for transparency as needed

Colors normalized 0 to 1 range in OpenGL
* Usually represented as 0 to 255 in terms of pixel intensity


## Shading Techniques

<br>
<div align="center">
  <img width="850" alt="image" src="https://github.com/user-attachments/assets/1c5bcdff-f360-45a8-9a49-0cecb4bd7433" /><p>
  <em>Figure 2: Three most common techniques</em>
</div>

* Flat — Entire face has a single color(normal) from one vertex
* Gouraud or smooth — Colors/lighting per-vertex, interpolate colors across triangles
* Phong — calculates colors/lighting per-pixel (in the fragment shader) for smooth, accurate highlights.
* Cel(Toon) Shading — Replaces smooth gradients with solid, quantized color steps for a cartoon look.
* Rim Shading — Brightens the outer edges of an object as the surface turns away from the viewer.
* Physically Based Rendering (PBR) — Uses advanced microfacet models (like Cook-Torrance BRDF) to simulate real-world energy conservation and light reflection.

**OpenGL 3** has two shading models made available. Flat and Smooth. Other techniques must be implemented.


### Gouraud Shading

<br>
<div align="center">
  <img width="361" height="360" alt="image" src="https://opengl-notes.readthedocs.io/en/latest/_images/gouraud-animation.gif" /><p>
  <em>Figure 3: Specular Highlights at vertices </em>
</div>