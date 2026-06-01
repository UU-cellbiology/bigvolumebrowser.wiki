Loading of volumetric data (multi-channel 3D + optional timelapse)   
can be done in the "Add volumes" panel.     
Depending on the data type, you can use buttons:   
- <img width="44" height="42" alt="button_bioformats" src="https://github.com/user-attachments/assets/42064777-0b07-4cc5-8a05-638e4f197877" /> to load TIF or [Bio-Formats](https://bio-formats.readthedocs.io/en/v8.3.0/supported-formats.html) supported file formats (CZI, LIF, STK, etc);
- <img width="44" height="42" alt="button_Fiji" src="https://github.com/user-attachments/assets/4feec292-d020-4f85-b898-a3e64baa71f6" /> to load dataset currently opened in Fiji (it works with virtual stacks too);
- <img width="44" height="42" alt="button_BDV" src="https://github.com/user-attachments/assets/c7cd7cd1-5485-425b-873c-db712242589e" /> to load [custom XML/HDF5](https://imagej.net/plugins/bdv/#multi-view-data-converted-to-xmlhdf5) BDV dataset or [XML made for Imaris](https://forum.image.sc/t/bdv-imaris-files/90715/3?u=ekatrukha) format;
- <img width="44" height="42" alt="zarr" src="https://github.com/user-attachments/assets/a84ea250-fa05-4b84-8525-916b4ad0303c" /> to load [OME-Zarr](https://www.eurobioimaging.eu/image-data-services/tool-development/ome-zarr-tools/) / [N5](https://github.com/saalfeldlab/n5) / (raw)HDF5 as separate levels or as multiscale views. [Read more here](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-OME%E2%80%90Zarr-N5-locally-and-remotely).
  

Currently, 8-, 16-, and 32-bit images are supported. 

If the loading is successful, a new render should appear on the 3D canvas  
and a corresponding new entry in the "Sources" and "All objects" panels.   

In the case of multi-channel data, each channel is treated as a separate source/object.   

In the case of timelapse data, a time slider should appear at the bottom of 3D canvas.  
Timepoints can be changed using shortcuts **`N`** and **`M`** (or **`[`** and **`]`**).  

Additionally, you can load skewed (lattice) light sheet data (from [LLS7](https://www.zeiss.com/microscopy/en/products/light-microscopes/light-sheet-microscopes/lattice-lightsheet-7.html) or custom setups (Snouty, OPM, etc))   
and they will be deskewed "on the fly", [see below](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-volumetric-data#loading-skewed-lattice-light-sheet-data).

At the current moment, BVB can load and work only with 10-12 volumetric sources simultaneously.   
The exact amount is defined by your GPU. But this limit should be [fixed soon](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Improvements#high-priority).   

To see how one can adjust volume appearance/rendering,  
please refer to [[Sources (volumes) render]] page.

## Loading large files

When working with TIF/Bio-Formats data, BVB will try to lazy-load everything to GPU/RAM.   
In this context, "lazy" means that it will read parts of the volume from disk     
in "chunks", 3D sub-blocks. As soon as a "chunk" is loaded, it will be displayed on the 3D canvas.  
So visually, the volume will appear "block" by "block" (especially if it is large).   

In case when the dataset size exceeds the size of the RAM,    
only some fraction of the data will be shown (loaded "chunks").     

One solution to this problem is to increase available GPU memory in [[3D rendering parameters]],   
but it can still not be enough (buy better GPU? hehe).

To work with "larger than RAM" datasets, it is recommended   
to convert them to a pyramidal (multi-scale, multi-resolution) format   
(many commercial 3D programs do exactly that before loading).   

Using this kind of format allows loading only blocks of resolution   
that fits the current view, eliminating RAM load.


Our suggestion is to use [BDV](https://imagej.net/plugins/bdv/) XML/HDF5 format.   
Here are short instructions on how to do it.   

1) Open your file in [FIJI](https://fiji.sc/) as a _Virtual stack_. 
* If opening regular TIFFs, use _File->Import->TIFF Virtual Stack_ command.
* If opening proprietary files using [BioFormat Importer](https://bio-formats.readthedocs.io/en/stable/users/imagej/load-images.html#using-bio-formats-to-load-images-into-imagej), make sure to select "_Use virtual stack_" checkbox.
2) Run the following command: _Plugins->BigDataViewer->Export Current Image as XML/HDF5_. Usually, default settings are fine.  
In the _Export path_ box choose a destination folder and file name of the converted dataset. Click _OK_.
3) It will usually take some time to export the data, follow the _Log_ window update. 
4) Once "done" is displayed in the _Log_ window, the export is finished and you can open the created   
XML file in BVB using the last button.  

You can also [make an XML](https://forum.image.sc/t/bdv-imaris-files/90715/3) from Imaris file.

Other multi-resolution formats (Zarr, n5, etc) can be explored in BVB via **[MoBIE](https://mobie.github.io/)**.   
BVB works as one of its 3D viewers with full functionality (animation, mesh loading, etc).    


Direct opening of some multi-resolution formats (OME-Zarr) is [supported now](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-OME%E2%80%90Zarr-N5-locally-and-remotely).     
 

## Loading skewed (lattice) light sheet data

You can load and "on-the-fly" deskew data coming from (lattice) light sheet systems.
Just load non-deskewed data as usual (see above) and go to Transform card panel  
and set the angle to the desired value in the ["Deskew" tab](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Transform-objects#deskew-tab).     
It is assumed that the data is skewed (sheared) in the YZ direction.   
Keep in mind that the plugin reads and applies voxel sizes from the data 
(you can change it using "Scale" tab of Transform panel).
It is assumed that the voxel depth (Z size) corresponds to the displacement 
along "unskewed" Z-axis (i.e., stage or sheet displacement, _not_ perpendicular to slices).

## Voxel positioning 

The rendering of a single voxel with integer coordinates `(i,j,k)` in continuous 3D render space   
happens under the assumption that the center of the voxel is exactly at `(i,j,k)`   
and it spans from `(i - 0.5*x_voxel_size, j - 0.5*y_voxel_size, k - 0.5*z_voxel_size)`   
to `(i + 0.5*x_voxel_size, j + 0.5*y_voxel_size, k + 0.5*z_voxel_size)`.  

So the dataset of 10 voxels with a size of 1 will span from -0.5 to 9.5.   

For different viewpoints and general discussion on this matter, you can read [this thread](https://imagesc.zulipchat.com/#narrow/channel/327238-Fiji/topic/Voxel.20position.20with.20respect.20to.20coordinates.20origin/with/512551228).   

## How does BVB works with multi-resolution data?  
Let's assume you have 10000 x 10000 x 10000 voxels volume (10000<sup>3</sup>, **2 Tb**)   
and you want to have a whole volume overview image.  
  
But your screen resolution in pixels is around 2000 x 1000.   
Even if you load the whole volume into memory and render it, at this screen resolution,  
the original volume voxels will be binned 10 times, so there is no real need for that.    
Multi-resolution pyramidal formats create downsampled copies 
of the original data (1000<sup>3</sup>, 100<sup>3</sup>) and   
split it into "chunks" of data (3D cubes/subblocks).   
At the stage of rendering, depending on the current view,   
BVB will load to GPU/RAM only the visible parts at the optimal resolution.   

If you are looking at the whole volume, it makes sense to load only the 10x rescaled   
resolution pyramid level 1000<sup>3</sup>, which would be just **2 Gb**.  
The loss in the quality of the final render picture will be negligible, but we save _a lot_ of RAM.   
 
Now, assume that you zoom in on some part of the volume, its corner,   
and want to see it in full detail with original voxels.   
Again, there is no need to load the whole 10000<sup>3</sup> dataset,   
since what will fit in the screen/zoomed view would be only ~1000<sup>3</sup> "chunk"   
(some 3D sub-block) of the original full-resolution data (again, just **2 Gb**).   
The BVB will then unload the previous "coarse" level from the memory,    
and the 3D chunk of this local, currently visible part at the original resolution will be (lazy) loaded.   
In summary, if the data is prepared in a multi-resolution "chunked" format,     
the GPU/RAM size stops being a bottleneck, rather the speed of loading/unloading.   

All of this is possible since BVB runs on top of [BVV = BigVolumeViewer](https://forum.image.sc/t/bigvolumeviewer-tech-demo/12104) . 