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

这是一个让baxter同时识别和跟踪许多人的演示，包括人脸的关键点定位跟踪、人体关键点的定位跟踪以及人体各个关节的定位跟踪，如果设备完善，最多可以跟踪500人。

到目前为止，这个节点已经在ubuntu14.04系统下的ROS Indigo中测试。如果您对代码有任何问题，请与我们联系。

首先你需要建立OpenPose在系统上([建立OpenPose教程](https://github.com/huangjiancong1/openpose/blob/master/doc/installation.md))

##### [<span class="octicon octicon-link"></span>](#files-location)文件位置:




<a name="user-content-Video"></a>

### [<span class="octicon octicon-link"></span>](#video)示例视频

* * *
<a href="http://v.youku.com/v_show/id_XMzM0MTUwNzM0OA==.html?spm=a2h0k.8191407.0.0&from=s1.8-1-1.2"></a>

[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](http://v.youku.com/v_show/id_XMzM0MTUwNzM0OA==.html?spm=a2h0k.8191407.0.0&from=s1.8-1-1.2 "CMU openpose")

<a name="user-content-Quickstart"></a>

### [<span class="octicon octicon-link"></span>](#quickstart)运行

* * *

在运行这个包之前，你需要安装以下依赖项
-   CUDA 8.0
-   cuDNN 5.1
-   OpenCV 3.1
----------
以下是安装依赖项的命令行。
```
# 下载 Openpose
git clone https://github.com/CMU-Perceptual-Computing-Lab/openpose

# 更新内核
sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade && sudo apt-get autoremove

# 建立caffe运行的环境
sudo apt-get install libatlas-base-dev
sudo apt-get install libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libboost-all-dev libhdf5-serial-dev
sudo apt-get install libgflags-dev libgoogle-glog-dev liblmdb-dev protobuf-compiler
sudo apt-get install python-dev python-numpy python-scipy python-matplotlib

# 建立caffe运行的环境
sudo apt-get install libatlas-base-dev
sudo apt-get install libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libboost-all-dev libhdf5-serial-dev
sudo apt-get install libgflags-dev libgoogle-glog-dev liblmdb-dev protobuf-compiler
sudo apt-get install python-dev python-numpy python-scipy python-matplotlib

# 安装CUDA 8.0
bash ./openpose/ubuntu/install_cuda.sh

# 安装cuDNN 5.1
bash ./openpose/ubuntu/install_cudnn.sh

#安装机器学习代码的依赖项
cd ../../
sh install_dependencies.sh

# 安装caffe 和 Openpose
bash ./ubuntu/install_caffe_and_openpose_if_cuda8.sh

# 运行代码
 - 处理视频
./build/examples/openpose/openpose.bin --video examples/media/video.avi --face --hand

 - 处理图片
./build/examples/openpose/openpose.bin --image_dir examples/media/ --face --hand

 - 在 Webcam 上
./build/examples/openpose/openpose.bin --face --hand
```


我们可以从常见问题里详细了解各种问题 [**常见问题**](#FAQ)

<a name="user-content-Structure"></a>

### [<span class="octicon octicon-link"></span>](#structure)程序结构

* * *
建立中...



<a name="user-content-FAQ"></a>

### [<span class="octicon octicon-link"></span>](#faq)常见问题

* * *


**问题一**. 除了NVIDIA显卡之外，还有别的显卡可用于Openpose吗？
**解答一**. 不可以，openpose的模型是通过caffe训练出来的，必须要用Nvidia显卡。

**问题二**. 编译时出现类似错误：`Check failed: error == cudaSuccess (2 vs. 0)  out of memory`
**解答二**. 那是因为cuDNN没有安装好，导致caffe运行时占用了很大的GPU空间，cuDNN 能把它减小到1.5GB。当然你可以不安转cuDNN，不过你需要大于12GB的GPU

**问题三**. 编译时出现错误：`/sbin/ldconfig.real: /usr/lib/nvidia-375/libEGL.so.1 not a symbol link
/sbin/ldconfig.real: /usr/lib32/nvidia-375/libEGL.so.1 not a symbol link`

**解答三**. 在终端输入
    
    sudo mv /usr/lib/nvidia-375/libEGL.so.1 /usr/lib/nvidia-375/libEGL.so.1.org
    
    sudo mv /usr/lib32/nvidia-375/libEGL.so.1 /usr/lib32/nvidia-375/libEGL.so.1.
    
    sudo ln -s /usr/lib/nvidia-375/libEGL.so.375.39 /usr/lib/nvidia-375/libEGL.so.1
    
    sudo ln -s /usr/lib32/nvidia-375/libEGL.so.375.39 /usr/lib32/nvidia-375/libEGL.so.1


**问题四**. Openpose运行得很慢

**解答四**.
检查(OpenPose基准)(https://docs.google.com/spreadsheets/d/1-DynFGvoScvfWDA1P4jDInCkbD4lg0IKOYbXgEq0sK0/edit#gid=0)
发现的近似速度你的图形卡。

一些速度技巧:
1、使用cuDNN 5.1 (cuDNN 6，慢10%)。
2、减少`--net_resolution`(例如:320x176)(较低的精度)。
3、对于face，减少`--face_net_resolution`。分辨率为320x320的分辨率通常很不错。
4、使用`MPI_4_layers`模型(较低的精度和较低的部件数量)。
5、通过CPU渲染更改GPU呈现，得到大约+0.5 FPS (`--render_pose 1`)。