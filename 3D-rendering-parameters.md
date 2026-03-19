For the proper BVB usage, it is important to setup the rendering parameters of 3D canvas using the dialog below (shortcut **`F10`**).   

<img width="500" height="547" alt="3D_rendering_parameters" src="https://github.com/user-attachments/assets/40c08b85-34a4-40e6-a7da-984202255665" />

### GPU usage settings

**GPU cache size (in MB)** is probably the most important BVB parameter.  
It defines how much of the volumetric data can be uploaded to the GPU.  

In short, if you have a dedicated GPU card with a known memory size,   
a safe starting value is 70-90% of this GPU (video) memory.   

If you are using an embedded/regular video card, somewhere around a couple of Gb,
try to experiment with this value.    
Many modern GPU (especially on laptops) can use "a regular" RAM when they are out of their own,  
so you can try increasing this value even larger and check the BVB performance.      
If you plan to work with really large input files, please refer to [loading large files](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-volumetric-data#loading-large-files). 

The "raw", regular single-resolution data file format will be loaded and shown only partially,  
if its size exceeds the available GPU cache (or an error will be thrown).   
     
But if the data is [converted](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-volumetric-data#loading-large-files) to the pyramidal file format (BDV XML, Imaris, OME-Zarr),   
it is no longer a limitation.   


**GPU cache tile size** defines the size of data chunks that are loaded into GPU memory.  
Depending on the [specific GPU architecture](https://blender.stackexchange.com/questions/79384/what-is-gpu-tile-size-contingent-upon), optimal tile size can be different.   
A good initial default size is 32. Decreasing its value will make the appearance of chunk fragments   
faster (smaller chunks can be loaded faster), but it comes with an overhead.  

### Viewport render resolution

**Render width** and **height** specify the true "rendering resolution".   
The rendered picture of these dimensions will be fitted to the current BVB window size.    
The smaller resolution makes dataset navigation faster,   
so typical settings for work are 800x600 or so (higher for a more detailed picture).  

### Dither

**Dither window size** and **number of dither samples**.   
The dither technique allows rendering a dataset faster by raytracing fewer "screen" pixels 
and interpolating the values of the rest (unsampled) pixels.  
The overall picture becomes a bit blurry, but it appears faster.  
For example, if you rotate a volume with a mouse really fast, the dither is used, and the volume appears blurry,   
since the full high-resolution rendering will require too much time to look smooth.   
But once you stop mouse cursor interaction, there is a bit more time,   
so the full resolution is rendered.   
It is handy and used for manual interactive browsing and does not affect the rendering of animation movies.    
Try to increase the window size/decrease the number of samples if there is a substantial delay in rendering.    

### Perspective camera

**Camera position** and **Near/far clipping plane positions** parameters define [viewing frustum](https://en.wikipedia.org/wiki/Viewing_frustum) of the [perspective projection](https://en.wikipedia.org/wiki/3D_projection#Perspective_projection) virtual camera.   
See the picture below to get an idea.   
“Camera distance” should always be larger than “clip distance near”:      
![bvv_frustum-1](https://github.com/user-attachments/assets/322fe23f-5dba-4fd6-a8f1-6210ab9b6f0f)   

The change in these parameters does not trigger BVB restart.   
You can play around with them and see what is changing.    
Smaller "Camera position" values usually cause a more "perspective" skewed view,  
while larger values produce a picture closer to orthographic projection. 