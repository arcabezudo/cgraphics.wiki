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


### Stack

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