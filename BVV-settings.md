Rendering settings of 3D canvas ([BVV](https://forum.image.sc/t/bigvolumeviewer-tech-demo/12104) behind it) dialog   
can be called using **`F10`** shortcut.   

<img width="587" height="544" alt="BVV_settings" src="https://github.com/user-attachments/assets/6f8de006-08cd-465d-995b-a8486b7ce355" />

The change in some settings (all apart from the last three) will cause BVB restart   
and reloading all the data. So some object parameters can be lost.

**GPU cache size (in MB)** defines how much of the volumetric data can be uploaded to the GPU and finally shown on the screen.  
In principle, it should be more than the summary size of all loaded volumes (at each time point).  
A safe starting value is 90% of your GPU memory. Many modern GPU   
can use "a regular" RAM when they are out of their own, so you can    
try increasing this value even larger.      
For really large input files, please refer to [loading large files](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-volumetric-data#loading-large-files). 

**Render width** and **height** specify the true "rendering resolution".   
The rendered picture of these dimensions will be fitted to the current BVB window size.    
The smaller resolution makes dataset navigation faster,   
so typical settings for work are 800x600 or so (higher for a more detailed picture).  


**Dither window size** and **number of dither samples**. The dither technique allows   
rendering a dataset faster by raytracing fewer "screen" pixels and interpolating the values of unsampled pixels.  
The overall picture becomes a bit blurry, but it appears faster.   
Try to increase the window size/decrease samples number if there is a substantial delay in rendering.    

**GPU cache tile size** defines how GPU memory is split into chunks for data loading. Depending on the [specific GPU architecture](https://blender.stackexchange.com/questions/79384/what-is-gpu-tile-size-contingent-upon), optimal tile size can be different. A good initial default size is 32, but increasing its size can speed up some renders.   

### Perspective

**Camera position** and **Near/far clipping plane positions** parameters define [viewing frustum](https://en.wikipedia.org/wiki/Viewing_frustum) of the [perspective projection](https://en.wikipedia.org/wiki/3D_projection#Perspective_projection) virtual camera.   
See the picture below to get an idea.   
“Camera distance” should always be larger than “clip distance near”:      
![bvv_frustum-1](https://github.com/user-attachments/assets/322fe23f-5dba-4fd6-a8f1-6210ab9b6f0f)   

The change in these parameters does not trigger BVB restart.   
You can play around with them and see what is changing.    
Smaller "Camera position" values usually cause a more "perspective" skewed view,  
while larger values produce a picture closer to orthographic projection. 