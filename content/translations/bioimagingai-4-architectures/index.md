---
title: "显微成像中的 AI：第 4 章：架构与损失函数"
date: 2026-12-01
description: "《AI in Microscopy: A BioImaging Guide》中文译文：第 4 章：架构与损失函数。"
tags: ["人工智能", "显微成像", "生物成像"]
series: ["显微成像中的 AI：生物成像指南"]
series_weight: 4
draft: false
---

> 原文：[AI in Microscopy: A BioImaging Guide — Architectures and Loss Functions](https://bioimagingai.janelia.org/4-architectures.html)；原作者：Carsen Stringer、Marius Pachitariu；原文版本：[d098002d40e8b8924ba52f82d82bea2c6cf7f0f0](https://github.com/aicjanelia/BioImagingAI/tree/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0)；译文日期：2026-12-01。
>
> 中文翻译及本站适配为对原作的修改；原书版权和 BSD 3-Clause 完整许可见[系列欢迎页](../bioimagingai-welcome/#版权与原始许可证)。第三方插图不自动适用原书许可。


**Carsen Stringer, Marius Pachitariu**  
*HHMI 珍妮莉亚研究园区（HHMI Janelia Research Campus）*

生物学家面临的问题，在诸多方面都与传统的计算机视觉（Computer Vision）问题截然不同。举例来说，计算机视觉中的目标检测（Object Detection）通常只需处理单个场景里的少数几个目标——比如在自动驾驶应用中大致确定车辆或行人的位置。而在生物学中，研究者往往需要从单张显微图像中检测成百上千个细胞，并且经常要对细胞边界进行精确的分割（Segmentation）。正因存在这些差异，标准计算机视觉领域的最优算法，放在生物学问题上未必同样适用。在本章中，我们将介绍并剖析几种[神经网络架构](../bioimagingai-glossary/#网络架构network-architecture)（Network Architecture）和[损失函数](../bioimagingai-glossary/#损失函数loss-function)（Loss Function），它们在生物学应用中对识别图像中的目标并勾画其轮廓（即分割）尤为有效。在后续章节里，我们还会把这些概念拓展到分割以外的其他生物学问题中。如果你想更深入地探索计算机视觉相关主题，可以参考[第 4.4 节](#拓展资源)中推荐的多项学习资源。

## 神经网络架构

在计算机视觉领域，研究者针对不同的视觉任务设计了多种神经网络架构。这些架构以图像作为输入，而输入图像往往包含多个通道（Channels）——例如对于[自然图像](../bioimagingai-glossary/#自然图像natural-image)（Natural Image），通常有红、绿、蓝（RGB）三个输入通道。神经网络会对图像进行加工处理，并根据具体任务输出不同的结果。比如在目标识别（Object Recognition）任务中，网络会输出一个单一的概率向量（Probability Vector），用来表示图像中出现各种候选目标（如猫、狗等）的可能性大小。以经典网络 AlexNet&#91;[20](../bioimagingai-references/#ref-20)&#93; 为例（它是首个在目标分类任务上取得卓越性能的神经网络）：该网络接收一张 RGB 图像作为输入，先对图像施加一系列[滤波器](../bioimagingai-glossary/#卷积核kernel)，再对图像进行[下采样](../bioimagingai-glossary/#下采样downsampling)（Downsampling，即缩小图像尺寸），如此反复多个步骤后，最终输出一个目标类别标签。

[图片未转载，可在原书本章查看](https://bioimagingai.janelia.org/4-architectures.html)

**图 4.1：** AlexNet 架构，改编自 &#91;[20](../bioimagingai-references/#ref-20)&#93;。这一早期神经网络首次在大规模数据集上训练，展现出深度学习（Deep Learning）的强大潜力。

然而，在生物学问题中，网络往往不能只输出单个目标类别标签，而必须输出与输入图像尺寸相同的像素级标签（Pixel-level labels）。例如在细胞分类任务中，输出图像的每个像素都需要表示该像素所属的细胞类别（Class）。针对这类任务，一种常用架构便是 [U-Net](../bioimagingai-glossary/#u-net)&#91;[29](../bioimagingai-references/#ref-29)&#93;：它像 AlexNet 一样先进行滤波和下采样，随后再配合[上采样](../bioimagingai-glossary/#上采样upsampling)（Upsampling）继续施加滤波器，最终生成与输入图像像素分辨率完全一致的输出。

[图片未转载，可在原书本章查看](https://bioimagingai.janelia.org/4-architectures.html)

**图 4.2：** U-Net 架构，改编自 &#91;[29](../bioimagingai-references/#ref-29)&#93;，详见[第 4.1.3 节](#u-net)。这一神经网络在生物图像分析领域带来了革命性突破，部分原因正是在于它能够输出与输入等大的图像，并在下采样与上采样路径的对应层之间引入了[跳跃连接](../bioimagingai-glossary/#跳跃连接skip-connection)（Skip Connection）。

### 线性层（即全连接层或稠密层）

早期研究主要聚焦于[感知机](../bioimagingai-glossary/#感知机perceptron)（Perceptron）的计算特性——它被定义为对输入进行线性加权求和后，再经过一个非线性[激活函数](../bioimagingai-glossary/#激活函数activation-function)（Activation Function）&#91;[99](../bioimagingai-references/#ref-99)&#93;。换言之，输入是一个特征向量（Feature vector，$\vec{x}$）：其中的每个特征各自乘以对应的权重（$\vec{w}$），求和之后再送入一个[非线性函数](../bioimagingai-glossary/#非线性nonlinear)。举个生物学的例子，这组特征可以是整张图像中细胞定量指标的汇总——例如有多少个长椭圆形细胞，或者具有特定 RNA 表达的细胞占比——而输出则可以代表图像中细胞的表型，比如癌变或非癌变。

神经网络中的“层”由一群这样的感知机组成，每个感知机都有各自的一组输入权重；把所有感知机的权重向量拼在一起，就构成了一个权重矩阵（Weights matrix）$W$。这些计算中通常还会加上一个[偏置](../bioimagingai-glossary/#偏置向量bias-vector)（Bias）项：每个输出对应一个偏置值，从而组成偏置向量（Bias Vector）$\vec{b}$。这个加法项赋予了网络层额外的灵活性——即便所有输入都为零，它依然能够产生非零输出。上述参数结构可由[式 4.1](#线性层即全连接层或稠密层) 概括，其中 $m$ 为输入数量，$n$ 为输出数量。

$$ 
W = 
\begin{bmatrix}
W_{11} & \cdots & W_{1m}\\
\vdots & \ddots & \vdots \\
W_{n1} & \cdots & W_{nm}
\end{bmatrix}
, \quad
\vec{b} = 
 \begin{bmatrix}
 b_1 \\
 \vdots \\
 b_n
 \end{bmatrix} , \tag{4.1}
$$

[线性层](../bioimagingai-glossary/#线性层linear-layer)（Linear Layer）的输出由[式 4.2](#线性层即全连接层或稠密层) 给出：
$$
\vec{y} = W\vec{x} + \vec{b} = [\sum_{j=1}^m W_{ij} x_{j} + b_{i}]_{i=1}^n. \tag{4.2}
$$

$\vec{x}$ 和 $\vec{y}$ 中的每一个元素也被称为[神经网络单元](../bioimagingai-glossary/#神经网络单元neural-network-unit)（Neural Network Unit）。这些元素会随着该层接收到的具体输入而取不同的数值，这些数值被称为[激活值](../bioimagingai-glossary/#激活值activations)（Activations）。

权重矩阵允许以输入特征的任意组合来生成每一个输出。正因每一个输入特征与每一个输出特征之间都存在权重连接，这类网络层也被称为“全连接”（fully-connected）层；又因为其连接并不稀疏，有时也被称为“稠密”（dense）层。

![图 4.3](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/4-architectures/linear.png)

**图 4.3：** 线性层示意图，展示 5 个输入特征到 3 个输出特征的映射。

激活函数（$f$）是施加在线性层每个输出上的[非线性变换](../bioimagingai-glossary/#非线性nonlinear)，例如 [ReLU](../bioimagingai-glossary/#relu) 非线性激活函数会把输出的最小值截断为零（见[式 4.3](#线性层即全连接层或稠密层)）。引入非线性后，网络就能计算出比简单线性模型复杂得多的输入函数&#91;[100](../bioimagingai-references/#ref-100)&#93;。这在实际应用中至关重要——处理显微图像数据时，我们正是在将像素强度通过复杂的非线性变换，映射到细胞类型等变量上。

$$
y = f(z) = 
\begin{cases}
    z,& \text{if } z\geq 0\\
    0,              & \text{otherwise}
\end{cases} \tag{4.3}
$$

![图 4.4](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/4-architectures/relu.png)

**图 4.4：** ReLU 非线性激活函数。它是神经网络中最常用的激活函数，有时也会带有一点小幅变体。

将多个这样的网络层串联起来，每一层以上一层的输出作为输入，就构成了[多层感知机（Multilayer Perceptron, MLP）](../bioimagingai-glossary/#多层感知机multilayer-perceptron)（见[图 4.5](#线性层即全连接层或稠密层)）。这是深度神经网络最简单的范例，下面我们通过代码来展示它的实现。

![图 4.5](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/4-architectures/mlp.png)

**图 4.5：** 包含两个隐藏层（Hidden layer）的多层感知机（MLP）示意图。

不过对于图像而言，[稠密线性层](../bioimagingai-glossary/#线性层linear-layer)在参数量和计算量上都相当低效。为什么呢？不妨设想一张尺寸并不算大的输入图像：100 × 100 像素，3 个通道，那么输入数值就有 30,000 个。如果该层的输出尺寸与输入相同，同样有 30,000 个输出值。此时，权重矩阵的大小就是 30,000 × 30,000，偏置向量的长度为 30,000——这意味着需要拟合将近 10 亿个参数，即便有大量训练数据（Training Data），也极易导致过拟合（Overfitting）。

> **提示：面向 100 × 100 像素图像的多层感知机**
>
> 下面的代码示例构建了一个多层感知机，包含 30,000 个输入值、一个拥有 30,000 个单元的隐藏层，以及一个仅有单个输出的输出层。代码以 8 张输入图像作为示例运行，并打印输入、输出、权重矩阵（W）和偏置向量（b）的尺寸。
>
> ```python
> import torch
> from torch import nn
> from torch.nn import functional as F
>
> class MLP(nn.Module):
>     """ Network with one hidden layer
>
>     Args:
>         n_inputs (int): number of input units
>         n_hidden (int): number of units in hidden layer
>
>     Attributes:
>         in_layer (nn.Linear): weights and biases of input layer
>         out_layer (nn.Linear): weights and biases of output layer
>
>     """
>
>     def __init__(self, n_inputs, n_hidden):
>         super().__init__()  # needed to invoke the properties of the parent class nn.Module
>         self.in_layer = nn.Linear(n_inputs, n_hidden) # input units --> hidden units
>         self.out_layer = nn.Linear(n_hidden, 1) # hidden units --> output
>
>     def forward(self, X):
>         """ Input images and output label (e.g. 0 for not cell / 1 for cell)
>
>         Args:
>         X (torch.Tensor): input image (flattened), must be of
>             length n_inputs. Can also be a tensor of shape n_images x n_inputs,
>             containing n_images of image vectors
>
>         Returns:
>         torch.Tensor: network outputs for each input provided in X of length n_images.
>
>         """
>         z = self.in_layer(X)  # hidden representation
>         z = F.relu(z)
>         y = self.out_layer(z)
>         return y
>
> # declare network
> net = MLP(n_inputs=30000, n_hidden=30000)
>
> print('shape of W in first layer: ', net.in_layer.weight.data.shape)
> print('shape of b in first layer: ', net.in_layer.bias.data.shape)
>
> # define input images
> n_images = 8
> X = torch.zeros((n_images, 30000))
>
> # evaluate network
> net.eval()
> with torch.no_grad():
>     y = net(X)
>
> print('input shape: ', X.shape)
> print('output shape: ', y.shape)
> ```

### 卷积层

在视觉任务中，人们通常会用[卷积](../bioimagingai-glossary/#卷积convolution)（Convolution）层来替代线性层，作为参数更高效的替代方案&#91;[101](../bioimagingai-references/#ref-101)&#93;。卷积层会在输入图像上滑动一个小型二维[滤波器](../bioimagingai-glossary/#卷积核kernel)，在图像的每个位置上利用滤波器权重计算输入区域的加权和，并同样加上一个偏置项向量。针对二维图像处理，我们使用二维卷积；而一维和三维数据则分别对应一维和三维卷积。下面是一幅二维卷积的示意图：

[图片未转载，可在原书本章查看](https://bioimagingai.janelia.org/4-architectures.html)

**图 4.6：** 卷积操作的趣味示意图，引自 [Towards Data Science](https://towardsdatascience.com/light-on-math-machine-learning-intuitive-guide-to-convolution-neural-networks-e3f054dd5daa)。在实际应用中，卷积核远比简单的模板检测器复杂得多。

> **注：卷积（Convolution）与滤波（Filtering）的区别**
>
> 请注意，神经网络术语中常把“卷积”（convolution）和“滤波”（filtering）混用，而在信号处理和数学文献中，这两者实际上指代不同的运算。

二维卷积滤波器 $W$ 也常被称为[卷积核](../bioimagingai-glossary/#卷积核kernel)（Kernel），滤波器的大小则称为*卷积核尺寸*（*kernel size*）。为了保持输出与输入图像尺寸一致，卷积核尺寸需要取奇数，并且要在图像边缘用零进行[填充](../bioimagingai-glossary/#填充padding)（Padding）。填充的宽度应为卷积核尺寸一半的向下取整——例如卷积核尺寸为 3 时，需要填充 1 圈零，如[图 4.7](#卷积层) 所示。此外，[步长](../bioimagingai-glossary/#步长stride)（Stride）参数定义了相邻两次滤波操作之间相隔的像素数，在本例中设为 1。如果步长为 2，就意味着在垂直和水平方向上每隔一个输入位置采样一次。在大多数应用中，尤其是使用小卷积核时，卷积的步长通常都设为 1。

[图片未转载，可在原书本章查看](https://bioimagingai.janelia.org/4-architectures.html)

**图 4.7：** 带填充的卷积操作示意图，引自 [conv_arithmetic](https://github.com/vdumoulin/conv_arithmetic)。图中展示了从单通道输入生成单通道输出的过程，其中蓝色表示输入，灰色表示滤波器，绿色表示输出。在实际应用中，输入和输出通常都包含多个通道，需要对所有输入通道与输出通道的组合分别计算并相应求和。

网络层中的每一幅输入特征图和输出特征图都称为一个[通道](../bioimagingai-glossary/#通道channels)，这与 RGB 图像中的红、绿、蓝三个通道类似。[图 4.7](#卷积层) 展示的是单输入通道、单输出通道的简化示例；而一般情况下，二维卷积层会同时拥有多个输入通道和多个输出通道。每个输出通道，都是由一个大小为“输入通道数 × 卷积核尺寸 × 卷积核尺寸”的卷积核作用于各输入通道后得到的结果。

卷积层的运作建立在两个核心假设之上：1）计算只需依赖滤波器空间覆盖范围内的局部特征；2）图像中不同位置无需执行不同的计算，因此同一个滤波操作可以以卷积方式平移应用于全图的所有位置。只要这两个假设成立，卷积层就能相比线性层大幅削减参数数量。不过需要注意的是，对于特定的显微成像任务，所需的空间上下文范围各不相同——例如，界定组织边界往往就需要比细胞核分割大得多的空间上下文。

沿用前面那张图像的例子，我们来估算一下卷积层的参数量：假设滤波器（即卷积核）的尺寸为 3 × 9 × 9 像素，其中 3 是输入通道数，9 是像素空间（xy 平面）内的边长，也就是“卷积核尺寸”。如果我们把这一层的输出通道数设为 6，就需要 6 个这样的卷积核；卷积核共包含 1458 个参数，再加上 6 个偏置项，总计只有 1464 个参数。可见，此时参数数量已经与输入图像的像素尺寸完全无关，比起前面稠密线性层动辄近 10 亿个参数的体量，简直是天壤之别。

> **提示：卷积网络示例代码**
>
> 下面这段代码展示了一个包含 3 个输入通道、6 个输出通道、卷积核尺寸为 9 的卷积层示例。
>
> ```python
> class ConvolutionalLayer(nn.Module):
>     """Deep network with one convolutional layer
>         Attributes: conv (nn.Conv2d): convolutional layer
>     """
>     def __init__(self, c_in=3, c_out=6, K=9):
>         """Initialize layer
>
>         Args:
>             c_in: number of input channels
>             c_out: number of output convolutional channels
>             K: size of each convolutional filter
>
>         """
>         super().__init__()
>         self.conv = nn.Conv2d(c_in, c_out, kernel_size=K,
>                             padding=K//2, stride=1)
>
>     def forward(self, X):
>         """Run images through convolutional layer
>
>         Args:
>             X (torch.Tensor): n_images x c_in x h x w tensor of input images.
>
>         Returns:
>             (torch.Tensor): n_images x c_out x h x w tensor of convolutional layer unit activations.
>
>         """
>         Y = self.conv(X)  # output of convolutional layer
>
>         return Y
>
>
> # declare layer
> layer = ConvolutionalLayer(c_in=3, c_out=6, K=9)
> print('shape of filter W: ', layer.conv.weight.data.shape)
> print('shape of b: ', layer.conv.bias.data.shape)
>
> # define input images
> n_images = 8
> X = torch.zeros((n_images, 3, 100, 100)) # n_images x c_in x h x w
>
> # evaluate network
> layer.eval()
> with torch.no_grad():
>     y = layer(X)
>
> print('input shape: ', X.shape)
> print('output shape: ', y.shape)
> ```

我们将卷积层的[感受野](../bioimagingai-glossary/#感受野receptive-field)（Receptive Field）大小，定义为能够影响该层激活值的输入像素总空间范围。对于单层卷积而言，激活值的感受野大小就等于卷积核尺寸：每个激活值只能接收卷积核窗口内部像素的信息。然而，图像中的目标往往比卷积核尺寸大得多。为了扩大计算所能利用的空间信息范围，人们通常会在卷积层之间引入[池化层](../bioimagingai-glossary/#池化层pooling-layer)（Pooling Layer）。池化层同样以滑动窗口的形式遍历整幅图像，只不过它不再施加滤波器，而是在每个输入通道上独立地对窗口内的数值执行取最大值或取平均值的操作。为了缩小图像尺寸，这种滑动窗口操作会配合“步长”一起使用：例如，想要把图像下采样为原来的一半（即缩小 2 倍），我们可以采用窗口大小为 2、步长也为 2 的池化操作，如下图所示。

[图 4.8 未转载，可在原书本章查看](https://bioimagingai.janelia.org/4-architectures.html)

**图 4.8：** 卷积核尺寸为 2、步长为 2 的最大池化（Max-pooling）示意图，引自 [PyTorchStepByStep](https://github.com/dvgodoy/PyTorchStepByStep)。

> **提示：最大池化示例代码**
>
> 这段示例代码实现了卷积核尺寸为 2、步长为 2 的最大池化操作。
>
> ```python
> # max pooling operation
> pool_layer = nn.MaxPool2d(kernel_size=2, stride=2)
> y = pool_layer(X)
>
> print('input shape: ', X.shape)
> print('output shape: ', y.shape)
> ```

连续叠加多个卷积层与池化层后，最终得到的输出分辨率就会比输入图像小得多。在[图 4.9](#卷积层) 中，我们展示了这样一个网络示例——它经过训练，用于对 MNIST 数据集中的手写数字进行分类&#91;[102](../bioimagingai-references/#ref-102)&#93;。图中对网络各层单元的激活值进行了可视化：

[图片未转载，可在原书本章查看](https://bioimagingai.janelia.org/4-architectures.html)

**图 4.9：** 一个小型示例网络各层的激活值可视化。浅蓝色越亮表示该单元的激活值越高。最终输出层代表输入图像属于数字 0 到 9 各自的概率。在此例中，网络正确地将输入识别为数字 3。想亲自体验这一过程，可以访问 Adam Harley 制作的交互式演示：[https://adamharley.com/nn_vis/cnn/2d.html](https://adamharley.com/nn_vis/cnn/2d.html)

对于目标识别这类任务——输出只是整张图像的[类别](../bioimagingai-glossary/#类别标签class-label)（例如“猫”或“狗”）——得到一个相对于输入经过下采样的输出是很合理的。在生物图像中，这对应的可能是整幅图像“癌变”或“非癌变”表型的全局标签&#91;[103](../bioimagingai-references/#ref-103)&#93;。然而，当我们需要进行逐像素分类或分割时，输出尺寸必须与输入图像保持一致。这正是 U-Net 大显身手的地方。

### U-Net

U-Net 由 Ronneberger、Fischer 和 Brox 提出&#91;[29](../bioimagingai-references/#ref-29)&#93;，是[卷积神经网络（Convolutional Neural Network, CNN）](../bioimagingai-glossary/#卷积神经网络convolutional-neural-networks-cnns)的一个典型代表（见[图 4.2](#神经网络架构)）。它与特征金字塔网络（Feature Pyramid Networks）&#91;[104](../bioimagingai-references/#ref-104)&#93; 有几分相似，但 U-Net 在生物学应用中使用得更为普遍，因此我们将重点剖析它。U-Net 采用了所谓的[编码器-解码器](../bioimagingai-glossary/#编码器-解码器encoder-decoder)（Encoder-Decoder）结构，与[自编码器](../bioimagingai-glossary/#自编码器autoencoder)（Autoencoder）类似&#91;[105](../bioimagingai-references/#ref-105)&#93;。网络的前半部分是“编码器”（Encoder），由卷积层和池化层（[下采样](../bioimagingai-glossary/#下采样downsampling)）组成；后半部分则是“解码器”（Decoder），由卷积层以及[上采样](../bioimagingai-glossary/#上采样upsampling)或带[步长](../bioimagingai-glossary/#步长stride)的转置卷积（Transposed Convolution，常简称为“conv-transpose”）层构成，负责将输出恢复到与输入相同的空间分辨率。

在自编码器中&#91;[105](../bioimagingai-references/#ref-105)&#93;，网络的训练目标是重构输入本身，而编码器的输出维度被设定得比输入更低——因此编码器的输出相当于输入数据的压缩版本，可用于数据的降维可视化。我们同样可以对 U-Net 编码器的输出进行可视化，尽管 U-Net 通常并不是为了预测输入图像本身而训练的。相反，U-Net 往往被训练用来预测像素级的细胞概率：位于细胞内部的像素标为 1，位于细胞外部的像素标为 0。

下采样不可避免地会丢失精细的空间信息。为了找回这些信息，U-Net 在每个空间尺度上都会通过[跳跃连接](../bioimagingai-glossary/#跳跃连接skip-connection)（即[图 4.2](#神经网络架构) 中的 “copy”（复制）操作），将编码器卷积层的输出与解码器对应层的激活值拼接起来。这种设计保留了更高分辨率的细节，对于实现精确的分割与逐像素预测至关重要。

经典的 U-Net&#91;[29](../bioimagingai-references/#ref-29)&#93; 在每个空间尺度上都包含两个卷积层，每层使用尺寸为 3 的小卷积核。每个空间尺度上的这组卷积层通常被称为一个“块”（Block），而每个块之后的下采样倍率一般设为 2。由于卷积核本身很小，想要获得更大的感受野，唯一的办法就是堆叠多个下采样块。如果我们希望网络能在众多风格迥异的图像上学会复杂任务，就需要让它拥有足够大的[模型容量](../bioimagingai-glossary/#模型容量capacity)（Capacity）。这可以通过为网络增加更多权重来实现——例如增加卷积层的通道数、在每个块中添加更多卷积层，以及（或）增加下采样和上采样的级数&#91;[55](../bioimagingai-references/#ref-55)&#93;。

### 视觉 Transformer

视觉 Transformer（Vision Transformer, ViT）是一类新兴的网络架构，正在许多应用中逐步取代卷积网络。它们在参数利用效率上不如卷积神经网络——例如，用于分割的 Cellpose U-Net 仅有 660 万（6.6 million）个参数，而 ViT-H（即 “vision-transformer-huge”）则高达 6.32 亿（632 million）个参数&#91;[22](../bioimagingai-references/#ref-22)&#93;。不过，得益于巧妙的架构设计（见下文），它们的参数效率依然远高于稠密线性层，并且引入了一种名为[自注意力](../bioimagingai-glossary/#自注意力self-attention)（Self-attention）的全新运算。为了避免如此庞大的参数集发生过拟合，Transformer 模型会在海量数据上进行训练。尽管参数量远超标准卷积网络，它们的运行速度却并没有慢太多，因为 Transformer 内部的绝大多数运算都是矩阵乘法，而在配备张量核心（Tensor Cores）的新一代 GPU 上，矩阵乘法的执行速度极快（详见 [TechRadar 的这篇科普文章](https://www.techradar.com/computing/gpu/what-is-a-tensor-core-the-nvidia-gpu-technology-explained)）。凭借更多的参数，它们拥有比标准卷积神经网络更大的模型容量，能够从大规模训练数据集中充分学习。

视觉 Transformer 首先将输入图像切分成一个个[图像块](../bioimagingai-glossary/#图像块patches)（Patches），比如每块大小为 16 × 16 像素。在 Transformer 的第一层中，这些图像块会通过一个线性操作（通常借助带步长的卷积来实现）映射到[嵌入空间](../bioimagingai-glossary/#嵌入空间embedding-space)（Embedding Space）。该嵌入空间的维度一般比单个图像块中的像素数大上好几倍；以 ViT-H 为例，其嵌入维度为 1280。如果一张图像为 512 × 512 像素，就可以切分为 32 × 32（即 1024）个图像块，因此在 ViT-H 中，图像块嵌入（Patch embeddings）的张量维度就是 1024 个图像块 × 1280 维特征。

这些图像块嵌入随后被送入由多个块（$L$ 个）堆叠而成的 Transformer 编码器。每个 Transformer 块内部都包含一个自注意力块和一个[多层感知机](../bioimagingai-glossary/#多层感知机multilayer-perceptron)（MLP）块。输入自注意力块的图像块向量会分别乘以三个通过学习得到的权重矩阵，从而生成自注意力块所需的查询（Query, Q）、键（Key, K）和值（Value, V）。随后，将所有图像块的查询与键两两相乘，再经过一次归一化（Normalization）操作，便得到了注意力矩阵（Attention matrix）——其中第 $(i,j)$ 个元素表示图像块 $i$ 与图像块 $j$ 之间的相互作用强度。由于该矩阵涵盖了图像中的所有图像块，这一运算使得信息得以在整幅图像的全局范围内自由交互。接着，将注意力矩阵与值矩阵相乘，所得结果的尺寸仍为“图像块数量 × 特征维度”，再将其送入 MLP。这个 MLP 独立作用于每个图像块的特征维度（对所有图像块执行相同的运算），通常由两层组成，且仅在隐藏层后附加非线性激活函数。此外，为了加速训练，自注意力运算和 MLP 运算外部均添加了[残差连接](../bioimagingai-glossary/#残差连接residual-connection)（Residual Connection）。

[图片未转载，可在原书本章查看](https://bioimagingai.janelia.org/4-architectures.html)

**图 4.10：** 视觉 Transformer 架构。Transformer 最初是为语言建模而发明的&#91;[83](../bioimagingai-references/#ref-83)&#93;，随后被改编并引入图像处理领域&#91;[22](../bioimagingai-references/#ref-22)&#93;。其核心创新在于自注意力块（左侧插图引自 [PyTorchStepByStep](https://github.com/dvgodoy/PyTorchStepByStep)）。

视觉 Transformer 最初是在图像分类（Image Classification）任务上训练的，如今已被拓展到包括分割在内的各类视觉任务中。其中最具代表性的例子便是分割一切模型（Segment Anything Model, SAM）&#91;[24](../bioimagingai-references/#ref-24)&#93;。该模型原本是为自然图像数据集设计和训练的，但此后已被多个研究团队成功改编用于细胞分割&#91;[37](../bioimagingai-references/#ref-37), [81](../bioimagingai-references/#ref-81)&#93;。SAM 被视为一种[基础模型](../bioimagingai-glossary/#基础模型foundation-model)（Foundation Model）：它能够很好地泛化到未曾见过的新图像上，并且除了分割之外，还可以胜任多种其他视觉任务。

[图片未转载，可在原书本章查看](https://bioimagingai.janelia.org/4-architectures.html)

**图 4.11：** 分割一切模型（SAM）&#91;[24](../bioimagingai-references/#ref-24)&#93;；插图引自 &#91;[38](../bioimagingai-references/#ref-38)&#93;。该架构与标准 Transformer 的主要区别在于其解码模块，这是输出图像分割结果所必需的。该模型需要以点点击提示、框选轮廓或掩膜的形式提供输入提示。

SAM 被训练为一个可提示模型（Promptable model），也就是说，用户只需通过一次点击或拉出一个边界框来指定待分割的目标，模型就能在该区域内生成对应的目标预测结果。然而在实际应用中，我们往往希望实现全自动分割，而不需要逐一点击图像里的每一个细胞。为此，多个研究团队对 SAM 的解码器进行了改造，使其能够预测[辅助变量](../bioimagingai-glossary/#辅助变量auxiliary-variables)（Auxiliary Variables）——随着接下来对损失函数的学习，我们很快就会探讨这一思路。此外，Transformer 领域还有其他专门针对图像空间布局的架构创新，例如 Swin Transformer&#91;[106](../bioimagingai-references/#ref-106)&#93;，它同样已被成功改编并应用于生物学研究中&#91;[107](../bioimagingai-references/#ref-107), [108](../bioimagingai-references/#ref-108)&#93;。

## 损失函数

在标准的图像分类网络中，模型的输出是一个长度等于任务类别数的向量，向量的每一项代表网络预测图像属于对应类别的概率，而最大概率所在的索引位置，即为网络为该图像选定的预测类别标签。对于每张训练图像，我们都有一个对应的类别[真值（Ground Truth）](../bioimagingai-glossary/#真值ground-truth)标签。网络输出与真值标签的贴合程度称为“损失”（loss），它被定义为网络输出向量与真值标签之间的函数；损失越低，说明模型与真值数据匹配得越好。网络的梯度会通过[反向传播（Backpropagation）](../bioimagingai-glossary/#反向传播backpropagation)自动计算得到，并由指定的[优化器（Optimizer）](../bioimagingai-glossary/#优化器optimizer)据此修改网络参数，从而将损失降至最低（下文将对此作进一步介绍）。

在分类任务中，我们需要评估模型给出的预测概率，因此必须先将网络的原始输出转换为各类别之和为 1 的概率分布。为此，通常会执行一次 Softmax（或其“近亲” Sigmoid）运算，其定义为 $p_c(x) = e^{x_{c}} / (\sum_{i=1}^C e^{x_{i}})$。交叉熵损失（Cross-entropy loss）是分类任务乃至一般概率分布比较中最常用的标准损失函数。这一损失函数会驱动模型最大化真实类别的预测概率——当真实类别的预测概率恰好达到 1 时，交叉熵损失便取得最小值 0（[式 4.4](#损失函数)）。

$$ 
\ell(x, y) = - \sum_{c=1}^C \log [p_c(x)] y_c. \tag{4.4}
$$

如前所述，在分割和生物图像分类任务中，网络输出的像素尺寸往往与输入图像相同，损失也是逐像素计算的。因此，网络会生成多个与原图等大的输出通道，每个通道分别对应一个类别，正如同整图分类任务中输出向量的各个分量。在 U-Net 的原始论文中，作者仅定义了两个类别：将“非细胞”（not cell）设为 0，将“细胞”（cell）设为 1&#91;[29](../bioimagingai-references/#ref-29)&#93;。

![图 4.12](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/4-architectures/bceloss.PNG)

**图 4.12：** 将输入图像（左上）送入一个经训练用于预测“细胞/非细胞”像素的 U-Net。网络输出的是一张预测细胞概率图（左下）；随后对其施加 Sigmoid 函数（Sigmoid Function）运算（中下），并与真值细胞概率图（中上）进行比对。这一比对通过逐像素计算二元交叉熵（Binary Cross-Entropy）损失来完成（右侧）。

在 PyTorch 中，用于二分类预测的 Sigmoid 运算与二元交叉熵损失被合并到了同一个函数 [`nn.BCEWithLogitsLoss`](https://docs.pytorch.org/docs/stable/generated/torch.nn.BCEWithLogitsLoss.html) 中（**其中的 logits 指网络在经过 Sigmoid 等概率转换前的原始输出，合并计算能保证更高的数值稳定性**）；而对于多分类预测，Softmax 运算与交叉熵损失则被整合进了 [`nn.CrossEntropyLoss`](https://docs.pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html) 中。

> **提示：细胞/非细胞像素预测**
>
> 下面这段示例代码展示了如何用单个卷积层实现细胞/非细胞像素预测。
>
> ```python
> # declare layer
> layer = ConvolutionalLayer(c_in=3, c_out=1, K=9)
> print('shape of filter W: ', layer.conv.weight.data.shape)
> print('shape of b: ', layer.conv.bias.data.shape)
>
> # define input images
> n_images = 8
> X = torch.zeros((n_images, 3, 50, 50))
> # define random binary cell label
> y_true = (torch.randn((n_images, 1, 50, 50)) > 0.5).float()
>
> # define loss function
> loss_fn = nn.BCEWithLogitsLoss()
>
> # compute network prediction and loss
> y = layer(X)
>
> print('input shape: ', X.shape)
> print('output shape: ', y.shape)
> print('target shape: ', y_true.shape)
>
> # evaluate loss function
> loss = loss_fn(y, y_true)
>
> print('loss = ', loss.item())
> ```

为了给每个细胞生成各自的分割结果，人们通常会在细胞概率图上设定一个阈值，将所有高于该阈值且彼此相连的像素聚合成独立目标。这一阈值需要在[验证集（Validation Set）](../bioimagingai-glossary/#验证数据validation-data)上确定——即既不用于训练也不用于测试的图像——从而帮助确保所选阈值能够良好地泛化到留出的[测试图像（Test Images）](../bioimagingai-glossary/#测试数据test-data)上。然而，采用这种损失函数预测出的分割结果往往包含多处粘连合并（merges），因为细胞在图像中经常彼此接触，此时提取图像的连通域（connected components）就会将相互接触的细胞合并成同一个连通区域。

![图 4.13](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/4-architectures/seg2class.png)

**图 4.13：** 基于逐像素“细胞/非细胞”预测实现的图像分割。

为了让网络更善于辨别细胞边界，可以额外引入一个“边界像素类别”，由此构建出三分类预测损失函数。这种方法能提升分割性能，但依然难以彻底避免粘连合并。我们在[教程 Notebook](https://github.com/aicjanelia/BioImagingAI/blob/main/notebooks/tutorial_segmentation.ipynb) 中对此进行了演示。

到目前为止，我们提供给网络的训练信号还仅限于类别标签。然而，让网络去预测关于分割目标的更复杂信息往往大有裨益。例如，可以利用到边界的距离（Distance-to-boundary）来提供目标局部形状的上下文线索&#91;[109](../bioimagingai-references/#ref-109)&#93;。具体做法是，为每个目标中的每个像素计算它到边界的距离；网络在优化“细胞/非细胞”这类多分类损失的同时，还要学习预测这一距离。由于到边界的距离并非离散类别，而是一个连续变量，此时常用的损失函数是真值（$\tilde{Y}$）与预测值（$Y$）之间的[均方误差（Mean Squared Error）](../bioimagingai-glossary/#均方误差mean-squared-error)，如[式 4.5](#损失函数) 所示，其中 $N$ 为图像中的像素总数。

$$
\ell_\text{MSE} = \frac{1}{N} \sum_{ij} (Y_{ij} - \tilde{Y}_{ij})^2. \tag{4.5}
$$

[StarDist](https://stardist.net/)&#91;[52](../bioimagingai-references/#ref-52)&#93; 进一步拓展了这一方法：它沿着从目标内每个像素出发的多条固定射线计算到边界的距离，进而利用这些距离重建出凸形（convex）目标&#91;[52](../bioimagingai-references/#ref-52)&#93;。[Cellpose](https://www.cellpose.org/) 则构建了另一种截然不同的表征（Representation）——由指向细胞中心方向的梯度构成，并通过追踪这些梯度，从动力学不动点（fixed points of the dynamics，**即像素沿梯度场流动并最终收敛停驻的稳定点，通常对应细胞中心**）中重建出分割目标&#91;[55](../bioimagingai-references/#ref-55)&#93;。由于两个相邻目标边界处的梯度方向存在强烈反差，这种表征方式有助于防止细胞粘连合并，同时又足够灵活，能够适应非凸形（non-convex）细胞形态。辅助变量的其他例子还包括局部形状描述符（Local Shape Descriptors, LSDs），它包含诸如目标尺寸之类的全局特征，在电子显微镜（Electron microscopy, EM）图像中分割具有长突起的神经元时颇为有用&#91;[53](../bioimagingai-references/#ref-53)&#93;。

![图 4.14](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/4-architectures/auxloss.PNG)

**图 4.14：** 分割网络通常会被训练去预测某种辅助变量。例如，它们可以预测像素到细胞边界的距离、径向距离（如 StarDist&#91;[52](../bioimagingai-references/#ref-52)&#93;）或梯度流（Gradient flows，如 Cellpose&#91;[55](../bioimagingai-references/#ref-55)&#93;）。计算梯度流对于处理非凸形细胞十分有效（右图）。

## 训练神经网络

定义好损失函数之后，我们希望通过更新网络权重来最小化损失 $\ell$。对于分割这类问题，我们需要准备带有真值分割标签的图像——这类标注可以借助 [Ilastik](https://www.ilastik.org/)、[ImageJ](https://imagej.net/software/imagej/)、[Paintera](https://github.com/saalfeldlab/paintera) 或 [Napari](https://napari.org/stable/) 等工具完成。一旦为部分图像做好了真值标注，就可以尝试启动训练了。

通常，我们会把大部分带有真值标签的图像用于训练，构成[训练集（Training Set）](../bioimagingai-glossary/#训练数据training-data)，同时留出一小部分（例如 10%）用于测试网络的性能。对于部分算法，我们可能还需要一个[验证集](../bioimagingai-glossary/#验证数据validation-data)来确定细胞概率阈值等后处理参数；在这种情况下，可以从非测试图像中划出 10%–15% 作为验证集。换句话说，我们利用验证集来寻找细胞概率的最佳阈值，使其在真值标签上产生最优的分割效果。更多细节请参阅[第 5 章](../bioimagingai-5-training-data/)。

在优化过程中，我们将训练图像输入网络并计算损失，随后通过[梯度下降（Gradient Descent）](../bioimagingai-glossary/#梯度下降gradient-descent)计算出能使损失减小的权重更新量。梯度下降会求出损失对每一个权重的梯度；沿着梯度的负方向移动权重，就能降低当前所计算这批图像或数据点上的损失。这些权重更新量由[学习率（Learning Rate）](../bioimagingai-glossary/#学习率learning-rate) $\alpha$ 进行缩放（[式 4.6](#训练神经网络)）。

$$ 
\begin{aligned}
\vec{v}_{t} &= \alpha \, d L(\vec{w}_t) / d \vec{w}_t \\
   \vec{w}_{t+1} &= \vec{w}_{t} - \vec{v}_{t}
\end{aligned} \tag{4.6}
$$

[图片未转载，可在原书本章查看](https://bioimagingai.janelia.org/4-architectures.html)

**图 4.15：** 梯度下降示意图。图片引自 [Neuromatch](https://compneuro.neuromatch.io/tutorials/W1D5_DeepLearning/student/W1D5_Tutorial1.html)。

我们固然可以在整个训练集的所有图像上一次性计算损失与梯度，但那样耗时太长；因此在实际操作中，往往是按包含几张到几百张图像的[批次（Batch）](../bioimagingai-glossary/#批次batch)来计算损失——一个批次中的图像数量称为*批次大小（batch size）*。这种按批次更新权重的优化算法称为[随机梯度下降（Stochastic Gradient Descent, SGD）](../bioimagingai-glossary/#随机梯度下降stochastic-gradient-descent-sgd)。与基于全量数据集的梯度下降相比，它往往更快，因为在完整遍历一遍训练集（即一个[训练轮次（Epoch）](../bioimagingai-glossary/#训练轮次epoch)）期间就能对参数更新多次。此外，SGD 中的随机采样步骤所带来的随机性，实际上相当于在搜寻损失函数理想最小值的过程中引入了一定噪声，这有助于模型避开局部极小值（local minima）。

引入取值在 0 到 1 之间的[动量（Momentum）](../bioimagingai-glossary/#动量momentum) $\beta$ 来加速训练同样很有帮助。动量会推动权重沿着过去持续更新的方向继续前行。此时 $\vec{v}$ 的更新公式如[式 4.7](#训练神经网络) 所示，其中标准 SGD 对应 $\beta = 0$（即无动量）的情况。换言之，历史权重更新量会随着优化步骤的推进按比例 $\beta$ 缓慢衰减，同时叠加按步长 $\alpha$ 缩放的新权重更新量。
$$
\vec{v}_{t} = \beta \vec{v}_{t-1} + \alpha\, \frac{d L(\vec{w}_{t})}{d \vec{w}_{t}} \tag{4.7}
$$

网络中不同权重的梯度尺度往往各不相同，因此单一的学习率未必能处处适用。Adam 优化器在保留动量项的同时，利用梯度的一阶矩和二阶矩的移动平均值来对权重更新量进行重新缩放&#91;[110](../bioimagingai-references/#ref-110)&#93;。在许多情况下，这种优化器比标准 SGD 效果更好，也无需繁琐调参即可找到合适的超参数（Hyperparameters）值。除了采用 Adam 这类优化器外，配合[学习率调度（Learning Rate Schedule）](../bioimagingai-glossary/#学习率调度learning-rate-schedule)在训练接近尾声时逐步降低学习率也往往颇有助益，这能让模型以更小的步长对最终权重进行微调（Fine-tuning）&#91;[111](../bioimagingai-references/#ref-111)&#93;。有时，人们还会在降低学习率之前，先根据验证集上的评估表现，重新加载在验证集上取得最佳效果的那组权重&#91;[112](../bioimagingai-references/#ref-112)&#93;。

在模型拟合期间，务必密切监测训练损失和验证损失的变化。只要学习率设置合理（不至于过大），训练损失在整体上就应当持续下降；理想情况下，留出验证数据上的损失也应随训练过程逐步下降。若非如此，则表明网络已经对训练集产生了[过拟合（Overfitting）](../bioimagingai-glossary/#过拟合overfitting)：即权重正变得专门迎合训练集样本，而不再能泛化到留出数据上。

![图 4.16](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/4-architectures/trainloss.png)

**图 4.16：** 训练损失与验证损失随训练轮次变化的示例。

为防止对训练集过拟合，通常会采用多种权重[正则化（Regularization）](../bioimagingai-glossary/#正则化regularization)策略。在计算机视觉问题中，最常用的是与 L2 正则化（L2 regularization）紧密相关的权重衰减（Weight decay）。该操作会在每一步优化时，将权重按学习率缩放后的一个小比例 $\lambda$ 加以缩减（[式 4.8](#训练神经网络)）。

$$
\vec{w}_{t+1} = \vec{w}_{t} - \alpha \lambda \vec{w}_{t} - \vec{v}_t. \tag{4.8}
$$

权重的缩减幅度与权重本身的大小成正比，因此数值较大的权重必须依靠足够强的梯度才能维持其量级。这意味着那些偶然出现的权重偏移——例如仅仅因为单个训练批次碰巧触发的波动——会在后续步骤中被权重正则化拉回零点，从而被抹平。

其他正则化方式还包括 Dropout（随机失活），即在线性层中随机丢弃一部分激活值&#91;[113](../bioimagingai-references/#ref-113)&#93;，或者直接随机丢弃整个网络层或模块&#91;[114](../bioimagingai-references/#ref-114)&#93;（例如在 Transformer 架构中&#91;[24](../bioimagingai-references/#ref-24)&#93;）。此外，人们常在各网络层之后接入归一化（Normalization）层来对激活值作归一化处理：卷积层通常搭配批归一化（Batch normalization），而 Transformer 则多使用层归一化（Layer normalization）&#91;[115](../bioimagingai-references/#ref-115), [116](../bioimagingai-references/#ref-116)&#93;。这种归一化能降低梯度消失与梯度爆炸（vanishing and exploding gradients）发生的概率，同时有助于对权重数值施加正则化约束。

此外，[数据增强（Data Augmentation）](../bioimagingai-glossary/#数据增强data-augmentation)也能降低过拟合的概率（关于这些主题的更多内容，请参阅[第 5 章](../bioimagingai-5-training-data/)）。关于神经网络训练的更多细节，也可参阅[第 9 章](../bioimagingai-9-train-models/)。

总而言之，我们希望本章能为您简要介绍生物成像领域常用到的网络架构、损失函数与优化技术。

## 拓展资源

您可以访问配套的 [Jupyter Notebook 教程](https://github.com/aicjanelia/BioImagingAI/blob/main/notebooks/tutorial_segmentation.ipynb)，亲手探索这些概念。

> **注：进阶学习资源**
>
> 如需围绕这些概念获取更多深入讲解与练习题，我们推荐以下深度学习资源：
>
> * 课程：[Neuromatch Academy 深度学习课程](https://deeplearning.neuromatch.io)
> * 教程：[学习 PyTorch 深度学习与计算机视觉](https://www.learnpytorch.io/03_pytorch_computer_vision)
> * 系列教程：[PyTorch 官方教程](https://docs.pytorch.org/tutorials/)
> * 交互式演示：[CNN Explainer](https://poloclub.github.io/cnn-explainer/)，包含跨层激活值的讨论，以及填充（padding）与步长（stride）的交互式可视化演示&#91;[117](../bioimagingai-references/#ref-117)&#93;。
> * 图解：[Gabriel Goh 撰写的《动量是如何工作的》（How momentum works）](https://distill.pub/2017/momentum/)

## AI 使用声明

本章正文与插图均由人类撰写制作或引自文献。Anthropic 的 Claude Opus 5.5 曾用于本章的文字编校与润色。
