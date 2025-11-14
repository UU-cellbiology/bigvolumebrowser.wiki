Depending on the imported data, [loaded spots](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-point-cloud-(or-SMLM-data)) (or point cloud or SMLM data)  
can have assigned sizes, property and/or time component.   

Spots render properties can be changed in the "Shapes render" card panel,   
under the "Spots" tab. This tab, in turn, has multiple tabs.  

In principle, each spot is rendered as a circle (or a square)  
of a specified diameter (size), facing the camera.   

## Shape tab

In this tab you can change spots **Color** (including transparency in **Alpha** channel).  

If no information on the individual spot sizes  
was provided during import, you can change the common **Spot size**.  
Otherwise, you can scale all spots by a specific factor **Size scale**.  
You can select the **Shape** of spots: round or square.   
And their **Render** type: filled, outline, or Gaussian.   

## Colorcode tab   

Here you can override the color of the spots by   
mapping LUT (lookup-table) to some of the spots' properties.  
The **Color Mapping** dropbox selects this mapping property;   
it can be XYZ coordinate, size (if present), or property (if present).  
 
By clicking on **Lookup table** icon, you can choose the LUT   
for the color mapping (among those installed in your FIJI).  
The checkbox **Inv** inverts the order of the lookup table.   

![spots_colorcode](https://github.com/user-attachments/assets/8454924a-9004-4d42-a727-00a837aa8f75)

The [range slider](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Modifying-objects#range-and-regular-sliders) (with two knobs) defines the LUT mapping interval (range)  
for each of the chosen parameters.   
A (single knob) slider specifies a gamma correction factor to the mapping.   
The button with red X <img width="38" height="38" alt="button_X_single" src="https://github.com/user-attachments/assets/d5dc0555-95b0-4d9a-8a88-8916ee8ffb5a" /> resets the range and gamma to default values.   

## Opacity tab   

Similar to mapping a color to one of the spots' properties,   
you can independently map opacity.
The **α mapping** dropbox defines the parameter,   
the **Inv** checkbox inverts the mapping.   
The [range slider](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Modifying-objects#range-and-regular-sliders) and gamma slider at the bottom   
define the mapping interval/range and gamma correction.    

In addition, there is an extra slider at the top   
that defines an "extra opacity" coefficient. 
Opacities of all spots will be pre-multiplied by this factor.   
It allows adjusting the overall spots' transparency/opacity.  

## Rendering SMLM data    

In principle, there are different ways to render SMLM data, including your own.   
You can play with the settings described above to achieve a nice result  
(render as opaque or translucent points, etc).    
This paragraph focused on achieving a render closest to the "classic" Gaussian rendering    
as it was originally proposed in [this 2006 paper](https://www.science.org/doi/10.1126/science.1127344).    
I.e., each localization (molecule) is rendered as a Gaussian with:
- the standard deviation equal to the localization precision;
- centered at located position;
- consistently normalized so that the integral over its space is equal to 1 (or a constant).  

When you are [importing localizations](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-point-cloud-(or-SMLM-data)), make sure  
that you've set up "**Units**" field correctly. Default BVB units are microns,   
so if your localization table is in nanometers, they would be converted.    

As a spots' size parameter, I suppose you will provide localization precision.    
Then make sure that the field "**Size is**" is equal to SD (standard deviation).  
The spot's size becomes 6*SD in micrometers, this would be   
the size that BVB operates (displayed in GUI).   

Now it is important to set spots **Shape** property to "Round"   
and **Render** to "Gauss" values (in the "Shape" tab).    

Given the spot size (diameter) of _D_, BVB will render a Gaussian with SD of _D_/6,   
i.e. 99.7% of "intensity" inside the spot.    

The next thing is to map opacity to "Size" (in "Opacity" tab described above)  
parameter and check "Inv" checkbox.   
I.e. spots with a larger size (low localization precision)  
should have a smaller opacity.   
I also recommend setting the gamma slider of opacity mapping at 0.33,   
i.e. the opacity would be proportional to the volume of the Gaussian.   

It can happen that even after following these instructions, 
the rendered picture still looks saturated. 

To "tone it down" you can use the "Extra opacity coefficient" slider   
at the top of the "Opacity" tab. Or scale down all point sizes using   
**Size scale** field in the "Shape" tab.  

![spots_SMLM](https://github.com/user-attachments/assets/bf4c5272-2d9f-4fc2-b1a2-dc3473a2b9c0)   

Additionally, you can "filter out" spots with bad localization   
precision using the mapping range slider (in the "Opacity" tab).  

## Limitations    

For the tested performance, it runs smoothly on a regular laptop    
rendering a cloud of ~10 M points.   
It is possible that larger datasets are going to need a bigger/faster GPU or  
maybe code optimization (then send some data!).  

The maximum rendered diameter of an individual spot on the 3D canvas   
(in screen pixels) is limited/clamped to the OpenGL implementation of your GPU. 
  
Usually, it is somewhere around 60 pixels.   
It manifests itself if you zoom in on some spot   
and at some point, it stops becoming larger.  

Usually, it is not a bottleneck, but if it is,
please, file an [issue](https://github.com/UU-cellbiology/bigvolumebrowser/issues). 





