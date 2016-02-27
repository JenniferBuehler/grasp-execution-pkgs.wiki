This is a simple example to grasp a cube at a predefined position, using the Jaco arm on
the table which you can find in package [jaco_on_table][jaco_on_table] (part of repository [jaco-arm-pkgs][jaco-arm-pkgs]).

The cube is spawned at a fixed predefined position. Then,

* In Tutorial 1, the arm moves to a pre-defined state to grasp the cube.
* In Tutorial 2, you can use MoveIt! with RViz to move the arm to the grasp state.

This is meant to be an introductory tutorial. More details are provided in the [detailed grasping with MoveIt! tutorial][detailed-grasp-moveit-tutorial].

It is recommended to use the Gazebo "grasp fix" plugin the first time you run this
tutorial (the plugin is in package [gazebo_grasp_plugin][gazebo_grasp_plugin], which is part of repository [gazebo-pkgs][gazebo-pkgs]). 
You will have to use a command line argument in the instruction below to enable it.
Then, you may try the tutorial again without the grasp fix, and see whether the cube slips off the robot hand,
or the robot displays strange behaviour when grasping.

*Note about the grasp fix:* It may be possible to get the Jaco to grasp the cube
without it slipping out of the hand, by further adjusting the material properties of cube and fingers,
and maybe increasing the force applied by the robot. This however is not part of this tutorial.

### Tutorial 1

In this tutorial the arm is going to move to a pre-defined state to grasp. There is no motion planner,
so there will be no smooth trajectory execution, and it will only work for the exact cube pose used
in this tutorial.

**Step 1. Start up Jaco arm**

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_controlled.launch``

Or, if you would like to load the arm **using the Gazebo grasp plugin**, use the additional argument:

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_controlled.launch load_grasp_fix:=true``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboHome.png|JacoInGazebo]]


**Step 2. Spawn the cube and move the arm**

The arm will move to the pre-defined state in two steps: First, it will move in pre-grasp state,
then it will move to to the grasp state, but without doing the grasp yet. The two steps are
required because there is no real motion planning, and not using the pre-grasp state will make it
sweep the cube off the table.

``roslaunch grasp_execution_jaco_tutorial spawn_and_reach_test_cube.launch``

*Or do both steps separately:*
```
rosrun gazebo_test_tools cube_spawner cube1 0.2 0 0.76 robot_base
rosrun grasp_execution_jaco_tutorial set_arm_to_cube_test
```

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboCubePreGrasp.png|CubeInRviz]]

**Step 3. Grasp the cube**

Now, you can grasp the cube. If you are using the Gazebo grasp plugin, a notice that the
cube has been attached should be printed in the terminal where you launched Gazebo.

``rosrun grasp_execution_jaco_tutorial grasp_cube_test``

**Step 4. "Home" the arm**

Move the arm to the default pose (or it could be any other pose) so that it lifts the cube:

``rosrun grasp_execution_jaco_tutorial set_arm_to_cube_test --home --no-fingers``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboHoldingCubeHome.png|CubeInRviz]]

**Step 5. [optional] Move the arm again**

You can optionally re-place the object where the arm originally picked it up from.
So the arm will need to move back into the grasp pose, except this time with the fingers still
closed, as the object is only released/ungrasped in the next step.

If you are doing this the first time, it is recommended to skip this step to
see how the cube is being dropped in the next step.

``rosrun grasp_execution_jaco_tutorial set_arm_to_cube_test --no-fingers``

**Step 6. Ungrasp the cube**

``rosrun grasp_execution_jaco_tutorial grasp_cube_test --ungrasp``

If you are using the Gazebo grasp plugin, a notice should be printed that the object was detached.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboCubeUngrasped.png|CubeInRviz]]


### Tutorial 2: Additional use of MoveIt!

You may also try to use MoveIt! to move the arm into the grasp pose.
This is meant to be a quick introductory tutorial.
More details will be provided in the [detailed grasping with MoveIt! tutorial][detailed-grasp-moveit-tutorial].
Other resources are 
* [object information pipeline in MoveIt!][moveit-pkgs-object-info] in the repository [moveit-pkgs][moveit-pkgs]
* [object information service in Gazebo][gazebo-pkgs-object-info] in the repository [gazebo-pkgs][gazebo-pkgs]

**Step 1. Launch Jaco arm in Gazebo**

As opposed to Tutorial 1, we will also need to load the Gazebo object information service
and fake object recognition (see also [this wiki page][gazebo-pkgs-object-info] in the repository
[gazebo-pkgs][gazebo-pkgs]). This is needed so MoveIt! gets information about the object, and we can see
it in RViz as well.     
Use this launch file to load up these services additionally to the Jaco arm:

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_objects_controlled.launch``

Or, if you would like to load the arm **using the Gazebo grasp plugin**, use the additional argument:

``roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_objects_controlled.launch load_grasp_fix:=true``

**Step 2. Start up MoveIt and RVIZ**

In a new terminal, load up MoveIt! and RViz:

``roslaunch jaco_on_table_moveit jaco_on_table_moveit_rviz.launch``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRViz.png|JacoInRviz]]

**Step 3. Spawn & recognize cube**

Now, spawn the cube and "recognize" the object, so that it is forwarded to MoveIt!.
It should also appear in RViz as bright green after you execute the second command.

```
rosrun gazebo_test_tools cube_spawner cube1 0.2 0 0.76 robot_base
rosrun gazebo_test_tools fake_object_recognizer_cmd cube1 1
```

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRVizCubeClose.png|CubeInRviz]]

**Step 4. Position the arm**

You can now either (a) use the MoveIt! RViz plugin to position the arm to grasp the
cube, or (b) you
can move the arm to the fixed position (like in Tutorial 1) and then do fine adjustments
to the position with MoveIt!. 
To do (a), use the interactive marker and then go on "Plan & Execute".  
To do (b):

``rosrun grasp_execution_jaco_tutorial set_arm_to_cube_test --no-fingers``

In this case, you may have to reset the MoveIt! RViz plugin to display the "current state" as goal
state, so the yellow display of the arm adjusts to the current arm position, which we have just changed
outside MoveIt!.
Here is how it looks like if you have to change the goal state settings:

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRVizCubePreGraspFalseGoalState.png|CubeInRviz]]



**5. Continue as in Tutorial 1**

The rest of this tutorial is identical to Tutorial 1, starting from Step 3.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRVizHoldingCubeHome.png|CubeInRviz]]

[jaco_on_table]: https://github.com/JenniferBuehler/jaco-arm-pkgs/tree/master/jaco_tutorial/jaco_on_table
[jaco-arm-pkgs]: https://github.com/JenniferBuehler/jaco-arm-pkgs
[gazebo-pkgs]: https://github.com/JenniferBuehler/gazebo-pkgs
[gazebo_grasp_plugin]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_grasp_plugin
[gazebo-pkgs-object-info]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Object-information-and-recognition
[moveit-pkgs]: https://github.com/JenniferBuehler/moveit-pkgs
[moveit-pkgs-object-info]: https://github.com/JenniferBuehler/moveit-pkgs/wiki/Object-information-pipeline
[detailed-grasp-moveit-tutorial]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/Detailed-tutorial-for-grasping-with-MoveIt
