This quick start assumes that you know how to clone this plugin into your project's Plugins folder and compile it.

Because Bango uses *almost* normal blueprints, you'll already be familiar with it as soon as you start to use it. In this quick start tutorial we will:

1) Create a simple re-usable trigger blueprint.
2) Place your trigger into a level.
3) Add a simple level script to it, and edit it.
4) Play it!

&nbsp;

## Create a Trigger Blueprint

Build any sort of trigger, button, or other feature that will activate something in your game. We're going to create a very simple actor blueprint with a spherical collider to serve as a simple volume trigger. When anything overlaps this trigger actor, we'll run the trigger's script.

- Create a new Actor blueprint.
- Add a *Sphere Collision Component*. Set its collision settings appropriately (I am simply setting it to the 'Trigger' channel below).
- Add a *Bango Script Component*.
- Code the trigger's blueprint graph to call the *Bango Script Component's* `Run` function when an overlap begins.

&nbsp;

<p align="center"><img width="896" height="800" alt="image" src="https://github.com/user-attachments/assets/206b8ac5-5d0f-4fd9-9361-ba5a91bfaa56" /></p>

<p align="center"><i>Simple sphere trigger blueprint</i></p>

> [!NOTE]
> This is a very rudimentary trigger; your game will probably require more complex triggers.
> 
> [Bango Triggers](https://github.com/HomerJohnston/BangoTriggers), a separate plugin with configurable level triggers, is in development (unusable at this time).

> [!TIP]
> The Bango Script Component has some helpful settings on it. 
> - **Billboard**: Use these settings to hide, move, or customize the level editor billboard for this script component.
> - **Start Node Comment**: Use this to show a custom "ghost node" message over the script's Start event.
> - **Autoplay**: If this is checked, the Script Component will run this script on BeginPlay.
> - **Suppress** (instances only): If this is checked, the script will ignore all run requests. This is editor-only!
> - **Allowed Contexts**: Control whether the script is normally editor-only, shipping-only, server-only, test-only, etc.

&nbsp;

## Place Trigger in a Level

Load up a map, and put your trigger into the level. Configure it (size, any other settings). You should have something that looks like this:

&nbsp;

<p align="center"><img width="884" height="688" alt="image" src="https://github.com/user-attachments/assets/44ab7135-ae3d-4f1e-a715-d6df6e52d1d2" /></p>
<p align="center"><i>Our simple trigger blueprint, placed into a level</i></p>

&nbsp;

## Add a Level Script on the Trigger

You can either select the script component and use the "Level Script" button on the details panel, or hover your mouse over the script in the editor viewport and press the "New Script" popup button. After creating a new script, a read-only preview of the script's graph is visible in the details panel. Click on the edit button in the top-left to open and edit the script.

&nbsp;

<p align="center"><img width="896" height="548" alt="NewScriptCreation" src="https://github.com/user-attachments/assets/22de8ec2-611d-4f29-a7a4-a60c1026428d" /></p>
<p align="center"><i>Left: Details panel showing new Level Script button | Right: Hover-popup in the level editor viewport</i></p>

&nbsp;

<p align="center"><img width="867" height="743" alt="image" src="https://github.com/user-attachments/assets/9ad2ec92-bb18-4987-b91a-7f45fc20d5f4" /></p>
<p align="center"><i>Details panel after spawning a new script; Edit button is on the top-left of the preview graph </i></p>

&nbsp;

## Edit the Level Script

After opening the level script, start scripting! You are now creating normal blueprint graph code, with a few extras. Most importantly, you can copy/paste level actors onto the graph, or drag actors from the level outliner onto the graph.

&nbsp;

<p align="center"><img width="889" height="1275" alt="image" src="https://github.com/user-attachments/assets/6844d027-904c-4bbe-bf3b-c1bc3a3bdba3" /></p><p align="center"><i>New level script, with references to level actors</i></p>

&nbsp;

## Play!

https://github.com/user-attachments/assets/774e5728-6089-45ba-bbc7-4b818fb4fadd

Back to [Home](https://github.com/HomerJohnston/BangoScripts/wiki)