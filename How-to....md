### Create an Audio Synth Granulate animated object (with synced animation)
* Add an animated object.
* Add a non-playing AudioSource object with the source AudioClip properly configured.
* Add an AudioSource object with a _NAAudioSynthGranulate_ script. Configure the _Input Audio Source_ parameter as the non playing AudioSource.
* Add a _NASyncAnimationWithAudio_ script on the animated object. Configure the _Audio Source_ parameter as the playing AudioSource.