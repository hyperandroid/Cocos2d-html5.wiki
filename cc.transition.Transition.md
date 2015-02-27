# cc.transition.Transition

The `Transition` objects handle the way in which `Scene`s are entered or exited from the Screen. Managed by `Director` objects, the usage is very straightforward and leads to elegant effects for `Scene` change.

`Transition` are passed in to `director.runScene()` method. The current runScene method implementation is:

``` javascript
runScene(
    scene_or_transition {cc.node.Scene|cc.transition.Transition},
    transition {cc.transition.Transition=} 
);
```

In V3, `Transition` Objects where special `Scene` objects and thus, the call to runScene was of the form:

``` javascript
// V3 code
runScene( scene: {cc.node.Scene} );
```

But, the V4 implementation has changed, and Scenes are objects that handle two `Scene` object based on `Action`s. Thus to make the call compatible with V3 the developer can do:

``` javascript
// V3 compatible call. Forces the transition to be built for a Scene object
director.runScene(
    scene_or_transition {Scene|cc.transition.Transition}, 
    transition {cc.transition.Transition=} 
);

// or

// the preferred way which enforces Transition object 
// reusability since it is not bounds to a Scene object:
director.runScene(
    scene {cc.node.Scene}, 
    transition {cc.transition.Transition=}
)
```

## Transition types

Currently there are two types of transitions:

### cc.transition.TransitionMove

This transition moves scenes in and out by translating them from 4 different directions:

* cc.transition.TransitionSlideInL  // left
* cc.transition.TransitionSlideInR  // right
* cc.transition.TransitionSlideInT  // top
* cc.transition.TransitionSlideInB  // bottom

### cc.transition.TransitionFade

Does a crossfade effect between entering and exiting `Scene` objects.

### Transition commons

Once the transition is created, a `TimeInterpolator` object can be set to apply the transition effects differently. The interpolator applies the same to entering and exiting scenes.

The other parameter to control de Transition is the duration, which is set at creation time.

## Transition lifecycle

The developer can set a callback function to be notified when the `Transition` finishes. To do so, pass in a callback function to onTransitionEnd method like:

``` javascript
director.runScene(
    scene1,
    new cc.transition.TransitionSlideInT(2).
        onTransitionEnd(function (transition /* cc.transition.Transition */ ) {
            // callback code here.
        })
);

```

The transition will also callback code on the `Scene` objects by invoking:

``` javascript
// fired when the transition starts for the entering Scene
onEnter(function (scene) {} );

// fired when the transition ends for the exiting Scene
onExit(function (scene) {} );

// fired when the transition ends for the entering Scene
onEnterTransitionDidFinish(function (scene) {});

// fired when the transition starts for the exiting Scene
onExitTransitionDidStart(function (scene) {} );
```