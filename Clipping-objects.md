All loaded objects (sources and shapes) can be clipped   
using "Clipping" cards panel.    

The status of the clipping GUI elements reflects currently [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects)   
(details on GUI behavior can be found at [[Modifying objects]] page).   

<img width="415" height="207" alt="clipping panel" src="https://github.com/user-attachments/assets/73e69c1c-24f1-4a1e-b678-4aa9c490cd5e" />  

The general idea of clipping is to define a 3D box    
and "omit" rendering of an object outside of it (or inside).  
This helps to "look inside" the object.   

In the case of volumetric data, each channel is treated   
in BVB as a separate source, so if you want to clip all   
channels together, [select](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects) them all.    

## Clipping mode   

To activate and define clipping mode,   
use the "**Clipping**" drop-down menu (by default it is "Off").  
You can set clipping to "Out" (outside of the clipping cube) or  
"In" mode (inside the cube).   
If the checkbox **Box** is activated, the clipping cube will be   
rendered with a dashed line (otherwise not).   

![clipping_in_out](https://github.com/user-attachments/assets/f621092e-49e7-481e-97df-ab645319cf95)

The tabbed pane at the bottom specifies the size ("Range" tab),  
orientation ("Rotate") and position ("Center") of the clipping cube.   

Each tab has three sliders (with adjustable bounds, [see here](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Modifying-objects#range-and-regular-sliders)),   
corresponding to X (red), Y (green), and Z (blue) axis (from top to bottom).  

The single red X button <img width="38" height="38" alt="button_X_single" src="https://github.com/user-attachments/assets/b8b8e225-3d37-4d88-be6a-e107da0ae6d7" /> resets to default the settings   
of a single, currently selected tab ("Range", "Rotate" or "Center").  

The double red X button <img width="36" height="36" alt="button_XX_double" src="https://github.com/user-attachments/assets/309a8a3e-3a53-4cfd-95fd-4a9bc4df1620" /> resets all clipping settings to default,  
i.e. clipping box snaps to the size of the object.  

The toggle button next to the "Clipping" dropbox specifies the system of coordinates   
that is used by the GUI. It can be in two states:   
- <img width="36" height="36" alt="button_coord_local" src="https://github.com/user-attachments/assets/cf08ae37-cdb0-4079-9739-f4a6fc0fbf39" /> local coordinate system of the object. The origin (zero) is located   
at the center of the object's bounding box;  
- <img width="36" height="36" alt="button_coord_global" src="https://github.com/user-attachments/assets/74a3a08e-1986-4dcf-94a7-07a9d8d3ca0e" /> global "world" coordinates.  

The possible applications of this button will be discussed at the end of the page,     
once we deal with the basics.  

## Range tab

In this tab, each range slider specifies the range (size) of the clipping box in each dimension.   
You can click and drag the middle of the slider (bar) to change min and max  
simultaneously.  
 
Depending on the state of the "Coordinates system" button, the sliders show either   
range in the "global world" or "local object" coordinates.   

A change in the range naturally causes a change in  
the "Center" position of the clipping box.

## Rotate tab 

In this tab, each range slider specifies   
rotation of the clipping box along each axis (in degrees, [Euler angles](https://en.wikipedia.org/wiki/Euler_angles)),   
with respect to its center.   

Take notice that the rotations are not commutative,   
they depend on the order of the application.    
I.e., rotating 90 degrees around the X axis and 90 degrees around Y   
is not the same as rotating 90 degrees around Y first and then X.  

This tab does not depend on the "Coordinate system" state,  
it always rotates around the current center of the clipping box.   

Lastly, for transform enthusiasts, there is no [gimbal lock](https://en.wikipedia.org/wiki/Gimbal_lock).

## Center tab

In this tab, each range slider specifies the position of the clipping box   
center (in each coordinate).    

Depending on the state of the "Coordinate system" button, the sliders show either   
coordinates in the "global world" or "local object" coordinates.   

## Changing coordinate system  

Toggling the "Coordinate system" button does not change   
the clipping box, but changes the values of the sliders.   

This is not so relevant if a single object is selected.  
Or all selected objects have the same position/size/scale.   

But it becomes important if multiple _different_ objects are selected,  
since joint property [modifications](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Modifying-objects) will produce different outcomes.   

Let's consider a couple of examples.   

Assume you want to clip two objects in a similar way,  
so the clipping box sizes/positions are the same.    

Then it makes sense to stay in the local <img width="36" height="36" alt="button_coord_local" src="https://github.com/user-attachments/assets/cf08ae37-cdb0-4079-9739-f4a6fc0fbf39" /> coordinate system.   

![clip_local](https://github.com/user-attachments/assets/19e3e887-28bb-403b-b919-a52eb2cfe8d6)   

Notice that at the end of the video, upon switching to the <img width="36" height="36" alt="button_coord_global" src="https://github.com/user-attachments/assets/74a3a08e-1986-4dcf-94a7-07a9d8d3ca0e" /> global system,   
the values of "Range" become inconsistent (reddish).   

That makes sense, since one of the objects is shifted with respect to another,   
so the "absolute" or "world" coordinates of the clipping box limits are different    
(while in local they remain the same).   

But now imagine that we would want to clip some specific   
area in the "world" space from both objects, and one of them is shifted. 

If we stay in the "local" system,   
we would need to position and adjust each clipping box   
of each volume individually, to find the setting when they exactly overlap.    

But if we switch to the "global" system mode display and adjust/sync   
clipping box parameters there, it becomes easy:   

![clip_global](https://github.com/user-attachments/assets/0d8bbbd0-5d7f-49cd-9cd1-ae9288e92c60)   

## Other considerations

In the beginning, it is relatively hard to wrap the head   
around this kind of interface.   
You have to keep in mind multiple things/object properties.   
Hopefully, just fiddling with it and watching the visual outcome  
can give a feeling of what is possible.

But once you get used to this concept of "same and different" parameters,   
you may realize that it allows you to make a whole set of different combinations.   

Let's give one more example.    

We [select](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects) two objects of the same size and position,   
but for one of them, we will set the "Clipping" to "Out"   
and another to "In".   

The "Clipping" dropbox turns "inconsistent" red, but it is fine.   

If we change the size or position of the common clipping box now,   
we should see a visual "curtain" splitting two object clipped views   
at its boundary.   

This is how it will look:

![clip_curtain](https://github.com/user-attachments/assets/695f68a9-9b25-4dc6-b0aa-95def3515a5e)

In this example, we used mixed objects: gray volumetric data    
and SMLM point cloud shape (red/yellow). But you can do the same with only   
volumetric (different channels) or only shapes.   

The objects do not have to be the same size,   
if they spatially overlap, in "global" coordinates   
the clipping will produce the same result.   




 



