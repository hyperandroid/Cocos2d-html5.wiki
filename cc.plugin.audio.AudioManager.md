# cc.plugin.audio.AudioManager

Cocos2d-html5 audio system, currently only supports WebAudio API.
[You can see a demo of it here](http://hyperandroid.github.io/Cocos2d-html5/src/test/engine/audio.html).

The `AudioManager`is a simple mechanism to keep a fixed size [`AudioEffect`](cc.plugin.audio.AudioEffect) objects pool, which are the actual sound implementation. Each `AudioEffect` acts as an independent audio channel with convolution, volume, filtering, playback rate and whole playback capabilities.

The `AudioManager` differentiates between `AudioEffect` objects and music. There's just one channel for the music, and by default 16 audio channels. The differentiation between music and effects makes sense for memory efficiency purposes. While the `AudioEffect` is a OpenAL in-memory decoded AudioBuffer, the music is an HTMLAudio object and thus, is not decoded to memory, but streamed. 
The difference is vital. AudioEffects reside in memory, decoded, which may take large chunks of memory, and music is not. It is not uncommon to have a 5 minute background tune for the music which could very likely take 100Mb of main memory. Not a problem for desktop, but definitely not what you want for a mobile.
It is also encouraged to have lower quality audio files for mobile, but this is left as a warning for the developer, and not a constraint. The developer can nonetheless load music as an `AudioEffect`, and directly interact with it.

The AudioManager offers a global volume interface besides each Effect's volume control.

## Initialization

The AudioManager object can be initialized with an object of the form:

``` javascript
{
    numChannels : number
}
```

If not set, the system will be initialized with 16 `AudioEffect` objects, that is, up to 16 concurrent audio channels + 1 channel for music.


## Static helpers

The `AudioManager` offers some helper methods:

### cc.plugin.audio.AudioManager.canPlay( codec {string} )

The audio subsystem will initially query the running environment about playback capabilities on some common audio codecs, concretely for **mp3, ogg, wav, aac, m4a, mp4, web**. The method `canPlay( codec )` will return the result of the previously checked codec capabilities, so it is safe and well performant to call it repeatedly.

### cc.plugin.audio.AudioManager.isWebAudioEnabled() : boolean

Returns whether the audio is using WebAudio API. If not, the `AudioEffect` objects will be much more limited in capabilities.

### cc.plugin.audio.AudioManager.getContext() : AudioContext

If the system is WebAudio capable, this will get (always the same internal) AudioContext object. This is necessary should the developer wanted to access audio features not available in the `AudioManager` object.

## Functioning

The `AudioManager` object plays AudioBuffer objects. These objects, are created on-the-fly by a [ResourceLoaderAudio](cc.plugin.loader.Loader) object, and then should be added to the [AssetManager](cc.plugin.asset.AssetManager) to keep a cache of shared AudioBuffer objects.
The idea is that the `AudioManager` will manage `AudioEffect` objects, each of which references different or the same `AudioBuffer`. To play the same sounds several times at the same time, use the same AudioBuffer or audioBufferId for different `AudioEffect` objects.

The `AudioManager` can act in two different ways. 

### Managed mode

In this working mode, the `AudioManager` will act on its internal `AudioEffect` objects pool, and music channel. There's no control from a developer standpoint on a playing `AudioEffect` alone, but it can act on all the channels at the same time. This mode won't hand any internal `AudioEffect` object to the developer. The reason is to avoid strange conditions, like keeping references for a channel in more than one place or exhausting the sound pool.
It works in an standalone manner. Whenever the developer asks an effect to play, an `AudioEffect` from the pool is taken. If there's no one available means there are 16 (or the initialization number) sounds channels already playing (a real mess for sure), and the requested effect won't play. If one channel is available, the channel will play the selected buffer, and when it ends (or stopped by a call to `stopEffects`) it will be recycled as an available channel to play another AudioBuffer.

The methods in this mode are:

``` javascript

// id refers to an AudioBuffer id in the AssetManager. 
// if no volume is set, full volume will be selected.
// Whenever the audio channel ends playing will be again available for play on it.
playEffect( id {string|AudioBuffer}, volume {number=} )
pauseEffects();
resumeEffects();
stopEffects();

// music is not an AudioEffect, but an HTMLAudio.
setMusic( url {string}, autoplay {boolean=} );
playMusic();
setMusicVolume( v:number );
pauseMusic();
resumeMusic();
stopMusic();

```

### Free mode

In the free mode, the `AudioManager` is told to build `AudioEffect` objects whose control will be handed to the developer. It won't be a pooled object or anything alike, just an unmanaged-by-the-system `AudioEffect`. 

The methods on this mode are:

``` javascript
// the id corresponds to an AudioBuffer added to the AssetManager.
createAudio( id:string ) : AudioEffect
```