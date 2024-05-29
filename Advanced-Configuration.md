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
