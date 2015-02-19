# cc.node.sprite.SpriteFrame

SpriteFrame objects are the core for drawing images, fonts, and basically everything that draws a image ( or a region of an image) on the screen.
These objects know how to draw themselves, just by calling:
``` javascript
        draw( ctx : RenderingContext, w:number, h:number ) : void {
            ctx.drawTexture(
                this._texture,
                this._rect.x, this._rect.y, this._rect.w, this._rect.h,
                0,0 ,w, h );
        }
```

_yup, that's webGL code too_

## Transformation
`SpriteFrame` objects can be **rotated** and/or **offsetted**. 

A rotated sprite frame rotates the frame image region 90 degrees clockwise if the rendering origin is at the bottom and 90deg counterclockwise otherwise.
The offset will be calculated from the center of the frame, and is the number of pixels the frame should be translated to match the original position. This is due to the fact that some tools crop empty image space and image animations need equal sized images on average.

_Implementation node: To keep rendering to top performance, in V4 rotated sprite frames don't create new images (which would break the rendering batch). Instead have a custom transformation matrix to add on top of the node transformation._

## Identification
Every SpriteFrame object has a name defined by a string.
It is very important to keep different names for different `SpriteFrame` objects, specially when adding them to the AssetManager object.

## Construction
`SpriteFrame` objects can create sub-SpriteFrame objects, that is, define a region inside a given SpriteFrame object. The implementation offers many different utilities to create independent sprite frames out of images.

### Manual SpriteFrame creation.
The method `createSubSpriteFrame( x:number, y:number, w:number, h:number, name:string, [optional] centerOffsetX:number, [optional] centerOffsetY:number ) => SpriteFrame` will create a SpriteFrame from inside the area of another SpriteFrame. Bounds of the newly create frame will be clipped against the original one, so no sprite frames can be created with content outside the original frame area.

### Grids
A very basic utility of SpriteFrame objects is the ability to divide a given Sprite frame into a set of grid and rows sub sprite image objects. The method:

`createSubSpriteFrames( rows:number, columns:number ) => SpriteFrame[]`

will create an array of rows*columns SpriteFrame objects. The returned SpriteFrame collection will name the created frames as the original frame as: name+(j+i*columns). For example:

``` javascript

var sf= /* a SpriteFrame object */;
sf._name= "sf";

var elements= sf.createSubSpriteFrames(2,3);

// elements[0]._name === 'sf0'
// elements[1]._name === 'sf1'
// elements[2]._name === 'sf2'
// elements[3]._name === 'sf3'
...

```

### Atlas images
The SpriteFrame implementation is able to parse the output from the tool TexturePacker, with output exported as JSON or Cocos2D.

A call to `createSpriteFramesFromJSON( map:any, [optional] frames:Array<SpriteFrame> ) => Array<SpriteFrame>` will parse the tool JSON output and return an array of SpriteFrames corresponding to the 'map' parameter definition.
The frames parameter is optional, and will just be an array to store the result instead of creating a new one if it is not set.

A call to `createSpriteFramesFromPLIST( obj:Array<object> ) : Array<SpriteFrame>` will parse the output of the tool exported as Cocos2D. The resulting .plist object can be fed to this function to get the corresponding array of SpriteFrame objects.

Both methods are equivalent based on the input file.
For efficiency purposes this tool can pack sprites rotated and with cropped empty space. These methods will take of this transparently and show the Sprite objects always with the correct sprite orientation and position.

## Notes
An SpriteFrame object can be nested inside an arbitrary number of SpriteFrame objects. This means the developer can create as much nested SpriteFrames as needed. The system will take care of offsetting the frames inside frames.
A common use case for this is a SpriteFont, packed in an atlas Image. You have an Image, a (i.e) JSON file with the atlas definition, and a font (i.e. glyphite.com output) corresponding to one of the sprite frames of the atlas.
There examples of both of these possibilities in the demos: atlas*.html.