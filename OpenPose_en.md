<a name="Top"></a>
[\<< 返回主页](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_cn)

EN | [中文](https://github.com/birlrobotics/birl_baxter/wiki/OpenPose_cn)

## Contents
1.  [Summary](#Summary)
2.  [Video](#Video)
3.  [Quickstart](#Quickstart)
4.  [Structure](#Structure)
5.  [FAQ](#FAQ)



<a name="user-content-Summary"></a>
### [<span class="octicon octicon-link"></span>](#summary)Summary
***

This is a demo that makes baxter to simultaneously identify and track many people, including the positioning of the key points of the human face, the positioning of the key points of the human body and the positioning of the various joints of the human body.If the hardware is perfect, you can track up to 500 people.

So far this node has been tested on ROS Indigo powered by Ubuntu 14.04 only. If you got any problem with the code, please contact us.

All you need first is to build OpenPose ([Intalltion OpenPose in Ubuntu](https://github.com/huangjiancong1/openpose/blob/master/doc/installation.md))

##### [<span class="octicon octicon-link"></span>](#files-location)Files Location:




<a name="user-content-Video"></a>

### [<span class="octicon octicon-link"></span>](#video)Video

* * *
<a href="http://v.youku.com/v_show/id_XMzM0MTUwNzM0OA==.html?spm=a2h0k.8191407.0.0&from=s1.8-1-1.2"></a>

[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](http://v.youku.com/v_show/id_XMzM0MTUwNzM0OA==.html?spm=a2h0k.8191407.0.0&from=s1.8-1-1.2 "CMU openpose")

<a name="user-content-Quickstart"></a>

### [<span class="octicon octicon-link"></span>](#quickstart)Quickstart

* * *

Before you run this package, you need to install the following dependencies
-   CUDA 8.0
-   cuDNN 5.1
-   OpenCV 3.1
----------
The following is the command line for installing dependencies.
```
# Clone Openpose package
git clone https://github.com/CMU-Perceptual-Computing-Lab/openpose

# Update the system kernel
sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade && sudo apt-get autoremove

# Build up the dependence environment of caffe
sudo apt-get install libatlas-base-dev
sudo apt-get install libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libboost-all-dev libhdf5-serial-dev
sudo apt-get install libgflags-dev libgoogle-glog-dev liblmdb-dev protobuf-compiler
sudo apt-get install python-dev python-numpy python-scipy python-matplotlib

# Install CUDA 8.0
bash ./openpose/ubuntu/install_cuda.sh

# Install cuDNN 5.1
bash ./openpose/ubuntu/install_cudnn.sh

# Install caffe and Openpose
bash ./ubuntu/install_caffe_and_openpose_if_cuda8.sh

# Running Openpose
 - Video
./build/examples/openpose/openpose.bin --video examples/media/video.avi --face --hand

 - IMAGE
./build/examples/openpose/openpose.bin --image_dir examples/media/ --face --hand

 - On Webcam 
./build/examples/openpose/openpose.bin --face --hand
```

To read more detail or find the solutions to some problems, please refer to [**FAQ**](#FAQ) part below.

<a name="user-content-Structure"></a>

### [<span class="octicon octicon-link"></span>](#structure)Structure

* * *
waiting...



<a name="user-content-FAQ"></a>

### [<span class="octicon octicon-link"></span>](#faq)FAQ

* * *


**Q1**. Besides the NVIDIA graphics card, are there other graphics CARDS available for Openpose?

**A1**. No, the model of openpose is trained by caffe, and Nvidia graphics card must be used.


**Q2**. I get an error similar to: `Check failed: error == cudaSuccess (2 vs. 0)  out of memory`.

**A2**. Most probably cuDNN is not installed/enabled, the default Caffe model uses >12 GB of GPU memory, cuDNN reduces it to ~1.5 GB.



**Q3**. I get an error similar to: `/sbin/ldconfig.real: /usr/lib/nvidia-375/libEGL.so.1 not a symbol link
/sbin/ldconfig.real: /usr/lib32/nvidia-375/libEGL.so.1 not a symbol link`.


**A3**. 

    sudo mv /usr/lib/nvidia-375/libEGL.so.1 /usr/lib/nvidia-375/libEGL.so.1.org
    
    sudo mv /usr/lib32/nvidia-375/libEGL.so.1 /usr/lib32/nvidia-375/libEGL.so.1.
    
    sudo ln -s /usr/lib/nvidia-375/libEGL.so.375.39 /usr/lib/nvidia-375/libEGL.so.1
    
    sudo ln -s /usr/lib32/nvidia-375/libEGL.so.375.39 /usr/lib32/nvidia-375/libEGL.so.1


**Q4**.  OpenPose is quite slow, is it normal? How can I speed it up?

**A4**.  Check the [OpenPose Benchmark](https://docs.google.com/spreadsheets/d/1-DynFGvoScvfWDA1P4jDInCkbD4lg0IKOYbXgEq0sK0/edit#gid=0) to discover the approximate speed of your graphics card. Some speed tips:

    1. Use cuDNN 5.1 (cuDNN 6 is ~10% slower).
    2. Reduce the `--net_resolution` (e.g. to 320x176) (lower accuracy).
    3. For face, reduce the `--face_net_resolution`. The resolution 320x320 usually works pretty decently.
    4. Use the `MPI_4_layers` model (lower accuracy and lower number of parts).
    5. Change GPU rendering by CPU rendering to get approximately +0.5 FPS (`--render_pose 1`).