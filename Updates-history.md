## 0.2.4 (coming soon)

- added drag-and-drop option for input data/files;
- added live preview of Zarr via N5 backend, i.e. Zarr that is being written; 
- added prototype for live viewing of tiffs that are written too; 
- added ASCII STL support;
- bump `bvv-playground`, bump `ome-zarr-java`, bump `imglib2-mesh` (in distribution);

## 0.2.3

- fixes LUT saving for animation/scene state;
- fixes scrambled Fiji stack animation outcome for full screen mode;
- fixes that some panels become disabled on restart;

## 0.2.2

- fixed animation output to stack errors;
- switched to `bvv-payground 0.6.4`, it should:
    * reduce GPU cache;
    * fix "leakage" of volumes;
- added direct volatile/cached volumes wrappers;
- minor UI fix to the shapes selection;
- added [OME-Zarr PR](https://github.com/UU-cellbiology/bigvolumebrowser/pull/33);

## 0.2.1

- fixed occasional gray frame during animation rendering;
- fixed uploading resolution level LUT in bvv-playground (bump to `0.6.2`).

## 0.2.0

- support for [ome-zarr-fiji-java](https://github.com/BioImageTools/ome-zarr-fiji-java) is added by [@stefanhahmann](https://github.com/stefanhahmann), enabling among other things [zarr-java](https://github.com/zarr-developers/zarr-java) backend (plus some GUI from me);
- added an option to show animation as a stack in a Fiji window;
- added a multi-sampled anti-aliasing buffer for geometry rendering, removing jagged edge artifacts;
- spots rendering is not limited by `GL_POINT` max size implementation; 
- added depth for round spots;
- added [Eye Dome Lighting](https://docs.pyvista.org/examples/02-plot/edl.html) (EDL) mode of spots rendering; 
- added import of PLY files representing Gaussian splatting (experimental);
- added an option for spots depth sorting for alpha blending mode;
- added wOIT depth linearizations and added adjustable depth weighting in parameters;
- reworked main rendering pipeline to a separate class;
- removed "cartesian grid" mesh rendering mode;
- added per-mesh "silhouette decay" property;
- reworked "Mesh rendering options" panel;
- reworked "Spots rendering options" panel;
- made spots and mesh shaders to be built as composite segments;
- changed icons order for data loading and removed BioFormats icon;
- modified startup shaders, made responsive, added new ones;
- added DOI badge for citations.

## 0.1.3

- now LUTs are stored as `IndexColorModel` in animation time, instead of `String` name. It increases the size of json file with animation settings, but should make BVB animation work better with segmentation sources in MoBIE. Previous animation storylines should be fine to load, and they work, unless new keyframes are added. BVB produces a warning for this case;
- added `numPriorities` to `SharedQueue` in loaders.

## 0.1.2

- changed the way `Source`, `ImagePlus,` and `RAI` are re-cached on loading. Instead of `VolatileGlobalCache`, `WeakRefCache` is now used, with a corresponding loader based on `PrimitiveBlocks`;
- fixed a forced interpolation of the `MultiMeshShape` color in the animation, thanks to [@odinsbane](https://github.com/odinsbane).

## 0.1.1

- add OME-Zarr/N5/HDF5 import via [N5Viewer](https://github.com/saalfeldlab/n5-viewer);
- add support for [midi controller navigation](https://github.com/saalfeldlab/n5-utils);
- fix animation slider status update on keyframe click;
- update to `bvv-playground 0.5.5`;
- this brings fixes to depth fighting and stitching;
- fix Swing block of status panels updates (hopefully).

## 0.1.0

- fix scene transform interpolation with large shifts;
- fix double click on the selected scene view/animation keyframe;
- since animation now seems to be in good shape, make one digit bump.

## 0.0.9

- added negative axes to the [navigation gizmo](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Navigation#3d-axes-navigation-gizmo);
- for meshes loaded without normals, perform removal of the duplicate vertices and [smooth average normal](https://www.youtube.com/watch?v=PMgjVJogIbc) calculation;
- added a dialog to specify how to calculate mesh normals if they are absent;
- mapped zoom to mouse wheel scroll (+**`⇧ Shift`** fast, +**`⌃ Ctrl`** slow);
- renamed "BVV Settings" window to "3D rendering settings";
- added "first start" BVB dialog and auto-invoke 3D settings (on the suggestion of [aafkegros](https://github.com/aafkegros));
- added "make a snapshot" button for the animation panel (shortcut **`⌃ Ctrl`** + **`S`**);
- added "use current window size" option for the animation render;
- added option to render axes gizmo in the animation;
- added animation render mode message with warning/explanation;
- added large volume loading warning for Fiji/BioFormats sources;
- mouse position and source info overlay text color is changing with background now;
- fixed loading animation timeline (duration) in GUI;
- fixed unintentional transform mode toggle in the animation;
- fixed (hopefully) window and view restoration after animation or restart;
- fixed animation movie size not being equal to user-specified values;
- fixed update synchronization for the property GUI of shapes and sources;
- fixed saving dialogs errors with the displayed path.

## 0.0.8 

Major update

- added [[Animation panel]] + the whole bunch of things around it;
- added many new camera (view) navigation buttons to the [[View card panel]];
- added save/load scene state buttons/functionality;
- modified BDV MultiBox overlay to include shapes and their visibility;
- added optional "Blender style" XYZ axes rotation gizmo overlay; 
- added "transform mode" overlay rendering;
- data loading with auto-pyramidize can now be specified in the settings;
- added initial loading of volumetric data in a separate thread before adding it to BVV; 
- changed location of icons and shaders in `resources` to avoid conflicts with other plugins;
- deskew angle GUI is now limited to the range values (to avoid singularities);
- visual `AffineTransform3D` interpolation is now straightforward;
- changed behaviour of BDV alignment to XY, ZY, and ZX planes (independent of the source, to world planes); 
- changed alignment to those planes in a more "3D-friendly" way (so Z is up or towards the viewer);
- added **`⌃ Ctrl`** + **`A`** canvas shortcut/action to select all visible objects;
- "focus on loaded objects" option now also selects loaded objects;
- fixed (hopefully) restoration of viewer/camera transform after restart (now async);
- fixed restart throwing exception caused by early addition of `TimePointListener`;
- changed some ``SwingWorker`` methods to properly ``publish`` the progress in UI.

## 0.0.7

- fixed deskew/translate/rotate transform order.

## 0.0.6

- added a separate "Deskew" panel to the Transform card panel + removed filename check for LLS;
- added 32-bit support for all input volume data (bump in `bvv-playground` version);
- changed the way the input `Source` is wrapped. Instead of converting everything to 16-bit, now 8-bit and 32-bit sources are wrapped in their own way. So there is less memory required for 8-bit and no need for conversion of 32-bit data (relevant for MoBIE integration); 

## 0.0.5

Major update 

- added isosurface rendering mode for volumes;
- added shaded/shiny lighting modes for volumetric/surface source rendering modes;
- added "dark" GUI modes and LookAndFeel sync with FIJI thanks to [@kwolbachia](https://github.com/kwolbachia) [feedback](https://github.com/UU-cellbiology/bigvolumebrowser/issues/13);
- added detection and "on-the-fly" deskewing of LLS data with arbitrary angle (including Zeiss LLS7);
- added an option to assign different individual colors to each spot in `Spots` object;
- added an option to render round filled spots as "shaded" ("more 3D"), thanks to [@tischi](https://github.com/tischi);
- fixed view ray/object's cuboid intersection detection for "inverted" cuboids;
- added import of [LAS/LAZ files](https://en.wikipedia.org/wiki/LAS_file_format) (lidar point data);
- auto-pyramidization is now always on for BioFormats imported data;
- bump to scijava pom 42.0.0;
- bump to bvv-playground 0.5.1;

## 0.0.4

- Fixed undefined texture coordinate value in mesh vertex/fragment shader, not working on macOS (thx [@odinsbane](https://github.com/odinsbane));
- Fixed import of tab and space-delimited spots data (thx [@odinsbane](https://github.com/odinsbane));


## 0.0.3

- Fixed missing attributes for spots and meshes, important for high-end GPU;

## 0.0.2

First public release.