# Sprite

Sprite nodes are an extension to `cc.node.Node` objects. Instead of drawing a solid-color rectangle, an Sprite relies on a [`cc.node.sprite.SpriteFrame`](cc.node.sprite.SpriteFrame) object to draw an Image. The sprite frame is a rectangular image area.

## SpriteBatchNode vs Sprite
A big difference with V3 is that V4 Sprite object does **batching** on-the-fly. There's no difference between Sprite or a batch node (`cc.SpriteBatchNode`, or in V4 `cc.node.SpriteBatchNode`). See [Renderer](Renderer) for more info about this. Batching is a rendering performance hint where draw calls are buffered into a single batch.
The sprite object, is a composition of a `cc.node.Node`, a `cc.node.sprite.SpriteFrame` and some image flipping modifiers. 

## Set SpriteFrame
Though a `SpriteFrame` can be set with a direct call to `setSpriteFrame( spriteFrame )`, the preferred way of doing this is by running an Action on the Sprite of type `cc.action.AnimateAction`.

### Sprite size
By default, a Sprite will be resized whenever a `SpriteFrame` object is assigned. The Sprite size will match the SpriteFrame size. You can prevent this behavior by calling `resizeOnSpriteFrameSet( bool )`. For example, the implementation of `cc.node.SpriteBatchNode` differs from that of the `cc.node.Sprite` only in this: _by default does not resize its size and is kept as zero size_.

## Visual appearance
A Sprite can only modify the SpriteFrame contents by flipping its final visual appearance. The following methods and properties manage this:

* `setFlippedX( bool )`
* `setFlippedY( bool )`
* `flippedX`
* `flippedY`

## Upgrade V3 to V4 guide
Though 100% backwards compatible, the V4 Sprite object deprecates the parameter based constructor in favor of a single parameter constructor. This is general across the whole implementation for serialization purposes. 

The expected constructor function call would thus be:

``` javascript
// initialize with a texture 2D. 
// The spriteFrame will be created on-the-fly to match the whole image.
new cc.node.Sprite( { texture:Texture2D } );

// initialize with a SpriteFrame object
new cc.node.Sprite( { frame:SpriteFrame } );

// initialize with a string (serializable version). 
// The name must reference an already existing SpriteFrame object stored in the AssetManager.
new cc.node.Sprite( { frameName:string } );
```
