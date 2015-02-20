# cc.node.Director

`Director` object is the main engine choreographer. It is in charge of managing [Scenes](cc.node.Scene), to put them to play directly or using Transition objects, feed the virtual timelines, route input to the current executing Scene, etc.
On average, there will be only Director instance. V3 of the engine imposed a limitation to only one Director, but V4 allows you to have multiple of them. The variable `cc.director` still exits, will point to the latest created Director object and has hence, been deprecated. 
V4 is removing all statically accesible engine objects in favor of a more decoupled API.

A `Director` object has a [Renderer](cc.render.Renderer) object which exposes a [RenderingContext](cc.render.RenderingContext). This rendering context is a common interface implemented by a Canvas and a WebGL renderer. The rendering will be consistent across renderer where it makes sense. This rendering context will be sent down the line to every Node that executes the `visit( ctx )` method. This means that regardless the renderer set, every node will have a consistent way of drawing itself, with the same drawing capabilities across renderers.

## Running scenes
The `Director` is responsible for putting Scenes into play. 

### runScene

This is the main function to have a scene playing in the Director.
In current V4 implementation, Transitions are not Scenes. A Transition object is something that manages two scenes, and has some callbacks to notify about the process of entering and exiting an scene. See [Transitions](cc.transition.Transition).

The V4 `Transition` enforces reusability, so that a Transition must not be bound to an Scene at construction time. Though V3 and V4 creation semantics are valid, the preferred way of running a scene would be:

``` javascript 

// V3 and V4 valid code
cc.director.runScene( new cc.TransitionFade(1.2, scene) );

// V4. expected call. The runScene semantics make clear it expects a Scene.
cc.director.runScene( scene, new cc.TransitionFade(1.2) );
```

### Other run scene methods:

* `pushScene( scene )`
* `popScene( )`
* `popToRootScene( ) // pop all scenes on the stack but one.`
* `popToSceneStackLevel( level ) // pop all scenes until 'level' scenes keep in the stack.`

## Starting the animation
The director is also responsible of starting the animation loop. When the first scene is executed, the animation loop starts automatically, and ends automatically when no scene is present.
The methods that control explicitly the animation loop are:

* `StartAnimation()` or `resume()`
* `endAnimation()` or `pause()`

## Scene creation
Scenes, like other nodes, can be created just by calling its constructor: `new cc.node.Scene()`. The created Node (type Scene in this case) will have zero size. Unless a Resize Content policy has been set, you can make the Scene to have correct size by calling something like:

``` javascript
var scene= new cc.node.Scene();
var director_size= cc.director.getWinSize();
scene.setContentSize( director_size.width, director_size.height );
```

you can avoid all this code by letting the Director create the Scene. A call to `director.createScene()` will create a Scene with the correct size set. This call will only create the scene, not activate or added to run on the director.

## Scheduler
For decoupling purposes, ach `Scene` object has its own Scheduler and ActionManager. The director has its own scheduler, but no action manager, since Director objects don't have actions to execute.
The Scheduler, acts at director level, and not on specific nodes. Thus, Director scheduling capabilities are:

* `scheduleTask( task:cc.action.SchedulerQueueTask )`
* `schedule(callback_fn:cc.action.SchedulerTaskCallback, interval:number, [optional] repeat:number, [optional] delay:number)`
* `scheduleOnce(callback_fn:cc.action.SchedulerTaskCallback, delay:number)`
* `unschedule(callback_fn:cc.action.SchedulerTaskCallback)`
* `unscheduleAllCallbacks( [optional] target:Node)`