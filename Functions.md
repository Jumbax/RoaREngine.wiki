The engine is based on static Actions and Func, which is why it is possible to recall them anywhere simply by doing RoarManager.MethodYouWant().
When referring to a Container, it is always referred to by string, that is the ContainerName.
The functions take the information from the configurations of the Containers.
**All the functions are in the RoarEngine namespace.**

- CallPlay (string containerName, Transform parent): Plays the container. If you want a 2D, non-spatialized sound, pass null as the parent, otherwise pass the object to which you want to attach the emitter. (If specified in the configuration a fade will also be applyed).
- CallPause (string containerName, Transform parent): Pauses the container. (If specified in the configuration a fade will also be applyed).
- CallResume (string containerName, Transform parent): Resumes the container. (If specified in the configuration a fade will be applyed).
- CallStop (string containerName, Transform parent): Stop the container. (If specified in the configuration a fade will be applyed).
- CallStopAll (): Call the Stop on all active emitters.
- CallPauseAll (): Call the Pause on all active emitters.
- CallResumeAll (): Call the Resume on all active emitters.
- CallAddContainer (RoaRContainerSO containerToAdd): Adds a Container to the ContainerBank in scene.
- CallRemoveContainer (RoaRContainerSO containerToRemove): Removes a Container from the ContainerBank in scene.
- CallGetContainer (string containerName): Returns the Container.
- CallGetContainers (): Returns a list of all Containers in the ContainerBank on scene.
- CallGetNumberContainers (): Returns the number of Containers present in the ContainerBank in scene.
- CallChangeSequenceMode (string containerName, AudioSequenceMode sequenceMode): Change the SequenceMode of a Container.
- CallGetAudioSource (string ContainerName): Returns the audioSource of a Container.
- CallGetNumberAudioSources (): Returns the number of active audioSources in the scene.
- CallAddEffect (string containerName, EffectType effectToAdd): Adds an effect to the Container.
- CallSetBankIndex (string containerName, int newIndex): Sets the new index from which to start at Play if the Container has set Choise as SequenceMode.
- CallFade (string containerName, float fadeTime, float finalVolume): Apply a fade.
- CallCrossFadeByParameter (string [] containersName, float param): Apply a crossfade between the containers passed. This type of crossfade, unlike CallFade, does not apply automatically, but follows the evolution of the parameter that is passed to it, so it is necessary to change that parameter at Runtime.
- CallCrossFadeByParameterWithParam (string [] containersName, float [] [] crossFadeInput, float param): It is the same as the previous method but instead of taking the parameters from the configuration, here you can pass them.
- CallSetParent (Transform parent): Sets the parent of an emitter.
- CallResetParent (): Resets the emitter's parent making it the child of the object containing the RoarManager script.
- CallAddMeasureEvent: Adds a custom function to be called in time. If you want to stop it, put the container.roarConfiguration.measureEvent to false or call the RemoveMeasureEvent.
- CallRemoveMeasureEvent: Removes the custom function from calls.
- CallAddTimedEvent: Adds a custom function called after n seconds. If you want to stop it, set the container.roarConfiguration.timedEvent to false or call the RemoveTimedEvent.
- CallRemoveTimedEvent: Removes the custom function from calls.
- CallAddPlayEvent: Adds a custom function called to Play. If you want to stop it, set the container.roarConfiguration.playEvent to false or call the RemovePlayEvent.
- CallRemovePlayEvent: Removes the custom function from calls.
- CallAddPauseEvent: Adds a custom function called to the Pause. If you want to stop it, put the container.roarConfiguration.pauseEvent to false or call the RemovePauseEvent.
- CallRemovePauseEvent: Removes the custom function from calls.
- CallAddResumeEvent: Adds a custom function called to the Resume. If you want to stop it, put the container.roarConfiguration.resumeEvent to false or call the RemoveResumeEvent.
- CallRemoveResumeEvent: Removes the custom function from calls.
- CallAddStopEvent: Adds a custom function called to the Stop. If you want to stop it, set the container.roarConfiguration.stopEvent to false or call the RemoveStopEvent.
- CallRemoveStopEvent: Removes the custom function from calls.
- CallAddFinishedEvent: Adds a custom function called at the end of the clip. If you want to stop it, set the container.roarConfiguration.finishedEvent to false or call the RemoveFinishedEvent.
- CallRemoveFinishedEvent: Removes the custom function from calls.
- CallGetAudioMixerParameter(string audioMixerName, string parameter): Return the audio mixer parameter.
- CallSetAudioMixerParameter(string audioMixerName, string parameter, float volume): Set the audio mixer’s parameter with the value you pass.
- CallChangeAudioMixerSnapshot(string audioMixerName, string snapshot, float time): Change snapshot of an audio mixer. The time value is the fade time.
- CallGetAudioMixer(string audioMixerName): Return the audio mixer.
- CallSetAudioMixerVolumeWithSlider(string audioMixerName, string volumeNameParameter, float volume):  You need to use this If you want to change the volume of a mixer with a slider. Because of the nature of db, if you just link a slider’s value to the mixer’s volume, you'd have a bad relation between them. This function applies an equation to resolve the issue.