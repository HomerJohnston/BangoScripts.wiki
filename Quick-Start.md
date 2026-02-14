# Overview

In this quick start tutorial, we're going to perform the following steps:

1) Create a simple configurable, reusable trigger blueprint.
2) Place your trigger into a level and configure it.
3) Add a level script to it that prints "Hello World".

This is not a lot of work. Because Bango is blueprints, you'll already be familiar with it as soon as you start to use it.

## 1. Create a Trigger

Build any sort of trigger, button, or other feature to activate something in your game. To keep this simple, we're going to create a simple actor blueprint with a spherical collider. When a pawn overlaps the collider, we'll activate the trigger.

- Create a new Actor blueprint.
- Add a *Sphere Collision Component*. Set up its collision settings appropriately (I am simply setting it to the 'Trigger' channel below).
- Add a *Bango Script Component*.
- Code the blueprint graph to run the Bango Script Component on overlap begins.

&nbsp;

<p align="center"><img width="896" height="800" alt="image" src="https://github.com/user-attachments/assets/206b8ac5-5d0f-4fd9-9361-ba5a91bfaa56" /></p>

<p align="center"><i>Simple sphere trigger blueprint</i></p>

> [!TIP]
> The Bango Script Component has some helpful settings on it. 
> - Billboard: Use these settings to hide, move, or customize the level editor billboard for this script component.
> - Start node comment: Use this to show a custom "ghost node" message over the script's Start event.
> - Autoplay: If this is checked, the Script Component will run this script on BeginPlay.
> - Prevent Running (on instances only): If this is checked, the script will ignore all run requests.

&nbsp;

## 2. Place a Trigger

Load up a map, and put your trigger into the level. Configure it (set the size of it, any other settings for your own trigger class, etc.). You should have something that looks like this:

&nbsp;

<p align="center"><img width="884" height="688" alt="image" src="https://github.com/user-attachments/assets/44ab7135-ae3d-4f1e-a715-d6df6e52d1d2" /></p>
<p align="center"><i>Simple trigger blueprint, placed into a level</i></p>
&nbsp;

## 3. Add a Level Script

You can either hover your mouse over the script icon and press the popup button, or select the script component and use the details panel button: