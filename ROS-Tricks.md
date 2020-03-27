# ROS-tricks

## 1. Develop ROS on a Jupyter Notebook

1. Install Anaconda2 (Python 2)
2. With Anaconda path enabled on `.bashrc`, run `pip install -U rosdep rosinstall_generator wstool rosinstall six vcstools`

This will install some ROS packages on Python distro on the Anaconda2 folder.

Also, make sure that all dependencies of the pip installation is met.

3. Comment out Anaconda path modifier on `.bashrc` (`# export PATH="/home/garamizo/anaconda2/bin:$PATH"). 
4. Start a new notebook with `~/anaconda2/bin/jupyter notebook`

## 2. Remote Access with SSH

### SSH Connection between Raspberry Pi and Ubuntu

- connect raspberry pi to laptop with Ethernet.
- Go the edit connection setting.
- Navigate to ipv4 option. Select method : shared to other computer.
- Then open command prompt and type command >"cat /var/lib/misc/dnsmasq.leases". You will get raspberry pi Ip from that.
- then open command prompt and type: ssh pi@"ip of raspberry pi"

### SSH Mount

- Install SSH on host: `sudo apt-get install sshfs`
- Mount pi root: `sudo sshfs -o allow_other garamizo@10.42.0.24:/ /home/garamizo/pi`
- Umount: `sudo fusermount -u /home/garamizo/pi`
- If it fails: `sudo umount /home/garamizo/pi`

### Copy Files From Remote

On base station, `sudo scp odroid@10.42.0.33:~/bags/*.bag .`

### Add Fingerprint

`ssh-keyscan -H 10.42.0.33 >> ~/.ssh/known_hosts`


## 3. Post-Process Bag Files

- Increase playback speed of bag file with the `-r` option for the `rosbag` command. 
- When processing the files inside a launch file, use the `required` tag on the rosbag node to close all nodes when bag file finishes. [Source](https://answers.ros.org/question/314099/postprocessing-bag-with-transform-node/)

## 4. ROS Kinetic + Python 3 

Follow [Medium tutorial](https://medium.com/@beta_b0t/how-to-setup-ros-with-python-3-44a69ca36674)
Except for [ROS Kinetic](https://stackoverflow.com/questions/49221565/unable-to-use-cv-bridge-with-ros-kinetic-and-python3) for the vision_opencv part.

**!Not working yet!**

This might help:
```
sudo -H pip3 install rosdep rospkg rosinstall_generator rosinstall wstool vcstools catkin_tools catkin_pkg pycryptodomex gnupg lz4
```
