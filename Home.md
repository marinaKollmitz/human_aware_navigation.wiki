Welcome to the human_aware_navigation wiki!

The human_aware_navigation repository includes ROS packages to enable the planning of navigation paths that take human comfort into account. To following steps explain how to get the human_aware_navigation framework up and running and how to test the navigation with the Turtlebot in simulation. They assume that you have ros (indigo) installed and a catkin workspace configured (http://wiki.ros.org/).

# Get the code

Go to your catkin_ws src directory:

  `$cd ~/catkin_ws/src`

Clone the following packages from GitHub:

  `$git clone https://github.com/marinaKollmitz/people.git`

  `$git clone https://github.com/marinaKollmitz/lattice_planner.git`

  `$git clone https://github.com/marinaKollmitz/human_aware_navigation.git`

  `$git clone https://github.com/marinaKollmitz/timed_path_follower.git`

Make sure you have all required dependencies installed:

  `$rosdep install --from-paths src --ignore-src --rosdistro indigo -y`



