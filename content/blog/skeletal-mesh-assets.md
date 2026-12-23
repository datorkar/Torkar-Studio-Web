---
title: "Skeletal Mesh Assets"
date: 2026-12-22T00:04:00Z
description: "Optimizing Skeletal Meshes in Unreal: setting up LODs, removing material sections at distance, reduction settings and modular characters."
summary: "LODs, material sections and modular characters."
cover: "/images/unreal/30.png"
tags: ["unreal", "meshes"]
---
Skeletal meshes are 3D assets that are skinned to a skeleton. They are unique in that they have a lot of deformation and movement, and are different in setup and optimization compared to Static Meshes.

## LODs

The first thing to do in optimizing a Skeletal Mesh would be to add LODs. These lower the complexity of a mesh at further distances where the original detail would be wasted anyway. 3 LODs is a good starting point. You add these by going to the LOD Settings, setting the number of LODs to 3, and clicking Apply Changes.

![Skeletal mesh LOD settings](/images/unreal/29.png)

If you have specific materials that can be completely removed at further distances, like a tongue, fingernails, or eye fluids, you can specify this in the LOD 0 Sections, and then per section define the ‘Generate Up To’ LOD level. The value is inclusive, so setting it to 1 will keep the mesh data in LOD 0 and LOD 1. Using this setting will lower the amount of moving triangles from the Skeletal Mesh on a higher LOD, where you would never see the difference, by completely removing them.

![Generate Up To setting](/images/unreal/30.png)

You can also change settings per LOD by enabling the Custom settings in the LOD Picker.

![LOD Picker](/images/unreal/31.png)

This will show settings per LOD, and most useful are the Reduction Settings, where you can specify what percentage of triangles should remain from LOD 0, and how many bones can influence one vertex.

![Reduction Settings](/images/unreal/32.png)

## Materials and modularity

A general rule for any type of mesh is to limit the amount of materials. Every separate material is an extra draw call, which impacts CPU render thread performance.

Separate Skeletal Mesh components add draw calls too, so only split where you need the flexibility.

When creating modular characters or systems, think of what is going to be visible when assembled and split those up into separate Skeletal Meshes that will use one Leader Pose for the animations. You don’t want to use any ‘empty materials’, those will still render the ‘invisible’ pixels and cost both CPU and GPU performance.
