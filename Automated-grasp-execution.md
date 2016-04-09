*This documentation is in beta and will be improved*

The automated execution as demonstrated in the [automated grasp tutorial][auto_grasp_tutorial]
uses several ROS actions and services, some of them provided in the package [grasp_execution][grasp_execution_wiki].
To grasp an object, the robot needs to take at least the following
steps:

1. **Object recognition** to locate the object to be grasped at a pose in the world.
2. **Grasp planning** to obtain details of the grasp, such as the required end effector pose and the joint state. Results come in a [manipulation_msgs/Grasp.msg][Grasp.msg] (identical to the one now kep in moveit_msgs).
    The end effector pose is returend *relative to the object*, so that the resulting grasp(s) can be used at any object pose.
3. **Reach planning** to obtain a motion plan to reach the arm to the grasp position. 
    Results come as [trajectory_msgs/JointTrajectory.msg][JointTrajectory.msg].
    This step also covers collision checking for the end effector at the grasp pose.
    If there are several eligible grasps (e.g. from a grasp database), some may not actually be
    viable at the current object pose, due to collisions with the environment (e.g. the table).
    An implementation of this step can choose any strategy to 
    determine which grasp is selected for execution in the next steps.
4. **Reach** the arm according to the resulting motion plan of the reach planning step.
5. **Grasp** the object *if* the precondiions are fulfilled, meaning the *reach*
    action was successful and the arm is at the required target pose for grasping. 


The diagram depicts the order of the ROS services and actions used by the automated grasp executor to achieve the grasping task (omitting the object recognition step).
Note that not all data passed around is depicted in the diagram for the sake of clarity.    

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/GraspActions.png|GraspActions]]

*Notes about the individual steps in the diagram:*

* **Grasp planning**: this could be any service to return eligible grasps, either from a database, or by on-line grasp planning.
* **Reach planning**: the *Pose* object in the dataflow is the end effector target pose.
* **Reaching**: The joint trajectory execution should be controlled by velocity commands.
    See also [this wiki page][velocity-controlled-execution] for an explanation why.
* **Grasping**: The *Pose* object is the actual *current* end effector pose, to be used for the eligibility check.
    Several *JointTrajectory* instances
    are actually passed: For the actual grasp, and optionally also for the approach and retreat movements.
    While the *Grasp* action handles eligibility checking and possible approach/retreat actions, the *GraspControl* action
    can have various implementations for the actual opening/closing movement (e.g. more advanced implementations operate
    with force feedback, while simple onces just close the grippers).
    Please also refer to the documentation in [grasp_execution][grasp_execution_wiki] which describes the
    action [Grasp.action][Grasp.action] and [GraspControl.action][GraspControl.action] in more detail.

A helper class for getting started with programming the grasping task as described is provided in [SimpleAutomatedGraspExecution][SimpleAutomatedGraspExecution].
It can be derived to vary implementation. There are currently 3 implementations of it, which only vary in how
they do the grasp planning. They are used in the three parts of the [automated grasp tutorial][auto_grasp_tutorial]:

* [SimpleAutomatedGraspFromTop][SimpleAutomatedGraspFromTop] uses a simple hard-coded grasp from top, and will probably only work for the Jaco robot used in the tutorials.
* [SimpleAutomatedGraspFromFile][SimpleAutomatedGraspFromFile] loads a specific grasp result from a file and uses this
* [SimpleAutomatedGraspOnlinePlanning][SimpleAutomatedGraspOnlinePlanning] does the grasp planning on-line using the GraspIt! grasp planner
  with the ROS services of [grasp_planning_graspit_ros][grasp_planning_graspit_ros]. It loads the model to the GraspIt! world and puts it on a table before doing the grasp planning (as support surface).

Parameters for the simple automated grasp execution can be set in a .yaml file in the format given in [SimpleAutomatedGraspTemplate.yaml][SimpleAutomatedGraspTemplate.yaml] (see for example
the [instantiation for the jaco tutorials][SimpleAutomatedGrasp.yaml]: ``rosed grasp_execution_jaco_tutorial SimpleAutomatedGrasp.yaml``).

While the execution is running, the [object infromation pipeline][object_information_pipeline] has to be running in order to keep track of possible object
movements and update the MoveIt! environment. The /tf environment needs to be updated, including the position of the object (class [ObjectTFBroadcaster][ObjectTFBroadcaster] can be used
to help with this, it is automatically launched in [the tutorials][auto_grasp_tutorial]).



As the names of the current implementations suggest, there are a number of limitations,
because this only serves as an example implementation.
All implmentations are at a simple level and can be improved. Some specific points:

* In the grasp planning step: class [SimpleAutomatedGraspOnlinePlanning][SimpleAutomatedGraspOnlinePlanning] only runs once and takes the first result as the only eligible grasp.
* In the reach planning step: all [SimpleAutomatedGraspExecution][SimpleAutomatedGraspExecution] implementations only support *one* (the first) eligible grasp. It does *not* iterate
  through all grasps and find any currently eligible grasp.
* There is no failure recovery. For example, if the reach has not been accurate enough (or the object has moved slightly) and therefore
    the grasp eligibility criteria do not hold any more, no new reach plan is made to account for any changes in the environment.


[ObjectTFBroadcaster]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs_tools/include/object_msgs_tools/ObjectTFBroadcaster.h
[Grasp.msg]: http://docs.ros.org/jade/api/moveit_msgs/html/msg/Grasp.html
[JointTrajectory.msg]: http://docs.ros.org/jade/api/trajectory_msgs/html/msg/JointTrajectory.html
[GraspControl.action]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution_msgs/action/GraspControl.action
[Grasp.action]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution_msgs/action/Grasp.action
[grasp_execution]: https://github.com/JenniferBuehler/grasp-execution-pkgs/tree/master/grasp_execution
[grasp_execution_wiki]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/grasp_execution 
[convenience-pkgs]: https://github.com/JenniferBuehler/convenience-pkgs
[convenience-pkgs-wiki]: https://github.com/JenniferBuehler/convenience-pkgs/wiki
[jaco-arm-pkgs]: https://github.com/JenniferBuehler/jaco-arm-pkgs
[ArmComponentsNameManager]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/arm_components_name_manager/include/arm_components_name_manager/ArmComponentsNameManager.h
[arm_components_name_manager]: https://github.com/JenniferBuehler/convenience-pkgs/tree/master/arm_components_name_manager
[init_params.launch]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/arm_components_name_manager/launch/init_params.launch
[JointsTemplate.yaml]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/arm_components_name_manager/config/JointsTemplate.yaml
[arm-components-name-manager-wiki]: https://github.com/JenniferBuehler/convenience-pkgs/wiki/Arm-components-name-manager
[SimpleGraspControlServer]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution/include/grasp_execution/SimpleGraspControlServer.h
[GraspActionServer]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution/include/grasp_execution/GraspActionServer.h
[SimpleGraspActionServer]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution/include/grasp_execution/SimpleGraspActionServer.h
[simple-grasping-tutorial]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/Grasping-with-Jaco-in-Gazebo
[grasp_execution]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/grasp_execution
[object_information_pipeline]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/Object-information-pipeline
[SimpleAutomatedGraspExecution]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution/include/grasp_execution/SimpleAutomatedGraspExecution.h
[SimpleAutomatedGraspFromTop]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution/include/grasp_execution/SimpleAutomatedGraspFromTop.h
[SimpleAutomatedGraspFromFile]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution/include/grasp_execution/SimpleAutomatedGraspFromFile.h
[SimpleAutomatedGraspOnlinePlanning]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution/include/grasp_execution/SimpleAutomatedGraspOnlinePlanning.h
[SimpleAutomatedGraspTemplate.yaml]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution/config/SimpleAutomatedGraspTemplate.yaml
[SimpleAutomatedGrasp.yaml]: https://github.com/JenniferBuehler/grasp-execution-pkgs/blob/master/grasp_execution_jaco_tutorial/config/SimpleAutomatedGrasp.yaml
[auto_grasp_tutorial]: https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/Automated-grasping-tutorial
[grasp_planning_graspit_ros]: https://github.com/JenniferBuehler/graspit-pkgs/wiki/grasp_planning_graspit_ros
[velocity-controlled-execution]: https://github.com/JenniferBuehler/jaco-arm-pkgs/wiki/Controlling-joints-with-velocity-commands
