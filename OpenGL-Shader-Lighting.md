Importance of Lighting

Proper lighting brings out 3D appearance.
Gives correct shading under lights


#### Shading Techniques

* Flat — Entire face has a single color(normal) from one vertex
* Gouraud or smooth — Colors/lighting per-vertex, interpolate colors across triangles
<img width="361" height="360" alt="image" src="https://opengl-notes.readthedocs.io/en/latest/_images/gouraud-animation.gif" />

* Cel(Toon) Shading — Replaces smooth gradients with solid, quantized color steps for a cartoon look.
* Phong — calculates colors/lighting per-pixel (in the fragment shader) for smooth, accurate highlights.
* Rim Shading — Brightens the outer edges of an object as the surface turns away from the viewer.
* Physically Based Rendering (PBR) — Uses advanced microfacet models (like Cook-Torrance BRDF) to simulate real-world energy conservation and light reflection.

**OpenGL 3** has two shading models made available. Flat and Smooth. Other techniques must be implemented.

Lighting Types:
* ambient
* diffuse
* Specular
