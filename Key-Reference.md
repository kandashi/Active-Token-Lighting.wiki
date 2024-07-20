![Up to date with v12](https://img.shields.io/badge/FoundryVTT-v12-informational)

The following is a list of the active effect keys that you can use to change a token's settings. The majority of these are the standard token properties which can be found in the [Foundry API documentation](https://foundryvtt.com/api/classes/foundry.documents.BaseToken.html#defineSchema).

# Legend

When changing token properties with active effects, the Effect Values for each key can be a different type of value. Some take specific values that will be listed or the list of choices will reference a footnote. Others are more generic and will use the following:

* `[number]` - A number
* `[positive]` - A positive number
* `[min, max]` - A number within a range of a minimum and maximum value
* `[string]` - A string
* `[file]` - A file path, e.g. `icons/svg/mystery-man.svg`
* `[color]` - A color in the hex format, e.g. `#EE9B3A`
* `[boolean]` - A boolean value, either `true` or `false`

# Token Property Examples

These are arranged how they are displayed in the token configuration, covering the three tabs most relevant Active Effects: Appearance, Vision, and Light.

## Appearance

| Attribute Key          | Effect Value | Description      |
| ---------------------- | ------------ | ---------------- |
| `ATL.texture.src`      | `[file]`     | Image Path       |
| `ATL.width`            | `[positive]` | Width Dimension  |
| `ATL.height`           | `[positive]` | Height Dimension |
| `ATL.hexagonalShape`   | `[number]`   | Hexagonal Shape  |
| `ATL.texture.fit`      | `[number]`   | Image Fit Mode   |
| `ATL.texture.anchorX`  | `[number]`   | Anchor X         |
| `ATL.texture.anchorY`  | `[number]`   | Anchor Y         |
| `ATL.texture.scaleX`   | `[number]`   | Scale Ratio X    |
| `ATL.texture.scaleY`   | `[number]`   | Scale Ratio Y    |
| `ATL.texture.tint`     | `[color]`    | Tint Color       |
| `ATL.alpha`            | `[0, 1]`     | Token Opacity    |
| `ATL.texture.offsetX`  | `[number]`   | Offset X         |
| `ATL.texture.offsetY`  | `[number]`   | Offset Y         |
| `ATL.texture.rotation` | `[0, 360]`   | Texture Rotation |

> <details>
> <summary>Hexagonal Shapes</summary>
> 
> | Hexagonal Shape       | Value |
> | --------------------- | ----- |
> | Ellipse (Variant 1)   | `0`   |
> | Ellipse (Variant 2)   | `1`   |
> | Trapezoid (Variant 1) | `2`   |
> | Trapezoid (Variant 2) | `3`   |
> | Rectangle (Variant 1) | `4`   |
> | Rectangle (Variant 2) | `5`   |
> 
> Source: `CONST.TOKEN_HEXAGONAL_SHAPES`
> </details>

> <details>
> <summary>Image Fit Modes</summary>
> 
> | Image Fit Mode | Value     |
> | -------------- | --------- |
> | Fill           | `fill`    |
> | Contain        | `contain` |
> | Cover          | `cover`   |
> | Full Width     | `width`   |
> | Full Height    | `height`  |
> 
> Source: `CONST.TEXTURE_DATA_FIT_MODES`
> </details>

### Dynamic Token Ring

| Attribute Key                | Effect Value | Description              |
| ---------------------------- | ------------ | ------------------------ |
| `ATL.ring.enabled`           | `[boolean]`  | Ring Enabled             |
| `ATL.ring.colors.ring`       | `[color]`    | Ring Color               |
| `ATL.ring.colors.background` | `[color]`    | Background Color         |
| `ATL.ring.subject.texture`   | `[file]`     | Subject Texture          |
| `ATL.ring.subject.scale`     | `[0.5, 3]`   | Subject Scale Correction |
| `ATL.ring.effects`           | `[number]`   | Ring Effects             |

> <details>
> <summary>Ring Effects</summary>
> 
> | Ring Effect     | Value |
> | --------------- | ----- |
> | Ring Pulse      | `2`   |
> | Ring Gradient   | `4`   |
> | Background Wave | `8`   |
> | Spectral Pulse  | `16`  |
> 
> Source: `CONFIG.Token.ring.ringClass.effects`
> </details>

> [!IMPORTANT]
> Ring Effects is a special number field since it's treated like a bitmask. Use the `Add` Change Mode to change this value, to add or remove Ring Effects.

## Token Vision

### Basic Configuration

| Attribute Key          | Effect Value   | Description    |
| ---------------------- | -------------- | -------------- |
| `ATL.sight.enabled`    | `[boolean]`    | Vision Enabled |
| `ATL.sight.range`      | `[0, Infinity]`| Vision Range   |
| `ATL.sight.angle`      | `[0, 360]`     | Vision Angle   |
| `ATL.sight.visionMode` | `[string]`     | Vision Mode    |

> <details>
> <summary>Vision Modes</summary>
> 
> | Vision Mode         | Value                |
> | ------------------- | -------------------- |
> | Basic Vision        | `basic`              |
> | Darkvision          | `darkvision`         |
> | Monochromatic       | `monochromatic`      |
> | Tremorsense         | `tremorsense`        |
> | Light Amplification | `lightAmplification` |
> 
> Source: `CONFIG.Canvas.visionModes`
> </details>

### Detection Modes

Detection modes are saved in the token as an array of objects. Normally, active effects have trouble with arrays so ATE has a special syntax for detection modes.

| Attribute Key                       | Effect Value    | Description |
| ----------------------------------- | --------------- | ----------- |
| `ATL.detectionModes.[mode].range`   | `[0, Infinity]` | Range       |
| `ATL.detectionModes.[mode].enabled` | `[boolean]`     | Enabled     |

> <details>
> <summary>Detection Modes</summary>
> 
> | Detection Mode     | Value               |
> | ------------------ | ------------------- |
> | Light Perception   | `lightPerception`   |
> | Darkvision         | `basicSight`        |
> | See Invisibility   | `seeInvisibility`   |
> | Sense Invisibility | `senseInvisibility` |
> | Feel Tremor        | `feelTremor`        |
> | See All            | `seeAll`            |
> | Sense All          | `senseAll`          |
> 
> Source: `CONFIG.Canvas.detectionModes`
> </details>

### Advanced Options

| Attribute Key           | Effect Value | Description       |
| ----------------------- | ------------ | ----------------- |
| `ATL.sight.color`       | `[color]`    | Vision Color      |
| `ATL.sight.attenuation` | `[0, 1]`     | Attenuation       |
| `ATL.sight.brightness`  | `[-1, 1]`    | Vision Brightness |
| `ATL.sight.saturation`  | `[-1, 1]`    | Saturation        |
| `ATL.sight.contrast`    | `[-1, 1]`    | Contrast          |

## Token Light

### Basic Configuration

| Attribute Key          | Effect Value    | Description         |
| ---------------------- | --------------- | ------------------- |
| `ATL.light.negative`   | `[boolean]`     | Is Darkness Source  |
| `ATL.light.dim`        | `[0, Infinity]` | Dim Light Radius    |
| `ATL.light.bright`     | `[0, Infinity]` | Bright Light Radius |
| `ATL.light.angle`      | `[0, 360]`      | Emission Angle      |
| `ATL.light.color`      | `[color]`       | Light Color         |
| `ATL.light.alpha`      | `[0, 1]`        | Color Intensity     |

### Light Animation

| Attribute Key                   | Effect Value | Description          |
| ------------------------------- | ------------ | -------------------- |
| `ATL.light.animation.type`      | `[string]`   | Light Animation Type |
| `ATL.light.animation.speed`     | `[0, 10]`    | Animation Speed      |
| `ATL.light.animation.reverse`   | `[boolean]`  | Reverse Direction    |
| `ATL.light.animation.intensity` | `[1, 10]`    | Animation Intensity  |

> <details>
> <summary>Light Animation Types</summary>
>
> | Light Animation Type | Value           |
> | -------------------- | --------------- |
> | Bewitching Wave      | `witchwave`     |
> | Chroma               | `chroma`        |
> | Energy Field         | `energy`        |
> | Fairy Light          | `fairy`         |
> | Flickering Light     | `torch`         |
> | Force Grid           | `grid`          |
> | Ghostly Light        | `ghost`         |
> | Hexa Dome            | `hexa`          |
> | Light Dome           | `dome`          |
> | Mysterious Emanation | `emanation`     |
> | Pulse                | `pulse`         |
> | Pulsing Wave         | `wave`          |
> | Radial Rainbow       | `radialrainbow` |
> | Revolving Light      | `revolving`     |
> | Siren Light          | `siren`         |
> | Smoke Patch          | `smokepatch`    |
> | Star Light           | `starlight`     |
> | Sunburst             | `sunburst`      |
> | Swirling Fog         | `fog`           |
> | Swirling Rainbow     | `rainbowswirl`  |
> | Torch                | `flame`         |
> | Vortex               | `vortex`        |
>
> Source: `CONFIG.Canvas.lightAnimations`
> </details>

### Advanced Options
| Attribute Key           | Effect Value | Description          |
| ----------------------- | ------------ | -------------------- |
| `ATL.light.coloration`  | `[number]`   | Coloration Technique |
| `ATL.light.luminosity`  | `[0, 1]`     | Luminosity           |
| `ATL.light.attenuation` | `[0, 1]`     | Attenuation          |
| `ATL.light.saturation`  | `[-1, 1]`    | Saturation           |
| `ATL.light.contrast`    | `[-1, 1]`    | Contrast             |
| `ATL.light.shadows`     | `[0, 1]`     | Shadows              |

> <details>
> <summary>Coloration Techniques</summary>
>
> | Coloration Technique | Value |
> | -------------------- | ----- |
> | Legacy Coloration    | `0`   |
> | Adaptive Luminance   | `1`   |
> | Internal Halo        | `2`   |
> | External Halo        | `3`   |
> | Color Burn           | `4`   |
> | Internal Color Burn  | `5`   |
> | External Color Burn  | `6`   |
> | Low Absorption       | `7`   |
> | High Absorption      | `8`   |
> | Invert Absorption    | `9`   |
> | Natural Light        | `10`  |
>
> Source: `AdaptiveLightingShader.SHADER_TECHNIQUES`
> </details>

# Module-Specific Settings

Some modules add token settings that you can change with ATE.

## Perfect Vision

(documented as of v4.1.19)

| Token Attributes | Value | Description |
| ---- | ---- | ---- |
| ATL.flags.perfect-vision.sight.range | # | Vision range (in light), a.k.a. sight limit of Perfect Vision |

## Vision/Detection Modes 5e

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

### ATL.sight.visionMode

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

## Token Auras

(documented as of v2.4)

| Token Attributes | Value | Description |
| ---- | ---- | ---- |
| ATL.flags.token-auras.aura1.permission | "all", "limited", "observer", "owner", "gm" | Show To |
| ATL.flags.token-auras.aura1.colour | hex color code (e.g. "#00FF00") | Colour |
| ATL.flags.token-auras.aura1.opacity | 0.0:1.0 | Opacity |
| ATL.flags.token-auras.aura1.distance | # | Distance (grid units) |
| ATL.flags.token-auras.aura1.square | true/false | Square |

Can add the second aura by changing `aura1` to `aura2` in the key.
