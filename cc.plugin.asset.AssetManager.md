# cc.plugin.asset.AssetManager

Unlike all the objects in the V4 implementation, the `AssetManager` is a static object shared across all other objects and statically accessible as: `cc.plugin.asset.AssetManager`. This decision is backed by the fact that Assets are very expensive to create and manage, and it is likely that different running engine instances will share images, sounds, etc.

The `AssetManager` is a general purpose cache object and offers several helper methods to avoid writing redundant code regarding the management of Asset objects. The idea is that [`Loader`](cc.plugin.loader.Loader) objects will load resources, and the `AssetManager` will turn them into meaningful objects for the engine.

The first thing to note about the `AssetManager` is that it is not a Singleton, it is just a collection of functions. The cache of objects contained is not accessible outside the `AssetManager`, the cache objects are kept in the closure.

Currently, cache for the following element types are available:

* Texture2D
* SpriteFrame
* Animation
* SpriteFont
* AudioBuffer

## Loading content

Though there's a [Loader](cc.plugin.load.Loader) object available for explicit resource loading, the `AssetManager` has a helper method for loading content. Each time the method is called, a new `Loader` object will be created. In opposition to V3 API where there's one `cc.loader` instance, in V4 there's freedom to use loaders at developer's best convenience.

The load method is a facade for a Loader object, and is the following:

``` javascript

load( data       {cc.plugin.loader.LoaderInitializer},
      onEnd      {cc.plugin.loader.LoaderFinishedCallback=},
      onProgress {cc.plugin.loader.LoaderProgressCallback=},
      onError    {cc.plugin.loader.LoaderErrorCallback=} ) {
```

See [cc.plugin.loader.Loader](Loader) for more info.

The load method, only loads the resources, does not any work on developers behalf.

## Adding assets

### Images

Image assets are turned into Texture2D objects. A texture is an Image decorator which stores more information for an Image like a default SpriteFrame. Therefore, adding an Image to the AssetManager does the following:

* Create a Texture2D object.
* Create a SpriteFrame object which represents the whole Texture2D.

the method signature is:

``` javascript
addImage( img {HTMLImageElement|HTMLCanvasElement}, id {string} ) : cc.render.Texture2D
```

The id is mandatory, and both, the Texture2D and the SpriteFrame will be stored in the cache with this supplied id.

### SpriteFrame

Since `SpriteFrame` objects are widely used at the core of the engine, there a few methods for managing them:

``` javascript
addSpriteFrame( frame {SpriteFrame} );
addSpriteFrames( frames {SpriteFrame[]} ) : SpriteFrame
getSpriteFrame( id {string} );
getSpriteFrames( ids {string[]} ) : SpriteFrame[]
```

The `getSpriteFrames` method may return a different array length that the ids parameter length.

### Texture2D

It is uncommon to add Texture2D object manually, but makes perfect sense for programmatically-built Textures for example. These are the methods for managing textures:

``` javascript
addTexture( texture {cc.render.Texture2D} )
getTexture( name {string} ) : cc.render.Texture2D
```

### Animation

Sprite Animations are common objects which deserve caching. The following methods will handle Animations:

``` javascript

// store an animation object with the given id.
addAnimation( animation {cc.node.sprite.Animation}, name {string} )

/**
 * Create and store an animation build of the frames identified by the frames array.
 * If there's a prefix set, the frames is assumed to be an array of number, 
 * to build the SpriteFrame names:
 *  prefix+frames[0], prefix+frames[1], ..., etc.
 * If no prefix, the frames array is assumed to be the sting identifiers
 * of the SpriteFrames composing the animation.
 */
addAnimationForFrames( animationId {string}, frames {Array<number>|string>}, prefix?:string ) : Animation

getAnimationById( animationId {string} ) : cc.node.sprite.Animation
```

### SpriteFont

SpriteFont objects are created with the helper methods described down this document.

``` javascript
getSpriteFont( fontName {string} ) : cc.plugin.font.SpriteFont
```

### AudioBuffer

For WebAudio API, audio files are decoded into AudioBuffer objects, which are quite important to cache.
The methods for AudioBuffer cache management are:

``` javascript
getAudioBuffer( id {string} )
addAudioBuffer( buffer {AudioBuffer}, id {string} )
```

## Helpers

There helper methods for very common operations based on Resources and or Assets.

``` javascript

// helper for adding an Atlas image from a JSON definition object. 
// For example, the output of the Texture Packer tool.
// All the resulting SpriteFrame objects are added to the cache.
addSpriteFramesFromFrameWithJSON( 
    spriteFrameId {string}, 
    json {object}, 
    prefix {string=} )

// helper to adding an Atlas content from a registered SpriteFrame. 
// Definition is in plist json format, after the `Loader` parsed the xml and turned it into json.
addSpriteFramesFromFrameWithPLIST( 
    spriteFrameId {string}, 
    plist {any} )

// add sprite frames from another SpriteFrame which is divided into rows and columns.
// All the resulting SpriteFrame objects are added to the cache.
addGridSpriteFramesFromFrame( 
    spriteFrameId {string}, 
    rows {number}, 
    cols {number} 
)
```

### SpriteFont helpers

``` javascript
// helper method to create a SpriteFont from a .fnt file and an SpriteFrame from the cache.
// the font will be registered in the SpriteFont cache.
createSpriteFontFromGlypthDesigner( 
    fontName {string}, 
    spriteFrameId {string}, 
    glypthDesignerInfo {string}
)

// helper to create and register a SpriteFont form a system font initializer.
createSystemSpriteFont( 
    fontName{string}, 
    systemFont {cc.plugin.font.SystemFontInitializer}
)

```