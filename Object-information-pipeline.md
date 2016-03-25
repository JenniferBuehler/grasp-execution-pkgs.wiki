The recognition of objects when working with Gazebo is handled by several nodes.
There is a dataflow of object information between those nodes, which is briefly explained
in the following.

This set-up uses nodes of the packages in [gazebo-pkgs][gazebo-pkgs] and [moveit-pkgs][moveit-pkgs]
to connect the dataflow. 
For more detailed information about the nodes involved, please
also refer to this wiki pages of [gazebo-pkgs][gazebo-pkgs-object-wiki] and
[moveit-pkgs][moveit-pkgs-object-wiki].
A tutorial on how to test the pipeline with MoveIt! and the Jaco arm in Gazebo
is included on [this wiki page of the moveit-pkgs repository][moveit-pkgs-object-tutorial].

In the following, particular notion is only given to ROS parameters required to connect the data flow.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/ObjectPipeline.png|ObjectPipeline]]


**Node 1. Gazebo object information service**

The "Gazebo object information service" (in [gazebo-pkgs][gazebo-pkgs-object-wiki])
provides a service which can be used to request object
information out of Gazebo.

Check the following ROS parameters:

``rosed gazebo_state_plugins GazeboObjectInfo.yaml``

Pay attention to the topic set in the parameter *request_object_service*, as you will
need to use the same in Nodes 2) and 3). 

**Node 2. MoveIt! collision object generator**

The "MoveIt! collision object generator" in package [moveit_object_handling of moveit-pkgs][moveit-pkgs-object-wiki]
subscribes to messages of type [object_msgs/Object][Object.msg], 
converts them to the right message type accepted by MoveIt!, and then forwards
that information to MoveIt! every time such a [object_msgs/Object][Object.msg] message arrives.

The parameters of this ROS node can be set in:

``rosed moveit_object_handling CollisionObjectsGenerator.yaml``

* Make sure that *moveit_get_planning_scene_topic* and *collision_object_topic* are
    set to the right topic names of MoveIt!, but the defaults should normally work.
* Important is the parameter *request_object_service* which has to be the same as
    in the Gazebo object info service (see Node 1. above).
* Also pay attention to the *world_objects_topic* which will need to be the same
    for the fake object detection (see Node 3. below).


**Node 3. Fake object recognition**

The "fake object recognition" (in [gazebo-pkgs][gazebo-pkgs-object-wiki])
can be used to simulate recognition of some objects in the scene.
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
[moveit_object_handling]: https://github.com/JenniferBuehler/moveit-pkgs/tree/master/moveit_object_handling
[Object.msg]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/msg/Object.msg
[ObjectInfo.srv]: https://github.com/JenniferBuehler/general-message-pkgs/blob/master/object_msgs/srv/ObjectInvo.srv
[RecognizedObject.msg]: http://docs.ros.org/jade/api/object_recognition_msgs/html/msg/RecognizedObject.html
[object_recognition_msgs]: http://wiki.ros.org/object_recognition_msgs
[CollisionObject.msg]: http://docs.ros.org/jade/api/moveit_msgs/html/msg/CollisionObject.html
[object_msgs]: https://github.com/JenniferBuehler/general-message-pkgs/tree/master/object_msgs
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[jaco_on_table_gazebo_controlled.launch]: https://github.com/JenniferBuehler/jaco-arm-pkgs/blob/master/jaco_arm/jaco_on_table/launch/jaco_on_table_gazebo_controlled.launch
[gazebo-pkgs-object-wiki]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Object-information-and-recognition
[moveit-pkgs-object-tutorial]: https://github.com/JenniferBuehler/moveit-pkgs/wiki/Object-information-pipeline-tutorial
[moveit-pkgs-object-wiki]: https://github.com/JenniferBuehler/moveit-pkgs/wiki/Object-information-pipeline
[gazebo_world_plugins]: https://github.com/JenniferBuehler/gazebo-pkgs/wiki/Gazebo-world-plugins
[gazebo-pkgs]: https://github.com/JenniferBuehler/gazebo-pkgs
[moveit-pkgs]: https://github.com/JenniferBuehler/moveit-pkgs
