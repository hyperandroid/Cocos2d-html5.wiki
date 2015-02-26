# cc.plugin.font.SpriteFont

Fonts are core feature every good game engine should have. Cocos2d-html5 V4 brings a specific object for this, a SpriteFont, which can be created using several different types of fonts.

A SpriteFont, either a System font, or coming from a .fnt file, will internally create an atlas image and extract the characters as SpriteFrame objects.

## System fonts

The SpriteFont object allows for creation of a system font representation on-the-fly. It works on both Canvas and WebGL renderer, with both y-axis origin positions.
The creation of a font is by calling the method:

``` javascript

var font= new cc.plugin.font.SpriteFont();
font.setAsSystemFont( fontDef: {cc.plugin.font.SystemFontInitializer} );

// The SystemFontInitializer is as follows:

interface SystemFontInitializer {

        /**
         * Font size. This will be the px size of the valid canvas string font representation.
         * @member cc.plugin.font.SystemFontInitializer#size
         * @type {number}
         */
        size: number;

        /**
         * Font name. This will be the font name of the valid canvas string font representation.
         * @member cc.plugin.font.SystemFontInitializer#fontface
         * @type {string}
         */
        fontface: string;

        /**
         * The font will have the following characters.
         * @member cc.plugin.font.SystemFontInitializer#characters
         * @type {string}
         */
        characters:string;

        /**
         * The font style. a combination of bold+italic
         * @member cc.plugin.font.SystemFontInitializer#style
         * @type {string=}
         */
        style?: string;

        /**
         * Whether the font will be filled. If not set defaults to false.
         * @member cc.plugin.font.SystemFontInitializer#fill
         * @type {boolean=}
         */
        fill?: boolean;

        /**
         * Whether the font will be stroked
         * @member cc.plugin.font.SystemFontInitializer#stroke
         * @type {boolean=}
         */
        stroke?: boolean;

        /**
         * If the font is stroked, this is the size of the stroke. If not set will default to 1.
         * @member cc.plugin.font.SystemFontInitializer#strokeSize
         * @type {number=}
         */
        strokeSize?:number;

        /**
         * If the font is filled, this is a valid canvas fillStyle. If not set defaults to "#000".
         * @member cc.plugin.font.SystemFontInitializer#fillStyle
         * @type {any=}
         */
        fillStyle?:any;

        /**
         * If the font is stroked, this is a valid canvas strokeStyle. If not set defaults to "#000".
         * @member cc.plugin.font.SystemFontInitializer#fillStyle
         * @type {any=}
         */
        strokeStyle?:any;

        /**
         * A padding between characters and font texture lines.
         * In canvas, there's no kerning information, and some 
         * characters may not honor the maxAscend value.
         * If after building the font a characters shows pixels 
         * from other surrounding characters, increment the
         * padding.
         * Each font will have its own needs.
         * @member cc.plugin.font.SystemFontInitializer#padding
         * @type {number=}
         */
        padding?:number;
    }
```

An example System font creation could be:

``` javascript
font.setAsSystemFont( {
                size: 50,
                fontface: "verdana",
                style : "",         // bold, italic
                fill: true,
                stroke: true,
                strokeSize: 3,
                fillStyle: "#f0f",
                strokeStyle: "#000",
                characters: "0123456789qwertyuiopasdfghjklñzxcvbnmQWERTYUIOPLKJÑHGFDSAZXCVBNM !",
                padding:5
            } );
```
This will create a font with the alphabet set in the 'characters' parameter, with a "50px verdada" font definition. Between chars in the resulting texture, a 5 pixel padding will be set.

You should pay special attention when creating fonts like this. if a big size if set with a large font alphabet, it is likely to break in a WebGL renderer.

There's an special helper to create the font and add it to the system `AssetManager` in a call of the form:

``` javascript
AssetManager.createSystemSpriteFont( "font2", {
    size: 50,
    fontface: "verdana",
    style : "",         // bold, italic
    fill: true,
    stroke: true,
    strokeSize: 3,
    fillStyle: "#f0f",
    strokeStyle: "#000",
    characters: "0123456789qwertyuiopasdfghjklñzxcvbnmQWERTYUIOPLKJÑHGFDSAZXCVBNM !",
    padding:5
} );
```

## .fnt files

The `SpriteFont` is able to parse fonts exported as `.fnt` files. For example **Glypth Designer** or **[http://www.glyphite.com](http://www.glyphite.com) export `.fnt` files. The file must be accompanied by a png file with a font bitmap.

The way to create such font types is as follows:

``` javascript

var spriteFont= new cc.plugin.font.SpriteFont();

// both functions are synonyms:
spriteFont.setAsFnt( spriteFrameId:string, fontDef:string ) :SpriteFont;
// or
spriteFont.setAsGlypthDesigner( spriteFrameId:string, fontDef:string ) :SpriteFont
```

The `.fnt` file is build form a spriteFrame name, so before calling this method a Texture2D or Atlas must have been added to the `AssetManager` and the contents of the `.fnt` file.
An initialization sequence could be (code from [atlas demo](http://hyperandroid.github.io/Cocos2d-html5/atlas.html) demo):

``` javascript

// load resources
function loadResources() {
    AssetManager.load(
            {
                prefix : "../res/",
                resources: [
                    // load an image: 'arial-14' and identify it as 'arial'
                    "arial-14.png@arial",   
                    // load a .fnt file: 'arial-14.fnt' and identify it as 'arialfnt'
                    "arial-14.fnt@arialfnt" 
                ]
            },
            function onEnd(resources) {
                initialize(resources);
            }
    );
}

function initialize( resources ) {

    // Add the 'arial-14.png' image as a Texture2D, and create a SpriteFrame for it.
    // Both the Texture and the SpriteFrame will be called 'arial'
    AssetManager.addImage( resources['arial'], 'arial' );

    var font= new cc.plugin.font.SpriteFont();
    font.setAsGlypthDesigner( 'arial', 'arialfnt' );
// or more compactly:
    AssetManager.createSpriteFontFromGlypthDesigner( 
        "arial14", "arial", resources['arialfnt'] 
    );
    
```

## Drawing text

