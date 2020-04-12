# Data Types in ROS

 - sensor_msgs::PointCloud2: Standard for ROS. n-Dimensional. A message containing raw data.
 - pcl::PointCloud<T>: core class in PCL library. Give access to fields. Convert to this for processing.

Converting between types with `pcl::fromROSMsg` and `pcl::toROSMsg` from `pcl_conversions/pcl_conversions.h`.

Note that you can subscribe and advertise `pcl::PointCloud` objects directly by using the appropriate template.