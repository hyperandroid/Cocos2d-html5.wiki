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

In V4, the Actions system has been rebuilt from the ground up. In this implementation some Action types have been integrated as attributes of a base Action object. Conceptually, these Actions are understandable more as an attribute than an Action acting on  another Action.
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

### cc.speed

``` javascript

// V3 call:
cc.speed( cc.rotation( 1.5, 0, 360 ), .5 );

// V4
cc.rotation( 1.5, 0, 360 ).
    setSpeed( 0.5 );
```

### cc.callFunc

``` javascript

// V3 call:
cc.sequence( cc.rotation( 1.5, 0, 360 ), cc.callFunc( function() {
    ...
});

// V4
cc.rotation( 1.5, 0, 360 ).onEnd( function() {
    ...
} );
```

As you can see, there's no need to create a new Action, and to pack different actions in a Sequence to have the callback called when the rotation Action ends.

### All cc.ease<*>

This is an important different approach in V4 than V3. Easing has been promoted to a different Object, a cc.action.Interpolator instead of an Action. Thus, Actions have an attribute of Interpolator type.
Some features of an Interpolator object is that they can be inverted, and/or have an Action applied in a ping-pong. The ping-pong effect could be:

``` javascript

// V3
cc.sequence( cc.rotateBy( 2, 0, 360 ), cc.rotateBy( 2, 360, 0 ) );
// or another very common idiom:
cc.sequence( cc.rotateBy( 2, 0, 360 ), cc.rotateBy( 2, 0, 360 ).reverse() );

// V4. false means: not inverted. true means: ping-pong effect.
cc.rotateBy( 2, 0, 360 ).
    setInterpolator( cc.action.Linear( false, true ) );

// both code blocks give the same results.
// V4 code has many advantages, like that there's no need to duplicate or reverse the action.

```

** Important to note is that interpolators should not be applied to Sequences.

## Reverse 

Until V4, the way of reversing an Action, either Instant, Interval, Sequence or Spawn was to call reverse(), which actually built a new Action, and internally had to apply some complex logic to apply values in reverse order.
On the other hand, in V4 we realized there's no need to build new Actions, and modify the application parameters, but rather, apply the Action in reverse time order. To do so, cc.ease actions have been rebuilt as independent objects with reversing capabilities. This new approach is more maintainable and memory efficient.

``` javascript

var move1 = cc.MoveBy.create(3, cc.p(250, 0));
var move2 = cc.MoveBy.create(3, cc.p(0, 50));
var tog1 = cc.ToggleVisibility.create();
var tog2 = cc.ToggleVisibility.create();
var seq = cc.Sequence.create(move1, tog1, move2, tog2, move1.reverse());
var action = cc.Repeat.create( cc.Sequence.create(seq, seq.reverse()), 3 );

// V3
// to have action inversely applied, you can either (duplicate Actions):
var action_reverse = action.reverse();
// to have both: action and its reverse applied:
var sequence= cc.sequence( action, action.reverse() )

// V4
// or call:
// to have action inversely applied (true=reverse, false=ping-pong):
var action_reverse= action.setInterpolator( cc.action.Linear( true, false ) );
// action_reverse and action are the same action.

// to have both: action applied and its reverse applied:
var sequence= action.setReversed();
```

## Chainable API

In V4 Node objects come with some advanced API features like `enumerateChildren` or a new Action definition API. The reason behind this is to enforce serialization.

The method `Node.startActionChain()` create an ActionChainContext object which allows for more compact action syntax like:

``` javascript

// V4

n.startActionChain().
    actionSequence().
        setRepeatForever().
        onEnd( function() {
            console.log("end");
        }).
        actionRotate().
            to(180).
            setRelative(true).
            setDuration(1).
        actionScale().
            to( {x:0, y:1 }).
            setRelative(true).
            setDuration(1.5).
        actionScale().
            to( {x:1, y:1}).
            setRelative(true).
            setDuration(1.5).
        actionTint().
            to( {r: -.5, g: -.5, b: -.5 } ).
            setRelative(true).
            setDuration( 2).
    endSequence();

// code equivalent to V3

var r = cc.repeat(cc.rotateBy(2, 180), 1);
var s00 = cc.scaleBy(1.5, 0, 1);
var s01 = cc.scaleBy(1.5, 1, 1);
var seq0 = cc.sequence(r, s00, s01, cc.tintBy(2, -128,-128,-128));

```

There's an option to work on Sequences like:

``` javascript

n.startActionChain().
        actionRotate().
            to(180).
            setRelative(true).
            setDuration(1).
        then().
        actionScale().
            to( {x:0, y:1 }).
            setRelative(true).
            setDuration(1.5).
        then().
        actionScale().
            to( {x:1, y:1}).
            setRelative(true).
            setDuration(1.5).
        then().
        actionTint().
            to( {r: -.5, g: -.5, b: -.5 } ).
            setRelative(true).
            setDuration( 2).
```

The `then()` call chains actions, deferring the start time to the correct execution time based on action's duration and delay before/after application.

### Sequence and Spawn

In this API, unless a `then()` call is made the result is equivalent to a V3 `cc.Spawn` Action type.
A `.actionSequence()` call creates a equivalent to a V3 `cc.sequence`. To make it behave as a cc.sequence or cc.spawn, you can call `.setSequence(boolean)`.

### actionTo/actionBy (relative)

V3 API makes clear distinction between relative and absolutely applied Actions. 
In the chainable API this is stated by calling `.setRelative(bool)`.

### serialization

TBD

## PropertyAction

TBD

## Action class hierarchy

TBD