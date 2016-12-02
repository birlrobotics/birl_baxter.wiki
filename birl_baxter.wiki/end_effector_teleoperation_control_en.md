<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_en)

EN | [中文](http://www.github.com/birlrobotics/birl_baxter/wiki/end_effector_teleoperation_control_cn)

#Demo 4 - End_effector Teleoperation Control
***
***


>#####Navigation
1. <a href="#Summary">Summary</a>
2. <a href="#Video">Video</a>
3. <a href="#Quickstart">Quickstart</a>
4. <a href="#Structure">Structure</a>
5. <a href="#FAQ">FAQ</a>

<br /><br /><br />


<a name="Summary"></a>
###Summary
***
*end_effector_teleoperation_control* is a package to teleoperate the end_point of baxter using keyboard and marker.<br />
So far this node has been tested on ROS Indigo powered by Ubuntu 14.04 only. If you got any problem with the code, please contact us.<br />
#####Files Location:
- ./demos/end_effector_teleoperation_control/src/end_effector_marker_control.cpp
- ./demos/end_effector_teleoperation_control/scripts/control_command_subscriber.py
- ./demos/end_effector_teleoperation_control/scripts/end_effector_command_solver.py
- ./demos/end_effector_teleoperation_control/scripts/end_effector_trajectory_client.py
- ./demos/end_effector_teleoperation_control/scripts/keyboard_control.py
- ./demos/end_effector_teleoperation_control/launch/end_effector_marker_control.launch

#####Subscriptions:

######In keyboard mode：

######node：end_effector_trajectory_client.py
  - /robot/limb/right/endpoint_state
  - /robot/limb/left/endpoint_state
  - /robot/state
  - /robot/joint_states
  - /end_effector_command_solution

######node：contorl_command_subscriber.py
  - /end_effector_command

######In marker mode：

######mode：end_effector_trajectory_client.py
  - /robot/limb/right/endpoint_state
  - /robot/limb/left/endpoint_state
  - /robot/state
  - /robot/joint_states
  - /end_effector_command_solution

######mode：end_effecor_command_solver.py
  - /end_effector_command_position
  - /robot/joint_states
  - /robot/limb/right(left)/endpoint_state

#####Publications:

######In keyboard mode：

######node：end_effector_trajectory_client.py
  - /robot/limb/right(left)/joint_command
  - /robot/set_super_enable

######node：contorl_command_subscriber.py
  - /end_effector_command_solution

######node：keyboard_control.py
  - /end_effector_command

######In marker mode：

######node：end_effector_trajectory_client.py
  - /robot/set_super_enable
  - /robot/limb/left/joint_command
  - /robot/limb/right/joint_command

######node：end_effector_marker_control.cpp
  - /end_effector_command_position

######node：end_effecor_command_solver.py
  - /robot/limb/right(left)/joint_command
  - /end_effector_command_solution
<br /><br /><br />


<a name="Video"></a>
###Video
***
<a href="https://www.youtube.com/watch?v=W4MFaEnhbCc"><img src="http://img.youtube.com/vi/W4MFaEnhbCc/0.jpg"/></a>

[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](http://v.youku.com/v_show/id_XMTI3OTIxOTE1Mg==.html "Baxter Inverse Kinematics Teleoperation")

<a name="Quickstart"></a>
###Quickstart
***
Beofore you run this package, please make sure your computer have been connected to the baxter. And launch:

    （keyboard  control mode）
    $ roslaunch end_effector_teleoperation_control end_effector_marker_control.launch keyboard:=true
or

    （marker control mode）
    $ roslaunch end_effector_teleoperation_control end_effector_marker_control.launch keyboard:=true
    
To read more detail or find the solutions to some problems, please refer to <a href="#FAQ">**FAQ**</a> part below.
<br /><br /><br />

## Keys
The following keys are used to move a limb:
* 	keyboard_binding["w"] = "up"
* 	keyboard_binding["s"] = "down"
* 	keyboard_binding["a"] = "left"
* 	keyboard_binding["d"] = "right"
* 	keyboard_binding["q"] = "backward"
* 	keyboard_binding["e"] = "forward"
* 	keyboard_binding["f"] = "switch limb to "
* 	keyboard_binding["z"] = "orientation_x"
* 	keyboard_binding[" "] = "keep"
* 	keyboard_binding["k"] = "further"
* 	keyboard_binding["l"] = "closer"

<a name="Structure"></a>
###Structure
***
1. If you choose keboard control, then when you fire up the launch file above, it will start running the following three nodes.<br />
  node 1：end_effector_trajectory_client.py

  node 2：contorl_command_subscriber.py

  node 3：keyboard_control.py

2. If you choose marker control, then when you fire up the launch file above, it will start running the following four nodes.<br />
  node 1：end_effector_trajectory_client.py

  node 2：end_effector_marker_control.cpp

  node 3：end_effecor_command_solver.py

  node 4：rviz

<br /><br /><br />


<a name="FAQ"></a>
###FAQ
***
**Q1**. Why baxter is motionless after pressing the button in the way of keyboard control sometimes?<br />
**A1**. Because the arm of baxter is limited at this time, and you can continue to control by moving the arm into proper position. <br />
<br />
<a name="Q2"></a>
**Q2**. Why the position of end_point is improper or the arm is stucked in the way of marker control?<br />
**A2**. Because the calculated result isn't suitable in reality and the arm can't move into the desired pose. And at this time, you just need to give a proper command then the baxter can be controled again.<br />
<br />
**Q3**. Why I got "RobotEnable: Failed to retrieve robot version from rosparam: rethink/software_version" and process abort?<br />
**A3**. Ensure you can connect to the baxter and you type:

    $ ./baxter.sh
    
And be ensure the current directory is */baxter_ws*.