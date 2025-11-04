All loaded objects (sources and shapes) can be clipped   
using "Clipping" cards panel.    

The status of the clipping GUI elements reflects currently [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects)   
(the general idea is described in [[Modifying objects]]).   

<img width="415" height="207" alt="clipping panel" src="https://github.com/user-attachments/assets/73e69c1c-24f1-4a1e-b678-4aa9c490cd5e" />  

The general idea of clipping is to define a 3D box    
and "skip" rendering of an object outside of it (or inside).  

In case of volumetric data, each channel is treated   
in BVB as a separate source, so if you want to clip all   
channels together, [select](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects) them all.    

## Clipping mode   

To activate and define clipping mode,   
use the "**Clipping**" drop-down menu (by default it is "Off").  
You can set clipping to "Out" (outside of the clipping cube) or  
"In" mode (inside the cube).   
If the checkbox **Box** is activated, the clipping cube will be   
rendered with a dashed line.   

![clipping_in_out](https://github.com/user-attachments/assets/f621092e-49e7-481e-97df-ab645319cf95)

