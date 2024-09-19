### New to ROS?

The installation instructions presume that one of the following is installed:
- [ROS Noetic](https://wiki.ros.org/noetic/Installation) on Ubuntu 20.04
- [ROS 2 Humble](https://docs.ros.org/en/humble/Installation.html) on Ubuntu 22.04
- [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation.html) on Ubuntu 24.04

You can find the setup instructions for Noetic [in the main branch readme](https://github.com/MoffKalast/vizanti/blob/noetic-devel/ReadMe.md) and [Humble/Jazzy on the ros2 branch](https://github.com/MoffKalast/vizanti/blob/ros2/ReadMe.md).

### Getting started

As the readme states, once the backend is launched, navigating to `http://<host_ip>:5000` in your browser should display the web app client. If you need to adapt the stock setup, see [the advanced config guide
](https://github.com/MoffKalast/vizanti/wiki/Advanced-Configuration) for tips and tricks.

Check [the browser compatibility guide](https://github.com/MoffKalast/vizanti/wiki/Browser-compatibility-guide) on more info regarding what works best.

Clicking the <img src="https://github.com/MoffKalast/vizanti/assets/9977799/4ce667aa-0c08-4e4d-861f-86c9015d15aa" alt="drawing" width="20"/>
 button lets you add widgets to display and send data to ROS topics. Check [the feature list](https://github.com/MoffKalast/vizanti/wiki/Feature-List) for a rundown of all widgets and the messages they support.

Aside from the required ones, custom widgets can be added to the navbar to customize functionality for a given robot and test setup.

**Note: Some icons open setup modals instantly, while others use a single press to trigger actions and use a long press to open the modal.**

You can also reference [the list of demo videos](https://github.com/MoffKalast/vizanti/wiki/Demo-Videos) for a better feel of how it all works in principle.

-------

### ROS Distro support

| Setup                | Noetic (ROS 1) | Humble (ROS 2) | Iron (ROS 2) | Jazzy (ROS 2) |
|----------------------|----------------|----------------|--------------|---------------|
| Vizanti + Rosbridge  | 🟢      | 🟡      | ❓    | 🔶     |
| Vizanti + RWS        | N/A      | 🟡      | ❓    | 🟡     |

🟢 stable, all features should work

🟡 experimental, most features should work

❓ untested 

🔶 rosbridge_suite needs to be cloned and built from source

🟥 no support (yet)