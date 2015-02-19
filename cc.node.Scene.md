# cc.node.Scene

A `cc.node.Scene` object is **100% compatible with its V3 counterpart**.
A Scene is a standalone animation element managed by a (cc.node.Director)[Director] object. Scenes are top level Node containers which among other things have:

* an ActionManager which handles Node actions and tasks.
* is the top level Input element.
* Keep priority and scene-graph orderer input trees.

In a difference with V3 code, each Scene object has its own `Scheduler` and `ActionManager`. The developer must not rely anymore in global instance objects like `cc.scheduler` and `cc.actionManager`. Decoupling code from global code references allows for better maintainability and code reusability.
We also get the effect of keeping Scenes as fully isolated execution units.

At creation time, a Scene has zero size, and must be adjusted to the desired size. Scenes need to be full canvas size to have input appropriately routed to Node objects that have events enabled by a call to `node.enableEvents( bool )`.

A `Scene` object is a plain `cc.node.Node` object, and as such, all of the Node methods, behaviors and properties are available for Nodes.

## Callbacks

A `Scene` object has 4 different callbacks:

* onExit: 
