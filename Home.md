Welcome to the HoudiniEngineCustomUI wiki!

Use this custom UI for a better experience while using Houdini Engine inside Unity

Short overview: https://www.youtube.com/watch?v=uwclZq7VzcQ

## How-to
1. Download and place the folder("HoudiniEngineCustomUI") inside the "Editor" folder
2. Find it under the window panel
3. Drag your asset into "Asset input"


## Benefits
- Custom UI(you can customize the look(-> HoudiniEngineCustomUI_Main.uss))
- Better performance due to a Bug in Unitys interface
- Drag and drop prefabs(as unity instance) and materials instead of copying paths
- Exclude houdini-only parameter by using a prefix

## Known limitations
- You need to use an object merge as main input. The regular input dont work because of lack of accessibility!
- Only one folder inside multiparm-lists
- No tool tip functionality implemented yet


## Supported data types
- Button
- Color
- Float
- Float Vector 2
- Float Vector 3
- Float Vector 4
- Folder
- Geometry input
- Integer
- Label
- Material
- Menu
- Multiparms
- Float-ramps
- Separator
- String
- Texture input
- Toggle


## Prefixes for special inputs
Use prefixes to generate special inputs for certain parameters.

Material prefix(for material strings):	unityMat_

String as object(for unity instance strings):       unityInstance_

HDA prefix prefix(for inputs which needs to be HDA inputs):	hdaInput_	

HoudiniOnly prefix(for parameters which are useless in unity ):	houdiniOnly_

Ramp prefix(for ramps):    	ramp_


You can change the prefixes in HoudiniEngineCustomUI_Main.uxm

### ## Please report bugs and give feedback for improvements!!

