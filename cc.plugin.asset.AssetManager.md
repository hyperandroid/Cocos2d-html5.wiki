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

