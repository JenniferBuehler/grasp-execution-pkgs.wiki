In this tutorial, we will use higher-level actions that do all the steps
which have been demonstrated in the ["Grasping with Moveit" tutorial][grasp-moveit-tutorial].

This tutorial is structured in 3 parts:

- **Part 1:** Using a simple pre-generated grasp
- **Part 2:** Using a pre-computed grasp which is saved as a file
- **Part 3:** Using GraspIt! to compute the grasp on-line

**This is still under construction!!!**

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

``roslaunch grasp_execution_jaco_tutorial simple_automated_grasp_execution.launch run_type:=1``

In some instances, the arm may still collide with the cube. This is because MoveIt! only checks collision
at intermediary joint trajectory points, but a collision may still occur in-between such points.
See also [this issue](https://github.com/JenniferBuehler/grasp-execution-pkgs/issues/2).
For now, if this happens, just try again, until a path is planned which does not collide with the cube.


###Part 2

In this tutorial, we will use a pre-generated grasp message which was saved to a file. For example,
this could have been done in a separate grasp planning step.

For this tutorial, there is a pre-generated grasp for the Jaco and the cube, but you may choose
to use files which you have generated yourself for that cube.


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
