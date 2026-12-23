---
title: "Materials"
date: 2026-12-22T00:02:00Z
description: "Optimizing Unreal materials: expensive nodes, shader permutations, usage flags, static switches and the settings that make translucency cheaper."
summary: "Node cost, shader permutations and translucency."
cover: "/images/unreal/42.png"
tags: ["unreal", "materials"]
---
Materials define the way triangles render their pixels. Think of them as functions that return specific colors and values that are then used to decide what final color the pixel on your screen will become, also depending on lighting and reflections. It all runs on the GPU.

## Nodes

In general the less nodes a material uses, the cheaper it is. The amount of instructions and texture samplers is generally a decent indicator of how heavy a material is. You can see this at the bottom of the material editor window.

![Material stats](/images/unreal/38.png)

Some of the heavier nodes are:

- Power => Small constant whole-number exponents can be optimised into multiplies; fractional or parameter exponents are relatively heavy.
- Texture Samplers => Sampling a texture is heavy, use as few textures as possible, use channel packing and avoid triplanar projection.
- Acos / Atan(2) / Asin => Expensive trigonometry that's not natively executable on hardware.

If you’re using virtual textures, it is a lot cheaper to have them all use the same UV coordinates, since they can then share a Virtual Texture Stack. Using Virtual Textures will also add a significant amount of instructions, but it can be a big improvement in Texture Memory usage.

## Shader Permutations

A Shader Permutation is the compiled version of a material and its usage. We want to limit these as much as possible, since each one takes storage space, memory, and compile time. At runtime the graphics driver also has to build Pipeline State Objects (PSOs) from them, a main cause of stutters in many DirectX 12 games, and so is very important in delivering a smooth running game.

### Usage

Materials can be used on a whole array of different types of geometry. Each material creates a unique shader per geometry type, and you can see which ones are enabled in the Usage section of the Details window. By default they’re always used for regular static meshes. You want as little of these checked as possible.

![Material usage flags](/images/unreal/39.png)

If you disable the Automatically Set Usage in Editor setting, it will no longer automatically set these settings above and make sure nobody is using your material in a wrong way. When somebody then uses your material on an unsupported geometry type it will show the gray Default Material, and it will be obvious it’s not to be used there.

![Automatically Set Usage setting](/images/unreal/40.png)

### Static Switches

When you want to switch between different parts of a material, you can use a Static Switch Parameter. With this you can exclude heavy calculations and textures. There is a downside to this however. Every Material Instance that changes this value from its parent will create a new bunch of Shader Permutations, for each Usage.

A general rule would be to only use a Static Switch Parameter when the Material has become very heavy and needs a simplified base Material Instance version of it. This way you can keep similar material logic in one Material Asset without needing to recreate it completely.

![Static Switch Parameter](/images/unreal/41.png)

![Static switch hierarchy diagram](/images/unreal/42.png)

This diagram shows how an incorrectly set up hierarchy can cause excessive Shader permutations. Identical shader code is deduplicated when packaging, but the extra permutations still cost compile time.

## Translucency

Most of the heaviest materials are translucent ones. They need to render themselves, but also still the material behind them. Together with lighting being tricky to calculate since it’s not part of the regular shadowing pass, and by default it doesn’t cast shadows.

There’s a few settings to make translucent materials a little cheaper, like changing the Blend Mode to Additive on FX materials, or disabling Apply Fogging on materials for objects that’re small and/or aren’t used in heavily foggy scenes. Additionally setting the Fully Rough to enabled can make a large difference on Translucent materials for visual effects.

![Blend Mode dropdown](/images/unreal/43.png)

![Translucency settings](/images/unreal/44.png)

The Lighting Mode depends on what type of material you are making; Surface TranslucencyVolume is a cheaper option for surfaces that don’t need specular highlights from lights, whilst particles and rough objects should use one of the Volumetric Modes, using Directional if they have Normal detail. The Volumetric Per Vertex options can cheapen lighting even more when there’s no need for per pixel lighting.

Surface ForwardShading is the most expensive mode, but it is the one to use when glass or water needs proper specular highlights.

![Lighting Mode options](/images/unreal/45.png)
