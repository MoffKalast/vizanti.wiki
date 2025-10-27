Aside from the required ones, custom widgets can be added to the navbar to customize functionality for a given robot and test setup.

**Note: Some icons open setup modals instantly, while others use a single press to trigger actions and use a long press to open the modal.**


## General Tools & Configuration

| Icon | Name | Description |
|------|------|-------------|
| ![settings](https://github.com/MoffKalast/vizanti/assets/9977799/eca26a9c-22f6-46cf-8356-ae49ae821578) | Global Settings | Set the background color and the fixed TF frame. Also has a button to reset the camera view to zero and default zoom. |
| ![rosbridge](https://github.com/user-attachments/assets/b480a38b-055a-4534-9227-31e3b1f72198) | Rosbridge | Showing the backend connection status. Green if a rosbridge compatible server is connected, yellow if attempting to reconnect, red if the connection has been lost. |
| ![grid](https://github.com/user-attachments/assets/ec3d2c03-c3f4-42b2-988e-4223504b7976) | Grid | The adjustable metric grid. Currently renders only in the fixed frame. |
| ![tf](https://github.com/MoffKalast/vizanti/assets/9977799/6179c90d-2077-42b2-a69a-2afd9891d0c6) | TF | Renders TF frames, same options as in RViz for the most part. |
| ![robotmodel](https://github.com/MoffKalast/vizanti/assets/9977799/593fd0a1-b204-431c-bb49-1c0514b72530) | Robot Model | Renders a 2D sprite to represent the robot model or any specific TF link. |
| ![reconfigure](https://github.com/MoffKalast/vizanti/assets/9977799/f71f1c6b-52a5-4a26-9362-f626b73ea778) | Param Reconfigure | Adjust values of all nodes with reconfigurable parameters. Works through dynamic_reconfigure in Noetic, and standard node parameters in ROS 2. |
| ![rosbag](https://github.com/MoffKalast/vizanti/assets/9977799/728872a5-3d55-4bc8-91d1-5af34acf39f4) | Bag Recorder | Recording specified topics by calling rosbag record via proxy. |
| ![nodemgr](https://github.com/MoffKalast/vizanti/assets/9977799/1b6bcef3-6443-4797-a69d-c6b039d4ea39) | Node Manager | Launch nodes, kill nodes, see information about nodes and run other node debugging tools. |
| ![inspector](https://github.com/user-attachments/assets/c77b26f1-4b98-44e3-93f8-0c0d9af50877) | Topic Inspector | A raw text visualizer for topic data, and publisher/subscriber info analogous to rostopic echo and info. |
| ![add](https://github.com/MoffKalast/vizanti/assets/9977799/4ce667aa-0c08-4e4d-861f-86c9015d15aa) | Add new visualizer/widget | Self explanatory. |


---

## Mission Planning

| Icon | Name | Message Type | Description |
|------|------|--------------|-------------|
| ![joystick](https://github.com/MoffKalast/vizanti/assets/9977799/926661f9-28fb-4cd2-8ad8-34d1f9169717) | Teleop Joystick | geometry_msgs/Twist | Joystick used for publishing Twist messages, can be positioned anywhere on the screen and switched into holonomic mode. |
| ![initialpose](https://github.com/MoffKalast/vizanti/assets/9977799/93730c54-196a-4e54-b463-84a75edeea74) | 2D Pose Estimate | geometry_msgs/PoseWithCovarianceStamped | Send the /initialpose for navigation startup. Long press to open setup menu. |
| ![simplegoal](https://github.com/MoffKalast/vizanti/assets/9977799/d194c2c2-6bb2-4d97-96f4-04f422076e95) | 2D Nav Goal | geometry_msgs/PoseStamped | Send a /move_base_simple/goal. Long press to open setup menu. |
| ![waypoints](https://github.com/MoffKalast/vizanti/assets/9977799/17abbe77-286b-4e06-8309-5af6ded6e20d) | Waypoint Mission | nav_msgs/Path, geometry_msgs/PoseArray | Create missions with multiple waypoints, then send them as a Path or PoseArray message. Single tap to add a point, single tap to remove an existing one, hold and drag to move points. Adding a point on an existing line will add it between those two points. Long press to open setup menu. |
| ![area](https://github.com/MoffKalast/vizanti/assets/9977799/f641c452-fea9-4800-8078-7d59baf0cda3) | Area Mission | geometry_msgs/PolygonStamped | Drag to select an area and publish it to a PolygonStamped topic. Since the area is a rectangle, the first polygon vertex will be at the cursor press, and the third vertex will be the press released point. Long press to open setup menu. |
| ![button](https://github.com/MoffKalast/vizanti/assets/9977799/344c340d-4735-4de8-a98e-332e5e27b600) | Button | std_msgs/Bool, std_msgs/Empty | A button with customizable text that displays the last message sent on a Bool topic and sends the inverse to toggle it when pressed. Also supports just sending messages to an Empty topic. Long press to open setup menu. |
| ![altimeter_green](https://github.com/MoffKalast/vizanti/assets/9977799/134d15e4-4084-4dd5-8781-a93a92684e63) ![altimeter](https://github.com/MoffKalast/vizanti/assets/9977799/80ba6f13-3154-4ad3-92a4-430275e533f0) | Altimeter | std_msgs/Float32 | A side indicator that renders the Z value of a TF frame as depth/altitude depending on mode. Clicking the altimeter will publish a metric value as a Float32 value to the selected topic, so it can be used for marking a target depth/altitude. A yellow indicator arrow will display the last valid value received on the target topic. |

---

## Data Visualization

| Icon | Name | Message Type | Description |
|------|------|--------------|-------------|
| ![odom](https://github.com/user-attachments/assets/c3cb8930-e206-43f2-be93-ad2a18ff13b8) | Attitude Indicator| tf2_msgs/TFMessage, sensor_msgs/Imu | A three axis navball for showing orientation from TF links and Imu messages. Shows the quaternion if given, otherwise fuses accelerometer and gyro data. |
| ![odom](https://github.com/user-attachments/assets/e4a7a3a4-f9ca-458c-b487-b462e9fa9d0a) | Pose Tracker| tf2_msgs/TFMessage, nav_msgs/Odometry | An analogue to the Odometry widget in Rviz that renders the received history of a pose as a line with arrows, either from a topic or from any transform frame. |
| ![map](https://github.com/MoffKalast/vizanti/assets/9977799/e0544bec-1a3d-4c15-acc8-c9c1a72b7671) | Map | nav_msgs/OccupancyGrid | Display an OccupancyGrid. Also has some experimental map_server controls for saving and loading maps. |
| ![satelite](https://github.com/MoffKalast/vizanti/assets/9977799/17b23cf0-fb5a-4b2c-b329-ef6e55e59c22) | Satellite Tiles | sensor_msgs/msg/NavSatFix | Display satellite imagery, by default from OpenStreetMap. Requires a Fix origin with the correct frame in its header. |
| ![gridcells](https://github.com/MoffKalast/vizanti/assets/9977799/ae03f3a1-3152-4899-bef0-a940ce712540) | GridCells | nav_msgs/msg/GridCells | Displays a grid of cells. |
| ![battery](https://github.com/MoffKalast/vizanti/assets/9977799/c9348b8b-63ec-4743-bfbd-51a50496fa28) | Battery | sensor_msgs/BatteryState | Display a BatteryState message. |
| ![image](https://github.com/MoffKalast/vizanti/assets/9977799/548ca04e-2066-489c-8840-b4fee9401e2d) | Compressed Image | sensor_msgs/CompressedImage | Display a CompressedImage message in a movable box anywhere on the screen. Heavily throttled by default. |
| ![markerarray](https://github.com/MoffKalast/vizanti/assets/9977799/739c39ec-0bcf-429c-b399-6c345daf6d4f) | Marker Array | visualization_msgs/MarkerArray | Visualize a MarkerArray. Currently supported types are ARROW, CUBE, SPHERE, CYLINDER, LINE_STRIP and TEXT_VIEW_FACING. Since each of these widgets adds another canvas layer, it makes more sense to aggregate regular Marker messages into a Marker Array to avoid some of that overhead. |
| ![path](https://github.com/MoffKalast/vizanti/assets/9977799/ab638d71-eb72-411b-b24d-07081cd24b32) | Path | nav_msgs/Path | Render a Path message for navigation debugging. |
| ![sonar](https://github.com/MoffKalast/vizanti/assets/9977799/0cc6ddbd-2b59-4500-8553-ac05ac4c628d) | Range | sensor_msgs/Range | Render a Range message on the main view. Supports grouping multiple messages onto the same topic, as long as the tf frames are different. |
| ![scan](https://github.com/MoffKalast/vizanti/assets/9977799/8d88c1e0-51f5-4be2-8cf5-890841b30c48) | Laser Scan | sensor_msgs/LaserScan | Display a LaserScan message on the main view. Heavily throttled by default. |
| ![pointcloud](https://github.com/MoffKalast/vizanti/assets/9977799/c7acacba-d530-46d3-b44f-19c66f79effd) | Point Cloud | sensor_msgs/PointCloud2 | Display a PointCloud2 message on the main view. Heavily throttled by default. |
| ![posewithcovariancestamped](https://github.com/MoffKalast/vizanti/assets/9977799/356f3192-d135-43a1-8b08-b2deadf1da69) | Pose with Covariance (Stamped) | geometry_msgs/PoseWithCovarianceStamped | Display a PoseWithCovarianceStamped message. The covariance rendering is currently experimental and will likely only display correctly for spherical covariance. |
| ![posearray](https://github.com/MoffKalast/vizanti/assets/9977799/540c39af-31ad-4525-b916-905878691c35) | Pose Array | geometry_msgs/PoseArray | Display a PoseArray message. Throttled to 15 hz. |
| ![temp](https://github.com/MoffKalast/vizanti/assets/9977799/c8f343c8-8251-4b34-bd14-43d160198550) | Temperature | sensor_msgs/Temperature | Display a Temperature message. Only as a widget for now, not on the view itself. |
| ![speedometer_icon](https://github.com/user-attachments/assets/6900e33b-9fea-4381-9191-77ff69de1afb) | Speedometer| tf2_msgs/TFMessage | An indicator that tracks the relative speed of any two TF links and can display the value in various units. |