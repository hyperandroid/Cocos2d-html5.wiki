# cc.plugin.audio.AudioEffect

`AudioEffect` objects are standalone sound channels with full control of audio capabilities. See [Audio demo](http://hyperandroid.github.io/Cocos2d-html5/src/test/engine/audio.html) to see how it works.
AudioEffects ideally are WebAudio capable sounds channels, but there's a fallback to SimpleAudioEffect based on HTMLAudio tag in case it is not available.

When WebAudio is available, a sounds channel can:

