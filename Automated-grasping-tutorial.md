In this tutorial, we will use higher-level actions that do all the steps
which have been demonstrated in the ["Grasping with Moveit" tutorial][grasp-moveit-tutorial].

This tutorial is structured in 3 parts:

- **Part 1:** Using a simple pre-generated grasp
- **Part 2:** Using a pre-computed grasp which is saved as a file
- **Part 3:** Using GraspIt! to compute the grasp on-line

**This is still under construction!!!**


This tutorial is kept very simple and only serves to learn the process. The launch files
used can be inspected to read more about the available parameters, and see which nodes are launched.
At a later time, an additional tutorial will be added which deals with the source code to control
the automated grasp execution. Until then, commented source code can be found in the nodes which are
launched by the launch files in this tutorial.

###Preparation

It is recommended to have done the ["Grasping with Moveit" tutorial][grasp-moveit-tutorial] to understand
the actions involved in the process.

###Part 1

This part of the tutorial guides you through the process using a simple pre-generated grasp.
The tutorial parts will refer to this part, as the process is essentially the same in all of the parts.

The pre-generated grasp will simply grasp the object from top. No real grasp planning is involved, so this will
probably only work for this particular tutorial.

####Step 1. Launch Jaco arm in Gazebo along with MoveIt

Use this launch file to load up Jaco in Gazebo including the [object information pipeline][object_info_wiki]
and the MoveIt! components for the Jaco:

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_complete.launch``

Or, if you would like to load the arm **using the Gazebo grasp plugin**, use the additional argument:

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_complete.launch load_grasp_fix:=true``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboHome.png|JacoInGazebo]]

Optionally, if you would like to see the internal state in MoveIt!, additionally launch RViz:

``roslaunch jaco_on_table_moveit jaco_on_table_rviz.launch``

####Step 2. Spawn & recognize cube & Execute grasp

Before you start the execution, make sure the launch process of Step 1. is finished. This usually is
the case if nothing is printed on the terminals for a couple of seconds.
Then, start the automated execution:

``roslaunch grasp_execution_jaco_tutorial simple_automated_grasp_execution.launch run_type:=1``

In some instances, the arm may still collide with the cube. This is because MoveIt! only checks collision
at intermediary joint trajectory points, but a collision may still occur in-between such points.
See also [this issue](https://github.com/JenniferBuehler/grasp-execution-pkgs/issues/2).
For now, if this happens, just try again, until a path is planned which does not collide with the cube.


###Part 2

In this tutorial, we will use a pre-generated grasp message which was saved to a file. For example,
this could have been done in a separate grasp planning step as follows (see also [this GraspIt! tutorial][graspit_service_tutorial]).
For this tutorial, there is a pre-generated grasp for the Jaco and the cube, but you may choose
to use files which you have generated yourself for that cube.

####Step 1 [optional]. Generate a grasp message

First, launch the GraspIt! service:

```
roslaunch grasp_planning_graspit_ros grasp_planning_service.launch  \
    results_output_directory:=<graspit-results-output-directory>``
```

Then, in a new terminal, add the robots and objects and do the planning:

```
roslaunch grasp_planning_graspit_ros graspit_add_robot_example.launch
roslaunch grasp_planning_graspit_ros graspit_add_object_example.launch load_table:=true
roslaunch grasp_planning_graspit_ros graspit_load_models_example.launch load_table:=true
roslaunch grasp_planning_graspit_ros graspit_eigengrasp_planner_client_example.launch output_dir:=<grasp-msgs-output-directory>
```

You may look at the first result to see if you want to use this grasp:

``rosrun inventor_viewer inventor_view <graspit-results-output-directory>/jaco_robot_small_cube_1.iv``

####Step 2. Execute automated grasp

Start the Jaco as in Part 1:

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_complete.launch load_grasp_fix:=true``

Then, execute the grasp:

```
roslaunch grasp_execution_jaco_tutorial simple_automated_grasp_execution.launch \
        run_type:=2 grasp_filename:=<grasp-msgs-output-directory>/Grasp_1.msg
```

In place of ``<grasp-msgs-output-directory>`` you can either use the directory you used in Step 1, or
you can use the directory in the examples:

```
roslaunch grasp_execution_jaco_tutorial simple_automated_grasp_execution.launch \
        run_type:=2 grasp_filename:=`rospack find jaco_graspit_sample`/example_grasps/Grasp_1.msg
```


###Part 3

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

TODO: insert example pics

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
