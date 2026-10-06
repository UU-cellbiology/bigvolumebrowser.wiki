This is the approximate roadmap for the future new features/bugfixes/improvements.  
If you feel like the priority level should be changed, please reach out.

### high priority

- make BVB work with an arbitrary number of sources (now max is ~100);
- make high-quality render mode for volumes (fixed raytracing step);
- add option to remove (delete) object;
- fix rendering of clipped planes in surface/lighting modes;
- fix volume lighting coordinate system;

### middle priority

- add shear to objects;
- add "flip axis" transform;
- add "Blender style" translation/rotation modes;
- add color-coding volumes by coordinates;
- add "Grid" panel to arrange objects in a grid pattern;
- add "dragging a rectangle" to select objects on 3D canvas option;
- make "manual transform" mode for the clipping box?;
- [μManager](https://micro-manager.org/) plugin/integration;
- [SNT](https://imagej.net/plugins/snt/) integration;
- implement GPU deconvolution from [@NicoKiaru](https://github.com/NicoKiaru) [examples](https://forum.image.sc/t/new-bigdataviewer-and-imglib2-demos-available-in-fiji/113555);
- drag-and-drop files from the OS file manager to the BVB window;
- load Imaris mesh/spots/etc data from ims file ([check this one](https://github.com/PeterBeemiller/ImarisReader/tree/master));
- point cloud/spots things:
  - add the possibility to load spots of different colors via GUI;
  - add spots color code not in local, but "world" coordinates;
  - loading of TrackMate XML;
  - loading Mastodon tracking data;
  - add Gaussian splatting geometry objects (finish [this prototype](https://github.com/UU-cellbiology/bigvolumebrowser/tree/plySpotsReader))? no real data/need for that so far;
  - add silhouette rendering of spots;

### low priority

- add "scattering" effect for volumetric rendering;
- add "depth-of-field" [rendering effect](https://bsky.app/profile/ekatrukha.bsky.social/post/3lxex32p5kc2w);

### done
- increased max number of volumes to 100 (reliably works with ~30);
- fixed rendering of spots (maximum size limit + depth for round spots);
- animation output to ImageJ stack;
- made a separate [MSAA](https://learnopengl.com/Advanced-OpenGL/Anti-Aliasing) framebuffer to render geometry;
- made depth linear in the wOIT render;
- made an [EDL lighting mode](https://www.eiva.com/Files/Images/EIVA-Log/2017/Three-different-visualisations-of-the-same-point-cloud-showing-the-results-when-adding-EDL_290817_3.jpg) for point cloud rendering;
- added support for OME-Zarr/N5/HDF5 import via [N5 Viewer](https://github.com/saalfeldlab/n5-viewer)
- added [midi controller navigation](https://github.com/saalfeldlab/n5-utils) support;
- changed mouse overlay volume info upon background color change;
- added [mesh smooth normals](https://www.youtube.com/watch?v=PMgjVJogIbc) rendering (a-la [Paintera](https://github.com/saalfeldlab/paintera));
- added animation function/panel;
- added elaborate "Navigation" panel (in View), rotating view around axes at specified angle + positioning;
- added support for 32-bit images;
- added "Deskew" panel in the Transforms card panel;
- added ["surface" rendering mode](https://bsky.app/profile/ekatrukha.bsky.social/post/3m65lrx4buc2g) for volumes;
- added "lighting" (shaded/shiny) to the volumetric/surface rendering modes;
- added [LAS and LAZ lidar data](https://bsky.app/profile/ekatrukha.bsky.social/post/3m5tnwkueps27) loading via [laszip4j](https://github.com/mreutegg/laszip4j)
- [MoBIE](https://mobie.github.io/) integration;
