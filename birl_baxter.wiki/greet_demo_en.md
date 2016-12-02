<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_en)

EN | [中文](http://www.github.com/birlrobotics/birl_baxter/wiki/greet_demo_cn)

#Demo 3 - Greet Demo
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
*Greet Demo* is a function that let baxter can talk with people and  react accordingly, such as showing a happy or sad face, shacking hands with people , looking at people and using voice to answer the questions.<br />
#####Files Location:
- ./demos/GreetDemo/voice_nav.py

<a name="Video"></a>
###Video
***
<a href="https://www.youtube.com/watch?v=nR3YMuXSeV4"><img src="http://img.youtube.com/vi/nR3YMuXSeV4/0.jpg"/></a>

[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](http://v.youku.com/v_show/id_XMTM0MjE0MzE5Ng==.html "Baxter Basic Greet Demo")

<a name="Quickstart"></a>
###Quickstart
***
Before you run this node, please make sure your computer have been connected to the baxter.Then launch:
###
    1.let the baxter follow your face
    $ roslaunch baxter_demos baxter_face_follower.launch
###
    2.let the baxter hear and understand your words.
    $ roslaunch rbx1_speech voice_nav_commands.launch
###
    3.let the baxter react to your words.
    $ rosrun baxter_examples voice_nav.py
###
    4.allow the baxter to speak.
    $ rosrun sound_play soundplay_node.py
###
    5.allow the baxter to move.
    $ rosrun baxter_interface joint_trajectory_action_server.py
###
Then you can say words like hello or byebye and it will react.
###
To read more detail or find the solutions to some problems, please refer to <a href="#FAQ">**FAQ**</a> part below.
<br /><br /><br />


<a name="Structure"></a>
###Structure
***
Only one file, voice_nav.py.<br />
**1st** it receives commands from *recognizer.py* which is used by voice_nav_commands.launch, and it reacts in different way according to the command.
<br />
**2nd** it runs many nodes: xdisplay_image.py for following face, soundplay_node.py for speaking, joint_trajectory_file_playback.py for moving its hands as plan.
<br /><br /><br />


<a name="FAQ"></a>
###FAQ
***
**Q1**. Where is the face follower launch file?<br />
**A1**. Its location is sysu_baxter/demos/face_tracker,more details can be found at https://github.com/sysurobotics/sysu_baxter/wiki/face_follower_en.
<a name="Q2"></a>
<br />
###
**Q2**. How to get the packages for speech recognition?<br />
**A2**. install the ROS pocketsphinx package for speech recognition by running as follows:
###
      $ sudo apt-get install gstreamer0.10-pocketsphinx
      $ sudo apt-get install ros-indigo-pocketsphinx
      $ sudo apt-get install ros-indigo-audio-common
      $ sudo apt-get install libasound2
      $ sudo apt-get install gstreamer0.10-gconf
<br />
**Q3**. Where is the rbx1_speech?<br />
**A3**. You can download it from github repository by typing this:
###
    $ git clone https://github.com/pirobot/rbx1.git
<br />
**Q4**. where does the package sound_play come from?<br />
**A4**. It has been installed in Q2 by typing:
###
      $ sudo apt-get install ros-indigo-audio-common
      $ sudo apt-get install libasound2
<br />
**Q5**. The baxter can't understand my word successfully.
<br />
**A5**. You need to update your nav_command which is located in rbx1_speech/config,this can help your baxter know more vocabularies.
<br />
To do so,first open nav_command.txt and add the word you want to say at the end of the file.
<br />Then upload it to http://www.speech.cs.cmu.edu/tools/lmtool-new.html where you can get a zip file.
<br />Finally change every file's name to nav_command and put all of them into rbx1_speech/config.
<br />
###
**Q6**. How can I get more details about sound recognition and sound play?
<br />
**A6**. The book *ros_by_example_indigo_volume_1*, chapter 9,it is a good guidance for studying about ros.
<br />
If you have any more questions,please contact 772018253@qq.com.