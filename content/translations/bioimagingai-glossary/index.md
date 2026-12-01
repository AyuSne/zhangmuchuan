---
title: "显微成像中的 AI：术语表"
date: 2026-12-01
description: "《AI in Microscopy: A BioImaging Guide》中文译文：术语表。"
tags: ["人工智能", "显微成像", "生物成像"]
series: ["显微成像中的 AI：生物成像指南"]
series_weight: 12
draft: false
---

> 原文：[AI in Microscopy: A BioImaging Guide — Glossary](https://bioimagingai.janelia.org/glossary.html)；原作者：Teng-Leong Chew、Rachel M. Lee、Owen F. Puls（原书主编）；原文版本：[d098002d40e8b8924ba52f82d82bea2c6cf7f0f0](https://github.com/aicjanelia/BioImagingAI/tree/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0)；译文日期：2026-12-01。
>
> 中文翻译及本站适配为对原作的修改；原书版权和 BSD 3-Clause 完整许可见[系列欢迎页](../bioimagingai-welcome/#版权与原始许可证)。第三方插图不自动适用原书许可。


## 事后分析（A-posteriori Analysis）

指在完整数据集采集并存储完毕之后，再对图像进行处理的分析方式。

## AI 智能体（AI Agent）

AI 智能体将模型扩展为能够执行行动（如运行代码、调用 API、控制硬件）、观察执行结果并不断迭代调整策略的系统。从核心机制来看，AI 智能体是以语言模型为基础构建的闭环系统：它首先观察当前状态（如图像、数据集或报错信息），随后推理下一步应当采取的举措，再通过调用工具或执行代码付诸行动，并观察行动结果——如此循环往复，直至完成任务。正是这种“观察—推理—行动”的循环，使智能体区别于普通的聊天机器人。

## 像差（Aberration）

由光路瑕疵或样品内部折射率变化引起的光波前畸变。像差会使光线发生弥散，导致成像比理想的衍射极限图像更加模糊。

## 激活函数（Activation Function）

激活函数是用于计算[节点](../bioimagingai-glossary/#神经网络单元neural-network-unit)输出的数学公式。这类函数具有[非线性](../bioimagingai-glossary/#非线性nonlinear)特性，从而赋予网络解决复杂非平凡问题的能力。之所以称为“激活”函数，是因为其输出决定了网络中每个节点被“激活”的程度，这正类似于生物神经元的激活方式。

## 激活值（Activations）

[神经网络单元](../bioimagingai-glossary/#神经网络单元neural-network-unit)中各元素的数值，通常特指[激活函数](../bioimagingai-glossary/#激活函数activation-function)的输出值。

## 自适应光学（Adaptive Optics）

一种能够检测光波前畸变并将其抵消的技术，从而抑制[光学像差](../bioimagingai-glossary/#像差aberration)，提升成像清晰度。

## 智能体工作流（Agentic Workflow）

智能体工作流是由人工设计的工具调用序列，其中包含开发者指定的决策点。例如，开发者可能会这样定义流程：“先调用分割工具；如果计数超过 100，则切换至算法 B。”这类工作流行之有效，但较为僵化：每一个决策点都必须事先预见并设定好。

## 人工智能（Artificial Intelligence）

人工智能（AI）是指能够执行通常需要人类智能才能完成的任务的计算系统。

## 归因图（Attribution Map）

一种逐像素展示输入各部分对模型输出贡献程度的图像。某些常用的归因图变体对已训练好的模型并不敏感，因此在采信前应先加以检验。

## 自编码器（Autoencoder）

一种用于学习无标签数据高效编码的[深度学习](../bioimagingai-glossary/#深度学习deep-learning)架构。自编码器会同时学习两个函数：编码函数将输入数据转换为编码表征，解码函数则从该编码表征中重建输入数据。它是更通用的[编码器-解码器](../bioimagingai-glossary/#编码器-解码器encoder-decoder)架构在无监督学习下的版本。

## 辅助变量（Auxiliary Variables）

辅助变量是在线性规划问题中引入的额外变量，用于简化数学推导、提高精度或处理缺失数据。例如，到目标边界的距离就是一种辅助变量。这类辅助变量或其他[形状描述符](../bioimagingai-glossary/#形状描述符shape-descriptors)可作为[损失函数](../bioimagingai-glossary/#损失函数loss-function)的组成部分。

## 平均精度（Average Precision）

平均精度（AP）用于综合概括不同置信度阈值下的精确率与召回率权衡表现。
只有当预测实例与[真值](../bioimagingai-glossary/#真值ground-truth)实例之间的[交并比（IoU）](../bioimagingai-glossary/#交并比iou)超过阈值 $x$ 时，该预测实例才会被计为[真阳性](../bioimagingai-glossary/#真阳性true-positives)：

$$
\text{AP}_x = \sum_{k} (R_k - R_{k-1})\, P_k
$$

其中 $P_k$ 和 $R_k$ 分别是按 IoU $\geq x$ 将预测结果与真值匹配后，在第 $k$ 个置信度阈值处的[精确率](../bioimagingai-glossary/#精确率precision)和[召回率](../bioimagingai-glossary/#召回率recall)。
$x$ 越高，对定位精度的要求就越严格。

## 反向传播（Backpropagation）

一种计算方法，用于确定[神经网络](../bioimagingai-glossary/#神经网络neural-network)中每个参数的微小变化会如何影响[损失函数](../bioimagingai-glossary/#损失函数loss-function)所度量的误差。它从误差出发，沿网络各层反向应用微积分中的链式法则进行计算。反向传播本身并不会改变网络参数，而是由[梯度下降](../bioimagingai-glossary/#梯度下降gradient-descent)利用其算出的数值来调整参数，从而使误差减小。

## 均衡数据集（Balanced Dataset）

在均衡数据集中，各类别或各类型的数据在[训练数据](../bioimagingai-glossary/#训练数据training-data)中占有相同的比例。而在不均衡数据集中，模型可能会偏向于样本数量更多的类别。

## 批次（Batch）

在同一时间被集中处理的一小批数据。例如，在训练机器学习模型时，一个批次就是一次送入模型进行学习的样本组。分批处理通常用于提高计算流程的效率。

## 批次效应（Batch Effects）

样本组之间由于制备、操作处理、图像采集或数据预处理等环节产生的系统性技术差异，而非源于所研究的生物学变量。

## 贝叶斯优化（Bayesian Optimization）

一种用于[优化](../bioimagingai-glossary/#优化器optimizer)深度神经网络等黑盒函数的策略。它仅需少量示例点，即可构建作为目标函数概率表征的代理模型。

## 偏置向量（Bias Vector）

偏置向量是一组数值（层中每个[节点](../bioimagingai-glossary/#神经网络单元neural-network-unit)各对应一个值），在计算[激活函数](../bioimagingai-glossary/#激活函数activation-function)之前，会被加到该层的加权输入上。需要注意，这里的“偏置”纯属数学概念，与模型决策中可能存在的任何偏见无关。

## 二元交叉熵（Binary Cross-Entropy）

二元交叉熵（BCE）会根据模型在错误答案上的置信度高低来施加惩罚。BCE 要求模型输出能够被解释为概率——它追问的是“该像素是前景还是背景？”，并且对所有错分像素一视同仁，无论它们是位于细胞边界、处于孔洞内部，还是属于一个完全漏检的细胞。
对于[真值](../bioimagingai-glossary/#真值ground-truth)标签 $y_i \in \{0,1\}$ 与预测概率 $\hat{y}_i \in [0,1]$：

$$
\text{BCE} = -\frac{1}{N} \sum_{i=1}^{N} \bigl[ y_i \log(\hat{y}_i) + (1-y_i)\log(1-\hat{y}_i) \bigr]
$$

## 二值分割（Binary Segmentation）

一种[图像分割](../bioimagingai-glossary/#分割掩膜segmentation-mask)任务，将每个像素划分为两个类别之一——通常为“前景”（如细胞）或“背景”。其输出是一幅二值掩膜，用于将目标对象（赋值为 1）与背景（赋值为 0）区分开来。

## Boosting 算法（Boosting Algorithm）

Boosting 算法（提升算法）是一种[集成模型](../bioimagingai-glossary/#集成模型ensemble)方法，它通过按顺序逐一训练多个简单分类器（通常是小型[决策树](../bioimagingai-glossary/#决策树decision-tree)），让后一个模型修正前序模型留下的错误，从而构建出一个强分类器。

## 边界区域（Bounding Region）

在图像中围绕目标对象绘制的几何图形（通常为矩形框），用于标示其空间范围。

## 内容感知图像复原（CARE）

内容感知图像复原（Content-aware Image Restoration，CARE）是一种基于[深度学习](../bioimagingai-glossary/#深度学习deep-learning)的[图像复原](../bioimagingai-glossary/#图像复原image-restoration)方法，利用与图像内容相关的特有特征来增强退化图像的质量。更多信息参见 [https://github.com/CSBDeep/CSBDeep](https://github.com/CSBDeep/CSBDeep)。

## 模型容量（Capacity）

模型容量反映了神经网络能够存储多少信息，对应于网络拟合任意函数的能力。

## 质心坐标（Centroid Coordinate）

目标对象的几何中心点坐标，常作为一种简洁的方式来描述其在图像中的位置。

## 通道注意力（Channel Attention）

采用通道注意力机制的网络会为输入中的每个通道分别赋予权重，从而使网络能够学习各个通道的重要性。

## 通道（Channels）

在自然彩色图像中，通常有红、绿、蓝三个通道；而在显微图像中，通道数可指成像时所使用的荧光标记数量或成像设置。这一术语在神经网络中的用法与之相似，指的是图像中所包含的层数。这些通道可由卷积操作生成，使图像拥有数百个分别对应所用滤波器的通道。

## 类别（Class）

类别用于描述图像、像素或目标所属的组别或分类，既包括区分“对照组”或“突变组”等数据集类型，也包括区分“前景”和“背景”像素。

## 类别标签（Class Label）

从预定义类别列表中选取的描述性名称，分配给检测到的目标或事件以说明其身份。

## 分类（Classification）

根据测量得到的特征，将数据点归入一组预定义类别之一的过程。

## 聚类（Clustering）

聚类根据数据内部的相似性或分布模式，将数据集中的无标签数据点划分为不同群组。

## 编程智能体（Coding Agent）

编程智能体是直接运行在开发环境中的 [AI](../bioimagingai-glossary/#人工智能artificial-intelligence) 系统，能够访问终端、文件系统和网页浏览器。这些智能体的能力远远超越了早期只能给出代码片段建议的 [LLM](../bioimagingai-glossary/#大语言模型llm) 助手。

## 计算机视觉（Computer Vision）

计算机科学的一个分支领域，研究计算机如何从图像中提取信息。它通常涉及图像中的[目标检测](../bioimagingai-glossary/#目标检测object-detection)，也可能涵盖对图像和/或目标的[分类](../bioimagingai-glossary/#分类classification)。

## 计算集群（Computing Cluster）

计算集群将多台独立的计算机（节点）接入高速网络，使它们协同构成一台算力更强的计算机。

## 置信度分数（Confidence Score）

一个通常介于 0 到 1 之间的连续数值，反映模型对给定预测结果的把握程度。与编码目标内部位置等几何信息的[距离变换](../bioimagingai-glossary/#距离变换distance-transform)不同，置信度分数表达的是模型认为预测结果正确的信念——例如，某像素属于前景[类别](../bioimagingai-glossary/#类别class)，或在[目标检测](../bioimagingai-glossary/#目标检测object-detection)中检出的目标识别正确。置信度分数适合用于筛选预测结果（如丢弃低置信度检出），但高置信度分数并不能保证预测正确，尤其是当模型校准不良时。

## 上下文窗口（Context Window）

上下文窗口是指模型一次能够考虑的最大输入长度。增大上下文窗口可以让模型将更多信息纳入输出之中。

## 对比损失（Contrastive Loss）

对比[损失函数](../bioimagingai-glossary/#损失函数loss-function)旨在最小化相似输入样本对之间的距离，同时最大化不相似输入样本对之间的距离。

## 卷积（Convolution）

一种数学运算过程：将[卷积核](../bioimagingai-glossary/#卷积核kernel)（小型矩阵）在输入数据（如图像）上滑动，以计算[特征图](../bioimagingai-glossary/#特征向量feature-vector)，从而突出边缘或纹理等局部模式。

## 卷积神经网络（Convolutional Neural Networks, CNNs）

一种[深度学习](../bioimagingai-glossary/#深度学习deep-learning)架构，通过应用[卷积](../bioimagingai-glossary/#卷积convolution)从图像中自动学习特征，用于[分类](../bioimagingai-glossary/#分类classification)与[检测](../bioimagingai-glossary/#目标检测object-detection)等计算机视觉任务。

## 坐标变换（Coordinate transformation）

将一个点的位置从一种坐标系换算到另一种坐标系的数学过程。例如，只要知道图像裁剪时裁去了多少像素，就可以计算出裁剪后图像中的像素在原始图像中的位置。

## 细胞形态特征谱（Cytoprofile）

用于描述生物细胞表型的数值[特征向量](../bioimagingai-glossary/#特征向量feature-vector)，由从显微图像中提取的形状、光强与纹理等测量指标构成。

## 数据增强（Data Augmentation）

一种在训练前通过施加旋转、翻转或亮度调整等变换，人为提升数据集多样性的策略，有助于改善模型的鲁棒性与泛化能力。

## 数据泄漏（Data Leakage）

来自[验证](../bioimagingai-glossary/#验证数据validation-data)或[测试](../bioimagingai-glossary/#测试数据test-data)样本的信息影响了模型的训练或选择过程，这通常是由于相关联的样本、重复数据或预处理统计量跨越了数据集划分边界所致。

## 数据加载器（Data Loader）

数据加载器是连接原始[训练数据](../bioimagingai-glossary/#训练数据training-data)文件与训练流水线的软件组件，能够管理[分批](../bioimagingai-glossary/#批次batch)等任务，并将样本高效地送入模型。

## 数据溯源（Data Provenance）

记录数据集中每个文件如何产生及由何种操作生成的信息，由此构成一张图谱：其中每个文件是一个节点，每个处理步骤则是一条回溯至其源文件的有向边。采集是第一个节点，保存着生成原始图像的样品、仪器及设置信息；后续节点涵盖各处理步骤及其顺序与参数，包含生成者（标注者、模型或脚本）与审核情况的训练目标，以及样本向各数据集划分的分配结果。正是数据溯源，使得研究结果能够追溯回原始数据、得以修正并实现复现。

## 决策树（Decision Tree）

决策树是一种形似流程图的模型，通过一系列条件步骤做出简单的“是/否”判断。最顶端的根节点首先将整个数据集划分为两组，随后内部节点与分支通过条件提问继续拆分数据，最终终止于给出答案、[类别](../bioimagingai-glossary/#类别class)或预测结果的叶节点。

## 反卷积（Deconvolution）

一种通过数学运算部分逆转显微镜 [PSF](../bioimagingai-glossary/#点扩散函数psf) 所致模糊效应的方法；若操作得当，可在原始图像数据的基础上提升对比度与分辨率。

## 深度学习（Deep Learning）

深度学习是[机器学习](../bioimagingai-glossary/#机器学习machine-learning)的一种类型，利用多层[神经网络](../bioimagingai-glossary/#神经网络neural-network)来执行任务。“深度”一词指的是网络中堆叠了大量网络层。

## 去噪（Denoising）

去噪是指从图像或数据集中去除多余噪声或畸变的过程，其目标是在去噪的同时保留底层真实信号。

## 检测（Detection）

检测旨在确定目标所在的位置，而不必勾勒其完整形状。相比于完整的[分割](../bioimagingai-glossary/#分割掩膜segmentation-mask)，这只需要更简单的标注（如点或边界框）。

## 可微函数（Differentiable Function）

可微函数是指在其定义域内的每一点上都存在导数的函数。

## 降维（Dimensionality Reduction）

将处于高维空间中的数据集压缩至低维表征，同时尽可能保留高维数据原有的重要信息与底层属性。

## 距离变换（Distance Transform）

一种变换操作，为每个前景像素赋予一个数值，表示其到最近背景像素或目标边界的距离，从而生成一幅在目标中心达到峰值、在边缘降至零的图像。在[实例分割](../bioimagingai-glossary/#实例分割instance-segmentation)中，距离变换常用于帮助分离相互接触或重叠的目标——例如，既可作为模型在训练时学习回归的目标，也可作为基于分水岭的后处理输入，将[二值掩膜](../bioimagingai-glossary/#二值分割binary-segmentation)拆分为独立的个体实例。

## 域随机化（Domain Randomization）

在使用仿真或合成[训练数据](../bioimagingai-glossary/#训练数据training-data)时，域随机化会对合成数据集中的背景、光照、形状或纹理施加随机且夸张的变化。这一策略有助于模型学习域不变特征，通常用于预训练[神经网络](../bioimagingai-glossary/#神经网络neural-network)或实现从仿真到现实的迁移。

## 域偏移（Domain Shift）

当模型在一类数据上完成训练和测试，但随后被应用于分布相关却有所不同的数据时，就会发生域偏移。在显微成像中，一个典型例子是用某一台显微镜的数据训练模型，然后将其应用于另一套系统或成像技术采集的数据。

## 下采样（Downsampling）

下采样是一种降低输入数据采样密度的技术。对于图像而言，这意味着减少像素数量，从而降低图像分辨率。

## 效应量（Effect Size）

衡量某种表型有多“强”，或者在数学上有多大可能将给定群体与对照群体区分开来。

## 嵌入空间（Embedding Space）

模型用来描述其输入的一组组数值列表（嵌入）所构成的空间，也称为潜空间或潜在特征空间。

## 编码器-解码器（Encoder-Decoder）

编码器-解码器架构是指包含两个部分的神经网络。网络中的“编码器”组件由一系列层构成，将输入映射为抽象表征；第二个“解码器”组件则经过训练，从该抽象表征中重建输入数据。此类架构能够学习高效表征输入数据的方式，常用于[降维](../bioimagingai-glossary/#降维dimensionality-reduction)。

## 端到端学习（End-to-end Learning）

一种[深度学习](../bioimagingai-glossary/#深度学习deep-learning)方法，在单一模型内对任务的各个阶段（如目标定位与识别）进行联合优化，而非将其作为彼此独立的分步流程来处理。

## 集成模型（Ensemble）

一种[机器学习](../bioimagingai-glossary/#机器学习machine-learning)方法，通过结合多个独立模型的预测来产生单一结果，往往比任何单个模型都更加稳健。

## 训练轮次（Epoch）

在训练过程中完整遍历一遍整个[训练数据集](../bioimagingai-glossary/#训练数据training-data)的过程。

## 事件（Event）

随时间发生演变或状态跃迁的一组空间特征，在时间上具有明确的起点和终点。

## 事件检测（Event Detection）

通过算法识别系统中的时间变化或状态跃迁，这需要对跨时间维度的数据进行分析。

## F1 分数（F1 Score）

一种[分类](../bioimagingai-glossary/#分类classification)指标，给出[精确率](../bioimagingai-glossary/#精确率precision)与[召回率](../bioimagingai-glossary/#召回率recall)的[调和平均数](../bioimagingai-glossary/#调和平均数harmonic-mean)。该指标最初为二分类设计，但也可通过逐类计算 F1 分数的方式扩展至多分类任务。

$$
 \text{F1} = \frac{2\,\text{TP}}{2\,\text{TP}+\text{FP}+\text{FN}}
$$

该指标也称为 Dice 系数（DICE coefficient）。

## 假阴性（False Negatives）

在包含“阳性”和“阴性”两个[类别](../bioimagingai-glossary/#类别class)的场景中，模型需要将样本预测为其中一类。假阴性是指被错误预测为阴性、但实际为阳性的样本。例如，被分割方法漏掉的细胞就是一个假阴性：细胞实际存在（阳性），但分割结果为阴性。

## 假阳性（False Positives）

在包含“阳性”和“阴性”两个[类别](../bioimagingai-glossary/#类别class)的场景中，模型需要将样本预测为其中一类。假阳性是指被错误预测为阳性、但实际为阴性的样本。例如，分割结果中出现了一个图像中并不实际存在的细胞，这就是一次假阳性。

## 特征向量（Feature vector）

一组数值测量指标（如尺寸、形状、光强或纹理），共同为目标对象提供定量的描述。

## Fiji

一个预装了大量科学图像分析插件的图像处理平台。更多信息参见 [https://imagej.net/software/fiji/](https://imagej.net/software/fiji/)。

## 微调（Fine-tuning）

微调利用特定任务的[训练数据](../bioimagingai-glossary/#训练数据training-data)，将预训练模型适配到新任务上。在经典微调中，预训练模型的所有层都会被重新训练，其权重从原始训练中初始化，从而使用新数据继续训练完整模型。这种方法使模型能够更全面地适应新数据，同时保留预先学到的特征优势。

## 前向传播（Forward Pass）

输入数据按顺序逐层流经[神经网络](../bioimagingai-glossary/#神经网络neural-network)每一层的过程。最终层产生的结果即为输出，可用于与[真值](../bioimagingai-glossary/#真值ground-truth)进行比较。

## 基础模型（Foundation Model）

基础模型是在规模极其庞大且高度多样化的数据集上训练而成的模型。得益于[训练数据](../bioimagingai-glossary/#训练数据training-data)的这种多样性，基础模型可用于多种下游任务，或针对特定用途进行[微调](../bioimagingai-glossary/#微调fine-tuning)。

## 频域（Frequency Domain）

将图像表示为空间频率函数的形式，通过傅里叶变换将图像从空间域转换而来。

## 函数调用（Function Calling）

函数调用也称为工具使用（tool use），是指 [LLM](../bioimagingai-glossary/#大语言模型llm) 能够通过结构化接口调用外部工具、API 和软件，而不仅仅是生成纯文本的能力。

## 高斯过程（Gaussian Process）

常用于[贝叶斯优化](../bioimagingai-glossary/#贝叶斯优化bayesian-optimization)等[优化](../bioimagingai-glossary/#优化器optimizer)策略的代理模型。高斯过程是一种非参数模型，用于表示可能函数上的概率分布。在超参数搜索场景中，高斯过程基于某些[超参数](../bioimagingai-glossary/#超参数hyperparameters)来建模获得特定目标函数值的概率。

## 通用自主能力（General Agency）

通用自主能力让 [AI](../bioimagingai-glossary/#人工智能artificial-intelligence) 智能体能够调用终端、文件系统、API 与分析库等广泛能力，并由其自行决定每项任务应当采取的行动序列。智能体无需依赖预先编排的工作流，而是直接接收目标（例如“分割并统计该数据集中的细胞核”），自行推敲使用哪些工具、按何种顺序执行，并在出现错误时加以处理。

## 生成对抗网络（Generative Adversarial Networks, GANs）

一种[深度学习](../bioimagingai-glossary/#深度学习deep-learning)架构，其中生成器与判别器这两个[神经网络](../bioimagingai-glossary/#神经网络neural-network)在对抗过程中接受训练，使生成器能够通过学习欺骗判别器来生成逼真图像等合成数据。

## 生成模型（Generative Model）

一种经过训练、从可能输出的分布中抽取样本而非返回其均值的模型。对同一输入运行两次可能会给出两个不同的答案。与平滑的均值不同，每个样本都具有真实数据的纹理和对比度，但没有任何单个样本能代表整个分布。变分[自编码器](../bioimagingai-glossary/#自编码器autoencoder)、[生成对抗网络](../bioimagingai-glossary/#生成对抗网络generative-adversarial-networks-gans)、扩散模型和流匹配（flow matching）都是常见例子。

## 遗传算法（Genetic Algorithms）

一种受自然选择与遗传学原理启发的[优化](../bioimagingai-glossary/#优化器optimizer)方法。它从一组解（种群）出发，通过称为“交叉”的过程将这些解组合起来以产生新的解（子代）；在此过程中还可能发生随机变化或“变异”以引入多样性。经过交叉和变异后，选择步骤从父代和子代种群中挑出最佳解组成下一代。这一循环重复执行设定的代数，或直至达到预设目标或停止准则。

## 梯度下降（Gradient Descent）

梯度下降计算损失相对于每个权重的梯度，并将权重沿着梯度的负方向移动，从而降低在给定图像或数据点上计算出的损失。

## 真值（Ground Truth）

用于评估模型表现的准确数据。真值数据通常经过[人工标注](../bioimagingai-glossary/#人工标注manual-annotation)。具体数据类型会因任务和评估方式而异，例如[实例分割](../bioimagingai-glossary/#实例分割instance-segmentation)可能会与作为真值的目标计数或掩膜进行比较。

## 幻觉（Hallucinations）

模型生成的输出缺乏输入数据依据，其中可能包含虚假或具有误导性的信息。

## 调和平均数（Harmonic Mean）

一种平均值计算方式，等于数值个数除以各数值倒数之和。与算术平均数不同，调和平均数更接近待平均数中较小的一方，因此会对其中一个数值远低于另一数值的情况施加惩罚。这使其非常适合用于将[精确率](../bioimagingai-glossary/#精确率precision)和[召回率](../bioimagingai-glossary/#召回率recall)等两项指标合并为一个单一分数——只有当两项指标都表现出色时，该综合分数才会好看。

## 豪斯多夫距离（Hausdorff Distance）

豪斯多夫距离衡量两组边界点集在最坏情况位置上的相距程度。
对于边界点集 $A$ 和 $B$：

$$
d_H(A, B) = \max\!\left(\sup_{a \in A} \inf_{b \in B} d(a,b),\; \sup_{b \in B} \inf_{a \in A} d(a,b)\right)
$$

豪斯多夫距离较小意味着一条边界上的每个点在另一条边界上都有一个距离很近的对应点。

## 人机协同（Human-in-the-loop）

人机协同工作流利用经过人工纠正的模型预测结果来重新训练模型。这种迭代方式可用于监督模型输出并提高准确率。

## 超参数（Hyperparameters）

训练[机器学习](../bioimagingai-glossary/#机器学习machine-learning)模型时由用户选择的、影响训练过程或模型架构的选项（如学习率、批次大小、网络层数、训练损失等）称为超参数。这一术语用于将其与机器学习模型自身的参数（也称权重）区分开来。

## 图像分类（Image Classification）

一种计算机视觉任务，其中每幅图像都关联一个[类别](../bioimagingai-glossary/#类别class)，该任务的目标是正确预测出该类别。

## 图像复原（Image Restoration）

从受模糊、噪声或其他畸变污染的退化原始数据中，恢复清晰、高质量图像的过程。

## 图像翻译（Image Translation）

图像到图像翻译（又称风格迁移）是一种生成式人工智能技术，能够将输入图像转换为另一种图像的风格。在显微成像领域，这通常表现为利用神经网络，在同一视场下将一种成像模态的图像（例如明场图像）转换为另一种模态的图像（例如细胞核的 DAPI 染色图像）。

## 推理（Inference）

模型训练完成后，即可应用于未曾见过的新数据。将训练好的模型应用于这些新数据的过程称为推理。

## 实例分割（Instance Segmentation）

一种分割任务，不仅能将目标与背景分离，还能区分同一类别中的不同个体（例如将相互接触的细胞逐一分离出来）。

## 交并比（IoU）

IoU 是“Intersection over Union”的缩写，即交并比。它是一种常用的分割评估指标，计算方式为两个[分割掩膜](../bioimagingai-glossary/#分割掩膜segmentation-mask)重叠区域的面积除以两者并集区域的面积。

## 卷积核（Kernel）

卷积核也称为滤波器（filter），是一类小型数值矩阵，定义了如何基于输入像素计算并生成输出图像。它们常用于图像模糊或边缘检测等任务。

## 大语言模型（LLM）

面向文本的[基础模型](../bioimagingai-glossary/#基础模型foundation-model)，先在海量文本语料上通过预测下一个词进行预训练，随后通常会进一步训练以学会遵循指令。用户可通过自然语言与 LLM 交互，从而完成各类任务。

## 学习率（Learning Rate）

在[梯度下降](../bioimagingai-glossary/#梯度下降gradient-descent)的每一次迭代中，模型权重的更新幅度。形象地说，它代表了网络在每次迭代中从当前状态“学习”的快慢。

## 学习率调度（Learning Rate Schedule）

在整个训练过程中，按预设策略动态调整[学习率](../bioimagingai-glossary/#学习率learning-rate)的方法。常见做法是在训练临近结束时逐步降低学习率，使参数能够以更小的步长沿梯度下降，从而在损失最小值附近对权重进行精细微调。

## 线性层（Linear Layer）

线性层也称为全连接层（fully-connected layer）或稠密层（dense layer），由一组输入[节点](../bioimagingai-glossary/#神经网络单元neural-network-unit)（或神经元）构成，其中每个输入节点都与该层的每一个输出节点相连。

## 定位（Localization）

确定图像中目标或事件空间位置的任务。

## 对数概率（Logprobs）

Logprobs 是对数概率（log probabilities）的简称。对概率取对数在数值计算上具有诸多实用优势。在[人工智能](../bioimagingai-glossary/#人工智能artificial-intelligence)语境下，对数概率指的是在给定前序词元的条件下，模型生成每个[词元](../bioimagingai-glossary/#词元tokens)的概率，常被用作衡量模型置信度的指标。

## 长短期记忆网络（LSTM）

一种专门设计用于保留更长序列信息的[循环神经网络](../bioimagingai-glossary/#循环神经网络rnn)，克服了标准 RNN 在捕捉长程时间依赖关系方面的局限。

## 损失函数（Loss Function）

损失函数（又称代价函数）是用于量化模型预测结果与实际[真值](../bioimagingai-glossary/#真值ground-truth)之间偏差的数学公式，它会返回一个单一的标量数值来衡量损失大小。由于模型训练依赖[梯度下降](../bioimagingai-glossary/#梯度下降gradient-descent)，损失函数必须是[可微的](../bioimagingai-glossary/#可微函数differentiable-function)——优化算法需要知道损失相对于每个参数的斜率，才能判断参数更新的方向。

## 机器学习（Machine Learning）

[人工智能](../bioimagingai-glossary/#人工智能artificial-intelligence)的一个分支。在这类方法中，研究者先设计一类带有自由参数的函数族，再通过[优化](../bioimagingai-glossary/#优化器optimizer)过程根据一组示例数据拟合这些参数。模型的规则从数据中学得，而非由人工逐条编写，其核心目标是能够泛化到未见过的新数据上。

## 人工标注（Manual Annotation）

使用绘图工具手动标记图像中特定结构或目标的过程。该步骤通常在 [Fiji](../bioimagingai-glossary/#fiji) 或 napari 等软件中完成，是生成用于训练或评估机器学习模型的真值数据的关键环节。

## 均方误差（Mean Squared Error）

均方误差（MSE）按照预测值与[真值](../bioimagingai-glossary/#真值ground-truth)之间差值的平方成比例地惩罚模型：

$$
\text{MSE} = \frac{1}{N} \sum_{i=1}^{N} (y_i - \hat{y}_i)^2
$$

MSE 衡量的是预测值偏离目标值*有多远*这一连续程度，并不要求输出必须是概率——当模型生成诸如[距离变换](../bioimagingai-glossary/#距离变换distance-transform)或[置信度分数](../bioimagingai-glossary/#置信度分数confidence-score)之类的连续分布图时，它同样适用。
由于它会对所有像素的平方误差求和，因而对误差的*总规模*十分敏感：漏检整个细胞并将其预测为背景，所累积的 MSE 远大于少数几个边界像素的误分类。

## 元数据（Metadata）

提供关于其他数据补充信息的数据。在生物成像领域，常见的元数据包括样品制备方案、成像仪器信息以及图像采集参数等。

## 模型崩溃（Model Collapse）

指模型因使用未经筛选或合成生成的数据进行训练——尤其是基于另一个模型（包括同一模型在早期训练阶段）输出的数据进行训练——而导致性能退化的现象。

## 模型上下文协议（MCP）

模型上下文协议（MCP）是一种让[人工智能](../bioimagingai-glossary/#人工智能artificial-intelligence)系统连接外部工具与数据源的标准化方式。MCP 为任意 AI 模型提供了一种发现并调用兼容工具的通用机制——正如 USB 统一了设备连接标准一样。对显微成像而言，这意味着单个智能体有望通过同一套协议，同时访问显微镜控制系统、图像分析库、文献数据库以及模型仓库。

## 动量（Momentum）

在[学习率](../bioimagingai-glossary/#学习率learning-rate)的语境下，当梯度在连续多次迭代中保持方向一致时，动量能够加速参数学习，从而帮助训练过程越过局部极小值。

## 多层感知机（Multilayer Perceptron）

将多个全连接层串联起来，每一层的输出作为下一层的输入，这种结构称为多层感知机（MLP）。它是最简单的[深度神经网络](../bioimagingai-glossary/#深度学习deep-learning)形式。

## N2N（Noise2Noise）

一种图像[去噪](../bioimagingai-glossary/#去噪denoising)方法，利用同一场景下成对的独立含噪图像训练[神经网络](../bioimagingai-glossary/#神经网络neural-network)，将其中一张作为输入，另一张作为目标。它无需干净无噪的参考图像，但需要成对的含噪图像。更多信息请参阅 [https://github.com/NVlabs/noise2noise](https://github.com/NVlabs/noise2noise)。

## N2S（Noise2Self）

一种[自监督](../bioimagingai-glossary/#自监督学习self-supervised-learning)[去噪](../bioimagingai-glossary/#去噪denoising)方法，基于整幅图像中噪声统计独立的假设训练神经网络，仅需单张含噪图像，无需成对的干净参考数据。更多信息请参阅 [https://github.com/czbiohub-sf/noise2self](https://github.com/czbiohub-sf/noise2self)。

## N2V（Noise2Void）

一种[自监督](../bioimagingai-glossary/#自监督学习self-supervised-learning)[去噪](../bioimagingai-glossary/#去噪denoising)方法，通过掩蔽输入像素来训练神经网络从含噪图像中预测像素值，同样仅需单张含噪图像，无需成对的干净参考数据。更多信息请参阅 [https://github.com/juglab/n2v](https://github.com/juglab/n2v)。

## NaN

非数值（Not-a-Number，简称 NaN）用于表示运算结果不是实数的情况（例如零除以零）。

## 自然图像（Natural Image）

自然图像指外部环境的图像，最常见的是人物、自然风光、日常物体等的彩色照片。许多[机器学习](../bioimagingai-glossary/#机器学习machine-learning)研究者专注于自动驾驶等任务的自然图像研究，但显微图像对 AI 而言往往带来额外的挑战。

## 网络架构（Network Architecture）

[机器学习](../bioimagingai-glossary/#机器学习machine-learning)模型的架构指模型的整体设计与结构，包括对各个组件（如预处理或特征提取模块）的设计选择以及它们之间的连接方式。

## 神经网络（Neural Network）

由许多简单[单元](../bioimagingai-glossary/#神经网络单元neural-network-unit)按层排布构建而成的函数，每个单元先对输入进行加权求和，再将结果通过一个简单的非线性响应函数。其中的权重就是训练过程中学习的参数。“神经网络”这一名称源于历史上对生物神经元网络的类比。

## 神经网络单元（Neural Network Unit）

神经网络中的基本处理元素，有时也被称为节点或人工神经元。

## 非线性（Nonlinear）

如果一个系统或函数是非线性的，则其输出的变化与输入的变化不成正比。在[机器学习](../bioimagingai-glossary/#机器学习machine-learning)网络中引入非线性函数，能够形成非线性的决策边界，从而使模型得以解决复杂问题。

## 非线性问题（Nonlinear Problem）

控制方程或运算过程为非线性的数学问题，即输出与输入之间不成线性比例关系。

## 归一化（Normalization）

数据归一化是一种预处理步骤，旨在将输入图像（或特征）的数值调整到统一的尺度范围内。通常会将数值重缩放到 [0,1] 或 [-1, 1]，以避免模型学到绝对光强值而非真正的图像特征。

## 奈奎斯特采样（Nyquist Sampling）

奈奎斯特采样规则指出，要准确恢复并重建一个连续信号，必须以不低于其最高频率两倍的采样率对其进行采样。因此，在显微成像中，奈奎斯特采样要求像素尺寸必须小于相应光学分辨率的一半。

## OME-Zarr

OME-Zarr 是由[开放显微环境（Open Microscopy Environment）](https://www.openmicroscopy.org/ome-file-formats/)组织开发的下一代文件格式（NGFF）。Zarr 格式将图像存储在较小的分块图像数组中，从而支持大型数据集的高效访问、存储与处理；而 OME 则为访问显微成像元数据提供了统一标准。

## 目标（Object）

图像中离散的空间特征，在空间上由尺寸、形状、光强和位置等属性来界定。

## 目标检测（Object Detection）

一种计算机视觉任务，用于识别并定位图像中的单个目标，通常通过在其周围绘制[边界框](../bioimagingai-glossary/#边界区域bounding-region)来实现。它同时提供每个目标的类别（“是什么”）和位置（“在哪里”）。

## 对象存储（Object Storage）

一种计算机存储架构，将数据视为二进制大对象（blob）或独立对象，而非传统文件系统中的层级文件目录。这种架构在数据索引与元数据管理方面具有显著优势。

## 优化器（Optimizer）

用于在训练过程中调整模型参数的算法或函数。通过不断更新权重和偏置，优化器试图最小化[损失函数](../bioimagingai-glossary/#损失函数loss-function)，从而使模型更加准确。

## 过拟合（Overfitting）

指模型对[训练数据](../bioimagingai-glossary/#训练数据training-data)拟合得过于紧密，以至于记住了其中的噪声和偶然细节，从而不再能很好地泛化到新数据上的现象。

## 填充（Padding）

指在图像四周添加额外的像素层，以避免边缘效应。填充可以简单地将新增像素设为零，也可以利用图像自身的信息（例如镜像填充或重复填充）。

## 全景分割（Panoptic Segmentation）

一种结合了[语义分割](../bioimagingai-glossary/#语义分割semantic-segmentation)与[实例分割](../bioimagingai-glossary/#实例分割instance-segmentation)的计算机视觉技术。它既将整幅图像划分为不同类别的区域，又同时在这些区域内检测出各个独立的目标实例。

## 图像块（Patches）

在图像处理中，图像块指从较大图像中提取出的一小块局部区域或像素子集。

## 感知机（Perceptron）

一种特定类型的[人工神经元或节点](../bioimagingai-glossary/#神经网络单元neural-network-unit)。它执行计算时，先对输入做线性加权求和，再经过一个[非线性](../bioimagingai-glossary/#非线性nonlinear)[激活函数](../bioimagingai-glossary/#激活函数activation-function)。感知机可用于二分类任务，多个感知机组合在一起可以构建更复杂的网络架构。

## 感知损失（Perceptual Loss）

感知损失函数并非逐像素比较光强，而是在高层特征层面——例如在[嵌入空间](../bioimagingai-glossary/#嵌入空间embedding-space)中定义的特征——对比模型输出与[真值](../bioimagingai-glossary/#真值ground-truth)图像。这使模型能够生成在高层结构与纹理上更契合人类视觉感知编码的结果。

## 像素分类器（Pixel Classifiers）

根据光强、纹理或局部邻域等特征对图像中每个像素进行分类的[机器学习](../bioimagingai-glossary/#机器学习machine-learning)模型，常用于传统工作流中的[分割](../bioimagingai-glossary/#分割掩膜segmentation-mask)或[分类](../bioimagingai-glossary/#分类classification)任务。

## 点扩散函数（PSF）

描述成像系统如何使一个点光源发生模糊展宽的数学函数。

## 池化层（Pooling Layer）

池化层将多个向量中的信息聚合为更少的向量，即对图像执行[下采样](../bioimagingai-glossary/#下采样downsampling)。它通过在图像上滑动窗口并进行最大值或平均值运算来实现这一过程，从而去除冗余信息并缩减后续计算所需处理的图像尺寸。

## 预训练（Pre-training）

训练的第一阶段，也是计算成本最高的阶段。在这一阶段，模型从大规模数据集（通常无标注，通过[自监督学习](../bioimagingai-glossary/#自监督学习self-supervised-learning)）中学习通用[表征](../bioimagingai-glossary/#表征representation)。随后，只需少得多的标注样本，即可通过[微调](../bioimagingai-glossary/#微调fine-tuning)或[半监督学习](../bioimagingai-glossary/#半监督学习semi-supervised-learning)将预训练模型适配到具体任务上。[基础模型](../bioimagingai-glossary/#基础模型foundation-model)即是经过预训练的模型。

## 精确率（Precision）

一种[分类](../bioimagingai-glossary/#分类classification)指标，用于衡量被预测为阳性的样本中真正正确的比例，计算方式为[真阳性](../bioimagingai-glossary/#真阳性true-positives)除以真阳性与[假阳性](../bioimagingai-glossary/#假阳性false-positives)之和。精确率回答的问题是：“在模型判定为阳性的所有样本中，实际有多少确实是阳性？”模型可以通过仅在十分确信时才作出阳性预测来取得高精确率，但这往往以漏掉部分真实阳性样本为代价（即降低[召回率](../bioimagingai-glossary/#召回率recall)）。

$$
 \text{Precision} = \frac{\text{TP}}{\text{TP}+\text{FP}}
$$

## 概率向量（Probability Vector）

由一组数值构成的向量，每个数值表示对应事件或类别的概率（例如一张图像属于狗或猫的概率）。概率向量中所有元素之和等于 1。

## 伪标签（Pseudo-label）

与人工标注的标签不同，伪标签是由模型自动生成的。在[半监督学习](../bioimagingai-glossary/#半监督学习semi-supervised-learning)中，这使得模型能够利用少量[人工标注](../bioimagingai-glossary/#人工标注manual-annotation)样本和大量无监督数据进行学习。不过，伪标签可能受到模型自身误判的偏差影响，因此应当像对待人工标注一样对其进行验证。

## 质量控制指标（Quality Control Metric）

任何可用于评估质量的指标，其具体形式随任务和数据类型而异。它可以是二元的（例如图像中是否不含碎屑杂物），也可以是连续的（例如标注目标的质心是否位于真值质心 5 个像素范围内）。

## 残差通道注意力网络（RCAN）

一种基于[深度学习](../bioimagingai-glossary/#深度学习deep-learning)的方法，结合[残差学习](../bioimagingai-glossary/#残差学习residual-learning)与[通道注意力](../bioimagingai-glossary/#通道注意力channel-attention)以提升[图像复原](../bioimagingai-glossary/#图像复原image-restoration)任务的效果。更多信息请参阅 [https://github.com/AiviaCommunity/3D-RCAN](https://github.com/AiviaCommunity/3D-RCAN)。

## 随机森林（Random Forest）

由多棵[决策树](../bioimagingai-glossary/#决策树decision-tree)组成的[集成模型](../bioimagingai-glossary/#集成模型ensemble)，每棵树都在随机抽取的样本子集和特征子集上训练，最终将其投票结果合并为单一预测。随机森林被广泛用于交互式像素分类，例如在 ilastik 和 Labkit 中。

## ReLU

深度学习中常用的一种[激活函数](../bioimagingai-glossary/#激活函数activation-function)：若输入为正，则直接输出该输入；否则输出零。也就是说，它是一个斜坡函数，当 x>0 时等于 x，当 x<=0 时等于 0。这一特性有助于向模型引入[非线性](../bioimagingai-glossary/#非线性nonlinear)，并缓解梯度消失问题。ReLU 是线性整流单元（rectified linear unit）的缩写。

## 实时分析（Real-time Analysis）

在图像数据采集的同时即对图像进行处理的方法。与之相对的是[事后分析](../bioimagingai-glossary/#事后分析a-posteriori-analysis)，即先采集完数据再进行处理。

## 召回率（Recall）

一种[分类](../bioimagingai-glossary/#分类classification)指标，用于衡量所有实际为阳性的样本中被正确识别出的比例，计算方式为[真阳性](../bioimagingai-glossary/#真阳性true-positives)除以真阳性与[假阴性](../bioimagingai-glossary/#假阴性false-negatives)之和。召回率回答的问题是：“在所有实际为阳性的样本中，模型找出了多少？”模型可以通过更宽松地给出阳性预测来获得高召回率，但这通常会以产生更多假阳性为代价（即降低[精确率](../bioimagingai-glossary/#精确率precision)）。召回率也被称为灵敏度（sensitivity）或真阳性率（true positive rate）。

$$
 \text{Recall} = \frac{\text{TP}}{\text{TP}+\text{FN}}
$$

## 感受野（Receptive Field）

卷积层的感受野大小，是指能够影响该层[激活值](../bioimagingai-glossary/#激活值activations)的像素所覆盖的总空间范围。整个网络的感受野则描述了输入图像中能够影响最终输出图像的区域大小。

## 循环神经网络（RNN）

专为处理序列数据而设计的[神经网络](../bioimagingai-glossary/#神经网络neural-network)架构，通过维持对历史输入的内部记忆，来对时间序列上的依赖关系进行建模。

## 感兴趣区域（ROI）

图像或样本中划定的一块明确区域，用于开展更细致的分析、成像或靶向干预。

## 正则化（Regularization）

通过在[损失函数](../bioimagingai-glossary/#损失函数loss-function)中添加惩罚项来防止过拟合的方法，该惩罚项能够抑制模型变得过于复杂。

## 强化学习（Reinforcement Learning）

在强化学习中，[AI 智能体](../bioimagingai-glossary/#ai-智能体ai-agent)通过采取行动并根据后果获得奖励或惩罚来学习如何做出决策，并不断调整自身行为以获取更多奖励。这一过程不需要预先提供正确行为的示例。

## 表征（Representation）

网络在生成输出的过程中对输入计算出的内部描述：它是一组数值，概括了网络学到的与图像或文本相关的重要信息。良好的表征可复用于网络原本未曾训练过的其他任务，这也正是[基础模型](../bioimagingai-glossary/#基础模型foundation-model)具备强大实用性的原因。

## 表征坍缩（Representation Collapse）

[自监督学习](../bioimagingai-glossary/#自监督学习self-supervised-learning)中的一种失效现象，即网络对几乎所有输入都给出相同或相近的[嵌入](../bioimagingai-glossary/#嵌入空间embedding-space)。这种模式虽能投机取巧地满足“仅奖励不同视图之间保持一致”的训练目标，但网络实际上什么也没学到。注意不要将其与[模型崩溃](../bioimagingai-glossary/#模型崩溃model-collapse)相混淆。

## ResNet

残差神经网络（ResNet）是一种深度学习架构，利用层与层之间的[跳跃连接](../bioimagingai-glossary/#跳跃连接skip-connection)来学习[残差映射](../bioimagingai-glossary/#残差学习residual-learning)而非直接变换，从而提高训练效率并支持构建更深的网络。

## 重采样（Resampling）

在 [CNN](../bioimagingai-glossary/#卷积神经网络convolutional-neural-networks-cnns) 的语境下，重采样指通过[下采样](../bioimagingai-glossary/#下采样downsampling)或[上采样](../bioimagingai-glossary/#上采样upsampling)改变图像或特征图的空间维度。例如，可将输入的二维图像重采样为在 x 和 y 方向上各自缩小一半的尺寸。

## 残差连接（Residual Connection）

[跳跃连接](../bioimagingai-glossary/#跳跃连接skip-connection)的一种具体实现，即将变换模块的输入直接加到其输出上。

## 残差学习（Residual Learning）

在传统网络架构中，模型理想情况下学习将输入 $x$ 映射到最优输出 $O$。而在残差学习中，引入[残差连接](../bioimagingai-glossary/#残差连接residual-connection)会将 $x$ 加到输出上，从而使网络主体实际输出的结果变为 $O - x$。换言之，网络学习的是最优输出与输入之间的差值。这种机制可以减轻大梯度带来的影响、提升性能并加速训练。

## 分辨率增强（Resolution Enhancement）

试图根据较低分辨率的输入数据预测更高分辨率图像的深度学习方法。

## 检索增强生成（Retrieval-Augmented Generation）

检索增强生成（RAG）是一种让 [LLM](../bioimagingai-glossary/#大语言模型llm) 能够从训练集之外引入新补充信息的技术，从而提升 LLM 应对特定领域查询的灵活性。

## 分割掩膜（Segmentation Mask）

分割掩膜是一幅为每个像素赋予对应[类别](../bioimagingai-glossary/#类别class)的图像。例如，它可以是一幅黑白图像，其中细胞为白色，背景为黑色。

## 自注意力（Self-attention）

注意力机制使模型能够确定输入序列中各个组成部分的重要性。自注意力则是 Transformer 架构中常用的一类注意力机制。

## 自监督学习（Self-supervised learning）

一种将无标注数据转化为[有监督学习问题](../bioimagingai-glossary/#监督学习supervised-learning)的[机器学习](../bioimagingai-glossary/#机器学习machine-learning)形式，通常通过隐藏部分数据并训练模型将其补全来实现。训练所得的模型既可直接应用（如自监督[去噪](../bioimagingai-glossary/#去噪denoising)），也可为其他后续任务提供[表征](../bioimagingai-glossary/#表征representation)。

## 语义分割（Semantic Segmentation）

一种图像分割形式，将图像中的每个像素分配给相应的[类别](../bioimagingai-glossary/#类别class)（例如细胞核、细胞质、背景），但并不区分同一类别中的不同独立实例。

## 半监督学习（Semi-Supervised Learning）

结合少量有标注数据与大量无标注数据进行训练的方法，例如让模型自行对无标注样本进行标注（生成伪标签）并一并用于学习。它通常从无标注[预训练](../bioimagingai-glossary/#预训练pre-training)后的模型出发。注意不要将其与基于粗粒度或含噪标签进行训练的[弱监督学习](../bioimagingai-glossary/#弱监督学习weakly-supervised-learning)相混淆。

## 浅层决策树（Shallow Decision Trees）

结构简单、复杂度低的[决策树](../bioimagingai-glossary/#决策树decision-tree)模型，仅通过少数几次分裂即可完成分类决策，常被用作集成方法中的基本构建单元。

## 形状描述符（Shape Descriptors）

用于刻画目标几何形态的一组定量测量指标，例如圆度、伸长率或周长。

## 捷径学习（Shortcut Learning）

当神经网络学习到数据中表面或无关紧要的特征，而非真正重要的底层概念时，就会发生捷径学习。例如，若某个[分类器](../bioimagingai-glossary/#分类classification)训练数据中的对照孔全都位于孔板边缘，模型就可能学会识别边缘位置而非真实的细胞表型；而在胸部 X 光片上训练的网络，也可能学会辨别图像是由哪家医院采集的。

## Sigmoid 函数（Sigmoid Function）

一种在[深度学习](../bioimagingai-glossary/#深度学习deep-learning)中常用的[激活函数](../bioimagingai-glossary/#激活函数activation-function)，能够将实数输入[非线性地](../bioimagingai-glossary/#非线性nonlinear)映射到 0 到 1 之间：它在零点附近对输入变化最为敏感，而对于绝对值较大的正输入或负输入，则会施加强烈压缩，使其输出分别趋近于 1 或 0。这一特性使其能够为二元[分类](../bioimagingai-glossary/#分类classification)建模概率，并引入平滑的非线性。

## 信噪比（Signal-to-noise Ratio）

信噪比（SNR）衡量所需信号相对于不需要的噪声或背景的强度水平。在荧光显微成像中，它通常反映被标记目标的光强与图像背景光强之间的关系。

## 静默错误（Silent Error）

当模型输出了错误答案或以其他方式发生失效，却未产生任何警告或提示信息时，即为静默错误。

## 单阶段检测（Single-shot Detection）

一种[目标检测](../bioimagingai-glossary/#目标检测object-detection)方法，在模型单次前向传播中同时完成[定位](../bioimagingai-glossary/#定位localization)和[分类](../bioimagingai-glossary/#分类classification)，而无需分作两个前后相继的独立阶段。

## 技能退化（Skills Atrophy）

技能退化指人类专业能力因缺乏使用而出现下降或丧失。在本书语境下，过度依赖[人工智能](../bioimagingai-glossary/#人工智能artificial-intelligence)工具可能引发技能退化，而研究群体能力的这种逐渐侵蚀，会削弱整个领域评估 AI 输出结果的能力。

## 跳跃连接（Skip Connection）

跳跃连接有时也称为残差连接。在这类连接中，模型某一层的输出会绕过中间的若干网络层，直接与后续某一层的输出相加或拼接在一起。例如，[U-Net](../bioimagingai-glossary/#u-net) 架构中的网络层就会跨不同图像分辨率进行连接。

## 智能显微镜（Smart Microscopy）

一种根据数据中识别出的特征或事件自动调整采集参数的成像方式，而不再仅仅依赖操作人员的手动控制。

## 空间域（Spatial Domain）

将图像表示为空间坐标函数的表达方式。

## 星凸多边形（Star-convex Polygon）

一种用于 StarDist 等分割算法的几何形状。可以这样想象：从目标中心向外沿边缘方向绘制直线（射线）——如果从中心出发在所有方向上都能直接看到边界，那么该目标就属于星凸形状。这种方法非常适合细胞核等团块状结构，因为只需测量每条射线从中心到达边界的距离，就能捕捉它们的整体轮廓。

## 随机梯度下降（Stochastic Gradient Descent, SGD）

在大多数现代任务中，为了充分捕捉潜在信号，通常需要使用大规模[训练数据集](../bioimagingai-glossary/#训练数据training-data)，此时在整个数据集上计算梯度的计算开销往往令人望而却步。解决这一难题的方法是将训练数据[分批](../bioimagingai-glossary/#批次batch)划分为更小的子集。由于这些批次是随机抽取划分的，这一过程自然会为[梯度下降](../bioimagingai-glossary/#梯度下降gradient-descent)引入一定的随机性。

## 步长（Stride）

在执行[卷积](../bioimagingai-glossary/#卷积convolution)或互相关运算时，[卷积核](../bioimagingai-glossary/#卷积核kernel)（又称滤波器）会扫过整幅图像。当步长为 1 时，滤波器会逐像素地滑过图像中的每一个像素；而当步长更大时，卷积核每次移动的跨度就会超过一个元素。例如，步长为 2 时，卷积核会每隔一个像素跳过一个。

## 结构相似性指数（Structural Similarity Index, SSIM）

结构相似性指数（SSIM）是用于衡量两幅图像相似度的指标。它通过将图像纹理纳入考量，旨在弥补[均方误差（MSE）](../bioimagingai-glossary/#均方误差mean-squared-error)的不足。其计算公式如下：

$$
\text{SSIM} ( x , y ) = \frac{( 2 \mu_{x} \mu_{y} + c_{1}) ( 2 \sigma_{xy} + c_{2})}{( \mu^{2}_{x} + \mu^{2}_{y} + c_{1} ) ( \sigma^{2}_{x} + \sigma^{2}_{y} + c_{2} ) }
$$

其中，$x , y$ 为两幅图像，$\mu$ 为平均强度，$\sigma$ 为强度的方差，$c_{1} , c_{2}$ 为由图像动态范围决定的变量（$c_{i} = ( k_{i} L )^{2}$，其中 $k_{1} = 0.01 , k_{2} = 0.03$）。

## 监督学习（Supervised Learning）

一种[机器学习](../bioimagingai-glossary/#机器学习machine-learning)范式：每条训练输入都配对有对应的正确答案（即训练目标），模型通过学习从输入中生成该答案。训练目标可以是一个[类别](../bioimagingai-glossary/#类别class)、一个位置、一张掩膜，也可以是另一幅图像。

## 支持向量机（Support Vector Machine, SVM）

一种[监督](../bioimagingai-glossary/#监督学习supervised-learning)[机器学习](../bioimagingai-glossary/#机器学习machine-learning)算法，通过最大化不同类别数据点之间的间隔，学习能够最优区分各类别的决策边界。

## 张量（Tensor）

张量是一种多维矩阵，在众多机器学习场景中被用作组织和表示数据的基本方式。

## 测试数据（Test Data）

从[训练数据](../bioimagingai-glossary/#训练数据training-data)和[验证数据](../bioimagingai-glossary/#验证数据validation-data)之外独立留出的数据集，仅在训练全部完成后使用，用于无偏地评估模型在全新未见数据上的表现。由于测试数据不参与任何模型训练或[超参数](../bioimagingai-glossary/#超参数hyperparameters)调优，因此应当只在模型最终确定后再使用。

## 纹理（Texture）

用于定量描述感兴趣区域内图像强度空间变化模式的特征描述符，能够刻画平滑度或颗粒感等视觉性质。

## 词元（Tokens）

词元（Tokens）是 [AI](../bioimagingai-glossary/#人工智能artificial-intelligence) 模型处理数据的基本单元。对于[大语言模型（LLM）](../bioimagingai-glossary/#大语言模型llm)而言，这些词元既可能是完整的单词，也可能是拆分开来的子词片段。例如，“microscope”可能对应单个词元，而“fluorescence”则可能被拆分为“fluor”+“escence”。

## 工具定义（Tool Definitions）

工具定义是对可用函数、参数及预期输入的结构化描述。当用户发出请求时，模型会推理判断需要调用哪些工具，生成带有正确参数的结构化调用，接收返回结果，并决定是继续执行后续操作还是汇报结果。

## 追踪（Tracking）

追踪用于在时间维度上关联目标。这一过程既需要找到各个目标，也需要确定它们随时间变化的关联关系。

## 训练数据（Training Data）

用于训练机器学习模型执行特定任务的数据，例如[分类](../bioimagingai-glossary/#分类classification)、[分割](../bioimagingai-glossary/#分割掩膜segmentation-mask)、[复原](../bioimagingai-glossary/#图像复原image-restoration)或[生成](../bioimagingai-glossary/#生成模型generative-model)。根据具体训练方法的不同，训练数据既可以与目标标签或真值成对出现（如在[监督学习](../bioimagingai-glossary/#监督学习supervised-learning)中），也可以在没有任何标签的情况下单独使用（如在[自监督](../bioimagingai-glossary/#自监督学习self-supervised-learning)或[无监督学习](../bioimagingai-glossary/#无监督学习unsupervised-learning)中）。

## 训练目标（Training Target）

训练目标是指模型预期输出的特征或结果，它可以是一张图像的标签、一幅分割结果，甚至可以是另一幅图像。在[监督学习](../bioimagingai-glossary/#监督学习supervised-learning)中，模型正是利用输入图像或特征与其对应目标组成的配对数据进行训练的。

## 迁移学习（Transfer Learning）

一种[深度学习](../bioimagingai-glossary/#深度学习deep-learning)技术，它将已在某项任务上完成[预训练](../bioimagingai-glossary/#预训练pre-training)的模型作为新的相关任务的起点，利用已有知识提升模型性能或降低训练需求。在实践中，人们通常会将预训练[神经网络](../bioimagingai-glossary/#神经网络neural-network)的一部分（通常是负责特征提取的前几层）冻结并直接复用到新模型中。这些保留了旧数据集所学知识的冻结层，会与针对特定生物成像任务新构建的未训练层拼接在一起。在训练过程中，只有新增的网络层参数会被更新，从而使模型仅凭有限的数据就能适应新任务。

## Transformer 模型（Transformer Models）

一种最初为自然语言处理开发的[深度学习](../bioimagingai-glossary/#深度学习deep-learning)架构，通过将输入的每个部分与其他所有部分进行相互关联与比较（即[注意力机制](../bioimagingai-glossary/#自注意力self-attention)），使相距较远的区域也能彼此传递信息。视觉 Transformer（ViT）会将图像切分为多个小图像块，并将它们视作句子中的单词来处理。

## 转置卷积（Transposed Convolution）

与常规[卷积](../bioimagingai-glossary/#卷积convolution)一样，转置卷积也涉及图像和[卷积核](../bioimagingai-glossary/#卷积核kernel)。但不同之处在于，这里是图像在卷积核上滑动（而不是卷积核在图像上滑动）。相对于输入而言，这种操作会自然地得到空间分辨率[上采样](../bioimagingai-glossary/#上采样upsampling)后的输出，其上采样倍率由[步长](../bioimagingai-glossary/#步长stride)和[填充](../bioimagingai-glossary/#填充padding)共同决定。具体来说，若输入尺寸为 $(I_h , I_w)$，卷积核尺寸为 $(k_h , k_w)$、填充大小为 $(p_h , p_w)$、步长为 $(s_h , s_w)$，则转置卷积输出尺寸 $(O_h , O_w)$ 为：

$$
\begin{aligned}
  O_h &= (I_h - 1) s_h + k_h - 2 p_h \\
  O_w &= (I_w - 1) s_w + k_w - 2 p_w
\end{aligned}
$$


这种操作常用于诸如 [U-Net](../bioimagingai-glossary/#u-net) 之类的 [CNN](../bioimagingai-glossary/#卷积神经网络convolutional-neural-networks-cnns) 架构中，以恢复并生成具有正确空间尺度的输出。更多细节请参考[该示例](https://www.d2l.ai/chapter_computer-vision/transposed-conv.html)。

## 真阴性（True Negatives）

在包含“阳性（positive）”和“阴性（negative）”两个[类别](../bioimagingai-glossary/#类别class)的场景中，我们需要将样本预测为其中之一。真阴性是指被预测为阴性、且实际也确实为阴性的情况。例如，若网络在图像的空白或背景区域正确地未产生分割结果，那么该结果对于图像的阴性区域而言就是正确的阴性判断。

## 真阳性（True Positives）

在包含“阳性（positive）”和“阴性（negative）”两个[类别](../bioimagingai-glossary/#类别class)的场景中，我们需要将样本预测为其中之一。真阳性是指被预测为阳性、且实际也确实为阳性的情况。例如，若网络在图像中正确地分割出了一个细胞，那么该分割结果对于图像的阳性区域而言就是正确的阳性判断。

## U-Net

U-Net 是一种专为[图像分割](../bioimagingai-glossary/#分割掩膜segmentation-mask)任务而开发的[卷积神经网络](../bioimagingai-glossary/#卷积神经网络convolutional-neural-networks-cnns)，此后也被广泛应用于其他各类任务。该模型之所以得名，是因为其网络结构由[下采样](../bioimagingai-glossary/#下采样downsampling)层连接随后的[上采样](../bioimagingai-glossary/#上采样upsampling)层构成，且对应的层级之间通过[跳跃连接](../bioimagingai-glossary/#跳跃连接skip-connection)相连，使得整张网络结构图呈现出字母“U”的形状。

## UUID

通用唯一识别码（Universally Unique Identifier，UUID）是一种用于标识文件或信息的编号。只要按照 UUID 标准生成，这些 128 位的数字即便由互相独立的不同用户生成也几乎不可能重复，因此可以放心使用，无需担心与其他文件发生混淆。

## 无监督学习（Unsupervised Learning）

无监督学习是一种[机器学习](../bioimagingai-glossary/#机器学习machine-learning)方法，模型仅依托未加标注的原始数据进行工作。它通过算法在没有任何人工引导或预设类别的情况下，自主发掘数据中蕴含的结构或模式。

## 上采样（Upsampling）

上采样是一种提高输入数据采样率的技术。对于图像而言，这通常涉及增加像素数量，并通过插值为新增的采样像素计算像素值。

## 验证数据（Validation Data）

从[训练数据](../bioimagingai-glossary/#训练数据training-data)中单独划分出来的数据，用于在训练过程中评估模型性能，但不会用来更新模型权重。它通常用于调优[超参数](../bioimagingai-glossary/#超参数hyperparameters)以及监测[过拟合](../bioimagingai-glossary/#过拟合overfitting)现象（例如据此决定何时停止训练）。

## 虚拟机（Virtual Machine）

在物理计算机上，你会安装并与之交互一个操作系统（例如 Windows 或 Ubuntu）。虚拟机则是能够模拟出一台带有独立操作系统的完整计算机的程序，从而让你实现“在电脑里运行另一台电脑”（例如在 Windows 中运行 Linux，反之亦然）。由于这台模拟出的计算机与物理主机相互隔离，它还能提供额外的一层安全保障——除非用户明确授权，否则虚拟机无法访问或连接到你的真实计算机。

## 视觉-语言模型（Vision-Language Model, VLM）

视觉-语言模型（VLM）是一类能够利用单一架构同时处理图像和文本的模型。由于它可以同时接收自然语言和视觉输入，因此在分析过程中能够充分结合上下文信息。

## 视觉问答（Visual Question Answering）

视觉问答（VQA）是指基于输入图像向模型提出开放式问题的任务。模型会根据图像及与之相关的自然语言问题，生成对应的自然语言回答。

## 弱监督学习（Weakly Supervised Learning）

弱监督学习利用部分标注、含噪或不精确的标签来指导模型训练。这些标签常与未标注数据结合使用，让模型以[无监督](../bioimagingai-glossary/#无监督学习unsupervised-learning)的方式从中学习特征。这种方法能够显著缩短标注耗时，从而加快模型的部署进程。

## 维纳滤波（Wiener Filter）

维纳滤波器（Wiener filter）用于从受噪声干扰的观测响应中估计未知的潜在信号。关于该滤波器在图像处理中的应用示例，可参考[该 MATLAB 实现](https://www.mathworks.com/help/images/deblurring-images-using-a-wiener-filter.html)。

## 泽尼克模式（Zernike Modes）

一组正交多项式，用于描述和校正光学系统中的波前像差。
