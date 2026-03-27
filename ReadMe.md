# <img src="vizanti_server/public/assets/icon/512.png" alt="Icon" title="Grid" width="50" height="50"/> Vizanti - Web Visualizer & Mission Planner for ROS

[![License](https://img.shields.io/badge/License-BSD_3--Clause-blue.png)](https://opensource.org/licenses/BSD-3-Clause) [![Build Status](https://build.ros2.org/buildStatus/icon?job=Hdev__vizanti__ubuntu_jammy_amd64)](https://build.ros2.org/job/Hdev__vizanti__ubuntu_jammy_amd64/)

Vizanti is a web-based visualization and control tool developed for more convenient operation of outdoor robots running the Robot Operating System (ROS). The application attempts to replicate RViz's orthographic 2D view as closely as possible with a smartphone friendly interface. The second goal is to allow planning and executing movement and mission commands, i.e. goals and waypoints, with custom buttons and parameter reconfigure.

<img src="vizanti_server/public/assets/icon/preview.jpg" alt=""/>

> **Fork note:** This fork adds [Gamepad Control](#gamepad-control) to the Teleop widget — drive your robot with an Xbox, PlayStation, or any standard USB/Bluetooth controller directly from the browser. No extra dependencies or build steps required.

## Installation

This branch is compatible with [ROS 2 Humble](https://docs.ros.org/en/humble/Installation.html) on 22.04 and [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation.html) on 24.04, for ROS 1 [see here](https://github.com/MoffKalast/vizanti/tree/ros1).

As a field tool, Vizanti is designed to operate just as well without internet access, and as such the intended way is to host it on a robot, with rosbridge autoconnecting to the host IP.

```bash
cd ~/colcon_ws/src
git clone -b ros2 https://github.com/MoffKalast/vizanti.git

cd ..
rosdep install -i --from-path src/vizanti -y
colcon build
```

### Docker

Alternatively, you can also containerize Vizanti. For that you need to [install Docker](https://docs.docker.com/engine/install/ubuntu/) and build the container:

In case you're building on a system with a different version of ROS or it's not installed, replace $ROS_DISTRO with either humble or jazzy.

```bash
git clone -b ros2 https://github.com/MoffKalast/vizanti.git
cd vizanti
docker build -f docker/Dockerfile -t vizanti:2.0 . --build-arg ROS_VERSION=$ROS_DISTRO
```

## Run
```bash
ros2 launch vizanti_server vizanti_server.launch.py
```  
Or with Docker (set env vars directly if they need to be different):
```bash
docker run --rm -it --net=host --name vizanti-ros2 -e ROS_DOMAIN_ID=$ROS_DOMAIN_ID -e RMW_IMPLEMENTATION=$RMW_IMPLEMENTATION -e USE_RWS=false -v /dev/shm:/dev/shm vizanti:2.0
```  

The web app can be accessed at `http://<host_ip>:5000`. Client settings are automatically saved in localStorage. The satelite imagery renderer also uses the indexedDB to store tiles for offline use (note that this is IP specific). By default the rosbridge instance also occupies port 5001.

If you're using a mobile device connected to a robot's hotspot that doesn't have internet access and can't load the page, turn off mobile data. This will prevent the browser from sending packets to the wrong gateway.

####  Check [the wiki](https://github.com/MoffKalast/vizanti/wiki) for usage and configuration instructions, as well as feature and compatibility info.

## Recommended - RWS Backend

With rosbridge being a Tornado python based package and rclpy being overly CPU heavy, this cpp drop-in replacement server should result in a ~5x lower overhead and faster response times. It works with CycloneDDS out of the box, and for FastDDS it requires the `rmw_fastrtps_dynamic_cpp` version which includes interface introspection.

```bash
cd ~/colcon_ws/src
git clone -b $ROS_DISTRO https://github.com/v-kiniv/rws.git

cd ..
rosdep install -i --from-path src/rws -y 
colcon build
```

If using FastDDS:

```bash
sudo apt install ros-$ROS_DISTRO-rmw-fastrtps-dynamic-cpp
export RMW_IMPLEMENTATION=rmw_fastrtps_dynamic_cpp
```

Then run the RWS launch instead:

```bash
ros2 launch vizanti_server vizanti_rws.launch.py
```

Or with Docker (set env vars directly if they need to be different):
```bash
docker run --rm -it --net=host --name vizanti-ros2 -e ROS_DOMAIN_ID=$ROS_DOMAIN_ID -e RMW_IMPLEMENTATION=$RMW_IMPLEMENTATION -e USE_RWS=true -v /dev/shm:/dev/shm vizanti:2.0
```

----

## Gamepad Control

The Teleop Joystick widget supports physical game controllers via the browser's standard [Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API/Using_the_Gamepad_API). No additional software or drivers are needed beyond what your OS already provides.

### Supported Controllers

Any controller recognized by the browser's standard gamepad mapping works, including:

- Xbox (360, One, Series X|S) — USB or Bluetooth
- PlayStation (DualShock 4, DualSense) — USB or Bluetooth
- Generic USB/Bluetooth gamepads with standard mapping

### Setup

1. Connect your controller to the machine running the browser (USB or Bluetooth).
2. Open Vizanti and add a **Teleop Joystick** widget (or open an existing one).
3. Open widget settings (gear icon) and enable **Gamepad Control**.
4. Press a button or move a stick on the controller so the browser registers it.

### Controls

| Input | Action |
|---|---|
| Left stick up/down | Forward / backward (`linear.x`) |
| Left stick left/right | Turn left / right (`angular.z`) |

Stick input is scaled by the widget's existing **Max Velocity** sliders for each axis. The **Ackermann emulation** and **Instant stop** settings apply to gamepad input as well.

### Deadzone

The **Gamepad Deadzone** slider (in widget settings, below the checkbox) filters out small unintentional stick drift. The default of 0.15 works well for most controllers. Increase it if your controller drifts; decrease it if you need finer control near center.

### Troubleshooting

If the controller doesn't respond, try pressing a button or moving a stick while the Vizanti tab has focus. Some browsers require a user interaction before exposing the gamepad. You can verify detection in the browser console (F12) — look for `gamepadconnected` events.

### Browser Compatibility

- **Chrome / Edge:** Full support
- **Firefox:** Full support
- **Safari:** Limited gamepad support

### Coexistence with Other Inputs

Gamepad, keyboard, and touch joystick inputs can all be enabled simultaneously. The most recent input source drives the published Twist message.

----

## Contributing

Please see [Contributing.md](Contributing.md) for more information.
