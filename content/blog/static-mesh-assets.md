---
title: "Static Mesh Assets"
date: 2026-12-22T00:03:00Z
description: "Optimizing Static Meshes in Unreal: choosing LOD counts and triangle budgets, enabling Nanite, setting up fallback meshes and material slots."
summary: "LODs, Nanite, fallback meshes and material slots."
cover: "/images/unreal/35.png"
tags: ["unreal", "meshes"]
---
Static Meshes are 3D assets that are one of the most used assets in games. They are geometry (triangles and vertices) and can have various other data associated with rendering them.

## LODs

The main way of rendering less triangles at further distances that’s been used for a long time are LODs. LOD stands for Level Of Detail. Lowering the Level Of Detail at a distance allows us to render less triangles and so make it cheaper for the GPU to render a mesh.

Preferably the project has set up some specific LOD Groups, you can easily select and use. Which to use when would need to be communicated in the project specific workflow and documentation.

![LOD Group dropdown](/images/unreal/33.png)

For more specific settings you would start with ’Number of LODs’.

![Number of LODs](/images/unreal/34.png)

There’s a few main things to consider when adding LODs.

- The amount of triangles and vertices in the mesh.
- The size of the mesh.
- The distances at which the mesh will be seen.
- Your performance targets.

Each project will have a different triangle budget, so there is no general list of sizes and approximate amount of triangles you can use. The general rule is that less is better. Smaller meshes like mugs and books should not exceed a few hundred triangles, whilst a modular architecture kit for floor, walls and ceiling should also be fairly simple. Set dressing, hero assets and larger props can have some increased detail and go upwards of thousands of triangles depending on their size and importance.

Based on the distances you see your mesh you want to decide how many LODs and how much reduction in triangles you need. If something is visible from all different distances, you want it to be very low in triangles at a high LOD. Based on the original amount of triangles it has, you can set it to have up to 3 to 8 LODs. If it has a high amount of triangles, you want more LODs. By default each next LOD halves the amount of triangles.

If you only see it from close up, it might not be useful to have more than 2 or 3 LODs. If you only see it from far away, you should just make it a low triangle mesh on LOD 0.

## Nanite

Since UE5 we also have Nanite. Nanite is a completely new way of rendering meshes, and replaces the need for LODs. You can use a lot more triangles. It’s still smart to keep it as low as possible, for both performance and data reasons. You can enable Nanite on a mesh from the content browser or in the Mesh Asset details.

![Nanite settings](/images/unreal/35.png)

Keep in mind that any triangles that don’t actually contribute to the final image of the mesh are not needed, and would take up storage space. You can lower the Keep Triangle Percent setting to lower the amount of triangles, this will save packaged game storage space. Changing the Trim Relative Error can help in removing details that might not add anything to the actual mesh, and will also save packaged game storage space when it’s set high enough to remove triangles.

Also keep in mind that changing these settings doesn’t change the actual size of the Mesh Asset in the editor. So importing huge meshes with too much detail and lowering these numbers will still slow down the project and loading in-editor; the original high triangle mesh will still be saved in the asset, possibly bloating the project if that version is never actually used. If your Keep Triangle Percent goes below 50 you might want to consider lowering the triangles in an external software, as to not bloat the project.

When a project is also targeted for a lower performance target platform that doesn’t support or can’t handle Nanite, you need to still have LODs and make sure the Fallback is set up correctly. By default the Fallback Target is set to Auto, which can sometimes remove too much detail from the fallback mesh. You can check this by clicking the Show button in the viewport and clicking Nanite Fallback.

![Nanite Fallback view](/images/unreal/36.png)

Then if the mesh doesn’t look correct anymore, you can set the Fallback Target to Percent Triangles. With this you can adjust the Percentage of Triangles to keep. Make sure to not just put it to 100! Set it to the lowest possible value where the mesh still looks good. Don’t forget to Apply your Changes every time you change the value so it is actually visible in the viewport.

![Fallback Triangle Percent](/images/unreal/37.png)

## Material slots

A general rule for any type of mesh is to limit the amount of materials. Every separate material is an extra draw call, which impacts CPU render thread performance. There are some exceptions with Nanite meshes, but in the end; more of the same material is best.
