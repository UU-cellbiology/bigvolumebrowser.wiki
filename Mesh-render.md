Depending on the file type/source, [loaded meshes](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-meshes) can contain surface texture or not.   

Mesh render properties can be changed in the "Shapes render" card panel,   
under the "Mesh" tab.    

### Color & Texture
Mesh color can be changed using **Color** button,   
which will show the color selection dialog.  
Notice that in the same dialog, you can change the [transparency](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Shapes-render#transparency)    
(look for the **Alpha** slider in the RGB/CMYK tabs, for example).   
Here, the cyan mesh is transparent, while the magenta is not.    

<img width="479" height="320" alt="mesh_transparent" src="https://github.com/user-attachments/assets/187f6735-c0ae-4707-aeba-74f42238fbc5" />

If the loaded mesh has a texture associated with it,   
the additional checkbox **Texture** specifies   
if the texture will be used to assign color to the surface instead of a single color.   
All the rendering settings below still apply to this mesh render.    

<img width="468" height="232" alt="mesh_texture" src="https://github.com/user-attachments/assets/494e81b9-1018-40df-a9b7-da3cff24c769" />


### Render type 

You can choose between "Points", rendering mesh vertices mode (left)   
and "Surface", like a regular surface rendering mode (right).    
  
<img width="467" height="268" alt="mesh_points_surface" src="https://github.com/user-attachments/assets/063bbc2d-e64b-475e-9e3e-f17703460227" />

### Point size

In the "Points" mode, you can change the size of the points here.   

### Surface   

This selection defines how the surface will be rendered:   
Plain (top-left), Shaded (top-right),   
Shiny (bottom-left), Silhouette (bottom-right).   

<img width="474" height="460" alt="mesh_surface_types" src="https://github.com/user-attachments/assets/fbf9b219-bb8a-4108-9ba5-3f1424059298" />


### Grid   

The surface can be rendered as continuous "Filled" (left),   
or using "Wire" (middle) or "Cartesian" (right) grid.   
It can be combined with any surface render type.   

<img width="710" height="287" alt="mesh_grid" src="https://github.com/user-attachments/assets/cb56154a-efb5-413a-9b2b-0106eaf22dbe" />

Some of the mesh rendering parameters are common    
for all the meshes (not sure it is a good idea, but for now).    

You can change them in the "General" tab of "Shape render"

### General

### Mesh silhouette decay

Defines how quickly the outline is decaying   
for the "Silhouette" mesh surface mode.    
Here shown on the left value 0.5 and right is 2.0.

<img width="469" height="274" alt="mesh_sil_decay-1" src="https://github.com/user-attachments/assets/1106ff93-3468-42d3-ac98-6620f49c3cea" />

### Mesh wire line width

Defines the wire thickness in the "Grid" "Wire" mode.

### Mesh cartesian

**step** and **fraction** parameters define how   
the cartesian grid is built in the "Grid" "Cartesian" mode.