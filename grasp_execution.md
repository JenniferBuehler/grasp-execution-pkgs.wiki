The package [grasp_execution][grasp_execution] offers the following components:

* A simple grasp control server which executes actions of type [GraspControl.action][GraspControl.action]


### Test the simple grasp control server

The "simple grasp control server" implemented in class [SimpleGraspControlServer][SimpleGraspControlServer]
accepts an action of type [GraspControl.action][GraspControl.action] and then publishes
a ``sensor_msgs/JointState`` message with the grasp joint state to a topic which uses JointState messages to control the
arm. No complex trajectory execution is supported, hence the name "simple".

You can launch the simple grasp control server with the following launch file:

``roslaunch grasp_execution simple_grasp_control_server.launch robot_namespace:=<your-robots-namespace>``

where ``<your-robots-namespace>`` is the namespace of your robot used for the ROS
parameters for [the arm components name manager][arm-components-name-manager-wiki]
in the repository [convenience-pkgs][convenience-pkgs-wiki]. This will just launch the
server for the [GraspControl.action][GraspControl.action]. 

The launch file for the Jaco arm examples already loads the parameters *and* the simple grasp server for you, so 
if you just want to test the simple grasp action server, start up the Jaco example first:

``roslaunch roslaunch grasp_execution_jaco_tutorial jaco_on_table_gazebo_objects_controlled.launch``


Then, you can use this test client to generate an action request which simply closes the gripper:

``roslaunch grasp_execution_jaco_tutorial test_grasp_control.launch``

And with the following arguments to open the gripper again:

``roslaunch grasp_execution_jaco_tutorial test_grasp_control.launch closing_action:=false target_angles:=0.05``

[GraspControl.action]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution_msgs/action/GraspControl.action
[grasp_execution]: https://github.com/JenniferBuehler/grasp-execution-pkgs/tree/master/grasp_execution
[convenience-pkgs]: https://github.com/JenniferBuehler/convenience-pkgs
[convenience-pkgs-wiki]: https://github.com/JenniferBuehler/convenience-pkgs/wiki
[ArmComponentsNameManager]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/arm_components_name_manager/include/arm_components_name_manager/ArmComponentsNameManager.h
[arm_components_name_manager]: https://github.com/JenniferBuehler/convenience-pkgs/tree/master/arm_components_name_manager
[init_params.launch]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/arm_components_name_manager/launch/init_params.launch
[JointsTemplate.yaml]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/arm_components_name_manager/config/JointsTemplate.yaml
[arm-components-name-manager-wiki]: https://github.com/JenniferBuehler/convenience-pkgs/wiki/Arm-components-name-manager
[SimpleGraspControlServer]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution/include/grasp_execution/SimpleGraspControlServer.h
