<a name="Top"></a>
[\<< 返回主页](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_cn)

[EN](https://github.com/birlrobotics/birl_baxter/wiki/OpenPose_en)  | 中文

## Contents
1.  [概要](#Summary)
2.  [示例视频](#Video)
3.  [运行](#Quickstart)
4.  [程序框架](#Structure)
5.  [常见问题](#FAQ)


<a name="user-content-Summary"></a>
### [<span class="octicon octicon-link"></span>](#summary)概要
***

我们提出了一种实时六自由度跟踪方法，这种方法利用深度学习实现了真实世界图像数据集挑战塞中的最优的性能。我们的方法对比现有的最佳方法在保持实时性能的同时更准确，更稳健，更具有鲁棒性。为了评估其功效，我们在多种条件下用几个具有挑战性的真实物体RGBD视屏去测试了我们的方法。值得注意的是，我们通过一系列不同遮挡程度的视屏来系统地评估对遮挡的鲁棒性，其中对被跟踪的对象遮挡越来越严重。最后，我们的方法纯粹是数据驱动的，不需要任何手工设计的函数：强大的跟踪自动从数据中学习（摘自：http://vision.gel.ulaval.ca/%7Ejflalonde/projects/deepTracking/ index.html）我们的这项工作只是基于这个项目用于实现在机器人上的应用。注意：这个项目需要使用GPU cuda和一些特殊版本的软件，代码由python3编写。到目前为止，这个项目已经在由Ubuntu 14.04驱动的ROS Indigo上测试过了。如有任何问题，请联系我们。

你需要做的就是按照指令：([在ubuntu14.4.05上构建Deep_6DOF_Tracking的依赖环境](https://github.com/Myzhencai/deeptracking/wiki/ALL-DETAILS-OF-deeptracking-project.))


<a name="user-content-Video"></a>

### [<span class="octicon octicon-link"></span>](#video)示例视频

* * *

comming soon....

<a name="user-content-Quickstart"></a>

### [<span class="octicon octicon-link"></span>](#quickstart)运行

* * *
要了解更多细节或找出解决方法，请参阅下面的[** FAQ **]（＃FAQ）部分。
或者你可以参考：（[在ubuntu14.4.05上构建Deep_6DOF_Tracking的依赖环境]（https://github.com/Myzhencai/deeptracking/wiki/ALL-DETAILS-OF-deeptracking-project。））