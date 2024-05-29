### Getting started

As the readme states, once the backend is running in ROS, then navigating to `http://<host_ip>:5000` in your browser should display the web app client. If you need to adapt the stock setup, see [the advanced config guide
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
| Vizanti + Rosbridge  | 🟢      | 🔶      | ❓    | 🟥     |
| Vizanti + RWS        | N/A      | 🔶      | ❓    | 🟥     |

🟢 stable, all features should work

🔶 experimental, most features should work

❓ untested 

🟥 no support (yet)