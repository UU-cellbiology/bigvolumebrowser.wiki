The import of OME-Zarr / N5 / raw HDF5 data in BVB can happen via two backends (libraries reading Zarr):
- [N5 Viewer](https://github.com/saalfeldlab/n5-viewer) that comes with Fiji, or
- [zarr-java](https://github.com/zarr-developers/zarr-java), to use it, you need to activate [OME-Zarr Fiji Java](https://github.com/BioImageTools/ome-zarr-fiji-java) update site. 

To load Zarr, you can just drag and drop the folder into the BVB window or press the <img width="44" height="42" alt="zarr" src="https://github.com/user-attachments/assets/b59acff6-1bc5-4b40-ae66-794097b3fe27" /> button.  
If OME-zarr-fiji-java was installed, the choice dialog will appear:

<img width="448" height="293" alt="Zarr_backend_dialog" src="https://github.com/user-attachments/assets/14958e32-3137-411d-9101-704b886e1d09" />
 
## N5 reader backend

In the case the following window should appear:    

<img width="620" height="451" alt="import_window" src="https://github.com/user-attachments/assets/bd34c9b8-c5f1-4142-abf2-e22e2ba29f50" />  

If you want to load **local** data, you can click **Browse** button and select a folder.  

If you want to load **remote** data, you need to paste the address into the "address" text field and then press "**Detect datasets**" button.  
For example, if you [IDR](https://idr.github.io/ome-ngff-samples/), you can paste this [provided https URL](https://livingobjects.ebi.ac.uk/idr/zarr/v0.4/idr0079A/idr0079_images.zarr).  

As a result, a tree of stored data should be displayed:  

<img width="620" height="454" alt="loaded_tree" src="https://github.com/user-attachments/assets/9a94bbd6-1caa-4399-a258-d0ff620fe062" />  

In this view, you can see separate levels and detected **multiscale** datasets.   
You can select multiple datasets/combinations using **`⇧ Shift`** + <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/2/27/LMB_click.svg">**`Left Mouse button`** or **`⌃ Ctrl`** + <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/2/27/LMB_click.svg">**`Left Mouse button`**,   
and when you press **OK**, they will be loaded to BVB.  

**Opening remote cloud-stored datasets**

To open data via links to S3 (Amazon Web Services) or Google Cloud may require authentication.  
Read more on how to set it up for N5Reader [here](https://github.com/saalfeldlab/n5-viewer#cloud-storage-access).

## OME-zarr-fiji-java reader backend  

In this case, there would be no dialog, and the reader will load all the data from the Zarr.   
If the Zarr has multiple datasets, you can select only the folder/path with the one you want to load.   

**Opening remote cloud-stored datasets**

The OME-Zarr Fiji java plugin sets up "public" authentication itself,
so public datasets should work "out of the box".   


## Live view of Zarr that is being written (experimental) 

If you right-click on the <img width="44" height="42" alt="zarr" src="https://github.com/user-attachments/assets/b59acff6-1bc5-4b40-ae66-794097b3fe27" /> button, an extra menu with options will appear:   

<img width="529" height="129" alt="image" src="https://github.com/user-attachments/assets/0a7df2f8-e89e-4414-97b2-25a3914a7d11" />

This option allows you to look at OME-Zarr file that is in the process of being written.   
For example, if your microscopy acquisition software stores the output in Zarr format.  
The settings will specify how often to check for disk data updates and when to stop updates
(also available via "Stop live updates" menu).   


