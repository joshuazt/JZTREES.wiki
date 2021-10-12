#  GENERATORS

Modelling tools to generate trees and vegetation

## JZT-TrunkGen

![](https://media.giphy.com/media/RNhWGuWTlXBhZfgE3Z/giphy.gif)

Generates an initial trunk for trees/vegetation. This Node will be the starting point for any tree or vegetation modelling. 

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


## JZT-LeafGen

![](https://media.giphy.com/media/zqAElnWwni8DOETtlp/giphy.gif)

If you don't have any geometry to use as leaves you can use this node to generate basic leaf geometry. I would recommend using something like megascans as they supply great leaf textures and pre-cut stencils. When using the leafGen, make sure you plug the right output into any instancer. The left side is to preview the leaves.

Outputs

1 - Leaf Generation Preview

2 - Leaf Generation Centred

## JZT-LeafInstancer 

![](https://media.giphy.com/media/sZ04czSwYG4j0Xuncq/giphy.gif)

Instances input geometry onto the tree. Any leaves you to plug into the Instance must be facing +Z and have the pivot you want to attach to the tree at world 0. The objects do not need to be packed geometry, the instancer takes care of that. Although if your objects are packed, It will still work. 

Inputs

1 - Input Geometry

2 - Input Skeleton

3 - Input Leaves

Outputs

1 - Instances Leaves

## JZT_DetailGash

![](https://media.giphy.com/media/xntIKsttO0vk5owhEB/giphy.gif)

Tree Gash/Knot Generator. This node is a details generator, It will generate bumps, knots and gashes on trunks/ branches. I will be adding more detail generators over time, the next one will be peeling bark.

Inputs

1 - Input Geometry

2 - Input Skeleton

Outputs

1 - Output Geometry

2 - Output Previous level Skeleton

## JZT-CutterGen 

![](https://media.giphy.com/media/D3FMB990bLjEHbJ8au/giphy.gif)

Generates Cutter Geometry to input into the fracturing modifier. This is a simple node, you plug in points you want to use as booleans to cut up the tree. This node will work with any boolean operation, not just JZTrees. You can plug in custom geometry to the second input to use as cutting geometry. 

Inputs

1 - Input points to copy cutter to

2 - Custom cutter Geometry

Outputs

1 - Output cutters

# MODIFIERS

## JZT-Skeleton

![](https://media.giphy.com/media/4ZHD5wjxvZ6Iiz9Kwq/giphy.gif)

Converts the modelling skeleton into a kinefx rig. THIS ONE WAS A PAIN, many sleepless nights getting this to work. You plug in a JZTree skeleton into this node, it then intersects and fuses all overlapping branches together and converts it into a kinefx skeleton to use with kinefx modifiers. 

## JZT-Wind

![](https://media.giphy.com/media/rkH3PTFpfuSUGLB1wi/giphy.gif)

Applies procedural wind to a kinefx skeleton. Create a group on the skeleton to specify why is the root for the best results. 

Inputs 

1 - Kinefx skeleton

Outputs

1 - Animated Kinefx skeleton

## JZT_Growth

![](https://media.giphy.com/media/m9eU6CvA45HpfZtrnc/giphy.gif)

Animates a kinefx skeleton to grow.

Inputs

1 - Kinefx skeleton

Outputs

1 - Animated Kinefx skeleton


## JZT-JZT_WireSkeleton 

![](https://media.giphy.com/media/OUzL8EP9BT6kO4mU4A/giphy.gif)

Prepares the Tree Skeleton for a wire simulation. Generates a 'width attribute' and a 'pintoanimation' attribute to use in WireSimulations. See the example file and tutorial to more.

Inputs

1 - 

JZT_AnimTransfer

![](https://media.giphy.com/media/NSvvPNOcdEwvWVVV0d/giphy.gif)

Transfers animation (e.g. Wire simulation) back onto the kinefx rig and computes transforms. Also attaches skeleton that may not have been simulated.

(WIP - This node works, but isn't perfect)

## JZT-skinning

![](https://media.giphy.com/media/e07aidn2SOWhgJh4ie/giphy.gif)

Applies skeleton animation to geometry and leaves

## JZT-FRACTURING 

![](https://media.giphy.com/media/3M1LW7dsIxnyxnRFtO/giphy.gif)

Fractures geometry and prepares constants for a bullet simulation.

Inputs

1 - Input Geometry

2 - Input Modelling Geometry (It prefers the raw skeleton from the modelling nodes, not kinefx skeletons)

3 - Input Cutter objects

Outputs

1 - Output Fractured Geometry

2 - Output Constraint Geometry

3 - Exploded view of Geometry

# Shading And Attributes

## Shading

JZTrees generated a number of attributes that are useful for shading.

Float @height - A gradient that goes up the height of the tree from the trunk

Float @length - A gradient along the length of each branch/trunk (basically @curveu)

Float @ShadID01 and @ShadID02 - A Random float attribute that is present on all geometry and instances generated that can be used for variation.

## Generic Attributes

Integer @ID - This attribute is present on every branch and trunk. similar to the a s@name attribute, this is used to determine each different piece.

Integer @PID - This is used to determine which branch or trunk was used to as a parent for the next.

Integer @hierarchy - This attribute is used to determine what level of the tree the gemortry is I.E trunk == 0 --> branches == 1 --> branches ==2

Float @smooth - If you use the boolean operators in the branch generators, these attributes shows where smoothing has been used.

Integer @TreeID - If we are generating multiple trees at once, you can use this attribute to label each tree. 


