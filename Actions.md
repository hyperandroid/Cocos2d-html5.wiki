# Actions

Actions (cc.action.Action) are Node state modifiers. For example, Actions change a Node position by making it traverse a path, or can animate its scale or color. 
The V4 actions implementation, though 100% backwards compatible with Cocos2d-html5 V2 and V3, offers some advantages among which you could find:

* New chainable API.
* Full Action lifecycle exposure.
* Simplified actions hierarchy.
* Rebuilt actions model. Easing, Repeat, Speed, are Action attributes, and not Actions.

## Action Types

The list of available actions in V4 are:

* Alpha -> modifies transparency.
* Animate -> modifies a Sprite SpriteFrame.
* Move -> moves a Node across a line.
* Path -> moves a Node across a complex path. Optionally can tangentially rotate the Node.
* Rotate -> changes a Node rotation angle.
* Scale -> changes a Node scale.
* Tint -> changes a Node Color.
* Sequence -> contains other Actions, creating a separate Action timeline.
* Property -> modifies an arbitrary numeric property not necessary belonging to a Node. For example, it can modify a sound volume.
* Jump -> modifies a Node position and makes it jump.

## Action lifecycle

## Chainable API

