# Working way

Install ROS desktop-full then compile OpenCV from source, with GPU and contrib packages.

Then build ROS catkin packages using the alternate OpenCV:

```
catkin_make -DCMAKE_BUILD_TYPE=Release -DOpenCV_DIR=/home/garamizo/opencv_build/opencv
```

`/home/garamizo/opencv_build/opencv` contains the build directory.

# Old way

1. Install ROS desktop, but not the full version. Otherwise OpenCV (non-GPU) will be installed.

2. [Install OpenCV-GPU](https://gist.github.com/raulqf/a3caa97db3f8760af33266a1475d0e5e)

3. The following packages must be installed from source:
image_common    laser_geometry  rtabmap_ros  vision_opencv
gazebo_ros_pkgs  image_pipeline  laser_pipeline  rviz

4. Install following packages:

[Gazebo 9.0](http://gazebosim.org/tutorials?cat=install&tut=install_ubuntu&ver=9.0) (for ROS Melodic): Use alternative installation to install exactly version 9.
