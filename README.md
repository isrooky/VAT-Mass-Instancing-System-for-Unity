# VAT Mass Instancing System for Unity

A modular GPU-driven crowd rendering system based on Vertex Animation Textures (VAT),
designed to render large animated character groups with predictable performance
and minimal draw calls.

The system provides a full workflow, from VAT baking to crowd painting and
final mesh combination, allowing the creation of heterogeneous animated masses
using a small set of base characters, textures, and animations.

https://github.com/user-attachments/assets/0ef0484e-6da7-4602-aecf-f65a9ee71572


---

## Overview

This toolchain is designed for scenarios where large numbers of animated characters
are required (crowds, background characters, ambient populations), especially in
performance-constrained environments such as VR or standalone devices.

The system is divided into several specialized modules, each addressing a specific
step of the workflow.

---

## Module 1 — VAT Baker

The VAT Baker generates animation textures from traditional animated characters.

### How it works
- A GameObject with an **Animator** and **SkinnedMeshRenderer** is assigned
- An output folder is selected
- A custom **compute shader** is used to bake animation data into a VAT texture

### Output
- Vertex Animation Texture containing animation data
- Data ready to be consumed by the VAT playback shader

This process moves animation playback entirely to the GPU at runtime.

---

## Module 2 — Crowd Painter

The Crowd Painter is an editor tool designed to author heterogeneous character groups
in an intuitive and scalable way.

### Features
- Define **groups** separated by character mesh
- Each group can contain:
  - Multiple meshes with identical topology but different UV layouts
  - Multiple materials using texture atlases (e.g. different clothing)
  - Multiple animations (idle, talking, greeting, etc.)

This allows creating visual and animation variety using a minimal asset set.

### Painting Workflow
- Select a **Mesh Collider** as the paint surface
- Define a **Look At target** to align character orientation
- Configure brush size, density, and randomness
- Paint instances directly in the Scene view

While painting, the tool automatically:
- Assigns meshes, materials, and animations randomly within each group
- Organizes instances internally by animation and mesh type for later batching

---

## Module 3 — VAT Combiner (Turbo)

The VAT Combiner is responsible for transforming painted instances into
high-performance renderable meshes.

### Responsibilities
- Process painted groups organized by animation and mesh
- Generate combined meshes for each animation set
- Assign the VAT playback shader
- Apply per-instance animation time offsets to avoid visible synchronization

The result is a small number of combined meshes, each driven by a VAT material,
capable of rendering large animated crowds efficiently.

---

## Additional Tools

### Simple Mesh Combiner
A lightweight mesh combiner for basic batching scenarios.

### UV Adjuster (Matrix-Based)
A technical UV adjustment tool using matrix-based controls,
intended for advanced users.

### UV Adjuster (Visual)
A visual UV editing tool designed for artists, allowing fast creation of
texture atlases directly inside the editor.

Together, these tools enable rapid creation of visual variation starting
from a single base character.

---

## Technical Highlights

- GPU-based animation playback using VAT
- Custom compute shader for animation baking
- Custom vertex shaders for VAT sampling
- One material per animation clip
- Atlas-based visual variation without increasing draw calls
- Combined meshes with preserved per-instance position and rotation
- No Animator or SkinnedMeshRenderer at runtime

Rendering cost scales with the number of animations, not the number of characters.

---

## Typical Use Case

Example setup:
- Group A: 4 male characters
  - Same base mesh
  - Different clothing via texture atlas
  - 4 different animations
- Group B: 8 female characters
  - 8 animations
  - Same instancing workflow

All characters are painted in a single pass and automatically batched
into optimized VAT-driven meshes.

---

## Architecture Notes

- Animations are baked offline into VAT textures
- Runtime logic focuses only on indexing, batching, and rendering
- Designed for large-scale scenes and optimization-heavy projects
- Editor tooling prioritizes artist-friendly workflows and technical control

---

## Screenshots / Video

(Add a short video showing the full workflow: baking → painting → combining.)

---

## Disclaimer

This toolkit is part of my Unity technical portfolio: https://github.com/isrooky/Israel-Campo-Portfolio

---

## License

MIT License  
Free to use, modify, and integrate in commercial and non-commercial projects.
For more info please feel freee to contact me.
