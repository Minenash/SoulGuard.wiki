**Note:** `sound` is the only required property
**Property**|**Type**|**Default**|**Description**
:-----:|:-----:|:-----:|:-----
sound|Identifier|N/A| The sound you want played. Like `entity.ghast.scream`. If you're playing a sound from somewhere that's not minecraft, like a mod or a resource pack, you must include the namespace, like `modid:some_sound`. You can see a list of vanilla sound events [here](https://minecraft.fandom.com/wiki/Sounds.json#Sound_events)
volume|Float|1.0|How loud the sound is. If it's less than 1, than the volume decreases. If it's greater than one, then the range of the sound is 16*volume with the sound getting quieter the further you are from it
pitch|Float (0.5-2.0)|1.0|The pitch of the sound, 1 being the normal pitch. 0.5 is an octave down, and 2.0 is an octave up. This also affects the length of the sound, the higher the pitch, the shorter the sound, and vice versa
offset|Array of 3 Doubles|[0,0,0]|The position offset of where the sound is played
frequency|Integer|1|The amount of ticks between the playing of the sound
delay|Integer|0| The delay in ticks in starting the timer for the config option above. This allows you to do cool timings