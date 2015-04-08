# RenderingContext

The rendering context is the rendering object every <code>cc.node.Node</code> draw method receives. With this object, every node can do advanced arbitrary painting, from drawing textures or chunks of textures to shapes and paths. 

The <code>cc.render.RenderingContext</code> object is an interface which has two different implementations for Canvas and WebGL. While the Canvas implementation mainly forwards calls to the  already available <code>Canvas2dRenderingContext</code>, the WebGL implementation aims at Canvas2dRenderingContext feature match, and visual consistency between them both. So it brings to WebGL all the missing 2d drawing capabilities.

It is fully consistent with how the Canvas rendering works, so results should be visually equivalent. Nonetheless there are some drawing capabilities which are not cross renderer consistent, like tinting or mesh drawing for example.

This is the current [RenderingContext](https://github.com/hyperandroid/Cocos2d-html5/blob/develop/src/render/RenderingContext.ts) implementation.

The drawing capabilities are divided as follows and will apply equally for canvas or WebGL renderers unless explicitly stated:

## Transformation 

All operations are affected by the current transformation matrix set, from lines, to images, to the fill operations like patterns or gradients. Transformations are cumulative.

``` javascript

        /**
         * Set rendering context current transformation matrix.
         * Preferred way of setting this will be by calling 
         *    <code>matrix3.setRenderingContextTransform</code>.
         */
        setTransform( a : number, b: number, c : number, d: number, tx : number, ty : number );

        /**
         * Concatenate the matrix described by a,b,c,d,tx,ty with the current transformation matrix.
         */
        transform( a : number, b: number, c : number, d: number, tx : number, ty : number );

        /**
         * Rotate the current rendering context matrix by radians.
         */
        rotate( angleInRadians : number );

        /**
         * Translate the current rendering context.
         */
        translate( x:number, y:number );

        /**
         * Scale the current rendering context.
         */
        scale( x:number, y:number );
```

## Path definition

The rendering context has path definition capabilities. The path can then be stroked (have its contour traced), or filled. Each path definition operation is first transformed by the current transformation matrix, and then added to the path making the path to always be in screen space. Internally the <code>RenderingContext</code> uses a a [[Path object|cc.math.Path]] to keep track of the path.

Fill/Stroke operations have different modifiers like the line width or the fill style.

### Path construction

``` javascript
        /**
         * The the current rendering context to reset the internal path representation.
         * This method should be called to start a fresh path tracing/filling operation.
         * This operation will be affected by the current transformation matrix.
         */
        beginPath();

        /**
         * Move the path tracer position.
         * This operation will be affected by the current transformation matrix.
         */
        moveTo(x:number, y:number);

        /**
         * Add a line from the current path position to the desired position.
         * This operation will be affected by the current transformation matrix.
         */
        lineTo(x:number, y:number);

        /**
         * Add a cubic bezier from the current path position defined by the two control 
         * points and the final curve point.
         * This operation will be affected by the current transformation matrix.
         */
        bezierCurveTo( cp0x:number, cp0y:number, cp1x:number, cp1y:number, p2x:number, p2y:number );

        /**
         * Add a quadratic bezier from the current path position defined by 
         * one control point and the final curve point.
         * This operation will be affected by the current transformation matrix.
         */
        quadraticCurveTo( cp0x:number, cp0y:number, p2x:number, p2y:number );

        /**
         * Create a new rectangular closed contour on the current path.
         * This operation will be affected by the current transformation matrix.
         */
        rect( x:number, y:number, width:number, height:number );

        /**
         * Add an arc segment to the current path.
         * The arc will be drawn as the least angle difference between startAngle and endAngle. 
         * This means that if an arc is defined from 0 to 100*PI radians, the arc will actually
         * be from 0 to 2*PI radians.
         * This operation will be affected by the current transformation matrix.
         */
        arc( x:number, y:number, radius:number, 
             startAngle:number, endAngle:number, counterClockWise:boolean );

        /**
         * Close the current contour on the current path.
         * Successive path operations will create a new contour.
         * This operation will be affected by the current transformation matrix.
         */
        closePath();
```

### Stroke attributes

Stroke attributes are used to define the stroke poly-line features. The line width is affected by the current transformation matrix. Line attributes definition can be checked here: [Efficient WebGL stroking](http://labs.hyperandroid.com/efficient-webgl-stroking).

``` javascript

        /**
         * Set the current path line cap. 
         * This call will have effect when a call to <code>stroke</code> is performed.
         * @param cap {cc.render.LineCap}
         */
        setLineCap( cap:LineCap );

        /**
         * Get the current line cap.
         */
        getLineCap() : LineCap;

        /**
         * Set the current path line join. 
         * This call will have effect when a call to <code>stroke</code> is performed.
         * @param join {cc.render.LineJoin}
         */
        setLineJoin( join:LineJoin );

        /**
         * Get the current line join.
         */
        getLineJoin() : LineJoin;

        /**
         * Set the line width for stroking a path.
         * The lineWidth will be affected by the current transformation matrix.
         */
        setLineWidth( w:number );

        /**
         * Get the current line width.
         */
        getLineWidth() : number;
```

### Path fill/stroke commands

The <code>RenderingContext</code> can fill or stroke the path that is being defined by calling the Path construction functions, or an already pre-built <code>cc.math.Path</code> object.

``` javascript

        /**
         * Stroke (trace contour) of the current rendering context's state path.
         * The path is tracked internally in a <code>cc.math.Path</code> object.
         * The trace of the path contour is modified by:
         *   <li>current transformation matrix
         *   <li>line width
         *   <li>line join
         *   <li>line cap
         *   <li>line join miter limit
         */
        stroke();

        /**
         * Fill the current rendering context's state path.
         * The path is tracked internally in a <code>cc.math.Path</code> object.
         * The fill is performed by a basic tessellation process. 
         * Self intersecting path contours won't be appropriately displayed.
         * <b>This method may not be consistent between canvas and webgl renderers</b>
         */
        fill();

        /**
         * Fill a <code>cc.math.Path</code> object.
         */
        fillPath( path:cc.math.Path );

        /**
         * Stroke a <code>cc.math.Path</code> object.
         */
        strokePath( path:cc.math.Path );
```

## Stroke/Fill manipulation

``` javascript

        /**
         * Set draw operations tint color.
         * The tinting only makes sense in a WebGL renderer.
         */
        setTintColor( color:cc.math.Color );

        /**
         * Set the current transparency value.
         * @param alpha {number} value between 0 and 1. 0 is full transparent and 1 is full opaque.
         */
        setGlobalAlpha( alpha: number );

        /**
         * Get the global transparency value.
         */
        getGlobalAlpha( ) : number;

        /**
         * Set fill operations color.
         */
        setFillStyleColor( color:cc.math.Color );

        /**
         * Set fill operations color.
         */
        setFillStyleColorArray( colorArray:Float32Array );

        /**
         * Set fill operations <code>cc.render.Pattern</code>.
         */
        setFillStylePattern( pattern:cc.render.Pattern );

        /**
         * Set stroke operations color.
         */
        setStrokeStyleColor( color:Color );

        /**
         * Set stroke operations color.
         */
        setStrokeStyleColorArray( colorArray:Float32Array );

        /**
         * Set stroke operations <code>cc.render.Pattern</code>.
         */
        setStrokeStylePattern( pattern:cc.render.Pattern );

        /**
         * Set the appropriate fill style based on the parameter type.
         * This method is not the preferred way of setting a fill style. 
         * Instead refer to the specific methods.
         */
        setFillStyle( style:any );

        /**
         * Set the appropriate stroke style based on the parameter type.
         * This method is not the preferred way of setting a fill style. 
         * Instead refer to the specific methods.
         */
        setStrokeStyle( style:any );

       /**
         * Set current composite operation (blending mode).
         * @param o {cc.render.CompositeOperation}
         */
        setCompositeOperation( o:cc.render.CompositeOperation );

        /**
         * Get current composite operation (blending mode).
         * @return cc.render.CompositeOperation
         */
        getCompositeOperation() : cc.render.CompositeOperation;

```

## Mesh draw

For convenience, there's a general purpose mesh drawing method. For example, the Creature integration is just a single line of code which makes a drawMesh call.
This method only works in WebGL while Canvas will only show the mesh itself.
The mesh can be optionally tinted.

``` javascript

        /**
         * Draw a mesh defined by geometry, texture coordinates and indices.
         * This method is expected to be used only in webgl. 
         * Current canvas renderer implementation will draw the mesh itself and not the image.
         *
         * @param geometry {Float32Array} geometry vertices. <b>It expects 3 coords per vertex.</b>
         * @param uv {Float32Array} texture coordinates per vertex. 2 coords per vertex.
         * @param indices {Uint32Array} vertices indices.
         * @param color {number} a 32 bit encoded RGBA value. This will be a tint over the texture.
         * @param texture {cc.render.Texture2D} a texture.
         */
        drawMesh( geometry:Float32Array, uv:Float32Array, indices:Uint32Array, 
                  color:number, texture:Texture2D );

```

## General RenderingContext manipulation

``` javascript

        /**
         * Clear the current renderer surface.
         */
        clear();

        /**
         * Flush current renderer. 
         * This method only makes sense for WebGL, the canvas implementation is empty.
         * A call to this method must be done in a WebGL renderer to have content shown in the canvas.
         * If running inside the engine, this method is called automatically.
         */
        flush();

        /**
         * Save the current RenderingContext status. It clones all the internal state allowing to pop
         * to a previous state.
         */
        save();

        /**
         * Restore a previously saved RenderingContext status.
         */
        restore() : void;
```