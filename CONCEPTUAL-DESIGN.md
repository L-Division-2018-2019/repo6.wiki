## Paper Cutting And Punching Machine
### Black Box Representation


![capture](https://user-images.githubusercontent.com/46932482/52644940-ccdeb480-2f05-11e9-82d6-5c1fb59f58c4.PNG)




### Main functions of the system

1. Collecting the input.

2.Cutting the paper into required shapes.

3.Indicating the completion of the process.


### User Interaction-System Behavior

**COLLECTING INPUT**

Steps | User Actions | System Behavior
-|-|-|
1.|Load Paper| 
2.| |Accept Paper
3.| Input Design|
4.| |Accept Design
5.| |Create a layout 

**CUTTING PAPER**

Steps|User Actions| System Behavior
-|-|-|
1.| |Send Layout to CNC.
2.| |Layout processed.
3.| |Place the cutting device at initial position.
4.| |Start functioning of the cutting device.
5.| |Move the cutter according to the design.
6.| |Cut the paper.


**NOTIFICATION**


Steps|User Actions|System Behavior
-|-|-|
1.| |Notify the process of completion.
2.|Collect the shapes cut|








### Functional Tree


![capture3](https://user-images.githubusercontent.com/46932482/52658426-fce78100-2f20-11e9-80e6-06f86a8b0853.PNG)



### Glass Box Representation 



![capture1](https://user-images.githubusercontent.com/46890852/52690714-9431f000-2f84-11e9-90fe-c6dc532da29c.PNG)





### Morphological Chart

Alternative means of achieving the functions.

Function| Mean1| Mean2| Mean3
-|-|-|-|
1.Input Supply| AC supply|Battery|-
2.Movement| Paper Movement| Cutter Movement|-
3.Cutting| Using Lasers| Using Blades|Dye Cutting
