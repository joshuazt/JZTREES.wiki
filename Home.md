## JZTREES Wiki

JZTREES is a set of tools for SideFX Houdini designed to ease the workflow for generating and applying FX to trees and vegetation.

## MINIMUM REQUIREMENTS

License Types: 

Apprentice or Indie. (no FX at this time).

JZTREES requires Houdini 18.5. Any version before 18.5 will not support procedural wind.

##  INSTALLATION

Downloading JZTREES
1) Using gitclone download this repository to chosen locstion on your harddrive or shared network.

2) Download the zip from the repository then unzip the contents of JZTREES onto a chosen location on your hardrive or shared network. E.g. C://

NOTE: It is not reccomended to put JZTREES in your home houdini folder.

Adjusting the json file

In the JZTREES root there is a .json file which is used to point houdini towards where the toolkit is located.

1) Open the .json file in a text editor and adjust the variable JZTREESPATH to match the location you have placed the toolkit.

E.g.

2) Open you houdini home folder. E.g. /houdini18.5. Following create a 'packages' folder in this location.

If you already have a packages folder skip this step.

3) copy the .json file into the 'packages' folder.

4) To test the toolkit has installed correctly open houdini, go into a GEO node and try creating a JZTREE SOP. E.g JZT_Trunkgen.



## NODE LIST

# GENERATORS

modelling tools to generate trees and vegetation

JZT-TrunkGen

JzT-BranchGen

JZT-LeafGen

JZT-LeafInstancer

JZT-DetailGen

JZT-CutterGen


# MODIFIERS

JZT-VOPWIND - Generates procedural wind to be applied to the skeleton of the tree

JZT-WIREPREP - Prepares the Tree Skeleton for a wire simulation

JZT-ANIMCOMBINE - adds missing animation

JZT-ANIMBLEND - Blends different animation together

JZT-SKINNING - Applies skeleton animation to geometry and leaves.

JZT-FRACTURING - Fractures geometry and prepares constants for bullet simulation.

## PRESETS

JZT-Birchtree - example file of a Birchtree

JZT-Pinetree - example file of a Pinetree

JZT-WIRESIM - example file of how to setup a wire simulation with the skeleton.

JZT-BULLETSIM - example file of how to setup a deforming bulled simulation.



 



