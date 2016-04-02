This tutorial will demonstrate the use of higher-level actions that do all the steps
which have been shown in the ["Grasping with Moveit" tutorial][grasp-moveit-tutorial].

This tutorial is structured in 3 parts:

- **Part 1:** Using a simple hand-crafted grasp
- **Part 2:** Using a pre-computed grasp which is saved as a file
- **Part 3:** Using GraspIt! to compute the grasp on-line


The tutorial is kept simple and is meant to illustrate the processes of grasp planning and
execution. No source code is included in the tutorial.
The launch files used in the tutorial are commented, so it is recommended to look at the
files to learn more about the available parameters and the required nodes.

At a later time, an additional tutorial will be added which deals with the source code to control
the automated grasp execution. Until then, the documented source code of the nodes launched in this tutorial
should help to get started with developing.


**Important note**    
In some instances, the arm may still collide with the object. This in turn may stall the arm movement and
the execution - then, the process needs to be aborted with [Ctrl+C].    
*Why?* Collisions can happen because MoveIt! only checks collision
at intermediary joint trajectory points, but a collision may still occur in-between such points.
See also [this issue](https://github.com/JenniferBuehler/grasp-execution-pkgs/issues/2).
For now, if this happens, just abort and re-start the tutorial part you are just doing, and try again 
until a path is planned which does not collide with the object.

###Preparation

It is recommended to have done the ["Grasping with Moveit" tutorial][grasp-moveit-tutorial] to understand
the actions involved in the process.


###All parts first step: Launch Jaco arm in Gazebo

For all the tutorial parts, the first step is to launch the Jaco arm in Gazebo,
including the [object information pipeline][object_info_wiki]
and the MoveIt! components for the Jaco:

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_complete.launch``

Or, if you would like to load the arm using the [Gazebo grasp plugin][gazebo_grasp_plugin_wiki], use the additional argument:

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_complete.launch load_grasp_fix:=true``


Before you start the grasp execution in each part of the tutorial, make sure this launch process is finished.
This usually is the case when the MoveIt! status message is printed.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboHome.png|JacoInGazebo]]

Optionally, if you would like to see the internal state in MoveIt!, additionally launch RViz in a separate terminal:

``roslaunch jaco_on_table_moveit jaco_on_table_rviz.launch``


###Part 1: Hand-crafted grasp

This part of the tutorial will use a simple hand-crafted grasp for the Jaco hand, which 
will simply grasp the object from top.

```
roslaunch grasp_execution_jaco_tutorial simple_automated_grasp_execution.launch \
    run_type:=1
```

This will also spawn & regocnize the cube. The ``run_type`` argument is to start Part 1 of the tutorial.
The arm will reach for the object, grasp it, then move to its "home" position, and drop the 
cube again.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboGraspFromTop.png|JacoInGazebo]]


###Part 2: Grasp from file

Now, we will use a pre-generated grasp message saved in a file.
For example, a grasp file could have been generated in a separate grasp planning
step (see also [this GraspIt! tutorial][graspit_service_tutorial]).

For this tutorial, a pre-generated grasp file is provided for the Jaco and the cube, but you may instead choose
to use other grasp files.

####Step 1 [optional]. Generate a grasp

You may want to generate your own grasp.
For convenience and quick reference, here is a quick recap of [this GraspIt! tutorial][graspit_service_tutorial].
Note that you will have to load the table as well in order to get a grasp which does not collide with
the support surface. This can be done with the argument ``load_table:=true`` as shown in the commands below.

First, launch the GraspIt! service:

```
roslaunch grasp_planning_graspit_ros grasp_planning_service.launch  \
    results_output_directory:=<graspit-results-output-directory>``
```

Then, in a new terminal, add the robots and objects to the database, and do the grasp planning:

```
roslaunch grasp_planning_graspit_ros graspit_add_robot_example.launch
roslaunch grasp_planning_graspit_ros graspit_add_object_example.launch \
    load_table:=true
roslaunch grasp_planning_graspit_ros graspit_load_models_example.launch \
    load_table:=true
roslaunch grasp_planning_graspit_ros graspit_eigengrasp_planner_client_example.launch \
     output_dir:=<grasp-msgs-output-directory>
```

You may look at the first result to see if you want to use this grasp:

```
rosrun inventor_viewer inventor_view \
    <graspit-results-output-directory>/jaco_robot_small_cube_1.iv
```

The viewer will show the table from a camera perspective such that the Jaco arm would be mounted
on the back-right corner.
For example, here is one Grasp shown by the inventor viewer (left) and executed in Gazebo (right):

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/GraspItGraspSide1.png|JacoInGazebo]]

It does not matter that the table dimensions are different, as only the support surface matters.
 
####Step 2. Execute automated grasp

Execute the grasp which is provided for the tutorial:

```
roslaunch grasp_execution_jaco_tutorial simple_automated_grasp_execution.launch \
        run_type:=2 grasp_filename:=`rospack find jaco_graspit_sample`/example_grasps/Grasp_1.msg
```

Or, to use another grasp message, for example one you generated in Step 1: 

```
roslaunch grasp_execution_jaco_tutorial simple_automated_grasp_execution.launch \
        run_type:=2 grasp_filename:=<grasp-msgs-output-directory>/Grasp_<i>.msg
```

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboGraspSide1.png|JacoInGazebo]]

###Part 3: On-line grasp planning

This part is going to do the grasp planning on-line. This is quite slow and not really suitable for
real-time applications, but it demonstrates that it can be done.

####Step 1

Specify the additional parameter ``load_graspit_planner`` when launching the robot.
The argument ``planning_results_directory`` specifies the directory where the resulting grasp worlds and inventor files will be saved.

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_complete.launch load_grasp_fix:=true load_graspit_planner:=true planning_results_directory:=<your-results-path>``

####Step 2

The argument ``results_directory`` is optional and can be used to save the resulting grasp messages (not the GraspIt! inventor/world files,
they are saved in the path specified in the last command). You can then use the results as described in Part 2. Skip this parameter
to not save the files.

``roslaunch grasp_execution_jaco_tutorial simple_automated_grasp_execution.launch run_type:=3 results_directory:=<your-results-path>``



This process will take a while. You can watch the output in the terminal of Step 1.
There is a good chance that the execution will fail, because the grasp planner resulted in a end effector pose which the 
arm cannot achieve.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/GraspItGraspTop.png|JacoInGazebo]]
[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/GraspItGraspSide1.png|JacoInGazebo]]
[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/GraspItGraspBack.png|JacoInGazebo]]

You can find the GraspIt!/inventor files in the result directory of Step 1, and inspect them with the inventor viewer to
see which grasp it was that was intended. In this simple tutorial program, only the first result is tried for execution:

``rosrun inventor_viewer inventor_view <planning_results_directory>/jaco_AutomatedGraspObject_1.iv``

You can also ispect the grasp messages created, which are saved in the directory you specified earlier.
All results are also saved as human-readable strings:

``vim <your-results-path>/Grasp_1_string.msg``


[jaco_on_table]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_tutorial/jaco_on_table
[jaco-arm-pkgs]: https://github.com/JenniferBuehler/jaco-arm-pkgs
[gazebo-pkgs]: https://github.com/JenniferBuehler/gazebo-pkgs
[gazebo_grasp_plugin]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_grasp_plugin
[gazebo_grasp_plugin_wiki]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/The-Gazebo-grasp-fix-plugin 
[gazebo-pkgs-object-info]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Object-information-and-recognition
[moveit-pkgs]: https://github.com/JenniferBuehler/moveit-pkgs
[moveit-pkgs-object-info]: https://github.com/JenniferBuehler/moveit-pkgs/wiki/Object-information-pipeline
[moveit-pkgs-object-tutorial]: https://github.com/JenniferBuehler/moveit-pkgs/wiki/Object-information-pipeline-tutorial
[simple-grasp-tutorial]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/Grasping-with-Jaco-in-Gazebo
[object_info_wiki]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/Object-information-pipeline
[grasp-moveit-tutorial]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/Grasping-with-Jaco-in-Gazebo-with-MoveIt
[Grasp.action]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution_msgs/action/Grasp.action
[grasp_action_wiki]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/Grasp-actions
[graspit_service_tutorial]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/GraspIt-API-ROS-Wrapper
