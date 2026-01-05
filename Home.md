# ZigCraft Wiki

Welcome to the **ZigCraft** documentation wiki - a voxel engine built with Zig and Vulkan.

---

## Overview

ZigCraft is a high-performance voxel engine featuring:

- **Vulkan-based rendering** with a clean RHI abstraction
- **Procedural world generation** with multiple biomes
- **Dynamic lighting** with sky and block light propagation
- **Multithreaded chunk processing** via job system
- **Immediate-mode UI** system

---

## Quick Links

| Section | Description |
|---------|-------------|
| [Block Types](Block-Types) | Complete reference of all block types in the game |
| [Biomes](Biomes) | Terrain generation and biome system |
| [Architecture](Architecture) | Engine systems and code structure |
| [Contributing](Contributing) | How to add new features |

---

## Project Structure

```
src/
  engine/           # Core engine systems
    core/           # Window, time, logging, job system
    graphics/       # RHI, shaders, textures, camera
    input/          # Input handling
    math/           # Vec3, Mat4, AABB, Frustum
    ui/             # Immediate-mode UI
  world/            # Voxel world logic
    worldgen/       # Terrain generation, biomes
  game/             # Application logic
```

---

## Getting Started

### Build Requirements

The project uses **Nix** for dependency management. All commands should be wrapped:

```bash
# Build
nix develop --command zig build

# Run
nix develop --command zig build run

# Test
nix develop --command zig build test
```

---

<sub>*Last updated: January 2026*</sub>
