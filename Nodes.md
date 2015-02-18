# Nodes

Nodes are the core engine entities. Nodes can:

* Be drawn on the screen.
* Contain other nodes.
* Have hierarchical transformations (from parent to children).
* Get input routed.
* Schedule actions and/or tasks.

The core node is `cc.node.Node`. This is the base type, and unlike V3 API, a Node object by default can draw itself as a solid color.