# cc.plugin.audio.AudioEffect

`AudioEffect` objects are standalone sound channels with full control of audio capabilities. See [Audio demo](http://hyperandroid.github.io/Cocos2d-html5/src/test/engine/audio.html) to see how it works.
AudioEffects ideally are WebAudio capable sounds channels, but there's a fallback to SimpleAudioEffect based on HTMLAudio tag in case it is not available.

When WebAudio is available, a sounds channel can:

* full playback control: play, pause, resume, stop, loop, current position.
* full volume control: volume (chained to master volume), mute.
* filtering, convolution and playback rate. These are available for webAudio.
* sprite: an effect can play a region of a source buffer.

It is not expected a developer will interact with audio effect objects directly, but by calling `cc.plugin.audio.AudioManager`'s method: `createAudio( id {string} )`.

## Methods:

The `AudioEffect` object offers the following methods, where most values, like volume, rate, etc. are normalized values meaning 1 is the top value, and zero the minimum one:

``` javascript

loop( enable {boolean} );
isLoop() : boolean;

getVolume() : number;
setVolume( v {number} );

// set the audio effect as an audio sprite.
setSprite( enable {boolean}, start {number=}, duration {number=} );

// the delay means to scheduler the sounds in the given milliseconds.
play( delay {number=} );
isPlaying() : boolean;

setPlaybackRate( rate {number} );
setFilter( f {AudioFilterInitializer} );

// convolve the audio with another AudioBuffer content which is
// in the asset manager (string) or passed directly (AudioBuffer)
convolve( _buffer {string|AudioBuffer} );

getCurrentTime() : number;
setCurrentTime( time {number} );
getRemainingTime() : number;

stop();
pause();
resume();
mute();
unmute();

// if looping, duration will be Infinite.
getDuration();
```

it also offers the following lifecycle methods:

``` javascript
onEnd( c {AudioCallback} );
onRepeat( c {AudioCallback} );
onPause( c {AudioCallback} );
onResume( c {AudioCallback} );
onStop( c {AudioCallback} );
onStart( c {AudioCallback} );

// The callback signature is
function AudioCallback( effect {AudioEffect} );
```