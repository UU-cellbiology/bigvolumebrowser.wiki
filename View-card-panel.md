The "View" card panel provides means to help navigation/camera positioning and allows to tweak visualization settings.  
   
<img width="377" height="170" alt="ViewPanel" src="https://github.com/user-attachments/assets/e61b0f5f-1afc-49d7-b8e3-81cb39212e37" />

### Appearance

* <img width="44" height="44" alt="toggle_visibility" src="https://github.com/user-attachments/assets/966d8715-d9b1-4ee8-8498-75b6c099b503" /> button toggles (on/off) visibility of [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects), also shortcut **`V`**. 

* <img width="44" height="44" alt="button_bounding_box" src="https://github.com/user-attachments/assets/26dff539-4bee-4c0e-acdf-cfd8aa2adc30" /> toggle button switches on/off the visibility of bounding boxes around objects.  

* <img width="44" height="44" alt="button_proj_perspective" src="https://github.com/user-attachments/assets/d1234bfa-2d28-4489-8063-2518553513a1" /> perspective and <img width="44" height="44" alt="button_proj_ortho" src="https://github.com/user-attachments/assets/f362bbde-93cb-49e1-88db-5d244b6cbfe1" />
 orthographic [3D projections](https://en.wikipedia.org/wiki/3D_projection) are toggled by this button.  

* <img width="42" height="42" alt="axesGizmo" src="https://github.com/user-attachments/assets/eb3b33b6-6188-4ffb-82c2-24191253bcc1" /> button toggles [Navigation gizmo](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Navigation#3d-axes-navigation-gizmo) (scene XYZ axes visualization)

### Camera views

* <img width="44" height="44" alt="center_icon" src="https://github.com/user-attachments/assets/736a4e52-87c6-4072-95f5-668df4af34d1" />  button will put [selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects) in the middle of the canvas (center, focus on them), shortcut **`C`**.   
* <img width="42" height="42" alt="alignX" src="https://github.com/user-attachments/assets/f4d855c9-171e-4850-a658-30e2a347b927" /> <img width="42" height="42" alt="alignY" src="https://github.com/user-attachments/assets/7228ab9a-914a-42ac-95fb-0dc1805335c0" /> <img width="42" height="42" alt="alignZ" src="https://github.com/user-attachments/assets/f36688d1-2071-40f3-846d-85ace357d96f" /> buttons rotate view, so the corresponding axis looks towards the camera.


### Rotate view 90 degrees

<img width="42" height="42" alt="rotateX" src="https://github.com/user-attachments/assets/cf1d110a-2b34-430a-a31a-f039323d8e8d" />
<img width="42" height="42" alt="rotateY" src="https://github.com/user-attachments/assets/1884e58f-3a88-4e20-a9b3-5e822014c42e" />
<img width="42" height="42" alt="rotateZ" src="https://github.com/user-attachments/assets/9e208359-b1e4-4541-9968-4210b4dcf5e0" /> buttons rotate view by 90 degrees along X, Y, or Z axis.  
    
If the first (toggle)
<img width="42" height="42" alt="cameraView" src="https://github.com/user-attachments/assets/7bee97a3-64e8-414a-ac9a-5be721a7782c" />
 button in this row displays camera, rotation will happen around current viewport axes.   
If it is in the "world" state <img width="36" height="36" alt="world_view" src="https://github.com/user-attachments/assets/fb60b947-7577-462a-82b2-4e33ed6b6a2b" />, the rotation will happen around scene primary axes (reflected by [Navigation gizmo](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Navigation#3d-axes-navigation-gizmo)).   

### Save and load scene state

Buttons 
<img width="42" height="42" alt="sceneSave" src="https://github.com/user-attachments/assets/746cfa6e-55fd-4d95-a487-16fa16be9fb1" />
and 
<img width="42" height="42" alt="sceneLoad" src="https://github.com/user-attachments/assets/656f3227-69f6-454d-b597-1e7b3559ae1b" /> allow to save and load current scene state:   
the camera orientation, time point and state of all **currently present** objects.   

It **does not** load objects itself, you will need to do it yourself (the order of addition is not important).   
If some new objects appeared since the save, their state will not be changed upon loading.   
If some objects are missing, they will be skipped (a warning will be printed in Log window).  

The scene state is saved in [JSON](https://en.wikipedia.org/wiki/JSON) text format,    
hopefully it is self-explanatory and can be edited in text editor.   


### Settings 

<img width="44" height="44" alt="button_settings" src="https://github.com/user-attachments/assets/a2a52e36-78af-4c1a-9323-f3d988869db5" /> button invokes the view settings dialog.  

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
 
 

 



