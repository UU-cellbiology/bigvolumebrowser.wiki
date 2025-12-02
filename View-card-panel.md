The "View" card panel has three elements.

The toggle button 
<img width="44" height="44" alt="button_bounding_box" src="https://github.com/user-attachments/assets/26dff539-4bee-4c0e-acdf-cfd8aa2adc30" /> switches on/off the visibility of bounding boxes around objects.  
The color of boxes is defined as the inverted canvas background color. 

The middle toggle button switches between   
<img width="44" height="44" alt="button_proj_perspective" src="https://github.com/user-attachments/assets/d1234bfa-2d28-4489-8063-2518553513a1" /> perspective and    
<img width="44" height="44" alt="button_proj_ortho" src="https://github.com/user-attachments/assets/f362bbde-93cb-49e1-88db-5d244b6cbfe1" />
 orthographic [3D projection](https://en.wikipedia.org/wiki/3D_projection) views.




The last button <img width="44" height="44" alt="button_settings" src="https://github.com/user-attachments/assets/a2a52e36-78af-4c1a-9323-f3d988869db5" /> invokes the view settings dialog.   

### Settings 

**Background color** specifies 3D canvas background color. 

Hopefully, **Show scale bar/MultiBox**, **Highlight selected objects**, **Highlight color** options are self-explanatory.   

**Transform animation duration (ms)** corresponds to the transform during [focusing on selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Navigation#centering-view-on-selected-objects).  
**Screen fraction on zoom/focus** is related to the same process.  
It specifies what fraction of the screen (canvas) the focused object will occupy at the end of the centering/focus.   
**Focus on loaded objects** will auto-zoom to anything new loaded to BVB.   

**Show random shader on startup** option is responsible for the random animation at the start of BVB.   
Apart from trying to liven things up a bit, it serves the purpose of testing   
if the basics of OpenGL work in general. Useful for troubleshooting.  

**LLS deskew angle (degrees)** specifies the applied "shear" angle while [loading skewed datasets](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-volumetric-data#loading-skewed-lattice-light-sheet-data).
 
 

 



