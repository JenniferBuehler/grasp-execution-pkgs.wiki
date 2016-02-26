**Under construction:** Only the first part of this tutorial is completed.

This tutorial guides you through the process of executing a simple grasp with
the example Jaco hand in Gazebo. The full testing pipeline is described here
so that it will be possible to identify possible errors in the node connections
early on and correct them.

### Start up Gazebo, MoveIt! and RVIz

First, start jaco_on_table with joint controls in Gazebo:

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboHome.png|Gazebo]]

And then, in another terminal, also start MoveIt! and RViz:

``roslaunch jaco_on_table_moveit jaco_on_table_moveit_rviz.launch``

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRViz.png|Gazebo]]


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

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboCube.png|Gazebo]]

### Test Gazebo object information

Now test if the object information service of Gazebo is working,
which should have been launched as Gazebo "World plugin" (see also
[this wiki page of gazebo-pkgs repository][gazebo_world_plugins]).
You may use the same terminal which you just used to spawn the
object:

``rosrun gazebo_state_plugins gazebo_request_object_info cube1``

Details about the cube should be printed.
If this does not work, please refer to the background section
below (the "object informatin pipeline") for troubleshooting.


### Check if the cube is seen in RViz

This is a "sanity check": 
Check whether MoveIt! also got the cube as collision object,
which you should see in the RViz window.

The cube **should not appear** as bright green cube
where it has been spawned in Gazebo!

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRViz.png|Gazebo]]

If it is visible, make sure the following ROS parameter is set to false:

```yaml
gazebo_state_plugins/publish_world_objects: false
```

This ROS parameter is set with the following yaml file, which
is loaded by [jaco_on_table_gazebo_controlled.launch][jaco_on_table_gazebo_controlled.launch]:

``rosed gazebo_state_plugins GazeboObjectInfo.yaml``

For more information about this subject, please also refer to the
background section (object information pipeline) below.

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


### Check for the cube in RViz again

After we have "recognized" the object, the cube should now be seen
in RViz in **bright green** at the exact same pose as it is in Gazebo.

If the cube does *not* pop up in Gazebo, probably the publishers/subscribers
and servers/clients are not properly connected. The background section below
includes a description on how the data flow regarding objects and MoveIt! works.
This should help you find the problem.

The table should **not appear in red!**. This means that MoveIt detects a collision
with the table (which is actually part of the robot in the URDF of the jaco_on_table example).
While this may seem reasonable, it will actually detect the robot as in state "collision" and
therefore prohibit motion planning. So we have to disable MoveIt! collisions with the table.

The image below shows table in collision on the left (this is how it *should not* look like),
and without collision on the right.

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/MoveItJacoRVizCubeBothScenarios.png|Gazebo]]

If the table appears red, check the YAML parameter *allowed_collision_links* which should
contain the link name of the robot which is allowed to collide (in the case of jaco_on_table, it
is *"table_top"*).

``rosed object_moveit CollisionObjectsGenerator.yaml`` 

Unfortunately, allowing collisions between all MoveIt! collision objects and the table top,
means that now when the robot picks up the object and moves it around,
it will also be allowed to collide with the table. A way to fix this would be to spawn
a MoveIt! collision object *instead* of the table top, with exactly the same shape and position
as the table top. This would make the table a "separate" collision entity of the robot.     
Because this is only a test scenario, this is not implemented at this stage. The small risk
for collisions of the object and the table are acceptable in this testbed.
The arm itself will still not be allowed to collide with the table (i.e. with the robot itself).
The rule will only apply to the MoveIt *collision objects* (bright green in RViz).


### Check for cube reachability

Dragging the visual marker in RViz, see if the cube is actually reachable
for the arm. Because the robot has been spawned into the world, it has
probably moved when settling in, and is not exactly at the origin.

In this example, it is actually hard to reach for the cube with a specific
grasp pose:


[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/JacoGazeboCubeFarReach.png|Gazebo]]

If this is the case, try to spawn the cube a bit closer to the arm.


# Background

## Background: The object information pipeline

The recognition of objects when working with Gazebo is handled by several nodes.
There is a dataflow of object information between those nodes, which is briefly explained
in the following. For more detailed information about the nodes involved, please
also refer to the following wiki pages of [gazebo-pkgs][gazebo-pkgs-object-wiki] and
[moveit-pkgs][moveit-pkgs-object-wiki].
In the following, particular notion is only given to ROS parameters required to connect the data flow.

The implementation used
by the launch files in this tutorial connects the nodes provided by [gazebo-pkgs][gazebo-pkgs-object-wiki]
and [moveit-pkgs][moveit-pkgs-object-wiki]:

[[https://github.com/JenniferBuehler/grasp-execution-pkgs/wiki/images/ObjectPipeline.png|ObjectPipeline]]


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

