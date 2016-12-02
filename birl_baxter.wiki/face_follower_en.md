<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_en)

EN | [中文](http://www.github.com/birlrobotics/birl_baxter/wiki/face_follower_cn)

#Demo 1 - Face Follower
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
*face_follower* is a node that makes the baxter recognize your face and keep its face following yours.<br />
So far this node has been tested on ROS Hydro powered by Ubuntu 12.04 only. If you got any problem with the code, please contact us.<br />
#####Files Location:
- ./demos/demos_sysu_baxter/src/face_follower.py
- ./demos/demos_sysu_baxter/launch/face_follwer.launch

#####Subscriptions:
- /cameras/head_camera/camera_info (remap from /camera_info)
- /roi

#####Publications:
- /robot/head/command_head_pan
<br /><br /><br />


<a name="Video"></a>
###Video
***
Uploading...It will coming soon!
<br /><br /><br />


<a name="Quickstart"></a>
###Quickstart
***
Beofore you run this node, please make sure your computer have been connected to the baxter. And launch:

    $ roslaunch baxter_demos baxter_face_follower.launch
    
To read more detail or find the solutions to some problems, please refer to <a href="#FAQ">**FAQ**</a> part below.
<br /><br /><br />


<a name="Structure"></a>
###Structure
***
When you fire up the launch file above, it starts up 4 nodes.<br />
The **1st** one turn off the *left_hand_camera* and the **2nd** one turn on the *head_camera*. Because only two cameras can be on at the same time due to limited bandwidth capabilities. [See the official announcement](http://sdk.rethinkrobotics.com/wiki/Camera_Control_Tool)<br />
The **3rd** node it starts is the *face_tracker2* from rbx1 code. We use this node to do the face recognition. This means you should git a copy of rbx1 code into your baxter workspace. To download rbx1 code, please refer to **FAQ** part <a href="#Q2">**Q2**</a>.<br />
The **4th** node is exactly the one we created for following your face using PD Algorithm.
<br /><br /><br />


<a name="FAQ"></a>
###FAQ
***
**Q1**. Can I make the image processing faster/more precise?<br />
**A1**. Of course. The default resolution of *head_camera* is 480x300. You can change it in the launch file. Please choose one of the resolutions below: 1280x800, 960x600, 640x400, 480x300, 384x240, 320x200. The larger the resolution you choose, the slower the image processing will be, but more percise to detect a face. <br />
<br />
<a name="Q2"></a>
**Q2**. Why I got "ResourceNotFound: rbx1_vision" and cannot launch the demo?<br />
**A2**. It seems that you didn't download the rbx1 code correctly. Follow the commands below (for Hydro Version):

    $ roscd 
    $ cd src 
	$ git clone https://github.com/pirobot/rbx1.git
	$ cd rbx1
	$ git checkout hydro_devel
	$ cd ..
	$ catkin_make
	
<br />
**Q3**. Why I got "Failed to get current head state from /robot/head/head_state" and process abort?<br />
**A3**. Ensure you can connect to the baxter. If you type:

    $ rostopic list | grep head_sate
    
Then you should see topic */robot/head/head_state*.