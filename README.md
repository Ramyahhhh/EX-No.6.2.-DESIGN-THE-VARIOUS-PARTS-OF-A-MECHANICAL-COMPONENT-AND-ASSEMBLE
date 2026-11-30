# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:23-11-26
## REG NO:26017329
## NAME: RAMYA M

## AIM: 
To design and model the individual 3D parts of a Chair (Seat, Front Legs, Rear Inclined Legs, and Backrest Rails), assemble them using appropriate joints, and generate its 2D orthographic and isometric drawing views in Autodesk Fusion 360.

## REQUIREMENTS: 
1. Autodesk Fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload


## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute, or organize selected components, bodies, or faces along the axis or plane you specify. Selecting the source ("From") and target ("To") entities snaps the selected part into exact alignment, with a Flip option to adjust orientation.

### Derive:
Inserts design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns, or parameters from another design into the current assembly project. The inserted elements automatically update whenever changes are made to the original part design.

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Moves the selected face, body, component, sketch, or construction geometry by a specified distance or angle. Select the objects to modify, specify the translation distance or rotation angle, and use Set Pivot to reposition the manipulator as needed.

## PROCEDURE:

### STEP 1: Identifying the given model

Identify the individual parts and dimensions of the Chair model from the given engineering drawing (Seat, Front Legs, Rear Inclined Legs, and two Backrest Cross-Rails).


### STEP 2: Importing the components

Firstly, model and import all the necessary parts of the chair into the assembly project: Seat, Front Legs (2 Nos.), Rear Inclined Legs (2 Nos.), and Backrest Rails (2 Nos.). To import the components into the assembly project, use Insert > Insert Derive (or Insert into Current Design).

### STEP 3: Placing the base component
Place the Seat (or primary base component) onto the X–Y plane and ground it to fix its position in the workspace.

### STEP 4: Aligning the components
Align the imported Front Legs (6 × 6 × 41) and Rear Inclined Legs (total height 102, inclined base span 61.65) onto their respective corners under and behind the Seat. Use Modify > Align, select the "From" face/edge on the leg, and then select the "To" face/edge on the Seat. If the leg is inverted, use the Flip option to bring it to the desired orientation.

### STEP 5: Completing the assembly and 2D drafting
Follow the same alignment steps to position the two Backrest Rails (4 thick, spaced 25 above the seat and 16 apart) between the two rear legs (35 inner span). Finally, switch to Design > Drawing > From Design to generate the orthographic (Front, Top, Right Side) and Isometric views with full dimensions.

### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:
<img width="1020" height="717" alt="image" src="https://github.com/user-attachments/assets/6fdf2de5-b5f1-4cbf-9121-6f525fe83f8a" />

<img width="738" height="710" alt="image" src="https://github.com/user-attachments/assets/f1ffed23-62e4-408a-8f57-be9c44534c15" />


## RESULT:
Thus, the various parts of the Chair model were designed, imported, aligned, and assembled accurately, and its 2D orthographic and isometric views were drafted using the Autodesk Fusion 360 tool.
