Depending on the imported data, [loaded spots](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-point-cloud-(or-SMLM-data)) (or point cloud or SMLM data)  
can have assigned sizes, property and/or time component.   

Spots render properties can be changed in the "Shapes render" card panel,   
under the "Spots" tab. This tab, in turn, has multiple tabs.  

In principle, each spot is rendered as a circle (or a square)  
of a specified diameter (size), facing the camera.   

## Shape tab

In this tab you can change spots **Color** (including transparency in **Alpha** channel).  

If no information on the individual spot sizes was provided during import (all spots have the same size),   
you can change the common **Spot size**.  
Otherwise, you can scale all spots by a specific factor using **Scale** field.  
You can select the **Shape** of spots: round or square.   
And the shape form: filled, outline, or Gaussian.   

## Spots transparency    

Point clouds in BVB can be rendered as either opaque or transparent objects, depending on your settings.   

A point cloud is rendered as **transparent** if: 
* The spots are rendered with a Gaussian shape.
* The color's alpha value is less than 1.
* Opacity mapping is enabled in the Opacity tab (see below).

To fine-tune transparency parameters, refer to the [wOIT decay settings](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Shapes-render#weighted-oit-depth-decay).  
For **opaque** rendering, additional controls can be configured in the Spots Shading tab (described in the next section).

## Spots shading   
These settings only take effect if the spots are considered **opaque** (see above).   
The "**Shading**" drop-down box has three settings: "None", "Individual" and "EDL".    
* "None" mode, spots are rendered as flat discs.  
* "Individual" mode, spots are rendered as spheres with individual shaded lighting upon them.  
* "EDL" mode ([Eye Dome Lighting](https://docs.pyvista.org/examples/02-plot/edl.html)), spots are spheres with "global" light cast on their cumulative depth.  
Here is an illustrative comparison of these modes using a relatively sparse point cloud:  

<img width="862" height="265" alt="sparse_spots" src="https://github.com/user-attachments/assets/2b5d4930-1022-4a9b-9867-59dec4a245ed" />

The "**EDL**" mode is a shading technique designed to improve depth perception 
for the point cloud data.   
It is possible to adjust the "length" of the shade (**Radius** field) and its **Strength**.   
This shading works very well to improve depth perception for the dense point clouds   
(like 3D SMLM data or lidar data or Gaussian splatting). As an illustration,   
here is a render in three modes of a dense SMLM point cloud, color coded along Y axis:   
  
<img width="748" height="164" alt="dense_cloud" src="https://github.com/user-attachments/assets/8c05cb92-c11c-4ab4-8017-1998d7d0b87a" />  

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

In addition, there is an extra field at the top   
that defines an "extra opacity" coefficient. 
Opacities of all spots will be pre-multiplied by this factor.   
It allows adjusting the overall spots' transparency/opacity.  

## Performance    

For the tested performance, point cloud render runs smoothly on a regular laptop GPU       
rendering a cloud of ~10 M points.   
In my experience, larger datasets require a dedicated GPU   
with larger memory capacity. 


## Rendering SMLM data    

In principle, there are different ways to render SMLM data, including your own.   
I would advise playing with the settings described above to achieve a nice result  
(render as opaque or translucent points, etc).    
Recently, I prefer opaque rendering with EDL lighting.

This paragraph focused on achieving a render closest to the "classic" transparent Gaussian rendering    
as it was originally proposed in [this 2006 paper](https://www.science.org/doi/10.1126/science.1127344).    
I.e., each localization (molecule) is rendered as a Gaussian with:
- the standard deviation equal to the localization precision;
- centered at the located position;
- consistently normalized so that the integral over its space is equal to 1 (or a constant).  

When you are [importing localizations](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-point-cloud-(or-SMLM-data)), make sure  
that you've set up "**Units**" field correctly. Default BVB units are microns,   
so if your localization table is in nanometers, they would be converted (multiplied by 10<sup>3</sup>).    

As a spot's size parameter, I suppose you will provide localization precision.    
Then make sure that the field "**Size is**" is equal to SD (standard deviation).  
The spot's size becomes 6*SD in micrometers; this would be   
the final size that BVB operates (displayed in the GUI).   

Now it is important to set the **Shape** property to "Round"   
and **Render** to "Gauss" values (in the "Shape" tab).    

Given the spot size (diameter) of _D_, BVB will render a Gaussian with SD of _D_/6,   
i.e. 99.7% of "intensity" inside the spot. 
So specifying "**Size is**" field will take care of that.   

The next thing is to map opacity to "Size" (in "Opacity" tab described above)  
parameter.   
If we want to normalize the integral of the Gaussian by the spot size,    
we need to set the gamma slider of opacity mapping to the value of minus 3.   
Basically, the gamma should be normalized to the "volume" of the spot,    
specified by its size, specified by the localization precision.     

This factor will greatly increase absolute opacity, so we will need to "tone it down" a bit.    
For that, set the "Extra opacity coefficient" value to 0.001.   
Or you can tweak [wOIT decay settings](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Shapes-render#weighted-oit-depth-decay).

Additionally, you can "filter out" spots with bad localization   
precision using the mapping range slider (in the "Opacity" tab).   
The reasonable top (right) value of the slider is in the range   
of 0.3 and 0.6 um, corresponding to a localization precision of 50 to 100 nanometers.   

![SMLM_render](https://github.com/user-attachments/assets/2b1b832d-0859-4bbf-8e6c-af197aacd551)

