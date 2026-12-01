---
title: "显微成像中的 AI：欢迎"
date: 2026-12-01
description: "《AI in Microscopy: A BioImaging Guide》中文译文：欢迎。"
tags: ["人工智能", "显微成像", "生物成像"]
series: ["显微成像中的 AI：生物成像指南"]
series_weight: 0
draft: false
---

> 原文：[AI in Microscopy: A BioImaging Guide — Welcome](https://bioimagingai.janelia.org/index.html)；原作者：Teng-Leong Chew、Rachel M. Lee、Owen F. Puls（原书主编）；原文版本：[d098002d40e8b8924ba52f82d82bea2c6cf7f0f0](https://github.com/aicjanelia/BioImagingAI/tree/d098002d40e8b8924ba52f82d82bea2c6cf7f0f0)；译文日期：2026-12-01。
>
> 中文翻译及本站适配为对原作的修改；原书版权和 BSD 3-Clause 完整许可见[系列欢迎页](../bioimagingai-welcome/#版权与原始许可证)。第三方插图不自动适用原书许可。

> 译者注：下文对目录、菜单、PDF 和深色模式的说明指原书网站，不代表本站提供相同功能；[原书网站](https://bioimagingai.janelia.org/)可供查阅。原书的 AI 使用声明仅针对原书，不代表本中文译文经过原书作者或主编审校。


**主编：** Teng-Leong Chew, Rachel M. Lee, Owen F. Puls  
*霍华德·休斯医学研究所珍妮莉亚研究园区（HHMI Janelia Research Campus）*

《显微成像中的人工智能》（_AI in Microscopy_）是一部交互式在线教材，旨在向生物学家与显微成像研究者介绍人工智能（Artificial Intelligence）与机器学习（Machine Learning）的基础知识。

通过左侧的目录即可浏览全书内容。各章页面右侧设有可点击的小节导航菜单；每章中的关键术语均已高亮显示并链接至[术语表](../bioimagingai-glossary/)页面。左上角菜单中还提供了深色模式切换开关。

此外，你还可以从左上角菜单免费下载本教材的 PDF 版本。请注意，该 PDF 版本不具备在线交互式教材的部分功能。

本教材的源代码托管于 [GitHub](https://github.com/aicjanelia/BioImagingAI/)。除非另有说明，全书所有内容均采用 [BSD 3-Clause 开源协议](https://github.com/aicjanelia/BioImagingAI/?tab=BSD-3-Clause-1-ov-file)授权。

如需引用本书中的单个章节，请使用以下格式（请相应替换其中的章节与作者信息）：

> Last Name, First Initial (2026). Chapter Title. In T.-L. Chew, R. M. Lee & O. F. Puls (Eds.) *AI in Microscopy: A BioImaging Guide* (Ch. Number). [https://doi.org/10.5281/zenodo.23669197](https://doi.org/10.5281/zenodo.23669197)

### 编写团队
- **[第 1 章](../bioimagingai-1-intro/)** — Teng-Leong Chew, Rachel M. Lee, Owen F. Puls（*HHMI 珍妮莉亚研究园区*）
- **[第 2 章](../bioimagingai-2-primer/)** — Stephan Saalfeld（*HHMI 珍妮莉亚研究园区*）
- **[第 3 章](../bioimagingai-3-llms/)** — Wei Ouyang & Hanzhao Zhang（*SciLifeLab | 瑞典皇家理工学院（KTH Royal Institute of Technology）*）
- **[第 4 章](../bioimagingai-4-architectures/)** — Carsen Stringer & Marius Pachitariu（*HHMI 珍妮莉亚研究园区*）
- **[第 5 章](../bioimagingai-5-training-data/)** — Martin Weigert（*德累斯顿工业大学（Technische Universität Dresden）*）
- **[第 6 章](../bioimagingai-6-image-restoration/)** — Yue Li, Jun Zhu, Mingzhe Wei, Hari Shroff, Min Guo（*浙江大学与 HHMI 珍妮莉亚研究园区*）
- **[第 7 章](../bioimagingai-7-smart-microscopy/)** — Victoria Augoustides, Giorgio Tortarolo, Alara Kiris, Suliana Manley, Wesley Legant（*北卡罗来纳大学教堂山分校（University of North Carolina at Chapel Hill）与洛桑联邦理工学院（École Polytechnique Fédérale de Lausanne）*）
- **[第 8 章](../bioimagingai-8-existing-tools/)** — Beth Cimini & Erin Weisbart（*博德研究所成像平台（Imaging Platform, Broad Institute）*）
- **[第 9 章](../bioimagingai-9-train-models/)** — Joanna W. Pylvänäinen, Iván Hidalgo-Cenalmor, Guillaume Jacquemet（*奥博学术大学（Åbo Akademi University）*）
- **[第 10 章](../bioimagingai-10-output-quality/)** — Morgan Schwartz & Diane Adjavon（*HHMI 珍妮莉亚研究园区与 Biohub*）
- **[第 11 章](../bioimagingai-11-outlook/)** — Anna Kreshuk（*欧洲分子生物学实验室（EMBL）*）

### AI 使用声明
Anthropic 的 Claude (Sonnet 5 and Sonnet 5.5) 协助开展了本书的失效链接排查、文本校对以及排版与格式处理方案设计。全书所有内容均经人类主编与作者审阅、修订与核验，并由他们对最终文本承担全部责任。


## 版权与原始许可证

本系列是非官方中文翻译，未经原书作者或其所属机构背书；翻译可能有误，请以原文为准。本系列将原书内容翻译为中文，并对链接、排版及图片展示进行了网站适配；这是对原作的修改。第三方内容不因原书协议而自动获得再转载授权，具体以各自许可为准。以下保留原始 BSD 3-Clause 许可证全文：

```text
BSD 3-Clause License

Copyright (c) 2026, Howard Hughes Medical Institute

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
