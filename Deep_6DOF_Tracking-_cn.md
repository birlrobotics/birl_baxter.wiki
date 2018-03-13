<a name="Top"></a>
[\<< 返回主页](http://www.github.com/birlrobotics/birl_baxter/wiki/mainpage_cn)

[English](https://github.com/birlrobotics/birl_baxter/wiki/Deep_6DOF_Tracking-_en)  | 中文

## Contents
1.  [概要](#Summary)
2.  [示例视频](#Video)
3.  [运行](#Quickstart)
4.  [程序结构](#Structure)
5.  [常见问题](#FAQ)
6.  [PPT](#ppt)


<a name="user-content-Summary"></a>
### [<span class="octicon octicon-link"></span>](#summary)概要
***

我们提出了一种实时六自由度跟踪方法，这种方法利用深度学习实现了真实世界图像数据集挑战塞中的最优的性能。我们的方法对比现有的最佳方法在保持实时性能的同时更准确，更稳健，更具有鲁棒性。为了评估其功效，我们在多种条件下用几个具有挑战性的真实物体RGBD视屏去测试了我们的方法。值得注意的是，我们通过一系列不同遮挡程度的视屏来系统地评估对遮挡的鲁棒性，其中对被跟踪的对象遮挡越来越严重。最后，我们的方法纯粹是数据驱动的，不需要任何手工设计的函数：强大的跟踪自动从数据中学习（摘自：http://vision.gel.ulaval.ca/%7Ejflalonde/projects/deepTracking/ index.html）我们的这项工作只是基于这个项目用于实现在机器人上的应用。注意：这个项目需要使用GPU cuda和一些特殊版本的软件，代码由python3编写。到目前为止，这个项目已经在由Ubuntu 14.04驱动的ROS Indigo上测试过了。如有任何问题，请联系我们。

你需要做的就是按照指令([在ubuntu14.4.05上构建Deep_6DOF_Tracking的依赖环境](https://github.com/Myzhencai/deeptracking/wiki/ALL-DETAILS-OF-deeptracking-project.))


<a name="user-content-Video"></a>

### [<span class="octicon octicon-link"></span>](#video)Video

* * *
<a href="http://v.youku.com/v_show/id_XMzQ1OTY4NTcyMA==.html?spm=a2hzp.8244740.0.0"></a>

[![IMAGE ALT TEXT](http://static.youku.com/index/img/header/yklogo_h.png)](http://v.youku.com/v_show/id_XMzQ1OTY4NTcyMA==.html?spm=a2hzp.8244740.0.0 "deeptracking")


<a name="user-content-Quickstart"></a>

### [<span class="octicon octicon-link"></span>](#quickstart)运行

* * *
要了解更多细节或找出解决方法，请参阅下面的[** FAQ **]（＃FAQ）部分。
或者你可以参考([在ubuntu14.4.05上构建Deep_6DOF_Tracking的依赖环境](https://github.com/Myzhencai/deeptracking/wiki/ALL-DETAILS-OF-deeptracking-project.))


<a name="user-content-Structure"></a>

### [<span class="octicon octicon-link"></span>](#structure)程序结构

* * *

# 数据增广：

为了还原更真实的场景，作者对获得的训练数据做了数据增广，具体过程是随机的为训练好的数据提供背景和相应的3维物体的遮挡
由于作者并没有提供相应数据，读者需要自行下载。

1）对于3维遮挡物：
可以从http://graphics.stanford.edu/data/3Dscanrep/ 中随机下载一个作为遮挡即可。

![](https://github.com/Myzhencai/deeptracking/blob/develop/1I6snF.png)


2）对于背景图片：
由于所需的背景图片要与作者提供的图片格式上一致，所以选用作者论文中提及的sun3d database ，
读者可以去官网：http://sun3d.cs.princeton.edu/ 自行下载

![](https://github.com/Myzhencai/deeptracking/blob/develop/vQkaRw.png)

同时你需要用特殊的工具才能从网站下载数据集

![](https://github.com/Myzhencai/deeptracking/blob/develop/btIHXX.png)

![](https://github.com/Myzhencai/deeptracking/blob/develop/hlngjE.png)


至此，数据增广的所需数据就介绍完成。

# 文件配置
代码仓安装
git clone https://github.com/lvsn/deeptracking.git (或者你也可以clone作者的github：https://github.com/Myzhencai/deeptracking.git) 不赘述
在所有的环境都装好后
sudo python3 setup.py install 



代码运行模式

由于作者在创建项目时候导入参数主要借由json文件所以代码运行时候一般都是python  xxxx.py -c xxxx.json

1)json文件的设置

首先查找相关文件位置结合作者提示如上图查找到相应的文件链接位置即可。

![](https://github.com/Myzhencai/deeptracking/blob/develop/k4sAVf.png)

![](https://github.com/Myzhencai/deeptracking/blob/develop/tBdtx8.png)

2)替换plyparser

由于作者并没有提供ply解析文件的代码，所以读者需要将找到相应路径下的plyparser.py 文件，然后替换成：
![](https://github.com/Myzhencai/deeptracking/blob/develop/6dWviT.png)

```jxs:
Transforms contain utility functions to manipulate pointclouds

    date : 2017-20-03


__author__ = "Mathieu Garon"
__version__ = "0.0.1"

from plyfile import PlyData, PlyElement
import os
import numpy as np
from PIL import Image


class PlyParser:
    def __init__(self, path):
        self.path = path
        self.data = PlyData.read(path)

    def get_texture(self):
        for comment in self.data.comments:
            if "TextureFile" in comment:
                tex_path = os.path.join(os.path.dirname(self.path), comment.split(" ")[-1])
                return np.array(Image.open(tex_path)).astype(np.uint8)
        return None

    def get_vertex(self):
        for element in self.data.elements:
            if element.name == "vertex":
                return PlyParser.recarray_to_array(element.data[["x", "y", "z"]], np.float32)
        raise KeyError("No field vertex with x, y, z in ply file.")

    def get_vertex_color(self):
        for element in self.data.elements:
            if element.name == "vertex":
                try:
                    return PlyParser.recarray_to_array(element.data[["red", "green", "blue"]], np.uint8)
                except ValueError:
                    break
        raise KeyError("No field vertex with red, green, blue in ply file.")

    def get_vertex_normals(self):
        for element in self.data.elements:
            if element.name == "vertex":
                try:
                    return PlyParser.recarray_to_array(element.data[["nx", "ny", "nz"]], np.float32)
                except ValueError:
                    break
        raise KeyError("No field vertex with normals nx, ny, nz in ply file.")

    def get_texture_coord(self):
        for element in self.data.elements:
            if element.name == "vertex":
                try:
                    return PlyParser.recarray_to_array(element.data[["texture_u", "texture_v"]], np.float32)
                except ValueError:
                    break
        raise KeyError("No field vertex with texture coord 'texture_u' and 'texture_v' in ply file.")

    def get_faces(self):
        for element in self.data.elements:
            if element.name == "face":
                try:
                    faces_object = element.data["vertex_indices"]
                except ValueError:
                    break
                # take for granted that all faces are of same lenght
                faces = np.ndarray((len(faces_object), len(faces_object[0])), dtype=np.uint32)
                for i, face in enumerate(faces_object):
                    faces[i, :] = face
                return faces
        raise KeyError("No field face with vertex_indices.")

    @staticmethod
    def recarray_to_array(array, type):
        return array.view(type).reshape(array.shape + (-1,))

    @staticmethod
    def save_points(points, path):
        vertex = np.zeros(points.shape[0], dtype=([('x', 'f4'), ('y', 'f4'), ('z', 'f4')]))
        vertex.fill(255)
        vertex['x'] = points[:, 0]
        vertex['y'] = points[:, 1]
        vertex['z'] = points[:, 2]
        el = PlyElement.describe(vertex, 'vertex')
        PlyData([el], text=ascii).write(path)
```

至此所有需要运行项目的操作基本介绍完成。

# 项目概览

执行过程
    根据作者的论文描述和ppt展示，我们需要分别用generate_synthetic_data.py，generate_real_data.py
分别生成下图中的previous frame 和current frame，然后用deeptracking中tools的merge_datasets.py将他们混合后作为训练集，同理可以用一样的过程生成验证集。

![](https://github.com/Myzhencai/deeptracking/blob/develop/BxplsB.png)

generate_synthetic_data.py 运行结果:

![](https://github.com/Myzhencai/deeptracking/blob/develop/qDcJY9.png)

   A如图所示，在dragon模型中会在normal的计算中有溢出，得到的图片结果很不好，与论文相去甚远，按照论文应当是图一中的没有背景的dragon的图。


![](https://github.com/Myzhencai/deeptracking/blob/develop/TROEls.png)
![](https://github.com/Myzhencai/deeptracking/blob/develop/guuvzb.png)

而对于其他模型比如skull的 generate_real_data.py 运行结果:

并没有任何报错，但是可以看出本应该是完整的3d模型好像生成的效果也不太理想。

![](https://github.com/Myzhencai/deeptracking/blob/develop/gGmBtl.png)


train.py运行结果：
仅仅是做个小示范，我的填充的数据非常少量但是机器居然崩了。只是证明确实所搭建的环境是正确的只是硬件条件限制导致了结果并不如人意。由于验证函数需要训练好的模型数据，但是我所训练出来的根本不能作为其输入所以就没有演示：

```jsx:
2018-01-29 20:55:35 __main __ [INFO] train.py:222 Setup Datasets
2018-01-29 20:55:35 __main __ [INFO] train.py:99 Setup Train: / home / gaofei / dragon
2018-01-29 20:55:36 __main __ [INFO] train.py:106 Computed mean: [1.18879998 2.31146669 0.65359998 -304.39163208 3.55537772
    4.312222 3.11995554 -305.23696899]
Computed Std: [0. 0. 0. 0. 2.48835552 2.70862198
 2.3448 1.06384277]
2018-01-29 20:55:36 __main __ [INFO] train.py:107 Setup Valid: / home / gaofei / skull
2018-01-29 20:55:36 __main __ [INFO] train.py:225 Setup Model
2018-01-29 20:55:41 __main __ [DEBUG] train.py:227 Backend: cuda
nn.Sequential {
  [input -> (1) -> (2) -> (3) -> (4) -> (5) ->
  (1): nn.Sequential {
    [- (1) -> (2) -> (3) -> (4) -> (5) -> (6) -> (7) -> 10) -> (12) -> (13) -> (14) -> (15) -> output]
    (1): nn.ParallelTable {
      input
        | `-> (1): nn.Sequential {
        | [input -> (1) -> (2) -> (3) -> (4) -> output]
        | (1): nn.SpatialConvolution (4 -> 24, 5x5)
        | (2): nn.SpatialBatchNormalization (4D) (24)
        | (3): nn.ELU (alpha: 1.000000)
        | (4): nn.SpatialMaxPooling (2x2, 2,2)
        |}
         `-> (2): nn.Sequential {
               [input -> (1) -> (2) -> (3) -> (4) -> output]
               (1): nn.SpatialConvolution (4 -> 24, 5x5)
               (2): nn.SpatialBatchNormalization (4D) (24)
               (3): nn.ELU (alpha: 1.000000)
               (4): nn.SpatialMaxPooling (2x2, 2,2)
             }
         ... -> output
    }
    (2): nn.JoinTable
    (3): nn.SpatialConvolution (48 -> 48, 3x3)
    (4): nn.SpatialBatchNormalization (4D) (48)
    (5): nn.ELU (alpha: 1.000000)
    (6): nn.SpatialMaxPooling (2x2, 2,2)
    (7): nn.SpatialConvolution (48 -> 48, 3x3)
    (8): nn.SpatialBatchNormalization (4D) (48)
    (9): nn.ELU (alpha: 1.000000)
    (10): nn.SpatialMaxPooling (2x2, 2,2)
    (11): nn.SpatialConvolution (48 -> 48, 3x3)
    (12): nn.SpatialBatchNormalization (4D) (48)
    (13): nn.ELU (alpha: 1.000000)
    (14): nn.SpatialMaxPooling (2x2, 2,2)
    (15): nn.View (-1, 2352)
  }
  (2): nn.Dropout (0.5, busy)
  (3): nn.Linear (2352 -> 50)
  (4): nn.ELU (alpha: 1.000000)
  (5): nn.Linear (50 -> 6)
  (6): nn.Tanh
}
2018-01-29 20:55:41 __main __ [SLACK] train.py:236 Train start at 2018/01/29 20:55:41
2018-01-29 20:55:43 __main __ [INFO] train.py:180 [100%]: Train loss: nan
2018-01-29 20:55:43 __main __ [INFO] train.py:182 Time / batch: 0.0005429645379384358h
2018-01-29 20:55:43 __main __ [SLACK] train.py:243 [Epoch 0] Train loss: 0 Val loss: nan
2018-01-29 20:55:43 __main __ [INFO] train.py:180 [100%]: Train loss: nan
2018-01-29 20:55:43 __main __ [INFO] train.py:182 Time / batch: 3.4365852673848473e-05h
2018-01-29 20:55:43 __main __ [SLACK] train.py:243 [Epoch 1] Train loss: 0 Val loss: nan
2018-01-29 20:55:43 __main __ [INFO] train.py:180 [100%]: Train loss: nan
2018-01-29 20:55:43 __main __ [INFO] train.py:182 Time / batch: 2.897653314802382e-05h
2018-01-29 20:55:43 __main __ [SLACK] train.py:243 [Epoch 2] Train loss: 0 Val loss: nan
2018-01-29 20:55:44 __main __ [INFO] train.py:180 [100%]: Train loss: nan
2018-01-29 20:55:44 __main __ [INFO] train.py:182 Time / batch: 3.191981050703261e-05h
2018-01-29 20:55:44 __main __ [SLACK] train.py:243 [Epoch 3] Train loss: 0 Val loss: nan
2018-01-29 20:55:44 __main __ [INFO] train.py:180 [100%]: Train loss: nan
2018-01-29 20:55:44 __main __ [INFO] train.py:182 Time / batch: 3.512461980183919e-05h
2018-01-29 20:55:44 __main __ [SLACK] train.py:243 [Epoch 4] Train loss: nan Val loss: nan
2018-01-29 20:55:44 __main __ [INFO] train.py:180 [100%]: Train loss: nan
2018-01-29 20:55:44 __main __ [INFO] train.py:182 Time / batch: 2.8053919474283855e-05h
2018-01-29 20:55:44 __main __ [SLACK] train.py:243 [Epoch 5] Train loss: nan Val loss: nan
2018-01-29 20:55:44 __main __ [SLACK] train.py:256 Train Terminated at 2018/01/29 20:55:44
2018-01-29 20:55:44 __main __ [SLACK] train.py:257 Total Epoch: 0
Best Validation Loss: 1000
```
![](https://github.com/Myzhencai/deeptracking/blob/develop/RDbiNO.png)

训练结果可以在这里看到也就是需要在上图中导入的内容。
并且可以用tools中的工具将生成的csv文件展示出来：将会展示运行过程中的损失函数的整体图像。

![](https://github.com/Myzhencai/deeptracking/blob/develop/HEts3g.png)

如图可见occlution也可以作为验证部分，因为它也是视频文件，所以契合了作者所说的能对遮挡的物体进行实时的6个自由量的精确跟踪，就像一对透视眼。但是我的显卡生成的全是图示的一些锯齿状的东西，本应该生成和下图一样的东西。关于为什么会出现这样的问题，我的见解是显卡的运算能力造成的，作者的意见是代码问题，目前他在进行第二阶段的升级，也在处理我的问题： https://github.com/lvsn/deeptracking/issues/9
（目前问题已经解决你可以去这个链接查看具体的过程或者从下方的问题中找到答案）

![](https://github.com/Myzhencai/deeptracking/blob/develop/8ti6Ad.png)

Please refer to my questions on the code in the project on the issue of the code, you can see the specific process of each step, mainly the graphics calculated a lot of non and beneficial phenomenon.

至此所有的代码流程介绍完毕，主要是环境太难搭建。目前正在想办法搭建docker镜像这样免去搭建环境的苦恼，感谢这个项目让我对实现一个具体的项目的流程有了概念，再者因为结果不理想的原因，对代码进行了深入的剖析能对cnn，数据处理，ply，opengl等大型的软件和架构有一个入门的认知，增强了对代码的理解能力（目前问题已经解决，主要是作者回家后的电脑没有gpu，暂时不能展示结果）

整个项目由于作者提供的指导几乎是零，所以需要一步步摸索，耗费大量的时间，走了不少弯路，作此篇，简汝神，希望对后续的开发和对神经网络感兴趣的同学能起到微薄之力。

<a name="user-content-FAQ"></a>

### [<span class="octicon octicon-link"></span>](#faq)常见问题

* * *
**问题一**. 为什么我的ply文件不能被plyparser.py解析出来，并不像是论文中看到的那样子而是像作者展示的运行过程中的样子？


**解答一**.根据我们的测试，你不能只是pip安装numpy因为这会使python-aruco失败，并且有一个巨大的变化在numpy中（我不记得确切的版本），所以你需要安装numpy通过sudo apt-get install python3-numpy这种方式.这种只会在ubuntu 14.4.05上安装1.8.2版本。这样应该没问题了。

**问题二**.为什么我不能使用aruco.BoardConfiguration,aruco.BoardDetector？

**解答二**.该项目使用python-aruco1.3.0，所以你不能只用pip安装它。你需要手动安装它，而这么做很容易犯错，因为它需要安装opencv，aruco1.3.0，swig等。我们强烈建议您按照我们共享的链接安装一切（[在ubuntu14.4.05上构建Deep_6DOF_Tracking的依赖环境]（https://github.com/Myzhencai/deeptracking/wiki/ALL-DETAILS-OF-deeptracking-project。））



由于运行项目的环境搭建比较复杂，可能还有很多问题不能涉及，这里不能罗列所有问题如有疑问请提交issue我们会做出解答。

<a name="user-content-PPT"></a>
### [<span class="octicon octicon-link"></span>](#ppt)PPT
***

请联系作者

本人原创，谢绝转载，如有需要，请联系作者：Myzhencai@hotmail.com