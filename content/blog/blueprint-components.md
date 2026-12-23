---
title: "Blueprint Components"
date: 2026-12-22T00:06:00Z
description: "How Scene Components and Actor Components differ in Unreal, when to use each, and why extra attached transforms cost performance."
summary: "Scene and Actor Components, and when to use which."
cover: "/images/unreal/18.png"
tags: ["unreal", "blueprints"]
---
Components come in two main flavors: Actor Components and Scene Components (which are Actor Components with a transform). Both are always placed inside an Actor. Making custom components is not something fundamental, and you probably won’t need to, so I’m not going to spend a lot of time explaining them.

Scene Components are put in the Component hierarchy and have a transform (location, rotation, and scale).

Actor Components are added to an Actor, and do not exist in the hierarchy or have a transform. They only contain code.

Both have many similarities with Actors in that they also have a Begin Play, Tick, and Events. However they do not have a Construction Script. Although they can have functions that can be called from the owner Actor's Construction script.

![Component hierarchy](/images/unreal/18.png)

## Scene Components

Scene Components are mostly used as physical building blocks for Actors. Only if something needs a transform, you would want it to be a Scene Component. You want to limit the amount of attached Scene Components since each transform update will cost performance, especially if the component is something with collision.

## Actor Components

Actor Components have no transform, only logic and data. These can be used to easily add reusable code and functionality to an Actor. A good example are the Movement components, that you can add to any Actor, and will then allow for movement of the Actor as a whole.
