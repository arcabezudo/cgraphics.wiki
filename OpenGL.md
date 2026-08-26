### Introduction

First introduced by Silicon Graphics I in 1992. Currently maintained by Khronos Group.

It is the precursor for other API's DirectX, WebGL, Java3D, Mesa 3D.

Open Graphics Language is an API (& specification)
* Portable software library (platform-independent)
* Layer between programmer and graphics hardware
* Uniform instruction set (hides different capabilities)

OpenGL can fit in many places
* between application and graphics system
* between higher level API and graphics system


## The OpenGL Stack

```bash
Your application
      │
      │  glDrawElements()
      │  glBindTexture()
      │  glUniformMatrix4fv()
      ▼
┌─────────────────┐
│     OpenGL      │  ← Graphics API
└─────────────────┘
      │
      ▼
┌─────────────────┐
│ OpenGL Driver   │  ← GPU vendor's implementation
│ (NVIDIA/AMD/etc)│
└─────────────────┘
      │
      ▼
┌─────────────────┐
│ OS Graphics     │  ← Windows/Linux/etc.
│ Subsystem       │
└─────────────────┘
      │
      ▼
┌─────────────────┐
│ GPU Driver /    │
│ Kernel Interface│
└─────────────────┘
      │
      ▼
┌─────────────────┐
│      GPU        │
│  Hardware       │
└─────────────────┘
```
<br>
<div align="center">
 <img width="760" alt="image" src="https://github.com/user-attachments/assets/b8b3be27-8fe6-439d-8ab9-dc3a4789fc18" /><p>
 <em>Figure 1: MacOs implementation of OpenGL Stack</em>
</div>
<br>

## Rendering Pipeline

#### 1. Vertex Processing
   The vertex shader processes individual vertices and transforms their 3D positions through the coordinate systems to ultimately determine their positions on the screen.

#### 2. Rasterization
   The rasterizer converts each primitive (e.g., triangle) into a set of fragments corresponding to the portions of the primitive that cover screen samples. A fragment represents a candidate contribution to a particular pixel location and contains interpolated attributes such as position, depth, color, normal, and texture coordinates. Rasterization is performed by fixed-function hardware and is not programmable.

#### 3. Fragment Processing
   The fragment shader processes individual fragments and determines their potential output color through operations such as texturing, lighting, and other calculations.

#### 4. Framebuffer
   Per-fragment operations such as depth testing, stencil testing, and blending determine whether and how a fragment is written to the framebuffer. The framebuffer stores the resulting image as pixels, along with associated buffers such as the depth and stencil buffers.
#### 5. Pixel / Image Operations
  Pixel and image operations do not represent a single stage that occurs after the framebuffer. They can occur at different points in the graphics pipeline. For example, texture sampling and filtering operate on image data stored in texture memory and are typically used during fragment processing. Other operations, such as blending and depth testing, occur before the final result is written to the framebuffer.

<br>
<div align="center">
  <img  width="800" alt="graphics-pipeline" src="https://github.com/user-attachments/assets/c680e3f2-019f-43fc-902a-0355ebc0eb11" /><p>
  <em>Figure 2: Illustrated rendering pipeline</em>
</div>
<br>

### State Machine  (move this section?)

OpenGL operates like a state machine.
