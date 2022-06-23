# Challenge

> by,
>
> **AUT.841 Robot Manipulators: Modeling, Control and Programming**

Program a palletizing robot to stack the boxes moving through the
conveyor belt.

## Objectives:

-   Hands on Robot Studio

-   Digital signals (I/O)

-   Understand interaction of the Robot controller with
    sensors/actuators (peripherals)

-   Implement palletizing routines with Rapid programming language

-   Usage of the measurement tool

Use the **Introduction to Rapid programming and Rapid Technical
reference** if needed.
Your task is to program the IRB6620 industrial robot for a palletizing
task. This robot can lift big payloads, up to 60 kg objects.
In automation, palletizing refers to stacking products onto a pallet,
see Figure 1

<br/>

<p align="Center">
  <img src="images/aab2fa8e22fd965d91b66c0046546d2fb4432bea.jpg">
</p>

<p align="Center"><i> Figure 1. Palletizer Robot </i></p>

For this task, you are given the system components in a Robot Studio
Pack and Go file, with the name of **palletizing.rspag** In the RAPID
section of that file there is a piece of code with instructions that
you can use for testing purposes.

The system consists in a conveyor belt, a palletizing robot, boxes and
a pallet, see these components in Figure 2

 
<br/>

<p align="Center">
  <img src="images/6cf865a7dc727a22e15b3cd6b17d8819cbe7688f.jpg">
</p>

<p align="Center"><i> Figure 2 Palletizing system </i></p>


The boxes are transported to the palletizing robot through the
conveyor belt. When the box is ready to be picked from the conveyor,
the digital input **diBoxInPos** in the robot controller goes to high
(true). The box should be picked from the end of the conveyor and then
placed in the pallet, see Figure 3


<br/>

<p align="Center">
  <img src="images/abe372902769750a4d66dfd6e5c4022c66fe7493.jpg">
</p>

<p align="Center"><i> Figure 3 Euro pallet dimensions </i></p>


Notice that the arrangement of the boxes in the pallet changes,
depending on the level. This gives more stability to the load placed
in the pallet. Figure 4 shows the dimensions of the boxes and how many
levels (layers) of boxes should be placed. This figures also show the
arrangement of the boxes in the pallet depending on the level.


<br/>

<p align="Center">
  <img src="images/3cbf03b0d4a73913788f740147b4f0dee0a892a6.png">
</p>

<p align="Center"><i> Figure 4 Box dimensions and arrangement at pallet </i></p>


In order to grasp the boxes, a vacuum gripper is used. Place the
gripper on top of the boxes and then
activate the digital output **doVacuum** to grasp the box. Turn off
the same digital output to release the box. When the pallet gets completely loaded, the robot controller should
stop working.

## Considerations:

Manipulate the inputs manually, emulating that these signals come from
real sensors.

Consider all the boxes come in the center of the conveyor, and their
bottom is placed just on top of the conveyor.

Place the boxes in the pallets from top and **avoid collisions** with
other boxes.

# Task 1:

-   Unpack the project in **palletizing.rspag**

-   Run the **sample** rapid code within the Rapid module

-   Tip: Use the I/O system to force digital signals manually as
    depicted in Figure 5



<br/>

<p align="Center">
  <img src="images/52373e3629cc5440ba331c8961bc3935d55fe4e9.jpg">
</p>


<p align="Center"><i> Figure 5. Manipulation of digital signals </i></p>

# Task 2:

-   Solve the palletizing problem and generate the Rapid code

-   **Notice**: There is no need to make the actual simulation of the
    box moving from one point to another. It is enough that the robot
    performs the movements to correct positions

-   ## Tips:

-   Create work objects in the pallets to manipulate more easily your
    points

-   Use the measurement tool in robot studio, to determine distances
    within the models.

-   Use the command Offs to generate points in runtime by using one and
    then applying on it specific offsets

-   Use the creation of different work objects if you think that is an
    easier approach

#


# Bonus Task 2: Smart Components

## Objectives:

-   Learn the smart components of Robot Studio for simulating robotized
    tasks

-   Implement smart components in a palletizing task

## Requirements:

**Implement** **a simulation** of the next items with smart components of Robot Studio.

-   The movement of the boxes along the conveyor

-   The picking of the boxes from the conveyor by the vacuum tool
    attached to the robot

-   Placing and stacking the boxes in the pallet in the right layout.

-   You can add input signals to control the flow of the boxes into the
    conveyor if you wish. This item will simulate a button that the
    operator is pressing to feed boxes into the conveyor. This
    requirement is optional. Use it if it makes your debugging easier

**The palletizing routine must provide collision-free actions when palletizing the boxes.**



# 


 <a href="./Instructions">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>