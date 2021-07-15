**Property**|**Type**|**Default**|**Description**
:-----:|:-----:|:-----:|:-----
type|Particle Name|N/A| The name of the particle. [Here's a list](https://minecraft.fandom.com/wiki/Particles)
count|Integer|1|How many particles spawn. There's some special things that happen when it's set to 0, see the table below
speed|Double|1| The speed of the particles
delta|Array of 3 Doubles|[0,0,0]|The size of the box the particles can spawn in
offset|Array of 3 Doubles|[0,0,0]|The position offset of where the particle is spawned
frequency|Integer|1|The amount of ticks between the playing of the particle effect
delay|Integer|0| The delay in ticks for starting the timer for the config option above. This allows you to do cool timings

### Exceptions to what the above arguments do (when count = 0)
***Note:** To help with the semantics, the table after this one includes extra properties to help with these exceptions*
- When count = 0 and when using `entity_effect` or `ambient_entity_effect` causes the `delta` and `speed` to act like RGBE values instead, ranging from 0.0 to 1.0. The three `delta` values give red, green, and blue components for the color and the `speed` provides an exponent that makes the colors brighter or dimmer.
- When count = 0 and when using `note`, `dx` acts as a color modifier, with `speed` acting as a multiplier. Starts at green with the hue moving backward as this increments.
- When count = 0 and when not using the above particle types, `delta` acts as motion values.

### These properties only work when `count` is 0
***Note:** If count isn't given and one of these are used, then count is defaulted to 0 instead of 1*
**Particle Type**|**Property**|**Type**|**Replaces**|**Description**
:-----:|:-----:|:-----:|:-----:|:-----
entity_effect or ambient_entity_effect|color|Hexadecimal String|delta|Since the `delta` is used as an rgb value, you can instead, provide a hexadecimal color
entity_effect or ambient_entity_effect|brightness|Double|speed|Since the `speed` is used as an brightness value, you can use `brightness` instead of `speed` for better readability.
note|colorModifier|Float|delta[0]|Since the x part of `delta` is used as a color modifier, you can use this property instead of having the full delta array. Starts at green with the hue moving backward as this increments.
note|colorMultiplier|Float|speed|Multiplies `colorModifier` / delta[0]
*any*|motion|Array of 3 Doubles|delta|Since `delta` acts as a motion when count is 0, you can use this instead of the `delta` property for semantics
