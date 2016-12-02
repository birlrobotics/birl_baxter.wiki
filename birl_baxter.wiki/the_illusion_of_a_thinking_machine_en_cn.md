<a name="Top"></a>
[\<< back to Mainpage](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_cn)

[EN](http://www.github.com/birlrobotics/birl_baxter/wiki/the_illusion_of_a_thinking_machine_en) | 中文

#示例 7 - 会思考的机器人
***
***


>#####导航栏
1. <a href="#Summary">概要</a>
2. <a href="#Quickstart">运行</a>
3. <a href="#Overview">综述</a>
4. <a href="#Structure">程序框架</a>
5. <a href="#Video">示例视频</a>
6. <a href="#FAQ">常见问题</a>

<br /><br /><br />


<a name="Summary"></a>
###概要
***
*the_illusion_of_a_thinking_machine*  是一个让baxter机器人表演一段动作和在屏幕上呈现动画的程序包（package），让baxter看起来像是具备了思考的能力，这段动作是事先设计好的，所以你可以借此设计一些和baxter互动的节目，比如和baxter说话，并给它配音。

#####文件位置:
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

#####订阅(Subscriptions)：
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

#####发布(Publications)：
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
 1. 用网线连接baxter和你的电脑

 2. 将示例文件夹 *the_illusion_of_a_thinking_machine* 放到你的baxter工作目录 $YOUR_BAXTER_WORKSPACE/src the (把 “$YOUR_BAXTER_WORKSPACE” 换成你baxter工作目录)

 3. 找到src目录下面的4个文件，改变里面的图片路径：<br />
    `face_stage0.py` <br />
    `face_stage1.py` <br />
    `face_stage2.py` <br />
    `face_stage3.py` <br />
    比如，打开`face_stage0.py`，把所有的 “$YOUR_BAXTER_WORKSPACE” 替换成你的baxter工作目录，最后，图片的路径应该看起来像这样 "/home/#your_name#/ros/baxter_ws/BaxterFace/...".<br />
    对四个文件进行同样的操作。

 4. 恢复baxter到初始位置：

    `$ rosrun my_baxter face_stage0.py  # make the face go origin`

    `$ rosrun baxter_examples joint_position_file_playback.py –f $YOUR_BAXTER_WORKSPACE/src/my_baxter/arm_stage0  # make two arms go origin`

 5. 做一些准备工作：

    `$ roslaunch my_baxter preload_head_face.launch`

    `$ rosrun my_baxter manager.py`

    `$ rosrun my_baxter arm_stage1.py`

    `$ rosrun my_baxter arm_stage2.py`

    `$ rosrun my_baxter arm_stage3.py`
<br />
 6. 手动让baxter一个接一个地表演3阶段：<br />
        在运行 `arm_stage1.py` 的终端窗口中，按下回车键执行第一阶段。<br />
        第一阶段结束后，在 `arm_stage2.py` 的终端窗口中按回车执行第二阶段。<br />
        第二阶段结束后，在 `arm_stage3.py` 的终端窗口中按回车执行第三阶段。
<br /><br /><br />


<a name="Overview"></a>
###综述
***
为使面部、头部和手臂协同运动，用 `manager.py` 节点发布消息通知 `arm_stageX.py` 节点运动，然后 `arm_stageX.py` 节点再发布消息通知脸部和头部节点运动。每个阶段的动作都已经由作者设计完成，使用者只需在每个阶段的开始阶段在相应的终端窗口按下回车键即可（一共3个窗口，`arm_stage1.py` `arm_stage2.py` `arm_stage3.py`）
<br /><br /><br />


<a name="Structure"></a>
###程序框架
***
运行launch文件 `preload_head_face.launch` 时，3个阶段的一共有6个节点开始运行：

        face_stage1.py

        face_stage2.py

        face_stage3.py

        head_stage1.py

        head_stage2.py

        head_stage3.py
这些节点开始什么也不做，知道你运行了相应的手臂节点：

        arm_stage1.py

        arm_stage2.py

        arm_stage3.py
比如，运行阶段一时，`arm_stage1.py` 节点开始运行，并且发布消息通知 `face_stage1.py` 和 `head_stage1.py` 开始运行。
<br /><br /><br />


<a name="Video"></a>
###示例视频
***
<a href="https://www.youtube.com/watch?v=NruZKsfqnqk"><img src="http://img.youtube.com/vi/NruZKsfqnqk/0.jpg"/></a>
[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](youku: http://v.youku.com/v_show/id_XMTI4MjcxNzE4NA==.html "Baxter Illusion of a Thinking Machine")

下载现场表演的[机器人配音](https://github.com/sysurobotics/sysu_baxter/tree/master/demos/the_illusion_of_a_thinking_machine/BaxterVoice)

下载现场表演的[台词](https://github.com/sysurobotics/sysu_baxter/blob/master/demos/the_illusion_of_a_thinking_machine/BaxterLines/lines%20of%20baxter%20show.pdf)
<br /><br /><br />


<a name="FAQ"></a>
###常见问题
***
运行该示例时，如有疑问请联系 526552330@qq.com 或 2730955198@qq.com