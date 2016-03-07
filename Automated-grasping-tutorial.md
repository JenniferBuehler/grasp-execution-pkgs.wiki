In this tutorial, we will use higher-level actions that do all the steps
which have been demonstrated in the ["Grasping with Moveit" tutorial][grasp-moveit-tutorial].


###Preparation

It is recommended to have done the ["Grasping with Moveit" tutorial][grasp-moveit-tutorial] to understand
the actions involved in the process.


###Step 1. Launch Jaco arm in Gazebo

Use this launch file to load up Jaco in Gazebo including the [object information pipeline][object_info_wiki]:

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_objects_controlled.launch``

Or, if you would like to load the arm **using the Gazebo grasp plugin**, use the additional argument:

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_objects_controlled.launch load_grasp_fix:=true``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboHome.png|JacoInGazebo]]

###Step 2. Start up MoveIt and RVIZ

In a new terminal, load up MoveIt! and RViz:

``roslaunch jaco_on_table_moveit jaco_on_table_moveit_rviz.launch``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRViz.png|JacoInRviz]]

###Step 3. Spawn & recognize cube

Now, spawn the cube and "recognize" the object, so that it is forwarded to MoveIt!.
It should also appear in RViz as bright green after the cube has been "recognized".

``roslaunch gazebo_test_tools spawn_and_recognize_cube.launch``

*Or do both steps separately:*

```
rosrun gazebo_test_tools cube_spawner cube1 0.2 0 0.76 robot_base
rosrun gazebo_test_tools fake_object_recognizer_cmd cube1 1
```

You may also spawn the cube at another position in the first command.
The *cube_spawner* tool takes as agruments:
* The name of the cube which you must use later to refer to it
* The x,y,z coordinates where to spawn the cube
* The *Gazebo* link name (not necessarily equal to the */tf* link name!) relative to which the pose is given.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRVizCubeClose.png|CubeInRviz]]

### Under construction


While this is not finished, you can do **all of step 3** *including* moving the
arm to the pre-defined position:

``roslaunch grasp_execution_jaco_tutorial spawn_and_reach_test_cube.launch``

Then, grasp the cube:

``roslaunch grasp_execution test_grasp.launch object_name:=cube1 robot_namespace:=jaco``

Then, move "home":

``rosrun grasp_execution_jaco_tutorial set_arm_to_cube_test --home --no-fingers``

Ungrasp the cube:

``rosrun grasp_execution_jaco_tutorial grasp_cube_test --ungrasp``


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
