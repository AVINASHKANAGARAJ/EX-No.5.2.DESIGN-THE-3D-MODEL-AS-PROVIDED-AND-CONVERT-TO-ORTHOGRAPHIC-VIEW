# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:10-11-2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
STEP-1: Open a new file
Launch Autodesk Fusion 360 and sign in to your account. Wait for the Data Panel and the modelling
workspace to load. From the application bar at the top-left corner, click File and choose New Design
(new file). A blank design opens in the Design workspace with the Solid tab active and an empty
canvas, a Browser panel on the left and a ViewCube at the top-right. Save the file at once with
Ctrl+S and give it a meaningful name such as "Table_Orthographic" so that your work is not lost.

STEP-2: Start a sketch
In the Solid tab of the toolbar, open the Create drop-down and click Create Sketch. This command
enters Sketch mode, where the 2D profiles that form the foundation of the model are drawn. Fusion
360 then asks you to select a sketch plane: click the horizontal XY plane (top plane) in the canvas or
the Browser so that the table top is drawn in plan view. The camera rotates to face the chosen plane
and the Sketch palette appears on the right side of the screen
<img width="590" height="512" alt="image" src="https://github.com/user-attachments/assets/a9fe01ad-c6c9-4fc1-8380-4acc3a8665b0" />

STEP-3: Draw the sketch and finish it
1 Open Sketch > Create in the toolbar. Use the Line tool (shortcut L) to draw the straight edges of
the profile, and the Circle tool where a circular profile is required. The profile is to be drawn
exactly as shown in the given figure.
2 Use the Trim tool (Modify menu, shortcut T) to remove the unwanted segments and overlapping
portions of lines and circles, so that every profile is a clean, closed region. Only closed profiles
can be extruded later.
3 Give the sketch its exact size with Sketch Dimension (shortcut D) from the Create menu. Click
an edge, type the value and press Enter. Following the input figure, the table top is 30 x 30 and
each leg has a 2 x 2 cross-section, placed at the corners of the top.
4 When all profiles are closed and fully dimensioned (the lines turn black), click Finish Sketch at
the right end of the toolbar to leave Sketch mode
<img width="423" height="651" alt="image" src="https://github.com/user-attachments/assets/37e85813-c78d-41c9-a03f-c8683e016620" />

STEP-4: Convert the 2D sketch into a 3D model using Extrude
Click Create > Extrude (shortcut E). Select the sketch profile(s) to be extruded; the selected regions
turn blue and a manipulator arrow appears. Enter the distance in the dialog box or drag the arrow. As
per the input figure, extrude the table-top profile by 4 and each leg profile by 30 (the leg height), with
the legs lying below the top. Set the operation to Join so that the top and legs merge into a single
solid body, then press OK. Rotate the model with the ViewCube or Shift + middle mouse button to
check that the table matches the given isometric view.
<img width="634" height="504" alt="image" src="https://github.com/user-attachments/assets/c034765b-5de0-40ba-b9f8-ab8d40fa7de8" />

STEP-5: Switch from Design mode to Drawing mode
Save the 3D model first. Then click the Design workspace drop-down at the top-left of the toolbar
and choose Drawing > From Design. In the Create Drawing dialog, select the table design as the
source, set the standard (ISO/ANSI), the units, the sheet size and the scale, and click OK. Fusion
360 opens a new drawing sheet with a title block.
<img width="470" height="560" alt="image" src="https://github.com/user-attachments/assets/f0f902d6-a0a1-4936-8da6-3a4309a312b8" />

STEP-6: Generate the orthographic projections
1 The Base View command starts automatically. Choose the orientation of the model (for example
Front), set the scale, and click on the sheet to position the view. Press OK to place it. This is the
view from which all other views are projected.
2 Select Projected View from the Drawing toolbar, click the base view, and move the cursor to the
right, above and below it. Click at each position to create the right side view, top view and so
on. Use the isometric option if the pictorial view is also needed on the sheet.
3 Arrange the views with proper spacing, add centre lines and dimensions (30, 30, 4, 30 and 2) with
the Dimension tool, and save the drawing. It can be exported to PDF from the Output menu.
## OUTPUT
<img width="1202" height="776" alt="WhatsApp Image 2026-11-30 at 6 43 03 PM" src="https://github.com/user-attachments/assets/35b9e305-67ec-4117-a22b-105dadbccb12" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.
