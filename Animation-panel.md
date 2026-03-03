The animation card panel allows to create 3D visulization movies  
using "key frames in the timeline" approach.   

<img width="369" height="371" alt="AnimationPanel" src="https://github.com/user-attachments/assets/2dc7c521-1f4e-482d-9d75-e65f280271b6" />

The modifiable list at the center of the panel contains **keyframes**.   
Each **keyframe** stores scene view (camera position/orientation), selected time point   
and the state of objects in the scene (their colors, clipping, transform, etc).   

Depending on the position of the keyframe in the animation timeline,    
it has its sequential number in the square brackets before its name.   
The addition of a new keyframe can change this numbering.   

The vertical bar and slider on the left side of the list represent the duration of the animation,  
and the time slider knob marks the current position in the "animation movie" timeframe.   

The positions of keyframes are marked with corresponding numbers on the left, while corresponding   
time ticks are shown on the right.   

If the slider is positioned between two adjacent keyframes, BVB automatically interpolates   
the scene and objects' settings/properties between those two keyframes (if more than one keyframe is present).   
Switching off the "**Slider update**" toggle button disables this function.  
Double-clicking on the keyframe in the list snaps the time slider to its position.     

The buttons on the right side can **Add**, **Replace**, **Edit** or **Delete** keyframes in the list.  
When the button **Add** is pressed, a new keyframe is created, storing the current scene/object states   
at the current position of the slider.

Changing the value of the **Total time (s)** field adjusts the duration of the animation.  
In this case, a new dialog appears with different options to remap the positions of existing keyframes.
 