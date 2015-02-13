This is a list of the changes we have done to upgrade Moon Warriors game code base from V3 to V4.
Though all the core components are fully backwards compatible, due to the new API philosophy there are some changes that must be made to the source code:

### Game Initialization

Current V4 codebase, is as transparent to work with as possible. In this sense, it avoids enforcing globally available objects and singletons like cc.game, cc.director, cc.loaderScene, etc.

Old initialization code looked like:

```javascript
cc.game.onStart = function(){
    cc.view.adjustViewPort(true);
    cc.view.setDesignResolutionSize(480,720,cc.ResolutionPolicy.SHOW_ALL);
    cc.view.resizeWithBrowserSize(true);
    cc.director.setProjection(cc.Director.PROJECTION_2D);

    if (cc.sys.isNative) {
        var searchPaths = jsb.fileUtils.getSearchPaths();
        searchPaths.push('script');
        if (cc.sys.os == cc.sys.OS_IOS || cc.sys.os == cc.sys.OS_OSX) {
            searchPaths.push("res");
            searchPaths.push("src");
        }
        jsb.fileUtils.setSearchPaths(searchPaths);
    }
    //load resources
    cc.LoaderScene.preload(g_mainmenu, function () {
        cc.director.runScene(SysMenu.scene());
    }, this);
};

cc.game.run();
```

New initialization code, looks like:

```javascript

// This V4, expects to execute after the DOM is created. This avoids the ugly timeout loop checking for 
// document.body availability.
window.addEventListener("DOMContentLoaded", function() {

    // all these 4 settings are optional:

      // current codebase allows to set actions and scheduler to work in seconds (default) or millis.
      cc.action.setTimeReferenceInSeconds();
      // you can also decide whether the y-axis grows up or downwards. Default is bottom, but could be up.
      cc.render.RENDER_ORIGIN="bottom";
      // for a more advanced node control, nodes have 2 anchor points: position and transformation.
      // default value is 0.5,0.5 for both anchors.
      cc.node.DEFAULT_ANCHOR_POSITION=        new cc.math.Vector(0.5,0.5);
      cc.node.DEFAULT_ANCHOR_TRANSFORMATION=  new cc.math.Vector(0.5,0.5);

    new cc.game.Game().
        setDesignResolutionSize({
            width: 480,
            height: 720,
            scaleStrategy: "scale_aspect", // make the canvas scale               (optional)
            canvasPosition: "center",      // and reposition to the center pos    (optional)
            canvasElement: "gameCanvas"    // use this dom node as render surface (optional)
        }).
        load(
            g_mainmenu,                    // load this list of resources
            function onEnd(game) {
                cc.director.runScene( SysMenu.scene() );
            });
}, false);
```

### Loader

V4, does not impose one single Loader and unique cache objects.
Now there's a plugin loader, which acts based on resources extension files, and turns them into Assets.

SysMenu.onNewGame code has been changed from
``` javascript
        cc.LoaderScene.preload(g_maingame, function () {
            if ( MW.SOUND ) {
                cc.audioEngine.stopMusic();
                cc.audioEngine.stopAllEffects();
            }
            var scene = new cc.Scene();
            scene.addChild(new GameLayer());
            scene.addChild(new GameControlMenu());
	        cc.director.runScene(new cc.TransitionFade(1.2, scene));
        }, this);
```

to something almost equal

``` javascript
        new cc.plugin.loader.Loader().
            addResources(g_maingame).
            startLoading( function onEnd( resources ) {

                // Until we find a better backwards compatibility mechanism for asset loading, we must
                // use this code.
                if ( cc.__BACKWARDS_COMPATIBILITY__ ) {
                    cc.plugin.asset.AssetManager.mergeResources( resources );
                }

                var scene = new cc.Scene();
                scene.addChild(new GameLayer());
                scene.addChild(new GameControlMenu());
    	        cc.director.runScene(new cc.TransitionFade(1.2, scene));
            });
```

### Input

The input system has been changed in favor of a more Javascript-y API:

```javascript

        // input on a given node happens on its local space. Make sure this node is full screen
        this.setContentSize( winSize.width, winSize.height).setAnchorPoint(0,0);

        // events can be enabled/disabled on a node at will
        this.enableEvents(true);

        // well, you get it :)
        this.addEventListener( "mousedrag", function(event) {
            event.getCurrentTarget().processEvent(event);
        });

        // touchdrag, yup. CocosJS will give more info to drag events. touchmove and touchdrag, touchover, etc.
        this.addEventListener( "touchdrag", function(event) {
            event.getCurrentTarget().processEvent(event);
        });

        // keyboard management is super straightforward. Among other things, you can build a cursor. 
        // up will be keys w or up, but could easily be 'shift+control+b' or 'a b c'. Yes, keys are 
        // defined by name.
        cc.director.getInputManager().registerCursor({
                up:     "w up",
                down:   "s down",
                left:   "a left",
                right:  "d right"
            },
            function( keyName, isDown, keyCode ) {
                MW.KEYS[keyCode]= isDown;
            }
        );
```

## These two items are optional but worth noting.

### LabelTTF

Even though **you can still use the V3 LabelTTF constructor**, the parameters have been slightly changed for performance reasons. It its V3 implementation, a LabelTTF constructor is of the form:

``` javascript
function (label, fontName, fontSize, dimensions, hAlignment, vAlignment) {...}
```

V4 API, enforces single parameter constructors were possible. Using an initializer object like:

``` javascript
function( initializerObject )
```

has several different advantages like:
* serialization
* management of optional parameters
* etc.

Any parameter not available in the constructor, will force LabelTTF content rebuild. If it is a WebGL texture, the previous texture must be freed, create a new image, render the label, and create the texture from there. Clearly, not an easy operation which can impact performance.

The preferred LabelTTF constructor call would then be like in the following example, (though the V3 call style still works):

``` javascript
// V3
var label= new cc.LabelTTF("0", "Arial", 20);

// V4
var label= new cc.LabelTTF( {
  text:"0", 
  font:"Arial",
  size:20, 
  fillColor:"#f00"    // can't pass in constructor. Avoid building two labels.
});
```

_The only LabelTTF code changed is in Moon Warriors GameOver.js file, where a label must have a custom color, and there's no option to pass label color as constructor parameter._

### MenuItemFont

Even though **you can still use the V3 LabelTTF constructor**, a MenuItemFont object has even more construction restrictions than a LabelTTF. Its constructor is of the form:

``` javascript
// value is expected to be a string.
function (value, callback, target) 
```

which allows only to define the label text. In order to change label attributes like font or size, either use MenuItemFont methods, which will rebuild the label for each call (bad idea), or make use of some static-like methods which will pre-set MenuItemFont's label object properties beforehand. Worst of all is that there's no modifier for each-and-all of the LabelTTF initializer properties.
Both ideas are bad. So, we have modified MenuItemFont constructor to be like:

``` javascript
// initializerObject is the same LabelTTF initializer object so you can pre-set all .
function( initializerObject, callback, target )
```