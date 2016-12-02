<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_en)

EN | [中文](http://www.github.com/birlrobotics/birl_baxter/wiki/kinect_based_arm_tracking_cn)

#Demo 2 - Kinect Based Arm Tracking**
***
***

> ##### [<span class="octicon octicon-link"></span>]()Navigation
> 
> 1.  [Summary](#Summary)
> 2.  [Video](#Video)
> 3.  [Quickstart](#Quickstart)
> 4.  [Structure](#Structure)
> 5.  [FAQ](#FAQ)

<a name="user-content-Summary"></a>

### [<span class="octicon octicon-link"></span>](#summary)Summary

* * *

This is a demo that makes baxter to mimic the arm motion of a human.It use a package, openni_tracker, to get the data of a human body, which is in fact some tf frames related to the camera.Then, it translates these frames to arm angles, which are used to control the baxter.

So far this node has been tested on ROS Indigo powered by Ubuntu 14.04 only. If you got any problem with the code, please contact us.

##### [<span class="octicon octicon-link"></span>](#files-location)Files Location:

*   ./demos/kinect_based_arm_tracking/scripts/tf_listen_v8_controller.py
*   ./demos/kinect_based_arm_tracking/scripts/tf_listen_v8_puber.py



<a name="user-content-Video"></a>

### [<span class="octicon octicon-link"></span>](#video)Video

* * *
<a href="https://www.youtube.com/watch?v=TqW7vLGpb6M"><img src="http://img.youtube.com/vi/TqW7vLGpb6M/0.jpg"/></a>

[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](https://www.youtube.com/watch?v=TqW7vLGpb6M&feature=youtu.be "Arm Tracking")

<a name="user-content-Quickstart"></a>

### [<span class="octicon octicon-link"></span>](#quickstart)Quickstart



We had some problems in working with the openni in the first place, which showed some errors when we tried to use openni to connect the kinect.Then, following the solution of BastiAB in this website(https://github.com/ros-drivers/openni_tracker/issues/9#issuecomment-90533513), we make it work.
    
Here are the steps we take to run the demo:

 **!!!before everything!!!**

 **connect baxter or launch it in gazebo. make sure you are already able to control the robot.**

 1. follow the instructions of BastiAB in
https://github.com/ros-drivers/openni_tracker/issues/9#issuecomment-90533513
            
 2. connect the kinect to your PC    

 3. open a terminal, run:

 `roslaunch openni_launch openni.launch `

  this command will use openni to connect to the kinect.
then, open a terminal, run:

 `rosrun openni_tracker openni_tracker`

  this command will run the tracker code and thus generate skeletons of human bodies.
  
 4. open a terminal, run:

    ` rosrun rviz rviz`

  when rviz is launched, choose "openni_depth_frame" in Fixed Frame, add TF to display.
  You should see a least one skeleton of a human body now. 
If nothing shows, make sure some one stands in front of the kinect.

 5. choose the index of the body you want to track in rviz.
open our puber code, change the value of "user_index"

  for example:

  we want to tract the person with 'head_1', 

  then we change the value of "user_index" to be '1' in tf_listen_v8_puber.py

  (note: '1' is a character, not an integer)

  now, open a terminal, run:

  `rosrun [package_name] tf_listen_v8_puber`

  this command will make our puber run.

  the puber is used to receive and smooth the data of the tracked body, then publish them.

 6. open a terminal, run:

  `rosrun [package_name] tf_listen_v8_controller`

  this command will make our controller run.

  it subscribes to the topics of smoothed data published by our puber, and controls the baxter accordingly.

 7. now move your arms in front of the kinect, and the baxter will mimic you!


To read more detail or find the solutions to some problems, please refer to [**FAQ**](#FAQ) part below.

<a name="user-content-Structure"></a>

### [<span class="octicon octicon-link"></span>](#structure)Structure

tf_listen_v8_puber.py

This node use tf to listen to the data of a human body using TF, and smooth them before publish them out.


tf_listen_v8_controller.py

This node subscribe to the topics published by tf_listen_v8_puber.py, it uses the smoothed data to control the baxter.
 
<a name="user-content-FAQ"></a>

### [<span class="octicon octicon-link"></span>](#faq)FAQ

* * *

**Q1**. Why should we smooth the data?

**A1**. The data collected from the camera is filled with noise, we find that even the body stands still, the data could range in [0,2] which is unacceptable. So we create a node to smooth it.

<a name="user-content-Q2"></a>**Q2**. I can't use openni_launch to connect the kinect. What to do?

**A2**. The solution to this problem is to follow the answer of BastiAB in 
https://github.com/ros-drivers/openni_tracker/issues/9#issuecomment-90533513. After following all the steps there, you should make it work.

**Q3**. I can't see anything in rviz. What to do?

**A3**. Make sure:

1. You have successfully connect to the kinect.

2. In the terminal that runs openni_tracker, some messages like "....User X...." show.

3. You have choose the right fixed frame in rviz, "openni_depth_frame".

4. You have add TF in rviz.

If all the steps above have been done and it still don't work, you should follow the answer of Q2, to reinstall the openni and other things.

If it still don't work, contact us!