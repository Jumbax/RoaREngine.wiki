![RoarEngineConfiguration](https://user-images.githubusercontent.com/70896924/191486530-7e0f14a7-5b83-4f99-9ff6-ad5fb28d6387.png)

In this section it is possible to define all the characteristics that you want the audio files should have.

- AudioMixerGroup: The Mixer you want to assign to the Container. In order to call mixer’s functions put the mixers you create on this field. As for the creation of Mixer, Bus and Parameters, I refer to Unity documentation. https://docs.unity3d.com/Manual/AudioMixer.htmlenzie(https://docs.unity3d.com/Manual/AudioMixer.html
- Priority: The priority the files have when Unity has to decide which ones to play or not due to overcrowding, for this I refer to Unity documentation as well. https://docs.unity3d.com/ScriptReference/AudioSource-priority.htmlreste(https://docs.unity3d.com/ScriptReference/AudioSource-priority.html
- Start Time: If 0 the song will start from the beginning, otherwise the song will start from the timing indicated in the field.
- Exclusive: Every time an audio is reproduced, if already present, it will be stopped in favor of the last one played.
- Random Start Time: If selected the song will start from a random point.
- Loop: It is essential to understand that Loop field refers to an audio file and not to several files of a single Bank. If a Bank contains multiple audio files and the Configuration has Loop on True you will always hear the same file in loop. If you want the loop effect but with several files from the same bank, set this field to False and instead select OnGoing.
- Mute: Quite self-explanatory, a Configuration with Mute will ensure that the Container will not produce any audio but will continue to respond to all the functions that will be called.
- Volume: volume Configuration.
- FadeInVolume: It is the final volume of the file if the PlayFadeTime or ResumeFadeTime is greater than 0 following an initial FadeIn or a FadeIn of a Resume.
- PlayFadeInTime: Entering a value greater than 0 in this field automatically prompt you to apply a FadeIn when Play is called on. This value indicates Fade duration time.
- PauseFadeOutTime: Entering a value greater than 0 in this field automatically prompt you to apply a FadeOut when Pause is called on. This value indicates the duration time of the Fade.
- ResumeFadeTime: Entering a value greater than 0 in this field automatically prompt you to apply a FadeIn when Resume is called on. This value indicates the duration time of the Fade.
- StopFadeOutTime: Entering a value greater than 0 in this field automatically prompt you to apply a FadeOut when Stop is called on. This value indicates the duration time of the Fade.
- Delay: A Delay will be applyed every time Play is called on this Container.
- Random Min Volume: If a value other than 0 is entered in this field or in Random Max Volume, the file played will have a random volume between Random Min Volume and Random Max Volume.
- Random Max Volume: If a value other than 0 is entered in this field or in Random Min Volume, the file played will have a random volume between Random Min Volume and Random Max Volume.
- Pitch: Change the pitch of the audio files.
- Random Min Pitch: If a value other than 0 is entered in this field or in Random Max Pitch, the file played will have a random pitch between Random Min Pitch and Random Max Pitch.
- Random Max Pitch: If you enter a value other than 0 in this field or in Random Min Pitch, the file played will have a random pitch between Random Min Pitch and Random Max Pitch.
- Pan Stereo: A value from -1 to 1 indicates how the sound is panned. 
-1 = Left ——-1 = Right
- Reverb Zone Mix: Sets the amount of the output signal that is routed to the reverb zones. The amount is linear in the range 0 - 1.
- Bypass Effects: If True the Container will ignore the effects assigned to it.
- Bypass Listener Effects: If True the Container will ignore the effects assigned to the listener.
- Bypass Reverb Zones: If True the Container will ignore the Reverb Zones.
- Ignore Listener Volume: If True the Container will ignore the volume of the Listener.
- Ignore Listener Pause: If True the Container will ignore the Pause of the Listener.
- 3D: Except for the setting of Min Random XYZ and Max Random XYZ which if different from 0 will cause the spawned emitter to spawn in a random position included in that range. For all the other 3D settings I recommend watching Unity documentation.
- OnGoing: The OnGoing setting is used if you want to simulate a loop of multiple audio tracks continuously or with a random pause time between one and the other.
- Measure Event: By entering the information of the music you are referring to, you can call a personal function to the beat of the music. EveryNBar refers to how many "bars" you want to call the function in question.
- Timed Event: An event that call up a personal function. The Repeat Timed Event is used to decide if you want to call it once or several times. The TimedEvent Time takes the seconds the audio file must arrive to call the function in question.
- Control Events: This series of events call a personal function at certain times in the audio file.
NOTE: If you have a Bank with Loop at True the Finished Event will be called only the FIRST time the audio file is completed. If you want to call FinishedEvent every time this file ends, you need to simulate the Loop by putting the Loop field to false and OnGoing to True with MinRandom and MaxRandom at 0.
- Cross Fade: By calling the CrossFade function it is possible to make CrossFades with the time values already prepared. Each field of the Cross Fade expects the value of a parameter from which this Container will start to operate a FadeIn, will end it, when a FadeOut will start and will end it.
- Add Effect: If you select any of these effects, the components that take care of the effects will be automatically added when the Container is played.

Any setting can be changed at RunTime during Play.
To learn more about some of the configurations discussed, I refer to the Unity documentation: https://docs.unity3d.com/Manual/class-AudioSource.htmlenzie(https://docs.unity3d.com/Manual/class-AudioSource.html