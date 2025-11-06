All loaded objects (sources and shapes) can be transformed (scaled, translated, rotated)   
using either the "**Transform**" cards panel or "**Manual transformation mode**" (see below).    

The status of the transform GUI elements reflects currently [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects)   
(details on GUI behavior can be found at [[Modifying objects]] page).   

<img width="371" height="238" alt="panel_transform" src="https://github.com/user-attachments/assets/1b85fac5-848d-43c8-8987-19defb0e2679" />  
   
  
For volumetric data, each channel is treated in BVB as a separate source,  
so if you want to clip all channels together, [select](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects) them all.  

The tabbed pane at the bottom modifies object's transformation:  
the position ("Center/Translate" tab), orientation ("Rotate (L/W)") and scale ("Scale").  

Each tab has three sliders (with adjustable bounds, [see here](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Modifying-objects#range-and-regular-sliders)),   
corresponding to X (red), Y (green), and Z (blue) axes (from top to bottom).  

The single red X button <img width="38" height="38" alt="button_X_single" src="https://github.com/user-attachments/assets/b8b8e225-3d37-4d88-be6a-e107da0ae6d7" /> resets to default the settings   
of a single, currently selected tab ("Center", "Rotate" or "Scale").  

The double red X button <img width="36" height="36" alt="button_XX_double" src="https://github.com/user-attachments/assets/309a8a3e-3a53-4cfd-95fd-4a9bc4df1620" /> resets all transformation settings to default (initial).   

**Modify clip** checkbox enables/disables synchronous transformation   
of the corresponding [clipping cubes](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Clipping-objects) (if present).    

The toggle button next to it specifies the coordinate system mode      
that is used by the GUI. It can be in two states:   
- <img width="36" height="36" alt="button_coord_local" src="https://github.com/user-attachments/assets/cf08ae37-cdb0-4079-9739-f4a6fc0fbf39" /> local coordinate system of the object. The origin (zero) is located   
at the center of the object's bounding box;  
- <img width="36" height="36" alt="button_coord_global" src="https://github.com/user-attachments/assets/74a3a08e-1986-4dcf-94a7-07a9d8d3ca0e" /> global "world" coordinates.   

The status of the "Coordinate system" button affects both GUI    
and "Manual transformation" modes (see below).  

## Initial transform   


