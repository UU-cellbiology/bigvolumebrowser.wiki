Once you [loaded](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-volumetric-data) some volumetric data,   
new entries should appear in the "Sources" card panel (and in the "All objects").  

As well as with 2D images, you would like them to look "nice" (_Brightness & Contrast -> Auto_ FTW),   
but in the case of 3D data it is a bit more complicated (more parameters).   
Do not despair, let's do things slowly and step by step.   

### Rough initial adjustment

First, let's [select](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Selecting-objects) the loaded volume.  
For now, we assume we use "maximum intensity" [rendering mode](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Sources-(volumes)-render#volume-rendering-modes).   

Now, we will roughly adjust the "Brightness & contrast" (or LUT mapping),   
so we start to see some details of the volume.      
It can be done either by
1) Using the [range slider](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Modifying-objects#range-and-regular-sliders) at the bottom of the "Sources" tab (top red rectangle);   
2) Or in a separate window dialog invoked by shortcut **`S`** (bottom rectangle); 

<img width="734" height="388" alt="volume_adjust" src="https://github.com/user-attachments/assets/0e441e5b-70ce-4417-a097-29c196f93a9b" />

The interface of those sliders can be a bit tricky, [check this page](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Modifying-objects#range-and-regular-sliders).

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

### Volume rendering modes 

Now it is a good time to decide on the rendering mode.  
You can switch between them in the "Sources render" card panel.    
Currently, BVB supports three modes (from left to right):   
"Maximum intensity projection", "Volumetric" (alpha-blending), and "Surface".   

<img width="800" height="342" alt="volume_render_mode" src="https://github.com/user-attachments/assets/a6fe83fe-933f-4a59-b009-355a3095a370" />


For each source, you can select a render style   
in the "Sources render" card panel (Render / Mode buttons).   
Or you can toggle all sources render mode with a shortcut **`O`** (letter).  

In the "Maximum intensity" mode plugin renders the voxel with   
the highest intensity along the view ray (mapping its intensity value   
to color/LUT).   

In the "Volumetric" mode, apart from the color, each voxel   
has opacity (often denoted as **α** alpha). The rendering   
engine travels through a view ray front-to-back and   
"accumulates opacity" (or transparency) along the ray.   
This gives the illusion of depth and transparency.   

In the "Surface" mode, the image is thresholded    
by the value defined by the max knob of the **α** alpha range slider.    
I.e., ray tracing ignores smaller values and   
stops once it reaches the value defined by the threshold.   
You can still use the "LUT" range slider to adjust   
the color of the surface.   


### Fine adjustment

There are additional source display settings,  
which you can expand by clicking on the “three triangles” bar   
(both in the "Sources" tab and in a separate window):   

![expand_brightness](https://github.com/user-attachments/assets/3c4f3e31-6a12-4822-ac7b-84f94dc995cc)

The second slider from the top (marked as **γ**) makes color/LUT mapping non-linear,  
by using a power function instead of linear. It is called [gamma correction](https://en.wikipedia.org/wiki/Gamma_correction).  

This feature can visually enhance the LUT mapping.   
Let's see an example while using "Maximum Intensity Projection" mode.   

![gammaLUT](https://github.com/user-attachments/assets/4e4a04c0-bb80-4af3-a9f0-8203b62d1c83)

This volume already looks much better!   
In principle, for the "Maximum Intensity Projection" mode   
most of the time, you would need only the LUT range and **γ** LUT sliders.   

But in the "Volumetric" mode, the rendering engine takes  
into account each voxel's opacity (**α** alpha value).  

We can map intensity values to opacity independently from the color/LUT,    
using two bottom sliders:   
<img width="526" height="174" alt="alpha_sliders-2" src="https://github.com/user-attachments/assets/ca0528f5-cab9-4f0d-8369-3971ebfa4cc2" />

The top one specifies the min max of mapping of **α** to the intensity value   
and the **γ α** is a separate gamma correction for opacity.   

There is a "sync" checkbox on the left side of those sliders.   
If it is selected, any change in the above LUT/LUT gamma slider will propagate   
to the alpha sliders (but not the other way around).    
It is convenient to keep it on during the initial phase of the rough adjustment
(see the video above about gamma, sliders move together).  

But once it is unselected, LUT/color and opacity mappings can be   
adjusted independently.    

Let's switch to volumetric mode and try to adjust the values   
of opacity:   

![volumetric](https://github.com/user-attachments/assets/24d838c9-39c2-41d3-8593-4bead7371c52)

As you can see, the **α** sliders do not change the color   
of the voxels, but rather adjust their visibility/transparency.   

After switching to volumetric mode, the low-intensity background voxels   
become opaque, so the lower knob of **α** range slider needs to be increased.       

From my experience, for a good visual result, the range of LUT mapping   
should be smaller than the range of **α** (shown in the video).    

But in general, there is no universal recipe for all kinds of data.   
So playing with those sliders and observing the result   
remains the most solid approach.    

### Render lighting modes

You can change the "sources" render lighting using "Light" toggle buttons in the "Sources render" card panel. 
They are handy for the "Volumetric" and especially "Surface" rendering modes.   

### Voxel interpolation mode  

The last property of volumes that can affect rendering is   
intensity interpolation scheme.   
It can be found in the "Sources render" card panel,   
two buttons under the "Voxels" caption.    
They represent two options: nearest-neighbor and trilinear interpolation.   
If you zoom in to a level of individual voxels, you will see   
that the trilinear render is smooth, while the nearest-neighbor is pixelated.   

<img width="633" height="231" alt="intensity interpolation" src="https://github.com/user-attachments/assets/567cdaaa-9143-436b-913c-d5b85d786f42" />

In the case of the BVB plugin, there is no difference  
in the speed or performance between these two options.  
It could be that nearest-neighbor is even slightly slower.   
So in principle, for any smooth and continuous data, 
the trilinear method is preferred.  

Unless you work with intentionally discrete data,   
for example, volumetric segmentation masks.  
In this type of data, "intensities" of voxels 
in a detected subvolume shape/object are all equal   
to the "table" integer number of a detected object.   
In this case, trilinear interpolation will blur (interpolate)    
the boundaries of each mask, resulting in a weird render, see below.    

<img width="611" height="307" alt="segmentation_interpolation" src="https://github.com/user-attachments/assets/f687c3ba-a9c6-43eb-aede-567cc1fe1ee6" />  

Usually, segmentation volumetric data is best   
observed in the "Surface" or "Volumetric" mode with:
* shaded light;
* some "random" colors LUT (like [Glasbey](https://imagej.net/plugins/glasbey)); 
* **α** slider range set to [0, 1].  


