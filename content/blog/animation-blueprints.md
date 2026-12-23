---
title: "Animation Blueprints"
date: 2026-12-22T00:05:00Z
description: "Optimizing Unreal Animation Blueprints: what belongs in the Event Graph and the Anim Graph, pulling data safely and staying on the Fast Path."
summary: "Keeping the Event Graph lean and the Anim Graph on the Fast Path."
cover: "/images/unreal/22.png"
tags: ["unreal", "animation"]
---
Animation Blueprints are Blueprints that contain two separate Graphs for controlling Animations. The Event Graph and the Animation Graph. All optimizations in either will benefit the CPU.

![Event Graph and Anim Graph](/images/unreal/19.png)

Even greater optimization can be done by updating values through calling Thread Safe functions inside the ‘Blueprint Thread Safe Update Animation’ function. Unreal’s own Animation optimization docs go into this: [Animation Optimization](https://docs.unrealengine.com/en-US/animation-optimization-in-unreal-engine/) and [Property Access](https://docs.unrealengine.com/en-US/property-access-in-unreal-engine/). This is too much for a fundamental knowledge guide, so don’t feel obliged to do this, as it is complicated.

Avoid pushing data into the Anim Instance from outside, through public variables or Custom Events. Writes from elsewhere are hard to keep thread safe and to track. Pull data from the outside inwards, as explained below.

![Do not do this: calling into the Anim Instance](/images/unreal/20.png)

![Do not do this: setting Anim Instance variables from outside](/images/unreal/21.png)

## Event Graph

The event graph is the place where you want to set and calculate all values you’re going to need to blend different animations and do state machine transitions. This runs on the Game Thread, and is similar to all other regular Blueprints and their Ticks. By doing all calculations here, we can run the Animation Graph on a separate core/thread, which saves us a good bunch of performance. All regular Blueprint optimizations also still apply.

On the Blueprint Initialize you’d want to get the Casted references to the Owner Character or Actor. This is so you don’t end up getting and casting the owner every frame, which is wasted work.

![Caching the owner on initialize](/images/unreal/22.png)

An easy way to implement the setting of Animation Values is by binding on events from the Owner. This way you only update values when they actually change, and don’t run any unnecessary code.

![Binding to a value change](/images/unreal/23.png)

On the Blueprint Update Animation you can check if the Reference you’ve made is Valid.

You should never cast in the Update sequence of events. You only need to do calculations and settings on the Update if you’re completely sure they are constantly changing, or need some type of interpolation.

![Update Animation with validity check](/images/unreal/24.png)

## Animation Graph

The Animation Graph is the place to only do blending and animation related transitions based on values set in the Event Graph. With Use Multi Threaded Animation Update enabled it can run on a worker thread in parallel with other animations and code. Keeping calculations out of it lets nodes use the Fast Path, which skips Blueprint VM overhead.

If everything has been set up correctly, all animation nodes will show a small white Lightning icon.

![Fast Path node with lightning icon](/images/unreal/25.png)

If you’re using values incorrectly and are doing calculations inside the Anim Graph, the node will not show the Lightning icon.

![Node without Fast Path](/images/unreal/26.png)

A quick way to visualize all places where there’s slow nodes is to enable the Warn About Blueprint Usage in the Class Settings. When this is enabled, the compiler results window will show warnings for each Animation node that’s not fast.

![Warn About Blueprint Usage setting](/images/unreal/27.png)

![Compiler warning](/images/unreal/28.png)
