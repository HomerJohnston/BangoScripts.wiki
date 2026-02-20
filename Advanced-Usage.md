## World Partition

PLACEHOLDER - features for better interop with World Partition are in progress.

&nbsp;

## Reusable Scripts (Content Folder Asset Scripts)

You can create reusable scripts in the content folder as normal assets. These are editable in the exact same way as level scripts. You can place references to level actors in these scripts, but it would normally be discouraged. Normally, in a content script, references to actors should be passed in as variables.

<p align="center"><img width="1001" height="294" alt="image" src="https://github.com/user-attachments/assets/2fe24b1c-6e4a-4e0f-94ed-4c74436054d9" /></p>

&nbsp;

## Script Input Variables

Any variables which are set to instance-editable can be set on the script instance (this is somewhat like normal blueprints). This is mostly intended for reusable content asset scripts.

Create some variables in the script and set them as instance-editable, and then assign them on the script in the level:

&nbsp;

<p align="center"><img width="896" height="610" alt="image" src="https://github.com/user-attachments/assets/11fc9227-ff03-4d53-84c6-7628e93dbcf6" /></p>
<p align="center"><i>Instance-editable variables created on a reusable content script asset</i></p>

&nbsp;

<p align="center"><img width="632" height="648" alt="image" src="https://github.com/user-attachments/assets/3b035f5c-bbd0-4f44-b235-a6f97773f929" /></p>
<p align="center"><i>Setting input variables on a script component in the level</i></p>

&nbsp;

## Persistent Scripts

By default, Bango will destroy scripts that stop running (by watching for running latent actions such as Delay nodes). If you have a script which needs to stay alive, such as to wait for an external event, you can control this:

- Edit the script's class settings
- Turn on `Prevent Auto Destroy`
- Manually run `Finish Script` to allow a script to be garbage collected

The blueprint compiler will warn you if you turn on `Prevent Auto Destroy` and forget to place any Finish Destroy nodes.

> [!CAUTION]
> Because running scripts are not serialized, you should not rely on this for long-running things that might span across save points. You will not be able to save/load the execution state of a running Bango Script! Despite that, this feature might be useful for e.g. a room puzzle where there was a save game before entering the room, you must solve multiple things before being allowed to progress out of the room, and there will be another save point only after exiting the room.

&nbsp;

<p align="center"><img width="896" height="606" alt="image" src="https://github.com/user-attachments/assets/1ffc76da-77b4-4ad5-a651-898c3af2f112" /></p>
<p align="center"><i>Setting up a script to persist beyond its own Start Event function</i></p>

&nbsp;

## Script Billboards

You can customize the level viewport billboards of scripts. This is dynamically async-generated on startup and cached; multiple scripts using the same billboard customization will use the same texture resource.

<p align="center"><img width="580" height="541" alt="image" src="https://github.com/user-attachments/assets/4ebe6c71-392c-48dc-a81c-0590b93d92aa" /></p>

&nbsp;

## Preloading Scripts

PLACEHOLDER (planned future feature)

&nbsp;

## Project/Editor Settings

- Bango contains no Project Settings.
- There is an Editor Settings category containing some basic QoL settings.
- There is a custom viewport show flag: `Developer > Bango Scripts`. Disabling this will disable viewport features.