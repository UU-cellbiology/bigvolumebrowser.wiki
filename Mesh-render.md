Depending on the file type/source, [loaded meshes](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-meshes) can contain surface texture or not.   

Mesh render properties can be changed in the "Shapes render" card panel,   
under the "Mesh" tab.    

### Color & Texture
Mesh color can be changed using **Color** button,   
which will show the color selection dialog.  
Notice that in the same dialog, you can change the [transparency](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Shapes-render#transparency)    
(look for the **Alpha** slider in the RGB/CMYK tabs, for example).   
Here, the cyan mesh is transparent, while the magenta is not.    

<img width="406" height="358" alt="mesh_transparent" src="https://github.com/user-attachments/assets/a1efe4cc-8701-42b5-9850-72be397c4d65" />


If the loaded mesh has a texture associated with it,   
the additional checkbox **Texture** specifies   
if the texture will be used to assign color to the surface instead of a single color.   
All the rendering settings below still apply to this mesh render.    

<img width="468" height="232" alt="mesh_texture" src="https://github.com/user-attachments/assets/494e81b9-1018-40df-a9b7-da3cff24c769" />


### Render 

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

The surface can be rendered as continuous "Solid" (left),   
or using "Wireframe" (right) mode.   
Each mode can be combined with any surface render type.   

<img width="533" height="319" alt="grid" src="https://github.com/user-attachments/assets/79e9d450-9052-4635-b3e8-493cf23aa50a" />

### Silhouette decay

Defines how quickly the outline is decaying   
for the "Silhouette" mesh surface mode.    
Here, shown on the left value 10.0 and right is 1.0.

<img width="620" height="342" alt="silhoutte" src="https://github.com/user-attachments/assets/30aebda8-bfe4-4ee4-8f8c-82943219ceb9" />


Some extra parameters affecting mesh rendering can be found in [[Shapes render]] "General" tab.