Bango includes several custom blueprint nodes. Find them in the "Bango | Scripting" category. If you have any suggestions for nodes to make scripting easier, please consider posting a suggestion as an issue.

&nbsp;

### Actor Reference Node (Find Actor)

This node is responsible for referencing other actors in a level. Bango will create this node automatically when you copy-paste one or more actors into the graph, or when you drag actors from the world outliner onto the graph. 

When placed manually in a graph, this node looks up an actor by a "Bango ID". Bango IDs are a component that can be added to actors to give them a typed name. *Bango IDs are not being actively used at this time and this system may be removed at some point if I do not find any utility in keeping it.*

> [!WARNING]
> Bango's actor reference nodes use ***soft object pointers***. If you are using World Partition, or otherwise referencing actors from other levels, you must assume full responsibility to ensure that those actors are loaded and exist when this script runs.

![FindActorNode](https://github.com/user-attachments/assets/5cbac98c-58d3-44b3-9ba8-ffc6daf547dc)

&nbsp;

### Finish Script

Once this node runs, the running script instance will be marked as garbage and permitted to be deleted.

<img width="690" height="222" alt="image" src="https://github.com/user-attachments/assets/71b16600-0a40-41bb-9bfc-9acb2495a540" />

&nbsp;

### Goto (start) & Goto (end)

These are used together. It creates, in effect, an unordered *Sequence* node, with invisible connections. If you have more than one in your graph you can give them names.

<img width="697" height="388" alt="image" src="https://github.com/user-attachments/assets/7f3fec11-6f20-4867-a9cb-33a1a7fa3cff" />

&nbsp;

### Run Script

Use this to run a content script asset. Any script variables which are set as `Expose On Spawn` will be editable on the node. Returns a script handle which can be used to abort execution of the script.

<img width="692" height="689" alt="image" src="https://github.com/user-attachments/assets/9092a57f-2a3f-4e68-9837-316bd8c3b6f7" />

&nbsp;

### This

Every script is ran by something! This gives access to the object that ran the script. This would often be a Bango Script Component, or `Self` where the script was run using a `Run Script` node.

<img width="716" height="275" alt="image" src="https://github.com/user-attachments/assets/f7fcbe3b-1785-4550-8a20-0c10fe42f485" />

&nbsp;

### Wait

This is an alternative to UE's built-in Delay node. It is intended to be more compact, and includes animation to make it easier to watch a running script progress.

<img width="737" height="567" alt="image" src="https://github.com/user-attachments/assets/b57163df-8cee-4d6e-84eb-02abe24f664a" />

&nbsp;
