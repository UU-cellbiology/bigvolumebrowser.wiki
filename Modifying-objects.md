This page describes the implementation of the graphic user interface (GUI) used to  
simultaneously modify properties (or parameters) of [multiple selected objects](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects)  in BVB.   

All objects in BVB (volume sources and shapes) have some properties   
that are: 
- specific for their own type (LUT for volumes, surface type for meshes, etc);
- common for all objects (transform, clipping).  

First, depending on what kind of objects are selected,   
BVB tries to deactivate panels that are not relevant.  
 
For example, if there are no shapes (meshes or points) in selection,   
the GUI elements of "Shapes render" subpanel/card are deactivated.   
If there are no volumes, "Sources render" panel buttons are disabled,   
together with the LUT slider in the "Sources" panel.   

If only **one** object is selected, the corresponding GUI elements    
will show the current properties of this object (center coordinates, render type, etc).  

In the case of **multiple** objects, GUI will analyze the list of selection     
properties and if they are different, this element will be   
highlighted as "inconsistent" (with a background of reddish color).   
If they are the same, the element will keep its regular appearance.  

Now, if this "inconsistent" property is changed using GUI,  
the change and new value will be applied to all selected objects   
(making the value of the property "consistent").   

Let's consider this on a simple example of three meshes of Stanford bunnies.  
We will look at their center coordinates XYZ.  
In the beginning, bunny1 has coordinates (0, 0, 0),  
bunny2 (40, 0, 0) and bunny3 (80, 50, 0).    

If we select only one of the bunnies,   
the GUI of "center" will show its coordinates (see video below).  

Now, if we select bunny1 and bunny2, the top slider, corresponding   
to the X coordinate will change the color to red,   
since it is different for both of them.  
While the middle (Y) and bottom (Z) sliders will keep their appearance.  

![modify](https://github.com/user-attachments/assets/0c4c055e-477a-40f2-9681-20d301ceb488)


Selecting all three bunnies will also make the middle (Y) slider red,  
since the Y coordinate of bunny3 is different from bunny1 and bunny2.   

Changing the value of the Y coordinate (by dragging the slider)   
will apply the current slider value to all selected objects,   
resulting in aligning them all along Y axis
(and the slider changing color to normal).   

This kind of logic is applied to all GUI elements:  
other transform parameters, clipping, object appearance, etc.    

It must be added that in the case of sliders with a bounded range  
(in the example above, located on its right side),   
the min max range bounds values are also taken into account when   
the "consistency" status is decided.   

## Range and regular sliders

Many parameters in BVB are modified using   
range (with two knobs, min and max) or regular (single knob) sliders.  
These sliders often have a bounded change range (small numbers  
on the right side):   
<img width="495" height="52" alt="slider_bounds" src="https://github.com/user-attachments/assets/6c16f59e-fc76-478a-ac24-74940e8d9531" />

But using **`Right Mouse button`** click on these numbers,   
you can call a pop-up dialog allowing you to change this bounded range.  
Often, it is convenient to focus on a smaller range.

![range_slider](https://github.com/user-attachments/assets/1f30bd59-b622-4c21-9c72-e3c1bf6ef2aa)

Some extra tricks for the range slider (shown above).   
If you click **`Left Mouse button`** on the middle bar between knobs and hold/drag,   
you can move both min and max knob simultaneously.   
Double-clicking on the bar sets both slider knobs to the bounds limits.   
Double-clicking on the min or max knobs separately sets them to their corresponding limit.     

   

