## SLAM approach to create and save maps.

***
_First step we need to launch Gazebo: _ <br>

`$ export TURTLEBOT3_MODEL = waffle_pi`<br>
`$ roslaunch tutrlebot3_gazebo turtlebot3_world.launch`

_Secondly we need to launch SLAM:_ <br>

`$ export TURTLEBOT3_MODEL = waffle_pi`<br>
`$ roslaunch tutrlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping`

_Then, remotely control turtlebot3: _ <br>

`$ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch`

_After that, we should type the following code for saving the map: _ <br>

`$ rosrun map_server map_saver -f ~/map`

***
1- Execute Gazebo: <br>

2- Execute navigation: 

You need to open a new terminal window and write the following piece of code: <br>

`$ export TURTLEBOT3_MODEL = waffle_pi`<br>
`$ roslaunch tutrlebot3_navigation turtlebot3_navigation.launch map_file:= $HOME/map.yaml`


***
That's all... you're ready to go with it now, enjoy :)