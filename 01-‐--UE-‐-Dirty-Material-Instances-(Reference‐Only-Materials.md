# Dirty Material Instances (Reference-Only Materials)

This guide assumes:
- You are new to Unreal Engine
- You may have modding experience in other engines
- You have already read **Asset Placement Basics**

If you skipped that first guide, go back and read it now.  
Dirty Material Instances depend on correct asset paths.

---

## What Is a Dirty Material Instance?

A **Dirty Material Instance (Dirty MI)** is a material instance that:

- References a material that already exists in the game
- Is **not included** in the packaged mod
- Exists only to tell the game **what to load at runtime**

It does **not** contain textures, colors, or logic in your project.

---

## What Dirty MIs Are Used For

Dirty MIs are used to:
- Assign real in-game materials to meshes
- Match the game’s visuals exactly
- Avoid recreating complex materials
- Speed up modding when customization is not needed

They are especially common for:
- Body materials
- Clothing
- Hair
- Any asset with complex internal shader logic

---

## What Dirty MIs Are NOT Used For

Dirty MIs are **not** used to:
- Preview materials in the editor
- Edit colors or textures
- Change parameters
- Package custom materials into a mod

If you want to **see** or **edit** a material, you will need emulated materials later.

---

## Extremely Important: Editor Behavior

When you apply a dirty MI to a mesh in Unreal Editor:

- The mesh may look blank
- The mesh may look gray
- The mesh may look incorrect
- Material parameters may appear empty

**This is expected.**

Nothing is broken.

---

## Why Dirty MIs Look Wrong in the Editor

Unreal Editor can only display assets that physically exist in your project.

Dirty MIs reference:
- Cooked game assets
- Internal textures
- Internal material functions

Those assets are **not present** in your mod project.

The editor has nothing to render.

---

## Why They Still Work In-Game

At runtime:
- The game already has the real material
- The game already has all textures and logic
- The game resolves the reference automatically

Your mod only provides the **address**, not the content.

---

## Correct Mental Model (Memorize This)

> Dirty Material Instances are **pointers**, not materials.

They point to content that already exists in the game.

---

## How Dirty MIs Are Resolved

When a mesh loads, it effectively asks: