---
title: "Textures"
date: 2026-12-22T00:01:00Z
description: "Keeping Unreal textures small in memory and on disk: mips and streaming, Oodle compression, RDO settings and using LOD Bias to drop resolution."
summary: "Mips, streaming, compression and LOD bias."
cover: "/images/unreal/46.png"
tags: ["unreal", "textures"]
---
Textures contain data that is mostly used in materials. We use textures for Color, Roughness, Normals and possibly Height, Metallic, Cloth Fuzz, Subsurface, Opacity and many other possible material properties. We want these to be as low in resolution as possible without breaking the believability of the material you are creating. Meanwhile most of these are streamed in from disk when needed and do so very quickly.

Each loaded texture takes up space. This means that we want to either make sure it’s not being referenced and loaded when we don’t need it, and that when we do need it, that it’s as small as possible. This depends on a few factors: texture compression type, resolution, and amount of streamed mips.

### Mips

Mips are a chain of lower resolution versions of your original texture. This has multiple uses, but an important benefit is that we can keep only some of the lowest resolution versions in memory, so we always have correct colors available for rendering, whilst the texture streaming system loads higher resolutions when needed.

## Storage and memory

The bulk of a game’s data is made up by textures. With smart compression techniques like those from Oodle we can minimize the space needed on disk. By default Unreal uses Oodle Texture for textures and Oodle Data (Kraken) compression on the packages. These work well together and mostly won't need adjustment unless you're optimizing for a specific platform.

RDO (the lossy compression setting) will optimize the texture in such a way that it will compress better in the general package compression (Kraken/ZLib), you can set this setting in the project setting and it will decrease final package sizes, at the cost of some extra build time.

Increasing the Lambda setting will lower the quality but decrease the amount of storage needed. Even a Lambda of 1 saves some storage with minimal perceptible difference. RDO only affects size on disk, not texture memory.

![Texture encoding settings](/images/unreal/46.png)

An even more obvious way to decrease storage and also memory usage for textures, is to lower the resolution. This is best done by using the LOD Bias setting in your texture asset. This will define what mip level to use as the highest detail used.

Normally it's good practice to author source textures at sizes you will need them, but preferably a step or two higher in powers of two. Scaling down is easy, scaling up is hard.

![LOD Bias setting](/images/unreal/47.png)
