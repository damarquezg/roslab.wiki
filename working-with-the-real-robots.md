# How to Setup and Operate the Jackal Robot with Ubuntu and ROS Noetic

## Prerequisites

ROS Noetic requires **Ubuntu 20.04 (Focal Fossa)** to function correctly. Ensure you have this version installed before proceeding.

- [Ubuntu 20.04 Installation Guide](https://ubuntu.com/download/desktop)
- [ROS Noetic Installation Guide](http://wiki.ros.org/noetic/Installation)

## 1. Install System Dependencies

Run the following command to install the necessary system dependencies:

```bash
apt-get install -y \
    git \
    libglfw3-dev \
    libopencv-dev \
    libyaml-cpp-dev \
    python3-catkin-tools \
    python3-osrf-pycommon
```

## 2. Install ROS Dependencies

Execute the command below to install ROS-related dependencies:

```bash
apt-get install -y \
    ros-${ROS_DISTRO}-jackal-control \
    ros-${ROS_DISTRO}-jackal-description \
    ros-${ROS_DISTRO}-jackal-desktop \
    ros-${ROS_DISTRO}-jackal-gazebo \
    ros-${ROS_DISTRO}-jackal-msgs \
    ros-${ROS_DISTRO}-jackal-navigation \
    ros-${ROS_DISTRO}-jackal-simulator \
    ros-${ROS_DISTRO}-jackal-viz \
    ros-${ROS_DISTRO}-microstrain-inertial-description \
    ros-${ROS_DISTRO}-pointcloud-to-laserscan \
    ros-${ROS_DISTRO}-realsense2-description \
    ros-${ROS_DISTRO}-velodyne-gazebo-plugins
```

## 3. Clone the Package

Clone the necessary package repository from [https://github.com/damarquezg/autoinspect_jackal_companion_ws](https://github.com/damarquezg/autoinspect_jackal_companion_ws):

### Clone using HTTPS:
```bash
git clone https://github.com/damarquezg/autoinspect_jackal_companion_ws.git
```

### Clone using SSH:
```bash
git clone git@github.com:damarquezg/autoinspect_jackal_companion_ws.git
```

### Download ZIP file (alternative):
You can also download the repository as a ZIP file from the [https://github.com/damarquezg/autoinspect_jackal_companion_ws](https://github.com/damarquezg/autoinspect_jackal_companion_ws) and extract it manually.

## 4. Build the Workspace and Source It

Navigate to the workspace directory and build it using catkin:

```bash
cd autoinspect_jackal_companion_ws
catkin build
source devel/setup.bash
```

## 5. Connect to the Robot

Connect to the appropriate WiFi network:

- **WiFi Network:** `jackal-n`
- **Password:** `syntheticfastorange`
- **Jackal 4:** Connect to `jackal-4`
- **Jackal 5:** Connect to `jackal-5`

## 6. Configure ROS_MASTER and ROS_HOSTNAME

Modify your `~/.bashrc` file to set up ROS networking by adding the following lines:

```bash
export ROS_MASTER_URI=http://10.0.n.2:11311
export ROS_HOSTNAME=10.0.n.you
```

For specific Jackal robots:

```bash
export ROS_MASTER_URI=http://10.0.4.2:11311 # Jackal 4
export ROS_MASTER_URI=http://10.0.5.2:11311 # Jackal 5
```

## 7. Add Hostnames to `/etc/hosts`

Edit your `/etc/hosts` file (`sudo nano /etc/hosts`) and append the following lines:

For general setup:

```plaintext
10.0.n.3 jackal-n-mvc
10.0.n.2 cpr-jackal-10n-llc
```

For **Jackal 4**:

```plaintext
10.0.4.3 jackal-n-mvc
10.0.4.2 cpr-jackal-10n-llc
```

For **Jackal 5**:

```plaintext
10.0.5.3 jackal-n-mvc
10.0.5.2 cpr-jackal-10n-llc
```

## 8. Run Procman

Navigate to the workspace and run `procman_ros` with the following commands:

```bash
cd autoinspect_jackal_companion_ws
source devel/setup.bash
rosrun procman_ros sheriff -l src/autoinspect_jackal/autoinspect_jackal_bringup/config/procman/jackal.pmd
```

This completes the setup and operation process for the Jackal robot using Ubuntu and ROS Noetic.


## Have fun!