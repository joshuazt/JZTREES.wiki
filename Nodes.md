## NODE LIST

# GENERATORS

modelling tools to generate trees and vegetation

## JZT-TrunkGen - Generates Trunks

This node is the base of most JZTree networks. You will use this to begin your trees or vegetation. The node generates attributes the following generators require to create their geometry and skeletons. 

Inputs - 

1 - Input points. If you wish to generate multiple trees input the points into the first input and set the GEN type to input.  (currently this feature doesn't read the incoming normal direction, this will be coming shortly)

Generating multiple objects at once can be slow depending on the amount of objects and the complexity of each. I recommend generating single assets using JZTrees. If you want variation between assets I recommend using Houdini's PDG networks to create variation then instance those variations in your scenes. 

Outputs -

1 - Trunk Geometry. The first output will output the generated geometry.

2 - Trunk Skeleton. The second output will output the generated skeleton.

## JZT-BranchGen - Generates Branches

Think of this node as a step in a Lsystem but with more functionality and customizability. You will be stacking the Branches nodes on top of each others to create branches, twigs, roots and other details.


JZT-LeafGen - Generates leaves

JZT-LeafInstancer - Populates input geometry on to the tree

JZT-DetailGen (ALPHA) - Tree Detail Generation (peeling bark, knots) 

JZT-CutterGen - Generates Cutter Geometry to input into the fracturing modifier.


# MODIFIERS

JZT-VOPWIND - Generates procedural wind to be applied to the skeleton of the tree

JZT-WIREPREP - Prepares the Tree Skeleton for a wire simulation

JZT-ANIMTRANSFER - Attaches geometry to animation

JZT-ANIMBLEND - Blends different animation together

JZT-SKINNING - Applies skeleton animation to geometry and leaves.

JZT-FRACTURING - Fractures geometry and prepares constants for bullet simulation.
