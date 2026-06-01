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

All of this is possible since BVB runs on top of [BVV = BigVolumeViewer](https://forum.image.sc/t/bigvolumeviewer-tech-demo/12104).   

Here is an example video illustrating the concept:    

https://github.com/user-attachments/assets/ea3a125c-b4d3-4966-862d-773b7e970791

We are looking at (intentionally long in Z) volume, where each resolution level    
is rendered with a different color (LUT is shown above). Lower resolution levels   
are "more blue", while higher resolution levels are "more red".   
So the parts of the volume far from the camera are loaded in lower resolution,   
while closest in higher.  
