BVB supports loading 3D meshes in several file formats.   
For a start, click 
<img width="44" height="44" alt="button_load_meshes" src="https://github.com/user-attachments/assets/966e316e-142d-43cc-ae71-008c550b4186" />
 button in the "Add shapes" subpanel/card.   

Supported formats:
- [PLY](https://en.wikipedia.org/wiki/PLY_(file_format)), [STL](https://en.wikipedia.org/wiki/STL_(file_format)) mesh formats (usually one untextured mesh per file).  
These are often come/used for 3D printing, [see example](https://github.com/UU-cellbiology/bigvolumebrowser/blob/main/src/test/resources/mesh/bunny.stl).
- [glTF](https://en.wikipedia.org/wiki/GlTF) (GLB) multi-meshes (transformed, non and textured). [Example](https://github.com/UU-cellbiology/bigvolumebrowser/blob/main/src/test/resources/mesh/teddy.glb).   
Exported from [Blender](https://www.blender.org/), [polycam](https://poly.cam/), [SketchUp](https://en.wikipedia.org/wiki/SketchUp) etc.   
If you are exporting mesh from Blender, _don't forget to select (Data->Mesh) "Apply Modifiers" checkbox_.   
- [WRL](https://en.wikipedia.org/wiki/VRML) (VRML) multi-mesh + timelapse format. [Example](https://forum.image.sc/t/open-wrl-file-exported-from-imaris-in-napari/73991).  
It has a bit of experimental support, tested on the results of [Imaris export](https://imaris.oxinst.com/learning/view/article/how-do-i-import-or-export-wireframe-objects).  

Other formats (OBJ, 3MF) usually can be imported to free/open-source [Blender](https://www.blender.org/) software,   
and exported to one of the supported above.    

For WRL format containing Imaris segmentations, it is possible   
to group meshes of the same color (channel) into one object (in the follow-up dialog).  

Since glTF format contains not only meshes, but also their   
transforms, they would be automatically loaded and applied to the meshes.  
If in the additional import dialog, you choose to group all meshes   
to a single object, these transforms will be fixed.  
If you chose to load meshes separately,  
later thransforms can be tweaked in [[Transform objects]].

Loaded meshes will appear in the "Shapes" and "All objects" card panels.    

The appearance of meshes can be configured in [[Mesh render]].
