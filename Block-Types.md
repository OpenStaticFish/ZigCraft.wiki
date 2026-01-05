# Block Types

Complete reference of all block types implemented in ZigCraft.

---

## Overview

ZigCraft currently features **40 block types** spanning terrain, vegetation, ores, and decorative blocks. Each block has properties that define its behavior in the world.

| Property | Description |
|----------|-------------|
| **Solid** | Blocks player/entity movement |
| **Transparent** | Allows light and visibility through |
| **Light Emission** | Brightness level emitted (0-15) |

---

## All Block Types

### Terrain Blocks

| ID | Block | Solid | Transparent | Light | Color |
|:--:|-------|:-----:|:-----------:|:-----:|-------|
| 1 | `stone` | :white_check_mark: | :x: | 0 | ![#808080](https://via.placeholder.com/12/808080/808080.png) Gray |
| 2 | `dirt` | :white_check_mark: | :x: | 0 | ![#8C5933](https://via.placeholder.com/12/8C5933/8C5933.png) Brown |
| 3 | `grass` | :white_check_mark: | :x: | 0 | ![#4DA633](https://via.placeholder.com/12/4DA633/4DA633.png) Green |
| 4 | `sand` | :white_check_mark: | :x: | 0 | ![#E6D999](https://via.placeholder.com/12/E6D999/E6D999.png) Tan |
| 8 | `cobblestone` | :white_check_mark: | :x: | 0 | ![#666666](https://via.placeholder.com/12/666666/666666.png) Dark Gray |
| 9 | `bedrock` | :white_check_mark: | :x: | 0 | ![#262626](https://via.placeholder.com/12/262626/262626.png) Black |
| 10 | `gravel` | :white_check_mark: | :x: | 0 | ![#736B66](https://via.placeholder.com/12/736B66/736B66.png) Gray-Brown |
| 12 | `snow_block` | :white_check_mark: | :x: | 0 | ![#F2F2FF](https://via.placeholder.com/12/F2F2FF/F2F2FF.png) White |
| 17 | `clay` | :white_check_mark: | :x: | 0 | ![#9999B3](https://via.placeholder.com/12/9999B3/9999B3.png) Blue-Gray |
| 19 | `mud` | :white_check_mark: | :x: | 0 | ![#594D4D](https://via.placeholder.com/12/594D4D/594D4D.png) Dark Brown |
| 30 | `terracotta` | :white_check_mark: | :x: | 0 | ![#B3664D](https://via.placeholder.com/12/B3664D/B3664D.png) Orange |
| 31 | `red_sand` | :white_check_mark: | :x: | 0 | ![#CC661A](https://via.placeholder.com/12/CC661A/CC661A.png) Orange-Red |
| 32 | `mycelium` | :white_check_mark: | :x: | 0 | ![#664D66](https://via.placeholder.com/12/664D66/664D66.png) Purple-Gray |

---

### Liquids & Air

| ID | Block | Solid | Transparent | Light | Color |
|:--:|-------|:-----:|:-----------:|:-----:|-------|
| 0 | `air` | :x: | :white_check_mark: | 0 | — |
| 5 | `water` | :x: | :white_check_mark: | 0 | ![#3366CC](https://via.placeholder.com/12/3366CC/3366CC.png) Blue |

---

### Ores

| ID | Block | Solid | Transparent | Light | Color |
|:--:|-------|:-----:|:-----------:|:-----:|-------|
| 14 | `coal_ore` | :white_check_mark: | :x: | 0 | ![#1A1A1A](https://via.placeholder.com/12/1A1A1A/1A1A1A.png) Black |
| 15 | `iron_ore` | :white_check_mark: | :x: | 0 | ![#998066](https://via.placeholder.com/12/998066/998066.png) Orange-Brown |
| 16 | `gold_ore` | :white_check_mark: | :x: | 0 | ![#E6CC33](https://via.placeholder.com/12/E6CC33/E6CC33.png) Yellow |

---

### Trees & Logs

| ID | Block | Solid | Transparent | Light | Color |
|:--:|-------|:-----:|:-----------:|:-----:|-------|
| 6 | `wood` | :white_check_mark: | :x: | 0 | ![#8C5926](https://via.placeholder.com/12/8C5926/8C5926.png) Brown |
| 7 | `leaves` | :white_check_mark: | :white_check_mark: | 0 | ![#338026](https://via.placeholder.com/12/338026/338026.png) Green |
| 20 | `mangrove_log` | :white_check_mark: | :x: | 0 | ![#734040](https://via.placeholder.com/12/734040/734040.png) Red-Brown |
| 21 | `mangrove_leaves` | :white_check_mark: | :white_check_mark: | 0 | ![#338026](https://via.placeholder.com/12/338026/338026.png) Green |
| 22 | `mangrove_roots` | :white_check_mark: | :white_check_mark: | 0 | ![#664D33](https://via.placeholder.com/12/664D33/664D33.png) Brown |
| 23 | `jungle_log` | :white_check_mark: | :x: | 0 | ![#804D1A](https://via.placeholder.com/12/804D1A/804D1A.png) Dark Brown |
| 24 | `jungle_leaves` | :white_check_mark: | :white_check_mark: | 0 | ![#338026](https://via.placeholder.com/12/338026/338026.png) Green |
| 27 | `acacia_log` | :white_check_mark: | :x: | 0 | ![#998C80](https://via.placeholder.com/12/998C80/998C80.png) Gray-Brown |
| 28 | `acacia_leaves` | :white_check_mark: | :white_check_mark: | 0 | ![#338026](https://via.placeholder.com/12/338026/338026.png) Green |
| 29 | `acacia_sapling` | :white_check_mark: | :white_check_mark: | 0 | ![#4D9933](https://via.placeholder.com/12/4D9933/4D9933.png) Green |

---

### Mushrooms

| ID | Block | Solid | Transparent | Light | Color |
|:--:|-------|:-----:|:-----------:|:-----:|-------|
| 33 | `mushroom_stem` | :white_check_mark: | :x: | 0 | ![#E6E6D9](https://via.placeholder.com/12/E6E6D9/E6E6D9.png) Off-White |
| 34 | `red_mushroom_block` | :white_check_mark: | :x: | 0 | ![#CC3333](https://via.placeholder.com/12/CC3333/CC3333.png) Red |
| 35 | `brown_mushroom_block` | :white_check_mark: | :x: | 0 | ![#99664D](https://via.placeholder.com/12/99664D/99664D.png) Brown |

---

### Vegetation & Foliage

| ID | Block | Solid | Transparent | Light | Color |
|:--:|-------|:-----:|:-----------:|:-----:|-------|
| 13 | `cactus` | :white_check_mark: | :white_check_mark: | 0 | ![#1A991A](https://via.placeholder.com/12/1A991A/1A991A.png) Dark Green |
| 25 | `melon` | :white_check_mark: | :white_check_mark: | 0 | ![#99CC33](https://via.placeholder.com/12/99CC33/99CC33.png) Light Green |
| 26 | `bamboo` | :white_check_mark: | :white_check_mark: | 0 | ![#66CC33](https://via.placeholder.com/12/66CC33/66CC33.png) Bright Green |
| 36 | `tall_grass` | :white_check_mark: | :white_check_mark: | 0 | ![#4DA633](https://via.placeholder.com/12/4DA633/4DA633.png) Green |
| 37 | `flower_red` | :white_check_mark: | :white_check_mark: | 0 | ![#E61A1A](https://via.placeholder.com/12/E61A1A/E61A1A.png) Red |
| 38 | `flower_yellow` | :white_check_mark: | :white_check_mark: | 0 | ![#E6E61A](https://via.placeholder.com/12/E6E61A/E6E61A.png) Yellow |
| 39 | `dead_bush` | :white_check_mark: | :white_check_mark: | 0 | ![#664D1A](https://via.placeholder.com/12/664D1A/664D1A.png) Tan |

---

### Utility & Decorative

| ID | Block | Solid | Transparent | Light | Color |
|:--:|-------|:-----:|:-----------:|:-----:|-------|
| 11 | `glass` | :white_check_mark: | :white_check_mark: | 0 | ![#CCE6F2](https://via.placeholder.com/12/CCE6F2/CCE6F2.png) Light Blue |
| 18 | `glowstone` | :white_check_mark: | :x: | **15** | ![#FFE680](https://via.placeholder.com/12/FFE680/FFE680.png) Yellow-White |

> **Note:** `glowstone` is the only light-emitting block in the game.

---

## Block Properties API

Defined in `src/world/block.zig`:

```zig
pub const BlockType = enum(u8) {
    // ... block definitions

    pub fn isSolid(self: BlockType) bool;
    pub fn isTransparent(self: BlockType) bool;
    pub fn isOpaque(self: BlockType) bool;
    pub fn getColor(self: BlockType) [3]f32;
    pub fn getLightEmission(self: BlockType) u4;
    pub fn getFaceColor(self: BlockType, face: Face) [3]f32;
};
```

---

## Adding New Blocks

To add a new block type:

1. Add entry to `BlockType` enum in `src/world/block.zig`
2. Register properties in `isSolid()`, `isTransparent()`, `getLightEmission()`, `getColor()`
3. Add textures to `src/engine/graphics/texture_atlas.zig`
4. Update `src/world/chunk_mesh.zig` for special rendering logic

See [Contributing](Contributing) for detailed instructions.

---

<sub>*Source: `src/world/block.zig` | Last updated: January 2026*</sub>
