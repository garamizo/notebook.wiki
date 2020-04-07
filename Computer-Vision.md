# Computer Vision

## System Setup

OpenCV and PCL that comes with ROS does not support CUDA.
You have to install these libraries from source.
Then each ROS package that depends on OpenCV and PCL must be compiled from source so that apt-get does not try to install the ROS version of OpenCV and PCL. If it does, there will be multiple, conflicting, libraries in the system.

Install ROS-barebones, latest version of CUDA, OpenCV, PCL, then ROS packages from source - as needed. See:
- [CUDA, ROS, OpenCV, PCL](http://rishabh-singh.in/setting-up-cuda-ros-opencv-pcl-gazebo-and-other-essential-libraries-related-to-image-processing-and-robotics/)
- [OpenCV for Ubuntu 18](https://rahulvishwakarma.wordpress.com/2018/07/12/compile-and-setup-opencv-3-4-x-on-ubuntu-18-04-lts-with-python-virtualenv-for-image-processing/)  

## Samples

`/usr/local/share/OpenCV/samples/python`