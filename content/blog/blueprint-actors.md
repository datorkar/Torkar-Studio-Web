---
title: "Blueprint Actors"
date: 2026-12-22T00:07:00Z
description: "Unreal Blueprint Actor performance: Construction Script, Begin Play, Tick, Event Dispatchers, casting, timelines, traces and pure functions."
summary: "Construction Script, Tick, events and the nodes that cost you."
cover: "/images/unreal/06.png"
tags: ["unreal", "blueprints"]
---
Blueprint Actors are perhaps the most used class in any Unreal game. They exist in the world, have Components, and all implement some of these main Events listed below.

## Construction Script

This is the location for any scripting you’d want to do before runtime, in editor. Things like adding components, setting variables based on settings, and doing anything that can happen before the actual game runs (before runtime).

Because this is all done before the game runs, in editor, anything you do here incurs absolutely no runtime performance cost unless the Actor is dynamically spawned. Use it whenever you can. A good thing is to check your Begin Play for things that could be moved over to the Construction Script.

A good example usage would be the creation of Dynamic Material Instances, or using lots of Line Traces.

The exception to all of this is a spawned Actor. On spawn the Construction Script still runs at runtime, followed by Begin Play.

![Construction Script creating a Dynamic Material Instance](/images/unreal/03.png)

## Begin Play

Begin Play runs whenever an actor is Spawned or Loaded in. This is on runtime and as such you need to be mindful of what you do. It’s triggered only once. Things that are not time-based (like a delay or timeline) and don’t use an external Actor reference should be moved to the Construction Script instead.

![Begin Play driving a timeline](/images/unreal/04.png)

## Event Tick

Tick is the most notorious place to do anything. Avoid it if you can. You can turn off ticking for an Actor on spawn by changing the setting in the Class Defaults.

You can also change the time between each tick. This is one of the simplest ways to lower the amount of ticking, setting it to 0.0 will mean that every frame Tick will be called. An interval shorter than the frame time changes nothing, so to get a reduction even at 30 FPS you want it above 0.033 (33 milliseconds, about 30 times per second).

![Actor Tick settings](/images/unreal/05.png)

Generally very little should need to be on Tick, and a lot can be Event based (see below). However some things like interpolation of values and movement do need to run each frame.

You can also enable and disable ticking based on Events. For example you can turn off the ticking of an Actor when the player is not close, or when the Actor is no longer active for any other reason. All other Events will run even when the Tick is disabled.

![Enabling Tick on overlap](/images/unreal/06.png)

A more advanced system, like the Significance Manager plugin with your own significance components, can help manage Tick rates and whether something needs to Tick at all. I might make this a separate post, as it is not a basic feature.

## Event Dispatchers

Events are a huge part of creating a game. Instead of doing something every frame, you can use Events and Event Dispatchers to only run code when something actually happens.

Certain Components have Event Dispatchers you can bind stuff to, a much used example is On Component Begin/End Overlap.

![Events driven by component overlaps](/images/unreal/07.png)

You can find these Events in the Component’s details, under the header ‘Events’.

![Component events in the Details panel](/images/unreal/08.png)

You can also create your own Event Dispatchers on the Actor as a whole, in the My Blueprint Window, below the Variables. You can click the ‘+’ next to Event Dispatchers to create a new Event Dispatcher, and the idea is you call it On[SomethingHappened]. So a good example would be OnSwitchActivated.

![Event Dispatchers list](/images/unreal/09.png)

Then by dragging them into your Blueprint you can call the Event Dispatcher, and subsequently trigger all events that have been bound to this Actor’s Event Dispatcher.

![Calling an Event Dispatcher](/images/unreal/10.png)

In a different Blueprint (Actors, Components, and Level Blueprints) you can bind to these Event Dispatchers from a reference of this Actor, for example on Begin Play.

![Assigning to an Event Dispatcher](/images/unreal/11.png)

![Binding an event on Begin Play](/images/unreal/12.png)

## Heavy Nodes

There are a bunch of Nodes that are inherently costly, and should probably be avoided on Tick altogether, and used sparingly outside of that. You can use some more easily in a Construction Script if you know the Actor is placed in-editor, and not spawned at runtime.

### Casting

Casts are discouraged because of multiple reasons.

The cast itself is cheap; the main issue is hard references. When you cast to a Blueprint class, it will create a hard reference, which means that the Class will be loaded in as well. This can become problematic if relatively unrelated classes use casting to communicate with each other. It will create a spiderweb of Hard References and cause a lot of memory bloat and increased loading times. Try to only cast/reference other Actors you know are directly related and loaded in. Casting to a native C++ class, or to a class that is always loaded anyway, doesn’t have this memory cost. Hard references also impact Editor performance, since when you open a level, anything that is in that level will also load its hard references.

![Cast node](/images/unreal/13.png)

### Timelines

Timelines can be useful when you don’t want to use the Tick function. They perform an update each Tick until they are done or stopped. The issue is that they are harder to optimize: the Timeline editor has no tick rate setting, although you can call Set Component Tick Interval on the Timeline component. They also count as an extra component in the Actor they are in, and that incurs an extra fixed cost.

![Timeline node](/images/unreal/14.png)

### Traces by Channel, Profile, and Object

Line traces have a real cost because they need to query the physics scene, and it adds up quickly. Preferably this doesn’t happen each frame, but only when needed. Tracing cost is dependent on a few factors; trace length, trace complex, and optionally how many Object Types it needs to trace against.

There is a node that only traces a single primitive component called Line Trace Component which is cheaper, but less useful because you need to find the specific components first.

![Line trace nodes](/images/unreal/15.png)

### Pure functions

Pure functions are like regular functions, except for two things:

- They don’t have execution pins.
- They run again for every node with execution pins that uses their results.

On a regular function, when the execution is run it will do all logic inside the function, and save the returned values as the outputs. This allows you to use the returned values as much as you want without the function running over and over each time. This is good.

![Regular function, trace runs once](/images/unreal/16.png)

On a pure function, it will run the whole function again for each executing node that uses a result, this means the returned values are not saved. This can be terrible when using a value from a pure function many times, and especially when the function is heavy, like when it contains a Line Trace.

![Pure function, trace runs twice](/images/unreal/17.png)
