[EN](https://github.com/birlrobotics/birl_baxter/wiki/DOPE(Deep-Object-Pose-Estimate))|CN

## 内容列表
- [概要](#概要)  
- [前提必备](#前提必备)
- [快速开始](#快速开始)
- [文章综述](#文章综述)
- [框架](#框架)
- [视频](#视频)
- [常见问题](#常见问题)

## 概要
DOPE(Deep Object Pose Estimation)system由英伟达实验室研发。您可以使用官方的DOPE ROS程序包通过RGB相机来对已知物体进行检测以及对六自由度的位姿进行评估。其中的神经网络已经训练了一些YCB常见物体。更多细节请参考[original GitHub repo](https://github.com/NVlabs/Deep_Object_Pose).			

然而，基于官方的DOPE ROS程序包。我们根据论文修复了相关的代码。此外，创建了launch文件`dope_image_demo.launch`、`dope_camera_demo.launch`来快速运行demo，创建了`image_read.py`脚本读取特定文件夹了的图片并在发布到相应话题上，还有`feature_map_visualization.py`脚本来以图片形式可视化神经网络的的输出。 而且，在一些主要代码中添加了很多有用的链接供参考，使读者更容易理解部分代码。
     
![DOPE DETECTION](https://raw.githubusercontent.com/NVlabs/Deep_Object_Pose/master/dope_objects.png)    
欢迎提问!

## 前提必备
1. 安装有ROS Kinetic的Ubuntu 16.04系统(已测试,可能在其他系统也能运行DOPE);      
2. 有NVIDIA GPU(已测试);    
3. CUDA 8.0(已测试);  
4. CUDNN 6.0(已测试);    

  *安装CUDA && CUDNN,您可以参考[here](https://blog.csdn.net/Hansry/article/details/81008210).(该博客是使用中文编写，如果您有任何问题，请与我们联系)*
## 快速开始  
 > 注意: 下面工作空间的名字(*catkin_ws*)应该改成您的ROS工作空间.    

### 1、下载代码    
   ```
    $ cd ~/catkin_ws/src      
    $ git clone https://github.com/birlrobotics/Deep_Object_Pose.git
    $ git checkout dev   
   ```     
### 2、安装相应依赖包
   ```
	$ cd ~/catkin_ws/src/dope     
    $ pip install -r requirements.txt
   ```
### 3、编译代码
   ```
	$ cd ~/catkin_ws   
	$ catkin_make
   ```
### 4、运行代码 
1. 如果需要，编辑配置文件，该文件在`~/catkin_ws/src/dope/config/config_pose.yaml`
    * `topic_camera`: 接收的RGB相机话题
    * `topic_publishing`: 用于发布的话题名字
    * `weights`: 装有物体名字以及它们对应的权重文件的字典, **注释掉不想被检测/评估的物体**
    * `dimension`: 装有物体大小的字典(关键字需要与`weights`里面的物体名字匹配)
    * `draw_colors`: 装有物体的相应颜色(关键字需要与`weights`里面的物体名字匹配)
    * `camera_settings`: 装有相机内参的字典，根据自己的相机进行编辑
    * `thresh_points`: 用于物体检测的置信度阈值，如果您看到很多失败检测请增大这值，如果没物体没检测到请减少这值  

2. 下载训练好的模型参数
	> **下载[the weights](https://drive.google.com/open?id=1DfoA3m_Bm0fW8tOWXGVxi4ETlLEAgmcg)**，并且将它们保存到`weights`文件夹。  

2. 运行launch文件
	> 使用相机进行实时检测:     

	```
	$ roslaunch dope dope_camera_demo.launch
	```
	> 使用离线文件（图片）进行测试:

	```
	$ roslaunch dope dope_image_demo.launch
	```
3. 使用RViz可视化
	> `Add > Image`，通过切换相应话题来显示原始RGB图像或有长方体检测框的处理图像;

4. 已发布的Ros话题 
	> `$ rostopic list`

     ```
     /dope/webcam_rgb_raw       # 相机发布的RGB图像   
     /dope/dimension_[obj_name] # 物体的大小      
     /dope/pose_[obj_name]      # 物体每个时间的位姿   
     /dope/rgb_points           # 有长方体标识的RGB图像
     ```
     *注意:* `[obj_name]`在{cracker, gelatin, meat, mustard, soup, sugar}

5. 训练模型
	> 请参考`python train.py --help`来获得关于训练代码的具体细节.    

	```
	$ python train.py --data path/to/dataset --object soup --outf soup --gpuids 0 1 2 3 4 5 6 7 
	```
	> 这会创建一个名为`train_soup`的文件夹来放置保存好的模型参数。这将使用pytorch的数据并行来使用8个GPU。

## 文章综述   

  > 接下来是这文章的一个简要综述      
  >> 1. 将捕捉好的图片放进一个深度神经网络来提取特征。    
  >> 2. 神经网络的输出是两个分别名为`beilef map`和`affinity map`的目标文件。     
  >> 3. 为了从`belied maps`中提取出单个物体还有重建物体的位姿，本工作使用了贪婪算法以及PnP算法来处理那两个目标图。          
   >> ![Literature Overview](https://i.imgur.com/rJMEkOn.gif)
	 
## 框架
> 下面是这个仓库的框架：    
![](https://i.imgur.com/XPOUJGH.png)   
     
> 下面是使用的神经网络架构:   
> ![Neural Network](https://i.imgur.com/vaPRxSG.gif)
## 视频
[![](https://i.imgur.com/sHjC2E4.png)](http://v.youku.com/v_show/id_XNDAzMzc0MjA5Ng==.html?spm=a2hzp.8244740.0.0)  
> 您可以点击[这里](https://www.youtube.com/watch?v=yVGViBqWtBI&feature=youtu.be)观看官方的视频。

## 常见问题
对于很多常见的问题, 请查看[这里](https://github.com/NVlabs/Deep_Object_Pose/issues).