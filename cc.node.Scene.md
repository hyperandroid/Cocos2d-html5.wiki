# cc.node.Scene

A `cc.node.Scene` object is **100% compatible with its V3 counterpart**.
A Scene is a standalone animation element managed by a (cc.node.Director)[Director] object. Scenes are top level Node containers which among other things have:

* an ActionManager which handles its children Node actions and tasks.
* is the top level Input element.
* Keep priority and scene-graph orderer input trees. Something a developer will never interact with directly, but good to know anyway.

In a difference with V3 code, each Scene object has its own `Scheduler` and `ActionManager`. The developer must not rely anymore in global instance objects like `cc.scheduler` and `cc.actionManager`. Decoupling code from global code references allows for better maintainability and code reusability.
We also get the effect of keeping Scenes as fully isolated execution units.

At creation time, a Scene has zero size, and must be adjusted to the desired size. Scenes need to be full canvas size to have input appropriately routed to Node objects that have events enabled by a call to `node.enableEvents( bool )`.

A `Scene` object is a plain `cc.node.Node` object, and as such, all of the Node methods, behaviors and properties are available for Nodes.

## Timeline

The most important feature os a Scene is that it is a unique and independent virtual timeline. If a scene object is fed and removed from a `Director` object, whenever is fed back again in the `Director` everything will be there as it was freeze: `Nodes`, `Actions`, `Tasks`, etc. will restart from its previous position and state.
This is useful for almost every in-game use case. For example:

* a pause scene.
* different game parts: menu, gameplay, results, etc. all should be different Scenes.

## Callbacks

A `Scene` object has 4 different callbacks:

* onEnter:fired when the scene enters director. The scene has input and has time fed.
* onExit: fired when the scene exits director. It won't receive any more time and is not visible and input won't be routed to any of its children Nodes anymore.
* onEnterTransitionDidFinish. If the scene is under a [`Transition`](Transition) object control, this callback fires when the transition has ended applying.
* onExitTransitionDidStart. If the scene is under a [`Transition`](Transition) object control, this callback fires when the transition starts applying.
