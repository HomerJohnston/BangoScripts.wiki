# Overview

In this quick start tutorial, we're going to perform the following steps:

1) Create a simple configurable, reusable trigger blueprint.
2) Place one in a level.
3) Add a level script to it that prints "Hello World".

This is not a lot of work. Because Bango is blueprints, you'll already be familiar with it as soon as you start to use it.

# 1. Create a Trigger

Build any sort of trigger, button, or other feature to activate something in your game. To keep this simple, we're going to create a simple actor blueprint with a spherical collider. When a pawn overlaps the collider, we'll activate the trigger.

- Create a new Actor blueprint.
- Add a *Sphere Collision Component*. Set up its collision settings appropriately (I am simply setting it to the 'Trigger' channel below).
- Add a *Bango Script Component*.
- Code the blueprint graph to run the Bango Script Component on overlap begins.

<img width="1984" height="933" alt="image" src="https://github.com/user-attachments/assets/3f3c065b-c367-4e13-b584-23fad938b63a" />

<p align="center">Simple sphere trigger blueprint.</p>


&nbsp;