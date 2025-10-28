Loading of volumetric data (multi-channel 3D + optional timelapse)   
can be done in the "Add volumes" panel.     
Depending on the data type, you can use buttons:   
- <img width="44" height="42" alt="button_bioformats" src="https://github.com/user-attachments/assets/42064777-0b07-4cc5-8a05-638e4f197877" /> to load TIF or [Bio-Formats](https://bio-formats.readthedocs.io/en/v8.3.0/supported-formats.html) supported file formats (CZI, LIF, STK, etc);
- <img width="44" height="42" alt="button_Fiji" src="https://github.com/user-attachments/assets/4feec292-d020-4f85-b898-a3e64baa71f6" /> to load dataset currently opened in Fiji;
- <img width="44" height="42" alt="button_BDV" src="https://github.com/user-attachments/assets/c7cd7cd1-5485-425b-873c-db712242589e" /> to load [custom XML/HDF5](https://imagej.net/plugins/bdv/#multi-view-data-converted-to-xmlhdf5) BDV dataset or [XML made for Imaris](https://forum.image.sc/t/bdv-imaris-files/90715/3?u=ekatrukha) format.   

Right now, only 8-bit and 16-bit images are supported. 

If the loading is successful, a new render should appear on the 3D canvas  
and a corresponding new entry in the "Sources" and "All objects" panels.   

In the case of multi-channel data, each channel is treated   
as a separate source/object.   

In the case of timelapse data, a time slider should appear   
at the bottom of 3D canvas. Timepoints can be changed    
using shortcuts **`N`** and **`M`** (or **`[`** and **`]`**) .

At the current moment, BVB can load and work only with 6-10 sources simultaneously.   
The exact amount is defined by your GPU. But this limit should be [fixed soon](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Improvements#high-priority).   

To see how one can adjust volume appearance/rendering,   
please refer to [[Sources (volumes) render]] page.

## Loading large files

When working with TIF/Bio-Formats data, BVB will try   
to load everything to GPU/RAM, whose size could be less than   
the dataset.   
In this case, only some fraction of the data will be shown.    

To work with "larger than RAM" datasets, it is recommended   
to convert them to a pyramidal format   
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
4) Once "done" is displayed in the _Log_ window, the export is finished and you can open created   
XML file in BVB using the last button.


