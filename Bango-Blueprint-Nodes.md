Bango includes several custom blueprint nodes. Find them in the "Bango|Scripting" category.

### Find Actor

This node is responsible for referencing other actors in a level. Bango will create this node automatically when you copy-paste one or more actors into the graph, or when you drag actors from the world outliner onto the graph.

When placed manually in a graph, this node looks up an actor by a "Bango ID". Bango IDs are a component that can be added to actors to give them a typed name. *Bango IDs are not being actively used at this time and this system may be removed at some point if I do not find any utility in keeping it.*

&nbsp;

### Finish Script

Once this node runs, the running script instance will be marked as garbage and permitted to be deleted.

&nbsp;

### Goto (start)

This is used in pair with one or more ***Goto (end)*** nodes. It creates, in effect, an unordered *Sequence* node, with invisible connections. If you have more than one in your graph you can give them names.

&nbsp;

### Goto (end)

One or more of these is used in pair with a ***Goto (start)*** node.

&nbsp;

### Run Script

Use this to run a content script asset. Any script variables which are set as `Expose On Spawn` will be editable on the node. Returns a script handle which can be used to abort execution of the script.

&nbsp;

### This

Every script is ran by something! This gives access to the object that ran the script. This would often be a Bango Script Component, or `Self` where the script was run using a `Run Script` node.

&nbsp;

### Wait

This is an alternative to UE's built-in Delay node. It is intended to be more compact, and includes animation to make it easier to watch a running script progress.

&nbsp;
