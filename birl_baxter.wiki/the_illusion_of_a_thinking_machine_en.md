<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_en)

EN | [中文](http://www.github.com/birlrobotics/birl_baxter/wiki/the_illusion_of_a_thinking_machine_en_cn)

#Demo 7 - The Illusion of A Thinking Machine
***
***


>#####Navigation
1. <a href="#Summary">Summary</a>
2. <a href="#Quickstart">Quickstart</a>
3. <a href="#Overview">Overview</a>
4. <a href="#Structure">Structure</a>
5. <a href="#Video">Video</a>
6. <a href="#FAQ">FAQ</a>

<br /><br /><br />


<a name="Summary"></a>
###Summary
***
*the_illusion_of_a_thinking_machine*  is a package that makes the baxter perform a sequences of actions with funny face images on the screen, which seems like baxter is live. It would be more interesting if you can pretend to talk and interact with baxter when baxter performs the specific actions.

#####Files Location:
- ./demos/the_illusion_of_a_thinking_machine/src/stage0/face_stage0.py
- ./demos/the_illusion_of_a_thinking_machine/src/stage0/arm_stage0
- ./demos/the_illusion_of_a_thinking_machine/src/stage1/face_stage1.py
- ./demos/the_illusion_of_a_thinking_machine/src/stage1/head_stage1.py
- ./demos/the_illusion_of_a_thinking_machine/src/stage1/arm_stage1.py
- ./demos/the_illusion_of_a_thinking_machine/src/stage2/face_stage2.py
- ./demos/the_illusion_of_a_thinking_machine/src/stage2/head_stage2.py
- ./demos/the_illusion_of_a_thinking_machine/src/stage2/arm_stage2.py
- ./demos/the_illusion_of_a_thinking_machine/src/stage3/face_stage3.py
- ./demos/the_illusion_of_a_thinking_machine/src/stage3/head_stage3.py
- ./demos/the_illusion_of_a_thinking_machine/src/stage3/arm_stage3.py
- ./demos/the_illusion_of_a_thinking_machine/src/manager/manager.py
- ./demos/the_illusion_of_a_thinking_machine/launch/preload_head_face.launch

#####Subscriptions:
######Stage 1
node: `arm_stage1.py`
- /action_s1_manager

node: `face_stage1.py`
- /stage1_start

node: `head_stage1.py`
- /stage1_start

######Stage 2
node: `arm_stage2.py`
- /action_s2_manager

node: `face_stage2.py`
- /stage2_start

node: `head_stage2.py`
- /stage2_start

######Stage 3
node: `arm_stage3.py`
- /action_s3_manager

node: `face_stage3.py`
- /stage3_start

node: `head_stage3.py`
- /stage2_start

#####Publications:
node: `manager.py`
- /face_s0_manager
- /face_s1_manager
- /action_s1_manager
- /action_s2_manager
- /action_s3_manager

node: `face_stage0.py` `face_stage1.py` `face_stage2.py` `face_stage3.py`
- /robot/xdisplay

node: `arm_stage1.py`
- /stage1_start

node: `arm_stage2.py`
- /stage2_start

node: `arm_stage3.py`
- /stage3_start
<br /><br /><br />


<a name="Quickstart"></a>
###Quickstart
***
 1. Connect your computer to the baxter

 2. Put this demo folder *the_illusion_of_a_thinking_machine* in $YOUR_BAXTER_WORKSPACE/src the ( $YOUR_BAXTER_WORKSPACE means the path of your baxter_workspace)

 3. Change the path of face_images in four files:<br />
    `face_stage0.py` <br />
    `face_stage1.py` <br />
    `face_stage2.py` <br />
    `face_stage3.py` <br />
    For example, open the `face_stage0.py`, find and replace all $YOUR_BAXTER_WORKSPACE with the path of your baxter_workspace, the path may looks like "/home/#your_name#/ros/baxter_ws/BaxterFace/...".<br />
    Do this for all four files.<br />
<br />
 4. To make the baxter go to original position:

    `$ rosrun my_baxter face_stage0.py  # make the face go origin`

    `$ rosrun baxter_examples joint_position_file_playback.py –f $YOUR_BAXTER_WORKSPACE/src/my_baxter/arm_stage0  # make two arms go origin`
<br />
 5. To make baxter ready to move:

    `$ roslaunch my_baxter preload_head_face.launch`

    `$ rosrun my_baxter manager.py`

    `$ rosrun my_baxter arm_stage1.py`

    `$ rosrun my_baxter arm_stage2.py`

    `$ rosrun my_baxter arm_stage3.py`
<br />
 6. To make baxter perform each stage one by one manually:<br />
        In `arm_stage1.py` terminal window, press enter to run stage1.<br />
        When stage1 end, in `arm_stage2.py` terminal window, press enter to run stage2.<br />
        When stage2 end, in `arm_stage3.py` terminal window, press enter to run stage3.
<br /><br /><br />


<a name="Overview"></a>
###Overview
***
In order to make face, head and arm work logically and synchronously, the node `manager.py` publishes one message to one topic to make each `arm_stageX.py` node start up, then `arm_stageX.py` publishes two messages to two topics to make head and face run immediatelly. In every stage, actions of baxter are designed to make baxter seems like lively. The `manager.py` node let user press enter to activate every stage in right time.
<br /><br /><br />


<a name="Structure"></a>
###Structure
***
When launch `preload_head_face.launch`, 6 nodes of 3 stages starts up:

        face_stage1.py

        face_stage2.py

        face_stage3.py

        head_stage1.py

        head_stage2.py

        head_stage3.py
There nodes did nothing until you press enter in the corresponding 3 nodes:

        arm_stage1.py

        arm_stage2.py

        arm_stage3.py
For example, when press enter to run stage1, `arm_stage1.py` starts up and publishes messages to make `face_stage1.py` and `head_stage1.py` start.
<br /><br /><br />


<a name="Video"></a>
###Video
***
<a href="https://www.youtube.com/watch?v=NruZKsfqnqk"><img src="http://img.youtube.com/vi/NruZKsfqnqk/0.jpg"/></a>
[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](youku: http://v.youku.com/v_show/id_XMTI4MjcxNzE4NA==.html "Baxter Illusion of a Thinking Machine")

Get the [BaxterVoice](https://github.com/sysurobotics/sysu_baxter/tree/master/demos/the_illusion_of_a_thinking_machine/BaxterVoice)

Get the [lines](https://github.com/sysurobotics/sysu_baxter/blob/master/demos/the_illusion_of_a_thinking_machine/BaxterLines/lines%20of%20baxter%20show.pdf)
<br /><br /><br />


<a name="FAQ"></a>
###FAQ
***
For common issues specific to play this demo, contact 526552330@qq.com or 2730955198@qq.com