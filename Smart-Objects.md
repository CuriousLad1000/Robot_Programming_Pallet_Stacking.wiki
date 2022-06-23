## Smart Objects

Smart Objects: Regular objects created in Robot studio can be made to
simulate real environment behaviours by using *ABB's Smart Components*.
Using Smart components, objects can be animated to simulate real
environment such as a moving conveyor with packages arriving when a
particular condition is satisfied.

In our case sensor at the end of moving conveyor created by smart
components gets triggered when a Box (also created by smart component)
hits the sensor point. We can program the logic to time it perfectly to
trigger our Robot to move only when the sensor's state changes to high.

This can be done by simple logic interface available inside the smart
components.

<br/>

<p align="Center">
  <img src="images/8cb3d5a290ed2b1a4ed693eb2f1ae98bf615fc22.png">
</p>

<br/>
<br/>

Going to Modeling Tab and selecting Smart Component from the section
will open this tab where you can define a new smart component and assign
the component logics and its bindings (How it interacts with other
components) to other components.

**SC_InFeeder:** A group of smart components that has

-   A [line senso]{.ul}r component that is used to detect if the box is
    in position and sends a SensorOut signal if it detects a box
    touching that sensor.

-   A [Source]{.ul} component is used to create a duplicate of an item
    used as a source. Here, we are using Box as a source to add it to
    conveyor whenever it detects the conveyor is empty. (from line
    sensor signal)


<br/>
<br/>

<p float="center">
  <img src="images/132170d45046f254764fc6d8407aa411b6dbedc0.png">
  <img src="images/a8bdbfd4691c2c2de3533af4c79ddf04c5ccd2c8.png">
</p>

<br/>
<br/>


**SC_InFeeder's Logic Flow:**


<br/>

<p align="Center">
  <img src="images/3da83ef498e114ca2fb247c71ead1891f9ef952d.png">
</p>

<br/>
<br/>

This component generates Output to "**doBoxinPos**" (0/1). Robot waits
for this signal to go high to acknowledge that the box is in position on
the conveyor and it can pick it up.

Here, **NOT gate logic** is used to trigger source only if line sensor
detects that there's no other object on the conveyor.

**SC_OutFeeder:** OutFeeder has several components

-   EPAL Euro pallet: Used as a static object to hold the boxes picked
    by the robot. Taking the height of this pallet and adjusting its
    Physics floor (in Modeling Tab) will give it solid base on which we
    can put the boxes.

-   PlaneSensor: Placed on top of the Euro pallet to indicate when the
    box touches the pallet's surface.

-   Sink: Used to destroy objects, here, we are not using it, otherwise
    it would delete the box object which is used as a source to create
    copies of box.

**SC_Vacuum Tool:** Used to make the end-effector functional. In this
case it is a vacuum tool.

-   Attacher: used to attach an object to the component when it receives
    a signal. Here, it attaches the gripper to the box in the conveyor
    belt. When attaching is complete, it sends out a signal.

-   Detacher: Does exactly the opposite of Attacher, it detaches the
    objects attached using Attacher. Takes an input signal to detach and
    sends an output when process is complete.

-   Another Line sensor is used to indicate when the gripper touches the
    box and to trigger the Attacher.


**Logic Flow:**


<br/>

<p align="Center">
  <img src="images/039bb33da4135e6edb695782a9cebcb05086f2f4.png">
</p>

<br/>
<br/>

-   While grabbing the box

    -   Takes I/P (1) signal from **diAttach**, triggers the Line
        sensor.

    -   line sensor detects the box and triggers the Attacher and sends
        confirmation to doAttached as (1).

-   While releasing the box.

    -   takes I/P (0) from **diAttach,** converts to high logic via
        **NOT gate.**

    -   Triggers the Detacher and sends confirmation to doAttached as
        (0).



# 

 <a href="./Instructions">
  <img src="images/Back.png" align="left" width="50" height="50" >
</a> 

 <a href="./Robot-programming-Logic">
  <img src="images/Next.png" align="right" width="50" height="50">
</a>