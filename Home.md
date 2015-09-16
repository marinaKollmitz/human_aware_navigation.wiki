Welcome to the human_aware_navigation wiki!

The human_aware_navigation repository includes ROS packages to enable the planning of navigation paths that take human comfort into account. To following steps explain how to get the human_aware_navigation framework up and running and how to test the navigation with the Turtlebot in simulation. They assume that you have ros (indigo) installed and a catkin workspace configured (http://wiki.ros.org/).

# Get the Code

Go to your catkin_ws src directory:

```
$cd ~/catkin_ws/src
```

Clone the following packages from GitHub:

```
$git clone https://github.com/marinaKollmitz/people.git
$git clone https://github.com/marinaKollmitz/lattice_planner.git
$git clone https://github.com/marinaKollmitz/human_aware_navigation.git
$git clone https://github.com/marinaKollmitz/timed_path_follower.git
```

Make sure you have all required dependencies installed:

```
$cd ~/catkin_ws
$rosdep install --from-paths src --ignore-src --rosdistro indigo -y
```

Now compile:

```
$catkin_make
```

# Run the Human Aware Navigation 

If you want to test the social navigation behavior in simulation, first start the gazebo simulator with the turtlebot playground:

```
$roslaunch turtlebot_gazebo turtlebot_world.launch
```

Otherwise, start the robot and the robot driver.
To start the human aware navigation, launch:

```
$roslaunch human_aware_nav_launch navigation.launch
```

This command starts move_base with the lattice_planner as the global planner for time dependent planning (https://github.com/marinaKollmitz/lattice_planner) and the timed_path_follower as the local planner for path following (https://github.com/marinaKollmitz/timed_path_follower.git). Please refer to their GitHub pages for more information of how to configure them. The layered dynamic cost map plugin for the lattice_planner is specified as the social layers plugin from the dynamic_social_costmap package (from the human_aware_navigation repository). Furthermore, the launch file starts a constant velocity prediction node and rviz. 

You should already be able to set goals in rviz and watch the robot navigate autonomously. To test the behavior around humans you can run a fake prediction node that simulates a person walking in a straight line with constant velocity from a starting position:

```
$rosrun people_detection fake_detection
```

[[images/human-aware-nav.png]]

To change the starting position, run the command with parameters and change them to your desired velocity and starting position (in map coordinates):

```
$rosrun people_detection fake_detection _x:=-5.74 _y:=-1.1 _phi:=0.0 _vel:=0.4
```

Of cause you can also fire up your favourite people detector to detect people in the environment. Make sure it publishes people_msgs::People messages on the "people" topic with velocity information.

# Configure the Human Aware Navigation

There are many parameters that your can use to modify the behavior of the lattice_planner and the timed_path_follower, see their GitHub pages. To adjust the parameters of the defined social cost function you can use dynamic reconfigure ("dynamic_social_costmap").

You can also use your own fancy people prediction algorithms or social cost models inside the human-aware-navigation framework. 

To change the people prediction, simply exchange the constant velocity prediction in the human_aware_nav_sim navigation.launch file with your prediction node. Make sure it publishes people_msgs::PeoplePrediction messages on the "people_prediction" topic so that the dynamic social costmap layers can be updated. 

You can also include your own social cost model. Create a plugin for the dynamic layers of the dynamic costmap used by the lattice planner, like the dynamic social layers plugin in the dynamic_social_costmap package (from the human_aware_navigation repository). It must adhere to the lattice_planner::DynamicLayers interface. Now set the parameter "move_base/TBPlanner/dynamic_layers_plugin" of the lattice_planner to use your defined plugin (fully qualified plugin type for dynamic layers to be used). Change the parameter in human_aware_nav_launch move_base.launch. Again, see https://github.com/marinaKollmitz/lattice_planner for more details.