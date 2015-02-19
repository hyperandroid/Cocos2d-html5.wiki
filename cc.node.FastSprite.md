# cc.node.FastSprite

This object type is different from the `cc.node.Sprite` object in many different aspects:

* It expects to have same position and anchor points.
* Must have no children: hierarchies are not allowed.
* Are expected to have no input.
* Fallback to a regular Sprite for Canvas rendering.

The use cases may be little for this kind of Sprite, but:

* It uses a different webgl shader.
* Calculated transformation and projection on the GPU

which means the performance of this kind os Sprites is nearly 100% more than regular `cc.node.Sprite` objects.

Use this Sprite type object for most games, particles, explosions, and situations with a bloat of Sprites.
