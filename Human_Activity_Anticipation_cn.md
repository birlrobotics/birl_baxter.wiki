<a name="Top"></a>
[\<< 返回主页](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_cn)

[EN](https://github.com/birlrobotics/birl_baxter/wiki/yolo_for_ros_en)  | 中文

## Contents
1.  [概要](#Summary)
2.  [示例视频](#Video)
3.  [运行](#Quickstart)
4.  [程序框架](#Structure)
5.  [常见问题](#FAQ)



<a name="user-content-Summary"></a>
### [<span class="octicon octicon-link"></span>](#summary)概要
***

这是包提供一个ROS接口去运行YOLO，使YOLO作为一个节点去订阅摄像头的一个话题，同时可以选择使用KInect或是电脑自带的摄像头去实现物体的实时追踪（默认的相机是Kinect）。若使用其他相机，需要在yolo_ros.cpp文档中改变所订阅的话题名称。
此外，这个包含有几个已经训练好的模型，默认使用的是yolo.weights，你也可以使用自己训练的模型，不要忘了在yolo_ros.cpp文档中要匹配物体的标签。

这个包已经在Ubuntu14.04系统下的ROS Indigo中测试成功。


<a name="user-content-Video"></a>

### [<span class="octicon octicon-link"></span>](#video)示例视频

* * *
<a href="http://v.youku.com/v_show/id_XMzM4MzA5ODAyNA==.html?spm=a2hzp.8244740.0.0"></a>

[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](http://v.youku.com/v_show/id_XMzM4MzA5ODAyNA==.html?spm=a2hzp.8244740.0.0 "CMU openpose")

<a name="user-content-Quickstart"></a>

### [<span class="octicon octicon-link"></span>](#quickstart)运行

* * *

在运行这个包这前需要安装CUDA8.0，安装过程建议根据官网的安装指南，较为复杂但是是最稳妥的安装办法，此外，还要修改文档中工作空间的名字：

首先，把整个包复制到你的工作空间中去。

`cd catkin_ws/src`

`git clone --recursive https://github.com/Jiajie-Ye/darknet_ros.git`

然后，打开yolo_ros.cpp文档，并修改其中工作空间的名称（默认的工作空间名称为：catkin_ws）

`char *cfg = "/home/catkin_ws/src/darknet_ros/cfg/yolo.cfg";`

`char *weights = "/home/catkin_ws/src/darknet_ros/weights/yolo.weights";`

最后，编译这个包.

接下来就可以运行这个包了。

`roslaunch darknet_ros yolo_kinect_ros.launch`

![image](https://github.com/Jiajie-Ye/YOLO_for_ROS/blob/master/1298236437.jpg)

<a name="user-content-Structure"></a>

### [<span class="octicon octicon-link"></span>](#structure)程序结构

* * *
当你运行了上述的启动文件，它会启动两个节点。

第一个节点是相机。

第二个节点是YOLO，这个节点会订阅一个相机的话题，我们通过这个节点来识别图像中的物体。

![image](https://github.com/Jiajie-Ye/YOLO_for_ROS/blob/master/yolo%20node%20and%20topic%20from%202018-01-25%2022:29:17.png)



<a name="user-content-FAQ"></a>

### [<span class="octicon octicon-link"></span>](#faq)常见问题

* * *


**问题一**. 如何使用其他相机

**解答一**. 为了能够使用其他相机，你需要修改对应的订阅话题的名称并且修改启动文件。

例如，我想使用自带的摄像头，仅需要修改对应的话题名称，如下的①②③：

`const std::string CAMERA_TOPIC_NAME = "/camera/rgb/image_raw";//1`

`const std::string CAMERA_WIDTH_PARAM ="/yolo_ros/image_width";//2`

`const std::string CAMERA_HEIGHT_PARAM ="/yolo_ros/image_height";//3`

`//const std::string CAMERA_TOPIC_NAME = "/usb_cam/image_raw";//①`

`//const std::string CAMERA_WIDTH_PARAM = "/usb_cam/image_width";//②`

`//const std::string CAMERA_HEIGHT_PARAM = "/usb_cam/image_height";//③`

然后修改完启动文件后，启动如下命令:

`roslaunch darknet_ros yolo_webcam_ros.launch`


**问题二**. 如何使用其他训练模型

**解答一**.首先，你需要将weights和cfg文件添加到如下目录中：

`catkin_ws/src/darknet_ros/weights/`

`catkin_ws/src/darknet_ros/cfg/`

然后，打开yolo_ros.cpp文档和修改对应的weights和cfg文档的名称。

`char *cfg = "/home/catkin_ws/src/darknet_ros/cfg/yolo.cfg";`

`char *weights = "/home/catkin_ws/src/darknet_ros/weights/yolo.weights";`

编译完成后运行即可。