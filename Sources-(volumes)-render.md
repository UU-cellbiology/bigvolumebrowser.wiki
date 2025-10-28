Once you [loaded](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-volumetric-data) some volumetric data,   
new entries should appear in the "Sources" card panel (and in the "All objects").  

As well as with 2D images, you would like them to look "nice" (_Brightness & Contrast -> Auto_ FTW),   
but in the case of 3D data it is a bit more complicated (more parameters).   
Do not despair, let's do things slowly and step by step.   

### Rough initial adjustment

First, let's [select](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects) the loaded volume.  

Now, we will roughly adjust the "Brightness & contrast" (or LUT mapping),   
so we start to see some details of the volume.      
It can be done either by
1) Using the range slider at the bottom of the "Sources" tab (top red rectangle);   
2) Or in a separate window dialog invoked by shortcut **`S`** (bottom rectangle); 

<img width="734" height="388" alt="volume_adjust" src="https://github.com/user-attachments/assets/0e441e5b-70ce-4417-a097-29c196f93a9b" />

Both range sliders are synchronized; if you change one, the other one is changed too.   
The difference is that the first one can be "common" for multiple selected sources   
(see [[Modifying objects]] page). So by selecting multiple sources,  
you can modify LUT for multiple volumes.      
While a "brightness and color" window provides a separate slider per source.   

Let's move the upper knob of the range slider until the volume becomes   
visible on the canvas. We want to find an approximate intensity range.   

![rough_intensity](https://github.com/user-attachments/assets/d3a1eed8-7406-4535-9f95-8826e5ed180f)

In the end of the video you can see that the range slider bounds   
(displayed at its right side) got updated by popup menu     
invoked by **`Right Mouse button`** click.   
This is a convenient way to limit the range slider bounds   
to fine-tune its values in GUI.   

We are not done with the intensity mapping yet!   
Later, we will do fine-tuning, but first let's decide  
on the other important matters.

### Selecting volume color or LUT  

For each volume, multiple (synchronized) rectangles specify   
its rendering color or LUT:  
 
<img width="734" height="388" alt="lut_color" src="https://github.com/user-attachments/assets/757177f5-5098-43fb-b9ad-f2161c6fad8a" />

If you **`Left Mouse button`** click on any of them,    
a color selection dialog will appear. The selected color   
will be used to create "a single color LUT".   

The **`Right Mouse button`** click will invoke   
a popup menu where you can select any LUT currently installed in your FIJI.

![lut_selection](https://github.com/user-attachments/assets/46144fba-ed10-4e05-b6e1-6521933199c6)

If a single color is assigned, rectangles will be filled with the color.  
(shown at the beginning of the video above)  
If LUT is assigned, its values are rendered inside the rectangles as a gradient.   
(shown at the end of the video above)    

### Volume rendering mode  

Now it is a good time to decide on the rendering mode.   
Currently, BVB supports two modes: "Maximum intensity projection"
and "Volumetric" (alpha-blending).   

<img width="763" height="281" alt="render_style" src="https://github.com/user-attachments/assets/2273a416-e0b1-4051-a973-4874b376a9b1" />

For each source, you can select a render style   
in the "Sources render" card panel (Render buttons).   
Or you can toggle all sources render mode with a shortcut **`O`** (letter). 



