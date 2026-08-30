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
* Gouraud or smooth — Calculate colors/lighting per-vertex, interpolate colors across triangles
* Phong — calculates colors/lighting per-pixel (in the fragment shader) for smooth, accurate highlights.
* Cel(Toon) Shading — Replaces smooth gradients with solid, quantized color steps for a cartoon look.
* Rim Shading — Brightens the outer edges of an object as the surface turns away from the viewer.
* Physically Based Rendering (PBR) — Uses advanced microfacet models (like Cook-Torrance BRDF) to simulate real-world energy conservation and light reflection.

**OpenGL 3** has two shading models made available. Flat and Smooth. Other techniques must be implemented.

### Interpolation

**Interpolation** - estimating the value between two or more known values. 
* Interpolation is how the GPU carries information from the vertices of a triangle across the triangles surface.

#### Linear Interpolation

$$ \mathbf{V(t) = (1-t)V_0 + \ tV_1​​} $$

#### Interpolation across a triangle

Barycentric coordinate

$$ \mathbf{V = αV_0 + \ βV_1​ + \ γV_2​} $$

During rasterization, the GPU uses the positions of the triangle's vertices to determine interpolation weights for each fragment. Vertex attributes marked for interpolation, such as colors and normals, are then interpolated for those fragments.

### Gouraud Shading

Note: This section discuss the operations that happen in rasterization at high level. This is to understand the inner workings of rasterization. But normally, in a standard pixel/vertex shader, we simply give colors for $I_1, \ I_2, and \ I_3$ and the OpenGL rasterizer will do the interpolation. 


#### flow chart
```
Vertex
  ↓
Vertex Shader
  ├─ calculate normal
  ├─ calculate lighting
  └─ produce vertex color
        ↓
Rasterizer
  └─ interpolate vertex colors
        ↓
Fragment Shader
  └─ receive interpolated color
```

Interpolation Formula:

$$ I_a = \frac{I_1(y_s - y_2) + I_2(y_1 - Y_s)}{y_1-Y_2} $$
$$ I_b = \frac{I_1(y_s - y_3) + I_3(y_1 - Y_s)}{y_1-Y_3} $$
$$ I_p = \frac{I_a(x_b - x_p) + I_b(x_p - x_a)}{x_b-x_a} $$

Gouraud shading usefuly only when we have relatively smooth shading effects, mostly for diffuse shading.

Prior to the advent of fragment shaders(and therefore Phong shading), Gouraud shading was also needed to create specular highlights. Tesselate model into many triangles so relevant to the size of the triangles, the shading was still smooth. _See Figure 3_

<br>
<div align="center">
  <img width="361" height="360" alt="image" src="https://opengl-notes.readthedocs.io/en/latest/_images/gouraud-animation.gif" /><p>
  <em>Figure 3: Specular Highlights at vertices </em>
</div>


### Phong Shading

Rasterizer interpolates the normals, not the colors

calculates the lighting at each pixel based on the interpolated normal.

#### flow chart
```
Vertex
  ↓
Vertex Shader
  ├─ calculate/transform normal
  └─ pass normal to rasterizer
        ↓
Rasterizer
  └─ interpolate normals
        ↓
Fragment Shader
  └─ calculate lighting using interpolated normal
        ↓
      color
```

#### Phong Illumination Model

Used in materials that have highlights like Specular or glossy materials.
* polished floors, glossy paint, whiteboards

Highlights behavior different depending on the material type
* plastics - highlight is color of light source
* metals - highlights depend on surface color

Blurred reflections of the light source.

Phong Shading and Phong Illumination combine together is the appropriate way to produce highlights

_Note: In modern OpenGL we can write a fragment shader that will give us perfect Phong Shading_

### Vertex Shader Example
```cpp
#version 330

// Inputs
layout (location = 0) in vec3 position;
layout (location =1) in vec3 normal;
layout (location = 2) in vec2 texCoords;

// Extra outputs
out vec4 myvertex;
out vec3 mynormal;
out vec3 texcoord;

// Uniform variables
uniform mat4 projection;
uniform mat4 modelview;
uniform int istex;

void main() { 
    gl_Position = projection * modelview * vec4(position, 1.0f);
    mynormal = mat3(transpose(inverse(modelview)) * normal;
    myvertex = modelview * vec4(position, 1.0f);
    texcoord = vec2(o.o, o.o); // Default value just to prevent errors
    if (istex ! = 0) { texcoord = texCoords; }
```

