<a name="Top"></a>
[\<< 返回主页](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_cn)

[EN](http://www.github.com/birlrobotics/birl_baxter/wiki/end_effector_teleoperation_control_en) | 中文

#示例 4 - 末端执行器的遥控
***
***


>#####导航栏
1. <a href="#Summary">概要</a>
2. <a href="#Video">示例视频</a>
3. <a href="#Quickstart">运行</a>
4. <a href="#Structure">程序框架</a>
5. <a href="#FAQ">常见问题</a>

<br /><br /><br />


<a name="Summary"></a>
###概要
***
*end_effector_teleoperation_control* 是一个通过键盘以及marker来遥控baxter机器人的end_point的程序包（package) 。<br />
到目前为止这个程序包 (package) 只在运行于 Ubuntu 14.04 的 ROS Hydro 版本上进行测试。如果你在该版本或者其它版本上运行我们的代码期间遇到问题，请联系我们。<br />
#####文件位置:
- ./demos/end_effector_teleoperation_control/src/end_effector_marker_control.cpp
- ./demos/end_effector_teleoperation_control/scripts/control_command_subscriber.py
- ./demos/end_effector_teleoperation_control/scripts/end_effector_command_solver.py
- ./demos/end_effector_teleoperation_control/scripts/end_effector_trajectory_client.py
- ./demos/end_effector_teleoperation_control/scripts/keyboard_control.py
- ./demos/end_effector_teleoperation_control/launch/end_effector_marker_control.launch

#####订阅的话题 (Subscriptions):

######在键盘模式下：

######节点：end_effector_trajectory_client.py
  - /robot/limb/right/endpoint_state
  - /robot/limb/left/endpoint_state
  - /robot/state
  - /robot/joint_states
  - /end_effector_command_solution

######节点：contorl_command_subscriber.py
  - /end_effector_command

######在marker模式下：

######节点：end_effector_trajectory_client.py
  - /robot/limb/right/endpoint_state
  - /robot/limb/left/endpoint_state
  - /robot/state
  - /robot/joint_states
  - /end_effector_command_solution

######节点：end_effecor_command_solver.py
  - /end_effector_command_position
  - /robot/joint_states
  - /robot/limb/right(left)/endpoint_state

#####发布的话题 (Publications):

######在键盘模式下：

######节点：end_effector_trajectory_client.py
  - /robot/limb/right(left)/joint_command
  - /robot/set_super_enable

######节点：contorl_command_subscriber.py
  - /end_effector_command_solution

######节点：keyboard_control.py
  - /end_effector_command

######在marker模式下：

######节点：end_effector_trajectory_client.py
  - /robot/set_super_enable
  - /robot/limb/left/joint_command
  - /robot/limb/right/joint_command

######节点：end_effector_marker_control.cpp
  - /end_effector_command_position

######节点：end_effecor_command_solver.py
  - /robot/limb/right(left)/joint_command
  - /end_effector_command_solution

<br /><br /><br />


<a name="Video"></a>
###示例视频
***
<a href="https://www.youtube.com/watch?v=W4MFaEnhbCc"><img src="http://img.youtube.com/vi/W4MFaEnhbCc/0.jpg"/></a>

[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](http://v.youku.com/v_show/id_XMTI3OTIxOTE1Mg==.html "Baxter Inverse Kinematics Teleoperation")

<a name="Quickstart"></a>
###运行
***
在你运行这个程序包（package）前, 请确认你的电脑已经正确与 baxter 建立了连接。然后请在终端中运行：
    
    （键盘控制模式）
    $ roslaunch end_effector_teleoperation_control end_effector_marker_control.launch keyboard:=true
或

    （marker控制模式）
    $ roslaunch end_effector_teleoperation_control end_effector_marker_control.launch keyboard:=true
    
如果想要获取更多信息或者寻求帮助，可以参阅接下来的 <a href="#FAQ">**常见问题**</a> 部分。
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
###程序框架
***
当你运行上面所说的 launch 文件后。<br />
1.如果你选择的是键盘模式，它将按顺序启动三个程序节点（node）：

  节点1：end_effector_trajectory_client.py

  节点2：contorl_command_subscriber.py

  节点3：keyboard_control.py

2.如果你选择的是marker控制模式，它将顺序启动四个程序节点（node）：

  节点1：end_effector_trajectory_client.py

  节点2：end_effector_marker_control.cpp

  节点3：end_effecor_command_solver.py

  节点4：rviz

<br /><br /><br />

<a name="FAQ"></a>
###常见问题
***
**问1**. 为什么在键盘控制下，按下按键后baxter不动？<br />
**答1**. 因为此时baxter的手臂关节到达了限制的位置，此时需要恢复至适当额的位置才能继续进行控制。<br />
<br />
<a name="Q2"></a>
**问2**. 为什么有时在marker控制模式中，进行旋转时不能正确控制end_point的位置？ <br />
**答2**. 因为在旋转的时候，计算出手臂的关节角度实际上baxter并不能实现，所以出现marker与end_point脱节的现象，此时只需重新给与baxter一个恰当的指令后，baxter又能重新被正确控制。<br />
<br />
**问3**. 为什么出现警告提示“RobotEnable: Failed to retrieve robot version from rosparam: rethink/software_version ”且进程终止？<br />
**答3**. 请确认你可以正常与baxter进行连接后在终端运行了：

$ ./baxter.sh

并确保运行时的当前目录为*baxter_ws* 。