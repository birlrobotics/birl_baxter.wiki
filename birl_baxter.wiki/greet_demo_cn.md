<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_en)

[EN](http://www.github.com/birlrobotics/birl_baxter/wiki/greet_demo_en) | 中文

#示例3 - 交流动画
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
*Greet Demo* 实现的功能是让baxter能够跟人类交流并且作出相应的动作反应，例如展示一张快乐或者是悲伤的脸，与人握手，用头注视着人然后用声音来回答人提出的问题。<br />
#####文件位置:
- ./demos/GreetDemo/voice_nav.py

<a name="Video"></a>
###示例视频
***
[![IMAGE ALT TEXT](http://www.youtube.com/yt/brand/media/image/YouTube-logo-dark.png)](https://youtu.be/nR3YMuXSeV4 "Baxter Basic Greet Demo")
[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](http://v.youku.com/v_show/id_XMTM0MjE0MzE5Ng==.html "Baxter Basic Greet Demo")


<a name="Quickstart"></a>
###运行
***
首先，你需要把GreetDemo里的所有内容放到~/your_baxter_ws/src/baxter_examples/scripts中去。在你运行这个程序结点 (node) 前, 请确认你的电脑已经正确与 baxter 建立了连接。然后请在终端中运行：
###
    1.让baxter头随着你转动
    $ roslaunch baxter_demos baxter_face_follower.launch
###
    2.让baxter听到并听懂你说的话
    $ roslaunch rbx1_speech voice_nav_commands.launch
###
    3.让baxter对你的话做出反应
    $ rosrun baxter_examples voice_nav.py
###
    4.使baxter能够说话
    $ rosrun sound_play soundplay_node.py
###
    5.使baxter能够移动
    $ rosrun baxter_interface joint_trajectory_action_server.py
###
接着你就可以对他说Hello，byebye然后看他反应。
###
如果想要获取更多信息或者寻求帮助，可以参阅接下来的<a href="#FAQ">**常见问题**</a>部分。
<br /><br /><br />


<a name="Structure"></a>
###程序框架
***
我们只有voice_nav.py这个文件.<br />
**第一**，他从voice_nav_commands.launch里的*recognizer.py*接受信息，根据不同的信息做出特定的反应。
<br />
**第二**，他调用了不同的节点：xdisplay_image.py负责显示面部表情，soundplay_node.py负责发声，joint_trajectory_file_playback.py 负责按照计划好的路线移动
<br /><br /><br />


<a name="FAQ"></a>
###常见问题
***
**Q1**. face follower在哪里?<br />
**A1**. 它的位置是sysu_baxter/demos/face_tracker,更多具体细节与使用方法参照https://github.com/sysurobotics/sysu_baxter/wiki/face_follower_en.
<a name="Q2"></a>
<br />
###
**Q2**. 语音识别的package该如何获得?<br />
**A2**.安装ROS的pocketsphinx package以进行语音识别需要如下操作:
###
      $ sudo apt-get install gstreamer0.10-pocketsphinx
      $ sudo apt-get install ros-indigo-pocketsphinx
      $ sudo apt-get install ros-indigo-audio-common
      $ sudo apt-get install libasound2
      $ sudo apt-get install gstreamer0.10-gconf
<br />
**Q3**. rbx1_speech在哪?<br />
**A3**. 你可以从github的repository下载，进行如下操作:
###
    $ git clone https://github.com/pirobot/rbx1.git
<br />
**Q4**. sound_play这个package是从哪里来的?<br />
**A4**. 它在Q2的如下操作中就已经安装了:
###
      $ sudo apt-get install ros-indigo-audio-common
      $ sudo apt-get install libasound2
<br />
**Q5**. baxter并不能准确听懂我说的话.
<br />
**A5**. 你需要更新你在 rbx1_speech/config 里的 nav_command,这能够帮助你的baxter听懂更多单词.
<br />
要想这样,首先打开 nav_command.txt，在文件末尾加上你想说的单词。
<br />接着把它上传到http://www.speech.cs.cmu.edu/tools/lmtool-new.html ，可以得到一个压缩文件。
<br />最后把解压出来的文件的名字都改为nav_command并把它们都放到 rbx1_speech/config 里去.
<br />
###
**Q6**. 我能够在哪里学习更多关于语音识别和发声的细节?
<br />
**A6**. *ros_by_example_indigo_volume_1*这本书第九章,这是本好书。
<br />
如果你还有更多问题，请联系772018253@qq.com.
