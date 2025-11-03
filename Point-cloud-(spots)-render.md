Depending on the imported data, [loaded spots](https://github.com/UU-cellbiology/bigvolumebrowser/wiki/Load-point-cloud-(or-SMLM-data)) (or point cloud or SMLM data)  
can have assigned sizes, property and/or time component.   

Spots render properties can be changed in the "Shapes render" card panel,   
under the "Spots" tab. This tab, in turn, has multiple tabs.  

In principle, each spot is rendered as a circle (or a square)  
of a specified diameter (size), facing the camera.   

## Shape tab

In this tab you can change spots **Color** (including transparency in **Alpha** channel).  

If no information on the individual spot sizes  
was provided during import, you can change the common **Spot size**.  
Otherwise, you can scale all spots by a specific factor **Size scale**.  
You can select the **Shape** of spots: round or square.   
And their **Render** type: filled, outline, or Gaussian.   

## Colorcode tab   

Here you can override the color of the spots by   
mapping LUT (lookup-table) to some of the spots' properties.  
The **Color Mapping** dropbox selects this mapping property;   
it can be XYZ coordinate, size (if present), or property (if present).  
 
By clicking on **Lookup table** icon, you can choose the LUT   
for the color mapping (among those installed in your FIJI).  
The checkbox **Inv** inverts the order of the lookup table.   

![spots_colorcode](https://github.com/user-attachments/assets/8454924a-9004-4d42-a727-00a837aa8f75)


The range slider (with two knobs) defines the LUT mapping interval (range)  
for each of the chosen parameters.   
A (single knob) slider specifies a gamma correction factor to the mapping.   
The button with red X <img width="38" height="38" alt="button_X_single" src="https://github.com/user-attachments/assets/d5dc0555-95b0-4d9a-8a88-8916ee8ffb5a" /> resets the range and gamma to default values.   

## Opacity tab   
  




