### Create an Audio Synth Granulate animated object (with synced animation)
* Add an animated object.
* Add a non-playing AudioSource object with the source AudioClip properly configured.
* Add an AudioSource object with a _NAAudioSynthGranulate_ script. Configure the _Input Audio Source_ parameter as the non playing AudioSource.
* Add a _NASyncAnimationWithAudio_ script on the animated object. Configure the _Audio Source_ parameter as the playing AudioSource.

### Create an Audio Synth Looper animated object (with synced animation) (SIMPLER)
* Add an animated object.
* Add a non-playing AudioSource object with an empty AudioClip. Add a _NAAudioSynthLooper_ script. Configure the _Audio Clip_ parameter as your source AudioClip.
* Add a _NASyncAnimationWithAudio_ script on your object root. Configure the _Audio Source_ parameter as the AudioSource.