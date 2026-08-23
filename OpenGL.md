Why understand the derivation of OpenGL formulas gluLookat() and glOrtho()?

When designing a scene using OpenGL. It takes all the Geometric points and transforms them by a 4x4 matrix.

So the goal is to understand how the 3d pipeline works, and therefore need to understand the basics of orthographic and perspective projections and how to actually create 4x4 matrices that one actually uses from them.

Of course in practice you can just specify the function with some intuitive parameters. There will be no need to derive the formulas from scratch.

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