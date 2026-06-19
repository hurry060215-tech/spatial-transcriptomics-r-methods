# Spatial Transcriptomics R Methods
# 空间转录组 R 方法目录

This repository is a curated R-only map for spatial transcriptomics analysis. It follows the usual analysis logic rather than a pure alphabetical list: data model, QC, normalization, spatial statistics, cell-type inference, domains, neighborhoods, communication, integration, and reporting.

本仓库是一个只收录 R / Bioconductor / R Shiny 方法的空间转录组方法目录。编排方式按常见分析流程展开，而不是简单按字母排序：数据对象、质控、标准化、空间统计、细胞类型推断、空间域、邻域、通讯、整合和可视化汇报。

## Table of Contents / 目录

- [Scope / 收录范围](#scope)
- [Recommended Workflow / 推荐分析路线](#recommended-workflow)
- [Practical Routes / 实用组合](#practical-routes)
- [R Method Catalog / R 方法目录](methods.md)
  - [Data containers and general toolkits](methods.md#data-containers)
  - [QC and normalization](methods.md#qc-normalization)
  - [Spatially variable genes and patterns](methods.md#spatial-signal)
  - [Cell-type annotation and deconvolution](methods.md#cell-types)
  - [Tissue domains and niches](methods.md#domains-niches)
  - [Neighborhoods and communication](methods.md#neighborhoods-communication)
  - [Integration and alignment](methods.md#integration-alignment)
- [Papers / 论文](papers.md)
- [Papers with public code / 带公开代码的学习文章](papers_with_public_code.md)

<a id="scope"></a>

## Scope / 收录范围

- Include: methods with a usable R package, Bioconductor package, or R-first workflow.
- Exclude: Python-only, Julia-only, JavaScript-only, GUI-only tools unless they are part of an R workflow.
- Prefer: tools with papers, maintained documentation, or clear examples on public spatial datasets.

- 收录：有可用 R 包、Bioconductor 包或以 R 为主的流程。
- 不收录：纯 Python、Julia、JavaScript、纯 GUI 工具，除非它们明确嵌入 R 流程。
- 优先：有论文、文档、示例数据或可复现教程的方法。

<a id="recommended-workflow"></a>

## Recommended Workflow / 推荐分析路线

| Stage | English goal | 中文目标 | Representative R choices |
|---|---|---|---|
| 1. Data model | Put counts, coordinates, images, and metadata into stable containers. | 把表达矩阵、坐标、图像和元数据放入稳定对象。 | `SpatialExperiment`, `SpatialFeatureExperiment`, `Seurat`, `Giotto` |
| 2. QC | Remove low-quality spots/cells, artifacts, and suspicious regions. | 去除低质量 spot/细胞、伪影和异常区域。 | `SpaceTrooper`, `SpotSweeper`, `SpatialQM`, `semla` |
| 3. Normalization | Correct library-size, probe, cell-size, and platform effects. | 校正测序深度、探针、细胞大小和平台偏差。 | `Seurat`, `SpaNorm`, `SpatialExperiment` workflows |
| 4. Basic structure | PCA/UMAP, clustering, marker genes, spatial plots. | 降维、聚类、marker 和空间可视化。 | `Seurat`, `Giotto`, `Voyager`, `SPATA2` |
| 5. Spatial signal | Find spatially variable genes and spatial gradients. | 寻找空间变异基因和空间梯度。 | `SPARK`, `SPARK-X`, `nnSVG`, `trendsceek`, `MERINGUE` |
| 6. Cell types | Transfer labels or deconvolve spot mixtures with scRNA-seq references. | 用单细胞参考做标签转移或 spot 细胞类型分解。 | `spacexr/RCTD`, `CARD`, `SPOTlight`, `STdeconvolve`, `SpatialDWLS` |
| 7. Domains and niches | Segment tissue domains, neighborhoods, and microenvironments. | 识别组织空间域、邻域和微环境。 | `BayesSpace`, `BASS`, `BANKSY`, `smoothclust`, `SpaTopic` |
| 8. Neighborhood statistics | Test colocalization, enrichment, distances, and local interactions. | 检验共定位、富集、距离和局部相互作用。 | `spicyR`, `Statial`, `mistyR`, `HoodscanR`, `CRAWDAD` |
| 9. Cell-cell communication | Add spatial constraints to ligand-receptor hypotheses. | 在配体-受体推断中加入空间约束。 | `CellChat`, `SpaTalk`, `NicheNet`, `mistyR` |
| 10. Integration | Align slices, batches, platforms, or samples. | 整合切片、批次、平台或多样本。 | `PRECAST`, `SPIRAL`, `BASS`, `SpatialMNN`, `SpaMTP` |
| 11. Reporting | Produce interpretable figures and reproducible reports. | 输出可解释图片和可复现报告。 | `Voyager`, `semla`, `SPATA2`, `ggplot2`, `patchwork` |

<a id="practical-routes"></a>

## Practical Routes / 实用组合

**10x Visium / spot-based data**

Use `Seurat` or `SpatialExperiment` for import and baseline QC, `SPARK-X` or `nnSVG` for spatially variable genes, `RCTD` or `CARD` for deconvolution, and `BayesSpace` or `BANKSY` for domains.

**10x Visium / spot 数据**

可用 `Seurat` 或 `SpatialExperiment` 读入和做基础质控，用 `SPARK-X` 或 `nnSVG` 找空间变异基因，用 `RCTD` 或 `CARD` 做反卷积，用 `BayesSpace` 或 `BANKSY` 做空间域。

**Xenium / CosMx / MERFISH cell-level data**

Use `SpatialFeatureExperiment` or `Giotto` for data containers, `SpatialQM` or `semla` for QC, `BANKSY` or `smoothclust` for domains, and `spicyR`, `Statial`, or `mistyR` for neighborhood biology.

**Xenium / CosMx / MERFISH 细胞级数据**

建议用 `SpatialFeatureExperiment` 或 `Giotto` 组织对象，用 `SpatialQM` 或 `semla` 做质控，用 `BANKSY` 或 `smoothclust` 分空间域，用 `spicyR`、`Statial` 或 `mistyR` 分析邻域生物学。

**Multi-slice or cohort analysis**

Start with per-sample QC before integration. Use `PRECAST`, `BASS`, `SPIRAL`, or `SpatialMNN` depending on whether the target is shared domains, slice alignment, or cross-sample niche comparison.

**多切片或队列分析**

先做单样本质控，再整合。若重点是共享空间域、多切片配准或跨样本 niche 对比，可分别考虑 `PRECAST`、`BASS`、`SPIRAL` 或 `SpatialMNN`。

## Files / 文件

- [methods.md](methods.md): R methods arranged by analysis step.
- [papers.md](papers.md): reviews, benchmarks, and representative method papers.
- [papers_with_public_code.md](papers_with_public_code.md): learning-oriented papers, protocols, benchmarks, and tutorials with public code.
- [CONTRIBUTING.md](CONTRIBUTING.md): lightweight rules for adding new methods.

- [methods.md](methods.md)：按分析步骤整理的 R 方法清单。
- [papers.md](papers.md)：综述、benchmark 和代表性方法论文。
- [papers_with_public_code.md](papers_with_public_code.md)：带公开代码、适合跟着学习的文章、协议、benchmark 和教程。
- [CONTRIBUTING.md](CONTRIBUTING.md)：新增方法的简单规范。

## Source Inspiration / 参考来源

This repository is inspired by public spatial omics lists, especially:

- [crazyhottommy/awesome_spatial_omics](https://github.com/crazyhottommy/awesome_spatial_omics)
- [p-gueguen/Spatial_transcriptomics_tools](https://github.com/p-gueguen/Spatial_transcriptomics_tools)

The entries here are reorganized by R-only usability and by a practical analysis path.


# R Method Catalog
# R 方法目录

Use this file as a decision map. Each section gives common R choices, when to use them, and a paper or documentation link when available.

本文件按分析决策组织。每一节列出常用 R 方法、适用场景，以及可用论文或文档链接。

## Table of Contents / 目录

- [Data containers and general toolkits / 数据对象与通用工具](#data-containers)
- [QC and normalization / 质控与标准化](#qc-normalization)
- [Spatially variable genes and spatial patterns / 空间变异基因与空间模式](#spatial-signal)
- [Cell-type annotation and deconvolution / 细胞类型注释与反卷积](#cell-types)
- [Tissue domains, niches, and clustering / 空间域、生态位与聚类](#domains-niches)
- [Neighborhoods, colocalization, and communication / 邻域、共定位与细胞通讯](#neighborhoods-communication)
- [Differential expression and perturbation / 差异表达与扰动分析](#differential-expression)
- [Multi-sample integration and alignment / 多样本整合与配准](#integration-alignment)
- [Visualization and reporting / 可视化与报告](#visualization-reporting)
- [Notes / 注意](#notes)

<a id="data-containers"></a>

## 1. Data Containers and General Toolkits / 数据对象与通用工具

| Method | Use | 中文说明 |
|---|---|---|
| [`SpatialExperiment`](https://bioconductor.org/packages/SpatialExperiment/) | Bioconductor container for counts, coordinates, and images. | Bioconductor 空转基础对象。 |
| [`SpatialFeatureExperiment`](https://bioconductor.org/packages/SpatialFeatureExperiment/) | Feature-level spatial geometry and spatial operations. | 支持更复杂空间几何和 feature 层级操作。 |
| [`Seurat` spatial workflows](https://satijalab.org/seurat/articles/spatial_vignette.html) | Familiar R workflow for Visium and image-based spatial data. | 常用且上手快，适合 Visium 和部分成像平台。 |
| [`Giotto`](https://github.com/drieslab/Giotto) | End-to-end spatial expression analysis and visualization. | 通用空间表达分析套件，图和空间统计功能完整。 |
| [`Voyager`](https://pachterlab.github.io/voyager/) | Exploratory spatial analysis for `SpatialFeatureExperiment`. | 面向 Bioconductor 对象的空间探索和可视化。 |
| [`semla`](https://ludvigla.github.io/semla/) | Seurat-compatible spatial plotting and analysis helpers. | 与 Seurat 搭配的空间分析和绘图工具。 |
| [`SPATA2`](https://themilolab.github.io/SPATA2/) | Spatial transcriptomics toolkit with visualization and annotation utilities. | 空间数据可视化、注释和探索工具。 |
| [`SpaceSequest`](https://github.com/interactivereport/SpaceSequest) | Unified R pipeline for Visium, Visium HD, Xenium, GeoMx, and CosMx. | 多平台 R 流程集合。 |

<a id="qc-normalization"></a>

## 2. QC and Normalization / 质控与标准化

| Method | Use | 中文说明 |
|---|---|---|
| [`SpaceTrooper`](https://github.com/drighelli/SpaceTrooper) | Spatial transcriptomics QC. | 空转质控流程。 |
| [`SpotSweeper`](https://github.com/MicTott/SpotSweeper) | Spatially aware spot QC. | 考虑空间邻域的 spot 质控。 |
| [`SpatialQM`](https://github.com/Center-for-Spatial-OMICs/SpatialQM) | QC metrics for imaging-based ST such as Xenium, CosMx, and MERSCOPE. | 面向成像型空转的标准化质控指标。 |
| [`SpaNorm`](https://bioconductor.org/packages/SpaNorm/) | Spatially aware normalization. | 同时考虑空间结构和测序深度的标准化。 |
| [`Statial`](https://sydneybiox.github.io/Statial/) | Spillover and local spatial effect analysis. | 用于空间邻近、溢出和局部效应分析。 |
| [`DenoIST`](https://github.com/aaronkwc/DenoIST) | Denoising for image-based spatial transcriptomics. | 成像型空转去噪。 |
| [`cellAdmix`](https://github.com/kharchenkolab/cellAdmix) | Evaluate and correct cell admixture in imaging-based data. | 评估和校正细胞混杂。 |

<a id="spatial-signal"></a>

## 3. Spatially Variable Genes and Spatial Patterns / 空间变异基因与空间模式

| Method | Use | 中文说明 |
|---|---|---|
| [`SPARK`](https://github.com/xzhoulab/SPARK) | Spatial expression pattern detection with spatial generalized linear mixed models. | 用空间广义线性混合模型找空间表达模式。 |
| [`SPARK-X`](https://github.com/xzhoulab/SPARK) | Scalable non-parametric SVG detection. | 大数据上更可扩展的空间变异基因检测。 |
| [`nnSVG`](https://github.com/lmweber/nnSVG) | Nearest-neighbor Gaussian process approach for SVGs. | 用近邻高斯过程找空间变异基因。 |
| [`trendsceek`](https://github.com/edsgard/trendsceek) | Spatial trend testing for transcriptomics. | 早期空间表达趋势检测方法。 |
| [`MERINGUE`](https://github.com/JEFworks-Lab/MERINGUE) | Spatial autocorrelation and co-expression analysis. | 空间自相关和共表达分析。 |
| [`SpaGene`](https://github.com/liuqivandy/SpaGene) | Pattern and colocalization detection. | 空间模式和共定位检测。 |

<a id="cell-types"></a>

## 4. Cell-Type Annotation and Deconvolution / 细胞类型注释与反卷积

| Method | Use | 中文说明 |
|---|---|---|
| [`spacexr` / `RCTD`](https://github.com/dmcable/spacexr) | Robust cell-type decomposition of spots using scRNA-seq references. | 用单细胞参考稳健分解 spot 细胞组成。 |
| [`C-SIDE`](https://github.com/dmcable/spacexr) | Cell type-specific differential expression after RCTD. | RCTD 后做细胞类型特异空间差异表达。 |
| [`CARD`](https://github.com/YingMa0107/CARD) | Spatially informed cell-type deconvolution. | 利用邻近 spot 组成相关性的反卷积。 |
| [`SPOTlight`](https://github.com/MarcElosua/SPOTlight) | Seeded NMF regression for deconvolution. | 基于 seeded NMF 的 spot 反卷积。 |
| [`STdeconvolve`](https://github.com/JEFworks-Lab/STdeconvolve) | Reference-free topic-model deconvolution. | 无单细胞参考的 topic-model 反卷积。 |
| [`SpatialDWLS`](https://github.com/drieslab/Giotto) | Deconvolution implemented in Giotto. | Giotto 中的加权最小二乘反卷积。 |
| [`InSituType`](https://github.com/Nanostring-Biostats/InSituType) | Cell typing for CosMx data. | CosMx SMI 细胞类型注释。 |
| [`ABCT`](https://github.com/ercsb-sp/ABCT) | Anchor-based cell typing. | 基于 anchor 的细胞类型识别。 |

<a id="domains-niches"></a>

## 5. Tissue Domains, Niches, and Clustering / 空间域、生态位与聚类

| Method | Use | 中文说明 |
|---|---|---|
| [`BayesSpace`](https://github.com/edward130603/BayesSpace) | Bayesian clustering and subspot resolution for Visium-like data. | Visium 空间域和亚 spot 分辨率增强。 |
| [`BASS`](https://github.com/zhengli09/BASS) | Multi-scale and multi-sample spatial clustering. | 多尺度、多样本空间聚类。 |
| [`BANKSY`](https://github.com/prabhakarlab/Banksy) | Unified cell typing and tissue domain segmentation. | 同时考虑自身表达和微环境表达的细胞/空间域识别。 |
| [`smoothclust`](https://github.com/lmweber/smoothclust) | Spatial clustering with smoothness. | 带空间平滑约束的聚类。 |
| [`SpaTopic`](https://github.com/compbioNJU/SpaTopic) | Spatial topic modeling. | 空间 topic 建模，用于主题和空间域。 |
| [`hdWGCNA` spatial workflow](https://smorabit.github.io/hdWGCNA/articles/ST_basics.html) | Spatial co-expression modules. | 空转加权共表达网络模块分析。 |
| [`Vesalius`](https://github.com/WonLab-CS/Vesalius) | Multi-scale mapping of cell states across samples. | 多尺度、多上下文细胞状态映射。 |
| [`SuperSpot`](https://github.com/GfellerLab/SuperSpot) | Metacell-style summarization for spatial data. | 空间数据的 metacell / super-spot 汇总。 |
| [`SEraster`](https://github.com/JEFworks-Lab/SEraster) | Rasterization for scalable spatial analysis. | 栅格化空间数据以提升可扩展性。 |

<a id="neighborhoods-communication"></a>

## 6. Neighborhoods, Colocalization, and Cell-Cell Communication / 邻域、共定位与细胞通讯

| Method | Use | 中文说明 |
|---|---|---|
| [`spicyR`](https://sydneybiox.github.io/spicyR/) | Spatial association and cell-type interaction testing. | 细胞类型空间关联和互作检验。 |
| [`HoodscanR`](https://github.com/DavisLaboratory/hoodscanR) | Neighborhood analysis. | 细胞邻域扫描和统计。 |
| [`CRAWDAD`](https://github.com/JEFworks-Lab/CRAWDAD) | Directional adjacency distributions. | 方向性邻接关系分析。 |
| [`mistyR`](https://github.com/saezlab/mistyR) | Multi-view explanation of local and broader spatial effects. | 多视角解释局部和远端空间影响。 |
| [`CellChat`](https://github.com/jinworks/CellChat) | Ligand-receptor communication inference with spatial support. | 空间数据中的配体-受体通讯推断。 |
| [`SpaTalk`](https://github.com/ZJUFanLab/SpaTalk) | Spatial cell-cell communication with knowledge graph support. | 利用空间和知识图谱约束通讯推断。 |
| [`NicheNet`](https://github.com/saeyslab/nichenetr) | Link ligands to downstream target genes. | 连接配体和下游靶基因响应。 |
| [`CatsCradle`](https://github.com/AnnaLaddach/CatsCradle) | Tissue neighborhood analysis. | 组织邻域框架。 |

<a id="differential-expression"></a>

## 7. Differential Expression and Perturbation / 差异表达与扰动分析

| Method | Use | 中文说明 |
|---|---|---|
| [`C-SIDE`](https://github.com/dmcable/spacexr) | Spatial or condition-aware cell type-specific DE. | 细胞类型特异的空间/条件差异表达。 |
| [`spatialGE`](https://github.com/FridleyLab/spatialGE) | Spatial gene expression analysis and DE. | 空间表达和差异分析。 |
| [`Niche-DE`](https://github.com/kaishumason/NicheDE) | Context-dependent niche differential expression. | niche 依赖的空间差异表达。 |
| [`smiDE`](https://github.com/Nanostring-Biostats/CosMx-Analysis-Scratch-Space/tree/Main/_code/smiDE) | Spatial differential expression for imaging-based ST. | 成像型空间差异表达。 |
| [`Vespucci`](https://github.com/neurorestore/Vespucci) | Spatial perturbation region prioritization. | 扰动响应空间区域优先级分析。 |

<a id="integration-alignment"></a>

## 8. Multi-Sample Integration and Alignment / 多样本整合与配准

| Method | Use | 中文说明 |
|---|---|---|
| [`PRECAST`](https://github.com/feiyoung/PRECAST) | Embedding, clustering, and alignment across ST samples. | 多样本空间表达嵌入、聚类和配准。 |
| [`SPIRAL`](https://github.com/guott15/SPIRAL) | Integration and alignment across conditions or technologies. | 跨实验、条件和技术平台的整合配准。 |
| [`BASS`](https://github.com/zhengli09/BASS) | Multi-sample shared domain analysis. | 多样本共享空间域分析。 |
| [`SpatialMNN`](https://github.com/Pixel-Dream/spatialMNN) | Shared niche identification between slides. | 不同切片间共享 niche 识别。 |
| [`SpaMTP`](https://github.com/GenomicsMachineLearning/SpaMTP) | Spatial multi-task prediction and alignment. | 空间多任务预测和配准。 |

<a id="visualization-reporting"></a>

## 9. Visualization and Reporting / 可视化与报告

| Method | Use | 中文说明 |
|---|---|---|
| [`Voyager`](https://pachterlab.github.io/voyager/) | Spatial maps, autocorrelation, and exploratory plots. | 空间图、自相关和探索性可视化。 |
| [`semla`](https://ludvigla.github.io/semla/) | Publication-oriented spatial plots around Seurat objects. | 基于 Seurat 对象的高质量空间图。 |
| [`SPATA2`](https://themilolab.github.io/SPATA2/) | Interactive spatial visualization and analysis. | 交互式空间可视化和分析。 |
| [`Giotto Viewer`](https://giottosuite.readthedocs.io/) | Interactive viewing from Giotto workflows. | Giotto 流程的交互式查看。 |

<a id="notes"></a>

## Notes / 注意

- Always check that spatial coordinates are numeric and aligned with image scale before spatial operations.
- For deconvolution, do not over-trust imputed expression; benchmark papers often evaluate deconvolution on raw or carefully normalized data.
- For imaging-based data, segmentation, transcript assignment, and cell-size normalization can dominate downstream biology.

- 做任何空间操作前，先确认坐标为数值型，并且与图像比例一致。
- 反卷积时不要盲目信任补全表达矩阵；多数 benchmark 更强调原始或谨慎标准化后的数据。
- 成像型空转中，分割、转录本归属和细胞大小标准化常常决定后续结论质量。
