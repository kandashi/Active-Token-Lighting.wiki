The following is a list of the active effect keys that you can use to change a token's settings. The majority of these are the standard token properties which can be found in the [Foundry API documentation](https://foundryvtt.com/api/classes/foundry.documents.BaseToken.html#defineSchema).

| Token Attributes | Value | Description |
| ---- | ---- | ---- |
| ATL.alpha | 0.0:1.0| Token Opacity |
| ATL.elevation | # | Token Elevation |
| ATL.height | # | Token height, in grid squares, minimun .5 |
| ATL.width | # | Token width, in grid squares, minimun .5 |
| ATL.hidden | true/false | Hidden, removing this effect will not revert the hidden state of the token |
| ATL.rotation | 0:360 | Token rotation |

| Detection Modes | Value | Description |
| ---- | ---- | ---- |
| ATL.detectionModes.basicSight.range | # | Basic Sight |
| ATL.detectionModes.seeInvisibility.range | # | See Invisibility |
| ATL.detectionModes.senseInvisibility.range | # | Sense Invisibility |
| ATL.detectionModes.feelTremor.range | # | Feel Tremor |
| ATL.detectionModes.seeAll.range | # | See All |
| ATL.detectionModes.senseAll.range | # | Sense All |

| Token Light | Value | Description |
| ---- | ---- | ---- |
| ATL.light.alpha | 0.00:1.00 | Light Color Intensity |
| ATL.light.angle | 0:360 | Light Emission Angle |
| ATL.light.animation | {intensity: 1:10, reverse: true/false, speed: 1:10, type: "X"} | Light Animation settings, see below for Animation Types |
| ATL.light.attenuation | 0.00:1.00 | Light Attenuation |
| ATL.light.bright | # | Bright Light distance |
| ATL.light.color | #XXXXXX | Light Color |
| ATL.light.coloration | 0:10 | Light Coloration Technique, see below for different options |
| ATL.light.contrast | -1.00:1.00 | Light Contrast |
| ATL.light.dim | # | Dim Light distance |
| ATL.light.luminosity | -1.00:1.00 | Light Luminosity |
| ATL.light.saturation | -1.00:1.00 | Light Saturation |
| ATL.light.shadows | 0.00:1.00 | Light Shadows |
| ATL.light.darkness.max | 0:1 (Default 1)| Token Light Activation threshold, Scene Darkness level the light should turn off |
| ATL.light.darkness.min | 0:1 (Default 0) | Token Light Activation threshold, Scene Darkness level the light should turn on |

| Token Sight | Value | Description |
| ---- | ---- | ---- |
| ATL.sight.angle | 0:360 | Sight |
| ATL.sight.attenuation | 0.00:1.00 | Sight |
| ATL.sight.brightness | -1.00:1.00 | Sight |
| ATL.sight.color | #XXXXXX | Sight |
| ATL.sight.contrast | -1.00:1.00 | Sight |
| ATL.sight.enabled | true/false | Sight |
| ATL.sight.range | # | Sight |
| ATL.sight.saturation | -1.00:1.00 | Sight |
| ATL.sight.visionMode | see below | Sight |

| Token Texture | Value | Description |
| ---- | ---- | ---- |
| ATL.texture.rotation | 0:360 | Texture |
| ATL.texture.scaleX | 0.2:3.0 | Texture |
| ATL.texture.scaleY | 0.2:3.0 | Texture |
| ATL.texture.src | img/path.webp | Texture |
| ATL.texture.tint | #XXXXXX | Texture |

## ATL.light.animation {type: }

```
"flame"
"torch"
"pulse"
"chroma"
"wave"
"fog"
"sunburst"
"dome"
"emanation"
"hexa"
"ghost"
"energy"
"roiling"
"hole"
"vortex"
"witchwave"
"rainbowswirl"
"radialrainbow"
"fairy"
"grid"
"starlight"
"smokepatch"
```

## ATL.light.coloration codes

```
0 - Legacy Coloration
1 - Adaptive Luminance
2 - Internal Halo
3 - External Halo
4 - Color Burn
5 - Internal Color Burn
6 - External Color Burn
7 - Low Absorption
8 - High Absorption
9 - Invert Absorption
10 - Natural Light
```

## ATL.sight.visionMode

```
basic
darkvision
monochromatic
tremorsense
lightAmplification
```

## Module-Specific Settings

Some modules add token settings that you can change with ATE.

### Perfect Vision

(documented as of v4.1.19)

| Token Attributes | Value | Description |
| ---- | ---- | ---- |
| ATL.flags.perfect-vision.sight.range | # | Vision range (in light), a.k.a. sight limit of Perfect Vision |

### Vision/Detection Modes 5e

(documented as of v1.5.0)

| Detection Modes | Value | Description |
| ---- | ---- | ---- |
| ATL.detectionModes.blindsight.range | # | Blindsight |
| ATL.detectionModes.basicSight.range | # | Darkvision |
| ATL.detectionModes.detectEvilAndGood.range | # | Detect Evil and Good |
| ATL.detectionModes.detectMagic.range | # | Detect Magic |
| ATL.detectionModes.detectPoisonAndDisease.range | # | Detect Poison and Disease |
| ATL.detectionModes.detectThoughts.range | # | Detect Thoughts |
| ATL.detectionModes.devilsSight.range | # | Devil's Sight |
| ATL.detectionModes.echolocation.range | # | Echolocation |
| ATL.detectionModes.ghostlyGaze.range | # | Ghostly Gaze |
| ATL.detectionModes.hearing.range | # | Hearing |
| ATL.detectionModes.lightPerception.range | # | Light Perception |

#### ATL.sight.visionMode

```
blindsight
detectEvilAndGood
detectMagic
detectPoisonAndDisease
detectThoughts
devilsSight
echolocation
ghostlyGaze
truesight
```

### Token Auras

(documented as of v2.4)

| Token Attributes | Value | Description |
| ---- | ---- | ---- |
| ATL.flags.token-auras.aura1.permission | "all", "limited", "observer", "owner", "gm" | Show To |
| ATL.flags.token-auras.aura1.colour | hex color code (e.g. "#00FF00") | Colour |
| ATL.flags.token-auras.aura1.opacity | 0.0:1.0 | Opacity |
| ATL.flags.token-auras.aura1.distance | # | Distance (grid units) |
| ATL.flags.token-auras.aura1.square | true/false | Square |

Can add the second aura by changing `aura1` to `aura2` in the key.
