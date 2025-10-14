The 3D rendering happens inside [BigVolumeViewer](https://forum.image.sc/t/bigvolumeviewer-tech-demo/12104) canvas (or actually its [modified version](https://github.com/ekatrukha/bvv-playground)).   
It has a lot in common with BDV, including [basic navigation](https://imagej.net/plugins/bdv/#basic-navigation).   
Please, follow the link and read the page if you've never used BigDataViewer before.

Once you have some object loaded, to manipulate it in 3D, start with ([similar to BDV](https://imagej.net/plugins/bdv/#basic-navigation)):
*  **`Left Mouse button`** drag anywhere on the canvas to rotate the view.
*  **`Right Mouse button`** anywhere on the canvas to translate the view.
* **`⌃ Ctrl`** + **`⇧ Shift`** +  **`Mouse Wheel`**, or **`↑ Up`** and **`↓ Down`** keys to zoom in and out.
* **`N`** and **`M`** (or **`[`** and **`]`**) pairs are used to change the current timepoint (in the case of timelapse data present).  

And for the rest (axis rotation, etc), please check the corresponding [BDV documentation](https://imagej.net/plugins/bdv/#basic-navigation).  It is helpful to study navigation shortcuts to browse datasets easily. 

The 3D view can be a little bit overwhelming compared to a single-slice view,  
but there are extra tools available to make navigation easier (see below).