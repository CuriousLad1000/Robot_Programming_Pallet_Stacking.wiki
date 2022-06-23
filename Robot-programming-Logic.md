## Robot programming and programming Logic

Before Programming the Robot, we set up a few targets for each of the
box orientation on the pallet.

<br/>

<p align="Center">
  <img src="images/24960d8424ae7302147eaf0e0abde950d8bfb3ba.png">
</p>

<br/>
<br/>

Looking at this pic we can conclude that we need to program a total of 4
targets for each orientation of the box.

Rest can be set as the offsets in the program.


<br/>

<p align="Center">
  <img src="images/742bb389ffe064077d8423c55af77b05ad485e4f.png">
</p>

<br/>
<br/>

After adding targets and synchronizing the controller, we will end up
with 4 box coordinates and 1 picking coordinate.

Now,

-   Create a Function that takes the number of layers to stack as input
    and executes them.

-   In the function we check If the current layer is ODD or EVEN by
    using MOD function. Any value divided by 2 leaving a remainder of 1
    will be **ODD** and leaving a 0 will be **EVEN**.


<br/>

<p align="Center">
  <img src="images/29207fd3d32c97a6f79f08bfb699707cec325d15.png">
</p>

<br/>
<br/>

-   Execute the functions that takes the box offset values and the
    ODD/EVEN Target location(**BOX_1**/**BOX_2**/**BOX_3**/**BOX_4**)
    based on if the layer was odd or even.


<br/>

<p align="Center">
  <img src="images/2e78a4afac72d36395e317681bf0b9227228f8f7.png">
</p>

<br/>
<br/>

-   Once level is filled with boxes, Increase the Level counter.


<br/>

<p align="Center">
  <img src="images/6301315bfc7def1eb1151708909c92d5ee5262ae.png">
</p>

<br/>
<br/>

**Vert and horizontal functions (**Vert_BOX and HOR_BOX**)**

These functions are used to move the robot according to the given
instructions.

These functions take spacing offset and height offset along with the
target location to calculate the exact position and orientation of the
box and instruct to bot to move it.

## LOGIC:

-   Set a variable TOP to store the coordinates to move gripper with
    some additional offset (350mmin our case) from z height.

-   Set variable to move the gripper to exact location.


<br/>

<p align="Center">
  <img src="images/08e306afc93b09f3339aa5fffc9c717a43c07f3c.png">
</p>

<br/>
<br/>

-   Move gripper using **MoveJ** command with 800mm offset above the
    box.

-   Wait for signal from line sensor on conveyor to go HIGH.

-   move to close to the box.

-   Turn on the vacuum gripper by setting **doVacuum** to 1.

> 
<br/>

<p align="Center">
  <img src="images/ccf374eac79bd43f1c468ac6c18102df6a7f1767.png">
</p>

<br/>
<br/>

-   Go back to same height to move box to top.

-   Move to exact location of the box's position coordinate to an offset
    height +z height (here, 350mm).

-   bring the box down to the pallet in straight line.

-   wait of 1 sec

-   Release the vacuum gripper

-   wait for 0.5s to simulate real release.

> 
<br/>

<p align="Center">
  <img src="images/ec41945f9f156b94ee92cc7057fb6b5380607e90.png">
</p>

<br/>
<br/>

Call the function again with spacing offset equal to the width of the
box to stack boxes side by side.

## FLOW Diagram:


<br/>

<p align="Center">
  <img src="images/09a1ee27d633b8cb15f3d3dc894c17f4d7f5ea26.png">
</p>

<br/>
<br/>



# 

 <a href="./Smart-Objects">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 
