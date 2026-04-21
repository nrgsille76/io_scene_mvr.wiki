*******************************  
**Scene MVR(.mvr) and GDTF(.gdtf)**  
========================  


**Category**  
&nbsp;&nbsp; Import-Export  

**Menu**  
&nbsp;&nbsp; `File --> Import/Export --> My Virtual Rig (.mvr)`  
&nbsp;&nbsp; `File --> Import --> General Device Type Format (.gdtf)` 

**Version**  
&nbsp;&nbsp; 1.5.4   

**Authors**  
&nbsp;&nbsp; Sebastian Schrand, Vanous  

**Maintainer**  
&nbsp;&nbsp; Sebastian Sille (NRGSille) 

******************


# Usage

This add-on can be used to import the General Device Type Format (GDTF) and to Import and Export My Virtual Rig (MVR) files.

# Preferences

## Path to GDTF files

Select the path to your GDTF directory to import or export GDTF files within your MVR file, this directory will be used if a GDTF can not be found inside a MVR file.

# Properties

## Import MVR

Importing .mvr files is also possible by simply drag & drop the file from a desktop window.

### Include

#### Collection
   Creates a new collection for the imported file. This is useful for importing multiple objects at once
   to get a better overview in the outliner.

#### Fixtures
   When checked also GDTF fixtures will be imported from the MVR file, otherwise only environment will be imported.

#### GDTF Path
   The path to your GDTF directory to import GDTF files wich are missing in the MVR file.


### Transform

#### Scale
   Scales the imported objects by the factor defined here.

#### Apply Transform
   Applies object transformations after importing. If unchecked, all transformations will be cleared
   and the objects will stay at its origins.

#### Forward / Up Axis
   Convert rotations axes between for up and forward axes.
   Blender uses Y forward, Z up (since the front view looks along the +Y direction).


## Export MVR

It is recommended to apply all transformations (especially rotation and scale) before exporting.

### Include

#### Images
   This saves all texture images into the .mvr file.

#### Fixtures
   When checked also GDTF fixtures will be exported from the MVR file, otherwise only environment will be exported.

#### Selection
   When checked, only selected objects are exported. Otherwise export all objects in the scene.

#### Collection
   Instead of exporting the complete scene, only the active collection will be exported.

#### GDTF Path
   The path to your GDTF directory to export GDTF files within your MVR file.


### Transform

#### Scale
   Scales the exported objects by the factor defined here.

#### Targets
   Export targets and target objects, those are objects wich are childs of a target.

#### Apply Transform
   Applies object matrix transformations before exporting. If unchecked, no transformations will be applied
   to the objects.

#### Forward / Up Axis
   Convert rotations axes between for up and forward axes.
   Blender uses Y forward, Z up (since the front view looks along the +Y direction).

## Import GDTF

Importing .gdtf files is also possible by simply drag & drop the file from a desktop window.

### Include

#### Collection
   Creates a new collection for the imported file. This is useful for importing multiple objects at once
   to get a better overview in the outliner.

#### Index
   Index of the imported fixture, if the fixture number already exists, it will be replaced.

#### Quantity
   Amount of fixtures you want to import, they will start at the selected index.

#### Mode
   The fixture mode wich should be used when imported.

#### Color
   The emitting color of the imported fixtures.

#### Beams
   Create beams for the imported fixtures, when unchecked only the lens surface will emitting.

#### Show Cone
   Show beam cones for the imported fixtures in the workspace.


### Transform

#### Position
   The start position of the imported fixtures.

#### Align
   The align space between the imported fixtures.

#### Axis
   The axis on wich the imported fixtures should be aligned.

#### Scale
   Scales the imported objects by the factor defined here.

#### Forward / Up Axis
   Convert rotations axes between for up and forward axes.
   Blender uses Y forward, Z up (since the front view looks along the +Y direction).