**Under construction:** Only the first part of this tutorial is completed.

### Start up Gazebo, MoveIt! and RVIz

First, start jaco_on_table with joint controls in Gazebo:

``roslaunch jaco_on_table jaco_on_table_gazebo_controlled.launch``

[[https://github.com/JenniferBuehler/jb-ros-packs/wiki/images/JacoGazeboHome.png|Gazebo]]

And then, in another terminal, also start MoveIt! and RViz:

``roslaunch jaco_on_table_moveit jaco_on_table_moveit_rviz.launch``

[[https://github.com/JenniferBuehler/jb-ros-packs/wiki/images/MoveItJacoRViz.png|Gazebo]]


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

[[https://github.com/JenniferBuehler/jb-ros-packs/wiki/images/JacoGazeboCube.png|Gazebo]]

### Test Gazebo object information

Now test if the object information service of Gazebo is working,
which should have been launched as Gazebo "World plugin".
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

[[https://github.com/JenniferBuehler/jb-ros-packs/wiki/images/MoveItJacoRViz.png|Gazebo]]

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

[[https://github.com/JenniferBuehler/jb-ros-packs/wiki/images/MoveItJacoRVizCubeBothScenarios.png|Gazebo]]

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


[[https://github.com/JenniferBuehler/jb-ros-packs/wiki/images/JacoGazeboCubeFarReach.png|Gazebo]]

If this is the case, try to spawn the cube a bit closer to the arm.


# Background

## Background: The object information pipeline

The recognition of objects when working with Gazebo is handled by several nodes.
There is a dataflow of object information between those nodes, which are explained
in the following.
Particular notion is given to ROS parameters required to connect the data flow.


[[https://github.com/JenniferBuehler/jb-ros-packs/wiki/images/ObjectPipeline.png|Gazebo]]


**Node 1. Gazebo object information service**

The "Gazebo object information service" is a Gazebo plugin called
*libgazebo_object_info.so*, which is included in the package [gazebo_state_plugins][gazebo_state_plugins].
It provides a service which can be used to request object information.

Check the following ROS parameters which should have
been set by *gazebo_state_plugins/launch/plugin_loader.launch*:

``rosed gazebo_state_plugins GazeboObjectInfo.yaml``

* Pay attention to the topic set in the parameter *request_object_service*, as you will
    need to use the same in Nodes 2) and 3). 
* *publish_world_objects* should be set to false because we are publishing the information
    from our fake object recognition. Setting this option to true is only for test purposes.
    When false, the setting of *world_objects_topic* will be ignored.
* *objects_frame_id* should be "world" or whatever else is set to be Gazebos top-level world frame.


**Node 2. MoveIt! collision object generator**

The "MoveIt! collision object generator" in package [object_moveit][object_moveit]
subscribes to messages of type [object_msgs/Object][Object.msg], 
converts them to the right message type accepted by MoveIt!, and then forwards
that information to MoveIt! every time such a [object_msgs/Object][Object.msg] message arrives.

The collision object generator is a node which constantly runs in the background and
should have been launched with
*object_moveit/launch/collision_object_generator.launch*,
which is included by [jaco_on_table_gazebo_controlled.launch][jaco_on_table_gazebo_controlled.launch].

The parameters of this ROS node can be set in:

``rosed object_moveit CollisionObjectsGenerator.yaml``

* Make sure that *moveit_get_planning_scene_topic* and *collision_object_topic* are
    set to the right topic names of MoveIt!, but the defaults should normally work.
* Important is the parameter *request_object_service* which has to be the same as
    in the Gazebo object info service (see Node 1. above).
* Also pay attention to the *world_objects_topic* which will need to be the same
    for the fake object detection (see Node 3. below).
* *use_planning_scene_diff* usually should be true as this works better, but you may
    also try to use *false* instead.

*Note*

The only reason the collision object generator *only* queries the Gazebo object
information in cases in which the geometry has to be re-aquired because the
MoveIt! node lost information about the object (e.g. the MoveIt! node is restarted).
This is why it is labeled "[Fallback]" an the graphic above.
Otherwise, the collision object generator is independent of the Gazebo object
information.
The dependency is only linked to a service of type [object_msgs/ObjectInfo.srv][ObjectInfo.srv],
so the "Gazebo object information" can be exchanged with any other implementation
as long as it provides this service as well.


**Node 3. Fake object recognition**

The "fake object recognition" can be used to simulate a
continuous recognition of some objects in the scene.
For each object recognized, it will send out an [object_msgs/Object][Object.msg]
message which can be received by the MoveIt! collision object
generator (Node 2 above).

The continous recognition of selected objects is achieved by
querying the Gazebo object information service (Node 1 above) to
retrieve the most recent state of the object, before it is
then published as [object_msgs/Object][Object.msg].

The fake object recognition node can be instructed to either

* repeat the publishing of the *most recent* information read from Gazebo, or
* only recognize the object once, each time the fake object recognition service is called.

The fake object recognition node should have been launched with
*gazebo_test_tools/launch/fake_object_recognizer.launch*
which is included by [jaco_on_table_gazebo_controlled.launch][jaco_on_table_gazebo_controlled.launch].

To add an object to be reconized, the following command has to
be sent to the fake object recognition:

``rosrun gazebo_test_tools fake_object_recognizer_cmd <object name> <repeat>``

where ``<repeat>`` is 0 or 1 and triggers the repeated, or once-only object
recognition action.    
*Note:* Given that the object is expected to move (e.g. after it has been
picked up by the robot), it is better to have repeat on true and
keep re-publishing the objects most recent state in Gazebo,
so that MoveIt! can consider it in future motion plans.

Parameters for the fake object recognizer can be set in

``rosed gazebo_test_tools FakeObjectRecognizer.yaml``

or whichever other YAML file you decide to use in place of this default.

* *recognize_object_service* is the service provided by this node and
    which is used by the command ``rosrun gazebo_test_tools fake_object_recognizer_cmd``.
* *objects_topic* should be the same as for the MoveIt! collision object
    generator (Node 2. above), where the ROS parameter is named *world_objects_topic*.
* *request_object_service* has to be the same as
    in the Gazebo object info service (see Node 1. above).


**Why so many nodes?**

The justification for this set-up is as follows:

* The object recognition should plug in with any other algorithm at some stage, in
    place of fake object recognition with Gazebo (Node 3 above).
    Hence, the fake object recognition should be its own package which can be replaced individually.
* There will always be a need for a separate MoveIt! collision object generator (Node 2 above)
    which specifically sends on any object information to MoveIt!. This should be a node which
    can work with any way the object information is obtained - be it with the fake, or real
    object recognition. It should also not depend on Gazebo, because it would be good
    to use it with the real robot just the same. Hence, it must be its own package.
* The Gazebo object information service (Node 1 above) is specifically to obtain
    messages in the standard [object_msgs/Object][Object.msg] format. It is the only node which
    directly queries Gazebo, so there do not have to be other nodes which act as a
    Gazebo plugin.
* The general implementation of *object_msgs* was decided upon at the time to avoid
    dependencies of any of the packages to a specific message package, like for example
    [object_recognition_msgs][object_recognition_msgs]. While it would be good to use 
    a common message type like [object_recognition_msgs/RecognizedObject][RecognizedObject.msg] instead, it 
    will require a bit more work to make it compatible with [moveit_msgs/CollisionObject][CollisionObject.msg],
    which has the "primitives" field which is used in Nodes 1 and 2. Aside from that,
    specific services have to be added as a message package anyway.
    A future migration away from [object_msgs][object_msgs] to
    [object_recognition_msgs][object_recognition_msgs] is possible,
    but it will require a bit more work.


*Additional info:* The package [gazebo_state_plugins][gazebo_state_plugins] also offers
the functionality to publish *all* gazebo objects such that they
are received by the MoveIt! collision object generator directly, without the
"detour" around the fake object recognition. But we want more control, in that we
want it to use *only* the objects which we have explicitly set
as "recognized", and *only* for the duration as they have been set to be "recognized".
This more closely mimmicks the behaviour of a real object recognition system.




## Background: Gazebo "World" plugins

All packages which work with Gazebo depend on Gazebo plugins to be loaded.

Some plugins will need to be loaded as Gazebo "World" plugins, which normally
have to be listed in the Gazebo "*.world" file. However I considered this
inconvenient because that prohibits use of many already existing Gazebo
worlds which are shipped with [gazebo_ros][gazebo_ros]. So I added a Gazebo
"System" plugin, called *libgazebo_plugin_loader.so* which can work around this:
The plugin can load other world plugins at runtime, so you do not have to specify the
required world plugins in the gazebo .world file, but instead can 
specify the plugins to load in a .yaml file. 

This plugin can be found in the package [gazebo_state_plugins][gazebo_state_plugins]. 

**Implementation**

Gazebo (or gzserver) has to be launched with the argument

``gzserver -s libgazebo_plugin_loader.so``

to load the plugin.
The [gazebo_ros][gazebo_ros] launch files (e.g. *empty_world.launch*)
have a parameter ``extra_gazebo_args`` which can be used to pass extra
parameters to the launching of gzserver. 
The example launch file [jaco_on_table_gazebo_controlled.launch][jaco_on_table_gazebo_controlled.launch]
sets the required extra arguments.

The Gazebo world plugins to be loaded are specified as ROS parameters.
This YAML file is used by default by the tutorial files and can be used as a template:

``rosed gazebo_state_plugins WorldPlugins.yaml``

Make sure the *gazebo_object_info* plugin is loaded, which is
needed to request information (e.g. position and shape) of
the cube to grasp from Gazebo:

```yaml
world_name: "default"
world_plugins:
    - name: gazebo_object_info
      file: libgazebo_object_info.so
```

There is also a plugin called *gazebo_map_publisher* which you only need if
you would like gazebo to publish a 2D grid occupancy map of the world as well,
but you do not need this for the basic grasp tutorial. 



[gazebo_state_plugins]: https://github.com/JenniferBuehler/jb-ros-packs/tree/master/gazebo_state_plugins 
[object_moveit]: https://github.com/JenniferBuehler/jb-ros-packs/tree/master/object_moveit
[Object.msg]: https://github.com/JenniferBuehler/jb-ros-packs/blob/master/object_msgs/msg/Object.msg
[ObjectInfo.srv]: https://github.com/JenniferBuehler/jb-ros-packs/blob/master/object_msgs/srv/ObjectInvo.srv
[RecognizedObject.msg]: http://docs.ros.org/jade/api/object_recognition_msgs/html/msg/RecognizedObject.html
[object_recognition_msgs]: http://wiki.ros.org/object_recognition_msgs
[CollisionObject.msg]: http://docs.ros.org/jade/api/moveit_msgs/html/msg/CollisionObject.html
[object_msgs]: https://github.com/JenniferBuehler/jb-ros-packs/tree/master/object_msgs
[gazebo_ros]: http://wiki.ros.org/gazebo_ros
[jaco_on_table_gazebo_controlled.launch]: https://github.com/JenniferBuehler/jb-ros-packs/blob/master/jaco_arm/jaco_on_table/launch/jaco_on_table_gazebo_controlled.launch
