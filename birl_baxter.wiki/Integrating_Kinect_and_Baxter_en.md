<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_en)

EN | [中文](http://www.github.com/birlrobotics/birl_baxter/wiki/Integrating_Kinect_and_Baxter_cn)

#Demo 2 -  Integrating Kinect and Baxter and testing on MoveIt 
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
*Integrating Kinect and Baxter and testing on MoveIT* This is a demo ensure that the sensor is properly positioned and then test it. It need to compute the static transform between the base and the Kinect. Test case is to put a large obstacle on a table in front of the Baxter, and then use both the Kinect and Moveit to identify the object and avoid as the arm moves from one side to another..<br />

All relevant information for Integrating Kinect and Baxter and testing on MoveIT are found at: 
http://sdk.rethinkrobotics.com/wiki/Kinect_basics 

All relevant information for the calibration of the sensor is found at: 
https://github.com/sysurobotics/ros-tf-graph.

So far this node has been tested on ROS Hydro powered by Ubuntu 12.04 only. If you got any problem with the code, please contact us.<br />
#####Files Location:

ros_tf_graph https://github.com/sysurobotics/ros-tf-graph  
<br /><br /><br />



<a name="Video"></a>
###Video
***
http://v.youku.com/v_show/id_XMTI4NDE2MjEwOA==.html
<br /><br /><br />


<a name="Quickstart"></a>
###Quickstart
***
Beofore you run this node, please make sure your computer have been connected to the baxter.

**step1: Integrate the Kinect to Baxter**
* You may need to reboot the robot to correctly install the camera drivers. To start publishing the kinect camera, run the freenect_launch file: 

  `$ roslaunch freenect_launch freenect.launch rgb_frame_id:=camera_rgb_optical_frame depth_frame_id:=camera_depth_optical_frame:`


* In a separate RSDK shell, you can use image_view to look at the image disparity data: 

  `$ rosrun image_view disparity_view image:=/camera/depth/disparity`

* You can also just look at the rgb image:

  `$ rosrun image_view image_view image:=/camera/rgb/image_color`
<br /><br /><br />

**step2:  Calibrate the Kinect and Baxter**
* At first, download the package ros_tf_graph at:
https://github.com/sysurobotics/ros-tf-graph.
* open the file _ros-tf-graph/data/sensor_frames.txt_ and change the last line _/kinect0_link	/base_ to _/camera_link	/base_.
* launch tf_finder to build up a transform graph from Kinect:

  `$ rosrun ros_tf_graph tf_finder.py -b 1`

* Reads a configuration file containing a list of desired transforms (see sensor_frames.txt) and polls tf_finder to get the transforms. Once it's done, writes a pickle file with all transforms found:

  `$ rosrun ros_tf_graph tf_broadcaster.py -b 1 -f sensor_frames_file -r calibration_file name`

* loads a pickle file containing transforms and broadcasts them.

  `$ rosrun ros_tf_graph tf_broadcaster.py -b 1 -l`

* open the pickle file and copy the parameters to demo_baxter.launch, and the form is just like camera_link_pose:="1.0 0.0 0.0 0.0 0.0 0.0".

(when step2 is tested, the parameters seem wrong and we don't know why. So we use the default vale camera_link_pose:="0.0095 0.0 0.917 0.0 0.5244 0.0".)
<br /><br /><br />

**step3:  Test the system by using MoveIt and move the arm of the robot while avoiding collision with an observed obstacle**

(before that, exit the freenect_launch.)

* run the joint trajectory action server:

  `$ rosrun baxter_interface joint_trajectory_action_server.py`

* run the MoveIt demo and pass in a kinect argument:

  `$ roslaunch baxter_moveit_config demo_baxter.launch kinect:=true`

* After launching rviz, you should be able to see the input data from your depth sensor sensor in the environment. Then test it. Put a box before Baxter as the obstacle, and plan and execute it to make an arm move from one side to another side while avoiding collision with the box.
<br /><br /><br />


<a name="Structure"></a>
###Structure
***
**step 1:**
* freenect.launch
* package: image_view 

**step 2:**
* package: ros_tf_graph

**step 3:**
* joint_trajectory_action_server.py
* demo_baxter.launch
<br /><br /><br />


<a name="FAQ"></a>
###FAQ
***
**Q1**. How to open the pickle file by python?<br />
**A1**. Follow the instructions at: http://pythontips.com/2013/08/02/what-is-pickle-in-python/ <a name="Q2"></a>
<br />
**Q2**. How to get the package ros_tf_graph?<br />
**A2**. It can be found at https://github.com/sysurobotics/ros-tf-graph 
<br />
**Q3**. How to use ros_tf_graph?<br />
**A3**. Quick help is available with the -h option. such as
###
  `$ rosrun ros_tf_graph tf_broadcaster.py -h`
###
<br />

If you have any more questions or you have an idea about step 2, please contact 470616724@qq.com.







