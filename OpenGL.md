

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