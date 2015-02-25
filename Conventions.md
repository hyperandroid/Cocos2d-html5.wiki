# Conventions

This page explains some engine conventions that will deeply affect core engine functionality.

## Positive rotation angle

When the positive y-axis points upwards (natural axis), positive rotations happen in a clockwise manner. This is not an error, just a convention. 
This convention can not be changed.

## Actions/Scheduler time unit

The default time scale will be measured in seconds. For example:

``` javascript
cc.scaleBy(1.5, 0, 1);
```

will change a Node's scale by incrementing its scaleY during 1.5 seconds.

The following code:

``` javascript
    cc.action.setTimeReferenceInSeconds();
    cc.action.setTimeReferenceInMillis();
```

will allow to change this convention, select time reference either in seconds or milliseconds.

This method calls must be issued before creating a Director object, otherwise odd results may occur.
It should not be changed after setting it.

## Renderer y-axis zero position

The default y-axis points upwards regardless the type of renderer selected.
This y-axis direction, is natural for WebGL/OpenGL, but for a Canvas object, the y-axis naturally points downwards. Keeping away performance implications, this convention can be changed for both types of renderers by calling:

``` javascript
    // make the y-axis point upwards (default)
    cc.render.RENDER_ORIGIN=cc.render.ORIGIN_BOTTOM;
    // make the y-axis point downwards
    cc.render.RENDER_ORIGIN=cc.render.ORIGIN_TOP;
```

All drawing operations like SpriteFonts, Sprites, etc. will take this convention into account.
The y-axis direction must be set before creating a Renderer object, and should not be changed after that.

## Node anchors

Until Cocos2d-html5 V4, the engine offered only one anchor point for position and transformation, and a flag method to avoid anchoring to position.
In V4, there are two different anchors controlled by the methods:

``` javascript
node.setPositionAnchor( ax, ay );
node.setTransformationAnchor( ax, ay );

// this method sets the same anchor for both, position and transformation
setAnchorPoint( ax, ay );
```

The default anchor points for position and transformation is (0.5, 0.5), that is, Node center. This can be changed by:

``` javascript
    // set default position anchor
    cc.node.DEFAULT_ANCHOR_POSITION=        new cc.math.Vector(0.5,0.5);
    // set default transformation anchor
    cc.node.DEFAULT_ANCHOR_TRANSFORMATION=  new cc.math.Vector(0.5,0.5);
```