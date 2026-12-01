---
title: "显微成像中的 AI：附录 A：用于图像复原的 3D-RCAN"
date: 2026-12-01
description: "《AI in Microscopy: A BioImaging Guide》中文译文：附录 A：用于图像复原的 3D-RCAN。"
tags: ["人工智能", "显微成像", "生物成像"]
series: ["显微成像中的 AI：生物成像指南"]
series_weight: 14
draft: false
---

> 原文：[AI in Microscopy: A BioImaging Guide — 3D-RCAN for Image Restoration](https://bioimagingai.janelia.org/6-image-restoration-appendix.html)；原作者：Yue Li、Jun Zhu、Mingzhe Wei、Hari Shroff、Min Guo；原文版本：[d098002d40e8b8924ba52f82d82bea2c6cf7f0f0](https://github.com/aicjanelia/BioImagingAI/tree/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0)；译文日期：2026-12-01。
>
> 中文翻译及本站适配为对原作的修改；原书版权和 BSD 3-Clause 完整许可见[系列欢迎页](../bioimagingai-welcome/#版权与原始许可证)。第三方插图不自动适用原书许可。


*AI 图像复原使用手册*

**Yue Li¹, Jun Zhu², Mingzhe Wei², Hari Shroff³, Min Guo²**  
*¹浙江大学生物系统工程与食品科学学院；²浙江大学光电科学与工程学院；³霍华德·休斯医学研究所珍妮莉亚研究园区（HHMI Janelia Research Campus）*

## 模型简介

残差通道注意力网络（[RCAN](../bioimagingai-glossary/#残差通道注意力网络rcan)）&#91;[358](../bioimagingai-references/#ref-358)&#93;最初是为二维图像超分辨率重建设计的深度学习架构，依托残差学习与通道注意力机制来优先恢复高频细节。凭借分层的“残差嵌套残差（residual-in-residual）”结构与自适应通道特征缩放，RCAN 在自然图像的精细纹理复原上表现卓越。为应对三维体成像面临的诸多挑战，研究人员将 RCAN 改造并引入三维荧光显微成像领域。这一名为 3D-RCAN&#91;[167](../bioimagingai-references/#ref-167)&#93; 的实现将原架构中的二维[卷积](../bioimagingai-glossary/#卷积convolution)替换为三维运算，针对 GPU 计算效率优化了残差组与通道维度等参数，并具备直接处理时空（4D）数据的能力。经过上述改造，3D-RCAN 能够胜任三维延时显微成像的[去噪](../bioimagingai-glossary/#去噪denoising)与分辨率增强任务，从而以极低的光漂白代价实现长时程活细胞成像。通过利用成对的低/高质量数据集（例如共聚焦 $\leftrightarrow$ 受激发射损耗（STED）显微成像，或瞬时结构光照明显微镜（iSIM）$\leftrightarrow$ 膨胀显微术（Expansion Microscopy））进行训练，3D-RCAN 不仅能够复原亚细胞结构、同时提升横向与轴向分辨率，还超越了现有网络（如内容感知图像复原（[CARE](../bioimagingai-glossary/#内容感知图像复原care)）&#91;[30](../bioimagingai-references/#ref-30)&#93;），在结构相似性指数（SSIM）&#91;[359](../bioimagingai-references/#ref-359)&#93;、峰值信噪比（PSNR）等保真度指标上表现更佳。它的应用场景覆盖固定样品与活细胞研究，为突破荧光显微成像中时空分辨率与光毒性之间的固有权衡提供了一款通用利器。

下文将详细介绍该神经网络得以高效处理复杂[图像复原](../bioimagingai-glossary/#图像复原image-restoration)任务的几项关键特性。在后续章节中，我们将以该模型为例，演示如何在荧光显微成像中开展 AI 图像复原。

### 残差学习

3D-RCAN 采用了[残差学习](../bioimagingai-glossary/#残差学习residual-learning)策略——也就是说，网络学习的并非从输入图像到输出图像的完整映射，而是二者之间的差异（即“残差”）。网络不再直接重构整幅图像，而是专注预测那些亟待增强的局部细节。这使得网络能够更轻松地捕捉边缘、纹理等高频信息，同时自动忽略冗余的背景干扰。整个网络架构采用“残差嵌套残差（residual-in-residual）”设计，即在每个作为处理单元的“残差块（residual block）”内部，还嵌套着更小尺度的残差块。这种层级化设计提升了网络学习数据中复杂模式的能力，使其能够在不同抽象层级上逐级聚焦于愈加精细的特征，从而更好地复原图像细节。

3D-RCAN 还在架构中引入了[跳跃连接](../bioimagingai-glossary/#跳跃连接skip-connection)。跳跃连接相当于信息传递的“捷径”，允许输入特征绕过部分中间层直接传送到更靠后的网络层中。网络中同时配置了跨越多层的长跳跃连接，以及仅跨越少数几层的短跳跃连接。这些连接使网络得以持续聚焦高频信息，避免关键细节在更深网络层中被“冲淡”（逐渐湮没）。

### 通道注意力机制

3D-RCAN 的另一大鲜明特色在于其[通道注意力](../bioimagingai-glossary/#通道注意力channel-attention)机制。在任意一幅图像中，不同特征（例如显微图像中的不同通道或深度信息）对最终表征的贡献程度各不相同。通道注意力机制通过自适应地调节每个特征通道的权重，使 3D-RCAN 能够将注意力集中到最关键的通道上，从而在强化相关通道高分辨率细节的同时，有效抑制次要特征的干扰。

### 面向三维体数据的架构适配

3D-RCAN 的设计不仅面向二维图像，更能直接处理三维图像体积。在众多显微成像技术中，三维样品往往是通过逐层采集一系列二维焦平面并堆叠成三维体数据来获得的。3D-RCAN 对自身结构进行了相应适配，以高效处理这类多维数据。通过在真正的三维空间中执行运算，该网络可以同步提升图像体积的横向（XY）与轴向（Z）分辨率——这对于荧光显微成像等应用至关重要（**受光学衍射与物镜孔径限制，常规显微镜的轴向分辨率通常显著低于横向分辨率**）。

### 用于高效三维处理的通道缩减

通过在特征处理前先进行通道缩减（channel reduction）以压缩维度、处理后再恢复通道数，网络在大幅削减冗余计算的同时保留了关键的空间与结构细节。这一机制让构建更深层的网络成为可能，而不至于轻易耗尽 GPU 显存——对于体量庞大的三维显微体数据而言，这一点尤为关键。结合通道注意力机制，经过压缩的特征会被动态重校准以优先突出高频细节，确保微管、线粒体膜等精细结构得以稳健复原。该设计同时优化了训练速度与[推理](../bioimagingai-glossary/#推理inference)性能，并已在合成数据集与真实实验数据集上获得验证。

![图 A.1](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/RCAN_white.png)

**图 A.1：** **3D-RCAN 网络架构。** 本示意图展示了用于三维体数据分辨率增强的 3D 残差通道注意力网络（RCAN）架构。低分辨率（LR）三维输入依次通过级联的残差组（RG），每个残差组均包含带有通道注意力的残差通道注意力块（RCAB），以优先提取关键特征。跳跃连接跨组保留结构细节，最后经由上采样放大模块（upscale module）逐步提升空间分辨率，输出高分辨率（HR）三维图像。

## 代码与数据概览

### 系统要求

运行本模型的基本系统要求如下：

* 操作系统：Windows 10、Linux 或 Mac OS
* Python 3.7
* GPU：配备 CUDA 10.0 与 cuDNN 7.6.5 的 NVIDIA GPU

关于系统要求的更多信息，请参阅 [3D-RCAN README](https://github.com/AiviaCommunity/3D-RCAN)。

### 依赖项安装

3D-RCAN 本身无需打包安装，而在普通个人电脑上安装所需的依赖项也仅需数秒即可完成。整个配置流程主要包括以下三个步骤：

**1. 检查系统要求**：确认您的计算环境满足上述基本要求，尤其是 Python 3.7 与 CUDA 版本的兼容性。

**2. 创建新的虚拟环境**：搭建一个隔离的 Python 虚拟环境，以避免与其他项目发生依赖冲突并确保结果的可复现性。

**3. 安装依赖包**：下载代码仓库，并使用 [3D-RCAN 代码仓库](https://github.com/AiviaCommunity/3D-RCAN)中提供的 requirements.txt 文件安装所需的 Python 软件包。

### 快速配置步骤

1. **克隆代码仓库**：
   ```bash
   git clone https://github.com/AiviaCommunity/3D-RCAN.git
   ```

2. **创建并激活虚拟环境**：
   ```bash
   # 创建虚拟环境
   python -m venv RCAN3D
   
   # 激活环境（Windows）
   .\\RCAN3D\\Scripts\\activate
   
   # 激活环境（macOS/Linux）
   source RCAN3D/bin/activate
   ```

3. **安装依赖包**：
   ```bash
   pip install -r requirements.txt
   ```

如需完整的安装说明，请参阅 [3D-RCAN README](https://github.com/AiviaCommunity/3D-RCAN) 中的 *Dependencies Installation*（依赖项安装）部分。

### 数据集

**自定义数据**：
3D-RCAN 支持采用严格配对的低质量/高质量三维数据进行训练（例如含噪或模糊的输入图像，与高信噪比（SNR）/清晰的真值（GT）图像配对）。模型性能取决于训练数据与目标应用之间在强度分布、分辨率与噪声特征等方面的域对齐（domain alignment）程度。所有图像数据均应遵循三维 TIFF 图像堆栈（Z-Y-X 顺序）格式。

**可用的示例数据集**：您也可以直接借助开源数据集获取成对的低/高质量图像，例如 3D-RCAN 原论文配套的数据集。该 3D-RCAN 数据集已在 [Zenodo](https://zenodo.org/records/4651921) 上公开发布，涵盖了多种应用场景下的低质量图像与真值（[GT](../bioimagingai-glossary/#真值ground-truth)）配对数据：多种生物结构（肌动蛋白、内质网（ER）、高尔基体、溶酶体、微管和线粒体）的去噪、带有清晰真值的合成模糊仿体微球、共聚焦到 STED 显微成像的模态迁移（微管、核孔、DNA 及活细胞细胞核），以及膨胀显微术（针对微管与线粒体，将合成原始图像与经[反卷积](../bioimagingai-glossary/#反卷积deconvolution)处理的 iSIM 图像配对）。活细胞测试数据则涵盖了 U2OS 细胞（线粒体与溶酶体）以及 Jurkat T 细胞（EMTB-GFP）。在这些数据集中，原始数据（Raw）代表模型输入（如共聚焦图像、含噪或模糊的三维体数据），而真值（GT）则对应高质量目标输出（如 STED 图像、经反卷积处理的 iSIM 图像）。

### 模型训练

训练 3D-RCAN 模型需要通过 `config.json` 文件来指定训练参数与数据路径。

要启动训练，请运行以下命令：

```bash
python train.py -c config.json -o /path/to/training/output/dir
```

在 `config.json` 文件中，可以通过以下两种方式之一指定训练数据：

1. 提供包含原始图像与真值图像的文件夹路径（`training_data_dir`）。
2. 逐一列出成对的原始图像与真值图像路径（`training_image_pairs`）。

此外，还可以在 JSON 文件中配置众多其他选项，包括验证数据、网络架构参数（如 `num_residual_blocks`、`num_residual_groups`）、数据增强设置、学习率、损失函数以及评估指标。其中，`num_residual_blocks`（默认值为 3）与 `num_residual_groups`（默认值为 5）的默认配置旨在权衡模型性能与硬件限制，力求在标准 GPU（16–24 GB 显存（VRAM））上在不发生显存溢出的前提下达到最佳精度。

若采用示例 `config.json`，在与测试环境相近的配置（NVIDIA GeForce GTX 1080 Ti，11 GB 显存）下，每个训练轮次（Epoch）的预计耗时约为 5–10 分钟。训练进度与损失值变化可通过 TensorBoard 进行实时监控。

关于 `config.json` 的完整配置细节、全部可用训练选项以及更多操作指引，请参阅 [3D-RCAN README](https://github.com/AiviaCommunity/3D-RCAN) 中的 Training（训练）部分。

### 模型应用

训练完成的 3D-RCAN 模型可通过 `apply.py` 脚本进行推理应用。该脚本会自动从指定的模型目录中选取验证损失最低的模型权重。

应用模型主要有以下两种方式：

1. 处理单幅图像

   ```bash
   python apply.py -m /path/to/model_dir -i input_raw_image.tif -o output.tif
   ```

2. 处理整个图像文件夹（批处理模式）

   ```bash
   python apply.py -m /path/to/model_dir 
   -i /path/to/input_image_dir 
   -o /path/to/output_image_dir
   ```

   在处理文件夹时，还可以通过 `-g` 参数指定对应的真值图像目录，以便进行定量对比。

主要命令行参数如下：

- `-m` 或 `--model_dir`：包含已训练模型的文件夹路径（必填）。
- `-i` 或 `--input`：输入的原始图像或文件夹路径（必填）。
- `-o` 或 `--output`：输出的处理后图像或文件夹路径（必填）。
- `-g` 或 `--ground_truth`：用作参考的真值图像或文件夹路径（可选）。
- `-b` 或 `--bpp`：输出图像的位深（bpp）（例如 8、16、32）。
- `-B` 或 `--block_shape`：分块处理大尺寸图像时的子块尺寸（Z,Y,X）。
- `-O` 或 `--block_overlap_shape`：相邻图像块之间的重叠区域尺寸（Z,Y,X）。
- `--normalize_output_range_between_zero_and_one`：将输出强度归一化到 [0, 1] 区间；若同时配合 `-b` 参数使用，则归一化至对应位深的完整动态范围（例如 16 位图像对应 [0, 65535]）。
- `--rescale`：执行仿射重标定（affine rescaling），以最小化复原图像与真值图像之间的均方误差（MSE），便于开展与 CARE 方法类似的对比评估。
- `-f` 或 `--output_tiff_format`：设置输出 TIFF 文件的格式（例如 `"imagej"` 或 `"ome"`）。

如需查看所有参数选项的完整列表及详细说明，请参阅 [3D-RCAN README](https://github.com/AiviaCommunity/3D-RCAN) 中的 Model Apply（模型应用）部分。

## 去噪教程

### 数据准备

**输入格式**：三维 TIFF 图像堆栈（Z-Y-X 顺序）

**数据配对**：本教程使用的[示例图像对](https://zenodo.org/records/11277422)展示于[图 A.2](#数据准备)，可在 [3D-RCAN 论文配套数据](https://zenodo.org/records/4645466)的去噪（denoising）部分中获取。

- **低信噪比数据**：含噪图像。这里采用的是在低照明强度下，使用瞬时结构光照明显微镜（iSIM）对活体 U2OS 细胞中 mEmerald-Tomm20-C-10 标记的线粒体进行成像所获得的低信噪比数据。
  
- **高信噪比真值**：对应的清晰图像。这里采用的是在高照明强度下，利用瞬时结构光照明显微镜（iSIM）对活体 U2OS 细胞中 mEmerald-Tomm20-C-10 标记的线粒体进行成像所获得的高信噪比、高分辨率数据。
  

![图 A.2](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/denoise_dataset.png)

**图 A.2：** **去噪任务数据集。** U2OS 细胞中线粒体的低信噪比（SNR）图像（左）与高信噪比图像（右）。两幅图像分别在低照明强度与高照明强度下通过瞬时结构光照明显微镜（iSIM）采集。比例尺：5 μm。

**目录结构**：请按如下层级组织成对的图像数据。

```markdown
dataset/
├── train/
│   ├── raw/   # 训练集含噪数据
│   └── gt/    # 训练集清晰数据
└── val/
    ├── raw/   # 验证集含噪数据
    └── gt/    # 验证集清晰数据
```

验证数据并非模型训练所必需，但对于训练结束后评估模型质量却至关重要。

---

### 训练去噪模型

#### 配置文件

配置参数文件（`config_denoise.json`），以定义训练集和验证集的数据路径以及初始网络超参数（Hyperparameters）。示例配置文件如下：

```json
{
  "training_data_dir": {
      "raw": "E:\\Denoising\\Tomm20_Mitochondria\\Training\\Raw",
      "gt": "E:\\Denoising\\Tomm20_Mitochondria\\Training\\GT"
  },
  "validation_data_dir": {
      "raw": "E:\\Denoising\\Tomm20_Mitochondria\\Val\\raw",
      "gt": "E:\\Denoising\\Tomm20_Mitochondria\\Val\\gt"
  },
  "num_channels": 32,
  "num_residual_blocks": 3,
  "num_residual_groups": 5,
  "epochs": 100,
  "steps_per_epoch": 256,
  "initial_learning_rate": 1e-4
}

```

#### 训练命令

使用以下命令启动训练，请根据实际存放示例图像的位置酌情修改路径。

```bash
python train.py -c config_denoise.json 
-o " E:\\Denoising\\Tomm20_Mitochondria\\output"
```

> **提示**
>
> 如果您使用的是 Mac 或 Linux 系统，请将示例路径中的 \\ 替换为 /。

#### 训练输出

训练过程中，模型参数会持续保存在输出目录中。例如，文件 weights_092_0.06313289.hdf5 代表在第 92 个训练轮次保存的模型参数，此时的损失值为 0.06313289。

### 应用去噪模型

#### 应用命令

要应用上一节中训练好的模型，请依次提供模型路径（`-m`）、输入图像路径（`-i`）以及输出去噪图像的路径（`-o`）。

```bash
python apply.py 
  -m "E:\\Denoising\\Tomm20_Mitochondria\\output"
  -i "E:\Denoising\\Tomm20_Mitochondria\\Test\\Raw"
  -o "E:\\Denoising\\Tomm20_Mitochondria\\Test\\Denoised"
```

#### 输出分析

由于输出的 TIFF 文件是一个同时包含原始图像与复原图像的二通道 ImageJ 超堆栈（ImageJ Hyperstack），我们可以非常直观地对比去噪前后的效果。

![图 A.3](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/denoised.png)

**图 A.3：** **去噪效果对比。** 图中展示了原始输入数据（左）以及经 3D-RCAN 处理后的去噪图像（右）。比例尺：主图 5 μm，局部放大插图 1 μm。

3D-RCAN 能够通过抑制随机噪声，在充满噪声的三维体数据中重建出连续的细胞器膜结构（如线粒体嵴），在实现亚衍射极限结构完整性的同时，不会放大高频伪影或扭曲精细纹理。

在定量评估 3D-RCAN 生成的去噪结果时，峰值信噪比（PSNR）与均方误差（MSE）是两项关键指标。PSNR 衡量的是图像最大可能像素强度与复原过程中引入失真之间的对数关系，数值越高，说明复原图像与真值（GT）之间的吻合度越好；相反，MSE 计算的是对应像素之间差值的平方均值，数值越低，表明像素级误差越小。要进行有意义的对比，当复原图像与原始输入同时以 GT 为基准进行评估时，复原图像应当呈现出更高的 PSNR 和更低的 MSE——这直接量化了模型在提升分辨率的同时，将与真实信号的偏差降至最低的能力。

您可以利用以下公式计算 PSNR 与 MSE，其中 $m$、$n$ 和 $p$ 分别为三维图像的三个维度尺寸；$I_{\text{raw}}(i,j,k)$ 表示原始图像在位置 $(i,j,k)$ 处的强度值，$I_{\text{GT}}(i,j,k)$ 则表示真值图像在位置 $(i,j,k)$ 处的强度值。

$$
\text{MSE} = \frac{1}{m n p} \sum_{i=0}^{m-1} \sum_{j=0}^{n-1} \sum_{k=0}^{p-1} [I_{\text{raw}}(i,j,k)-I_{\text{GT}}(i,j,k)]^2 \tag{A.1}
$$

$$
\text{PSNR} = 10 \cdot \log_{10}\left(\frac{\text{MAX}_I^2}{\text{MSE}}\right) \tag{A.2}
$$

我们建议在对原始图像、复原图像和真值图像进行评估前先执行强度归一化（Normalization，例如将像素值缩放到 $[0,1]$ 区间），以避免指标失真。对于结构异质性较高的样品，可以在不同的感兴趣区域（ROI，例如细胞膜与细胞质区域）内分别计算局部指标，以识别性能差异。需要注意的是，尽管较高的 PSNR 或更低的 MSE 通常对应更好的视觉感知质量，但定量指标仍应与肉眼观察及特定任务的验证（如下游定量分析的准确性）相辅相成。务必确认模型输出是否保留了真实的生物学意义——单凭数学指标本身，无法捕捉与特定生物背景相关的伪影或过度平滑问题。

### 进一步去噪指导

如果对去噪结果不尽满意，希望进一步提升 3D-RCAN 的性能，我们建议首先从调整 `config.json` 文件中的超参数入手。第一步是调节网络架构参数，在计算资源限制与特征提取能力之间寻找平衡。例如，增大 `num_channels`（默认值：32）能够增强网络学习复杂特征的模型容量（Capacity），但同时会占用更多 GPU 显存。如果受限于硬件条件，可将其降至 16–24，同时适当增加 `num_residual_groups`（默认值：5）或每组中的 `num_residual_blocks`（默认值：3），从而在不压垮硬件资源的前提下保持网络深度。此外，还可以将注意力机制中的通道缩减比例 `channel_reduction`（默认值：8）下调至 4–6，以放大模型对通道间依赖关系的敏感度，不过这一改动需要结合定量指标加以验证，以免引发过拟合（Overfitting）。

其次，可以通过重新审视 `initial_learning_rate`（默认值：1e-4）来优化训练动态过程。若训练损失陷入平台期或剧烈震荡，将其逐步降至 1e-5 有助于稳定收敛；而较激进的学习率（如 5e-4）虽能加快早期训练速度，却可能带来发散风险。将损失函数从对噪声鲁棒的平均绝对误差（MAE）切换为均方误差（MSE），可以让模型更侧重高频细节的像素级精度——当真值数据中包含锐利结构时尤其如此。此外，在默认 300 个训练轮次的基础上适当延长训练时间，并配合基于验证损失的早停（early stopping）策略，有助于模型充分捕捉三维体数据中的细微模式。

与数据相关的参数同样需要细致校准。对于小规模数据集而言，开启 `data_augmentation`（默认值：True）以模拟显微成像中的各种变化至关重要；而对于规模庞大且多样性充足的数据集，则可将其关闭以加快训练速度。`intensity_threshold`（默认值：0.25）和 `area_ratio_threshold`（默认值：0.5）用于过滤低质量的图像块（Patches）：将强度阈值提高至 0.3–0.4 可有效抑制含噪背景，而将面积比阈值降至 0.3–0.4 则更适配微管等稀疏分布的生物结构。在验证阶段，请务必指定独立的 `validation_data_dir`，以持续监控模型泛化能力并防止过拟合。

最后，硬件瓶颈可通过在推理阶段减小 `block_shape` 尺寸或精简网络架构来缓解。调参时建议采用迭代式实验策略：先用默认配置建立基线，再在持续监控 PSNR、SSIM 等验证指标的同时逐步扩展模型复杂度。您还可以考虑混合优化策略，例如将 MAE 损失与 SSIM 正则化（即利用 SSIM 构造损失惩罚项，以保持结构保真度并防止图像过度平滑）相结合，或采用动态学习率调度（Learning Rate Schedule）来贴合特定数据的分布特性。切记，任何参数调整都必须在测试集的真实生物结构上进行直观验证——定量指标本身往往无法完全反映图像在实际显微分析中的可用质量。

## 反卷积教程

### 数据准备

**输入格式**：三维 TIFF 图像堆栈（Z-Y-X 顺序）

**数据配对**：本节采用的示例图像对展示于[图 A.4](#数据准备)，可在 [DeAbePlusData](https://zenodo.org/records/11277422) 的“DL Decon”部分中获取。

- **输入（Raw）**：受[点扩散函数（PSF）](../bioimagingai-glossary/#点扩散函数psf)影响而呈现低质量模糊效果的三维图像，例如通过 diSPIM（双视角倒置选择性平面照明显微镜，配备 0.8 NA $\times$ 0.8 NA 光学系统）采集的单视角三维体数据，其体素尺寸为 0.1625 $\times$ 0.1625 $\times$ 1.0 µm。

- **真值（GT）：** 高质量、无模糊的三维图像，例如融合 diSPIM 两个视角并通过双视角联合反卷积重建而成的三维体数据，具有各向同性分辨率（**即 XYZ 三个方向具有相同的空间分辨率**）。

![图 A.4](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/decon_data.png)

**图 A.4：** **反卷积任务数据集。** 图中展示了秀丽隐杆线虫（*C. elegans*）胚胎的单视角图像（网络输入，左）与双视角融合图像（右）。比例尺：5 μm。

**目录结构**：请按如下层级组织数据。

```markdown
dataset/
├── train/
│   ├── raw/   # 训练集原始数据
│   └── gt/    # 训练集真值标签数据
└── val/
    ├── raw/   # 验证集原始数据
    └── gt/    # 验证集真值标签数据
```

验证数据并非模型训练所必需，但对于训练结束后评估模型质量却至关重要。

### 训练反卷积模型

#### 配置文件

配置参数文件（`config_decon.json`），以指定训练集与验证集的数据路径以及初始网络超参数。

```json
{
  "training_data_dir": {
      "raw": "E:\\data_decon\\Decon_Training_Data\\Raw",
      "gt":"E:\\data_decon\\Decon_Training_Data\\gt"
  },
  "validation_data_dir": {
      "raw":"E:\\data_decon\\Decon_val_Data\\Raw",
      "gt": "E:\\data_decon\\Decon_val_Data\\gt"
  },
  "num_channels": 32,
  "num_residual_blocks": 3,
  "num_residual_groups": 5,
  "epochs": 200,
  "steps_per_epoch": 256,
  "initial_learning_rate": 1e-4
}

```

#### 训练命令

使用以下命令启动训练，请根据实际存放示例图像的位置酌情修改路径。

```bash
python train.py -c config_decon.json -o  "E:\\data_decon\\model_output"
```

> **提示**
>
> 如果您使用的是 Mac 或 Linux 系统，请将示例路径中的 \\ 替换为 /。

#### 训练输出

训练过程中，模型参数将保存至输出目录中。例如，文件 weights_092_0.06313289.hdf5 代表在第 92 个训练轮次保存的模型参数，对应的损失值为 0.06313289。

### 应用反卷积模型

#### 应用命令

要应用上一节中训练好的模型，请依次提供模型路径（`-m`）、输入图像路径（`-i`）以及反卷积输出图像的路径（`-o`）。

```bash
python apply.py 
  -m "E:\\data_decon\\model_output"
  -i "E:\\data_decon\\Decon_val_Data\\Raw"
  -o "E:\\data_decon\\Decon_val_Data\\deconvolved"
```

#### 输出分析

由于输出的 TIFF 文件是一个包含原始图像与复原图像的二通道 ImageJ 超堆栈，我们可以方便地对比反卷积前后的效果。

![图 A.5](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/DeCon.png)

**图 A.5：** **反卷积网络预测结果。** 图中展示了 *C. elegans* 胚胎的原始输入数据（左）与 3D-RCAN 的反卷积预测结果（右）。比例尺：5 μm。

3D-RCAN 有效校正了 GFP 标记的 *C. elegans* 胚胎中的离焦模糊，清晰分辨出有丝分裂纺锤体内紧密排列的微管阵列，并还原了在较厚胚胎样品中因光学散射而模糊不清的皮质膜轮廓，同时避免了基于傅里叶变换的反卷积方法常见的网格状伪影。

基线验证指标请参阅[第 A.3.3.2 节](#输出分析)，也可与经典算法（如 Richardson&#91;[153](../bioimagingai-references/#ref-153)&#93;-Lucy&#91;[152](../bioimagingai-references/#ref-152)&#93; 反卷积）进行横向比较。

### 进一步反卷积指导

通用调优原则请参阅[第 A.3.4 节](#进一步去噪指导)。针对反卷积任务，建议使用轻量化的注意力机制（通道缩减步数 $\leq$ 3），以免对高频结构造成过度平滑。

## 像差校正教程

### 数据准备

**输入格式**：三维 TIFF 图像堆栈（Z-Y-X 顺序）

**数据配对**：本节采用的示例图像对来自表达 GFP 荧光标记的 *C. elegans* 胚胎，如[图 A.6](#数据准备) 所示。这些示例数据可在 [DeAbePlusData](https://zenodo.org/records/11277422) 的“DL DeAbe”部分中获取。

- **含像差输入数据**：人工合成的退化图像。研究人员利用物理前向成像模型，将基于[泽尼克多项式](../bioimagingai-glossary/#泽尼克模式zernike-modes)建模的合成像差（1–7 阶模式，离焦系数 $\leq$ 1.5 rad，其他模式 $\leq$ 0.5 rad）与泊松噪声施加于浅层真值数据，从而生成该输入。

- **高质量标签数据**：直接采集的浅层图像作为真值（GT）——由于成像区域紧邻物镜，这些图像的固有[像差](../bioimagingai-glossary/#像差aberration)微乎其微，因此可作为可靠的真值基准。

![图 A.6](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/deabe_data.png)

**图 A.6：** **像差校正任务数据集。** 图中展示了表达 GFP 标记的 *C. elegans* 胚胎的含像差数据（网络输入，左）与浅层数据（右）。比例尺：5 μm。

**目录结构**：请按如下层级组织数据。

```markdown
dataset/
├── train/
│   ├── raw/   # 训练集含像差数据
│   └── gt/    # 训练集真值标签数据
└── val/
    ├── raw/   # 验证集含像差数据
    └── gt/    # 验证集真值标签数据
```

验证数据并非模型训练所必需，但对于训练结束后评估模型质量却至关重要。

### 训练像差校正模型

#### 配置文件

配置参数文件（`config_deabe.json`），以定义训练集与验证集的数据路径以及初始网络超参数。

```json
{
  "training_data_dir": {
      "raw": "E:\\data_aberration\\CropForTraining_ab\\Aberrated",
      "gt":"E:\\data_aberration\\CropForTraining_ab\\GT"
  },
  "validation_data_dir": {
      "raw":"E:\\data_aberration\\CropForTraining_ab\\Validation\\Aberrated",
      "gt": "E:\\data_aberration\\CropForTraining_ab\\Validation\\GT"
  },
  "num_channels": 32,
  "num_residual_blocks": 3,
  "num_residual_groups": 5,
  "epochs": 100,
  "steps_per_epoch": 100,
  "initial_learning_rate": 1e-4
}

```

#### 训练命令

使用以下命令启动训练，请根据实际存放示例图像的位置酌情修改路径。

```bash
python train.py -c config_deabe.json 
-o " E:\\DeAbe\\Train\\output"
```

> **提示**
>
> 如果您使用的是 Mac 或 Linux 系统，请将示例路径中的 \\ 替换为 /。

#### 训练输出

训练过程中，模型参数将持续保存在输出目录中。例如，文件 weights_092_0.06313289.hdf5 代表在第 92 个训练轮次保存的模型参数，此时的损失值为 0.06313289。

### 应用像差校正模型

#### 应用命令

要应用上一节中训练好的模型，请依次提供模型路径（`-m`）、输入图像路径（`-i`）以及去像差输出图像的路径（`-o`）。

```bash
python apply.py 
  -m "E:\\DeAbe\\Train\\output"
  -i "E:\DeAbe\\Test\\Raw"
  -o "E:\\DeAbe\\Test\\Deabrrated"
```

#### 输出分析

由于输出的 TIFF 文件是一个包含原始图像与复原图像的二通道 ImageJ 超堆栈，我们可以方便地对比去像差前后的效果。

![图 A.7](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/DeAbe.png)

**图 A.7：** **3D-RCAN 去像差预测结果。** 图中展示了输入网络的原始含像差数据（左）与 3D-RCAN 的像差校正预测结果（右）。比例尺：5 μm。

3D-RCAN 能够有效校正 GFP 标记的 *C. elegans* 胚胎中由光学系统引入的像差。经过去像差处理后，原本在原始数据中被非对称模糊所掩盖的空间有序结构得以清晰重现，同时背景颗粒感显著降低，信背比也得到明显提升。

基线验证指标请参阅[第 A.3.3.2 节](#输出分析)。针对像差校正任务的专项验证，建议分析傅里叶频谱以评估复原后图像的空间对称性与高频能量分布，通过相位恢复或基于荧光微球的点扩散函数（PSF）测量来量化残留波前误差，并评估整个三维体数据内的强度均匀性与边缘锐度。

### 进一步像差校正指导

基础调优原则请参阅[第 A.3.4 节](#进一步去噪指导)。对于像差校正任务，建议优先选用具有更大感受野（Receptive Field）的 RCAB 层（卷积核尺寸 $\leq 5^3$），以捕获更大尺度的空间畸变模式。

## 分辨率增强教程

### 数据准备

**输入格式**：三维 TIFF 图像堆栈（Z-Y-X 顺序）

**配对数据**：本教程使用的[示例图像对](https://zenodo.org/records/11277422)如[图 A.8](#数据准备) 所示。这些示例位于 [3D-RCAN 论文数据集](https://zenodo.org/records/4645466) 的“confocal_2_STED”部分中。

- **原始数据：** 此处的“原始”数据指固定小鼠胚胎成纤维细胞（MEF）的共聚焦显微成像图像，专门聚焦于微管结构。这些图像直接采自共聚焦显微镜，未经过任何后续处理或增强，代表了共聚焦显微镜下微管结构的原始未修饰状态。

- **真值（GT）数据**：对应的“真值”（GT）数据由同一组固定 MEF 细胞的高分辨率受激发射损耗（STED）显微成像图像构成，同样聚焦于微管。

![图 A.8](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/SR_dataset.png)

**图 A.8：** **分辨率增强数据集。** 共聚焦显微镜采集的图像（网络输入，左）与 STED 显微成像采集的图像（真值，右）。两幅图像均展示了小鼠胚胎成纤维细胞中的微管。比例尺：5 μm。

**目录结构**：按如下方式组织数据。

```markdown
dataset/
├── train/
│   ├── raw/   # 共聚焦数据
│   └── gt/    # STED 数据
└── val/
    ├── raw/   # 共聚焦数据
    └── gt/    # STED 数据
```

验证数据并非模型训练所必需，却是训练完成后评估模型质量的重要一环。

### 训练分辨率增强模型

#### 配置文件

配置参数文件（`config_sr.json`），设置训练集与验证集的数据路径以及网络初始超参数。

```json
{
  "training_data_dir": {
      "raw": "E:\\Confocal_2_STED\\Microtubule\\Training\\raw",
      "gt": "E:\\Confocal_2_STED\\Microtubule\\Training\\gt1"
      
  },
  
  "num_channels": 32,
  "num_residual_blocks": 3,
  "num_residual_groups": 5,
  "epochs": 100,
  "steps_per_epoch": 256,
  "initial_learning_rate": 1e-4
}

```

#### 训练命令

使用以下命令运行训练，并根据示例图像的实际存放位置相应更新路径。

```bash
python train.py 
-c config_ex.json 
-o "E:\\Confocal_2_STED\\Microtubule\\Training\\output"
```

> **提示**
>
> 如果您使用的是 Mac 或 Linux 系统，请将示例路径中的 \\ 替换为 /。

---

### 应用分辨率增强模型

#### 应用命令

要应用上一节中已训练的模型，请提供模型路径（`-m`）、输入图像路径（`-i`）以及分辨率增强输出图像路径（`-o`）。

```bash
 python apply.py
 -m "E:\\Confocal_2_STED\\Microtubule\\Training\\output" 
 -i "E:\DATA_for_3dRCAN\Confocal_2_STED\Microtubule\test\" 
 -o "E:\\Confocal_2_STED\\Microtubule\\test\output\\"
```

#### 输出分析

由于输出的 TIFF 文件是一个包含原始图像和复原图像的双通道 ImageJ 超堆栈（ImageJ Hyperstack），我们可以轻松对比并考察分辨率增强的效果。

![图 A.9](https://raw.githubusercontent.com/aicjanelia/BioImagingAI/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0/docs/6-image-restoration_files/SR.png)

**图 A.9：** **分辨率增强网络预测结果。** 图像展示了小鼠胚胎成纤维细胞中免疫标记微管的原始数据（左）与 3D-RCAN 预测结果（右），展现了分辨率的提升。比例尺：主图 5 μm，局部放大插图 1 μm。

该模型能够解析共聚焦三维体数据中密集交错的微管交叉结构并消除轴向模糊，将纤维丝拓扑结构复原至接近 STED 的分辨率。

基准验证指标请参阅[第 A.3.3.2 节](#输出分析)。请注意检查 Z 轴堆栈层间过渡处的伪影，以及细胞器形态的一致性。

### 分辨率增强进阶指南

基础指导原则请参阅[第 A.3.4 节](#进一步去噪指导)。可针对性地优化残差组数量（例如从 5 增至 10）与通道维度（$\leq 64$），以适应空间可变上采样。
