---
title: "Overdraw is still the enemy"
date: 2026-12-08
tags: ["rendering", "unreal"]
---

Nanite solved a lot of geometry problems, but translucent and masked overdraw are still where
frame budgets go to die. Quick reminder to check the **Quad Overdraw** view mode before blaming Lumen.

```hlsl
// Even a tiny custom node example renders nicely
float3 n = normalize(Normal);
return saturate(dot(n, LightDir));
```
