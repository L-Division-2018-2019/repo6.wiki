## Paper Cutting And Punching Machine
### Black Box Representation


![capture](https://user-images.githubusercontent.com/46932482/52644940-ccdeb480-2f05-11e9-82d6-5c1fb59f58c4.PNG)




### Main functions of the system

1.Receive the input.

2.Cutting the paper into required shapes.

3.Indicating the completion of the process.


### User Interaction-System Behavior

**COLLECTING INPUT**

Steps | User Actions | System Behaviour|
-|-|-|
1.|Load Paper| |
2.| |Receive Paper
3.|Input Design|
4.| |Accept Design
5.| |Estimate the area| 

**CUTTING PAPER**

Steps|User Actions| System Behavior
-|-|-|
1.| |Send Layout to CNC.
2.| |Fix the initial position.
3.| |Bring the cutting device at initial position.
4.| |Start functioning of the cutting device.
5.| |Move the cutter according to the design.
6.| |Cut the paper.


**NOTIFICATION**


Steps|User Actions|System Behavior
-|-|-|
1.| |Notify the process of completion.
2.|Collect the shapes cut|








### Functional Tree



![img1](https://user-images.githubusercontent.com/46890852/52691897-4ae39f80-2f88-11e9-8707-6446910a843b.PNG)



### Glass Box Representation 



![image](https://user-images.githubusercontent.com/46890852/52690846-fe4a9500-2f84-11e9-9e57-9e6082d2ef36.PNG)





### Morphological Chart

Alternative means of achieving the functions.

Function| Mean1| Mean2| Mean3
-|-|-|-|
1.Input Supply| AC supply|Battery|-
2.Movement of the cutter| Cartesian| Polar|-
3.Cutting| Using Lasers| Using Blades|Dye Cutting
