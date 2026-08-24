The animation card panel allows to create 3D visulization movies  
using "key frames in the timeline" approach.   

<img width="404" height="369" alt="AnimationPanel" src="https://github.com/user-attachments/assets/b94bf790-ecec-4ad2-9ca5-8169e4eaf78b" />

The modifiable list at the center of the panel contains **keyframes**.   
Each **keyframe** stores scene view (camera position/orientation), selected time point   
and the state of objects in the scene (their colors, clipping, transform, etc).   

Depending on the position of the keyframe in the animation timeline,    
it has its sequential number in the square brackets before its name.   
The addition of a new keyframe can change this numbering.   

The vertical bar and slider on the left side of the list represent the duration of the animation,  
and the time slider knob marks the current position in the "animation movie" timeframe.   
You can move the slider to navigate along it.   

The positions of keyframes are marked with corresponding numbers on the left, while corresponding   
time ticks are shown on the right.   

If the slider is positioned between two adjacent keyframes, BVB automatically interpolates   
the scene and objects' settings/properties between those two keyframes (if more than one keyframe is present).   
Switching off the "**Slider update**" toggle button disables this function.  
Double-clicking on the keyframe in the list snaps the time slider to its position.     

The buttons on the right side can **Add**, **Replace**, **Edit** or **Delete** keyframes in the list.  
When the button **Add** is pressed, a new keyframe is created at the current position of the slider,  
storing the scene and **currently present** objects' states.    

If some initial keyframes are created, and then a new object (volume or mesh) is added to BVB,   
it will not be present in those keyframes, only in the newly made ones after addition.   
If you want to add this object, double-click on any of the previous keyframe,   
set the object settings and press **Replace** button.   

The button **Edit** allows to change the keyframe name, its position in the timeline   
and the style of transition ([easing](https://easings.net/)) to the next keyframe (linear, easy-in, easy-out, easy-in-out).

Here is a simple illustration of the workflow:  

![animation_example](https://github.com/user-attachments/assets/198969b4-f4ef-457f-81b1-3971a0ce5589)


Changing the value of the **Total time (s)** field adjusts the duration of the animation.  
In this case, a new dialog appears with different options to remap the positions of existing keyframes.  

The **play**/**stop** <img width="36" height="36" alt="play" src="https://github.com/user-attachments/assets/7f176200-2a10-405f-92df-1c9af31f3b4e" /> button toggles animation preview (not in the final quality).   
If you right-click it, you can specify playing speed and the "back-and-forth" option.  

### Make a snapshot  

Using 
<img width="36" height="36" alt="snapshot" src="https://github.com/user-attachments/assets/fafb79b9-ec72-4514-a955-8a071f3d72cc" />
 button (shortcut **`⌃ Ctrl`**+**`S`**), you can make a snapshot of the rendering canvas   
at any time while using BVB.    
A new timestamped image window with a snapshot should appear in FIJI.    
While making a snapshot, BVB will wait till all the data is loaded   
and properly rendered, so in case of a very large volumetric data, it can take some time.   
The appearance of the overlays (multibox, scalebar) is tweaked in the settings (see below).   

### Rendering animation

Once the timeline is ready, the <img width="36" height="36" alt="record" src="https://github.com/user-attachments/assets/5335d64d-266e-4224-9e02-7d0934e90db6" /> button launches the final rendering process.  
In the newly opened dialog, you can specify:

**Output**, for the final animation movies, whether to "**Show in Fiji window**" or    
"**Save as PNG sequence**".

"**Render FPS**": the number of Frames-Per-Second in the exported movie.    
The values of **Movie width/height (px)** determine the resolution of the output movie.   

If **Or use current [NNN x NNN] canvas/window size** checkbox is selected,   
the size of output images/movie will be equal to the current BVB canvas size (displayed in the title).

**NB:** One important thing:   
The "true" viewport/3D engine rendering resolution is specified in [[3D rendering parameters]].  
Then the image is just scaled to the specified width and height.   
For the nice final renders, we recommend setting it up in advance   
to the same value as in the render settings dialog.    

If you selected output as PNG sequence, in the next dialog,  
you'll be prompted to select a folder to save the rendered output.  

During the animation rendering, the card panel is hidden, and the 3D canvas is resized and locked.  
(at the first start a corresponding information message should be shown).   
The progress is displayed in the FIJI progress bar.  
The render can be interrupted at any moment by pressing the **`Esc`** button. 
  
### Saving and loading animation timeline

As their names suggest, the buttons **Save** and **Load** perform saving and loading   
of the current animation timeline in the [JSON](https://en.wikipedia.org/wiki/JSON) text (readable) format.   


It is important to keep in mind that loading of the stored timeline   
**does not load objects itself**,   
you will need to do it yourself (the order of addition is not important).  
It just applies saved settings to existing objects.   


If some new objects are loaded in BVB that were not present at the moment of the timeline saving, 
their state will not be changed upon loading.  
If some objects were present at the saving moment, but not loaded to BVB,   
they will be skipped (a warning will be printed in Log window).
 
### Settings
Animation rendering settings can be specified in the dialog behind 
<img width="44" height="44" alt="button_settings" src="https://github.com/user-attachments/assets/a549af32-e627-4882-ac32-140353d86935" />
 button.   
They apply both to movie render output and "make snapshot" functionality.     

**Render BVV multibox option** shows a multibox (usually rendered in the top left corner of the canvas) in the final render.

**Render scalebar** is an option to show/include the scalebar in the rendered movie.  

**Render axes gizmo** will include the [axes gizmo](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Navigation#3d-axes-navigation-gizmo) in the output.     

**Maximum frame render limit (s)** puts a cap on the maximum time that BVB spends rendering a single output movie frame.  
Why is it needed and what happens? After switching to a new movie timepoint render, BVV/BVB waits for all volumetric data to be loaded at the best possible resolution.  

For large pyramidal datasets, it can take some time for BVV to load, cache, and render the volumetric dataset from disk or network. So the rendering can appear "stuck".
In many cases, full loading is not necessary, and the rendered time frame picture already looks good. 
Therefore, this limit prevents BVV stalling and speeds up the rendering process.  