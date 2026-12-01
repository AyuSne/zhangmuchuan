---
title: "显微成像中的 AI：第 6 章：图像复原"
date: 2026-12-01
description: "《AI in Microscopy: A BioImaging Guide》中文译文：第 6 章：图像复原。"
tags: ["人工智能", "显微成像", "生物成像"]
series: ["显微成像中的 AI：生物成像指南"]
series_weight: 6
draft: false
---

> 原文：[AI in Microscopy: A BioImaging Guide — Image Restoration](https://bioimagingai.janelia.org/6-image-restoration.html)；原作者：Yue Li、Jun Zhu、Mingzhe Wei、Hari Shroff、Min Guo；原文版本：[d098002d40e8b8924ba52f82d82bea2c6cf7f0f0](https://github.com/aicjanelia/BioImagingAI/tree/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0)；译文日期：2026-12-01。
>
> 中文翻译及本站适配为对原作的修改；原书版权和 BSD 3-Clause 完整许可见[系列欢迎页](../bioimagingai-welcome/#版权与原始许可证)。第三方插图不自动适用原书许可。


*人工智能在荧光显微图像复原中的应用*

**Yue Li¹, Jun Zhu², Mingzhe Wei², Hari Shroff³, Min Guo²**  
*¹浙江大学生物系统工程与食品科学学院；²浙江大学光电科学与工程学院；³HHMI 珍妮莉亚研究园区（HHMI Janelia Research Campus）*

荧光显微成像是现代生物学发现的核心工具之一，能够以极高的精细度呈现细胞与亚细胞结构。无论是追踪动态的胞内生命过程，还是绘制完整的组织图谱，显微技术都是理解生物系统不可或缺的手段&#91;[134](../bioimagingai-references/#ref-134)&#93;。然而，在实际成像中，图像质量往往受到噪声、[光学像差（Optical aberrations）](../bioimagingai-glossary/#像差aberration)、衍射以及信号微弱等固有物理限制的制约&#91;[135](../bioimagingai-references/#ref-135)&#93;。这些问题会严重干扰后续的定量分析与结果解读，在研究精细生物结构或高速动态过程时尤为明显。例如，研究人员常通过定量测定荧光信号强度来推算特定分子（如带有基因编码标记物的蛋白）的丰度或表达水平；利用图像分割来统计特定区域内特定目标的尺寸、形态、空间分布及数量&#91;[37](../bioimagingai-references/#ref-37)&#93;；或是通过长时间追踪荧光标记分子或细胞的运动轨迹，揭示内吞作用、胞内运输与细胞信号转导等生命活动&#91;[136](../bioimagingai-references/#ref-136)&#93;。在这些应用场景中，噪声与低信噪比（Signal-to-noise Ratio, SNR）会让人难以分辨真实信号与背景干扰，而空间模糊则会使荧光信号向四周弥散，进而混淆像素归属，妨碍对特定区域或结构的准确划分。

其中许多难题可以通过升级硬件或采用前沿成像技术来解决。例如，为了突破空间分辨率限制，研究者可以采用受激发射损耗显微术（STED）、结构光照明显微术（SIM）或单分子定位显微术（SMLM）等超分辨成像手段&#91;[137](../bioimagingai-references/#ref-137)&#93;；为了抑制噪声并最大限度地收集有效信号，可以配备制冷电荷耦合器件（CCD）或互补金属氧化物半导体（CMOS）传感器等高灵敏度探测器；为了校正光学畸变，高端显微镜则会集成自适应光学（Adaptive Optics, [AO](../bioimagingai-glossary/#自适应光学adaptive-optics)）系统&#91;[138](../bioimagingai-references/#ref-138), [139](../bioimagingai-references/#ref-139)&#93;，利用实时反馈动态调节焦点并补偿像差。然而，这些方案往往造价高昂、操作复杂且维护成本极高。更重要的是，显微成像的性能参数之间通常存在此消彼长的权衡——提升某一维度（如空间分辨率），往往意味着要在另一维度（如时间分辨率）上作出妥协。因此，研究者必须结合具体的科学问题与实验资源进行审慎取舍&#91;[140](../bioimagingai-references/#ref-140)&#93;。

另一种破局之道，是发展无需昂贵硬件即可提升显微数据质量的[图像复原（Image Restoration）](../bioimagingai-glossary/#图像复原image-restoration)技术。传统图像复原主要依赖数学算法与成像过程的物理模型；而近年来，[人工智能（Artificial Intelligence, AI）](../bioimagingai-glossary/#人工智能artificial-intelligence)尤其是[深度学习（Deep Learning, DL）](../bioimagingai-glossary/#深度学习deep-learning)的突破，彻底革新了这一领域——数据驱动的新方法展现出了更优异的复原性能与更强的灵活性。如今，各大显微仪器厂商也纷纷将图像复原技术作为核心功能嵌入软件系统，让用户能够直接从显微镜中获得更清晰的图像，例如 Leica THUNDER Imager、Olympus cellSens、Andor iQ、ZEISS arivis 以及 Nikon NIS-Elements。

在本章中，我们将面向荧光显微成像的实际需求，系统介绍图像复原技术。首先，我们阐述图像复原的基本概念，并对比传统方法与深度学习方法的思路；随后，我们将图像复原划分为[去噪（Denoising）](../bioimagingai-glossary/#去噪denoising)、[反卷积（Deconvolution）](../bioimagingai-glossary/#反卷积deconvolution)、[像差校正（Deaberration）](../bioimagingai-glossary/#像差aberration)和[分辨率增强（Resolution Enhancement）](../bioimagingai-glossary/#分辨率增强resolution-enhancement)四大核心方向，梳理其中的关键技术与最新进展；最后，我们给出实施图像复原的实用操作指南，并提供分步工作流与测试数据集，供有兴趣的读者动手实践。

## 图像复原的基本概念

图像复原是指运用数学与计算技术，对成像过程中产生的退化效应进行逆转或抑制，从而提升图像质量的方法。这些退化主要源于噪声、模糊、像差及其他伪影。图像复原的核心目标，是从退化的原始数据中恢复或估计出潜在（真实）图像。它不仅有望显著提高生物定量分析的精度，还能拓展既有显微设备的性能边界，让依托基础硬件的研究人员也能获得高端水平的成像质量。

### 图像退化模型

实施图像复原的第一步，是厘清各类图像畸变的类型及其成因。这通常需要借助数学模型来刻画图像受损的过程——其基本前提是：现实中没有任何成像系统能够完美捕捉被测物体，系统自身或样品本身总会引入各种不完美因素，从而使图像发生畸变。在荧光显微成像中，通用的图像退化模型可以表示为：

$$
i = o \otimes f ( \phi ) + n \tag{6.1}
$$

其中，$i$ 表示显微镜实际采集到的图像；$o$ 表示生物样品的真实荧光强度分布；$f(\phi)$ 为系统的[点扩散函数（PSF）](../bioimagingai-glossary/#点扩散函数psf)；$\phi$ 表示相位像差或波前畸变（当 $\phi=0$ 时，波前保持“平坦”或无像差状态，此时 $f$ 即为理论预测的理想 PSF）；$\bigotimes$ 代表[卷积（Convolution）](../bioimagingai-glossary/#卷积convolution)算子；$n$ 则用来建模噪声污染。常见的噪声主要有高斯噪声和泊松噪声两类：高斯噪声源于相机传感器的固有缺陷或电子干扰所导致的随机像素波动；泊松噪声则来源于光子探测本身的随机性——尤其是在低光照条件下，每次测量所探测到的光子数会出现显著起伏。[式 6.1](#图像退化模型) 的物理过程如[图 6.1](#图像退化模型) 所示。

![图 6.1](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/image1_white.png)

**图 6.1：** **荧光显微成像图像退化模型示意图。** 被测物体的信息在穿过成像系统时，会因 PSF（此处以卷积[核（Kernel）](../bioimagingai-glossary/#卷积核kernel) $f$ 表示）引起的模糊以及噪声而发生退化。在理想情况下，成像过程不存在任何畸变，点光源发出的光波前在显微镜物镜的后焦平面处保持平坦相位。但在真实成像中，光学系统瑕疵或生物样品内部的不均匀性都会引发波前畸变（以 $\phi$ 表示）和 PSF 变形，从而带来额外的图像模糊。若通过超分辨方法（SR）提升空间分辨率，PSF 会随之变窄，进而得到更锐利的图像。不过，与传统的衍射极限成像相比，超分辨成像通常更容易受到像差的干扰；与此同时，噪声则是任何成像过程中都不可避免的固有现象。

### 基于传统方法的图像复原

传统的显微图像复原技术通常基于成像过程的数学模型与统计分析来逆转或减轻图像退化，有时也会借助额外的显微镜硬件。为了便于梳理，我们将图像复原划分为四个主要方向：去噪、反卷积、像差校正和分辨率增强。

#### 去噪

传统去噪方法旨在滤除噪声的同时，尽可能保留边缘与精细结构等重要特征。为了便于计算，许多去噪算法都假设噪声服从高斯分布。针对高斯噪声，可在[空间域（Spatial Domain）](../bioimagingai-glossary/#空间域spatial-domain)或[频域（Frequency Domain）](../bioimagingai-glossary/#频域frequency-domain)中采用滤波方法加以消除，例如高斯滤波、均值滤波、小波滤波、双边滤波&#91;[141](../bioimagingai-references/#ref-141)&#93;以及非局部 BM3D 算法&#91;[142](../bioimagingai-references/#ref-142)&#93;。简单的线性滤波器虽然易于实现，但往往会损失图像的高频细节；而复杂的去噪算法则对参数设计要求较高，通常计算开销也很大。在许多情况下，高斯噪声模型已能提供不错的近似；然而，鉴于荧光发射的量子化特性，泊松噪声同样是荧光显微成像中的关键噪声来源——在探测器自身噪声很低的弱信号条件下尤其如此。应对泊松噪声的一种思路是直接引入其统计特性&#91;[143](../bioimagingai-references/#ref-143)&#93;，例如 PURE-LET 方法&#91;[144](../bioimagingai-references/#ref-144)&#93;；另一种思路则是利用非线性方差稳定变换（VST）&#91;[145](../bioimagingai-references/#ref-145)&#93;，将泊松去噪问题转化为高斯去噪问题处理。目前已有不少免费开源工具可用于显微图像去噪，包括各类滤波器、PureDeNoise&#91;[146](../bioimagingai-references/#ref-146)&#93;（ImageJ/[Fiji](../bioimagingai-glossary/#fiji) 插件），以及 Python 中的 scikit-image 库&#91;[147](../bioimagingai-references/#ref-147)&#93;。

#### 反卷积

反卷积旨在逆转由显微镜 PSF（即[图 6.1](#图像退化模型) 中的 $f(\phi)$）引入的光学模糊，在常规实现中通常不考虑光学像差。它依据模糊模型与噪声模型，将弥散的信号重新分配回最可能的位置，从而提高图像的实际对比度和空间分辨率。传统反卷积方法既包括朴素逆滤波、维纳滤波（Wiener filtering）&#91;[148](../bioimagingai-references/#ref-148), [12](../bioimagingai-references/#ref-12)&#93;等频域算法，也涵盖基于优化的 Tikhonov 正则化（Regularization）算法&#91;[149](../bioimagingai-references/#ref-149)&#93;，以及 Tikhonov-Miller 算法&#91;[150](../bioimagingai-references/#ref-150)&#93;、快速迭代软阈值算法（FISTA）&#91;[151](../bioimagingai-references/#ref-151)&#93;和 Richardson-Lucy 反卷积&#91;[152](../bioimagingai-references/#ref-152), [153](../bioimagingai-references/#ref-153)&#93;等迭代反卷积方法。不过，面对模糊函数复杂的大规模数据集时，传统反卷积往往会消耗大量计算资源，同时还容易放大噪声&#91;[154](../bioimagingai-references/#ref-154), [155](../bioimagingai-references/#ref-155), [156](../bioimagingai-references/#ref-156)&#93;。常用的商业反卷积软件包括 Huygens、DeltaVision Deconvolution 和 AutoQuant；此外，Fiji&#91;[127](../bioimagingai-references/#ref-127)&#93;（如 DeconvolutionLab2&#91;[157](../bioimagingai-references/#ref-157)&#93;）和[医学图像处理、分析与可视化软件（MIPAV）](https://mipav.cit.nih.gov/)&#91;[158](../bioimagingai-references/#ref-158)&#93;中也集成了多款开源反卷积插件。

#### 像差校正

像差是指图像采集过程中产生的光学瑕疵或畸变，它会直接拉低所采集图像的质量。光路中任何位置引入的光程差都可能诱发像差，包括仪器光路未对准、光学元件本身的瑕疵，以及非均质且具折射性的样品、浸没介质和/或物镜浸油之间的折射率差异。像差会显著改变光波前。当波前发生畸变时，经显微镜聚焦的光线无法像理想状况那样汇聚成一点，进而引发分辨率下降、精细结构扭曲等一系列画质问题。自适应光学&#91;[138](../bioimagingai-references/#ref-138), [159](../bioimagingai-references/#ref-159)&#93;技术能够先测量波前畸变，再通过可变形镜或其他光学元件予以补偿，从而有效抑制像差。然而，部署自适应光学（AO）绝非易事，往往需要额外的控制算法与专用硬件，会大幅增加整套显微系统的成本。

#### 分辨率增强

STED、光激活定位显微术（PALM）、SIM 等光学超分辨技术，通过利用荧光团的明暗态（开/关态）跃迁&#91;[160](../bioimagingai-references/#ref-160)&#93;、精密的硬件设计以及图像重建算法&#91;[136](../bioimagingai-references/#ref-136), [161](../bioimagingai-references/#ref-161), [162](../bioimagingai-references/#ref-162)&#93;，成功绕过了衍射极限。此外，也可以对样品进行物理膨胀，从而直接用常规显微镜实现超分辨观察&#91;[163](../bioimagingai-references/#ref-163), [164](../bioimagingai-references/#ref-164)&#93;。尽管这些手段卓有成效，但空间分辨率的提升几乎都要付出相应代价，例如采集时间延长、照明剂量增大、需要专门设计的荧光探针，或是仪器系统更加复杂&#91;[165](../bioimagingai-references/#ref-165), [166](../bioimagingai-references/#ref-166)&#93;。

#### 局限性

尽管传统图像复原算法在上述各个领域都有广泛应用，但它们仍存在若干明显短板。例如，许多方法需要研究者反复进行细致的人工调参，而且在强噪声、低对比度、离焦或复杂背景信号等棘手条件下往往表现不佳。这很大程度上是因为它们建立在理想化假设（[式 6.1](#图像退化模型)）之上，而实际成像往往难以满足这些条件。传统复原方法的另一大局限在于它们通常是“内容无感知（content-unaware）”的，不会利用样品的特异性先验信息（如形态、尺寸和强度分布）。一方面，这意味着传统算法具有较好的泛化性；但另一方面，它们的复原表现往往不及新兴的深度学习方法。相比之下，深度学习方法既可以直接从数据本身学习去噪等任务，也能内化样品特异性先验&#91;[119](../bioimagingai-references/#ref-119)&#93;，因而在许多场景下能够超越传统方法。

### 基于深度学习的图像复原

近年来，人工智能尤其是深度学习取得了长足进步，为图像复原任务带来了诸多突破。深度学习利用多层人工神经网络（Neural Network），通过端到端训练（End-to-end training）来建模并学习数据中的复杂模式，从而省去了手工设计特征与繁琐的人工调参过程（详见[第 4 章](../bioimagingai-4-architectures/)）。借助大规模数据集与充沛算力，深度学习能够捕捉图像中的非线性（Nonlinear）关系与细微特征，天然契合图像复原的需求。[卷积神经网络（Convolutional Neural Networks, CNNs）](../bioimagingai-glossary/#卷积神经网络convolutional-neural-networks-cnns)、[生成对抗网络（Generative Adversarial Networks, GANs）](../bioimagingai-glossary/#生成对抗网络generative-adversarial-networks-gans)、[自编码器（Autoencoder）](../bioimagingai-glossary/#自编码器autoencoder)以及[迁移学习（Transfer Learning）](../bioimagingai-glossary/#迁移学习transfer-learning)等技术，已在去噪、去模糊、超分辨与像差校正等应用中展现出亮眼效果。内容感知图像复原（[CARE](../bioimagingai-glossary/#内容感知图像复原care)）&#91;[30](../bioimagingai-references/#ref-30)&#93;、残差通道注意力网络（[RCAN](../bioimagingai-glossary/#残差通道注意力网络rcan)）&#91;[167](../bioimagingai-references/#ref-167)&#93;以及深度傅里叶模型&#91;[168](../bioimagingai-references/#ref-168)&#93;等前沿工作更进一步证明，这类模型不仅能大幅改善图像质量，还能在采集阶段显著降低光毒性与光漂白。与传统图像复原方法相比，深度学习模型具有以下几项突出优势：

* **自动特征学习**：传统图像复原方法高度依赖人工设计的特征（如正则化项选择）以及精细的参数调试，面对不同类型的图像往往需要逐一调整。相比之下，深度学习模型能够从大规模数据集中自动学习有效特征，无需人工干预。这不仅大幅降低了调参复杂度，也让模型更能适应复杂的生物样品与成像任务。

* **强大的非线性建模能力**：传统算法多基于线性图像退化模型（[式 6.1](#图像退化模型)），不仅忽略了样品特异性信息，在遇到复杂畸变或噪声时也常常力不从心。然而，受噪声与模糊的影响，从采集图像中还原被测物体的结构，本质上是一个病态（ill-posed）且[非线性的问题](../bioimagingai-glossary/#非线性问题nonlinear-problem)（**病态问题指因退化造成信息缺失，同一观测图像可能对应多个合理解，难以唯一求逆**）。深度学习通过非线性的[激活函数（Activation Function）](../bioimagingai-glossary/#激活函数activation-function)（如 [ReLU](../bioimagingai-glossary/#relu)、[Sigmoid 函数](../bioimagingai-glossary/#sigmoid-函数sigmoid-function)）与分层网络结构来逼近图像数据中的复杂映射关系，因此能够更充分地建模图像的全局上下文，在严苛或非理想的成像条件下依然实现更精准的细节复原。这相当于拓展了现有硬件的使用边界，使原本受限于仪器性能的生物学难题变得触手可及。  

* **高效处理复杂场景**：深度学习模型通常在大规模数据集上训练，具备应对复杂场景（如同时受噪声与像差污染的图像&#91;[169](../bioimagingai-references/#ref-169)&#93;）及海量数据（如 GB 乃至 TB 级别的延时成像数据）的能力。模型一旦训练完成，即可自动适应采集参数相近的新输入数据，从而让大规模图像复原任务的效率得到质的飞跃。

随着深度学习模型持续演进，并与先进显微硬件及大数据集深度融合，它们有望进一步拓展生物成像与科学发现的边界。接下来，我们将逐一介绍深度学习方法在各类图像复原任务中的具体应用。

## 基于深度学习的图像复原技术

沿袭[第 6.1.2 节](#基于传统方法的图像复原)的分类框架，我们将基于 AI 的图像复原同样归为四大类。

### 去噪

传统去噪技术往往难以在消除噪声的同时完好保留精细结构&#91;[168](../bioimagingai-references/#ref-168), [170](../bioimagingai-references/#ref-170), [171](../bioimagingai-references/#ref-171)&#93;。相比之下，深度学习方法能够学会在噪声干扰下预测精细细节应有的样貌。这类方法大致可分为[监督学习（Supervised Learning）](../bioimagingai-glossary/#监督学习supervised-learning)和[自监督学习（Self-supervised learning）](../bioimagingai-glossary/#自监督学习self-supervised-learning)两类（[图 6.2](#去噪)）。关于不同学习范式的更多细节，请参阅[第 2 章](../bioimagingai-2-primer/)、[第 5 章](../bioimagingai-5-training-data/)和[第 9 章](../bioimagingai-9-train-models/)。

监督学习方法在训练时需要大量成对的含噪图像与干净图像数据。这类配对数据集可通过在采集时调节照明强度和/或曝光时间来获得：采用高照明强度或较长曝光时间时，可采得高信噪比的干净图像；反之则得到含噪图像。利用这些数据训练监督深度学习模型，便可建立从含噪图像到干净图像的映射关系。只要训练数据足够充分，模型就能对训练阶段未曾见过的含噪数据给出极高质量的复原结果。代表性的去噪网络包括基于 [U-Net](../bioimagingai-glossary/#u-net) 的 CARE&#91;[30](../bioimagingai-references/#ref-30)&#93; 以及基于注意力机制的 RCAN&#91;[167](../bioimagingai-references/#ref-167)&#93;。然而，在某些显微成像场景（如活细胞成像）中，获取配对数据集往往十分困难。

自监督学习方法则无需成对的含噪与干净图像，仅凭含噪图像本身即可完成训练。它充分利用数据自身的内在结构，学会根据图像其他区域提供的线索来预测局部内容。典型的自监督方法包括 Noise2Void（[N2V](../bioimagingai-glossary/#n2vnoise2void)）&#91;[34](../bioimagingai-references/#ref-34)&#93;和 Noise2Self（[N2S](../bioimagingai-glossary/#n2snoise2self)）&#91;[172](../bioimagingai-references/#ref-172)&#93;。N2V 与 N2S 的核心思想在于：干净图像中的像素之间往往存在高度相关性——相邻像素通常形态相似，遵循可预测的规律，例如邻近像素在图像纹理（Texture）上可能呈现平滑的渐变；而许多噪声源在空间上却互不相关，在较大区域内尤其如此。因此，只要设计合理的机制，就能将噪声与真实信号有效分离开来。具体而言，N2V 会在输入的含噪图像中随机遮蔽部分像素，然后训练网络利用周围的含噪像素来预测被遮蔽像素的数值；N2S 则不对整幅含噪图像做遮蔽处理，而是利用局部图像块（Patches），训练网络根据邻近像素来预测含噪像素的值。尽管自监督方法颇为实用，但当样品结构或噪声分布较为复杂时，其效果往往仍逊于监督学习方法。不过，在难以甚至无法获取“含噪-干净”配对图像的情况下，这类方法依然极具价值。

Noise2Noise（[N2N](../bioimagingai-glossary/#n2nnoise2noise)）&#91;[57](../bioimagingai-references/#ref-57)&#93;代表了另一种自监督训练思路。它使用两幅含噪图像（A 和 B）来训练模型，且这两幅图像包含相同的底层干净信号。本质上，网络学习的是将含噪图像 A 映射到含噪图像 B；由于两者在噪声之下共享同一份干净信号，网络最终就能学会恢复出潜在的干净图像。这种方法仍然依赖成对数据提供监督，只不过监督信号来自另一幅含噪图像，而非传统的干净图像。

![图 6.2](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/image2_white.png)

**图 6.2：** **不同的显微图像去噪方法。** (a) 监督去噪方法&#91;[30](../bioimagingai-references/#ref-30), [167](../bioimagingai-references/#ref-167)&#93;利用成对的含噪图像与高信噪比图像来训练神经网络。(b) 在自监督方法&#91;[34](../bioimagingai-references/#ref-34), [172](../bioimagingai-references/#ref-172)&#93;中，训练时会遮蔽图像中的部分像素——即黄色和红色子区域中的盲点（blind spots）或黑色像素——从而不再需要显式的高信噪比图像。(c) Noise2Noise 网络&#91;[57](../bioimagingai-references/#ref-57)&#93;则是另一种形式的监督训练，它利用同一底层样品的一组含噪图像来训练网络。

### 反卷积

长期以来，反卷积一直高度依赖 Richardson-Lucy 等迭代算法。近年来，深度学习的发展为这一任务带来了颠覆性变革：它不仅运算速度极快，在部分情况下还能给出比传统方法更精确的预测结果&#91;[27](../bioimagingai-references/#ref-27)&#93;。基于深度学习的反卷积方法可分为两大类：纯数据驱动学习与物理信息引导学习（Physics-informed learning）（[图 6.3](#反卷积)）。

在数据驱动方法中，训练流程与监督去噪类似：输入是低质量的模糊原始图像，而高质量参考图像则可取自传统复原算法的结果（例如多视角联合反卷积结果或高信噪比反卷积结果）。CARE、RCAN 以及 DenseDeconNet&#91;[156](../bioimagingai-references/#ref-156)&#93; 等模型均可用于反卷积任务。模型一旦训练完成，这种数据驱动的反卷积通常比传统算法快得多。然而，此类方法属于内容感知型，高度依赖高质量的配对训练数据——这种依赖性可能会引入伪影，并制约网络的泛化能力。

物理信息引导方法则将先验领域知识——例如显微镜的 PSF 与成像物理模型——嵌入网络架构（Network Architecture）或损失函数（Loss Function）之中。例如，Richardson-Lucy 网络（RLN）&#91;[27](../bioimagingai-references/#ref-27)&#93; 将 Richardson-Lucy 迭代过程嵌入卷积神经网络，构建出一种兼具经典物理知识与数据驱动深度学习优势的混合架构；MultiWienerNet 则将多个可微[维纳滤波器（Wiener Filter）](../bioimagingai-glossary/#维纳滤波wiener-filter)与卷积神经网络相结合，充分借助系统空间变化点扩散函数（spatially varying PSF）的先验知识来快速完成二维与三维图像重建，在空间变化反卷积任务上取得了优异表现&#91;[28](../bioimagingai-references/#ref-28)&#93;。此外，物理信息引导方法还能借助光学模型生成的合成数据来减少对实验训练数据的需求，同时提升模型的可解释性与可靠性。

![图 6.3](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/image3_white.png)

**图 6.3：** **基于深度学习的显微图像反卷积方法对比。** (a) 基于数据驱动的反卷积方法&#91;[156](../bioimagingai-references/#ref-156), [30](../bioimagingai-references/#ref-30)&#93;，仅使用大量成对的原始数据与真值（Ground Truth, GT，例如多视角数据的联合反卷积结果）来训练神经网络。(b) 物理信息引导反卷积&#91;[27](../bioimagingai-references/#ref-27), [28](../bioimagingai-references/#ref-28)&#93;，不仅利用配对数据集进行训练，还融入了物理先验知识，例如将图像形成函数嵌入损失函数中，和/或在网络架构中引入 Richardson-Lucy 框架或维纳滤波。

### 像差校正

像差校正主要针对由光学畸变引起的图像退化，其成因往往在于生物样品内部折射率失配或光学系统自身瑕疵。这类像差会显著劣化成像质量，在厚样品或强散射样品中尤为突出。近年来，深度学习为替代传统 AO 提供了强有力的新途径，既能实现显式的波前估计，也能直接预测出像差受到抑制的更清晰图像（[图 6.4](#像差校正)）。

早期的探索聚焦于利用 AI 估计畸变波前，随后再借助硬件（如可变形镜或空间光调制器）进行显式波前校正，从而获得清晰图像。由于波前像差可以分解为一系列[泽尼克多项式（Zernike Polynomials）](../bioimagingai-glossary/#泽尼克模式zernike-modes)的叠加，波前估计问题便转化为推断不同泽尼克多项式的幅值&#91;[173](../bioimagingai-references/#ref-173)&#93;。这类策略将传统 AO 与人工智能的优势结合起来&#91;[174](../bioimagingai-references/#ref-174), [175](../bioimagingai-references/#ref-175), [176](../bioimagingai-references/#ref-176)&#93;。顺着反卷积的思路，研究人员也尝试用深度学习直接预测畸变波前或模糊核（即含像差 PSF），再将其结合到后续的反卷积后处理算法中，实现图像复原&#91;[177](../bioimagingai-references/#ref-177), [178](../bioimagingai-references/#ref-178)&#93;。

与显式波前预测不同，另一类研究直接利用成对的“含像差图像-已校正图像”来训练神经网络&#91;[179](../bioimagingai-references/#ref-179), [180](../bioimagingai-references/#ref-180)&#93;。这类模型旨在直接学习含像差图像与校正图像之间的映射关系，使像差校正成为一个纯粹的计算后处理步骤。由于省去了基于硬件的波前传感或校正装置，该方法在众多显微成像应用中显得更加实用且易于推广。更近一步，研究人员还开发出了能够在荧光显微成像中同步完成去噪与像差校正的统一深度学习框架&#91;[169](../bioimagingai-references/#ref-169)&#93;。通过在一个模型中同时解决噪声与像差两大难题，该方案在输出高质量结果的同时大幅简化了图像复原流程，充分展现出多任务模型在优化显微成像工作流方面的潜力。

![图 6.4](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/image4_white.png)

**图 6.4：** **基于深度学习的显微图像像差校正方法对比。** (a) 该方法让网络学习畸变波前，并以泽尼克系数（Zernike coefficients）的稀疏表征（Sparse representation）来描述&#91;[174](../bioimagingai-references/#ref-174), [175](../bioimagingai-references/#ref-175), [176](../bioimagingai-references/#ref-176)&#93;。训练好的网络随后用于预测新数据集的波前畸变（以泽尼克系数表示），再由自适应光学（AO）系统（如可变形镜）执行硬件校正。(b) 该方法配置网络以学习含像差的点扩散函数（PSF）&#91;[177](../bioimagingai-references/#ref-177), [178](../bioimagingai-references/#ref-178)&#93;。训练好的网络用于预测新数据集对应的含像差 PSF，随后以预测得到的 PSF 执行第二步图像反卷积，从而去除原始图像中的像差。(c) 该方法让神经网络直接学习含像差图像与已校正图像之间的映射关系，以执行后处理像差校正&#91;[179](../bioimagingai-references/#ref-179), [180](../bioimagingai-references/#ref-180)&#93;。训练好的网络可直接预测新数据集对应的像差校正后的图像。

### 分辨率增强

光学显微成像的空间分辨率从根本上受限于光的衍射，这一物理极限由阿贝定律（Abbe’s law）所描述。深度学习方法能够根据输入的低分辨率数据，学习并预测更高分辨率图像的可能样貌（[图 6.5](#分辨率增强)）。这类方法借助人工神经网络，从低分辨率（LR）荧光图像中推断高分辨率（HR）细节，无需依赖超分辨显微镜即可获得更清晰的图像。跨模态超分辨（CMSR）是一类利用不同成像模态信息来提升分辨率的技术，通过训练 CNN 和 GAN 等模型来学习不同模态之间的映射关系。例如，研究人员可以利用超分辨图像（如 STED 图像）来增强受衍射极限限制的图像（如共聚焦图像）&#91;[181](../bioimagingai-references/#ref-181)&#93;，或者利用基于膨胀显微术（Expansion microscopy）数据训练的模型，直接从衍射极限图像预测超分辨结果。此外，基于傅里叶变换的方法（例如 DFCAN&#91;[168](../bioimagingai-references/#ref-168)&#93;）利用不同特征在傅里叶域中的频率成分差异，使网络能够高效地学习高频信息的分层表征（Hierarchical representations）。尽管这类方法功能强大，但必须指出的是，它们至多只能给出基于学习的预测，而无法真正找回低分辨率输入数据中本就不存在的更高分辨率信息。

另一类分辨率增强任务是从模糊的轴向视图中预测出各向同性分辨率。绝大多数荧光显微成像技术——包括大多数宽场、共聚焦和光片显微镜——都存在横向与轴向分辨率不匹配的问题（即分辨率各向异性），这会严重影响三维图像的质量、重建效果与后续分析。深度学习模型可以借助分辨率更高的横向视图以及各向异性 PSF 的先验知识，学习预测并填补 z 方向上缺失的信息，从而使整幅图像的分辨率更加均匀&#91;[182](../bioimagingai-references/#ref-182), [183](../bioimagingai-references/#ref-183)&#93;。

![图 6.5](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/image5_white.png)

**图 6.5：** **利用跨域网络实现分辨率增强的示意图。** (a) 跨模态超分辨&#91;[167](../bioimagingai-references/#ref-167), [181](../bioimagingai-references/#ref-181)&#93;。上排：该方法以受衍射极限限制的数据（如共聚焦显微数据）作为输入，以超分辨数据（如 STED 显微数据或膨胀显微术数据）作为真值。通过利用配对数据集训练神经网络，并依据网络输出与真值之间的损失更新网络参数，从而实现从低分辨率域到高分辨率域的映射。下排：类似的跨模态学习同样可以以膨胀显微术数据作为真值来实现。红色和黄色箭头标出了复原过程在横向切片与轴向切片上带来的画质改善。所谓“数字膨胀（digital expansion）”，是指基于膨胀显微术真值所实现的超分辨预测。(b) 轴向分辨率增强&#91;[182](../bioimagingai-references/#ref-182), [183](../bioimagingai-references/#ref-183)&#93;。该方法采用由低分辨率轴向切片（有时由高分辨率横向视图合成&#91;[30](../bioimagingai-references/#ref-30)&#93;）与高分辨率横向切片组成的数据集，运用单步&#91;[182](../bioimagingai-references/#ref-182)&#93;或两步&#91;[183](../bioimagingai-references/#ref-183)&#93;框架来学习从低分辨率域到高分辨率域的映射关系，进而提升荧光显微三维图像栈（3D stack）数据的轴向分辨率。

## 图像复原实用指南

对于初次接触深度学习图像复原的研究人员而言，要成功应用这些技术，既需要充分的前期准备，也需要对基本概念有清晰的理解。这里，我们将从数据准备到模型部署，简要介绍入门所需的实用指南。关于使用 RCAN 开展不同图像复原任务（即去噪、反卷积、像差校正与分辨率增强）的分步操作手册，请参阅[附录 A](../bioimagingai-6-image-restoration-appendix/)。

### 数据集准备的注意事项

**显微镜兼容性**：确保图像均在一致的成像参数设置（如曝光时间、放大倍率）下采集。常见的数据来源包括共聚焦、宽场、光片或超分辨显微镜。

**配对数据与非配对数据**：监督学习需要成对数据（“低质量-高质量”图像对）；相比之下，非配对数据通常用于自监督方法（例如 Noise2Noise）。对于无监督方法（Unsupervised Learning），收集不同退化条件（如不同噪声水平）下的图像，有助于提升模型在各种条件下的泛化能力。

**训练数据规模**：根据所采集数据的尺寸，建议起步至少准备数十组 128×128（二维）或 128×128×128（三维）的数据集。通过旋转、翻转以及注入噪声等数据增强（Data Augmentation）手段，可以有效扩充训练数据集（数据集准备的详细信息请参见[第 5 章](../bioimagingai-5-training-data/)）。

### 选择网络架构

在执行图像复原时，网络架构的选择往往起着重要作用（另请参见[第 4 章](../bioimagingai-4-architectures/)）。以下是该领域常用的几类架构：

* **卷积神经网络（CNNs）**：CNN 在捕捉图像空间特征方面极为高效，因此应用广泛。例如，你可以选用 U-Net&#91;[29](../bioimagingai-references/#ref-29)&#93;——这是一种最初为图像分割设计的经典 CNN 架构，但同样非常适合图像复原任务。

* **生成对抗网络（GANs）**：GAN 可用于图像生成或合成类任务（如分辨率增强），旨在从退化输入中生成逼真的高质量图像。GAN 由两个网络组成：生成器（负责生成图像）和判别器（负责评估生成图像的质量）。

* **自编码器（Autoencoders）**：这类无监督学习模型可用于去噪、图像修复（inpainting）与压缩等任务。自编码器由编码器和解码器构成，负责将输入数据映射至低维表征，随后再将其重建恢复。

选择成熟的网络架构（如 CARE、Noise2Void），甚至直接从预训练模型（Pre-trained models）出发，都有助于加快模型部署进度。关于如何查找现有工具，请参阅[第 8 章](../bioimagingai-8-existing-tools/)。

### 模型训练

当数据、硬件与软件环境准备就绪，并选定模型架构后，便可以着手训练模型了（参见[第 9 章](../bioimagingai-9-train-models/)）。训练过程的核心是将退化图像及其对应的高质量[真值（Ground Truth）](../bioimagingai-glossary/#真值ground-truth)输入模型，随后不断更新模型权重，以最小化复原图像与真值图像之间的差异。

**损失函数**：图像复原任务中常用的损失函数包括[均方误差（Mean Squared Error, MSE）](../bioimagingai-glossary/#均方误差mean-squared-error)、[结构相似性指数（Structural Similarity Index, SSIM）](../bioimagingai-glossary/#结构相似性指数structural-similarity-index-ssim)以及[感知损失（Perceptual Loss）](../bioimagingai-glossary/#感知损失perceptual-loss)，其中感知损失有助于更好地保留人眼视觉上至关重要的图像细节。

**优化方法**：在训练过程中，可以使用 Adam&#91;[110](../bioimagingai-references/#ref-110)&#93; 或[随机梯度下降（Stochastic Gradient Descent, SGD）](../bioimagingai-glossary/#随机梯度下降stochastic-gradient-descent-sgd)等优化器（Optimizer）来更新模型参数。

深度学习模型的训练可能耗时较长，具体取决于数据集规模、模型复杂度以及所使用的硬件条件。你可以采用早停法（Early stopping）&#91;[184](../bioimagingai-references/#ref-184)&#93;等技术来避免[过拟合（Overfitting）](../bioimagingai-glossary/#过拟合overfitting)，并确保模型在最佳的训练轮次（Epoch）下完成训练&#91;[185](../bioimagingai-references/#ref-185), [186](../bioimagingai-references/#ref-186)&#93;。

### 验证与部署

模型训练完成后，性能评估是不可或缺的一环（参见[第 10 章](../bioimagingai-10-output-quality/)）。这可以通过在一个未参与训练的独立[测试集（Test Set）](../bioimagingai-glossary/#测试数据test-data)上进行测试来实现。关于不同数据集如何用于模型训练与评估，请参阅[第 5 章](../bioimagingai-5-training-data/)。

图像复原常用的评估指标包括峰值信噪比（PSNR）、SSIM 以及视觉质量评估。这些指标有助于判断复原图像在画质与结构上与真值的接近程度。此外，还应开展生物学验证（例如专家评估、与其他技术进行交叉验证，或通过重复实验评估不确定性），以确保复原图像中不含伪影。

如果初步结果不够理想，你可能需要对模型进行微调（Fine-tuning）。具体措施包括：调整模型架构（例如增加网络层数或改变滤波器数量）、更换不同的损失函数，以及微调学习率（Learning Rate）等超参数（Hyperparameters）（参见[第 9 章](../bioimagingai-9-train-models/)）。

模型完成训练和评估之后，下一步便是部署。根据具体应用场景，你可以将其部署用于实时图像复原，或将其集成到更完整的图像处理流水线中。

## 局限性与未来展望

人工智能融入荧光显微图像复原，为生物学发现开辟了新的途径。然而，随着这一领域不断演进，我们仍须审慎应对其中的关键挑战与机遇。下文将概述主要的失效模式、注意事项以及新兴趋势——包括 [Transformer 模型](../bioimagingai-glossary/#transformer-模型transformer-models)与大模型的作用——以期为未来研究提供参考。

### 基于 AI 的图像复原的注意事项

尽管 AI 在荧光图像复原领域取得了长足进步，研究者仍须警惕其固有的失效模式。一个潜在问题是过拟合，即模型过度局限于训练数据，难以泛化到未曾见过的数据上。这会导致模型在处理与训练集存在差异的图像时，复原性能大幅下降。

此外，精细细节丢失&#91;[168](../bioimagingai-references/#ref-168), [187](../bioimagingai-references/#ref-187)&#93;与伪影生成&#91;[143](../bioimagingai-references/#ref-143), [188](../bioimagingai-references/#ref-188)&#93;依然是令人担忧的问题。复原后的图像可能会出现模糊、纹理失真或虚假伪影&#91;[189](../bioimagingai-references/#ref-189)&#93;，在高分辨率区域或试图复原复杂难辨的特征（如密集重叠结构&#91;[190](../bioimagingai-references/#ref-190)&#93;或重度退化结构&#91;[169](../bioimagingai-references/#ref-169)&#93;）时尤为明显。例如，在利用 RCAN 进行共聚焦到 STED 显微图像的复原时，STED 图像中清晰可见的部分微管在 RCAN 结果中依然无法分辨；此外，RCAN 对核孔的预测结果在孔位分布上也与 STED 真值存在细微差异&#91;[167](../bioimagingai-references/#ref-167)&#93;。在使用 CARE 对果蝇翅（fly wing）图像数据进行去噪时，多个独立训练的模型给出了明显不同的结果&#91;[30](../bioimagingai-references/#ref-30)&#93;。在去噪过程中，恢复局部细节与增强全局平滑之间也可能发生冲突&#91;[191](../bioimagingai-references/#ref-191), [192](../bioimagingai-references/#ref-192)&#93;。由于 AI 无法实现对语义信息的全局理解，在进行涉及分块（tiling）操作的大规模数据处理时，可能会产生拼接伪影（stitching artifacts）&#91;[193](../bioimagingai-references/#ref-193)&#93;，造成亮度、几何形态和纹理的不一致。这些伪影未必总是显而易见，却可能显著干扰后续的分析与解读。确保算法在不同数据集与成像条件下均具备良好的鲁棒性，是最大限度减少此类问题的关键。

深度学习模型往往以“黑箱”方式运行。这意味着尽管模型能够生成有用的预测结果，但其推理依据却难以被人类直接理解。这种透明度和可解释性的缺失，使得研究者可能并不清楚图像中的特定特征究竟是如何以及为何以某种方式被复原出来的。这一问题会削弱人们对模型结果的信任，进而限制其在关键应用场景中的接受度。

基于 AI 的图像复原技术高度依赖训练数据的质量。对于荧光图像而言，获取高质量的真值数据极具挑战性，在使用高度特异性的成像条件或对稀有生物样品进行成像时更是如此。由此导致的数据可及性与多样性局限，会制约模型向多样化数据集泛化的能力。

深度学习模型通常计算开销高昂，在训练与[推理（Inference）](../bioimagingai-glossary/#推理inference)阶段均需要强大的硬件支持。对于计算资源有限的研究实验室或机构而言，这可能构成一道显著障碍。研究者在规划基于 AI 的图像复原项目时，必须充分考量这些限制，并在模型复杂度、数据可及性与算力需求之间做好权衡。

### 未来展望

随着迁移学习与自监督学习技术的不断进步，AI 模型有望变得更为高效，所需的标注数据与计算资源也将随之减少。随着数据集规模日益扩大、类型愈发多元，模型对高度专用真值数据的依赖将逐步降低。此外，将 AI 与显微成像平台实现实时集成，将增强系统即时处理图像的能力，为研究者提供实时反馈，从而赋能活细胞与活体组织的动态成像。

新一代 AI 方法也将持续涌现。Transformer 模型与大规模模型已在自然语言处理和计算机视觉（Computer Vision）等其他领域展现出非凡成就。以善于捕捉长距离依赖关系和全局上下文著称的 Transformer 架构，有望通过更妥善地处理复杂的大尺度图像结构，显著改善图像复原任务的效果。而在海量数据集上训练而成的大模型，更有可能带来更卓越的性能，能够跨越不同成像模态与复原任务实现泛化。随着计算资源持续拓展以及更加精妙的模型不断问世，我们有理由期待这些方法进一步推高图像复原的边界，实现更为精细的细节呈现与更为精准的图像重建。

总而言之，人工智能在荧光显微图像复原领域的未来充满光明。尽管可解释性、数据质量、过拟合以及算力需求等挑战犹存，但伴随着新架构与新训练技术的涌现，这一领域正蓄势待发，即将迎来快速跃升。
