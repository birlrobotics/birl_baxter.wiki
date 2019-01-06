<a name="Top"></a>
[\<< 返回主页](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_cn)

[EN](http://www.github.com/birlrobotics/birl_baxter/wiki/Collaborative_Manipulation_en) | 中文

# 示例 10 - 双手持球运动
***
***


>##### 导航栏
1. <a href="#Summary">概要</a>
2. <a href="#Video">示例视频</a>
3. <a href="#Quickstart">运行</a>
4. <a href="#Structure">程序框架</a>
5. <a href="#Reference">参考</a>
6. <a href="#FAQ">常见问题</a>

<br /><br /><br />


<a name="Summary"></a>
### 概要
***
*baxter_dqcontrol* 是一个使 baxter 保持双手持球的程序节点 (node) 。<br />
到目前为止这个程序结点 (node) 只在运行于 Ubuntu 14.04 的 ROS indigo 版本上进行测试。如果你在该版本或者其它版本上运行我们的代码期间遇到问题，请联系我们。<br />
##### 文件位置:
- ./demos/demos_sysu_baxter/src/ros_dqcontorl

##### 订阅的话题 (Subscriptions):
- /robot/digital_io/left_itb_button0/state


##### 发布的话题 (Publications):
- /baxter_dqcontrol/left/pose
- /baxter_dqcontrol/right/pose
- /baxter_dqcontrol/left/error_info
<br /><br /><br />


<a name="Video"></a>
### 示例视频
***
<a href="https://www.youtube.com/watch?v=9F1A14m00h8"><img src="http://img.youtube.com/vi/9F1A14m00h8/0.jpg"/></a>
[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](http://v.youku.com/v_show/id_XMTI4Mzc4NzEwMA==.html "Baxter Collaborative Manipulation")


<a name="Quickstart"></a>
### 运行
***
在你运行这个程序结点 (node) 前, 请确认你的电脑已经正确与 baxter 建立了连接。接着移动baxter的左右手臂，令baxter双手持球，然后启动机器人关节轨迹运动服务请在终端中运行：

    $ rosrun baxter_interface joint_trajectory_action_server.py 2>&1 &

启动双手协调运动控制，之后在新的终端中运行：
     
     $ rosrun dq_robotics baxter_dq_control

然后按下baxter左手臂上的旋钮。这时就会启动控制。接下来只要移动baxter的右手，左手会自动跟随右手运动，保持球不掉落。
<br />其次你也可以在新的终端运行：

     $ rosrun rqt_gui rqt_gui -s reconfigure
在dynamic baxter里有PID的参数设置，同时也可以停止控制程序，重新设定球的位置以及双手协调运动控制。注意必须先设定球的位置，也即是初始化双手的相对位置之后，才可以进行双手协调控制。
<br />如果想要获取更多信息或者寻求帮助，可以参阅接下来的 <a href="#FAQ">**常见问题**</a> 部分。
<br /><br /><br />


<a name="Structure"></a>
### 程序框架
***
当你运行上面的**baxter_dq_control**节点后，主要会两件事情。
<br />**第一个**是初始化相对位置，当你按动baxter左手上的按钮时，程序就会记录此时两只手臂的相对位置。也是期望的相对位置。
<br />**第二个**开始跟随动作，会先计算当前baxter右手和左手的位置，接着跟初始记录的期望相对位置，计算出左手的期望位置，跟当前的左手位置对比，得出误差，再利用PID控制得到baxter左手的运动速度。
<br /><br /><br />

<a name="Reference"></a>
### 参考
http://sdk.rethinkrobotics.com/wiki/Collaborative_Manipulation

<a name="FAQ"></a>
### 常见问题
***