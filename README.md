# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:3/12/2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
## INPUT: 
### Step 1: Sketch the base plate

Click Create Sketch and select the XY (top) plane. Use the Line tool to draw the closed outline of the base plate. Press D for Sketch Dimension and lock the lengths and angles of each side, then click Finish Sketch.

<img width="1492" height="792" alt="WhatsApp Image 2026-12-03 at 6 24 18 PM" src="https://github.com/user-attachments/assets/2e20764b-9f72-41fe-bb6a-17157d6e2602" />


### Step 2: Extrude the base plate

Press E (Extrude) on the outline, enter the plate thickness and set the Operation to New Body. Save the plate as the first component (part1).


### Step 3: Sketch the holes and the slot

Click Create Sketch on the top face of the plate. Use Center Diameter Circle to draw the Ø6 mm holes at the required positions and dimension each one. Draw the slot with the Slot tool and dimension it.
<img width="1478" height="781" alt="WhatsApp Image 2026-12-03 at 6 24 18 PM (1)" src="https://github.com/user-attachments/assets/c24ecad8-a4ea-47ae-8503-f7993ad005cc" />

PAGE 2
### Step 4: Cut the holes and create the link part

Press E, select the circles and the slot, and set the Operation to Cut through the plate. Then create a new component (part2) for the link: sketch a bar with a circular eye at each end, with a smaller hole inside each eye, and extrude it.
<img width="1357" height="726" alt="WhatsApp Image 2026-12-03 at 6 24 18 PM (2)" src="https://github.com/user-attachments/assets/c8a0fe0f-75e5-4367-ad85-5f30dca4c16d" />


### Step 5: Create the arm parts

Create a new component for each remaining part (part3 to part5). Sketch the arm profile, press E, select the profiles, enter a Distance of 10 mm and set the Operation to New Body.
<img width="1481" height="775" alt="WhatsApp Image 2026-12-03 at 6 24 18 PM (3)" src="https://github.com/user-attachments/assets/7d0a4f03-e179-4de2-b866-8acba66ebaf2" />


### Step 6: Place and copy the gear components

Use Move/Copy (M) with Move Object set to Components. Select a component, tick Create Copy and move it to its position on the plate, so that the two gears mesh with each other. Repeat for the other parts that are needed more than once.
<img width="1398" height="773" alt="WhatsApp Image 2026-12-03 at 6 24 19 PM" src="https://github.com/user-attachments/assets/c02db428-b769-49af-af6b-c30f88813723" />


### Step 7: Rotate the copied arms into position

Select the copied arm component, then use Move/Copy to enter the rotation values (X Angle 180 deg and Z Angle 60 deg) so that the arm sits at the correct angle on the opposite side. Click OK.
<img width="1487" height="777" alt="WhatsApp Image 2026-12-03 at 6 24 19 PM (1)" src="https://github.com/user-attachments/assets/2150396c-ceb2-4394-ab84-ea38d2410a6b" />


PAGE 3
### Step 8: Check the assembly

Use the Joint tool where parts need to be held in position, then rotate the view and check that the gears mesh and that all links and arms line up with the pins and holes.
<img width="1487" height="740" alt="WhatsApp Image 2026-12-03 at 6 24 19 PM (2)" src="https://github.com/user-attachments/assets/5344d7ba-1ddf-49b5-bca9-1fb73116c2fc" />


## OUTPUT:
<img width="1096" height="770" alt="Screenshot 2026-12-06 234933" src="https://github.com/user-attachments/assets/d3977e33-8325-45f9-82d3-6592f491a833" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
