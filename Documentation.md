## NODE LIST

##  GENERATORS

modelling tools to generate trees and vegetation

## JZT-TrunkGen

![](https://media.giphy.com/media/RNhWGuWTlXBhZfgE3Z/giphy.gif)

Generates a initial trunk for trees/vegetation.

***

Inputs - 

1 - Input points. If you wish to generate multiple trees on specific points, input the points into the first input and set the GEN type to input.

Generating multiple objects at once can be slow depending on the number of objects and the complexity of each. I recommend generating single assets using JZTrees. If you want variation between assets I recommend using Houdini's PDG networks to create variation then instance those variations in your scenes. 

Outputs -

1 - Trunk Geometry

2 - Trunk Skeleton

## JZT-BranchGen

![](https://media.giphy.com/media/UqPFhXwk4kG9lTJJRa/giphy.gif)

Generates Branches/twigs/fonds/roots on trunks or other branches.

Inputs

1 - Previous Generation Geometry

2 - Previous Generation Skeleton

Outputs

1 - Branch Geometry

2 - Branch Skeleton


JZT-LeafGen

![](https://media.giphy.com/media/zqAElnWwni8DOETtlp/giphy.gif)

If you don't have any geometry to use as leaves you can use this node to generate basic leaf geometry. I would recommend using something like mega scans as they supply great leaf textures and pre-cut stencils.

Outputs

1 - Leaf Generation Preview

2 - Leaf Generation Centred

JZT-LeafInstancer 

![](https://media.giphy.com/media/sZ04czSwYG4j0Xuncq/giphy.gif)

Instances input geometry onto the tree

Inputs

1 - Input Geometry

2 - Input Skeleton

3 - Input Leaves

Outputs

1 - Instances Leaves

JZT_DetailGash

![](https://media.giphy.com/media/xntIKsttO0vk5owhEB/giphy.gif)

Tree Gash/Knot Generator

Inputs

1 - Input Geometry

2 - Input Skeleton

Outputs

1 - Output Geometry

2 - Output Previous level Skeleton

JZT-CutterGen 

![](https://media.giphy.com/media/D3FMB990bLjEHbJ8au/giphy.gif)

Generates Cutter Geometry to input into the fracturing modifier

Inputs

1 - Input points to copy cutter to

2 - Custom cutter Geometry

Outputs

1 - Output cutters

## MODIFIERS

JZT-Skeleton

![](https://media.giphy.com/media/4ZHD5wjxvZ6Iiz9Kwq/giphy.gif)

Converts the modelling skeleton into a kinefx rig

JZT-Wind

![](https://media.giphy.com/media/rkH3PTFpfuSUGLB1wi/giphy.gif)

Applies procedural wind to a kinefx skeleton.

Inputs 

1) Kinefx skeleton

Outputs

2) Animated kinefx skeleton


JZT-JZT_WireSkeleton 

![](https://media.giphy.com/media/OUzL8EP9BT6kO4mU4A/giphy.gif)

Prepares the Tree Skeleton for a wire simulation

JZT_AnimTransfer

![](https://media.giphy.com/media/NSvvPNOcdEwvWVVV0d/giphy.gif)

Transfers animation (e.g. Wire simulation) back onto the kinefx rig and computes transforms. Also attaches skeleton that may not have been simulated.

(WIP - This node works, but isn't perfect)

JZT-skinning

![](https://media.giphy.com/media/e07aidn2SOWhgJh4ie/giphy.gif)

Applies skeleton animation to geometry and leaves

JZT-FRACTURING - Fractures geometry and prepares constants for bullet simulation.
