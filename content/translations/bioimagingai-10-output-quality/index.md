---
title: "显微成像中的 AI：第 10 章：输出质量"
date: 2026-12-01
description: "《AI in Microscopy: A BioImaging Guide》中文译文：第 10 章：输出质量。"
tags: ["人工智能", "显微成像", "生物成像"]
series: ["显微成像中的 AI：生物成像指南"]
series_weight: 10
draft: false
---

> 原文：[AI in Microscopy: A BioImaging Guide — Output Quality](https://bioimagingai.janelia.org/10-output-quality.html)；原作者：Morgan Schwartz、Diane Adjavon；原文版本：[d098002d40e8b8924ba52f82d82bea2c6cf7f0f0](https://github.com/aicjanelia/BioImagingAI/tree/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0)；译文日期：2026-12-01。
>
> 中文翻译及本站适配为对原作的修改；原书版权和 BSD 3-Clause 完整许可见[系列欢迎页](../bioimagingai-welcome/#版权与原始许可证)。第三方插图不自动适用原书许可。


*如何评估一个模型？*

**Morgan Schwartz¹, Diane Adjavon²**  
*¹HHMI 珍妮莉亚研究园区（HHMI Janelia Research Campus）；²Biohub*

你已经训练好了一个模型。
可怎么知道它究竟好不好用呢？
一个在少数几张图像上表现惊艳的模型，很可能在数据集的其余部分悄然“翻车”；而一个在某项质量指标上拿高分的模型，换个维度评测却可能表现平平。
因此，选对质量衡量方式，其重要性丝毫不亚于模型训练本身。

在本章中，我们将探讨评估指标与损失函数有何不同，如何挑选真正契合科学目标的评价维度，以及如何利用留出测试数据，客观估算模型在全新图像上的表现。
我们将以*分割*和*细胞追踪*作为具体案例展开讨论，不过这些原则具有广泛的适用性。

## 评估指标与损失函数

在[第 9 章](../bioimagingai-9-train-models/)中，你已经学过如何训练一个机器学习模型。
回想一下，这需要选定一个[损失函数](../bioimagingai-glossary/#损失函数loss-function)——用于衡量模型输出与目标[真值](../bioimagingai-glossary/#真值ground-truth)（Ground Truth）之间差距的函数。
由于训练依赖[梯度下降](../bioimagingai-glossary/#梯度下降gradient-descent)，损失函数必须是[可微](../bioimagingai-glossary/#可微函数differentiable-function)的：优化算法需要知道损失对每个参数的斜率，才能确定下一步朝哪个方向更新。
训练过程中，模型参数会不断优化，以最小化[训练数据集](../bioimagingai-glossary/#训练数据training-data)上的损失；随后，你会在留出的[验证数据集](../bioimagingai-glossary/#验证数据validation-data)上评估同一损失，从而大致了解模型在新数据上的表现。

当模型训练完成后（或者你同时训练了好几个模型），在测试数据上评测一组多元化的指标，能让你更全面地看清模型的实际质量。
[评估指标](../bioimagingai-glossary/#质量控制指标quality-control-metric)是任何能够为模型预测结果打分的函数。
与损失函数不同，评估指标无需可微，因为它并不直接参与参数优化。
正因如此，你可以更有针对性地设计评价标准来检验模型输出的质量——我们将在下文看到这一点。

让我们以细胞核分割为例。
假设你手头有一批荧光标记的细胞核图像（如[图 10.1](#评估指标与损失函数)所示），需要将它们分割出来以进行下游分析。
该任务中最常用的两种损失函数是[二元交叉熵（Binary Cross-Entropy, BCE）](../bioimagingai-glossary/#二元交叉熵binary-cross-entropy)和[均方误差（Mean Squared Error, MSE）](../bioimagingai-glossary/#均方误差mean-squared-error)。
在将前景与背景分离的[语义分割](../bioimagingai-glossary/#语义分割semantic-segmentation)（Semantic Segmentation）任务中，这两个函数经常作为优化目标。
虽然两者都是可微函数，但在实际训练模型时，它们各自有着截然不同的优缺点。

[图 10.1未转载，可在原书查看](https://bioimagingai.janelia.org/10-output-quality.html)

**图 10.1：** 细胞图像及叠加其上的真值掩膜。此处的真值由 Cellpose &#91;[55](../bioimagingai-references/#ref-55)&#93; 模型生成，但在实际科研工作中应当进行人工标注。

```python
import contextlib, io, logging
from cellpose import models

img = ski.data.cells3d()[21:]
image = img[18][1]  # nucleus channel

# Run Cellpose quietly for display
logging.getLogger('cellpose').setLevel(logging.ERROR)
with (
    contextlib.redirect_stdout(io.StringIO()), 
    contextlib.redirect_stderr(io.StringIO())
):
    _model = models.CellposeModel(gpu=False, model_type='nuclei')
    _cp_labels, _, _ = _model.eval(image, diameter=None, channels=[0, 0])

# Use make_ground_truth for bw/filled/label_image so that failure modes
# (holes, split nuclei) are visible in the downstream figures
bw, filled, label_image = make_ground_truth(image)

image_label_overlay = label2rgb(_cp_labels, image=image, bg_label=0, alpha=0.2)
plt.imshow(image_label_overlay)
plt.axis("off")
plt.show()
```

> **注：二元交叉熵（Binary Cross-Entropy, BCE）**
>
>
> 二元交叉熵根据模型对错误答案的“自信程度”来施加惩罚。
> 这种损失函数要求模型输出能够被解释为概率——它实质上是在逐像素询问“这个像素属于前景还是背景？”，并对所有分类错误的像素一视同仁，无论该像素位于细胞边界、孔洞内部，还是属于一个完全漏检的细胞。
> 对于真值标签 $y_i \in \{0,1\}$ 和预测概率 $\hat{y}_i \in [0,1]$：

$$
\text{BCE} = -\frac{1}{N} \sum_{i=1}^{N} \bigl[ y_i \log(\hat{y}_i) + (1-y_i)\log(1-\hat{y}_i) \bigr]
$$

> **注：均方误差（Mean Squared Error, MSE）**
>
>
> 均方误差按模型预测值与真值之间差值的平方成比例地施加惩罚：

$$
\text{MSE} = \frac{1}{N} \sum_{i=1}^{N} (y_i - \hat{y}_i)^2
$$

> MSE 衡量的是预测值距离目标值*有多远*，不要求模型输出为概率——当模型生成连续值图像时，例如[距离变换](../bioimagingai-glossary/#距离变换distance-transform)（Distance Transform）或[置信度分数](../bioimagingai-glossary/#置信度分数confidence-score)（Confidence Score），它同样适用。
> 它对所有像素的平方误差求和，因此对错误的整体*波及范围*非常敏感：整颗漏检一个细胞所累积的 MSE，会远远大于几个边界像素的误分类。

幸好，我们可以把其中一种函数当作评估指标来同步监测，从而兼顾这两方面的表现。
例如，在优化二元交叉熵的同时，我们可以在验证数据上计算均方误差。
在训练过程中同时观察多个数值的动态变化，比死盯单一数值更能看清全局。

在训练好用于[语义](../bioimagingai-glossary/#语义分割semantic-segmentation)分割（即区分前景与背景）的模型后，人们通常会借助分水岭算法（Watershed）等方法得到[实例分割](../bioimagingai-glossary/#实例分割instance-segmentation)（Instance Segmentation）结果，也就是为每一个独立的细胞核生成分割掩膜。
然而，这项任务做得究竟好不好，以及实例分割结果能否胜任后续的下游分析，却很难直接用 BCE 或 MSE 来衡量。
不过不难想象，我们完全可以设计其他函数，来更贴切地刻画究竟什么才算“表现出色”。

[图 10.2a未转载，可在原书查看](https://bioimagingai.janelia.org/10-output-quality.html)

*(a) 欠分割：掩膜向细胞边界内收缩*

[图 10.2b未转载，可在原书查看](https://bioimagingai.janelia.org/10-output-quality.html)

*(b) 过分割：掩膜过大且相邻细胞发生粘连合并*

[图 10.2c未转载，可在原书查看](https://bioimagingai.janelia.org/10-output-quality.html)

*(c) 假阴性：细胞漏检与断裂的细胞核*

[图 10.2d未转载，可在原书查看](https://bioimagingai.janelia.org/10-output-quality.html)

*(d) 孔洞与假阳性：细胞内部的空缺和伪检测*

**图 10.2：** 来自不同模型的四个分割结果示例。每种结果都存在一种乍看之下难以察觉的典型失效模式。

```python
predictions = [
    make_undersegmented(filled),
    make_oversegmented(filled),
    make_missing_cells(label_image),
    make_holey(bw),
]

for pred in predictions:
    fig, ax = plt.subplots(figsize=(4, 4))
    ax.imshow(label2rgb(pred, image=image, bg_label=0))
    ax.axis("off")
    plt.show()
```

如果我们关注的是测量每个细胞核的大小，那么存在欠分割（[图 10.2a](#评估指标与损失函数)）或过分割（[图 10.2b](#评估指标与损失函数)）问题的模型都会导致面积测算失准。
相反，哪怕模型漏掉了一些目标（[图 10.2c](#评估指标与损失函数)），只要检出的细胞核能够准确反映其真实大小，反倒更符合我们的需求。
在这种情况下，合适的评价方式便是像素重叠度指标，例如[交并比（Intersection over Union, IoU）](../bioimagingai-glossary/#交并比iou)或 [Dice 系数](../bioimagingai-glossary/#f1-分数f1-score)。
能够捕捉这类误差的指标，在性质上与 BCE 或 MSE 截然不同。

> **注：IoU 与 DICE 均为重叠度指标**
>
>
> 这两种指标都通过比较预测区域 $B$ 与真值区域 $A$ 的交集（$\cap$）和并集（$\cup$），来量化两者之间的重叠程度。它们的取值范围均为 0（完全无重叠）到 1（完美重叠）。
>

$$
\text{IoU}(A, B) = \frac{|A \cap B|}{|A \cup B|} \qquad \text{DICE}(A, B) = \frac{2\,|A \cap B|}{|A|+|B|}
$$

>
> DICE 是[精确率](../bioimagingai-glossary/#精确率precision)（Precision）与[召回率](../bioimagingai-glossary/#召回率recall)（Recall）的[调和平均数](../bioimagingai-glossary/#调和平均数harmonic-mean)（Harmonic Mean）：它同等地权衡[假阳性](../bioimagingai-glossary/#假阳性false-positives)（False Positives, FP，即落在 $A$ 之外的预测像素）和[假阴性](../bioimagingai-glossary/#假阴性false-negatives)（False Negatives, FN，即 $A$ 中被 $B$ 遗漏的像素）。IoU 略微严格一些，因为每一个错误预测的像素都会撑大并集，却不会影响两块区域的面积之和。在实际应用中，这两个指标对模型给出的排序结果是一致的。
>
> > **注**
> >
> > DICE 系数本质上就是将 F1 分数应用于像素级分割掩膜，因此在生物医学成像文献中，这两个名称有时会互换使用。
>
> ![交并比示意图](https://bioimagingai.janelia.org/10-output-quality_files/figure-html/cell-5-output-1.png)
>
> ```python
> import matplotlib.pyplot as plt
> from matplotlib.patches import Rectangle, Patch, Polygon as MplPolygon
> import numpy as np
>
> navy, orange, green = "#1a35e0", "#e47a10", "#2a9d2a"
>
> fig, ax = plt.subplots(figsize=(5, 3))
> ax.set_xlim(0, 5)
> ax.set_ylim(0, 5)
> ax.set_xticks(np.arange(0, 6, 0.5))
> ax.set_yticks(np.arange(0, 6, 0.5))
> ax.grid(True, color="lightgray", lw=0.8)
> ax.tick_params(labelbottom=False, labelleft=False, length=0)
>
> A = (0.5, 1, 2, 4)      # x, y, width, height
> B = (1.5, 1.5, 3, 3)
>
> ax.add_patch(Rectangle(A[:2], A[2], A[3], facecolor=navy, alpha=0.5))
> ax.add_patch(Rectangle(B[:2], B[2], B[3], facecolor=orange, alpha=0.5))
>
> # Union: outline that follows the actual shape of A ∪ B
> union_verts = [
>     (A[0],      A[1]),           # bottom-left of A
>     (A[0]+A[2], A[1]),           # bottom-right of A
>     (A[0]+A[2], B[1]),           # down to bottom of B
>     (B[0]+B[2], B[1]),           # bottom-right of B
>     (B[0]+B[2], B[1]+B[3]),      # top-right of B
>     (A[0]+A[2], B[1]+B[3]),      # back to A's right edge at top of B
>     (A[0]+A[2], A[1]+A[3]),      # top-right of A
>     (A[0],      A[1]+A[3]),      # top-left of A
> ]
> ax.add_patch(MplPolygon(union_verts, closed=True,
>                         facecolor="none", edgecolor="black",
>                         lw=2, linestyle="--"))
>
> ix0, iy0 = max(A[0], B[0]), max(A[1], B[1])
> ix1, iy1 = min(A[0]+A[2], B[0]+B[2]), min(A[1]+A[3], B[1]+B[3])
> ax.add_patch(Rectangle((ix0, iy0), ix1-ix0, iy1-iy0,
>                         facecolor=green, alpha=0.85,
>                         edgecolor="white", hatch="////"))
>
> legend_elements = [
>     Patch(facecolor=navy, alpha=0.5, label="A"),
>     Patch(facecolor=orange, alpha=0.5, label="B"),
>     Patch(facecolor=green, alpha=0.85, hatch="////", label="A ∩ B"),
>     Patch(facecolor="none", edgecolor="black", lw=2,
>      linestyle="--", label="A ∪ B"),
> ]
> ax.legend(handles=legend_elements, loc="upper center",
>             bbox_to_anchor=(0.5, -0.02),
>             ncol=2, frameon=False, fontsize=14)
>
> ```
>
>
>

另一种情况是，如果我们的目标是统计细胞核的数量，那么模型把细胞核分割得偏大或偏小一点，其实并不会影响最终结果。
然而，一旦模型出现漏检细胞核（[图 10.2c](#评估指标与损失函数)）、把伪影误当成细胞核（[图 10.2d](#评估指标与损失函数)）、将多个细胞核粘连合并成一个（[图 10.2b](#评估指标与损失函数)），或者把单个细胞核拆碎成好几块（[图 10.2c](#评估指标与损失函数)），最终的计数结果就会出错。
在这种情况下，基于单目标实例检测的评估指标才真正切中要害——例如，在将预测掩膜与[真值](../bioimagingai-glossary/#真值ground-truth)进行匹配后计算[精确率](../bioimagingai-glossary/#精确率precision)和[召回率](../bioimagingai-glossary/#召回率recall)（或 [F1 分数](../bioimagingai-glossary/#f1-分数f1-score)）。这类指标不仅能捕捉到影响分析的核心问题，还能把后续需要人工修正的假阳性和假阴性直观地暴露出来。
不同的下游用途，需要匹配不同的评估指标。

> **注：精确率、召回率与 F1 分数属于实例级指标**
>
>
> 当一个预测实例与某个真值实例有足够高的重叠度（例如 IoU $\geq 0.5$）时，它被称为真阳性（True Positives, TP）；若找不到对应的真值实例，则为假阳性（False Positives, FP）；若某个真值实例压根没有被检出，则为假阴性（False Negatives, FN）。
>

$$
\text{Precision} = \frac{\text{TP}}{\text{TP}+\text{FP}} \qquad \text{Recall} = \frac{\text{TP}}{\text{TP}+\text{FN}}
$$

$$
 \text{F1} = \frac{2\,\text{TP}}{2\,\text{TP}+\text{FP}+\text{FN}}
$$

>
> 精确率回答的是“在所有预测出的实例中，有多大比例是对的？”；召回率回答的是“在所有真实存在的实例中，有多少被找出来了？”；而 F1 分数则是两者的调和平均数。
>
> ![精确率与召回率示意图](https://bioimagingai.janelia.org/10-output-quality_files/figure-html/cell-6-output-1.png)
>
> ```python
> import matplotlib.pyplot as plt
> from matplotlib.patches import Patch
> from matplotlib.colors import ListedColormap
> import numpy as np
>
> navy, orange, green = "#1a35e0", "#e47a10", "#2a9d2a"
>
> H, W = 300, 500  # raster grid
>
> def ellipse_mask(cx, cy, rx, ry):
>     """Boolean mask for an ellipse in axis coordinates [0,10] x [0,6]."""
>     x = np.linspace(0, 10, W)
>     y = np.linspace(0, 6,  H)
>     xx, yy = np.meshgrid(x, y)
>     return ((xx - cx) / rx)**2 + ((yy - cy) / ry)**2 <= 1
>
> # Label image: 0=bg, 1=GT only (orange),
> # 2=pred only (blue), 3=overlap (green)
> img = np.zeros((H, W), dtype=int)
>
> # True positives: GT and prediction ellipses slightly offset
> tps = [  # gt_x, gt_y, gt_rx, gt_ry,  dx, dy  (prediction offset)
>     (2.0, 3.0, 1.0, 0.8,   0.4,  0.3),
>     (5.0, 3.8, 0.9, 1.0,  -0.3,  0.4),
>     (7.5, 2.0, 1.0, 0.85,  0.35,-0.3),
>     (4.5, 1.2, 0.8, 0.7,  -0.25, 0.3),
> ]
> for cx, cy, rx, ry, dx, dy in tps:
>     gt   = ellipse_mask(cx,    cy,    rx,   ry)
>     pred = ellipse_mask(cx+dx, cy+dy, rx,   ry)
>     img[gt   & ~pred] = 1
>     img[pred & ~gt  ] = 2
>     img[gt   &  pred] = 3
>
> # False negatives — ground truth only (orange)
> for cx, cy, rx, ry in [(3.0, 5.0, 0.85, 0.7), (8.5, 4.5, 0.9, 0.8)]:
>     img[ellipse_mask(cx, cy, rx, ry)] = 1
>
> # False positives — prediction only (blue)
> for cx, cy, rx, ry in [(1.0, 1.0, 0.8, 0.9), (6.5, 5.0, 0.9, 0.75)]:
>     img[ellipse_mask(cx, cy, rx, ry)] = 2
>
> cmap = ListedColormap(["#ffffff", orange, navy, green])
> fig, ax = plt.subplots(figsize=(5, 3))
> ax.imshow(img, cmap=cmap, vmin=0, vmax=3,
>           extent=[0, 10, 0, 6], origin="lower", aspect="auto")
> ax.axis("off")
>
> legend_elements = [
>     Patch(facecolor=green,  label="Matched (TP)"),
>     Patch(facecolor=orange, label="Ground truth only (FN)"),
>     Patch(facecolor=navy,   label="Prediction only (FP)"),
> ]
> ax.legend(handles=legend_elements, loc="upper center",
>             bbox_to_anchor=(0.5, -0.02),
>             ncol=1, frameon=False, fontsize=9)
> ```
>
>

展开下方的说明框，可以了解更多图像分析中常用的评估指标。
你还可以在 [MetricsReloaded](https://metrics-reloaded.dkfz.de/) 上找到面向各类任务的更多指标示例及其常见陷阱。

> **注：豪斯多夫距离聚焦于边界贴合度**
>
>
> [豪斯多夫距离](../bioimagingai-glossary/#豪斯多夫距离hausdorff-distance)（Hausdorff Distance）衡量的是两组边界点集在最坏情况下的最大偏离距离。
> 对于边界点集 $A$ 和 $B$：
>

$$
d_H(A, B) = \max\!\left(\sup_{a \in A} \inf_{b \in B} d(a,b),\; \sup_{b \in B} \inf_{a \in A} d(a,b)\right)
$$

>
> 豪斯多夫距离越小，意味着其中一条边界上的每一个点，都能在另一条边界上找到距离很近的对应点。
>
> ![豪斯多夫距离示意图](https://bioimagingai.janelia.org/10-output-quality_files/figure-html/cell-7-output-1.png)
>
> ```python
> import matplotlib.pyplot as plt
> import numpy as np
>
> navy, orange, green = "#1a35e0", "#e47a10", "#2a9d2a"
>
> fig, ax = plt.subplots(figsize=(5, 3))
> ax.set_xlim(0, 5)
> ax.set_ylim(0, 5)
> ax.set_xticks(np.arange(0, 6, 0.5))
> ax.set_yticks(np.arange(0, 6, 0.5))
> ax.grid(True, color="lightgray", lw=0.8)
> ax.tick_params(labelbottom=False, labelleft=False, length=0)
>
> theta_f = np.linspace(0, 2 * np.pi, 300)
> theta_c = np.linspace(0, 2 * np.pi, 20, endpoint=False)
>
> # A: ground truth boundary (circle)
> A_line = np.stack([2.5 + 1.5 * np.cos(theta_f),
>     2.5 + 1.5 * np.sin(theta_f)], axis=1)
> A_pts  = np.stack([2.5 + 1.5 * np.cos(theta_c),
>     2.5 + 1.5 * np.sin(theta_c)], axis=1)
>
> # B: predicted boundary — slightly larger and offset
> B_line = np.stack([2.9 + 1.8 * np.cos(theta_f),
>     2.7 + 1.8 * np.sin(theta_f)], axis=1)
> B_pts  = np.stack([2.9 + 1.8 * np.cos(theta_c),
>     2.7 + 1.8 * np.sin(theta_c)], axis=1)
>
> ax.plot(A_line[:, 0], A_line[:, 1], color=navy, lw=2, label="A")
> ax.plot(B_line[:, 0], B_line[:, 1], color=orange, lw=2, label="B")
>
> # Draw nearest-neighbour lines from
> # each point in A to its closest point in B
> dists = np.linalg.norm(A_pts[:, None] - B_pts[None], axis=2)
> nn = np.argmin(dists, axis=1)
> for i in range(len(A_pts)):
>     ax.plot([A_pts[i, 0], B_pts[nn[i], 0]], [A_pts[i, 1], B_pts[nn[i], 1]],
>             color="lightgray", lw=0.7, zorder=1)
>
> # Highlight the worst-case pair (the Hausdorff point)
> w = np.argmax(dists[np.arange(len(A_pts)), nn])
> ax.annotate("", xy=(B_pts[nn[w], 0], B_pts[nn[w], 1]),
>             xytext=(A_pts[w, 0], A_pts[w, 1]),
>             arrowprops=dict(arrowstyle="<->",
>             color=green, lw=2.0), zorder=3)
> mid = (A_pts[w] + B_pts[nn[w]]) / 2
> ax.text(mid[0] - 0.1, mid[1] - 0.3, "$d_H$",
>             color=green, fontsize=13, va="center")
>
> ax.legend(loc="upper center", bbox_to_anchor=(0.5, -0.02),
>           ncol=2, frameon=False, fontsize=14)
> ```
>
>

> **注：平均精度奖励找出正确的实例**
>
>
> [平均精度（Average Precision, AP）](../bioimagingai-glossary/#平均精度average-precision)综合概括了模型在不同置信度阈值下精确率与召回率之间的权衡关系。
> 只有当某个预测实例与真值实例的 IoU 达到或超过设定阈值 $x$ 时，才会被计为真阳性：
>

$$
\text{AP}_x = \sum_{k} (R_k - R_{k-1})\, P_k
$$

>
> 其中 $P_k$ 和 $R_k$ 表示在 IoU $\geq x$ 条件下将预测结果与真值匹配后，第 $k$ 个置信度阈值对应的精确率与召回率。
> 阈值 $x$ 越高，对定位精度的要求就越严格。
>
> ![平均精度示意图](https://bioimagingai.janelia.org/10-output-quality_files/figure-html/cell-8-output-1.png)
>
> ```python
> import matplotlib.pyplot as plt
> import numpy as np
>
> navy, orange = "#1a35e0", "#e47a10"
>
> # Synthetic precision-recall curve
> recall = np.array([0.0, 0.15, 0.35, 0.55, 0.70, 0.82, 0.92, 1.0])
> prec   = np.array([1.0, 0.92, 0.82, 0.70, 0.58, 0.44, 0.28, 0.0])
>
> fig, ax = plt.subplots(figsize=(5, 3))
> ax.set_xlim(-0.05, 1.1)
> ax.set_ylim(-0.05, 1.15)
> ax.set_xlabel("Recall ($R$)", fontsize=11)
> ax.set_ylabel("Precision ($P$)", fontsize=11)
> ax.set_xticks([0.0, 0.5, 1.0])
> ax.set_yticks([0.0, 0.5, 1.0])
> ax.grid(True, color="lightgray", lw=0.8)
>
> # Step function and shaded area under the curve = AP
> ax.step(recall, prec, where="post", color=navy, lw=2)
> ax.fill_between(recall, prec, step="post", alpha=0.25,
>             color=navy, label="AP")
>
> # Mark the individual (R_k, P_k) threshold points
> ax.scatter(recall[1:-1], prec[1:-1], color=orange, s=45, zorder=5,
>            label="$(R_k, P_k)$")
>
> ax.legend(loc="upper right", frameon=False, fontsize=11)
> ```
>
>

上述某些评估指标可能并不可微，因此无法直接参与优化，也就不能用作损失函数。
因此，实际工作中的标准流程通常是：先选定一个可微的损失函数来训练模型，再在留出数据上评测一组更丰富的评估指标，以此判断训练好的模型是否真正符合你的预期需求。

> **提示**
>
> 欢迎体验这个[交互式演示](https://metrics-reloaded.dkfz.de/metric-demo/segmentation)，直观感受不同类型的分割误差会如何直接影响各项评估指标的数值。

如你所见，针对每项任务都有林林总总的评估指标可供选用。
具体哪一项更有参考价值，完全取决于你在最终预测结果中能够容忍哪些错误、又绝不能接受哪些错误。
那么，究竟该如何决定该计算哪些指标、又该重点盯紧哪些指标呢？

## 该如何选择评估指标？

在挑选用于评估模型的指标时，有两个关键维度需要权衡：第一是这批数据最终要服务的下游分析任务；第二是在开展该分析前，人工修正模型错误所需的时间与成本。在许多情况下，下游分析任务本身就决定了哪些类型的误差是可以容忍的。

正因如此，像图像分割这样的任务几乎不存在唯一“正确”的指标：同一组预测掩膜在一个标准下可能表现优异，换到另一个标准下却显得平庸。做出恰当选择的关键，在于顺藤摸瓜，推演输出中的误差会如何一步步传导为你真正关心的分析误差。有时，单靠一个数字根本无法概括这种权衡；要想获得足以指导行动的质量评估，就必须将多个互补指标并列汇报，或者将评测拆分为多个阶段，分别对应不同来源的误差。这种张力在细胞追踪任务中体现得尤为明显——追踪方案既可以按单帧内细胞检出的好坏来打分，也可以按跨帧关联的质量来打分，并且必须将这两部分结合起来综合权衡，才能判断结果是否真正满足手头的应用需求。

### 细胞追踪指标

细胞追踪通常分为多个阶段进行。第一阶段是检测：在时间序列的每一帧中，通过[点检测](../bioimagingai-glossary/#质心坐标centroid-coordinate)、[边界框](../bioimagingai-glossary/#边界区域bounding-region)或[分割掩膜](../bioimagingai-glossary/#二值分割binary-segmentation)来识别细胞。第二阶段则是在相邻帧之间将细胞关联起来。为了便于评估，我们可以把一套追踪结果看作一张图（graph）：每个时间点中的单个细胞是一个节点，连接跨帧同一细胞的连线则是边（[图 10.3](#细胞追踪指标)）。当一个细胞分裂为两个子细胞时，它就表现为一个拥有两条出边的节点，因此细胞追踪结果自然可以表示为一组谱系树。据此，评估追踪结果的指标既可以考察检测阶段（节点）的表现，也可以衡量跨帧关联阶段（边）的表现。

![图 10.3](https://bioimagingai.janelia.org/10-output-quality_files/figure-html/fig-tracking-graph-output-1.png)

**图 10.3：** 用图结构表示细胞追踪。（上）在连续三个时间点中，分割掩膜分别检测出若干细胞；蓝色细胞贯穿全部三帧，而橙色细胞在 $t = 2$ 时分裂为两个子细胞（绿色与紫色）。（下）对应的追踪图为每个检测到的细胞放置一个节点，并用边将跨帧的同一细胞连接起来。各列节点的位置和颜色与上方掩膜一一对应，细胞分裂则呈现为一个带两条出边的节点。

借助这一图表示框架，我们就可以梳理追踪结果中常见的几类错误。[图 10.4a](#细胞追踪指标) 展示了最基本的节点错误：一个假阳性检测（红色）和一个漏检（蓝色），而这个缺失的节点还会连带导致两条边缺失。在生物学研究中，细胞追踪往往格外看重对细胞分裂的检测，因为只有准确捕捉分裂事件，才能跨越多个分裂周期重建完整的细胞谱系。因此，我们还需要专门关注与细胞分裂相关的错误类型。[图 10.4b](#细胞追踪指标) 展示了由一条边缺失导致的漏检分裂；[图 10.4c](#细胞追踪指标) 则展示了另一种情况——虽然检测到了分裂事件，但其中一个子细胞被错误关联到了该分裂上，从而破坏了整棵谱系树；最后，[图 10.4d](#细胞追踪指标) 展示了一次身份切换（Identity switch），即单帧中的边分配出错，导致两条谱系的身份在后续帧中发生互换。

![图 10.4](https://bioimagingai.janelia.org/10-output-quality_files/figure-html/fig-track-errors-output-1.png)

**图 10.4：** 常见的追踪错误类型。（a）该预测示例同时包含多种节点和边错误：一个假阴性节点、两条假阴性边以及一个假阳性节点。（b）由于母细胞与某个子细胞之间缺失了一条边，导致了一次漏检分裂。（c）在此分裂事件中，母细胞识别正确，但其中一个子细胞被错误地归属到了另一个节点名下。（d）一次身份切换示例：在谱系演进的中途，两个节点发生互换并被分配到了错误的谱系中。

人们往往倾向于只用一个单一指标来概括整项任务的总体表现。在细胞追踪领域，最常用的综合指标有两个：第一个是 Cell Tracking Challenge 定义的 TRA 分数&#91;[288](../bioimagingai-references/#ref-288)&#93;；第二个是 CHOTA（细胞特异性高阶追踪准确率，Cell-specific Higher Order Tracking Accuracy）&#91;[289](../bioimagingai-references/#ref-289)&#93;。单一指标用起来确实方便，但当我们的目的是评估并进一步改进追踪方案时，它往往提供不了足够的信息——一个打包后的综合指标，无法告诉我们究竟出现了哪类错误。

> **注：TRA &#91;[288](../bioimagingai-references/#ref-288)&#93;**
>
>
> 该分数是对节点错误和边错误加权求和并归一化到 0 到 1 之间得到的指标。它源自无环有向图匹配（Acyclic Oriented Graph Matching, AOGM）度量&#91;[290](../bioimagingai-references/#ref-290)&#93;，反映了将参考图转化为目标图所需的改动量。
>

$$
\textrm{TRA} = 1 - \frac{\textrm{min}(\textrm{AOGM},\textrm{AOGM}_0)}{\textrm{AOGM}_0}
$$

>

> **注：CHOTA &#91;[289](../bioimagingai-references/#ref-289)&#93;**
>
> 该指标同时捕捉局部正确性、全局一致性以及谱系追踪的整体表现。CHOTA 的计算方式为：

$$
\textrm{CHOTA} = \sqrt{\frac{\sum_{c \in \textrm{TP}} A^\sigma(c)}{|\textrm{TP}| + |\text{FN}| + |\text{FP}|}}
$$

>
> 其中 $A^\sigma(c)$ 是一个面向谱系的关联分数，用于衡量预测轨迹与真值轨迹的重合程度，并将同一谱系中所有相互关联的细胞一并纳入考量。
>

[图 10.5](#细胞追踪指标) 展示了三种追踪失效模式以及每种结果在各项指标上的得分。正如后文将看到的，失效方式截然不同的结果却可能拿到相近的综合总分，而这两个综合指标甚至可能对哪种方案更优给出相互矛盾的判断。

我们来具体看看 [图 10.5](#细胞追踪指标) 中的这三种失效模式。两个综合指标对这三种追踪结果给出了截然不同的排序。在 TRA 分数下，“无分裂预测”（0.957）与“稀疏边”（0.947）得分相近，且远高于“缺失节点”（0.732）。然而在 CHOTA 下，尽管三者得分都不算高，排序却几乎颠倒过来：“缺失节点”位居第一（0.560），其次是“无分裂预测”（0.333），而“稀疏边”垫底（0.297）。正因为 TRA 和 CHOTA 对节点错误、边错误和谱系错误的权重分配不同，这两个广受认可的“单一数值”指标才会在孰优孰劣上产生分歧。更重要的是，单凭这两个总分都无法判断问题究竟出在漏检细胞、关联断裂，还是未能识别出细胞分裂。要定位具体的失效模式，我们必须把节点、边和分裂事件的评估指标拆开来看。

拆解后的分项指标清晰地揭示了每一种结果各自的失效模式。“缺失节点”结果（b）的节点 F1（0.858）是三者中最低的，因为它丢掉了四分之一的检测结果；而每丢掉一个节点，经过它的边也随之断开，因此这单一错误源同时拉低了边 F1（0.798）和分裂 F1（0.399）。反观“稀疏边”（c）和“无分裂预测”（d）两种结果，它们都保留了全部检测（节点 F1 = 1.000），并且丢失了相同比例的边（边 F1 = 0.800），但二者的实际表现远非等价：“稀疏边”删除的边分散在各处，因此仍能找回大约一半的真实分裂事件（分裂 F1 = 0.505）；而“无分裂预测”则是确定性地移除了每一条分裂边，导致模型从未预测出任何一次分裂，分裂 F1 也因此处于未定义状态。

*生成一组具有规律分裂的谱系树的代码如下：*

```python
import networkx as nx

def build_lineage_tree(
    n_starting_nodes: int = 10,
    n_frames: int = 30,
    division_every: int = 5,
) -> nx.DiGraph:
    """
    Build a lineage tree as a directed graph.

    - Starts with `n_starting_nodes` roots at frame 0
    - Every `division_every` frames, each live cell divides into 2 daughters
    - Between division frames, cells persist as a single descendant

    Nodes are labeled like:
        cell_id = "c0", "c1", ...
    and store:
        - frame
        - root
    """
    G = nx.DiGraph()

    cell_counter = 0
    live_cells = []

    # Create starting nodes at frame 0
    for root in range(n_starting_nodes):
        node = cell_counter
        cell_counter += 1
        G.add_node(node, frame=0, root=root)
        live_cells.append(node)

    # Advance through frames
    for frame in range(1, n_frames + 1):
        next_live_cells = []
        is_division_frame = (frame % division_every == 0)

        for parent in live_cells:
            root = G.nodes[parent]["root"]

            if is_division_frame:
                # Parent divides into two daughters
                for _ in range(2):
                    child = cell_counter
                    cell_counter += 1
                    G.add_node(child, frame=frame, root=root)
                    G.add_edge(parent, child)
                    next_live_cells.append(child)
            else:
                # Parent continues as one descendant
                child = cell_counter
                cell_counter += 1
                G.add_node(child, frame=frame, root=root)
                G.add_edge(parent, child)
                next_live_cells.append(child)

        live_cells = next_live_cells

    return G

def sparsify_edges(g, mod=3):
    del_edges = []
    for i, edge in enumerate(g.edges()):
        if i % mod == 0:
            del_edges.append(edge)
    g.remove_edges_from(del_edges)

def remove_divs(g):
    div_edges = []
    for node in g.nodes:
        if g.out_degree(node) == 2:
            div_edges.extend(g.edges(node))

    g.remove_edges_from(div_edges)

def remove_nodes(g, mod=4):
    del_nodes = []
    for i, node in enumerate(sorted(g.nodes)):
        if g.nodes[node]['frame'] > 0 and i % mod == 0:
            del_nodes.append(node)
    g.remove_nodes_from(del_nodes)

gt = build_lineage_tree(n_starting_nodes=10, n_frames=30, division_every=5)
```

*使用 [`traccuracy`](https://github.com/live-image-tracking-tools/traccuracy) 计算追踪结果评估指标的代码如下：*

```python

from traccuracy.matchers import Matched
from traccuracy import TrackingGraph
from traccuracy.metrics import CTCMetrics, DivisionMetrics
from traccuracy.metrics import BasicMetrics, CHOTAMetric

def compute_metrics(solution):
    """Score a solution against the full ground-truth tree with traccuracy."""
    matched = Matched(
        TrackingGraph(gt.copy(), frame_key='frame'),
        TrackingGraph(solution, frame_key='frame'),
        mapping=[(nid, nid) for nid in gt.nodes if nid in solution.nodes],
        matcher_info={},
    )
    results = {
        **CTCMetrics().compute(matched).results,
        **DivisionMetrics().compute(matched).results['Frame Buffer 0'],
        **BasicMetrics().compute(matched).results,
        **CHOTAMetric().compute(matched).results
    }
    return results
```

![图 10.5](https://bioimagingai.janelia.org/10-output-quality_files/figure-html/fig-sparse-edges-output-1.png)

**图 10.5：** 包含常见失效模式的追踪结果及其在多组追踪指标下的得分。图中谱系树仅展示截断至前 10 帧的一条代表性谱系；指标表格则基于完整数据集（10 条谱系，共 30 帧）计算。图 b 展示了每 4 个节点（检测）缺失 1 个的结果；图 c 展示了每 3 条边缺失 1 条的结果；图 d 展示了完全未预测细胞分裂的结果。对于图 d 的“无分裂预测”结果，由于没有预测出任何分裂事件，其分裂精确率/F1 为未定义（n/a）。

某类错误是否可以接受，完全取决于追踪结果将服务于什么下游任务。如果下游分析关心的是迁移速度这类单细胞指标，那么“无分裂预测”结果几乎与真值一样好用：每个细胞都被检测到，绝大多数跨帧关联也正确无误，至于模型有没有给出谱系关系，对这项任务根本无关紧要。反之，如果研究目标是解析克隆关系或发育谱系，那么尽管“无分裂预测”的 TRA 分数很高，它也毫无用处——因为它一条分裂都没找出来，根本无法支撑任何基于谱系的分析。“缺失节点”结果则处于这一权衡的另一端：它在三者中 TRA 最低，但如果下游分析聚焦于谱系结构，实际容忍度反而可能比该分数暗示的更高。因此，选择单个或一组精简的评估指标时，应当从手头的生物学问题出发，而不是图一时省事。

第二个独立的考量维度，是人工校对时发现并修正错误的难易程度——这并不总是与下游分析对错误的容忍度一致。缺失节点和稀疏边会在轨迹中留下肉眼可见的断口或孤立的轨迹片段，修正起来也只需局部操作：补上缺失的节点或边，把两段原本正确的轨迹重新接上即可。相比之下，系统性的漏检分裂就隐蔽得多，因为单独看两个子细胞的轨迹都挑不出毛病——它们只是被当作两个原本就互不相干的细胞一路追踪了下来，数据校对员在浏览轨迹时，几乎找不到任何局部线索去察觉这里漏掉了一次分裂。由此可见，更可接受的错误未必是在某个指标上得分更高的那一种，而往往是更容易定位、修正成本更低的那一种——尤其是当漏检本身很容易被标记出来、人工复核成本又很低时。

## 总结

我们计算评估指标，是为了对模型未来在未见过的数据上的表现给出一个合理的预期。正如 [第 10.2.1 节](#细胞追踪指标) 所展示的，单一指标往往不足以全面评估模型性能。既然需要多个指标来完整刻画模型表现，那么这些指标应当在什么时候计算、又该用在什么数据上呢？正如 [第 9.2.5.4 节](../bioimagingai-9-train-models/#监测训练损失与验证损失) 所讨论的，在训练过程中，你至少会在训练集和验证集上同时计算损失函数。还有一些计算开销很小的指标，也可以顺便在验证数据集上计算，用来辅助挑选检查点（checkpoint）以供后续测试；为了不拖慢训练节奏，这类指标必须计算迅速，通常属于像素级指标。与之相对的是目标级指标，例如 [第 10.2.1 节](#细胞追踪指标) 讨论的各类指标。每一项细胞追踪指标在真正打分之前，都需要先经过一个预处理阶段，将每个真值细胞与预测细胞一一匹配。尽管匹配算法五花八门，这一步归根结底都既耗时又耗费算力，因此依赖匹配步骤的指标最适合留到最终的测试集划分上再运行。[表 10.1](#总结) 详细梳理了模型评估的各个阶段，并以分割模型为例展示了各阶段指标的选择方式。

| 阶段 | 计算速度 | 数据划分 | 用途 | 分割示例 |
| ---- | ---- | ---- | ---- | ---- |
| 训练损失 | 快 | 训练集 | 在训练期间引导梯度下降 | BCE |
| 验证损失 | 快 | 验证集 | 在训练期间监测过拟合与欠拟合 | BCE |
| 验证指标 | 快 | 验证集 | 在损失函数之外提供更多训练进展信息，并辅助检查点选择 | MSE |
| 测试指标 | 慢 | 测试集 | 在测试数据上运行的最终指标，用于严格评估模型性能与失效模式 | 基于目标的召回率与精确率 |

**表 10.1：** **模型评估各阶段的对比。** 其中“分割示例”一栏列出了在典型分割流程的各个阶段中通常会选用的具体指标。

然而，生物实验数据往往因实验批次而异，模型对这些差异究竟有多强的鲁棒性，至今仍是一个开放性问题。在理想情况下，我们希望模型在输出分割结果或追踪轨迹的同时，还能附带对其确定性程度的评估。遗憾的是，不确定性估计依然是一个尚未彻底解决的难题；如果你对数据中的噪声来源已经有了比较准确的建模，那么诸如测试时增强（Test-time augmentation, TTA）&#91;[291](../bioimagingai-references/#ref-291), [292](../bioimagingai-references/#ref-292)&#93;这样的方法，可以为你提供一个可参考的估计。

> **注：将测试时增强作为不确定性的度量**
>
>
> 测试时增强（TTA）是一种量化模型不确定性的方法，它通过评估模型输出在面对噪声时的稳健程度来给出判断。
>
> 具体做法是：将同一张图像反复输入模型多次，每次都施加一种符合你所在成像系统真实变异来源的扰动。对于荧光显微成像而言，这可能包括：添加泊松噪声或高斯噪声以模拟光子散粒噪声和探测器读出噪声；调整图像强度或对比度以模拟不同实验间的染色差异；或者施加轻微模糊以模拟焦距漂移。随后，将多次预测的结果汇总，得到最终输出。
>
> 各次独立预测之间的离散程度，就充当了不确定性的代理指标。如果所有受扰动版本的预测结果几乎完全一致，我们就可以对模型输出抱有较高信心；相反，不同预测之间存在分歧的区域，则可能需要人工复核。
>
> 需要注意的是，TTA 所捕捉到的不确定性，仅限于你事先建模过的那些噪声来源。对于所有增强版本都会共同触发的失效模式——例如训练过程中引入的系统性偏差——TTA 是无法察觉的。

归根结底，检验模型当前和未来输出质量的最好标尺，依然是一个高质量的测试数据集。请务必准备一个多样性足够丰富、能够代表未来实验条件的测试集，并完成完整标注；同时，多算几项不同的评估指标，摸清模型可能出现哪些类型的失误以及严重程度。最后也是最重要的一点：一定要结合原始图像数据亲眼去看看模型的输出结果！对于大多数任务来说，评判质量的最佳裁判，正是你自己。

## AI 使用声明

本章的撰写过程中使用了大语言模型（Claude Sonnet 5），具体协助内容包括起草正文初稿、编写代码示例以及制作演示图表。全部内容均经过人类作者的审阅、修订与核验，作者对最终文本的准确性与科学严谨性负全责。所有参考文献均由人类作者亲自遴选。
