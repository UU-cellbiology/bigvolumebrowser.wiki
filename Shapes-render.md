This is a generic shapes render landing page.    
Its first purpose is to redirect you to pages of two available shape types:

* **[[Point cloud (spots) render]]**
* **[[Mesh render]]**  

The second purpose is to describe the "General" tab of the "Shapes render" panel.   
It defines details of transparent objects rendering and some quality tweaks.  

## General panel  

### Transparency

You can change the transparency/opacity of any shape when you select its color.  
For example, in the color selection RGB tab look for **Alpha** slider.   

<img width="635" height="254" alt="alpha" src="https://github.com/user-attachments/assets/b57b55df-4df0-4db9-9de7-9181b485a039" />


Currently, BVB implements two rendering modes    
to handle transparent object. You can switch between them   
using the combo box located in the "Shapes render" card panel,   
at the "General tab", called "Transparency".   
The modes are:
1) **Weight OIT** (i.e., [weighted order independent transparency](https://jcgt.org/published/0002/02/09/))
2) **Alpha OVER** (i.e., [alpha-blending](https://en.wikipedia.org/wiki/Alpha_compositing) depending on the render order).  

In short, "Weight OIT" produces an effect close   
to the true transparency and is independent of the render order/sequence.  
While "Alpha OVER" depends on the render order,   
which in turn is determined by the position of a shape   
in the "Shapes" card panel shapes list.  

Here is an example of a volumetric sphere in the center   
and 50% transparent red and green spots rendered with "Weighted OIT":

<img width="313" height="339" alt="wOIT" src="https://github.com/user-attachments/assets/071ef085-098f-4244-8312-7c82c63f25be" />

The final outcome in this mode does not depend on   
the position of spots in the list.  
And here is the same scene in the "Alpha OVER" mode.   

<img width="626" height="339" alt="alpha" src="https://github.com/user-attachments/assets/5bb2db9d-7081-4a63-a9ca-225dae0c63c2" />

The picture on the left corresponds to the case when   
the green spots are rendered first (so they are higher in the list).   
In the right picture, the red spots are rendered first.   
So the spots that are rendered later basically   
use "[alpha compositing](https://en.wikipedia.org/wiki/Alpha_compositing)" **over** operator on top of the already drawn.    

Why keep "Alpha OVER" at all, you may ask?   
I don't know, maybe for some applications it can be handy.   

Those are the practical differences.   

### Weighted OIT depth decay   

This parameter controls how sharply a _transparent_ geometry fragments (meshes or spots) weight   
drops as its distance from the camera increases.   
If its value is high, you would mostly see objects close to the camera,   
while at low values, far-away objects will contribute to the image with the same weight.   
Let's see in action on a point cloud (3D SMLM data) consisting of a lot of transparent spots
(but it also affects other transparent geometry objects, like meshes).     

<img width="500" height="216" alt="wOIT_decay" src="https://github.com/user-attachments/assets/682f1627-3a45-4419-b13f-b0bfeded6eeb" />


Here, the points are color-coded along their Z axis, so at the Z axis limits   
they are shown as yellow and magenta layers.    
At the start of the video zero OIT decay makes weights in front and back equal,   
so the final transparency is accumulated over all spots, resulting in the saturated white color.    
When we increase the decay value, spots currently in front are more opaque.    
Notice how the yellow layer becomes dimmer when it is in the back and   
how it becomes brighter, with more details, as it is moved to be in the front, closer to the camera.     


### MSAA

MSAA stands for the [multisample anti-aliasing](https://en.wikipedia.org/wiki/Multisample_anti-aliasing) and it basically   
allows anti-aliased (smooth edges) rendering of geometry at the cost of extra GPU calculations.  
This means that the edges become less "pixelated" (see pictures below).    
In principle, for a nice render, both boxes should be selected,     
unless you work with a very large number of meshes or spots.    
In that case deselecting them would give a bit of a speed boost.   
Here is a comparison of meshes render with (left) and without (right) MSAA:   
<img width="404" height="192" alt="MSAA_meshes" src="https://github.com/user-attachments/assets/7f59e6d7-f14d-4e7d-9ff5-694df6881e82" />   
   
and here is the same comparison for the spots (zoomed in view):   

<img width="398" height="192" alt="MSAA_spots" src="https://github.com/user-attachments/assets/f190e28f-96e4-4f43-a742-5cd5a92ef177" />

### Sort spots in alpha mode

As described above, rendering in **Alpha OVER** mode depends on the order   
of geometry primitives drawing. Ideally, you want to sort them by depth:  
first things at the back are rendered and gradually closer and closer to the camera.   
Right now there is no ordering for the whole objects (meshes and point clouds),   
but for individual spots (point cloud) objects you can activate this checkbox   
and at each drawing call the spots will be sorted by depth, back to front.   
It is especially handy for SMLM data and [Gaussian splats](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-point-cloud-data#gaussian-splatting-data).   
The sorting happens on the CPU, so depending on the number of spots, it can be slow.   
This is an experimental feature, and if you feel that it should be improved (sped up),   
please reach out. 

Here is an example of Gaussian splatting rendering without and with sorting.  

<img width="500" height="276" alt="sort_spots_alpha" src="https://github.com/user-attachments/assets/b7a18e9c-ffe4-46d3-8070-3d42d2165fd8" />