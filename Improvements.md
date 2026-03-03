This is the approximate roadmap for the future new features/bugfixes/improvements.  
If you feel like the priority level should be changed, please reach out.

### high priority

- make BVB work with an arbitrary number of sources (now max is ~10);
- make high-quality render mode for volumes (fixed raytracing step);
- add option to remove (delete) object;
- change color volume info upon background color change;
- fix rendering of clipped planes in surface/lighting modes;

### middle priority

- add shear to objects;
- add "flip axis" transform;
- add "Blender style" translation/rotation modes;
- add color-coding volumes by coordinates;
- add "Grid" panel to arrange objects in a grid pattern;
- add "dragging a rectangle" to select objects on 3D canvas option;
- make "manual transform" mode for the clipping box?;
- add spots color code not in local, but "world" coordinates;
- add possibility to load spots of different color via GUI;
- [SNT](https://imagej.net/plugins/snt/) integration;
- loading of TrackMate XML;
- implement GPU deconvolution from [@NicoKiaru](https://github.com/NicoKiaru) [examples](https://forum.image.sc/t/new-bigdataviewer-and-imglib2-demos-available-in-fiji/113555);
- drag-and-drop files from the OS file manager to the BVB window;
- load Imaris mesh/spots/etc data from ims file ([check this one](https://github.com/PeterBeemiller/ImarisReader/tree/master)).

### low priority

- add "scattering" effect for volumetric rendering;
- add annotations;
- add "depth-of-field" [rendering effect](https://bsky.app/profile/ekatrukha.bsky.social/post/3lxex32p5kc2w);
- add [mesh smooth normals](https://bsky.app/profile/did:plc:ejkkydy2nv5q34y7st6zdnwz/post/3mcaiakegp222) rendering (a-la [Paintera](https://github.com/saalfeldlab/paintera));

### done
- added animation function/panel;
- added elaborate "Navigation" panel (in View), rotating view around axes at specified angle + positioning;
- added support for 32-bit images;
- added "Deskew" panel in the Transforms card panel;
- added ["surface" rendering mode](https://bsky.app/profile/ekatrukha.bsky.social/post/3m65lrx4buc2g) for volumes;
- added "lighting" (shaded/shiny) to the volumetric/surface rendering modes;
- added [LAS and LAZ lidar data](https://bsky.app/profile/ekatrukha.bsky.social/post/3m5tnwkueps27) loading via [laszip4j](https://github.com/mreutegg/laszip4j)
- [MoBIE](https://mobie.github.io/) integration;
