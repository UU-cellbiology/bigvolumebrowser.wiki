Loading point cloud data happens via the <img width="44" height="44" alt="button_pointcloud" src="https://github.com/user-attachments/assets/d150f9a6-1d40-4fa5-b551-d685b4689d9e" /> button on the "Add shapes" card panel.  

BVB can work with any spatial dots or markers, [SMLM](https://en.wikipedia.org/wiki/Photoactivated_localization_microscopy) points, [lidar scanning](https://en.wikipedia.org/wiki/LAS_file_format), or even [Gaussian splatting](https://superspl.at/) data.

Supported formats:  
* any plain delimiter-separated text format (TXT, CSV, etc);
* [LAS/LAZ](https://en.wikipedia.org/wiki/LAS_file_format) lidar point cloud data;
* Gaussian splatting data in [PLY](https://support.chaos.com/hc/en-us/articles/40500592119441-Understanding-the-Gaussian-Splat-PLY-formats) format.

The loading happens via an invoked wizard window:   
<img width="719" height="358" alt="pointcloud_import_ini" src="https://github.com/user-attachments/assets/3405347c-988e-4fe3-95ed-6f6a57fcc5c0" />  

First, you would need to select the location of the imported file   
using **Select file...** button at the top-right.   

In case you want to load LAS/LAZ or PLY format file, this is it; just click **OK**.

In case of a text file, the wizard will analyze/parse the provided file and show the result  
in the status string below the filename   
and update the "table preview" at the lower part of the window.   

In the beginning, the button **OK** is deactivated, which means   
that the dialog's file parsing parameters do not meet minimum import requirements.   

When you configure/specify/change parsing parameters,  
the window/status gets interactively updated.  

The very minimum requirements are that the **Separator**   
selection is configured properly, so columns are detected   
and at least two of the XYZ coordinate columns are assigned.  

The rest of the parameters are optional and can be kept at "NA" value.  
But of course, you should configure them properly for your data.   

So start with the **Separator** drop-down list and make sure   
that the table view shows multiple columns.    

In case the text file has a first header row, mark **Has header?** checkbox   
(column names will be parsed and table view updated).    

In the **Coords** row select columns containing **X**, **Y**, **Z** and **T** (time).  
For the time column, check below **Import time data** paragraph.   
If you do not have time, just keep the value at "NA".   
The same with XYZ, in principle, only 2 coordinates are required   
(the missing coordinate values will become zeros).    

You can map the same text file columns to different parameters,   
it is not forbidden (but wizard should give a warning in the status line).   

The drop-down selection **Units** offers three choices (milli, micro, nano).   
It is assumed that the default BVB world coordinates are in "micro" units.   
If you choose "milli", a correction factor of 10<sup>3</sup> will be applied,   
and for "nano" it is 10<sup>-3</sup>.   

If your data contains the sizes of points, you can map them   
using the corresponding **SizeX/Y/Z** drop-down menus.   
> **NB:** Since right now BVB cannot render points of anisotropic shapes,   
> the final point size would be an average of SizeX/Y/Z values, whatever is provided.  

You can also specify what kind of point size is provided   
in the **Size is** combo box. The choice of "radius" will multiply   
imported values by 2.0, the "SD" by 6.0, while "diameter" keeps it unchanged.  
The point size is assumed to be in the same units as coordinates.   

The last drop-down option is **Property**, it can be any numerical value.  
Later, after loading the data, you can map point colors or opacity to it.   
  
Once you press **OK**, a new small dialog will appear:   
<img width="200" height="198" alt="pointcloud_spot_render" src="https://github.com/user-attachments/assets/f1a60a48-198b-449b-ba87-43cc26552d8c" />  

It allows setting particle cloud (spots) rendering parameters (which could be adjusted later).  
**Spot size** field will appear only if no data on size was assigned.  

Additionally, if **Data cleanup** checkbox is selected,   
a mild filtering can be performed (see below). 

Once the parsing starts, its progress is displayed   
in the FIJI's progress bar.   

If any of the parsed columns have _NaN_ (Not-A-Number)    
or _Infinity_ values, this spot will be skipped.   

Once loaded, spots will appear in the "Shapes" and "All objects" card panels.   
The render parameters can be adjusted in the [[Shapes render]] panel.   

### Import time data 

By design, in the current implementation of the BVB plugin   
(as well as in BDV and BVV, it is based on)  
the timepoints can be only zero or positive integer values.   

So the column with time data will be parsed/imported in a very specific way.   
Basically, BVB will calculate all unique values   
and sort them in ascending order.   

The minimum time value will become BVB frame 0,   
the next one frame 1, the next frame 2, etc.  
So if your "time" column, for example, contains values   
```md
        Time
spot1   0.2
spot2   0.3
spot3   0.35
spot4   0.35
spot5   0.4
``` 

it will be loaded as 
```md
        TimePoint BVB
spot1   0
spot2   1
spot3   2
spot4   2
spot5   3
``` 
At the moment, it is a working compromise covering a relatively large number of user cases,  
but feel free to reach out if you have other ideas.  

### Data cleanup

The general idea behind this function is to be able    
to load "dirty" data, cleaning it up inside the plugin.   
By "dirty" I mean an output from some SMLM plugins, for example,   
when you have some amount of ridiculous outlier values.  

The "cleanup" allows for filtering out lower and higher percentiles   
in each of the selected imported parameters (columns).   

If activated, another extra dialog appears during import:   
<img width="220" height="206" alt="cleanup dialog" src="https://github.com/user-attachments/assets/2c594896-c5d8-4483-90c5-0439fc0b1dcb" />

Here, you can choose which parameters to filter   
and what the cut-off percentile values would be.   

It is recommended to save the filtered output,   
so you do not have to do it again (since filtering   
of large datasets can take some time).    

Of course, you can always code your own much better    
filtering routine in any language, 
but this one is quick and hopefully useful.   

### Gaussian splatting data

Import and rendering of splats in PLY format is experimental.    
For now, Gaussians are not imported and rendered properly.   
They are not anisotropic; they have a single fixed radius,   
so rendering looks a bit wrong.   
If you want this to work properly, please reach out!     
For the best rendering result, switch to ALPHA_over mode in [transparency](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Shapes-render#transparency) settings,   
and activate [spots depth sorting](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Shapes-render#sort-spots-in-alpha-mode).
   

