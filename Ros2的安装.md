1.安装说明

1)ROS2安装网址教程 https://index.ros.org/doc/ros2/
2)电脑系统：Ubuntu18.04  安装最新版本：ROS2 Dashing Diademata
注意：ROS2安装过程最好在网速较好的环境下进行安装

2.安装步骤

1)设置区域设置，确保拥有支持UTF-8的语言环境。
$ sudo locale-gen en_US en_US.UTF-8
$ sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
$ export LANG=en_US.UTF-8

2)设置源。将ROS 2 apt存储库添加到系统中。 使用以下方式授权gpg密钥：
$ sudo apt update && sudo apt install curl gnupg2 lsb-release
$ curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -

然后将存储库添加到源列表中
$ sudo sh -c 'echo"deb[arch=amd64,arm64]http://packages.ros.org/ros2/ubuntu `lsb_release -cs` main" > /etc/apt/sources.list.d/ros2-latest.list'

3)安装ROS2的包
设置存储库后更新apt存储库缓存。
$ sudo apt update
进行桌面安装 ROS, RViz, demos, tutorials（推荐）
$ sudo apt install ros-dashing-desktop

。。。。。。或者。。。。。
基础安装：通信库，消息包，命令行工具。 没有GUI工具。（不推荐）
$ sudo apt install ros-dashing-ros-base
4)环境设置
安装命令行工具
$ sudo apt install python3-argcomplete

获取文件设置环境的语句：
source /opt/ros/dashing/setup.bash
将其添加到.bashrc文档中
$ echo "source /opt/ros/dashing/setup.bash" >> ~/.bashrc

5)安装其他RMW实现,默认情况下，使用RMW实现FastRTPS。 如果还使用了Ardent OpenSplice也可以安装。
$ sudo apt update
$ sudo apt install ros-dashing-rmw-opensplice-cpp # for OpenSplice

$ sudo apt install ros-dashing-rmw-connext-cpp # for RTI Connext (requires license agreement)


通过设置环境变量RMW_IMPLEMENTATION = rmw_opensplice_cpp，您可以切换为使用OpenSplice。 对于ROS 2版本Bouncy和更新版本，还可以选择RMW_IMPLEMENTATION = rmw_connext_cpp来使用RTI Connext。
6)额外使用ros1的软件包，在ros1和ros2之间搭桥
$ sudo apt update
$ sudo apt install ros-dashing-ros1-bridge


注：电脑上需要添加ROS1的源.
安装网址：http://wiki.ros.org/Installation/Ubuntu?distro=melodic
7)安装构建包的工具 colcon
$ sudo apt install python3-colcon-common-extensions


3.ROS2使用教程链接
 https://index.ros.org/doc/ros2/Tutorials/


