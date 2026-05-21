The import of OME-Zarr / N5 / raw HDF5 data happens via [N5 Viewer](https://github.com/saalfeldlab/n5-viewer) plugin.  

Upon pressing the <img width="44" height="42" alt="zarr" src="https://github.com/user-attachments/assets/b59acff6-1bc5-4b40-ae66-794097b3fe27" /> button, a following window should appear:    

<img width="620" height="451" alt="import_window" src="https://github.com/user-attachments/assets/bd34c9b8-c5f1-4142-abf2-e22e2ba29f50" />  

If you want to load **local** data, you can click **Browse** button and select a folder.  

If you want to load **remote** data, you need to paste the address to the "address" text field and then press "**Detect datasets**" button.  
For example, if you [IDR](https://idr.github.io/ome-ngff-samples/), you can paste this [provided https URL](https://livingobjects.ebi.ac.uk/idr/zarr/v0.4/idr0079A/idr0079_images.zarr).  

As a result, a tree of stored data should be displayed:  

<img width="620" height="454" alt="loaded_tree" src="https://github.com/user-attachments/assets/9a94bbd6-1caa-4399-a258-d0ff620fe062" />  

In this view, you can see separate levels and detected **multiscale** datasets.   
You can select multiple datasets/combinations using **`⇧ Shift`** + <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/2/27/LMB_click.svg">**`Left Mouse button`** or **`⌃ Ctrl`** + <img width="10" src="https://upload.wikimedia.org/wikipedia/commons/2/27/LMB_click.svg">**`Left Mouse button`**,   
and when you press **OK**, they will be loaded to BVB.  

### OME Zarr versions

Since it is a format in development, things are a bit messy and nothing is guaranteed.  
Right now, as of May 2026, the default FIJI installation will provide libraries that support OME Zarr 0.4 and below.  

If you try to open version 0.5, the plugin will give a `"No container exists at ..."` error.

If you want to open 0.5 versions, you need [to install](https://github.com/BioImageTools/ome-zarr-fiji-java#availability) the new [OME-ZARR-fiji-java plugin](https://github.com/BioImageTools/ome-zarr-fiji-java#availability)   
(by enabling the Fiji update site [OME-Zarr-PREVIEW](https://sites.imagej.net/OME-Zarr-PREVIEW/) in the `Help -> Update -> Manage Update Sites`).

### Opening remote cloud-stored datasets

To open data via links to  S3 (Amazon Web Services) or Google Cloud may require authentication.  
Read more on how to set it up [here](https://github.com/saalfeldlab/n5-viewer#cloud-storage-access).


