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
 
