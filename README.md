# Modified simulation for kalman filters project (Master Class Feb 2022)
Author: Roberto Zegers R.  
Date: June 2022 

Step 1: Get the new `kalman_filters_project_sim` package  

Go inside simulation_ws/src

`cd ~/simulation_ws/src`

and run:

`git clone https://bitbucket.org/theconstructcore/kalman_filters_project_sim`  

Step 2: make sure you can build the workspace  

```
cd ..
catkin_make
```

Now you have a new package with an rb1 robot model that implements the libgazebo_ros_diff_drive.so plugin which is configured to not publish a TF from base_link to odom. If you need you can modify that by changing the parameter <publishOdomTF>.

Have a look a the robot model, the file is located here:

`simulation_ws/src/kalman_filters_project_sim/urdf/rb1` 

The filename is:  

`rb1_diff_drive_base.xacro`  

At the very bottom you will see the libgazebo_ros_diff_drive.so plugin.  

From now on you start the simulation for the project with this command:  

`roslaunch kalman_filters_project_sim kalman_filters_project_sim.launch`  

Please check that you can command the robot using the /cmd_vel topic.  
Important: use the /cmd_vel topic, and not /robot/cmd_vel.  

```
rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.2" -1
``` 

Important: Since some of frame names have changed, you will need to make one small adjustment inside noisy_odom for it to work with the new robot model.

In line 152, change this:
noisy_odom_transform.child_frame_id = "robot_base_footprint"

to this:
noisy_odom_transform.child_frame_id = "base_footprint"

Then run noisy odom:

```
roslaunch noisy_odom noisy_odom.launch
rostopic echo /odom_noisy
```
