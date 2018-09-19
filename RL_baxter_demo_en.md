<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_en)

EN | [中文](http://www.github.com/birlrobotics/birl_baxter/wiki/face_follower_cn)

#Demo 12 - RL_baxter_demo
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
*RL_Baxter* is a package that trains baxter using reinforcement learning .<br />
So far this node has been tested on ROS Kinetic powered by Ubuntu 16.04 only. If you got any problem with the code, please contact us.<br />
<br /><br /><br />


<a name="Video"></a>
###Video
***
Uploading...It will coming soon!
<br /><br /><br />
<a href="http://v.youku.com/v_show/id_XMzM4MzA5ODAyNA==.html?spm=a2hzp.8244740.0.0"></a>

[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](http://v.youku.com/v_show/id_XMzgyODk3NjQyNA==.html "RL_baxter")

<a name="Quickstart"></a>
###Quickstart
***
Beofore you run this node, please make sure your computer launch baxter simulation:

    $ cd ~/ros_ws
    $ ./baxter.sh sim
    $ roslaunch baxter_gazebo baxter_world.launch
    
To read more detail or find the solutions to some problems, please refer to the blog https://blog.csdn.net/Will_Ye/article/details/81087463 .
<br /><br /><br />


<a name="Structure"></a>
###Structure
***
This package consist of 3 parts.<br />
The **1st** one is the HER algorithm. It can figure out the strategy after given the environment and agent. [See HER official announcement](https://www.openai.com/)<br />
The **2nd** one is a ros node. It create a system through which baxter interact with environment. This part works as a bridge that connect the other parts.<br />
The **3rd** one is a ros node. It launch the baxter simulation.
<br /><br /><br />


<a name="FAQ"></a>
###FAQ
***
**Q1**. Can't parse message of type "gazebo.msgs.Packet" because it is missing required fields: stamp, type<br />
**A1**.If you encounter with  this error, it means that you don't launch the simulation environment. <br />
<br />
<a name="Q2"></a>
**Q2**. Which python can I use?<br />
**A2**. We highly recommend the virtualenv tool. You can switch between multiple python with the help of it.[See virtualenv official announcement](https://realpython.com/python-virtual-environments-a-primer/)
<br />
    
For more detail about installing the gym, mujoco, mujoco-py and baselines, plz refer https://blog.csdn.net/Will_Ye/article/details/81087463*.