To change the properties of the loaded objects (volumes and shapes),   
first they need to be selected.   

You can select one or multiple objects using either "Sources", "Shapes", "All objects" panels   
or using 3D rendering canvas.  

All visible objects can be selected on the canvas using **`⌃ Ctrl`** + **`A`** shortcut.   

If the display of bounding boxes is activated, 
the outline of the selected objects' bounding boxes become highlighted.  

Once selected, you can quickly [focus on them](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Navigation#centering-view-on-selected-objects).

### Selecting using panels 

Loaded volumes appear in the "Sources" panel.  
Loaded volumes appear in the "Shapes" panel.  
All loaded objects are shown in the "All objects" panel (surprise!).  

You can select objects in these panels using **`Left Mouse button`**.    
**`⇧ Shift`** + **`Left Mouse button`** adds object to selection.   
**`⌃ Ctrl`** + **`Left Mouse button`** toggles object selection.   

![selection_panels](https://github.com/user-attachments/assets/dc4e8226-01ae-45da-b2d8-09daf79dfb7d)


The important thing is that the selections are synchronized,   
so if you selected something in "Sources" (or "Shapes"),   
it would also become selected in "All objects"   
and vice versa.   

Clicking **`Right Mouse button`** removes all selections  
(on each of the three panels independently).  

**`⌃ Ctrl`** + **`A`** selects all objects.  

### Selecting using 3D canvas   
You can select an object rendered on the 3D canvas   
by positioning the mouse cursor on top of it and pressing shortcut **`E`**.  
It will select a single object.   
**`⇧ Shift`** + **`E`** adds object to selection.  
**`⌃ Ctrl`** + **`E`** toggles object selection. 

![selection_canvas3D](https://github.com/user-attachments/assets/f2d0debf-387c-4c37-8f59-f0392c0b6568)


If there are multiple objects positioned along the mouse click ray in 3D space,    
**`E`** will select the closest to the camera.  
The same applies to **`⌃ Ctrl`** + **`E`**, which toggles the selection of the closest object.   
**`⇧ Shift`** + **`E`** is going to add (again) the closest to the camera   
object _that is not currently selected_.    
If you "click" shortcut **`E`** in an empty space, the selection is going to be cleared.   
And one more reminder, **`⌃ Ctrl`** + **`A`** select all visible objects.   

