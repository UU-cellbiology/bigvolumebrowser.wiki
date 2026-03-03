The "View" card panel provides means to help navigation/camera positioning and allows to tweak visualization settings.  
   
<img width="377" height="170" alt="ViewPanel" src="https://github.com/user-attachments/assets/e61b0f5f-1afc-49d7-b8e3-81cb39212e37" />

## Appearance

* <img width="44" height="44" alt="toggle_visibility" src="https://github.com/user-attachments/assets/966d8715-d9b1-4ee8-8498-75b6c099b503" /> button toggles (on/off) visibility of [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects), also shortcut **`V`**. 

* <img width="44" height="44" alt="button_bounding_box" src="https://github.com/user-attachments/assets/26dff539-4bee-4c0e-acdf-cfd8aa2adc30" /> toggle button switches on/off the visibility of bounding boxes around objects.  

* <img width="44" height="44" alt="button_proj_perspective" src="https://github.com/user-attachments/assets/d1234bfa-2d28-4489-8063-2518553513a1" /> perspective and <img width="44" height="44" alt="button_proj_ortho" src="https://github.com/user-attachments/assets/f362bbde-93cb-49e1-88db-5d244b6cbfe1" />
 orthographic [3D projections](https://en.wikipedia.org/wiki/3D_projection) are toggled by this button.

## Camera views

* <img width="44" height="44" alt="center_icon" src="https://github.com/user-attachments/assets/736a4e52-87c6-4072-95f5-668df4af34d1" />  button will put [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects) in the middle of the canvas (center, focus on them), shortcut **`C`**.   

* <img width="44" height="44" alt="button_settings" src="https://github.com/user-attachments/assets/a2a52e36-78af-4c1a-9323-f3d988869db5" /> button invokes the view settings dialog.   

### Settings 

**Background color** specifies 3D canvas background color. 

Hopefully, **Show scale bar/MultiBox**, **Highlight selected objects**, **Highlight color** options are self-explanatory.   

**Transform animation duration (ms)** corresponds to the transform during [focusing on selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Navigation#centering-view-on-selected-objects).  

**Screen fraction on zoom/focus** is related to the same process.  
It specifies what fraction of the screen (canvas) the focused object will occupy at the end of the centering/focus.   

**Focus on loaded objects** will automatically select and zoom in on any new object loaded to BVB.   

**Pyramidize loaded sources** will try to create a resolution pyramid for non-multires volumes.  
See more details in [this post](https://forum.image.sc/t/bigvolumebrowser-a-new-3d-multi-volume-mesh-point-cloud-smlm-data-viewer/117764/2), "Auto pyramid" paragraph.   

**Show random shader on startup** option is responsible for the random animation at the start of BVB.   
Apart from trying to liven things up a bit, it serves the purpose of testing   
if the basics of OpenGL work in general. Useful for troubleshooting.  
 
 

 



