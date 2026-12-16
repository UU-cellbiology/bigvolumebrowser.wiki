After installation, a new menu _Plugins-> BigVolumeBrowser X.X.X_ should appear in your Fiji.  
You can also start typing its name in the FIJI's [Search bar](https://imagej.net/learn/#the-search-bar).  

Once you run it, a new BVB window should appear.  

<img width="691" height="573" alt="bvb_window" src="https://github.com/user-attachments/assets/c71d9180-0747-4ca8-9dbb-c8411362fac0" />



The larger left panel is the 3D canvas, which should show  
some random animation (it can be switched off in [view settings](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/View-card-panel#settings)).  
The panel on the right is the main control panel (cards panel).  
It has many subpanels (cards) that could be collapsed or opened.    
To hide cards panel, use [shortcut](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Shortcuts) **`⌃ Ctrl`** + **`P`**, to show it, just **`P`**.   

When starting BVB for the first time on a new PC,  
it will automatically open [[3D rendering parameters]] dialog (shortcut **`F10`**).

> **NB:** As with everything 3D, the BVB uses a GPU to render things.  
> The amount of loaded data (volumes/shapes) that it can handle  
> will depend on the GPU card memory. So for "heavy load duty" applications  
> a card with a large amount of GPU memory is recommended.  
> You need to set available GPU memory in [[3D rendering parameters]].  

To add data files, you can just drag and drop them into the BVB window, and they will be loaded  
(volumes in BioFormats or BDV XML, meshes, csv of point clouds, Zarr folders and URLs etc).  

Or you can use panels.   
In "Add volumes" subpanel, you can [[load volumetric data]] (sources)   
and "Add shapes" panel loads [point clouds](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-point-cloud-data) and [meshes](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-meshes) (shapes). 

Once some 3D data is loaded, it should appear in the "All objects" tree view.  
Now it is a good time to check how to use [[Navigation]].  
Then we advise going through the [[Selecting objects]] and [[Modifying objects]] concepts.
  
For more info on volumetric data rendering, please refer to [[Sources (volumes) render]].   

Geometric data appearance can be tweaked in [[Shapes render]].  

Both sources and shapes can be [clipped](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Clipping-objects) and [transformed](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Transform-objects).   

Finally, using [[Animation panel]] you can create a visualization movie highlighting your 3D data and render the result.   

Good luck with your data exploration!
