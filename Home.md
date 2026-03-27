# Welcome to the Skyboxify wiki!

On this page, you will find a comprehensive guide for creating a custom sky for your resource pack.

Throughout the document you will find examples, and the bottom of the page, you will find examples for complete configuration files, and a template resource pack.

In the configuration files, there are 12 types of parameters you can use to adjust the behavior of your sky.

Each configuration file is one "layer" of the sky. These "properties" files are named sequentially, such as sky1.properties, sky2.properties, etc.., where sky1.properties is rendered first, and each subsequent layer is rendered on top of the previous one.

To begin writing your properties file, create a text file, and save it with a .properties extention.

## 0. Dimensions
Before starting, it is important to know that dimensions are controlled by which folder the properties files are placed inside.
Vanilla dimensions:
* The Overworld: 'world0'
* The Nether: 'world-1'
* The End: 'world1'

## 1. Source
Defines the source texture used for rendering the sky. This object is required.

`source=minecraft:optifine/sky/world0/sky1.png`

Example for a sky texture:

<img width="300" height="200" alt="square-textured_template" src="https://github.com/user-attachments/assets/fc283d39-a028-4ff7-9f36-49518b601155" />

## 2. Blend
Defines how the texture should blend with the previous sky layer, the first layer always being the vanilla sky. This object is optional.
Default blend mode is `add`.
Supported blend modes are: `alpha`, `screen`, `dodge`, `add`, `multiply`, `burn`, `overlay`, `subtract` and `replace`.

`blend=alpha`

# 3. Fade
Defines when the sky should be rendered throughout the day. These objects are optional.
This object uses the hh:mm format to define the in-game time.

`startFadeIn`: Defines when the sky should start fading in. At this exact specified time, the opacity of the sky will be 0%.\
`endFadeIn`: Defines when the sky should end fading in. At this exact specified time, the opacity of the sky will be 100%.\
`startFadeOut`: Defines when the sky should start fading out. At this exact specified time, the opacity of the sky will be 100%. This object is extra optional, and when not specified, the sky will start fading out immediately after the `endFadeIn` time.\
`endFadeOut`: Defines when the sky should end fading out. At this exact specified time, the opacity of the sky will be 0%.

```
startFadeIn=19:18
endFadeIn=20:18
startFadeOut=3:42
endFadeOut=4:42
```
conversion table:
| Time in Ticks | Clock Time |
|---------------|------------|
| 0 | 6 AM |
| 6000 | 12 AM |
| 12000 | 6 PM |
| 18000 | 12 PM |

## 5. Axis
Specifies a list of three floating-point literals to represent the axis of rotation as a vector. This object is optional.
When looking in the direction of this vector, the sky will appear to be rotating clockwise.
The default value is `0.0 0.0 1.0`. This vector is pointing to the south.
These values must be separated by a space.

`axis=0.0 -1.0 0.0`

This vector must have a length of 1 unit, otherwise you will get strange results. The example below is not a valid configuration, as this vector only has a length of 0.2 units.

`axis=0.0 -0.2 0.0`

To generate different axis values, a Blender tool has been developed courtesy of @UsernameGeri, allowing real-time visualization and adjustment to this value, providing insights into its impact on the skybox's rotation. This tool is compatible with both OptiFine/Skyboxify as well as Nuit.

Instructions for the tool are documented within the blend file. Only the most basic Blender skills are required to utilize this tool, such as navigating the interface and selecting- and rotating objects.

[skybox rotation.blend](https://1078790420-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fkrje7NVonSJALxtU3KtJ%2Fuploads%2Fh7KKRyuHKoBirJfhwwjc%2Fskybox%20rotation.blend?alt=media&token=3575fe2f-e528-4916-8ba9-20f68220395b)

Blender is a free, open source software. Download at https://www.blender.org/