The 3D rendering happens inside [BigVolumeViewer](https://forum.image.sc/t/bigvolumeviewer-tech-demo/12104) canvas (or actually its [modified version](https://github.com/ekatrukha/bvv-playground)).   
It has a lot in common with BDV, including [basic navigation](https://imagej.net/plugins/bdv/#basic-navigation).   
Please, follow the link and read the page if you've never used BigDataViewer before.

Once you have some object loaded, to manipulate it in 3D, start with ([similar to BDV](https://imagej.net/plugins/bdv/#basic-navigation)):
*  <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/2/27/LMB_click.svg">**` Left Mouse button`** drag anywhere on the canvas to rotate the view.
*  <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/f/fc/RMB_click.svg">**`Right Mouse button`** drag anywhere on the canvas to translate the view.
* **`⌃ Ctrl`** + **`⇧ Shift`** +  <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/b/b6/Mouse_wheel_activate.svg"> **`Mouse Wheel`**, or **`↑ Up`** and **`↓ Down`** keys to zoom in and out.
* **`N`** and **`M`** (or **`[`** and **`]`**) pairs are used to change the current timepoint (in the case of timelapse data present).  

For the rest (axis rotation, etc.), please take a look at the corresponding [BDV documentation](https://imagej.net/plugins/bdv/#basic-navigation).  
It is helpful to study navigation shortcuts to browse datasets easily. 

Since left/right mouse buttons are reserved for navigation,  
an additional functionality is implemented by positioning the mouse pointer  
to a desired space of the viewer and pressing specific keyboard buttons  
(so they serve as "extra" mouse buttons). See [Selecting objects on canvas](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects#selecting-using-3d-canvas) page as an example.

The 3D view can be a little bit overwhelming compared to a single-slice view,  
but there are extra tools available to make navigation easier (see below).  

### Centering view on selected objects

If the mouse cursor is inside BVB window and the shortcut **`C`** is pressed,  
BVB will "focus" on the currently selected objects  
(position the view so they are at the center).  

![centering](https://github.com/user-attachments/assets/ca9c82d0-32ec-4f57-aacd-47b023abed11)


If no objects are selected, it will focus on all visible objects.  
If an object is clipped, it will focus only on its visible part.   

### Bookmarks

To save a specific location/orientation, you can press **`⇧ Shift`** +  **`B`**, and a short message "set bookmark" will appear.   
Press a button on a keyboard to assign/bookmark this location.   
To return to it, first press **`B`** and then the button for the corresponding bookmark.  