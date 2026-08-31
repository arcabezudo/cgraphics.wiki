## Light Source

### Point

Has a position in space and a color.
Comes with attenuation (a quadratic model)  


$$\large atten = \frac{1}{k_c + k_ld + k_qd^2}$$ 

Attenuation

Usually assume no attenuation, since it is not physically correct



### Material Properties

The property of a material effects how an object reflects light.

#### The normals are used to make calculations. 
  * Generally specify at each vertex, interpolate
  * GLUT automatically computes for built-in objects
  * Must manually compute for parametric surfaces
  * For complex shapes average the face normals

Ambient, Diffuse, Specular, Emmissive

### Terms

  * Emmissive
  * Ambient 
  * Diffuse
  * Specular

## Phong Reflection (Illumination) Revisited

First proposed in 1970s. In modern day there are more accurate ways of doing physical based reflections, but it is still commonly used.

It is a simple way for view-dependent highlights, not physically based.

<br>
<div align="center">
  <img width="1086" alt="phongIllumination" src="https://github.com/user-attachments/assets/4a02818d-8fea-4c02-bd4c-270f2ee4aa5c" /><p>
  <em>Figure 1: visual illustration of phong components</em>
</div>

Phong Formula

