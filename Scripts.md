1. hello world example  
  /*
   * hello.cpp
   *
   *  Created on: Nov 1, 2014
   *      Author: Roi Yehoshua
   */
 
  #include "ros/ros.h"
 
  int main(int argc, char **argv)
  {
      ros::init(argc, argv, "hello");
 
      ros::NodeHandle nh;
      ros::Rate loop_rate(10);
 
      int count = 0;
      while (ros::ok()) // Keep spinning loop until user presses Ctrl+C
      {
          ROS_INFO_STREAM("hello world" << count);
 
          ros::spinOnce(); // Allow ROS to process incoming messages
          loop_rate.sleep(); // Sleep for the rest of the cycle
          count++;
      }
 
      return 0;
  }

ros::init()
A version of ros::init() must be called before using any of the rest of the ROS system
Typical call in the main() function:
    ros::init(argc, argv, "Node name");
Node names must be unique in a running system

ros::NodeHandle
The main access point to communications with the ROS system.
Provides public interface to topics, services, parameters, etc.
Create a handle to this process’ node (after the call to ros::init()) by declaring:
    ros::NodeHandle node;
The first NodeHandle constructed will fully initialize the current node
The last NodeHandle destructed will close down the node

ros::Rate
A class to help run loops at a desired frequency.  
Specify in the c’tor the destired rate to run in Hz
    ros::Rate loop_rate(10);

ros::Rate::sleep() method
Sleeps for any leftover time in a cycle.
Calculated from the last time sleep, reset, or the constructor was called

ros::ok()
Call ros::ok() to check if the node should continue running
ros::ok() will return false if:
a SIGINT is received (Ctrl-C)
we have been kicked off the network by another node with the same name
ros::shutdown() has been called by another part of the application.
all ros::NodeHandles have been destroyed



