# Actions

Actions (cc.action.Action) are Node state modifiers. For example, Actions change a Node position by making it traverse a path, or can animate its scale or color. 
The V4 actions implementation, though **100% backwards compatible with Cocos2d-html5 V2 and V3**, offers some advantages among which you could find:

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

All this actions are the equivalent to V3 ActionInterval action types. 
In V4, there's no difference between Instant and Interval actions. An Instant action is an Zero length Interval action.
To chain Actions and for example intercalate function calls, We have introduced full Action lifecycle.

## Action lifecycle

Action expose full lifecycle as follows:

* start -> called when the action first fires.
* end -> called when the action finishes. Actions flagged with setRepeatForever don't end unless explicitly stopped.
* repeat -> fired each time the action repeats. (what did you expect !??!?!)
* apply -> fired each time the Action modifies a node. The callback will receive the value that has just been set for a Node or Object (if it is a PropertyAction).
* pause
* resume

Expected callback functions are:

* Start, End, Pause and Resume events: function( action, target )
* Apply: function( action, target, value ). Value is an object of different types. For example:
  + Point for ScaleAction, MoveAction, PathAction, number for RotateAction, AlphaAction, Color for TintAction, etc.
  + Object for PropertyAction
* Repeat: function( action, target, repetitionCount ). If a callback is set it will be called even for Actions that don't repeat with repetitionCount=1 (first call).

The callbacks can be set like:

``` javascript

var action= cc.scaleBy( 2, 1.5, 3 ).
    onStart( function( action, node ) {
        ...
    }).
    onEnd( function( action, node ) {
        ...
    }).
    onRepeat( function( action, node, repetitionCount ) {
        ...
    }).
    onApply( function( action, node, valueSet ) {
        // scale will call onApply with a cc.math.Point object.
    });

```

The system guarantees that callbacks can be set for any Action type, event instant Actions like cc.CallFunc and that all callback functions will be called. 
For example, in a cc.CallFunc action, which does not have execution interval, the following callbacks will be called in a row: start -> apply -> repeat -> end

## Delay before and after

The actions system allows to set a delay before and after the Action starts Applying. If the Action repeats, the delays will be reapplied. 
This is interesting for setting Action pattern applications, and something that you can't do in previous engine's versions unless you create a Sequence, and add some filler actions before and after the expected Action.

The following methods control delays:

``` javascript
// d parameter for delay values will be either in seconds or 
// milliseconds depending on the selected time unit. 

action.setDelay(d);
action.setDelayAfterApplication(d);
```

_About time units see: ([Conventions](Conventions))._

## Action attributes

In V4, the Actions system has been rebuilt from the ground up. In this implementation some Action types have been integrated as attributes of a base Action object. 
The following Actions are now an Attribute:

### cc.repeat

``` javascript
// V3 call:
cc.repeat( cc.rotate( 1.5, 0, 360 ), 4 );

// V4 call:
cc.rotate( 1.5, 0, 360 ).
    setRepeat( 4 );
```

### cc.repeatForever

``` javascript
// V3 call:
cc.repeatForever( cc.rotate( 1.5, 0, 360 ), 4 );

// V4 call:
cc.rotate( 1.5, 0, 360 ).
    setRepeatForever();
```

### cc.delayTime

``` javascript

// A common V3 delay usage scenario:
cc.Sequence.create(actionBy2, cc.DelayTime.create(0.25), actionBy2.reverse())

// V4
cc.Sequence.create(actionBy2.setDelay(0.25), actionBy2.reverse())

```

* cc.speed
* cc.easing
* all cc.ease<*>
* cc.callFunc

## Reverse 

## Action composition

## Chainable API

### Sequence and Spawn

### actionTo/actionBy (relative)

## PropertyAction

## Action class hierarchy