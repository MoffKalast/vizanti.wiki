## How to open menu/settings windows on some widgets?

Most widget icons open their setup menus with a click, but some require a long press to open the menu since they already use the single click to trigger actions. This includes the 2D Pose Estimate, 2D Nav Goal, Area Mission, and Button widgets. 

<br>

## The web client doesn't load on other machines, but works on localhost?

Make sure the browser didn't autocorrect your URL to https:// instead of http:// which won't get a response from the static serve in its default configuration. If that doesn't help, check if ufw is disabled on the host machine or the network isn't blocking port 5000 and 5001 from it through some other means.

<br>

## <img width="30" height="30" alt="image" src="https://github.com/user-attachments/assets/e4630e86-37d5-406f-807b-a61101ef76fb" /> Changing the fixed frame

Check the Global Settings widget and select any of the currently known TF frames in the dropdown. 

<br>

## Will reloading the browser tab discard any changes?

Any widgets you add and settings you modify should immediately save into localStorage, so you can F5 reload the page at any time if needed. If the rosbridge heartbeat drops out (e.g. due to unstable wifi) then the page will also automatically reload to reconnect all subscribers. 

<br>

## Changing the port numbers

By default Vizanti serves static content on port 5000 and sets up Rosbridge/RWS on 5001. This can be changed in the launch files:

For ROS 1:
```xml
<arg name="port" default="5000" />
<arg name="port_rosbridge" default="5001" />
```

And ROS 2:
```python
port = launch.substitutions.LaunchConfiguration('port', default=5000)
port_rosbridge = launch.substitutions.LaunchConfiguration('port_rosbridge', default=5001)
```

<br>


## Adding a default config

Since the widget config is kept in localStorage, it means it's specific for both the browser and the host IP. If either of those changes, the setup needs to be redone. But there are some shortcuts.

![image](https://github.com/MoffKalast/vizanti/assets/9977799/4d68bf9d-dc42-4195-8451-9a8c0140bf5d)

Exporting the config yields a .json file that can be imported in other browsers. Or it can also replace the default globally for all newly connected browser clients by specifying its path in the launch file:

For ROS 1:
```xml
<arg name="default_widget_config" default="~/your_custom_config.json" />
```

And ROS 2:
```python
default_widget_config = launch.substitutions.LaunchConfiguration('default_widget_config', default='~/your_custom_config.json')
```

<br>

## Multiple Concurrent Configs

[Here is a short discussion](https://github.com/MoffKalast/vizanti/discussions/69) on how to duplicate the static serve flask node in order to have two concurrent layout save files on separate ports. A more scalable alternative is to export and import configs (in Global Settings) when they're needed.

<br>

## <img width="30" height="30" alt="image" src="https://github.com/user-attachments/assets/f56914ce-dd1d-4f3e-b966-60ec6f7a47aa" /> How to use the satelite tile renderer?

There are two main approaches for using the Satelite Tiles widget: relative to a receiver frame, and relative to a local origin.

#### 1. Basic - Relative to a GNSS receiver

Most receiver drivers (i.e. nmea_navsat and ublox) will publish a NavSatFix relative to their receiver frame, e.g. "gps_link", in which case the satelite tiles can be rendered directly relative to it. Assuming your robot URDF has a transform to that link.

There are some problems with this approach however:
* You need to have the 'Ignore tf rotations' option enabled which nullifies any TF rotations from the fixed frame and up to the gps_link, which would otherwise transform the map tiles into odd directions. 
* The tiles may jump around a bit as the fix and robot TF position changes, they tend to be a bit out of sync unless you're operating directly from GNSS data only. 
* Your robot needs to have a globally correct yaw rotation for the map to be oriented correctly.

#### 2. Recommended - Relative to a local origin

What most localization setups that use GNSS in some area do is define a local origin and transform the Lat/Lon NavSatFix data into zero-relative metric Odometry using either ENU (ROS standard, same as NED but rotated) which operates on a flat tangent plane relative to the origin and UTM with system of flat plane zones.

Conceptually the idea is the following:
* take a manually picked NavSatFix, or the first valid fix as your origin, and generate ENU transformed TF/Odometry relative to it
* change that NavSatFix's header.frame_id to correspond to the TF link (e.g. "world" or "local") that you want to use as your origin (the parent frame of  the GNSS Odometry)
* latch and publish it on a new topic, so the widget and other nodes can reference it
* the tiles should now be static, rendered relative to your origin

In theory the navsat_transform_node can do that process for you, otherwise it's not overly complicated to do it manually with pyproj or similar. Here's a ROS 1 [example node for ENU](https://github.com/MoffKalast/utm_ros/blob/ros1/scripts/gnss_to_enu.py) and [for UTM](https://github.com/MoffKalast/utm_ros/blob/ros1/scripts/gnss_to_utm.py) odometry and local origin generation.

Vizanti renders tiles at the size that Web Mercator claims they are for each zoom level and latitude, which should _mostly_ correspond to ENU as intended to be used in ROS, but there will be small deviations that increase as you go further away from the origin. ENU and UTM are rotationally the same, so both will work, though UTM generally performs worse in terms of accuracy on typical robot scales.

More info:
* https://en.wikipedia.org/wiki/Local_tangent_plane_coordinates
* https://github.com/MoffKalast/vizanti/issues/52

<br>

## <img width="30" height="30" alt="image" src="https://github.com/user-attachments/assets/5a816dfc-a051-410d-aa3e-a87b0c3c0194" /> How to send waypoint missions?

The Waypoints  widget is simpler than it might first appear. It lets you pick a fixed frame and define points relative to it, which are then turned into a nav_msgs/Path or geometry_msgs/PoseArray and published to a receiver topic. A node on the ROS side then needs to process and forward that path to your navigation stack of choice. 

On the ROS 2 side, there are two example nodes for Nav2 in [vizanti_demos](https://github.com/MoffKalast/vizanti/tree/ros2/vizanti_demos/scripts) that turn the Path into either a sequence of NavigateToPose calls or one NavigateThroughPoses. On the ROS 1 side, an example is the [line_planner](https://github.com/MoffKalast/line_planner) which subscribes to a Path directly.

General behaviour:
* Start -> sends the currently defined waypoints, the yaw rotation at each pointing towards the next one
* Stop -> sends an empty array, which the nav side can interpret as a handy abort
* Edit XY -> point defining mode relative to the selected fixed frame
* Edit Z -> edits the Z value of each point, useful for flying robots and submarines, by default all Z values are zero

Params:
* Fixed frame: The frame relative to which the points are defined, can be different from the global fixed frame so one can define points in a more global world frame if it exists.
* Robot frame: Only used for calculating the closest waypoint, see below.

#### Start from closest waypoint?

Sometimes it comes in handy to send only a partial mission, such as when aborting and continuing if the backend isn't set up to handle that. When this option is enabled, the robot frame will be used to calculate the closest waypoint, and the mission will be truncated so it only continues from that point and to the end of the mission. The rest of the waypoints will be rendered as grayed out.

More info: 
* https://github.com/MoffKalast/vizanti/issues/111
* https://github.com/MoffKalast/vizanti/pull/135

<br>

## <img width="30" height="30" alt="image" src="https://github.com/user-attachments/assets/2f801e25-36d2-4d3d-a03f-929722a58268" /> Button usage pattern

There is a nifty programming pattern that lets you utilize a single std_msgs Bool topic for both robust state indication and state change when using the Button widget.

Here are some direct rospy and rclpy examples:

```python3
# ROS 1 rospy 
self.enabled = False
self.enabled_sub = rospy.Subscriber("/enabled", Bool, self.enabled_callback)
self.enabled_pub = rospy.Publisher("/enabled", Bool, queue_size=1, latch=True)
self.enabled_pub.publish(self.enabled)

def enabled_callback(self, msg: Bool):
    if msg.data != self.enabled:
        self.enabled = msg.data
        self.enabled_pub.publish(self.enabled)
```

```python3
# ROS 2 rclpy
self.enabled = False
self.enabled_sub = self.create_subscription(Bool, '/enabled', self.enabled_callback, 10)

qos_profile = QoSProfile(depth=1)
qos_profile.durability = QoSDurabilityPolicy.TRANSIENT_LOCAL
self.enabled_pub = self.create_publisher(Bool, '/enabled', qos_profile)
self.enabled_pub.publish(Bool(data=self.enabled))

def enabled_callback(self, msg: Bool):
    if msg.data != self.enabled:
        self.enabled = msg.data
        self.enabled_pub.publish(Bool(data=self.enabled))
```

What this does is:
1. Creates a latched publisher that always has the current Bool state available for any connecting subscribers, such as a newly connecting or reconnecting web client
2. Subscribes to any changes to it.
3. Changes its state and publishes the new latched state.
4. Avoids infinite recursion by only publishing when there's an actual delta to its current state.

Since the Button widget inverts the last received state and sends it this can very practically toggle the current state of a boolean inside a node. Since web publishers can disconnect at any point and rosbridge isn't any good at latching either, this assures that the topic state is always correct.
