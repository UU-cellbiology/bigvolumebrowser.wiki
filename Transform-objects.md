All loaded objects (sources and shapes) can be transformed (scaled, translated, rotated, deskewed)   
using either the "**Transform**" cards panel or "[Manual transformation mode](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Transform-objects#manual-transformation-mode)" (see below).    

The status of the transform GUI elements reflects currently [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects)   
(details on GUI behavior can be found at [[Modifying objects]] page).   

<img width="361" height="266" alt="panel_transform2" src="https://github.com/user-attachments/assets/6b3651fa-0ebd-481e-82af-02333ab488bb" />  
   
  
For volumetric data, each channel is treated in BVB as a separate source,  
so if you want to clip all channels together, [select](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects) them all.  

The tabbed pane at the bottom modifies object's transformation:  
position ("Center/Translate" tab), orientation ("Rotate (L/W)"), scale ("Scale"), and shear ("Deskew").  

Each of the first three tabs has three sliders (with adjustable bounds, [see here](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Modifying-objects#range-and-regular-sliders)),   
corresponding to X (red), Y (green), and Z (blue) axes (from top to bottom).  

The single red X button <img width="38" height="38" alt="button_X_single" src="https://github.com/user-attachments/assets/b8b8e225-3d37-4d88-be6a-e107da0ae6d7" /> resets to default the settings   
of a single, currently selected tab ("Center", "Rotate", "Scale" or "Deskew").  

The double red X button <img width="36" height="36" alt="button_XX_double" src="https://github.com/user-attachments/assets/309a8a3e-3a53-4cfd-95fd-4a9bc4df1620" /> resets all transformation settings to default (initial).   

**Modify clip** checkbox enables/disables synchronous transformation   
of the corresponding [clipping cubes](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Clipping-objects) (if present).    

The toggle button next to it specifies the coordinate system mode      
that is used by the plugin. It can be in two states:   
- <img width="36" height="36" alt="button_coord_local" src="https://github.com/user-attachments/assets/cf08ae37-cdb0-4079-9739-f4a6fc0fbf39" /> local coordinate system of the object. The origin (zero) is located   
at the center of the object's bounding box;  
- <img width="36" height="36" alt="button_coord_global" src="https://github.com/user-attachments/assets/74a3a08e-1986-4dcf-94a7-07a9d8d3ca0e" /> global "world" coordinates.   

The status of the "Coordinate system" button affects both the GUI    
and "[Manual transformation](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Transform-objects#manual-transformation-mode)" modes (see below).  

## Initial transform   

During [loading of volumetric data](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-volumetric-data), BVB will read corresponding metadata   
and apply it as an initial data transform. It is assumed to be "zero state".   
The changes that will happen at this tab will be applied on top of this.   
Meaning, that if you have a 10 x 10 x 10 volume with voxel size 0.5,   
the BVB will display 5 x 5 x 5 volume and initial scale transform   
in this tab will be equal to 1.    
Apart from scale, more transforms can be loaded from BioFormat and BDV sources,   
and all of them will be applied first and considered "zero state".    

## Center/Translate tab

If the <img width="36" height="36" alt="button_coord_local" src="https://github.com/user-attachments/assets/cf08ae37-cdb0-4079-9739-f4a6fc0fbf39" /> local coordinate system mode is activated, the tab is called "Center",   
and [range sliders](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Modifying-objects#range-and-regular-sliders) show the centers of the object's bounding box.   

In the <img width="36" height="36" alt="button_coord_global" src="https://github.com/user-attachments/assets/74a3a08e-1986-4dcf-94a7-07a9d8d3ca0e" /> global world coordinate system mode, the tab is called "Translate",   
and the sliders reflect the displacement (translation) of the object compared to its initial position.   

The coordinate system mostly matters if you change the value of multiple "inconsistent" properties.  
In "local" the centers will be aligned, while in "global" same translation applied.

![transform_translate](https://github.com/user-attachments/assets/2c4ea544-2713-4248-98d4-2efa06a76c47)

## Rotate (L/W) tab  

Here range sliders define the rotation of object   
along each axis (in degrees, [Euler angles](https://en.wikipedia.org/wiki/Euler_angles)).   

In the <img width="36" height="36" alt="button_coord_local" src="https://github.com/user-attachments/assets/cf08ae37-cdb0-4079-9739-f4a6fc0fbf39" /> local coordinate system mode (tab name has L),   
rotation happens around object's center.   

In the <img width="36" height="36" alt="button_coord_global" src="https://github.com/user-attachments/assets/74a3a08e-1986-4dcf-94a7-07a9d8d3ca0e" /> global world coordinate system mode (tab name has W),   
rotation happens around the center of the 3D viewport (screen).   

![transform_rotate](https://github.com/user-attachments/assets/9a4fb38d-64c6-464d-baef-46f668af9f89)

Take notice that the rotations are not commutative; they depend on the order of the application.    
I.e., rotating 90 degrees around the X axis and 90 degrees around Y   
is not the same as rotating 90 degrees around Y first and then X.  

Lastly, for transform enthusiasts, there is no [gimbal lock](https://en.wikipedia.org/wiki/Gimbal_lock).  

## Scale tab

This tab has numeric fields with a scale coefficient for each axis.   
For the volumetric data, the labels on the right side   
show the final voxel size (otherwise NA for shapes).   
You can change scale values to adjust object size (or correct voxel size).   

It does not depend on the coordinate system.  

## Deskew tab

This tab can be used to deskew "on-the-fly" (lattice) light-sheet data or data   
that comes from custom Oblique Plane Microscopy (OPM) microscopes.   
It is assumed that the data is skewed along YZ, i.e., XY planes are tilted.   

![deskew](https://github.com/user-attachments/assets/7321d1de-d89d-4337-bb62-966c8810e056)
  
The applied transformation does not depend on the coordinate system.

## Manual transformation mode 

Using [shortcut](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Shortcuts) **`T`** toggles "Manual transformation mode"   
(a message appears at the bottom right corner of the canvas).

In this mode [[Navigation]], mouse actions do not change the view,   
but rather applied to [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects).  

You can use <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/2/27/LMB_click.svg">**`Left Mouse button`** drag to rotate objects    
and <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/f/fc/RMB_click.svg">**`Right Mouse button`** drag to translate them in the plane of view.   

![transform_manual](https://github.com/user-attachments/assets/8b3b57b6-6998-4ded-a149-2a4b6ae0c2f6)



The rotation transformation center depends on the coordinate system mode:   
for local, the center is at the object's center. For global, the center of the viewport.   

You can change the coordinate system mode while in the manual transform mode (via button),   
as well as a set of currently [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects) (using **`E`** (+ **`⇧ Shift`**  or + **`⌃ Ctrl`**) shortcuts).
