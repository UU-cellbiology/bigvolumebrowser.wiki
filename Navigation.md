The 3D rendering happens inside [BigVolumeViewer](https://forum.image.sc/t/bigvolumeviewer-tech-demo/12104) canvas (or actually its [modified version](https://github.com/ekatrukha/bvv-playground)).   
It has a lot in common with BDV, including [basic navigation](https://imagej.net/plugins/bdv/#basic-navigation).   

The 3D view can be a little bit overwhelming compared to a single-slice view,  
but there are extra tools available to make navigation easier (see below).  


Once you have some object loaded, to manipulate it in 3D, start with ([similar to BDV](https://imagej.net/plugins/bdv/#basic-navigation)):
*  <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/2/27/LMB_click.svg">**`Left Mouse button`** drag anywhere on the canvas to rotate the view.
*  <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/f/fc/RMB_click.svg">**`Right Mouse button`** drag anywhere on the canvas to translate the view.
* <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/b/b6/Mouse_wheel_activate.svg"> **`Mouse Wheel`** to zoom in and out (holding **`⌃ Ctrl`** makes it slower and holding **`⇧ Shift`** faster).
* **`N`** and **`M`** (or **`[`** and **`]`**) pairs are used to change the current timepoint (in the case of timelapse data present).  

## Align camera view

The camera view position can be tweaked by shortcuts:  
* **`⇧ Shift`** + **`X`** rotate to the ZY-plane of the scene. Look along the scene (world) X-axis.
* **`⇧ Shift`** + **`Y`**  or **`Shift`** + **`A`** rotate to the XZ-plane of the scene. Look along the scene (world) Y-axis.
* **`⇧ Shift`** + **`Z`** rotate to the XY-plane of the scene. Look along the scene (world) Z-axis.  

Alternatively, you can use 
<img width="42" height="42" alt="alignX" src="https://github.com/user-attachments/assets/f4d855c9-171e-4850-a658-30e2a347b927" /> 
<img width="42" height="42" alt="alignY" src="https://github.com/user-attachments/assets/7228ab9a-914a-42ac-95fb-0dc1805335c0" />
<img width="42" height="42" alt="alignZ" src="https://github.com/user-attachments/assets/f36688d1-2071-40f3-846d-85ace357d96f" />
buttons of the [[View card panel]], or  

### 3D axes navigation gizmo  

In the top right corner of the canvas (by default) a Navigation gizmo (the XYZ axis visualizer) is displayed.   
<img width="96" height="103" alt="navigation_gizmo" src="https://github.com/user-attachments/assets/64d758f9-2729-4b52-b13a-e9c81af197da" />   
It is used to align the camera view (similar to [Blender](https://docs.blender.org/manual/de/2.83/editors/3dview/navigate/navigation.html#navigation-gizmo)).     
Click on the X, Y, or Z axis letters (or their negative counterparts)   
to direct the scene's selected axis towards the viewer.  

![axes_gizmo_teddy_white](https://github.com/user-attachments/assets/b4a8c4a1-4ecb-4120-80fa-227bc59c5434)


### Centering view on selected objects

If the mouse cursor is inside BVB window and the shortcut **`C`** is pressed,  
BVB will "focus" on the currently [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects)  
(position the view so they are at the center).  
Alternatively, you can use 
<img width="44" height="44" alt="centerButton" src="https://github.com/user-attachments/assets/519433a6-c191-46ba-b2aa-205013f0eaf4" /> button in the [[View card panel]] (read for more info).


![centering](https://github.com/user-attachments/assets/ca9c82d0-32ec-4f57-aacd-47b023abed11)


If no objects are selected, it will focus on all visible objects.  
If an object is clipped, it will focus only on its visible part.   


The view can be rotated by 90 degrees along X, Y, or Z axis using    
<img width="42" height="42" alt="rotateX" src="https://github.com/user-attachments/assets/cf1d110a-2b34-430a-a31a-f039323d8e8d" />
<img width="42" height="42" alt="rotateY" src="https://github.com/user-attachments/assets/1884e58f-3a88-4e20-a9b3-5e822014c42e" />
<img width="42" height="42" alt="rotateZ" src="https://github.com/user-attachments/assets/9e208359-b1e4-4541-9968-4210b4dcf5e0" />
 buttons of the [[View card panel]].

### Save and load scene/objects state

It is possible to store/restore the current camera view, time point, and all object settings   
using [[View card panel]] save and load buttons.  

### Bookmarks

To save a specific camera view/location/orientation, you can press **`⇧ Shift`** +  **`B`**, and a short message "set bookmark" will appear.   
Press a button on a keyboard to assign/bookmark this location.   
To return to it, first press **`B`** and then the button for the corresponding bookmark.  

For the additional shortcuts, please take a look at the corresponding [BDV documentation](https://imagej.net/plugins/bdv/#basic-navigation).  
It is helpful to study navigation shortcuts to browse datasets easily. 

### Midi controller support

For tech enthusiasts, or if you have to navigate large volumes a lot, BVB supports navigation via [Behringer X-Touch Mini](https://www.google.com/search?q=Behringer+X-Touch+Mini), thanks to [@saalfeldlab](https://github.com/saalfeldlab) [implementation](https://github.com/saalfeldlab/n5-utils).   
Just plug it in via USB **before** starting BVB and turn the knobs to see which one is which:   


https://github.com/user-attachments/assets/2340576e-f6b3-4fe1-95e0-93762c6e76a8




