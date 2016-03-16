Welcome to the nre_simmultihusky wiki!

This is an example of simulating and controlling multiple Husky robots.  It is built as an extension of the Simulating Husky tutorial on http://wiki.ros.org/Robots/Husky

# Quick Start

The multihusky.launch file is a working example that instantiates two simulated Huskies in Gazebo.  The rviz setup is capable of using the interactive_marker_server to publish velocity commands to each Husky.

`roslaunch nre_simmultihusky multihusky.launch`

# Description: multihusky.launch

# Notes on Developing multihusky.launch
Consider as the starting point the husky_empty_world.launch file included in the [husky_gazebo](http://wiki.ros.org/husky_gazebo) package and described in the brief [Simulating Husky] (http://wiki.ros.org/husky_gazebo/Tutorials/Simulating%20Husky) tutorial.

Here is a diagram of the various files that are included in that launch file.

There are a lot of levels of abstraction.  The problem is that we have to make changes that need to percolate down to many of these files.  Here is an abbreviated list of things that need to be done to adapt this one robot example to allow for multiple simulated robots.
1. todo
2. todo