**Under construction:** Only the first part of this tutorial is completed.

This tutorial guides you through the process of executing a simple grasp with
the example Jaco hand in Gazebo. The full testing pipeline is described here
so that it will be possible to identify possible errors in the node connections
early on and correct them.

### Preparation

It is recommended that you check whether the set-up of the object information
pipeline is working first. More information about the object information pipeline
is given in the background section below.
A tutorial on how to test the pipeline with MoveIt! and the Jaco arm in Gazebo
is included on [this wiki page of the moveit-pkgs repository][moveit-pkgs-object-wiki].

### Load required ROS parameters

First, you need to set the required ROS parameters for loading the Gazebo object
information service and fake object recognition. This will be needed as soon as Gazebo is launched.
At the same time, this launch file loads up the MoveIt! collision object generator:

``roslaunch object_moveit gazebo_object_recognition.launch``

### Start up Gazebo, MoveIt! and RVIz

First, start jaco_on_table with joint controls in Gazebo:

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboHome.png|JacoInGazebo]]

And then, in another terminal, also start MoveIt! and RViz:

``roslaunch jaco_on_table_moveit jaco_on_table_moveit_rviz.launch``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRViz.png|JacoInRviz]]

### Spawn a cube in Gazebo

Spawn a cube named "cube1" into the gazebo world, and 
drop it at height *z=1* so that it falls on the table.
If the robot moved away from the origin, change the x
and y coordinates slightly.

In a new terminal:

``rosrun gazebo_test_tools cube_spawner cube1 0 0 1``

This test spawner takes as agruments:

* the name of the cube which you must use later to refer to it
* The x,y,z coordinates where to spawn the cube

The cube should now have ended up on the table:

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboCube.png|JacoInGazebo]]

### "Recognize" the cube

Now the robot will have to "recognize" the cube before
the robot can grasp it. Because our example set-up does not have sensors
and real object recognition running, we are going to do this manually, using
a "fake" object recognition.

The "fake object recognisier" (see also background section below,
subject "object information pipeline") is a node which continuously recognises the 
specified objects in the scene. It then publishes its current details to Moveit!.

You can start the fake object recognition for "cube1" with the following command.
You may use the same terminal you used to spawn the cube:

``rosrun gazebo_test_tools fake_object_recognizer_cmd cube1 1``

For more information about this subject, please also refer to the
background section ("object information pipeline") below.

### Check for the cube in RViz

After we have "recognized" the object, the cube should be seen
in RViz in **bright green** at the exact same pose as it is in Gazebo.

If the cube does *not* pop up in Gazebo, probably the publishers/subscribers
and servers/clients are not properly connected. Refer to the background section
below ("object information pipeline") for more details.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRVizCubeNoCollision.png|CubeInRviz]]

### Check for cube reachability

Dragging the visual marker in RViz, see if the cube is actually reachable
for the arm. Because the robot has been spawned into the world, it has
probably moved when settling in, and is not exactly at the origin.

In this example, it is actually hard to reach for the cube with a specific
grasp pose:

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboCubeFarReach.png|JacoInGazebo]]

If this is the case, try to spawn the cube a bit closer to the arm.


# Background

## Background: The object information pipeline

The recognition of objects when working with Gazebo is handled by several nodes.
There is a dataflow of object information between those nodes, which is briefly explained
in the following. For more detailed information about the nodes involved, please
also refer to the following wiki pages of [gazebo-pkgs][gazebo-pkgs-object-wiki] and
[moveit-pkgs][moveit-pkgs-object-wiki].
In the following, particular notion is only given to ROS parameters required to connect the data flow.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/ObjectPipeline.png|ObjectPipeline]]

A tutorial on how to test the pipeline with MoveIt! and the Jaco arm in Gazebo
is included on [this wiki page of the moveit-pkgs repository][moveit-pkgs-object-wiki].

**Node 1. Gazebo object information service**

The "Gazebo object information service" provides a service which can be used to request object
information out of Gazebo.

Check the following ROS parameters:

``rosed gazebo_state_plugins GazeboObjectInfo.yaml``

Pay attention to the topic set in the parameter *request_object_service*, as you will
need to use the same in Nodes 2) and 3). 

**Node 2. MoveIt! collision object generator**

The "MoveIt! collision object generator" in package [object_moveit][object_moveit]
subscribes to messages of type [object_msgs/Object][Object.msg], 
converts them to the right message type accepted by MoveIt!, and then forwards
that information to MoveIt! every time such a [object_msgs/Object][Object.msg] message arrives.

The parameters of this ROS node can be set in:

``rosed object_moveit CollisionObjectsGenerator.yaml``

* Make sure that *moveit_get_planning_scene_topic* and *collision_object_topic* are
    set to the right topic names of MoveIt!, but the defaults should normally work.
* Important is the parameter *request_object_service* which has to be the same as
    in the Gazebo object info service (see Node 1. above).
* Also pay attention to the *world_objects_topic* which will need to be the same
    for the fake object detection (see Node 3. below).


**Node 3. Fake object recognition**

The "fake object recognition" can be used to simulate
recognition of some objects in the scene.
For each object recognized, it will send out an [object_msgs/Object][Object.msg]
message which can be received by the MoveIt! collision object
generator (Node 2 above).

Parameters for the fake object recognizer can be set in

``rosed gazebo_test_tools FakeObjectRecognizer.yaml``

* *objects_topic* should be the same as for the MoveIt! collision object
    generator (Node 2. above), where the ROS parameter is named *world_objects_topic*.
* *request_object_service* has to be the same as
    in the Gazebo object info service (see Node 1. above).


[gazebo_state_plugins]: https://github.com/JenniferBuehler/gazebo-pkgs/tree/master/gazebo_state_plugins 
[object_moveit]: https://github.com/JenniferBuehler/moveit-pkgs/tree/master/object_moveit
[Object.msg]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/msg/Object.msg
[ObjectInfo.srv]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/srv/ObjectInvo.srv
[RecognizedObject.msg]: http://docs.ros.org/jade/api/object_recognition_msgs/html/msg/RecognizedObject.html
[object_recognition_msgs]: http://wiki.ros.org/object_recognition_msgs
[CollisionObject.msg]: http://docs.ros.org/jade/api/moveit_msgs/html/msg/CollisionObject.html
[object_msgs]: https://github.com/JenniferBuehler/general-message-pkgs/tree/master/object_msgs
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[jaco_on_table_gazebo_controlled.launch]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_on_table/launch/jaco_on_table_gazebo_controlled.launch
[gazebo-pkgs-object-wiki]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Object-information-and-recognition
[moveit-pkgs-object-wiki]: https://github.com/JenniferBuehler/moveit-pkgs/wiki/Object-information-pipeline
[gazebo_world_plugins]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Gazebo-world-plugins

