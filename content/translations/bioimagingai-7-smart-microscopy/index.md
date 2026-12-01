---
title: "显微成像中的 AI：第 7 章：显微图像中的目标与事件检测"
date: 2026-12-01
description: "《AI in Microscopy: A BioImaging Guide》中文译文：第 7 章：显微图像中的目标与事件检测。"
tags: ["人工智能", "显微成像", "生物成像"]
series: ["显微成像中的 AI：生物成像指南"]
series_weight: 7
draft: false
---

> 原文：[AI in Microscopy: A BioImaging Guide — Object and Event Detection Within Microscopy Images](https://bioimagingai.janelia.org/7-smart-microscopy.html)；原作者：Victoria Augoustides、Giorgio Tortarolo、Alara Kiris、Suliana Manley、Wesley Legant；原文版本：[d098002d40e8b8924ba52f82d82bea2c6cf7f0f0](https://github.com/aicjanelia/BioImagingAI/tree/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0)；译文日期：2026-12-01。
>
> 中文翻译及本站适配为对原作的修改；原书版权和 BSD 3-Clause 完整许可见[系列欢迎页](../bioimagingai-welcome/#版权与原始许可证)。第三方插图不自动适用原书许可。


*智能显微镜导论*

**Victoria Augoustides¹, Giorgio Tortarolo², Alara Kiris², Suliana Manley², Wesley Legant³**  
*¹北卡罗来纳大学教堂山分校生物化学与生物物理学系；²洛桑联邦理工学院（EPFL）物理研究所；³北卡罗来纳大学教堂山分校生物医学工程联合系*

[作者贡献符号图未转载，可在原书查看](https://bioimagingai.janelia.org/7-smart-microscopy.html)

*Victoria Augoustides、Giorgio Tortarolo 与 Alara Kiris 对本章做出了同等贡献。Suliana Manley 和 Wesley Legant 为共同通讯作者。*

显微成像实验通过定量测量生命系统中的精细结构与动态过程，来回答核心生物学问题。为了采集到有效数据，显微成像研究者必须依据样本呈现的特征与生命过程，决定在何处成像、何时启动、采得多快以及持续多久。在传统实验范式下，操作者需要凭借领域经验与肉眼观察，手动划定[感兴趣区域（ROI）](../bioimagingai-glossary/#感兴趣区域roi)、监测样本行为变化并实时调节采集参数。这套手动流程虽然在小规模实验中行之有效，但不仅严重限制了实验通量、引入了因人而异的操作偏差，还极易错过转瞬即逝或极其罕见的生物学现象。

正是这些瓶颈，催生了[智能显微镜（Smart Microscopy）](../bioimagingai-glossary/#智能显微镜smart-microscopy)系统的发展——它们能够自动识别具有生物学意义的特征并作出实时响应。自动化决策不仅可以大幅提升成像采集速度、增强实验的可重复性，更能解锁许多人类操作者仅靠手动方式几乎无法完成的复杂实验。近年来，[机器学习（Machine Learning, ML）](../bioimagingai-glossary/#机器学习machine-learning)的飞速进展极大地拓展了成像过程中可识别的生物学特征范围，推动显微成像技术加速迈向一种全新范式：显微镜不再只是被动记录数据，而是能够主动引导实验进程。

在本章中，我们将系统介绍用于实时增强显微成像实验的[人工智能（Artificial Intelligence, AI）](../bioimagingai-glossary/#人工智能artificial-intelligence)技术，深入剖析其核心概念、关键方法与现实挑战。本章的主要内容包括：

* 界定作为图像采集与分析对象的生物学目标与事件
* 梳理自动目标检测从经典图像处理到现代机器学习的技术演进脉络
* 阐述事件检测与实时分析在数据构建、标注规范及模型设计上的独特考量
* 评估 AI 驱动的显微成像工作流所带来的机遇、局限性与可靠性问题

## 勾勒事件检测的全局图景

要让成像系统识别生物活动并作出反应，首先需要明确区分“目标”与“事件”这两个概念：

* [目标（Object）](../bioimagingai-glossary/#目标object)是指存在于二维图像或三维体数据中的可辨识特征，例如单个细胞、细胞器或蛋白质复合体。目标主要由尺寸、形状、信号强度和空间位置等空间特征所定义。
* 相比之下，[事件（Event）](../bioimagingai-glossary/#事件event)则代表随时间推移而展开、且具有明确起止时间点的动态变化或状态跃迁，例如细胞分裂、线粒体分裂、受体聚集或瞬时钙信号传导。

目标检测主要依赖空间信息，而事件的本质在于其随时间推移的演化过程，因此事件检测必须同时整合空间与时间两维信息（[图 7.1](#勾勒事件检测的全局图景)）。这一差异对图像采集提出了截然不同的要求：要检测静态目标，显微镜只需分辨出目标的关键空间特征即可；而要捕获动态事件，显微镜还必须具备足够的时间分辨率和足够长的持续采集时间，才能完整记录其动态演化过程。

[图 7.1未转载，可在原书查看](https://bioimagingai.janelia.org/7-smart-microscopy.html#fig-objects-vs-events)

**图 7.1：** **以线粒体为例对比目标与事件** *左图*：作为“目标”的单个线粒体被逐一识别并用不同颜色编码标出。*右图*：一个典型的“事件”——青色线粒体的分裂过程。3 s 处的箭头标记了膜切断（断开）前发生的收缩位点；4 s 处的虚线框标出了分裂事件的发生位置。捕获目标需要足够高的空间分辨率，而捕获事件则还要求具备足够的时间分辨率和持续采集时长，以解析其动态变化。比例尺：2 µm。图片来源：原始图像由 Tatjana Kleele 采集。

与事件检测相关的空间尺度横跨多个数量级：上至毫米级的组织重塑，中至数十微米级的全细胞迁移运动，下至纳米级的蛋白质复合体组装重组。时间尺度同样悬殊：从持续数天的胚胎发育，到历时数小时的细胞分裂与分化，再到毫秒级的快速生命现象，如钙瞬变、离子通道开关活动以及单分子受体结合等。尤为重要的是，许多生物学事件往往同时横跨多个时空尺度——例如，发生在分子层面的快速信号转导事件，随后便可能引发较为缓慢的细胞形态重塑（[图 7.2](#勾勒事件检测的全局图景)）。这种跨尺度的复杂性进一步凸显了根据所研究的生物学过程量身定制采集参数的优势，而这正是智能显微镜的核心宗旨。

[图 7.2未转载，可在原书查看](https://bioimagingai.janelia.org/7-smart-microscopy.html#fig-spatial-and-temporal-scale)

**图 7.2：** **生物学事件的空间与时间尺度** 图中按特征空间尺度（nm–mm）与时间尺度（µs–天）标定了各类典型生命过程的位置，涵盖离子通道开放、内吞作用、细胞分裂、细胞凋亡以及斑马鱼胚胎发育等过程。本图使用 BioRender 绘制。图片来源：灵感源自 Daetwyler & Fiolka 的文献图 2 &#91;[194](../bioimagingai-references/#ref-194)&#93;。

一旦确定了待测事件的时空尺度，便可以据此遴选合适的显微成像模态。不同的成像技术在空间分辨率、时间分辨率、成像深度与光毒性之间各有权衡。宽场、转盘共聚焦与光片显微成像通常具备较高的时间分辨率，非常适合捕获快速动态过程，同时兼具不同程度的三维体成像能力与中等空间分辨率。相比之下，以受激发射损耗（STED）显微成像为代表的超分辨技术虽能解析极其精细的空间细节，却往往以牺牲采集速度并增加光毒性为代价 &#91;[134](../bioimagingai-references/#ref-134)&#93;。而无标记成像方法（尽管本章不作深入展开）则能够基于样本的固有物理属性提供互补的图像衬度，同时最大限度地减少光漂白（**强光照射导致荧光团永久性淬灭**）与光毒性（**光照引发活细胞应激甚至损伤**） &#91;[195](../bioimagingai-references/#ref-195)&#93;。

无论采用何种成像模态，生物学事件都必须在采集到的数据中表现为可检测且稳定一致的信号变化。有些事件直接体现为形态学转变，如细胞迁移、细胞膜重塑、细胞器重组或蛋白质复合体结构变化；另一些事件则更适合借助荧光生物传感器来监测，这些传感器能够报告酶活性、离子浓度、代谢物水平或膜电位等生化状态，并可通过荧光强度或荧光寿命的变化等图像衍生信号进行测量。无论哪种情况，实测信号都充当了一个代理指标，为底层生物学事件提供间接但可解释的代理读出信号。

通过选择与所关注时空尺度相匹配的成像策略，研究者可以确保生物学目标与事件的核心特征在采集数据中得到忠实表征。而接下来的挑战在于确定特定事件究竟在何时、何地发生。在后续章节中，我们将探讨如何借助计算方法来实现[目标](../bioimagingai-glossary/#目标检测object-detection)与[事件检测](../bioimagingai-glossary/#事件检测event-detection)，从而攻克这一难题。

## 智能显微镜中自动目标检测的基础

在现代深度学习方法兴起之前，显微图像中的目标检测通常依赖图像处理与机器学习操作的组合。尽管具体算法各异，绝大多数方法都遵循一套共通的流程：首先，将目标从背景中分离出来 &#91;[196](../bioimagingai-references/#ref-196)&#93;；其次，从每个目标中提取定量特征；最后，利用这些特征将目标划分为具有生物学意义的类别 &#91;[197](../bioimagingai-references/#ref-197), [18](../bioimagingai-references/#ref-18)&#93;。

目标检测算法的核心任务，是在图像中识别出各个目标并刻画其空间位置与覆盖范围。[图 7.3](#智能显微镜中自动目标检测的基础) (A) 展示了一系列具有代表性的生物学目标——包括细胞核、胞质 RNA 与核仁、线粒体以及其他细胞结构，它们在空间分布、尺寸大小与形态特征上均存在显著差异。一般来说，目标检测流程会通过输出以下一项或多项信息来表征每一个检出的目标：

1. 每个目标的[质心坐标（Centroid Coordinate）](../bioimagingai-glossary/#质心坐标centroid-coordinate)
2. 指示目标范围的[边界区域（Bounding Region）](../bioimagingai-glossary/#边界区域bounding-region)坐标
3. 描述目标身份的[类别标签（Class Label）](../bioimagingai-glossary/#类别标签class-label) &#91;[198](../bioimagingai-references/#ref-198)&#93;

在众多经典检测流程中，第一步通常是图像分割，即把图像中的像素划分为“目标”与“背景”两部分（[图 7.3B](#智能显微镜中自动目标检测的基础)）。一种常见做法是阈值分割：将亮度高于某一阈值的像素归为前景，其余归为背景，从而生成一张[二值掩膜（Binary Mask）](../bioimagingai-glossary/#二值分割binary-segmentation)。然而，仅靠信号强度往往难以将彼此紧邻的目标彻底分离开来，因此还需进一步施加形态学操作（例如腐蚀、膨胀或分水岭算法）来精细修正目标边界，把原本看似粘连在一起的相邻目标逐一区分开。关于目标分割的更深入探讨，请参阅[第 9 章](../bioimagingai-9-train-models/)。

完成目标分割后，便可借助 CellProfiler &#91;[197](../bioimagingai-references/#ref-197)&#93; 等工具，从掩膜圈定的原始图像区域或掩膜本身中提取单个目标的定量测量指标。常用特征涵盖信号强度、面积、周长、[形状描述符（Shape Descriptors）](../bioimagingai-glossary/#形状描述符shape-descriptors)、[纹理特征（Texture Measurements）](../bioimagingai-glossary/#纹理texture)以及与周围结构的空间位置关系等 &#91;[199](../bioimagingai-references/#ref-199)&#93;。这些测量值最终汇总成一个**[特征向量（Feature vector）](../bioimagingai-glossary/#特征向量feature-vector)**，从数值层面精确刻画每个目标（[图 7.3B](#智能显微镜中自动目标检测的基础)）。

![图 7.3](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/7-smart-microscopy_files/Fig3_feature_vector_from_raw_image_data.jpg)

*图片注明：Rohban 等，Systematic morphological profiling of human gene and allele function via Cell Painting，图 1，https://doi.org/10.7554/eLife.24060；© 2017 Rohban et al.；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。此处沿用原书中的图像版本，并将图注译为中文。*

**图 7.3：** **从图像数据构建特征向量的流程** (A) 采集的代表性荧光图像展示了五种不同的细胞区室与结构：细胞核（DNA）、胞质 RNA/核仁（RNA）、内质网（ER）、线粒体以及肌动蛋白、高尔基体与质膜（AGP）。(B) 图像采集完成后，通过对单个细胞与细胞核进行分割以界定细胞边界，进而提取 (A) 中各类目标的定量特征。这些测量指标被整合成高维形态学特征谱，随后可利用降维与聚类方法加以分析，从而比较不同实验条件下的细胞响应，并支撑下游生物学推断。本图根据 Rohban et al. 的文献图 1 &#91;[200](../bioimagingai-references/#ref-200)&#93; 按 CC BY 许可协议转载。

最后一步是[分类（Classification）](../bioimagingai-glossary/#分类classification)，即将特征向量指派到具有生物学意义的类别中 &#91;[201](../bioimagingai-references/#ref-201), [202](../bioimagingai-references/#ref-202), [203](../bioimagingai-references/#ref-203)&#93;。在较为简单的应用场景中，分类可以通过人工设定的规则来实现——例如，将尺寸超过特定阈值的目标与较小目标区分开。但随着测量特征维度的不断增加，靠人工为每个特征逐一设定截断阈值会变得愈发棘手。为此，研究者引入了机器学习方法，直接从数据中自动学习分类规则。[感知机（Perceptron）](../bioimagingai-glossary/#感知机perceptron) &#91;[204](../bioimagingai-references/#ref-204)&#93;（参见[第 4 章](../bioimagingai-4-architectures/)）、[支持向量机（Support Vector Machine, SVM）](../bioimagingai-glossary/#支持向量机support-vector-machine-svm) &#91;[13](../bioimagingai-references/#ref-13)&#93; 等分类器 &#91;[205](../bioimagingai-references/#ref-205)&#93;，能够在多维特征空间中学习出用于分隔不同特征向量簇的决策边界。举例而言，分类器可以综合多项形态学与信号强度测量指标，自动区分正常细胞与癌细胞（[图 7.4](#智能显微镜中自动目标检测的基础)）。相较于人工预设的规则，这种数据驱动学到的决策边界能够更充分地利用高维特征集，通常也对新数据具备更强的泛化能力 &#91;[206](../bioimagingai-references/#ref-206)&#93;。

![图 7.4](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/7-smart-microscopy_files/Fig4_SupervisedLearning.png)

*图片注明：细胞插图来自 NIAID NIH BioArt Source 的 [358](https://bioart.niaid.nih.gov/bioart/358)、[508](https://bioart.niaid.nih.gov/bioart/508)、[376](https://bioart.niaid.nih.gov/bioart/376) 和 [82](https://bioart.niaid.nih.gov/bioart/82)，标记为 Public Domain；原书结合这些素材绘制了本图。*

**图 7.4：** **分类器监督学习示意图** 随着新一轮训练迭代中不断引入更多带标签的正常细胞（蓝色）与癌细胞（橙色）样本，分类器逐步调整其决策边界，从而提升类别区分度。灵感源自 Rosenblatt &#91;[204](../bioimagingai-references/#ref-204)&#93;。细胞插图源自 NIAID NIH BioArt Source（编号 358、508、376 和 82，见 [https://bioart.niaid.nih.gov/bioart/](https://bioart.niaid.nih.gov/discover?bioartCategory=500041)）。

将机器学习融入经典目标检测流程，标志着显微成像从“自动化图像处理”向“自动化决策”迈出了关键一步。起初，机器学习分类器主要用于采集后的离线分析，对检测出的目标进行归类 &#91;[207](../bioimagingai-references/#ref-207), [208](../bioimagingai-references/#ref-208), [209](../bioimagingai-references/#ref-209)&#93;。随着计算能力的提升，这些分类方法开始反过来实时指导显微镜的硬件控制，使成像系统能够对检测到的目标作出即时响应 &#91;[210](../bioimagingai-references/#ref-210), [211](../bioimagingai-references/#ref-211), [212](../bioimagingai-references/#ref-212)&#93;。

*CellProfiler Analyst*（[提示 7.1](#智能显微镜中自动目标检测的基础)）正是这一演进第一阶段的典型代表。该平台实现了分割、特征提取与分类的自动化，使研究者能够基于高维[细胞形态特征谱（Cytoprofile）](../bioimagingai-glossary/#细胞形态特征谱cytoprofile)对大规模细胞群体进行定量表征。尽管机器学习显著提升了目标分类的准确率与可扩展性，但由此产生的决策依然局限于图像采集完成后的下游数据分析阶段。

*MicroPilot*（[提示 7.2](#智能显微镜中自动目标检测的基础)）则展现了演进的下一阶段：将目标检测直接嵌入图像采集过程之中 &#91;[213](../bioimagingai-references/#ref-213)&#93;。*MicroPilot* 不再局限于在成像结束后再对目标进行事后分类，而是利用实时检测结果直接引导数据采集。在一项基准测试研究中，该系统在连续四个夜晚的无人值守运行期间，自主识别并拍摄了 232 个有丝分裂期细胞；若要通过人工筛选获得同等规模的数据集，一名经验丰富的显微成像研究者往往需要耗费超过一个月的时间。[提示 7.2](#智能显微镜中自动目标检测的基础) 中的案例展示了自动目标检测如何突破分析环节的局限，转而主动控制图像采集流程——这正是迈向现代智能显微镜的关键一步。

上述两个案例以及当时绝大多数目标检测方法都有一个共同特点：机器学习算法都是基于特征向量而非原始图像像素进行运算与学习。因此，算法性能在很大程度上受制于上游分割与特征提取步骤的质量，而这些处理过程可能会丢弃原生图像结构中蕴含的生物学关键信息。此外，目标的[定位（Localization）](../bioimagingai-glossary/#定位localization)与[分类](../bioimagingai-glossary/#分类classification)被拆分为相互独立的两个阶段，进一步强化了“确定目标在哪里”与“判断目标是什么”之间的割裂。

随着模型架构的革新与计算算力的跃升，[端到端学习（End-to-end Learning）](../bioimagingai-glossary/#端到端学习end-to-end-learning)最终成为现实，使得目标定位与分类得以在一个统一框架内协同优化 &#91;[214](../bioimagingai-references/#ref-214)&#93;。这类方法直接从原始图像数据中学习特征表达，从而能够同步捕获空间位置信息与高层语义信息。再叠加更大规模成像数据集的涌现，这些技术突破极大地拓展了目标检测的能力边界，也为下一节即将介绍的现代深度学习方法奠定了基础。

> **提示 7.1：CellProfiler Analyst**
>
> *利用机器学习实现采集后“细胞形态特征谱分析”的半自动化*
>
> CellProfiler &#91;[197](../bioimagingai-references/#ref-197)&#93; 是一款用于在图像采集后进行生物图像自动分割、特征提取与下游分析的软件。尽管 CellProfiler 存在多个版本，但本案例展示了如何结合 CellProfiler Analyst 采用半自动机器学习方法实现目标检测 &#91;[207](../bioimagingai-references/#ref-207), [209](../bioimagingai-references/#ref-209), [215](../bioimagingai-references/#ref-215)&#93;。在检测阶段，系统首先从原始图像数据中自动提取特征向量，在此被称为[细胞形态特征谱](../bioimagingai-glossary/#细胞形态特征谱cytoprofile)（[图 7.5A](#智能显微镜中自动目标检测的基础)）。随后，研究人员人工从数据中筛选出感兴趣的表型，由软件据此构建用于对细胞形态特征谱进行评分的分类规则。为实现分类自动化，用户针对每项成像实验训练一个监督机器学习模型——具体而言，是将 [Boosting 算法（Boosting Algorithm）](../bioimagingai-glossary/#boosting-算法boosting-algorithm)应用于一组[浅层决策树（Shallow Decision Trees）](../bioimagingai-glossary/#浅层决策树shallow-decision-trees)构成的[集成模型（Ensemble）](../bioimagingai-glossary/#集成模型ensemble) &#91;[15](../bioimagingai-references/#ref-15)&#93;（[图 7.5B](#智能显微镜中自动目标检测的基础)）。模型训练完成后，即可应用于新实验提取的特征向量，从而对高通量实验中的孔板样本进行评分（[图 7.5C](#智能显微镜中自动目标检测的基础)）。借助该方法，研究者共处理了 40,000 张荧光图像（涵盖 830 万个细胞），并从中成功检测并分类出 14 种不同的表型，例如多种肌动蛋白分布模式以及不同的细胞周期状态（[图 7.5D](#智能显微镜中自动目标检测的基础)）。
>
> [图 7.5未转载，可在原书查看](https://bioimagingai.janelia.org/7-smart-microscopy.html#foundations-of-automated-object-detection-in-smart-microscopy)
>
> **图 7.5：** **用于高内涵图像分析的半自动 CellProfiler Analyst 工作流概览** (A) 经 CellProfiler 完成自动图像分割与特征提取后，每个检出的细胞都由一个高维特征向量（即细胞形态特征谱）来表征。(B) 用户通过交互方式标注示例细胞，用于训练监督机器学习分类器以识别感兴趣的表型。(C) 将训练好的分类器应用于大规模成像数据集，对细胞进行逐一评分。(D) 自动分类所得的代表性表型示例，包括肌动蛋白排布模式与有丝分裂细胞周期状态。经 PNAS 许可，根据 Jones et al. &#91;[215](../bioimagingai-references/#ref-215)&#93; 转载：分图 A–C 源自原文图 1，分图 D 源自原文图 3 与图 4。
>

> **提示 7.2：MicroPilot**
>
> *将目标检测直接融入自动化成像实验流程*
>
> 与成像结束后再进行离线分析不同，MicroPilot 利用机器学习模型对低分辨率预扫图像中的结构进行实时分类（[图 7.6A](#智能显微镜中自动目标检测的基础)）。系统首先对低分辨率预览扫描图像进行分割并生成特征向量（[图 7.6B](#智能显微镜中自动目标检测的基础)）。一旦机器学习模型识别并分类出感兴趣的结构，软件便会自动触发预先设定的成像实验流程（[图 7.6B](#智能显微镜中自动目标检测的基础)）。整个过程完全无需人工干预，所触发的操作既可以是采集高分辨率延时视频，也可以是执行复杂的基于激光的微扰操作（如光漂白或蛋白质消融）。
>
> [图 7.6未转载，可在原书查看](https://bioimagingai.janelia.org/7-smart-microscopy.html#foundations-of-automated-object-detection-in-smart-microscopy)
>
> **图 7.6：** **基于 MicroPilot 的机器学习引导自主显微成像** (A) MicroPilot 工作流概览：系统自动分析低分辨率预扫图像，以检测并分类感兴趣的细胞。当识别到特定表型时，软件会自主触发预设的成像实验（如高分辨率成像或基于激光的微扰操作），完成后随即返回预筛循环。(B) *左图*：对低分辨率预览图像进行分割以识别单个细胞。*中图*：从每个分割出的目标中提取定量形态学特征。*右图*：SVM 分类器将每个细胞归入相应表型类别。随后，这些分类结果被用于实时决策，以控制后续显微镜的图像采集。根据 Conrad et al. 的文献图 1 &#91;[213](../bioimagingai-references/#ref-213)&#93; 转载，并[经 SNCSC 许可](https://bioimagingai.janelia.org/7-smart-microscopy.html)。

## 用于目标与事件检测的深度学习

向端到端学习的演进，始于能够直接从原始图像中提取特征的神经网络——这一浪潮以[卷积神经网络（Convolutional Neural Networks, CNNs）](../bioimagingai-glossary/#卷积神经网络convolutional-neural-networks-cnns)为起点，并在近年来进一步扩展至 [Transformer 架构](../bioimagingai-glossary/#transformer-模型transformer-models)。尽管 CNN 早在 20 世纪 80 年代便已问世，但其真正走向广泛应用则得益于 2010 年启动的 ImageNet 大规模视觉识别挑战赛——该竞赛引入了规模庞大且高度标准化的数据集，并确立了严谨可靠的评价指标 &#91;[216](../bioimagingai-references/#ref-216), [217](../bioimagingai-references/#ref-217)&#93;。

诸如 *ImageNet* 之类的早期数据集通常每张图像仅包含一个位于画面中央的单一目标；随着时间推移，数据集逐渐演变为每张图像包含多个目标。因此，*AlexNet* &#91;[20](../bioimagingai-references/#ref-20)&#93; 和 *ResNet* &#91;[218](../bioimagingai-references/#ref-218)&#93; 等经典模型最初主要用于单目标分类与定位任务（[图 7.7A](#用于目标与事件检测的深度学习)）。此后，这些架构框架被进一步拓展，能够同时对图像中的多个目标进行分类与定位，从而胜任真正的多目标检测任务。关于这些网络架构构建原理的更多细节，请参阅[第 4 章](../bioimagingai-4-architectures/)。

[图 7.7未转载，可在原书查看](https://bioimagingai.janelia.org/7-smart-microscopy.html#fig-object-detection)

**图 7.7：** **目标检测架构的演进历程** (A) 图像分类与定位等单目标任务。(B) 多目标、多步骤检测流程，包括将目标定位与分类拆分开来的滑动窗口法和候选区域生成法。(C) 多目标、单阶段检测器，在单个端到端模型中同步预测目标位置、置信度分数与类别标签。图片来源：分图 A–B 中的图片源自 Pexels（CC0 协议）；分图 C 重印自文献 &#91;[219](../bioimagingai-references/#ref-219)&#93; 图 2，并[经 IEEE Proceedings 许可](https://bioimagingai.janelia.org/7-smart-microscopy.html)。

### 目标检测技术的演进

多目标、多步骤检测通常包含三个核心环节：候选区域生成（Candidate Region Proposal）、区域分类以及对分类结果的精细修正。搜索图像候选区域最直观的方式，是用滑动窗口逐块迭代扫描整幅图像 &#91;[220](../bioimagingai-references/#ref-220), [221](../bioimagingai-references/#ref-221), [16](../bioimagingai-references/#ref-16), [222](../bioimagingai-references/#ref-222)&#93;，再将每个窗口送入分类器逐一评估（[图 7.7B](#用于目标与事件检测的深度学习)）。而更加高效的策略则来自 2014 至 2017 年间诞生的*基于区域的卷积神经网络（Region-based CNN, R-CNN）*系列模型——它们不再盲目穷举，而是主动在图像中生成高概率的候选区域以供分类（[图 7.7B](#用于目标与事件检测的深度学习)） &#91;[214](../bioimagingai-references/#ref-214), [223](../bioimagingai-references/#ref-223), [224](../bioimagingai-references/#ref-224)&#93;。

继滑动窗口和基于区域的方法之后，[单阶段检测（Single-shot Detection）](../bioimagingai-glossary/#单阶段检测single-shot-detection)范式应运而生——它在单次[前向传播（Forward Pass）](../bioimagingai-glossary/#前向传播forward-pass)中即可同时完成检测与分类（[图 7.7C](#用于目标与事件检测的深度学习)）。其中应用最为广泛的代表便是 *You Only Look Once*（YOLO）系列模型，它将目标定位与分类转化为固定网格上的联合优化问题 &#91;[219](../bioimagingai-references/#ref-219), [225](../bioimagingai-references/#ref-225), [226](../bioimagingai-references/#ref-226), [227](../bioimagingai-references/#ref-227), [228](../bioimagingai-references/#ref-228)&#93;。不过，尽管 YOLO 协同完成了分类与定位，YOLO 模型的限速步骤（即性能瓶颈）在于对候选边界框的后处理 &#91;[229](../bioimagingai-references/#ref-229)&#93;。

上述基于 CNN 的模型非常擅长检测生物图像中微小且彼此分离的局部特征，如荧光斑点（Puncta）、细胞核或其他局域化信号。然而，CNN 往往难以捕捉更大尺度的全局空间关联，例如组织微环境中的多细胞表型。相比之下，以自然语言处理领域为代表的 [Transformer 模型（Transformer Models）](../bioimagingai-glossary/#transformer-模型transformer-models) &#91;[83](../bioimagingai-references/#ref-83)&#93;，能够借助[自注意力（Self-attention）](../bioimagingai-glossary/#自注意力self-attention)机制一次性处理全部输入信息。在图像领域，*Vision Transformer*（ViT） &#91;[22](../bioimagingai-references/#ref-22)&#93; 便打破了 CNN 的局部限制，得以一次性处理整幅图像。与早期分类网络向检测任务的拓展类似，*DEtection TRansformer*（DETR） &#91;[230](../bioimagingai-references/#ref-230)&#93; 和 *RT-DETR* &#91;[231](../bioimagingai-references/#ref-231)&#93; 等检测模型将 Transformer 架构引入目标检测，使模型无需依赖候选区域生成、固定网格划分或繁琐的后处理步骤，即可直接推断复杂的空间关系。

> **注：Transformer 模型**
>
> 鉴于 Transformer 架构本身较为复杂，我们向感兴趣的读者推荐以下视频讲解资源：
>
> * [清晰解析 Transformer 神经网络——ChatGPT 的基石（Transformer Neural Networks, ChatGPT's foundation, Clearly Explained!!!）](https://www.youtube.com/watch?v=zxQyTK8quyY)
> * [Vision Transformers 全景解析：原理与高效之谜（Vision Transformers - The big picture of how and why it works so well）](https://www.youtube.com/watch?v=l4KitGnDXxo)

### 将目标检测拓展至事件检测

无论是基于区域生成、单阶段还是基于 Transformer 的架构，绝大多数目标检测模型本质上都是针对单张二维（2D）图像设计的，将每一帧视为彼此孤立的输入。然而，事件是在时间流中动态演化的，因此需要模型能够跨越连续的图像序列——例如二维加时间（2D+t）图像栈——进行时序推理，而非仅仅审视单帧画面。总体而言，从连续图像序列中检测事件主要有以下几种策略：

1. **解耦的目标检测与时序关联**：利用机器学习目标检测器对时间序列栈中的每一帧分别进行独立检测，随后通过后处理算法或反馈回路，将跨帧的检测结果串联起来构成完整事件 &#91;[232](../bioimagingai-references/#ref-232)&#93;。
2. **逐帧检测结合时序机器学习模型**：先在各帧中检测目标，再引入序列模型——例如[循环神经网络（RNN）](../bioimagingai-glossary/#循环神经网络rnn)或[长短期记忆网络（LSTM）](../bioimagingai-glossary/#长短期记忆网络lstm)——来捕捉时间维度上的依赖关系，进而对动态转变过程进行分类 &#91;[233](../bioimagingai-references/#ref-233), [234](../bioimagingai-references/#ref-234)&#93;。
3. **同步时空联合检测**：将 2D+t 序列中的多帧图像同时送入网络，使模型能够直接输出具备时间感知能力的预测结果，如 2D+t 边界框或事件类别标签 &#91;[235](../bioimagingai-references/#ref-235)&#93;。

将专为[自然图像（Natural Image）](../bioimagingai-glossary/#自然图像natural-image)数据优化的机器学习方法直接迁移到显微成像领域往往颇具挑战，因为两者在图像本质上截然不同 &#91;[236](../bioimagingai-references/#ref-236)&#93;。生物图像信号（尤其是荧光信号）通常在高度均一的背景中显得极为稀疏；此外，不同于交通车流等具有高度规律性的日常视频，生物学过程往往罕见、异步且不可重复。在下一节中，我们将重点阐明在显微成像中实现事件检测与其他机器学习图像算法相比有何独特考量。

## 构建目标与事件检测模型

### 真值与数据标注

机器学习模型的性能从根本上取决于训练样本的质量。在模型能够学会检测生物学目标或事件之前，必须先将具体的实验目的转化为一组带有标注的样本，通常称为[真值（Ground Truth）](../bioimagingai-glossary/#真值ground-truth)。这些标注明确界定了模型应当从输入图像数据中预测出的输出内容，例如目标的空间位置、类别身份、事件是否发生，或是生物学转变发生的确切时刻。关于如何设计模型输出，请参阅[第 2 章](../bioimagingai-2-primer/)和[第 4 章](../bioimagingai-4-architectures/)；关于如何构建高质量[训练数据集](../bioimagingai-glossary/#训练数据training-data)，请参阅[第 5 章](../bioimagingai-5-training-data/)。

在目标检测任务中，标注通常用于描述感兴趣结构的空间位置与类别身份，例如标出中心体（**在细胞分裂中负责组织微管的细胞器**）的坐标位置，或勾勒细胞及细胞器的边界。而事件检测则引入了额外的时间维度：标注不仅需要指明目标“是什么”和“在哪里”，还必须精确标定事件“何时开始”以及“何时结束”。例如，标注线粒体分裂事件时，必须准确判定单个线粒体一分为二、形成两个子代结构的精确帧位（[图 7.1](#勾勒事件检测的全局图景)） &#91;[210](../bioimagingai-references/#ref-210), [234](../bioimagingai-references/#ref-234)&#93;。

构建真值标注往往是整个模型开发周期中最为耗时的环节。一套高质量的数据集可能需要数百甚至数千个经过人工精细标注的样本，同时还必须涵盖充分的表型多样性。对于目标检测而言，标注者需要覆盖形态各异的目标外观及多样的实验条件；而对于事件检测来说，瓶颈往往源于事件本身在样本中的稀缺性，因此最大的挑战常常在于能否获取足够数量的罕见事件样本。此外，生物成像自身的特性也让数据标注愈加复杂：高质量标注高度依赖无偏见的专家判读，标注者不仅要将真实信号与背景噪声区分开来，识别出极其细微的形态学特征，还必须在千差万别的实验条件下始终贯彻一致的标注标准。

不仅如此，生物学领域的真值很少是绝对客观的，其内在变异性往往呈现多维度特征：目标的边界可能本就模糊弥散，不同专家对同一事件的定义也可能存在分歧。成像条件、制样方法、荧光团表达水平以及生物个体自身的差异，更会进一步削弱标注的一致性。因此，训练数据集中往往不可避免地包含一定程度的不确定性，而这种不确定性最终将直接影响模型的性能表现与评估。

### 事件检测的独特挑战

上述诸多共性挑战在事件检测中会被进一步放大。由于事件在时间维度上动态展开，标注者不仅要判断事件是否发生，还必须界定其精确的时间边界。当生物学转变过程较为平缓或缺乏明确界限时，这一要求便会带来显著的歧义。例如，在线粒体分裂过程中，对于收缩究竟在哪个时间步开始清晰可见、膜切断又在何时发生，多位专家之间也常常存在分歧。时间采样同样至关重要：如果成像采集速度过慢，关键的动态转变过程便可能被完全遗漏。

此外，由于具有生物学意义的事件往往仅占所记录视频帧的极小一部分，事件检测数据集很容易出现严重的[类别不平衡（Class Imbalance）](../bioimagingai-glossary/#均衡数据集balanced-dataset)。同时，事件标注往往依赖于分散在多个成像通道或模态中的信息，要求标注者必须同步解读空间、时间与分子层面的上下文线索。这些难点使得事件标注的门槛远高于静态目标标注，也促使研究者广泛采用交互式标注工具 &#91;[197](../bioimagingai-references/#ref-197), [18](../bioimagingai-references/#ref-18), [128](../bioimagingai-references/#ref-128), [129](../bioimagingai-references/#ref-129)&#93;、[弱监督（Weak Supervision）](../bioimagingai-glossary/#弱监督学习weakly-supervised-learning) &#91;[237](../bioimagingai-references/#ref-237)&#93; 或[人机协同（Human-in-the-loop）](../bioimagingai-glossary/#人机协同human-in-the-loop)工作流程 &#91;[238](../bioimagingai-references/#ref-238)&#93;，以兼顾标注效率与一致性。

### 模型训练

真值数据集构建完成后，下一步便是训练模型，使其能够准确预测目标的位置、身份类别或事件的发生（另见[第 4 章](../bioimagingai-4-architectures/)和[第 9 章](../bioimagingai-9-train-models/)）。训练以迭代循环的方式推进：模型先对输入图像做出预测，随后将预测结果与对应的真值标注进行比对，并调整内部参数以尽可能缩小二者之间的差异。参数更新通过[反向传播](../bioimagingai-glossary/#反向传播backpropagation) &#91;[99](../bioimagingai-references/#ref-99)&#93; 算法完成——该算法会计算模型中每个参数对预测误差的贡献程度，并据此更新相应的参数值。整个模型优化过程由一个或多个[损失函数](../bioimagingai-glossary/#损失函数loss-function)引导，用以量化模型在目标定位、分类或目标存在性判断等任务上的预测误差（[表 7.1](#模型训练)）。

为了评估模型在训练数据之外的泛化能力，研究者通常会将真值数据集划分为相互独立的训练集、[验证集](../bioimagingai-glossary/#验证数据validation-data)和[测试集](../bioimagingai-glossary/#测试数据test-data)。训练集用于优化模型参数；每完整遍历一遍训练集后，便使用验证集周期性地评估模型在未见过数据上的表现。验证结果可为训练决策提供依据，例如何时终止训练，或在多轮训练之间如何调整模型配置。然而，由于这些决策本身受到验证集表现的影响，因此还必须预留第三份独立的测试集用于最终评估。有关这些不同数据集的更多信息，请参阅[第 5 章](../bioimagingai-5-training-data/)。随后，研究者会借助[精确率](../bioimagingai-glossary/#精确率precision)和[召回率](../bioimagingai-glossary/#召回率recall)等指标来评估模型性能，衡量测试数据上的预测结果与真值标签之间的吻合程度 &#91;[206](../bioimagingai-references/#ref-206)&#93;。有关模型性能评估的更多信息，请参阅[第 10 章](../bioimagingai-10-output-quality/)。

| **类型** | **说明** | **示例** |
| --- | --- | --- |
| 定位损失 | 衡量预测边界框与真实边界框的接近程度 | [L1](https://docs.pytorch.org/docs/main/generated/torch.nn.modules.loss.L1Loss.html)；[L2 或均方误差（MSE）](https://docs.pytorch.org/docs/main/generated/torch.nn.MSELoss.html#torch.nn.MSELoss?highlight=mse%20loss)；[交并比（IoU）](../bioimagingai-glossary/#交并比iou) &#91;[239](../bioimagingai-references/#ref-239), [240](../bioimagingai-references/#ref-240)&#93; |
| 分类损失 | 将检测到的每个目标归入正确的类别 | 交叉熵（见[第 4.2 节](../bioimagingai-4-architectures/#损失函数)）；Focal 损失 &#91;[241](../bioimagingai-references/#ref-241)&#93; |
| 目标存在性损失（Objectness Losses） | 预测边界框内是否存在目标 | [二元交叉熵](../bioimagingai-glossary/#二元交叉熵binary-cross-entropy)；[Focal 二元交叉熵](https://www.tensorflow.org/api_docs/python/tf/keras/losses/BinaryFocalCrossentropy) |

**表 7.1：** 目标检测模型中的损失函数示例

模型开发通常分为探索与优化两个阶段。在探索阶段，核心目的在于验证模型能否利用现有数据学会解决所关注的生物学问题。研究者往往会从一个规模较小但具有代表性的数据集入手，选用 [*U-Net*](../bioimagingai-glossary/#u-net) &#91;[29](../bioimagingai-references/#ref-29)&#93;、*Mask R-CNN* &#91;[242](../bioimagingai-references/#ref-242)&#93; 或 *YOLO* &#91;[219](../bioimagingai-references/#ref-219)&#93; 等成熟架构。在有限数据集上进行短周期的试训，即可判断模型是否能够收敛、是否能输出具有生物学意义的预测结果，或者是否显现出明显的[过拟合](../bioimagingai-glossary/#过拟合overfitting)迹象——即模型过度拟合了训练数据，却无法泛化到未见过的数据集上。这些早期试探性实验有助于在投入大量精力进行优化之前，尽早暴露出潜在障碍。

### 模型改进与优化

一旦可行性得到验证，工作重心便转向提升模型的性能与鲁棒性。在许多情况下，最行之有效的策略是扩充并完善标注数据集，因为模型的性能上限从根本上受限于训练样本的质量与多样性。补充更多标注、精细化修订标签，以及纳入不同实验条件下采集的数据，都有助于提升模型的泛化能力。当标注数据稀缺时，还可以利用模拟数据集、[数据增强](../bioimagingai-glossary/#数据增强data-augmentation)或预训练模型来引导模型初步学习，从而降低对人工标注的需求。关于如何查找现有工具，[第 8 章](../bioimagingai-8-existing-tools/)进行了深入讨论。

随着模型开发的深入，研究者还可以引入更加复杂的网络架构。三维卷积网络能够更充分地挖掘三维体成像数据的空间信息，而循环网络或基于 Transformer 的架构则擅长融合事件检测所必需的时间维度信息。这类方法使模型能够捕捉复杂的时空关联，而这些关系往往难以通过经典目标检测流程来有效表征。

模型优化还常常受到计算资源的制约。在高分辨率、三维体成像或延时显微成像数据集上训练深度学习模型，往往需要数小时乃至数天的计算时间，这限制了新科学假设的验证速度。因此，模型开发通常是一个迭代演进的过程，需要在多轮训练周期中不断评估数据质量、模型架构和训练策略的改进成效。随着数据集与模型规模的不断扩大，研究者可能需要从单台工作站训练迁移至能够支撑大规模实验的高性能计算平台或云端计算资源。有关查找和使用云端工具的信息，请参阅[第 9 章](../bioimagingai-9-train-models/)。

归根结底，成功的模型开发取决于在生物学相关性、标注质量、模型复杂度与计算成本之间取得平衡。对于事件检测而言，这些权衡尤为关键——时间动态特性、类别不平衡以及标注不确定性，使其面临着比常规目标检测任务更为严峻的额外挑战。

## 智能显微镜中的实时事件检测

在智能显微镜工作流程中，事件检测既可以在图像采集完成之后执行，也可以在图像采集过程中同步进行。这两种途径通常分别称为*事后*分析与*实时*分析，它们的差异不仅体现在[推理（Inference）](../bioimagingai-glossary/#推理inference)发生的时机，更在于检测结果能否反过来影响实验进程本身。

在[事后分析（A-posteriori Analysis）](../bioimagingai-glossary/#事后分析a-posteriori-analysis)中，事件是在完整数据集采集并存储完毕之后才被识别出来的。这一方式摆脱了仪器采集速度的束缚，能够从容运行计算密集型算法，非常适合用于回顾性分析、科学假设生成以及机器学习模型开发。然而，由于检测发生在实验结束之后，分析结果无法对图像采集过程或实验条件施加任何干预。

相比之下，[实时分析（Real-time Analysis）](../bioimagingai-glossary/#实时分析real-time-analysis)在获取图像数据的同时即开展处理。事件检测不再仅仅作为下游分析工具存在，而是直接融入了成像工作流程本身。当光毒性、数据存储需求或仪器通量限制了连续高分辨率成像的可行性时，实时分析的价值便尤为凸显。由于实时推理有着严格的时间约束，因此必须依赖高效算法，使其能够基于尚不完整且持续动态演化的实时数据流做出可靠预测。

实时事件检测的核心优势在于赋能自适应显微成像（Adaptive Microscopy）。通过在生物事件发生的同时完成识别，系统可以动态调整成像参数，将有限的采集资源聚焦于信息量最丰富的区域、目标或时间窗口。这一策略不仅能减少对样品的无谓光照暴露、最大限度减轻光漂白与光损伤，还能显著降低无效冗余数据的采集。由此，实验往往得以持续更长时间，同时产出体积更小、信息密度却更高的数据集。

*混合事件驱动采集*（[提示 7.3](#智能显微镜中的实时事件检测)）生动展现了自适应显微成像在捕获稀有且瞬时事件、同时大幅减少不必要荧光激发方面的优势 &#91;[234](../bioimagingai-references/#ref-234)&#93;。该框架利用低光毒性的成像模态持续监测样本，仅在检测到目标事件时才选择性地触发荧光成像；与连续荧光采集相比，该方案显著提高了长时程成像过程中的细胞存活率。

实时检测还使闭环实验（Closed-loop Experimentation）成为可能。检测到的事件可以即时触发一系列下游操作，例如目标追踪、高分辨率成像、实验微扰或自动分类。从更宏观的视角来看，显微镜能够借助实时流入的观测信息来指导后续的采集决策，从而使图像采集从一种被动的数据记录过程，跃升为主动的、以信息为导向的测量策略。这正是智能显微镜理念的核心所在。

不过，实时事件检测依然面临诸多挑战：模型往往需要在有限的硬件资源下运行，并应对充满噪声的生物学数据，同时在检测准确率与计算延迟之间做出权衡。此外，在某一成像模态或生物体系中表现优异的策略，未必能直接迁移至其他体系，这为稳定可靠的部署带来了困难。再者，尽管不确定性估计对于减少假阳性（False Positives）和漏检事件具有潜在价值，但目前很少被纳入采集决策之中。要攻克这些难题，仍需机器学习方法、显微镜控制软件以及软硬件一体化集成的持续进步。

*自动化早期泛化蛋白聚集起始检测*（[提示 7.4](#智能显微镜中的实时事件检测)）直面了阻碍实时智能显微镜广泛普及的两大壁垒：计算效率与泛化能力。该研究证明，深度学习模型即便仅使用大幅缩减的时间与空间输入，依然能维持极高的事件检测准确率，从而使实时推理能够在更为普通的计算硬件上得以实现。研究还进一步表明，该框架无需迁移学习即可跨越不同的显微镜平台与成像模态实现泛化，充分说明事件驱动显微成像完全有潜力走出高度定制化的专用实验系统，走向更广泛的应用。

综合来看，这些进展与挑战共同勾勒出事件检测从回顾性分析工具向实时实验控制机制演进的清晰脉络。通过赋予显微镜在生物过程展开之际自主做出响应的能力，事件驱动显微成像标志着成像系统向智能化与自适应化迈出了关键一步。

> **提示 7.3：混合事件驱动采集（Hybrid Event Driven Acquisition, EDA）**
>
> *面向稀有事件细胞友好型检测的智能混合显微成像*
>
> Hybrid-EDA &#91;[234](../bioimagingai-references/#ref-234)&#93; 是一款实时事件检测与采集工具，旨在破解荧光显微成像中的一个根本性权衡：如何在获取足够信号的同时最大限度降低光损伤。该框架将连续巡检与事件捕获分离开来——它首先采用光毒性极低的无标记成像模态（相差显微成像）对样品进行持续监测；一旦神经网络从相差图像的细微结构线索中识别出目标事件，系统便会立即触发荧光成像（[图 7.8A](#智能显微镜中的实时事件检测)）。与连续荧光监测相比，这一策略大幅减轻了细胞承受的光毒性负担（[图 7.8B](#智能显微镜中的实时事件检测)）。
>
> 研究者以线粒体分裂及细胞器接触的检测为例，验证了这一策略的有效性。在相差成像中检测线粒体分裂颇具挑战：作为一种无标记成像模态，相差成像会将整个细胞的全貌连同线粒体一并收入视野，因此分裂发生前的细微结构变化极易淹没在大量无关背景特征之中。为此，作者为 U-Net 引入了跨帧时间记忆机制，使其能够持续追踪候选位点的动态演化，而非孤立地评估每一帧画面。Hybrid-EDA 成功捕获到了那些若采用连续荧光成像则极易因加速光损伤而难以分辨的快速、脆弱的生理信号。例如，研究者利用电位敏感染料 TMRE，在发生线粒体收缩的位点处清晰记录到了膜电位的动态变化（[图 7.9](#智能显微镜中的实时事件检测)）。
>
> ![图 7.8](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/7-smart-microscopy_files/Fig8_case_study3_Hybrid_EDA.png)
> 
> *图片注明：Stepp 等，Smart hybrid microscopy for cell-friendly detection of rare events，图 1，https://doi.org/10.1038/s41467-025-68168-4；© The Author(s) 2026；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。此处沿用原书中的图像版本，并将图注译为中文。*
>
> **图 7.8：** **Hybrid-EDA 在活细胞成像中平衡光毒性与事件捕获** （A）Hybrid-EDA 的运行逻辑：神经网络持续评估相差图像帧，仅在检测到事件时才触发切换至相差与荧光联合成像模式，事件结束后随即切回纯相差监测。（B）在连续荧光照明、相差照明以及无照明条件下，约 30 分钟内的细胞存活率变化曲线。连续荧光会导致细胞活力迅速丧失，而相差成像下的细胞存活率则与无照明对照组相当。引自 Stepp et al. &#91;[234](../bioimagingai-references/#ref-234)&#93; 图 1（依据 CC BY 许可协议使用）。
>
> ![图 7.9](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/7-smart-microscopy_files/Fig9_case_study3_Hybrid_EDA_mitochondria.png)
> 
> *图片注明：Stepp 等，Smart hybrid microscopy for cell-friendly detection of rare events，图 3 局部，https://doi.org/10.1038/s41467-025-68168-4；© The Author(s) 2026；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。原书选用了原图局部；此处沿用该版本，并将图注译为中文。*
>
> **图 7.9：** **关联成像揭示线粒体收缩位点处的局部膜电位下降** *上*：相差时间序列图像，显示了分裂前出现的收缩位点（箭头所指处）。*中*：神经网络输出的事件评分，该评分在收缩处超过阈值并触发荧光采集（品红色区域为荧光激活期）。*下*：同一时间段内的 TMRE 荧光成像结果，显示出短暂且在空间上高度受限的膜电位丧失（青色轮廓线标示区域），该变化在恢复前一直被局限在收缩位点的单侧。引自 Stepp et al. &#91;[234](../bioimagingai-references/#ref-234)&#93; 图 3（依据 CC BY 许可协议转载）。
>

> **提示 7.4：自动化早期泛化蛋白聚集起始检测（Automated Early Generalizing Protein Aggregation ONset, AEGON）**
>
> *利用 AEGON 开展蛋白聚集的纵向检测*
>
> AEGON 框架 &#91;[243](../bioimagingai-references/#ref-243)&#93; 利用快速荧光成像为后续更慢、实验条件更苛刻的布里渊显微成像（Brillouin microscopy）筛选候选生物事件——布里渊显微成像是一种基于光散射来测量生物样本力学特性的技术 &#91;[244](../bioimagingai-references/#ref-244)&#93;。研究者在经过充分表征的亨廷顿病（Huntington's disease）细胞模型中，通过识别 Httex1 蛋白聚集的起始过程验证了该框架。由于传统布里渊显微成像的通量有限，早期捕获此类事件一直是一大难题。在 AEGON 流程中，显微镜首先沿着预设的载物台空间位置网格快速采集荧光图像（[图 7.10A](#智能显微镜中的实时事件检测)），随后由深度学习模型实时将每幅图像分类为聚集事件或非事件（[图 7.10B](#智能显微镜中的实时事件检测)）。被预测存在事件的位置随后会被重新定位，并切换至经过优化的布里渊成像参数进行长时程纵向追踪监测（[图 7.10C](#智能显微镜中的实时事件检测)）。
>
> 该工作的一项重要贡献在于证明：只需大幅精简输入数据，依然可以实现高精度的实时事件检测，从而显著降低闭环显微成像的计算开销。研究者首先在四维（4D）图像栈上训练模型，并通过逐步减少时间点数量来系统性地降低输入数据的维度（[图 7.11A](#智能显微镜中的实时事件检测)）。随后，他们进一步削减了输入至视频 ViT（video ViT, ViViT）模型的 z 轴切面数量（[图 7.11B](#智能显微镜中的实时事件检测)）。结果显示，即使仅输入单个时间点和单个 z 轴切面，模型仍能保持 86% 的准确率，仅略低于输入单个时间点和 8 个 z 轴切面时所达到的 91%。这表明在更低的计算预算下，高性能事件检测依然可行。随后，经过优化的模型被部署用于荧光标记 Httex1 蛋白聚集的实时事件检测（[图 7.11C](#智能显微镜中的实时事件检测)）。这一自适应策略使得系统能够在初始事件被捕获后，自动触发明场与布里渊显微成像，对 Httex1 聚集过程进行纵向连续监测（[图 7.11D](#智能显微镜中的实时事件检测)）。
>
> ![图 7.10](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/7-smart-microscopy_files/Fig10_CaseStudy4_Aegon.png)
> 
> *图片注明：Ibrahim 等，Self-driving microscopy detects the onset of protein aggregation and enables intelligent Brillouin imaging，图 1，https://doi.org/10.1038/s41467-025-60912-0；© The Author(s) 2025；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。原书选取并重排了原图内容；此处沿用该版本，并将图注译为中文。*
>
> **图 7.10：** **面向自动化早期泛化蛋白聚集起始检测（AEGON）的自主驱动显微成像工作流程** （A）显微镜在扫描载物台空间网格位置的同时执行低成本成像。（B）预先训练好的神经网络对每幅采集到的图像进行实时分析，并将其分类为聚集起始事件或非事件。候选事件位置会被加入待检列表并立即触发优化采集流程。（C）显微镜采用经过优化的成像参数（包括成像模态、曝光时间、激光功率、z 轴层扫设置及延时成像频率）自动回访检测到的事件位点，以捕获蛋白聚集动态。引自 Ibrahim et al. &#91;[243](../bioimagingai-references/#ref-243)&#93; 图 1（依据 CC BY 许可协议转载）。
>
> ![图 7.11](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/7-smart-microscopy_files/Fig11_CaseStudy4_Aegon.png)
> 
> *图片注明：Ibrahim 等，Self-driving microscopy detects the onset of protein aggregation and enables intelligent Brillouin imaging，图 3 局部，https://doi.org/10.1038/s41467-025-60912-0；© The Author(s) 2025；[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。原书选取并重排了原图内容；此处沿用该版本，并将图注译为中文。*
>
> **图 7.11：** **在保持实时事件检测性能的同时降低 AEGON 的计算需求** （A）随着用于训练和预测的时间帧数变化，两种深度学习架构的分类准确率对比。（B）ViViT 模型在仅使用单个时间点配合 1 个或 8 个 z 轴切面时的分类准确率。（C）AEGON 框架利用实时事件检测触发优化显微镜采集的示意图。（D）代表性纵向成像实验结果：在检测到事件后（红色箭头），显微镜自动切换至优化后的采集设置，随时间推移结合荧光、明场与布里渊显微成像持续监测蛋白聚集动态（黄色与黑色箭头）。引自 Ibrahim et al. &#91;[243](../bioimagingai-references/#ref-243)&#93; 图 3（依据 CC BY 许可协议转载）。
>

## 智能显微镜的挑战与未来方向

尽管前景广阔，智能显微镜目前仍面临诸多重要局限。目标与事件检测模型的性能高度依赖于训练数据的质量与代表性。当模型遇到未曾见过的生物学条件、成像模态或罕见表型时便可能失效，而标注数据集中的偏差也会同时影响检测结果及后续的采集决策。此外，自适应成像策略本身也可能改变实验条件——例如导致不同样本承受不同的累积光剂量，因此必须设立严谨的实验对照并加以验证。

在工程与实践层面，挑战同样不容忽视。事件检测往往需要大规模且经过专家精细标注的数据集；将机器学习模型集成到显微镜硬件与控制软件中也带来了额外的系统复杂度；与此同时，性能日益强大的显微镜所产生的海量数据，在存储、处理与科学解读方面都带来了巨大压力。

然而，智能显微镜所蕴含的机遇同样令人振奋。通过将生物事件的识别直接与图像采集耦合，显微镜得以将注意力集中在信息量最大的区域、目标与时间窗口，同时大幅减少冗余数据的采集。当前已有先进仪器成功整合了多种成像模态、自适应采集策略或泛化能力不断增强的机器学习模型，从而能够检测更广泛的生物学现象 &#91;[194](../bioimagingai-references/#ref-194), [210](../bioimagingai-references/#ref-210), [232](../bioimagingai-references/#ref-232), [234](../bioimagingai-references/#ref-234), [243](../bioimagingai-references/#ref-243), [245](../bioimagingai-references/#ref-245)&#93;。从更广阔的视野来看，智能显微镜代表了从被动图像采集向主动、信息驱动型实验范式的深刻转型——在这个新范式中，显微镜不仅能够记录生命过程，更能实时响应生命过程。
